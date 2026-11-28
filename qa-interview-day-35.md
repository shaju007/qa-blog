# QA Interview Q&A — Day 35

## Question: Six weeks ago you reported that some advertiser conversions get counted twice. Triage marked it "Major — reporting only" and set it aside. This week an advertiser's automated bidding overspent and they want a credit. In the incident review, the VP turns to you: "QA knew about this. Why didn't you escalate?" What do you say?

*The scenario is invented. The platform, its rules, the numbers and the people are all hypothetical.*

**Setting:** A self-serve ad platform accepts conversions from two places: a browser tag on the advertiser's site and a server-to-server conversions API. It is supposed to deduplicate them by `order_id` + `event_type` inside a 24-hour window. You found that the window starts from *ingest time*. So if an advertiser uploads its server events in a nightly batch and they land more than 24 hours after the tag event, the platform counts them again. Your bug report had clean repro steps, a sample payload and a screenshot of the conversions report showing the inflated count. Triage said: "Only a few advertisers batch-upload, and it's only the dashboard number. Major, next quarter."

What nobody traced, you included: the automated target-CPA bidder (CPA = cost per acquisition) reads the same conversions table as the dashboard.

## Answer

### What the question is really testing

The VP's question has a trap on each side. One is defensiveness: "I filed it, triage deprioritised it, not my problem." The other is self-punishment: "You're right, I should have pushed harder." Both make the meeting about blame, and neither stops the next incident.

A strong answer does three things:

1. It states what you knew and what you reported, using facts from the ticket history.
2. It owns the actual gap honestly. Usually that gap isn't "I didn't shout loud enough." It's "my report didn't connect the symptom to the consequence."
3. It moves the discussion to the system that let a money-affecting bug get labelled "reporting only" and then never get looked at again.

The Google SRE book describes blameless postmortems as focused on contributing causes "without indicting any individual or team." That cuts both ways. The VP shouldn't single you out, and you shouldn't blame the triage group.

### What to say in the meeting (about 90 seconds)

> "Here's the timeline from the ticket. I filed it on 14 October with repro steps and a payload. It was triaged on the 16th as Major, reporting-only, and deferred. Nobody touched it again until this incident.
>
> The honest gap on my side: my report described the *symptom*, a duplicated count on the dashboard. It didn't say what the number *drives*. I didn't check whether bidding, pacing or billing read the same table. If I had, the title would have been 'Target-CPA bidding optimises on duplicated conversions for batch-upload advertisers', and I think triage would have decided differently. That's on me, and I've changed how I write reports that touch shared data.
>
> To 'why didn't you escalate': escalating louder with the same information wouldn't have helped. Triage made a reasonable call on what was in front of them. What I'd like us to look at is why a deferred bug had no condition for revisiting it. Batch-upload adoption went from 3 advertisers to 31 in those six weeks, and nothing in our process noticed."

What this does:

- It takes responsibility for something you control: what your report said.
- It respects that triage, not QA, decides priority.
- It turns "escalate" into a better question: *escalate to whom, with what new evidence, and triggered by what?*

### Why "the report described the symptom" is the right thing to own

James Bach says a bug report needs "an unbroken chain of reasoning that spans 'this is a problem that matters' back to 'this exists.'" Your report proved *this exists* very well. Its link to *matters* stopped at "the dashboard is wrong."

Cem Kaner's bug advocacy material treats a report as a sales case: motivate the person who will fix it, and answer their objections before they raise them. One technique he recommends is follow-up testing to find out whether the bug is *more serious or more general* than it first looks. Here, that follow-up would have been one question: **who reads `conversions_deduped`, and what decisions do they make with it?**

Asking that is not "escalating." It's finishing the investigation.

### Evidence to bring or request

- **Ticket and triage history**, with timestamps. Facts, not memory.
- **Data lineage** for the conversions table: dashboard, bidder, budget pacing, invoices, advertiser exports. Was any of this documented anywhere triage could have seen it?
- **How exposure changed over time**: number of batch-upload advertisers per week, and the duplicate ratio per advertiser. The question to answer is when the risk actually grew.
- **Blast radius now**: which other advertisers had bidding affected, not only the one who complained.
- **What the dedup rule is *supposed* to be.** Ingest-time windows are a product decision, not just a coding detail. Meta's Conversions API, for example, documents dedup keys (`event_id` + `event_name`) and a 48-hour window explicitly, and says server events aren't discarded when no matching browser event arrived in that window. Our hypothetical platform needed the same clarity about its own rule.

### Get the money straight before anyone says "it's only €8,000"

Illustrative numbers for one advertiser over three weeks:

| | Value |
|---|---|
| Advertiser spend | €48,000 |
| Conversions the bidder saw | 2,400 → CPA looks like €20 (target €25), so it bid *up* |
| Real conversions | 1,600 → real CPA €30 |
| Advertiser's claim | At €25 for 1,600 conversions they'd have paid €40,000 → asks for €8,000 credit |
| Platform revenue on that spend (hypothetical 30% after publisher payouts) | €14,400 |
| Publisher earnings | €33,600, already paid for impressions that really happened |

A credit usually comes out of the **platform's margin**. It isn't clawed back from publishers. So the cost to the platform is more than half of the revenue earned on this account, before counting the other affected advertisers and the trust cost.

"Reporting only" hid all of this. Saying it in these terms is how you communicate risk without claiming authority you don't have.

### Changes worth proposing (QA proposes; the team decides)

1. **Add a "Consequence chain" field to bug reports for shared data.** What reads this data, and what decision does it drive? It's fine to write "unknown — need lineage check," but the field must be filled in.
2. **Severity guidance:** nothing that feeds bidding, pacing, billing or payouts can be labelled "reporting only" without the owner of that consumer agreeing.
3. **Treat deferral as a recorded risk acceptance.** Record who accepted it, what assumption it rests on ("few advertisers batch-upload"), and a trigger that reopens it ("more than 10 batch advertisers" or "duplicate ratio above 2% for any account").
4. **Add a monitor:** the ratio of deduplicated to raw conversions per advertiser, with an alert. This turns a one-time finding into ongoing observation.
5. **For yourself:** re-check your own deferred bugs regularly to see whether their assumptions still hold. When the evidence changes, raising it again is advocacy, not nagging.

### Weak answers interviewers hear

- **"I filed it; prioritisation isn't my job."** True about authority, but it gives up on informing the decision.
- **"I should have escalated to the VP."** With the same evidence, that's noise. Next time it's the tester who cries wolf.
- **"Triage got it wrong."** Hindsight bias. They decided on the information they had.
- **"We need a rule that QA can block deferrals."** That moves authority without fixing the information gap.
- **Treating the €8,000 credit as the whole cost.** It ignores platform margin, other affected accounts, and lost advertiser confidence in automated bidding.

### Follow-up questions

**1. "Suppose you *had* traced it to the bidder, raised it again, and were still told to defer. Then what?"**
You make sure the decision is explicit and recorded, with the person who owns the bidder present. You offer a cheap mitigation, such as excluding batch-upload accounts from automated bidding or warning those advertisers. Then you stop pushing until a trigger fires. Deciding to accept a risk you've explained clearly is their right.

**2. "How do you tell advocacy from nagging?"**
Count the *new* information. Raising the same evidence again is nagging. New exposure, a newly found consumer of the data, or a customer report is advocacy. Kaner's material also notes that customers reporting the same bug again is what often moves a deferred one.

**Practice artifact:** Take one of your own open "Major/Minor, deferred" bugs that touches shared data. Write a five-line consequence chain for it: data → consumer → decision → user or money effect → trigger that should reopen it. Bring it to the next triage only if the chain shows something triage didn't know.

## Sources

- [James Bach, "Unclogging the Bug Pipeline" (Satisfice)](https://www.satisfice.com/blog/archives/487131): the source of the "unbroken chain of reasoning" from *exists* to *matters*. I used it to show which link was missing in this report.
- [Cem Kaner, "Bug Advocacy" slides (Quality Week 2002, SlideShare)](https://www.slideshare.net/slideshow/bugadvocacy/9728390): a report as a sales case (motivate the fixer, answer objections), follow-up testing to show a bug is more serious or more general, and checking "no customer impact" claims with other people. This underpins what to own and what to change.
- [Google SRE Book, Chapter 15: Postmortem Culture](https://sre.google/sre-book/postmortem-culture/): blameless reviews focused on contributing causes rather than individuals. It frames how to answer the VP without being defensive or blaming triage.
- [Meta for Developers, "Handling Duplicate Pixel and Conversions API Events"](https://developers.facebook.com/docs/marketing-api/conversions-api/deduplicate-pixel-and-server-events): a real, documented example of browser/server dedup keys and a 48-hour window. I used it only to show that dedup rules are explicit product rules worth specifying and testing. The platform in this scenario is hypothetical and works differently.
