# QA Thinking — Day 65

## The Publisher Who Shipped and Earned Nothing: Following an SDK Integration Journey From "Test Ads Work" to a First Payout

Most product-improvement lessons start with a player clicking something. Today's starts with a different user: a small game studio that integrated an ad SDK, shipped its game, and two weeks later was still looking at a revenue dashboard showing €0.00.

The scenario is hypothetical. It's an invented rewarded-video platform that I'll call "the platform", and every number below is made up so the calculations can be shown. The investigation pattern is real, though, and it fits any product where the first user is a developer integrating your SDK or API: payments SDKs, analytics SDKs, identity providers, sports-data feeds.

Today's lesson has two goals:

1. **QA view:** find out what actually happens between "the SDK is installed" and "the publisher gets paid", and where that journey quietly breaks.
2. **Product Owner view:** turn what you find into a ranked opportunity, a small experiment, and a decision rule, while leaving prioritization with the PO.

---

## 1. Why this journey is easy to miss

A typical SDK test suite checks things like these: the SDK initializes, an ad loads, the reward callback fires, and the impression event reaches the pipeline. All of them can pass while publishers still earn nothing, because many of the steps that decide whether money flows happen **outside your code**:

- The publisher's **release build** may still be in test mode.
- The publisher's **developer website** has to publish a correct `app-ads.txt` file, and the **store listing** has to point to that website.
- Demand partners **crawl** that file on their own schedule.
- Revenue reporting has its own **data-freshness delay**.

James Bach's [Heuristic Test Strategy Model (v6.3)](https://www.satisfice.com/download/heuristic-test-strategy-model) helps here if you treat it as a set of questions rather than a checklist:

- **Product factors → Operations.** Who are the users, and what is their environment? Here the user isn't a player. It's a two-person studio with no ad-ops specialist, working from a Unity export and a WordPress site. *Common use*: copy the sample code, which includes test IDs. *Disfavored use*: ship the sample code unchanged.
- **Quality criteria → Installability, and Development (supportability, testability).** For an SDK business, installability matters for revenue. If a publisher can't tell whether the integration is production-ready, the product is hard to install, even when every API call works.
- **Project elements → Customers and Information.** Who can tell you what really happens after launch? Usually support and partner managers. Their ticket history is test data.

HTSM is useful here because it makes you name the user and the environment before you choose checks. If you never ask "who installs this, and where?", your suite will keep proving that the SDK works on your own machine.

---

## 2. Map the journey before choosing an improvement

Map stages and evidence, not features. For each stage, ask: **what does the publisher believe, what is actually true, and where would we see the difference?**

| # | Stage | Publisher believes | What must actually be true | Where QA can see it |
|---|---|---|---|---|
| 1 | Account + app + ad unit created | "I'm set up" | Ad unit IDs exist and are tied to the right app/platform | Dashboard API, config DB |
| 2 | SDK integrated, test ads show | "Integration works" | Test mode is **only** active on test devices or debug builds | SDK init payload: `test_mode`, build type |
| 3 | App published to store | "I'm live" | Store listing has a developer website URL; app ID linked in the dashboard | Store metadata fetch, dashboard linkage |
| 4 | Authorized-seller file verified | (usually unaware this exists) | `app-ads.txt` exists at the developer domain's root, contains the platform's entry, and has been crawled | Crawler status table, crawl timestamps |
| 5 | First live paid impression | "Money is coming" | Live requests get filled by real demand; reward still delivered | Request/fill logs by app, first-paid-impression timestamp |
| 6 | Earnings visible | "I can see what I earned" | Reporting pipeline has processed the day; estimated vs. finalized is clear | Report freshness metadata |
| 7 | First payout | "I got paid" | Threshold reached, tax/payment profile complete | Payout ledger |

Stage 4 is the one testers miss most often, so it needs a little domain background.

**Domain primer: `app-ads.txt`.** This is an IAB Tech Lab standard, an extension of ads.txt for apps. The app's developer publishes a plain-text list of the ad systems authorized to sell its inventory, hosted at the root of the developer website named in the app-store listing. Each record names the ad system's domain, the publisher's account ID in that system, the relationship (`DIRECT` or `RESELLER`), and an optional certification authority ID. The record format comes from the IAB [ads.txt 1.1 specification](https://raw.githubusercontent.com/InteractiveAdvertisingBureau/Supply-Chain-Validation/main/ads.txt%20v1.1.md). Buyers use the file to avoid inventory sold through unauthorized channels, so it is an anti-fraud control.

Google's [AdMob app-ads.txt help page](https://support.google.com/admob/answer/9363762) shows how many places this can go wrong in practice:

- the developer website must be linked in the store listing (on the App Store, in the marketing URL field);
- the crawler uses the hostname of that URL and looks up to one subdomain level, excluding `www.` and `m.`;
- redirects are allowed;
- verification can take up to 24 hours, and so can store-listing changes.

**Note:** these are AdMob's rules, not universal rules. Use them as a verified example of how one major platform behaves, and check each demand partner's own documentation for its rules.

For stage 2, Google's [test ads guide](https://developers.google.com/admob/android/test-ads) is direct about the stakes. Use test ads during development so you can click them without charging advertisers; clicking too many live ads risks your account being flagged for invalid activity. And before release, replace the demo ad unit IDs and remove the code that sets test device IDs. In other words, a major platform documents "test configuration shipped to production" as a known failure mode.

---

## 3. Two perspectives on the same funnel

Suppose a hypothetical funnel query shows:

> Of 1,200 apps that called SDK init for the first time in Q3, **41%** never recorded a live paid impression within 14 days of their first production-build init.

A QA engineer and a product thinker read that same line differently:

| QA asks | Product thinking asks |
|---|---|
| What exactly counts as "production build"? Is the denominator right? | Who are these publishers, and what were they trying to achieve? |
| Is "no paid impression" a measurement artifact, for example reporting lag or a missing join? | How many of them matter to the business, and how much? |
| Which stalls can I reproduce, and which only appear in the field? | Is this one opportunity or several different pains? |
| What evidence would show a cause, rather than a correlation? | What is the smallest thing we could try, and how would we know it helped? |

You need both. Without the QA questions, the team optimizes a metric that may be counting the wrong thing. Without the product questions, the team fixes the most reproducible bug instead of the pain that costs the most publishers.

---

## 4. Worked opportunity note (all evidence hypothetical)

### 4.1 Affected user and goal

**User:** independent mobile game studios with fewer than 5 people, integrating the rewarded-video SDK for the first time, without an ad-ops specialist.
**Goal:** start earning ad revenue from their released game without degrading their players' experience, and know it's working within days rather than weeks.

### 4.2 Observations, hypotheses, verified causes, kept separate

A common failure is to write "publishers are failing because of app-ads.txt" when you have only shown that some stalled apps lack the file. So label every statement:

| ID | Statement | Type | Evidence |
|---|---|---|---|
| O1 | 41% of first-time apps had no live paid impression within 14 days | **Observation** (pending denominator check) | Funnel query v2; QA checked that the "first production init" definition excludes emulator traffic |
| O2 | 23% of support tickets from new publishers in Q3 are tagged "no live ads" or "revenue zero" | **Observation** | Ticket export; tags applied by support, not audited |
| O3 | In a random sample of 60 stalled apps: 19 sent `test_mode=true` from release builds; 21 had no verified `app-ads.txt`; 14 had under 50 daily active users; 9 had none of these signals (some had more than one) | **Observation** from QA audit | Audit sheet with app IDs, SDK init payloads, crawler status |
| H1 | Shipping test configuration is a main cause of stalls | **Hypothesis** | Consistent with O3; not yet shown that removing it produces earnings |
| H2 | Missing `app-ads.txt` reduces fill enough to look like zero | **Hypothesis** | Plausible given the buyer-side purpose, but how much it matters depends on our demand partners' rules |
| H3 | Some "stalls" are reporting lag: earnings exist but aren't shown yet | **Hypothesis** | 3 of the 9 unexplained apps had paid impressions in raw logs not yet in the dashboard |
| V1 | Release builds made with the platform's Unity sample project keep the test-device list, because the sample sets it in a script that isn't excluded from release builds | **Verified cause** (for that path only) | Reproduced on two devices with a clean release build; SDK init payload captured; dev confirmed the code path |

V1 is the only verified cause, and it covers one integration path. The note should say exactly that.

### 4.3 Frequency and impact

- **Reach:** from O3, roughly a third of stalled apps show the test-mode signal and about a third show the `app-ads.txt` signal. Extrapolated to the Q3 cohort that's about 150–165 apps each, but with a sample of 60 those are rough estimates.
- **Severity for the publisher:** total. Zero revenue, and they may uninstall the SDK.
- **Severity for the platform:** lost supply. Some apps would never have earned much anyway (the 14 with under 50 DAU), which is an alternative explanation that shrinks the real opportunity.

### 4.4 Alternative explanations to rule out before building anything

1. **Tiny apps.** No traffic, no revenue, and no onboarding fix changes that. Exclude apps under a DAU threshold from the primary metric, or report them separately.
2. **Reporting lag (H3).** If earnings exist but appear late, the fix is to communicate data freshness, not to change onboarding.
3. **Regional demand.** Low fill in some markets could look like a stall. Check fill rate by country before blaming setup.
4. **Measurement bug in the funnel.** Example: the "first production init" timestamp resets on SDK upgrade. QA owns checking this, because the metric itself can be tested.

### 4.5 Separate opportunities from solutions

Teresa Torres's [opportunity solution tree](https://www.producttalk.org/2023/12/opportunity-solution-trees/) defines an opportunity as an unmet customer need, pain point, or desire, and a solution as something you offer to address it. Her test for a solution in disguise: if there's only one way to address it, it's probably a solution. Applied here:

| Opportunity (pain) | Candidate solutions (many per opportunity) |
|---|---|
| **OP-A:** "I can't tell whether my integration is production-ready before I ship." | SDK logs a loud warning when test mode is on in a release build · dashboard readiness checklist · fix the Unity sample · pre-launch email |
| **OP-B:** "After launch, I can't tell why I'm earning nothing." | Per-app diagnostics panel (test mode seen? `app-ads.txt` verified? fill by country?) · support macro with the same checks |
| **OP-C:** "I don't know when my earnings are real." | "Estimated, updated through HH:MM UTC" label · finalized-vs-estimated split |

"Build a readiness dashboard" is a solution. Putting it in the opportunity column would hide the cheaper options, such as fixing the sample project.

### 4.6 Compare opportunities, then estimate effort on solutions

Torres deliberately leaves effort out when comparing *opportunities*, because a pain that looks expensive may have a cheap solution. So compare the pains on reach, severity, and confidence, and estimate effort only for candidate solutions. This is a QA-drafted input for the PO, not a ranking decision:

| Opportunity | Reach (Q3 cohort, est.) | Severity | Confidence | Notes |
|---|---|---|---|---|
| OP-A | ~150–200 apps | Total revenue loss | **Medium–high**: V1 verified for one path | Has a cause we can fix |
| OP-B | ~165 apps (`app-ads.txt`) + unknown | Total or partial | **Medium**: H2 unverified for our demand mix | Depends on partner rules |
| OP-C | Unknown; 3/60 in sample | Low (money arrives, trust suffers) | **Low** | Needs ticket analysis first |

| Solution (for OP-A) | Effort (team's estimate) | Risk |
|---|---|---|
| Fix the Unity sample project | Hours | Only helps future integrations |
| SDK warning in release builds | ~1 sprint | False positives on legitimate QA builds; log noise |
| Dashboard readiness check | 2–3 sprints | The check itself can be wrong (see §5) |

### 4.7 Look at what already exists before claiming a gap

Before proposing "diagnostics no one offers", check both your own product and comparable ones:

- **Your own product:** in this hypothetical, the dashboard *already* shows an `app-ads.txt` status. It's three clicks deep under App settings, and it says "Not found" during the first 24 hours even when the file is correct. That's a findability and messaging problem, not a missing feature.
- **A comparable product:** Google's AdMob has [Ad inspector](https://support.google.com/admob/answer/13063114), an in-app overlay that runs on registered test devices. It shows SDK request logs and the mediation waterfall, lists adapter status, and offers single-ad-source testing, which expires after 60 minutes and requires a force restart. AdMob also shows `app-ads.txt` verification status in the account and has a "Check for updates" action ([help page](https://support.google.com/admob/answer/9363762)).

So "debugging tools for integrators" isn't new. The possible gap is narrower: a **release-build readiness signal** that catches test configuration shipped to production. Even that claim should be checked against current competitor documentation before anyone presents it as differentiation.

### 4.8 Smallest useful experiment

Don't start with the dashboard. Run two cheap steps in order.

**Step 0, a fix that needs no experiment:** fix the Unity sample project (V1). It's a verified defect. Ship it and track it as a bug fix, not as a hypothesis.

**Step 1, a four-week concierge experiment for OP-A and OP-B:**
- **Population:** apps that make their first release-build init during the window, excluding apps under 50 DAU on day 3.
- **Randomization:** by publisher account, 50/50.
- **Treatment:** on day 2 after first release-build init, an automated check runs (test mode seen in release build? `app-ads.txt` verified after 48 h? store website linked?). If something fails, the publisher gets one specific email: what we saw, why it matters, and the exact fix.
- **Control:** current onboarding emails.
- **What we're not building yet:** dashboard UI. A script plus an email template is enough to learn whether specific, timely diagnosis changes behavior.

**Power caveat:** with maybe 300–400 eligible apps in four weeks, only a large effect will be distinguishable from noise. Agree in advance that this is a directional test and what result would count as "large".

### 4.9 Primary outcome and guardrails

**Primary outcome (product outcome):** % of eligible apps with ≥1 live paid impression within 14 days of first release-build init.

**Revenue is measured too, and it's a hypothesis, not the goal.** Define each money term separately, because they move differently. One hypothetical publisher-day:

| Term | Definition | Example |
|---|---|---|
| Advertiser spend | What advertisers pay for impressions on this app | 20,000 rewarded impressions at €12.00 CPM → **€240.00** |
| Platform revenue | Platform's share of spend (hypothetical 30% take rate) | €240 × 0.30 = **€72.00** |
| Publisher earnings | Publisher's share | €240 − €72 = **€168.00** |
| Publisher eCPM | Earnings per 1,000 impressions, from the publisher's view | €168 / 20,000 × 1,000 = **€8.40** |
| Player rewards | In-game currency granted per completed view; a cost to the publisher's game economy, **not** cash from the platform | 20,000 × 50 coins |
| Contribution margin (platform) | Platform revenue minus variable costs for this supply | €72 − €4 serving − €1 payment/FX − €3 support = **€64.00** |

**Why contribution margin is here:** if the experiment increases activation but each newly activated app produces two support tickets, platform revenue rises while margin may not.

**Guardrails** (each with a threshold agreed before the experiment starts):
- **Fraud:** invalid-traffic rate on newly activated apps must not exceed the baseline for comparable new apps. If the onboarding pushes low-quality apps live faster, advertisers pay for it.
- **Advertiser outcomes:** post-install conversion rate or ROAS on campaigns delivering to new supply must not drop, and should be segmented so new inventory can be compared.
- **Support burden:** tickets per treated publisher must not rise, given the emails might confuse people.
- **Player experience:** the publisher's day-7 retention must not drop. This is a weak signal, because our email doesn't touch players, but publishers who suddenly see revenue sometimes add aggressive ad placements.
- **False diagnosis rate:** % of "you have a problem" emails sent to publishers whose setup was fine. QA can measure this directly (§5).

### 4.10 Decision rule, written before results arrive

- **Continue** (fund the dashboard readiness check): treatment beats control by ≥8 percentage points on the primary outcome, guardrails hold, false-diagnosis rate stays below 5%.
- **Revise:** the effect is positive but small, *or* most of the effect comes from one check, for example test mode only. Then build only that check, inside the SDK.
- **Stop:** no difference, or the false-diagnosis rate exceeds 5%. Specific diagnosis isn't the bottleneck, so look at OP-C or demand-side causes instead.

The PO owns the decision and the order. QA's job is to make sure that when the decision is made, nobody is guessing about what the numbers mean.

---

## 5. What QA can do now: the readiness check is itself a product that can be wrong

If the team builds any automated diagnosis, its false positives become a new support problem. These are test ideas for the check's **oracle**, mostly taken from the documented crawler behavior above:

**Test mode detection**
- Release build with test device IDs set → must flag.
- Debug build on a test device → must **not** flag.
- Internal QA build signed for release, intentionally in test mode (a legitimate use) → is there an allowlist? Who maintains it?
- An SDK version too old to report `test_mode` → "unknown", not "pass".

**`app-ads.txt` verification**
- File correct but younger than the 24 h crawl window → "pending", not "missing".
- Store URL `https://www.studio.example/games` → crawler should use the hostname, with `www.` handled per the partner's documented rule.
- Developer URL on a deeper subdomain than the crawler supports → specific message, not a generic failure.
- Redirect from http to https, and to a different domain → check behavior against each partner's documented rules.
- File has a UTF-8 BOM, CRLF line endings, comment lines, trailing whitespace, uppercase `DIRECT`/lowercase `direct`.
- Correct domain but wrong publisher account ID (a very common copy-paste error).
- Entry present as `RESELLER` where `DIRECT` is expected.
- Store listing updated, but the store change hasn't propagated yet (also up to 24 h in AdMob's case).

**Message quality** (supportability)
- Does each failure message say what we observed, when, and what to change? "app-ads.txt not verified" with no timestamp produces a support ticket.

**Mock versus real.** Run the crawler checks against a local fake web server for the file-format cases. Run *at least one* end-to-end check on a real test domain and a real (test) store listing, because only that shows real crawl timing. Keep the two kinds of evidence in separate reports.

---

## 6. One PO responsibility to practise this week

**Co-run three publisher interviews with your PO.** Pick publishers from the stalled cohort, including at least one from the "none of the signals" bucket. You take notes and the PO leads, or the reverse. Ask about the journey, not the feature:

- "Walk me through the day you shipped. What did you check before release?"
- "When you saw €0, what did you think was happening? What did you try?"
- "How did you know when it was working?" (Or: "How would you have known?")
- Avoid "Would you use a readiness dashboard?" People reliably say yes to hypothetical features.

Then bring one artifact to the PO: the opportunity note above, updated with what the interviews confirmed or contradicted. Offer it as **input to backlog ordering**, not as a ranking. Saying "here's what the evidence supports and how confident I am" builds trust. Saying "this should be next sprint" puts the PO's decision in your hands.

**Career connection:** this investigation draws on skills from several roles. Auditing SDK payloads and writing the crawler test harness is SDET work. Understanding crawl timing, data freshness, and how a release build differs from a debug build is DevOps and platform thinking. Writing an opportunity note with a decision rule is product ownership practice. You don't need a new title to start practising all three.

---

## 7. Challenge (60–90 minutes)

Choose a developer-facing integration journey you know or can explore. It can be your product or a public one: a payments SDK sandbox, an analytics SDK, a sports-data API trial, a smart-meter data-access portal.

1. **Map 5–7 journey stages** using the table format from §2. For each stage, write down at least one thing that must be true *outside your code*.
2. **Find one stage where "it works in test" and "it works for real" can differ.** Write down the exact signal that would distinguish them, such as a field, log line, or status.
3. **Write a one-page opportunity note** with the §4 headings. Label every statement as Observation / Hypothesis / Verified cause. If your evidence is invented, mark it *hypothetical*.
4. **Check one existing capability.** Name one comparable product and link the specific documentation for the capability you compare against.
5. **Write the decision rule** (continue / revise / stop) with numeric thresholds *before* imagining any results.

**Completion evidence:** a document with the journey table, a labelled evidence table containing at least six rows, one cited competitor capability, and a decision rule. **Checkpoint:** could your PO read the note and tell, without asking you, which statements you have *proven* and which you only *suspect*? If not, revise the labels.

---

### Sources

- James Bach, [Heuristic Test Strategy Model v6.3, Satisfice](https://www.satisfice.com/download/heuristic-test-strategy-model): product factors (Operations), quality criteria (Installability, Development), project elements (Customers, Information)
- Teresa Torres, [Opportunity Solution Trees, Product Talk](https://www.producttalk.org/2023/12/opportunity-solution-trees/): opportunity vs. solution, product vs. business outcomes, why effort is judged at the solution stage
- Google AdMob Help, [Set up an app-ads.txt file for your app](https://support.google.com/admob/answer/9363762): developer-website requirement, hostname and subdomain crawling, 24-hour verification
- Google for Developers, [Enable test ads (Android)](https://developers.google.com/admob/android/test-ads): invalid-activity risk, demo ad unit IDs, removing test configuration before release
- Google AdMob Help, [Ad inspector](https://support.google.com/admob/answer/13063114): SDK request logs, mediation waterfall, adapter status, single-ad-source testing
- IAB Tech Lab, [ads.txt Specification v1.1 (GitHub)](https://raw.githubusercontent.com/InteractiveAdvertisingBureau/Supply-Chain-Validation/main/ads.txt%20v1.1.md): record format used by app-ads.txt
- Ministry of Testing, [Glossary: User journey](https://www.ministryoftesting.com/software-testing-glossary/user-journey)
