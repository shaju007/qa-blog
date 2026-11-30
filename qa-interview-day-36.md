# QA Interview Q&A — Day 36

## Question: Every API test is green and every call returns 200. A seller's accounting integration still says its nightly order sync misses a few orders each week. The developer says, "Our API is correct. It's their client." How do you find out who's right?

*This is an invented, company-neutral scenario. The API, the numbers and the timestamps are made up to show the reasoning. They don't describe any real product.*

**The setup.** A marketplace offers `GET /v1/orders?updated_since=<timestamp>&page=<n>&per_page=100`. Sellers' accounting and ERP tools call it every night. Each tool saves a "watermark", usually the latest `updated_at` it has seen, and passes it as `updated_since` the next night. One seller processes about 40,000 orders a week. Their bookkeeper finds 3 to 8 orders a week in the marketplace dashboard that never reached the accounting system. The API test suite checks status codes, the schema, filtering and the page size. All of it passes.

## Answer

### The short version

I wouldn't try to decide between "our API" and "their client" in the meeting, because neither side has evidence yet. I'd say: "Each response being correct doesn't prove the sync is correct. The sync is correct only if every changed order appears in at least one page, across many calls, while other writes keep happening. Our tests don't check that. Let's take the missing order IDs and find out where each one was lost."

Then I'd do three things:

1. Trace each missing order through what the client requested and what we returned.
2. Test the property nobody has tested: a sync stays complete while the data is changing.
3. Write down the guarantee the API actually gives, so the next integrator doesn't have to guess.

### Why the green tests don't settle it

Our tests check one request and one response: "Does page 2 have the right shape? Are all the orders on it after `updated_since`?" A sync fails differently. Every response can be valid and the combined result can still have a gap.

Michael Bolton's FEW HICCUPPS consistency heuristics help here. The useful oracles are:

- **Consistency with the purpose.** The API exists so a seller can mirror their orders.
- **Consistency with a comparable product.** The seller dashboard shows the order, but the export never returned it.

Bolton calls these heuristics "fallible and context-dependent." The dashboard and the export could legitimately disagree, for example if a test order is hidden from the export on purpose. So the mismatch tells us where to look. It doesn't yet prove a bug.

### Step 1: Ask for evidence

I'd ask support or the seller for these, not for the partner's code:

- **The missing order IDs.** For each order: when it was created, its `updated_at`, and its status history. If we can get it, also the database commit time or the outbox/event time.
- **The client's exact requests on the night it went missing.** The full query strings, the watermark the client sent, and how many pages it fetched. Our gateway access logs probably have these already, with the API key, path, query, status and response size.
- **How the client decides it's done.** Does it stop at a short page? An empty page? A missing `next` link? A 429 (rate-limit) response?
- **How the client sets the next watermark.** Is it the latest `updated_at` it received, or the time the sync started? Is `updated_since` inclusive or exclusive, and in which time zone is it read?

### Step 2: Keep a list of hypotheses and test the cheap ones first

These are possible causes, not findings. The point is to find the evidence that tells them apart.

| Hypothesis | Whose side | Evidence that would confirm or rule it out |
|---|---|---|
| **Late commit.** `updated_at` is stamped when the database transaction *starts*, but the row only becomes visible when the transaction *commits*. | Ours, or the documented contract | The missing orders' `updated_at` is earlier than the client's next watermark, but their commit happened after the sync read past that time. |
| **Page tearing with offset pagination.** A row moves between pages while the client is paging through. | Ours | The missing orders sat near a page boundary during the sync, and other orders were updated in the same minutes. |
| **Non-unique sort key.** Many orders share an `updated_at` value, for example in a bulk status update, and the order among them isn't stable. | Ours | Ties on `updated_at`. The same query returns a different order on repeated calls. |
| **Read-replica lag.** The list endpoint reads from a replica that is seconds behind the main database. | Ours | Replica lag metrics at sync time. The missing orders were written just before the sync started. |
| **Boundary or time-zone mistake.** For example, `>` vs `>=` when timestamps only have whole seconds, or a timestamp with no UTC offset read as local time. | Either | The missing orders' timestamps sit exactly on a watermark, or are offset by a whole number of hours. |
| **Client stops early.** It treats a short page or a 429 as "done". | Theirs | Our logs show a 429 or a short page, followed by no more requests. |

**How a late commit loses an order.** In PostgreSQL, `now()` and `CURRENT_TIMESTAMP` return the time the current transaction *started*, not the current time. Suppose this happens:

- Order 8841's update transaction starts at 01:59:58, so `updated_at` is 01:59:58.
- Inside that transaction, a slow payment-capture call takes 4 seconds. The transaction commits at 02:00:02.
- The sync runs at 02:00:00. It can't see 8841 yet. It reads an order stamped 01:59:59 and saves that as its watermark.
- The next night it asks for orders after 01:59:59. Order 8841 says 01:59:58, so it is never returned again unless the order changes.

Every response was correct. The data is still lost.

**How offset pagination skips a row.** Suppose results are sorted by `updated_at` ascending:

- The client fetches page 1 (positions 1–100).
- Before it fetches page 2, order #37 is marked as shipped. It moves to the end of the list.
- Every later order moves up one position. The order that was at position 101 is now at position 100.
- Page 2 starts at position 101 and returns the order that used to be at 102. The old #101 is skipped.

Because the client's watermark has already moved past that order, a later sync won't fetch it either. The cause is probably ours, but whether it counts as a bug depends on what we promised.

### Step 3: Test the property directly

This is the test I'd propose and help build. It is a proposed design, not something I've run.

- **Ground truth.** Log every order ID the writer changes, along with its commit time.
- **Concurrent churn.** A writer updates random orders and does bulk status changes while a client syncs with small pages (`per_page=10`, so there are many page boundaries).
- **Forced late commits.** Hold a transaction open for 5–30 seconds across a sync run.
- **Deliberate ties.** Create 250 orders with the same `updated_at` value.
- **Oracle.** After N sync cycles, every changed order ID must appear in at least one page. Duplicates are allowed if the API is documented as at-least-once. Gaps are never allowed.
- **Repeat the check against the deployed environment**, with the real replica setup. A local single-node database can't show replica lag. If the test passes on my laptop and fails in staging, that tells us something too.

James Bach's Heuristic Test Strategy Model is a useful check that I've covered the product factors. **Time** covers concurrency and timing. **Data** covers ties and boundaries. **Platform** covers the database and replicas. **Interfaces** covers the client's paging and watermark rules. Version 6.3 puts more emphasis on state-based testing and boundaries, and both apply here.

### Step 4: Look for a contract before assigning blame

Whether this is "their bug" depends on what we promised. I'd check our docs for:

- Is `updated_since` inclusive or exclusive?
- What does the end of results look like?
- What happens if data changes during paging?
- How should clients choose their next watermark?

**Comparable APIs help define the questions.** Google's AIP-158 is a pagination design guideline:

- Page tokens are opaque.
- All parameters except page size stay the same between pages; if they change, the API returns an error.
- An empty `next_page_token` is the only end-of-results signal. A short page doesn't mean the end.

Stripe's v1 list endpoints use the object ID as the cursor (`starting_after`), return objects in reverse chronological order, and signal the end with `has_more`. Neither design is automatically right for us. They show the decisions a good API contract writes down, and we may not have.

If our docs say nothing, the client's watermark logic was a reasonable guess. A guarantee nobody documented is a gap in our product, not only a bug in their client.

### What I'd say in the meeting

> "I'm not saying the API is wrong yet. I'm saying our tests can't tell us, because they check single responses and the failure only shows up across a whole sync. We have six missing order IDs and the client's request logs. I'd like a day to trace them. I can see at least two ways our side could lose orders even with every response correct: timestamps set before commit, and offset paging over a list that keeps changing. One way is clearly on their side: treating a short page as the end. Whatever we find, we should write down what the API guarantees. Right now the docs don't say how a client should pick its next `updated_since`."

If it turns out to be our side, the fix is the engineering team's design decision. QA's job is to lay out the trade-offs:

- **Overlapping lookback.** The client asks for a few minutes before the watermark. This is cheap, but it creates duplicates, so clients need to de-duplicate by ID. It also only covers commits that land within the overlap.
- **Keyset cursor on `(updated_at, id)`.** "Keyset" means "continue after this exact sort value". This fixes page tearing and ties, but not late commits on its own.
- **Commit-ordered change feed.** For example, a sequence number assigned when the change is written to an outbox. This gives the strongest guarantee, at the highest cost.

How urgent this is belongs to the product owner. My job is to give them the impact in plain numbers. For example: about 6 orders a week out of 40,000 is roughly 0.015%. But each missing order is unrecorded revenue in the seller's books. The question to settle is whether one seller sees this or every integrator does.

### Weak answers

- **"Add more API tests."** More single-response tests check the same thing again.
- **"Ask the partner to send their code."** You rarely get it, and our gateway logs usually answer the question faster.
- **Deciding whose fault it is before tracing one missing order.**
- **Running the reproduction against a local mock, and calling it confirmed.** A mock has no replica lag and no concurrent writers.
- **"0.015% is noise."** For an accounting export, a gap is a correctness failure. Here, completeness *is* the feature.

### A next step you can practise

Write a one-page sync contract for an API you test. Cover:

- whether the filter is inclusive or exclusive, and its time zone
- the end-of-results signal
- what happens when data changes during paging
- how clients should choose their next watermark
- whether duplicates are possible

Then write the "completeness under churn" check described above. Doing that is close to what SDET and test-architecture roles often own, though how roles are split varies a lot between organisations.

### Follow-up questions

1. The team adds a 5-minute lookback window. What does that fix, what doesn't it fix, and what do clients now need to do with duplicates?
2. How would you monitor this in production when you can't see the partner's database? Would a per-day order-count endpoint the seller can compare against be enough?

## Sources

- [Michael Bolton, "FEW HICCUPPS" (DevelopSense)](https://developsense.com/?p=1256): the consistency-oracle heuristics, including consistency with purpose and with comparable products. It also stresses that oracles are "fallible and context-dependent." I used it to frame the dashboard-vs-export mismatch as a pointer to investigate, not proof of a bug.
- [James Bach, Heuristic Test Strategy Model v6.3 (Satisfice)](https://www.satisfice.com/download/heuristic-test-strategy-model): guidewords for test strategy across product factors. I used it to check that the test design covers time, data, platform and interfaces. Version 6.3 adds emphasis on state-based testing and boundaries.
- [Google AIP-158: Pagination](https://google.aip.dev/158): primary design guidance. It covers opaque page tokens, keeping parameters the same between pages, short pages not meaning the end, and an empty `next_page_token` as the only end signal. I used it as a comparable contract that shows which guarantees an API should write down.
- [PostgreSQL documentation: Date/Time Functions, Current Date/Time](https://www.postgresql.org/docs/current/functions-datetime.html): confirms that `now()` and `CURRENT_TIMESTAMP` return the transaction start time and `clock_timestamp()` returns the actual time. This supports the late-commit mechanism, which is described here as a hypothesis to check.
- [Stripe API reference: Pagination](https://docs.stripe.com/api/pagination): a real cursor-pagination design. It uses object-ID cursors (`starting_after`/`ending_before`), reverse chronological order and a `has_more` end signal. I used it as a second comparable contract, not as a recommendation.
