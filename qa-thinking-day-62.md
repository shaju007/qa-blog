# QA Thinking — Day 62

## Testing Mobile Install Attribution: A Postback Is a Privacy-Limited Sample, Not a Receipt

An advertiser's user-acquisition manager writes in:

> "Your dashboard says Campaign 17 drove 1,840 iOS installs last week and an 18% level-10 rate. Our own analytics says level-10 completion for new players is closer to 30%. Also, last Tuesday's numbers changed three times. Which one is wrong?"

Testers often hear this as a defect report and start looking for the bug. In privacy-preserving mobile attribution, the first job is to work out which differences the system is designed to produce. Then you look for the ones it isn't. Today's lesson is about testing a pipeline where every data source is incomplete on purpose. We'll use Apple's AdAttributionKit (AAK) and SKAdNetwork 4 postbacks as the worked integration.

**Scenario scope (hypothetical):** *Lantern Lane* is an invented puzzle game. It advertises through *Northwind Ads*, an invented ad network. Northwind receives Apple-signed postbacks, ingests them and shows the advertiser a campaign dashboard. Its bidder also uses the results to tune cost-per-install (CPI) bids. Every company name, number, and schema below is invented. The platform behavior comes from Apple's documentation, cited inline.

---

### 1. Domain primer: what a postback actually is

**Prerequisites:** You know what an install, a campaign, and an ad network are, and you can read JSON and a JWS (a signed token).

The journey runs across three parties:

1. A **publisher app** shows a Northwind ad for *Lantern Lane*. The ad is signed, so the device records an *impression*.
2. The player installs (or re-engages with) *Lantern Lane* and opens it.
3. *Lantern Lane* calls `updateConversionValue(...)` as the player does things in the game.
4. After the conversion window closes and a random delay passes, the **device** sends a signed **postback** to the ad network. If the advertiser opted in, a copy goes to the advertiser too.

No user ID passes between the parties at any point. The facts that matter to a tester, from Apple's [Receiving ad attributions and postbacks](https://developer.apple.com/documentation/adattributionkit/receiving-ad-attributions-and-postbacks) and [Receiving postbacks in multiple conversion windows](https://developer.apple.com/documentation/adattributionkit/receiving-postbacks-in-multiple-conversion-windows):

| Concept | Rule (per Apple docs) | Why a tester cares |
|---|---|---|
| Install eligibility | View-through: install within 24 h. Click-through: within 30 days. | An "install" can be attributed weeks after the ad was shown. |
| Winner vs non-winner | One winning postback per install. Up to five other networks each get one non-winning postback (`did-win: false`). | Counting `did-win: false` as installs inflates results. |
| Re-engagement | Click only, no non-winning postbacks, `conversion-type` = re-engagement. Monthly per-app and yearly per-device limits apply. | Re-engagements mixed into "installs" mislabel the campaign. |
| Conversion windows | Days 0–2, 3–7, 8–35 after first launch, giving up to three postbacks (`postback-sequence-index` 0, 1, 2). | One install can produce three rows that arrive weeks apart. |
| Random delay | 24–48 h for postback 1. 24–144 h for postbacks 2 and 3. | "Last Tuesday" keeps changing for more than a month. |
| Locking | `lockPostback` finalizes a window early. Later updates in that window are ignored. | If the app locks too early, it silently drops the player's later progress. |
| Conversion values | Fine value: 6 bits (0–63), postback 1 only, higher tiers only. Coarse value: `low`/`medium`/`high`, sent in lower tiers and in postbacks 2 and 3. | The coarse values mean nothing on their own. The app defines them. |
| Postback data tier (crowd anonymity) | Apple assigns Tier 0–3 per download. The tier decides whether the conversion value, coarse value, publisher ID and country appear, and how many digits (2–4) the source identifier has. Tier 0 gets only postback 1, with a 2-digit source ID. `country-code` appears only at Tier 3. | **The data is filtered unevenly, and the filter is linked to crowd size.** |
| Integrity | Verify the JWS with Apple's key for the `kid`. Count only unique `postback-identifier`s. A `500` response makes the device retry up to nine times over up to 9 days. ([Verifying a postback](https://developer.apple.com/documentation/adattributionkit/verifying-a-postback)) | You need idempotent ingestion. Production must reject development keys. |

The fields that matter come from the [postback parameters](https://developer.apple.com/documentation/adattributionkit/identifying-the-parameters-in-a-postback): `did-win`, `conversion-type`, `postback-sequence-index`, `source-identifier`, `postback-identifier`, plus optional `conversion-value`, `coarse-conversion-value`, `publisher-item-identifier` and `country-code`.

Note what's missing. The documented payload contains **no install timestamp and no identifier that links a player's postback 2 to their postback 1**. So the pipeline can only reason about *aggregates per window*, not about individual players. Some of the dashboard features the advertiser expects can't be built with full accuracy. Your testing should make that limit visible.

---

### 2. The testing stance: three oracles, none of them ground truth

Michael Bolton's ["All Oracles Are Heuristic"](https://developsense.com/blog/2012/04/all-oracles-are-heuristic) is the right lens here. An oracle is a way of recognizing a *possible* problem. A mismatch with an oracle tells you to investigate, and it can't tell you whether the product, the oracle, or both are wrong.

You have three oracles here, and each one is incomplete in a known way:

| Oracle | What it sees | Known limitation |
|---|---|---|
| Advertiser's in-app analytics | Every player who opens the app, with event timestamps | Can't see which ad network or campaign drove the install (no user-level attribution). It also counts organic and other-network players. |
| Postbacks received by Northwind | Only installs where Northwind won, limited by data tier | Delayed, tier-limited, coarse after window 1, no timestamps |
| Northwind dashboard | Whatever the ingestion and reporting code made of the postbacks | Can add its own bugs on top of the platform's built-in limits |

The practical rule: **for each gap between two oracles, first predict how large it should be from the documented platform behavior. Only the part you can't explain is a candidate bug.** That turns "your numbers are wrong" into a testable claim.

---

### 3. Worked example: where does 18% vs 30% come from?

Hypothetical conversion-value schema that *Lantern Lane* gave Northwind:

| Fine value | Meaning | Coarse value sent alongside |
|---|---|---|
| 0 | Opened the app | `low` |
| 1 | Finished the tutorial | `low` |
| 2 | Reached level 10, no purchase | `medium` |
| 3–63 | Any purchase (revenue buckets) | `high` |

Hypothetical postback-1 data for Campaign 17 (`did-win: true`, `conversion-type: download`), 1,000 postbacks:

| Tier | Postbacks | Data present | Breakdown |
|---|---|---|---|
| 3 or 2 | 600 | Fine value | 0–1: 420, 2: 120, ≥3: 60 |
| 1 | 300 | Coarse value only | low: 230, medium: 50, high: 20 |
| 0 | 100 | Source ID only | Unknown |

**The dashboard's calculation (hypothetical bug):** it counts players with fine value 2 as "level 10" and divides by all 1,000 postbacks. 120 + 60 (purchasers assumed past level 10) = 180, so 180 / 1,000 = **18%**. The Tier 1 and Tier 0 postbacks are treated as "did not reach level 10".

**A defensible calculation:**

- Fine-value group: 180 / 600 = **30%** (only if "purchase implies level 10" is true, so confirm that rule with the advertiser).
- Coarse group: `medium` (50) definitely reached level 10. `high` (20) purchased, and may or may not have, depending on the same rule. `low` didn't.
- Tier 0: no information. Leave it out of the denominator and **report it separately** instead of counting it as failures.

Honest output: "Level-10 rate among postbacks with conversion data: 26.7% to 27.8% (230–250 of 900). 100 postbacks (10%) carried no conversion data." That's close to the advertiser's 30%. The remaining gap is a reasonable question to ask next. The advertiser's figure covers *all* new players, and players from this campaign may simply perform differently. That's a hypothesis to raise, not a defect.

The bug report isn't "18% is wrong." It's: **"Postbacks without a conversion value are counted as 'did not reach level 10'. Missing data is being treated as a negative outcome."** That one sentence names the rule, the effect and the fix direction.

---

### 4. Failure modes and the checks that find them

Arranged as a decision table you can review with the developer. Rows marked *(seam)* run after signature verification with injected payloads. Those are **mocks of postback content, not real Apple postbacks**, and the evidence should say so.

| # | Input condition | Expected business outcome | How to exercise it |
|---|---|---|---|
| 1 | `did-win: false` | Stored for analysis. **Not** counted as an install. Not billed under a CPI deal. | Seam + one real development postback if one can be generated |
| 2 | Same `postback-identifier` delivered twice (e.g., the first try timed out after the write) | Counted once. Second response is `200` | Seam. Also kill the ingester between write and response. |
| 3 | Unknown or malformed field causes a parse error | Must **not** return `500` after a partial write, or the device retry loop runs for up to 9 days | Seam: unknown extra key, wrong type for `postback-sequence-index` |
| 4 | Production endpoint receives `kid: apple-development-identifier/0` or `/1` | Rejected or quarantined. Never reaches advertiser reporting or billing. | Replay a captured real development postback against the *production* config in a staging copy |
| 5 | Signature invalid / `kid` unknown | Rejected, logged, counted in a metric | Seam: flip one byte of the JWS |
| 6 | `conversion-value` absent, coarse present | Goes into the coarse bucket, never read as fine value 0 | Seam |
| 7 | Both values absent (Tier 0 or app never mapped coarse) | "No conversion data" bucket, shown separately | Seam |
| 8 | 2-digit `source-identifier` where campaign config uses 4 digits | Rolls up to the campaign level that the first two digits encode. Doesn't silently join to "unknown". | Seam + review of the campaign-ID design ([Adjust's SKAN 4 guide](https://help.adjust.com/en/article/how-skadnetwork-4-works) recommends putting the most important dimension in the first two digits) |
| 9 | `postback-sequence-index` 1 or 2 | Added to the window-2/window-3 aggregate. **Not** a new install. | Seam |
| 10 | `conversion-type: re-engagement` | Separate metric. Not an install. | Seam + real development postback |
| 11 | `country-code` absent (anything below Tier 3) | Country report shows an "undisclosed" row so per-country rows add up to the total | Seam. Then check that the report totals reconcile. |
| 12 | App changes the schema meaning of fine value 2 in a new app version | Raises a question rather than an assertion: postbacks don't show the app version. How does reporting tell old-schema values from new ones? | Refinement question for the PO and advertiser |

Rows 3, 4 and 11 are the ones teams most often miss. Row 3 is an API-design question: what does the endpoint return on *partial* failure? Row 4 is a billing-integrity question that looks like a configuration detail.

**Sketch (unexecuted, illustrative pytest-style checks against a hypothetical ingestion seam):**

```python
# Hypothetical: ingest_verified(payload) is the seam after JWS verification.
def test_duplicate_postback_counted_once(ingest_verified, report):
    p = make_payload(postback_identifier="A1", did_win=True, seq=0, fine=2)
    assert ingest_verified(p).status == 200
    assert ingest_verified(p).status == 200          # retry must be safe
    assert report.installs(campaign="17") == 1

def test_missing_conversion_value_is_not_zero(ingest_verified, report):
    ingest_verified(make_payload(did_win=True, seq=0, fine=None, coarse="medium"))
    ingest_verified(make_payload(did_win=True, seq=0, fine=None, coarse=None))
    r = report.window1(campaign="17")
    assert r.fine_value_counts.get(0, 0) == 0
    assert r.coarse_counts["medium"] == 1
    assert r.no_conversion_data == 1
```

Code reviewers should watch for changes that delete row 6 or row 7 assertions "because the dashboard number now matches". Matching an expected number is weak evidence if the reasoning behind it changed.

---

### 5. Real-device evidence: what the lab can and cannot show

Apple's [Developer Mode testing guide](https://developer.apple.com/documentation/adattributionkit/testing-adattributionkit-with-developer-mode) makes end-to-end testing practical. Each conversion window shrinks to 3 minutes (0–3, 3–6, 6–9), the postback delay drops to 5–10 minutes, and you can route postbacks through an HTTP proxy to capture them.

Note the constraints, because they set what your evidence can claim:

- You need a **production Apple ID**. Sandbox accounts aren't supported.
- Development impressions use publisher item ID `0` (AAK) or source App Store ID `0` (SKAdNetwork app ads).
- **Production impressions take priority over development impressions** at conversion, so a test device that saw a real ad can quietly invalidate the test.
- The Developer Mode switch turns itself off after **two weeks**, so a long-running test device can drift back to production timing.
- **Development postbacks come with the highest data tier crowd anonymity allows.**

The last point is the key one. **The lab shows you a Tier-3 world, and production includes Tier 0 and Tier 1.** A device test passing tells you the signing, delivery, endpoint, and happy-path parsing work. It tells you nothing about how reporting behaves when fields go missing. Cover that with the seam-level rows in section 4 and with production monitoring, and say so in your test summary:

> **Evidence scope:** End-to-end verified on one iOS 18 device with Developer Mode. We captured three development postbacks (sequence 0, 1, 2) via proxy and confirmed they were stored and counted once. These runs only cover the highest data tier. Missing-field behavior (rows 6–8, 11) is covered by injected payloads at the post-verification seam. Those are mocks, not Apple-generated postbacks.

**Production signals to propose (observability):** tier/field-presence mix per campaign per day, duplicate-`postback-identifier` rate, signature-failure count by `kid`, `5xx` rate on the postback endpoint, and arrival lag by sequence index. If Tier 0 suddenly jumps for one campaign, the dashboard will look like a performance drop. Someone should see that it's a data-completeness change before the advertiser cuts the budget.

---

### 6. Where this touches bidding

When an ad network optimizes CPI bids on postback-derived signals, the same issues become pricing risks:

- **Freshness:** window-1 signals are at least 24–48 h old. A bidder that reads "no postbacks yet" as "no conversions" will lower bids for every new campaign. Test: a campaign launched 12 h ago should fall back to a prior or minimum confidence, not to zero.
- **Missing data treated as a negative outcome** (the 18% bug) feeding the bidder means it systematically underbids on supply with smaller crowds. Smaller publishers are more likely to produce low-tier postbacks.
- **Non-winning postbacks** are useful signals for analysis, but if they're counted as wins, the network overpays for supply that only *assisted* the install.

The advertiser has a stake here too. Return on ad spend (ROAS) is revenue over spend. If revenue comes from coarse `high` buckets only, any ROAS figure is an *estimate built on bucket assumptions*. Label it that way.

---

### 7. Soft skill: explaining "both numbers are right" without sounding defensive

The account manager needs to answer the advertiser, and "it's privacy, numbers differ" sounds like an excuse. Give them an evidence-based structure instead:

1. **Separate the parts of the gap:** "About 10% of postbacks carry no conversion data by design. Our dashboard was counting those as non-progressing players. That's our bug, and here's the fix date."
2. **Name what's expected:** "Your analytics counts all new players. We only see installs our network won, and we can't see individual players. Some difference will remain."
3. **Commit to transparency:** "We'll show a 'no conversion data' row and a data-maturity label on each install date."
4. **Ask a question back:** "Does a purchase always mean level 10 was reached in your game? Your answer changes the estimate by about one point."

This is influence without authority. You aren't deciding the product change, but you're giving the PO and account manager a statement they can defend.

**PO responsibility to practice:** draft a one-paragraph backlog proposal for a "data maturity" indicator. Install dates under 3 days old: "window 1 pending". Under ~41 days (35-day window plus up to 6 days' delay): "later windows pending". Bring it to the PO with the advertiser complaint as evidence and let them decide its priority against other work.

---

### 8. Challenge (60–90 minutes)

Pick any attribution or event pipeline you can access, or use the invented one above.

1. **Build the oracle table** (section 2) for your system. Name at least three sources, and for each one write what it can't see.
2. **Predict a gap:** using documented platform rules (cite them), estimate how large the difference between two oracles *should* be. Write the estimate down before you look at the data.
3. **Write six decision-table rows** like section 4. At least one should cover duplicate or retried delivery, one missing data, and one test traffic reaching production reporting.
4. **Write an evidence-scope paragraph** like the one in section 5. Say which rows have real end-to-end evidence and which use injected payloads.

**Completion evidence:** a single page with the oracle table, your predicted gap with citations, the six rows, and the evidence-scope paragraph.
**Checkpoint:** if someone reads only your evidence-scope paragraph, can they tell which claims you've *executed* and which you've *proposed*? If not, rewrite it before sharing.

**Stretch:** recompute the section 3 example under the alternative rule "purchase does *not* imply level 10". How does the range change, and which sentence in the advertiser reply has to change?

---

### Sources

- Apple Developer, [Receiving ad attributions and postbacks](https://developer.apple.com/documentation/adattributionkit/receiving-ad-attributions-and-postbacks): install/re-engagement windows, winning and non-winning postbacks, 24–48 h minimum delay.
- Apple Developer, [Receiving postbacks in multiple conversion windows](https://developer.apple.com/documentation/adattributionkit/receiving-postbacks-in-multiple-conversion-windows): window ranges, random delays, locking, data tiers, field availability per tier.
- Apple Developer, [Identifying the parameters in a postback](https://developer.apple.com/documentation/adattributionkit/identifying-the-parameters-in-a-postback): payload fields and tier-controlled properties.
- Apple Developer, [Verifying a postback](https://developer.apple.com/documentation/adattributionkit/verifying-a-postback): signature keys by `kid`, uniqueness by `postback-identifier`, `500` retry behavior.
- Apple Developer, [Testing ad attributions with Developer Mode](https://developer.apple.com/documentation/adattributionkit/testing-adattributionkit-with-developer-mode): shortened windows, proxy inspection, highest-tier development postbacks, limitations.
- Apple Developer, [SKAdNetwork.CoarseConversionValue](https://developer.apple.com/documentation/storekit/skadnetwork/coarseconversionvalue): coarse values carry no built-in meaning.
- Michael Bolton, DevelopSense, ["All Oracles Are Heuristic"](https://developsense.com/blog/2012/04/all-oracles-are-heuristic): oracles point to possible problems and don't give verdicts.
- Adjust Help Center, [How SKAdNetwork 4 works](https://help.adjust.com/en/article/how-skadnetwork-4-works): vendor practitioner guidance on null combinations and source-identifier design. Used only for design advice; platform rules above are from Apple.
