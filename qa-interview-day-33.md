# QA Interview Q&A — Day 33

## Question: A developer messages you: "Can you stop filing tickets on the reconciliation work until Thursday? I know it's half-built, and every ticket you open shows up on the bug dashboard my manager reviews." What do you do?

*This is an invented scenario. The product, numbers and team setup are made up for illustration.*

**Context:** You test a retail-media advertising platform. A developer is building a new **spend-reconciliation job**. Each month it compares the impressions the ad server logged with the amounts in the billing ledger. It flags discrepancies and produces the figures for advertiser invoices. The first real invoice run is on the 1st of next month. Thursday leaves three working days before that run.

Since Monday you have opened six tickets against the work. Two were about things the developer had not built yet. The team's dashboard counts open bugs per assignee, and the engineering manager reviews it every week.

---

## Answer

### The short version

I agree to stop opening tickets for known gaps in unfinished work. I don't agree to stop telling people about problems. Some findings will still get a ticket straight away: anything outside their unfinished work, anything another team depends on, and anything already affecting real money or data. I'd suggest we change where findings go, not whether they're shared. I'd also raise the dashboard as a separate problem, and I'd do that with the developer, not about them.

A weak answer picks a side: "Process says every bug gets logged" or "Sure, I'll wait." The request actually bundles three separate problems, and each one needs a different response.

### Separate the three problems inside the request

1. **Noise.** Two of my six tickets described things the developer already knew were unbuilt. Those tickets told them nothing new, and they cost them time to read, comment on and close. That complaint is fair.
2. **Measurement.** The dashboard turns my findings into a judgment about their performance. That pressure is real. It is also a team problem, not something the two of us can fix privately.
3. **Timing.** "Wait until Thursday" means the developer gets no feedback during the days when feedback is cheapest. With the invoice run on the 1st, a problem found on Thursday has three days to be fixed. The same problem found today has six.

James Bach describes bug reporting as a pipeline with several stages. A real problem must be produced, observed, understood and checked against an oracle (a reliable way to tell whether a result is right). Then it has to reach someone who thinks it matters, and every stage can block a good bug ([Unclogging the Bug Pipeline](https://www.satisfice.com/blog/archives/487131)). Here the block is at the last stage. If the developer reads my reports as a threat to their review, good information stops getting through. My job is to unblock that stage, not to win an argument about ticket hygiene.

### What I'd reply in the next ten minutes

Something like:

> "Fair point. Two of those were things you'd already told me weren't built, and I shouldn't have ticketed them. Let's do this: while it's a draft, I'll put findings as comments on your draft PR, or in a shared notes doc if you prefer. Could you list what's deliberately not done yet, so I don't trip over it? I'll still open tickets for anything outside your change or anything that touches the live ledger, and I'll tell you before I do. Also, can we do 30 minutes tomorrow where you walk me through the matching logic?"

I also ask three questions, because the answers change my testing:

- **What's deliberately unfinished?** Currency conversion, late-arriving events, credit notes? That list becomes my "don't report, do watch" list.
- **Where do you want me looking now?** The developer usually knows which part they're least sure about.
- **What does the job write to, and where?** If it writes to a shared ledger in staging, other teams can be affected.

A draft PR is a natural place for this feedback. On GitHub, a draft pull request can't be merged, and code owners aren't automatically asked to review it. Marking it "ready for review" sends those review requests ([GitHub Docs: About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)). So the draft gives us a shared, visible space for early findings, and "ready for review" gives us a clear checkpoint. Other tools have similar features, but check how yours behaves.

### How I sort findings from now on

| What I find | Where it goes | Why |
|---|---|---|
| A known gap in the unfinished work (e.g., currency conversion not built yet) | Nowhere new. It's already on their list | Reporting it adds no information |
| A problem in the unfinished work that they probably don't know about | PR comment or notes, **and I tell them the same day** | This is the early feedback the arrangement exists for |
| A problem outside their change (an existing service, an upstream export, the shared environment) | Ticket now, assigned to whoever owns that area | The developer can't fix it, and the owner needs to know |
| Anything affecting real money, production data or security, or something another team relies on | Ticket now, plus a message to the people affected | Delaying this hides risk from people who need it |
| When the PR is marked ready for review | Every open note is resolved, turned into a ticket, or explicitly accepted with a name next to it | Nothing quietly disappears at handoff |

Here's how that plays out with four invented findings:

- **The job has no currency conversion yet.** The developer already knows. I add a row to my test notes to verify it later and file nothing.
- **Impressions get counted twice after a batch is replayed.** If the event consumer restarts and processes a batch again, the job counts those impressions twice. Suppose an advertiser spends €40,000 a month and 1.5% of events are replayed. That would overbill them by about €600, which is exactly the kind of error reconciliation exists to catch. I tell the developer right away with the reproduction data. If the double counting comes from shared ingestion code rather than their new job, it also gets a ticket for the ingestion owner.
- **The existing invoice preview uses the wrong month boundary.** It cuts the month off in UTC, but advertisers are billed in local time. That's production behaviour and not part of this work, so it gets a ticket today, whatever is on the dashboard.
- **A reconciliation run wiped another team's test data.** It deleted fixtures in the shared staging ledger. I tell the environment owner and that team now. That isn't a judgment on the developer. Other people are blocked.

### Handling the dashboard without overstepping

I don't run the dashboard and I don't manage the developer. Quietly bending my reporting so the numbers look better would be its own way of hiding information. So I raise it openly, and I give the developer the choice of how:

> "I think the dashboard is mixing two things: feedback on work in progress, and defects in work that's been handed over. Do you want to raise that, or shall we bring it to retro together?"

In the retro or planning meeting, I'd suggest a **working agreement** instead of complaining about the metric:

> "Proposal: findings on draft work go in the PR and aren't counted as bugs. Anything found after 'ready for review,' anything outside the change, and anything touching the live ledger is a ticket. We'd try it for two sprints and see whether the review moves earlier and fewer problems come up after handoff."

Then I write down the agreement and its edge cases, including who decides when it's unclear whether something counts as "outside the change."

Michael Bolton and James Bach's Rapid Software Testing describes testing's job as helping "the business, managers, and developers decide whether the product they've got is the product they want" ([DevelopSense: About Rapid Software Testing](https://developsense.com/about-rapid-software-testing)). That line covers both sides of this situation. Developers are one audience for testing information, so early findings should reach them in a form they can use. Managers are another audience, so problems that matter to the business shouldn't disappear because a dashboard makes them awkward.

### Evidence I'd look for before taking a position

- What the dashboard actually counts: open tickets, tickets per assignee, or something else. Also how it's used in practice, which may differ from how it was intended.
- Whether the work is in a draft PR, a feature branch, or already merged behind a flag. That decides what counts as "in progress."
- The real deadline: when the first invoice run is, and who signs off on invoice figures. That might be finance, ad operations or product. It isn't QA.
- What the job reads from and writes to in each environment.

### Common weak answers

- **"Every bug must be logged, that's the process."** This defends the process and ignores the real cost. It also teaches developers to hide work from QA until the last minute.
- **"OK, I'll wait until Thursday."** That gives up the cheapest feedback window just before a deadline with real money involved.
- **"OK, I'll just DM you everything."** Nothing is written down, nobody else can see the risk, and a second developer or a handoff loses it all.
- **Going straight to the manager about the dashboard.** You might have a point, but the developer will see it as going over their head, and you lose their trust.
- **Agreeing to hold back problems outside the developer's work.** That's no longer about protecting someone from noise. It's keeping risk away from the people who own it.

### Something to practise

Write a five-line "where findings go" agreement for your own team. Cover: draft work, work that's been handed over, problems outside the change, anything with production or money impact, and what happens to open notes at "ready for review." Then try it on your last ten bug reports. Which ones would have gone somewhere else?

---

### Follow-up questions

1. **"I'd rather you didn't test it at all until Thursday."** How does your answer change? What would you test elsewhere in the meantime, such as the input data, the ledger, or the month-boundary rules, so Thursday isn't your first look?
2. **The engineering manager asks why bugs on this feature dropped to zero this week.** What do you say, accurately, without making the developer look bad and without overselling how well things are going?

---

## Sources

- James Bach, ["Unclogging the Bug Pipeline"](https://www.satisfice.com/blog/archives/487131), Satisfice (2020). Describes bug reporting as a pipeline, where a problem must reach someone who thinks it matters. It frames the problem here as reports not getting through, not a process violation. It also argues that demanding reproducibility before a report can discourage good reports, which supports passing early, rough findings to developers instead of filtering them out.
- Michael Bolton / DevelopSense, ["About Rapid Software Testing"](https://developsense.com/about-rapid-software-testing). Describes testing as serving the business, managers and developers. This supports giving developers early feedback while keeping business-relevant risk visible to everyone else.
- GitHub Docs, ["About pull requests"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). The primary source for how draft pull requests behave: they can't be merged, code owners aren't auto-requested, and marking one ready for review sends those requests. It's the technical basis for using the draft PR as the place for early findings and "ready for review" as the checkpoint.
