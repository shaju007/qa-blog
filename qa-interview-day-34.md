# QA Interview Q&A — Day 34

## Question: Four in ten new publishers see "You're live!" and earn almost nothing in their first week. Support calls it a publisher setup problem. Is it a product problem? How would you, as QA, make that case without owning the backlog?

*The scenario is invented. It describes a company-neutral supply-side ad platform (an "SSP") that small web publishers join to sell their ad space to buyers. All numbers, tickets and features below are hypothetical. The ads.txt, sellers.json and buyer-platform behaviour comes from the published specifications and vendor documentation listed in Sources.*

---

## Answer

### The short version

It could be a setup problem and a product problem at once. A publisher can make a mistake that the product makes easy to make and hard to see. My job isn't to decide which one it is, and it isn't to decide what gets built. My job is to:

1. Turn a vague complaint into an observation with numbers.
2. Name the competing explanations.
3. Collect evidence that separates them.
4. Put a costed, small experiment in front of the product owner, who decides what happens next.

The weakest move is to walk into refinement saying "we need an ads.txt validator." That jumps from a symptom straight to a solution.

### 1. Separate observation, hypothesis and cause

**Observation (what I can show):** Over the last four weeks, 80 of the 200 newly approved publishers had less than €1 in publisher earnings in their first seven days. For all 80, our logs show ad requests arriving, so the tag works. The onboarding screen told all of them "You're live!"

**Hypotheses (what might explain it):**

- **H1, ads.txt.** The publisher's ads.txt file is missing our line, has the wrong account ID, or sits where crawlers don't look, so buyers filter out the inventory. This is plausible because Google's DV360 documentation says that "undeclared sellers are deemed unauthorized and are blocked."
- **H2, consent.** EEA traffic arrives without a usable consent signal, so many buyers bid less or don't bid.
- **H3, floors.** Floor prices set during onboarding are too high for the inventory.
- **H4, traffic quality.** The traffic is low or invalid. New sites are small, and some traffic gets filtered as non-human.
- **H5, our own bug.** Our sellers.json, or the account ID we send in bid requests, doesn't match the ID we told the publisher to paste. The ads.txt spec says that field should match the ID in the transaction, typically `publisher.id` in OpenRTB.

**Cause** is what's left once the evidence rules out the others. Support says "setup problem" because the tickets read that way. But the publishers who file tickets are not a random sample of the 80.

H5 matters a lot. If the line we generate doesn't match what our bid requests send, then the publisher did everything right and the problem is entirely ours. Rule that out first, because it's cheap to check and would change the whole conversation.

### 2. What evidence to gather

I'd use three kinds, and none of them alone is enough.

**Publisher evidence**
- Read 30 tickets from the 80. Look for the publisher's own words: "it says live," "I added the code," "what's ads.txt?"
- Do two or three short calls with account managers, who hear the questions that never become tickets.
- Count how many of the 80 never contacted us at all. Those are the silent churners.

**Technical evidence**
- For each sampled publisher, fetch `/ads.txt` on the root domain and on `www`, and record the HTTP status, the redirect chain and the content type.
- Check whether the file contains *our* line with the *right* account ID, and compare that ID with our sellers.json and the IDs in recent bid requests.
- Compare the bid-response rate per publisher before and after an ads.txt fix. A within-publisher comparison removes most of the traffic-size confounding.
- Check the share of EEA requests with consent strings, and the floor settings.

**Spec evidence**, to know what "correct" means:
- The IAB ads.txt v1.1 spec treats a 404 differently from other errors. On a 404, the advertising system "can assume no declarations exist." For other errors on a file that previously returned data, it falls back to the last good copy.
- Redirects count only if they stay within the root domain, plus at most one hop to an outside domain.
- Subdomains are crawled only if the root file declares them with `subdomain=`.
- If no cache headers are set, the spec's default expiry is 7 days.

So a missing file, an existing file without our line, and a temporarily broken file can each mean something different to a buyer. Individual buyers also apply their own policies on top. DV360, for example, blocks sellers that are undeclared and treats an empty SupplyChain object as unauthorized. My check has to separate these cases rather than show one red light.

Say my sample came back like this (invented):

| Finding in 30 sampled publishers | Count |
|---|---|
| ads.txt exists but lacks our line or has wrong ID | 14 |
| File only on `www`, no redirect, or CMS returns the homepage with HTTP 200 | 5 |
| EEA traffic mostly without consent string | 6 |
| No clear cause (tiny traffic, high floors) | 5 |

About 19 of 30 point to ads.txt. With a sample of 30, the honest range is roughly half to four-fifths, so I'd say "likely the largest single cause," not "the cause." Six consent cases also mean that fixing ads.txt alone won't fix everyone.

### 3. Check what already exists before calling it an opportunity

- **Our product:** Is there already an ads.txt status somewhere? A common pattern is a settings page that checks only whether the file returns HTTP 200, not whether our line is in it. If that page exists, the issue is clarity and placement, not a missing feature.
- **Competitors:** Google AdSense already shows per-site ads.txt statuses such as "Not found" and "Unauthorized," along with a "Check for updates" action. So this isn't an innovation. It's closer to table stakes, and that framing is more credible with product.
- **AdSense timing:** Its documentation says updates can take "a few days," and "up to a month" for sites with few ad requests. New, small publishers are exactly that low-traffic group. Even a perfect fix leaves a gap in which "You're live!" is misleading.

### 4. Which revenue number actually moves?

These figures are illustrative. Assume a healthy small publisher a few months in:

| Line | Per month |
|---|---|
| Advertiser spend on that publisher's inventory | €1,000 |
| Publisher earnings (80% revenue share) | €800 |
| Platform revenue (the 20% take) | €200 |
| Variable costs (bidding infrastructure, data, payment fees) | €60 |
| **Contribution margin** | **€140** |

Suppose about 50 publishers a month are hit by ads.txt problems and lose an average of 10 days:

- **Delay cost to the platform:** 50 × (10/30) × €200 ≈ **€3,300 platform revenue a month**, or about €2,300 in contribution margin.
- **Delay cost to publishers:** about **€13,300 in delayed earnings**. That is their money, and it shapes whether they trust us.
- **Churn is the bigger number.** If 20% of affected publishers leave before fixing the file, that's 10 publishers × €140 × 12 months ≈ **€16,800 of yearly contribution margin lost from each monthly cohort.**
- **Support cost:** 50 tickets × about 30 minutes each.

Two distinctions to keep:

- **Advertiser spend isn't "lost."** Advertisers spend it on other inventory, and their returns don't depend on us. What's lost is the publisher's earnings and our share of them.
- **No player rewards here.** This journey has no rewarded-ad component, so player rewards don't appear in the calculation. Don't mix them in just to make the number bigger.

### 5. Compare options by impact, confidence and effort

| Option | Impact | Confidence | Effort |
|---|---|---|---|
| A. Change "You're live!" to "Your tag works. Buyers are verifying your ads.txt," with a link | Small to medium: less confusion and fewer tickets | Medium | Hours |
| B. Daily internal check of new publishers plus an email with the exact line to fix | Medium | Medium to high if H1 holds | Days |
| C. In-product ads.txt status with a line-by-line diff | Medium to high | Depends on B's result | Weeks |
| D. CMS plugins that write the file automatically | High for covered CMSs | Low until we know which CMSs are common | Months |

My recommendation to the product owner: A plus B as an experiment, with C decided on B's evidence. Sales may want a "revenue booster" feature instead. That's a legitimate competing bet. I'd lay both out on the same terms and leave the ordering to the product owner.

### 6. A small experiment with success and stop criteria

**Proposed setup (four weeks):**
- A script runs daily and checks every publisher approved in the last 14 days against the expected line (our domain, their account ID, DIRECT).
- Flagged publishers get an email with the exact line and what's wrong ("found on www only," "account ID differs").
- Option A's copy change ships at the same time.

**Comparison:** the previous four cohorts. It's a weaker design than a randomized holdout. But deliberately withholding help from publishers who are losing money is a choice for product, and perhaps legal, to make, not for QA. A middle ground is to randomize only the message format: a generic reminder versus the exact diff.

**Metrics:**
- **Primary:** the share of new publishers with a valid ads.txt by day 3, and the median days to the first €10 of publisher earnings.
- **Secondary:** ads.txt tickets per 100 onboarded publishers.
- **Guardrails:** the checker's false-positive rate (audit every flag by hand in week 1), plus complaints and unsubscribes.

**Success:** median days to the first €10 drops from about 9 to 4 or fewer, *and* ads.txt tickets halve.

**Stop or rethink:**
- If publishers who fixed their file show no rise in bid-response rate within 7 days, H1 isn't the main cause. Stop the outreach and look again at H2 to H5.
- If more than 5% of flags in week 1 are false, pause the emails and fix the checker. Telling a publisher that a correct file is wrong does real damage to trust.

### 7. If the checker gets built, how would I test it?

These test ideas come from the spec and from real hosting behaviour:

- **Redirects:** apex to `www`, chains within the domain, one hop to an outside domain (allowed), and a second outside hop (an error).
- **Errors:** a 404 versus a 5xx on a file that previously worked.
- **Soft 404:** a CMS that returns an HTML page with HTTP 200 must not be read as a valid file.
- **robots.txt:** a file that blocks the crawler.
- **Parsing:** byte-order marks, CRLF line endings, comments, `direct` in lowercase (the spec makes the field case-insensitive), extension fields after `;`, and `subdomain=` declarations.
- **IDs:** check the account ID against sellers.json and the ID in bid requests, not against what the onboarding screen displays.
- **Timing and wording:** the check must not claim that buyers have already re-crawled the file, because their caches may hold the old version for days.

### 8. What I'd say in the meeting

> "I've been digging into the 'no revenue' tickets. Here's what I can show: 80 of 200 new publishers earned under €1 in week one while their tags were working. In a sample of 30, ads.txt problems look like the biggest single factor, but consent and floors are in there too, and I haven't ruled out that our own generated line has the wrong ID. That's the first thing I'd check. Rough cost: a few thousand euros of platform revenue a month, more if these publishers churn. I'm not asking for a validator. I'm asking for a two-day check of our own IDs and a four-week experiment with clear stop criteria. Where that ranks against the other work is your call."

If support pushes back ("publishers should read the docs"), agree with the part that's true: some of it *is* publisher error. Then ask whether the product makes the error easy to make and hard to notice. "You're live!" answers that question for us.

### Weak answers interviewers hear

- "Build an ads.txt validator." That's a solution before a cause.
- "It's user error, so not our problem."
- Treating 30 tickets as representative of 80 silent and noisy publishers.
- Reporting lost advertiser spend as lost revenue, or quoting one undefined "revenue" figure.
- Claiming a competitor gap without checking what competitors already offer.
- QA deciding the priority, or presenting a correlation as the cause.

### Something to practise: an opportunity brief

Pick one stalled journey in a product you know and write a one-page brief:

- the observation with numbers
- ranked hypotheses
- evidence for and against each
- definitions of the metrics, including which revenue line moves
- the experiment, with success, stop and guardrail criteria
- the decision you're asking for, and who owns it

This is everyday QA work. It's also the kind of artifact product owners produce in many organizations, though what the role involves varies by company.

---

### Follow-up questions

**1. The experiment worked: ads.txt is fixed by day 3. But 60 days later, cohort platform revenue is flat. What now?**
Check whether the faster start simply moved earnings earlier without keeping more publishers. Look at retention and earnings at day 60 and day 90, not just at the first €10. The fix may still be worth keeping for support cost and trust. But then the case is "lower cost and better experience," not "more revenue," and it should be presented that way.

**2. An account manager worries that the checker will tell a large publisher their ads.txt is "wrong" when it's actually fine. How do you reduce that risk?**
- Run the checker silently against established, earning publishers first. Their files are known to work, so every flag there is a false positive to investigate.
- Use wording like "we couldn't find…" rather than "your file is wrong."
- Show the exact URL, HTTP status and redirect chain the checker saw, so the publisher can verify it.

---

## Sources

- [IAB Tech Lab, ads.txt Specification v1.1 (GitHub)](https://raw.githubusercontent.com/InteractiveAdvertisingBureau/Supply-Chain-Validation/main/ads.txt%20v1.1.md): the record format (domain, account ID, DIRECT/RESELLER), the requirement that the account ID match `publisher.id`, the redirect and subdomain rules, 404 versus other errors, and the 7-day default cache. Used to define "correct," to frame the competing hypotheses and to derive the checker's test ideas.
- [IAB Tech Lab, sellers.json specification (GitHub)](https://raw.githubusercontent.com/InteractiveAdvertisingBureau/Supply-Chain-Validation/main/sellers-json.md): `seller_id` is "the same ID that appears in an ads.txt file." This supports H5, the possibility that the mismatch is on the platform's side.
- [Google Display & Video 360 Help, Authorized Digital Sellers](https://support.google.com/displayvideo/answer/7509551): one major buyer blocks undeclared sellers and empty SupplyChain objects. This is the mechanism behind H1 and the reason ads.txt problems cost revenue.
- [Google AdSense Help, fixing ads.txt issues](https://support.google.com/adsense/answer/12171612?hl=en): AdSense already shows "Not found" and "Unauthorized" statuses with "Check for updates," and warns that updates can take days, or up to a month for low-traffic sites. Used to check the competitor's existing functionality and the timing gap.
- [Google Ad Manager Help, Declare authorized sellers](https://support.google.com/admanager/answer/7673979): Google's crawler re-fetches about every 24 hours and handles 404s in its own way. This shows that buyer behaviour can differ from the spec's defaults.
- [Satisfice, Heuristic Test Strategy Model v6.3 (James Bach)](https://www.satisfice.com/download/heuristic-test-strategy-model): the HTSM's split into product factors, project elements and quality criteria shaped the investigation here. The problem was treated as a question about value to a publisher across several factors (setup, timing, clarity), not as a single pass/fail check.
- [DevelopSense, HTSM overview (Michael Bolton)](https://developsense.com/htsm): its framing that quality is assessed and reported as a story, not verified, is the stance behind presenting "likely the largest single cause" rather than a verdict.
