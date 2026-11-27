# QA Thinking — Day 63

## Refinement for a Customer-Submitted Meter Reading: "Use the Customer's Reading" Contains at Least Six Decisions Nobody Has Made Yet

A one-line story that sounds obvious can arrive in refinement and get estimated in about four minutes. Two sprints later the team finds out that product, development, billing operations and customer support each pictured a different feature.

Today's story comes from energy retail, and it is one of those:

> **As a household customer without a working smart meter, I want to submit my meter reading in the app, so that my next bill uses my actual consumption instead of an estimate.**
> *Acceptance criteria: Customer can enter a reading. Reading is validated. Next bill uses the reading.*

The supplier, app, API and numbers in this post are **hypothetical**. The regulatory references are real, come from Great Britain, and are used as an example of the kind of rule your own market may have. Check your own jurisdiction before you reuse any of them.

This lesson does not repeat the general case for joining refinement (Day 3) or the decision-mapping approach for a single ambiguous word (Day 49). It works through **preparing for one domain-heavy story, running an Example Mapping conversation on it, and leaving with artifacts the team can build and test from.**

---

## 1. Domain primer: what a "meter reading" actually is

You can't ask good refinement questions in a domain you don't understand, so start with the business model.

- **A reading is a register value at a point in time**, such as `13,102 kWh` on a given date. It is not a measure of consumption. Consumption is the difference between two readings divided over the days between them.
- **Estimated bills.** When the supplier has no recent reading, it bills from an estimate, usually based on the customer's historical or expected annual consumption. Citizens Advice tells consumers that without readings "they'll send you estimated bills which might not be accurate." It recommends sending a reading so the supplier can issue an updated bill, and keeping photos of readings as proof in a dispute ([Citizens Advice](https://www.citizensadvice.org.uk/consumer/energy/energy-supply/problems-with-your-energy-bill/energy-bill-too-high/)).
- **Catch-up bills and back-billing limits.** If estimates were too low, a real reading later shows the difference and the supplier recovers it. In Great Britain, households and microbusinesses generally don't have to pay for energy used more than 12 months ago if they were never correctly billed for it. There are exceptions where the customer "acted unreasonably," for example by blocking meter access ([Ofgem: What to do if you get a back bill](https://ofgem.gov.uk/node/167395)). So one customer-entered number can trigger a financial correction that regulation limits.
- **Smart meters are not always smart.** Citizens Advice points out that a smart meter which isn't sending automatic readings is not in "smart mode," and the customer has to submit readings manually. The story's phrase "without a working smart meter" is therefore a state that changes over time, not a fixed customer type.
- **Meter realities that break naive maths:**
  - two-rate meters with day and night registers
  - register rollover, for example a 5-digit dial going from 99,950 to 00,120, which is 170 kWh of consumption and not −99,830
  - meter exchanges, where the new meter starts near zero
  - customers who misread a dial or type an extra digit
  - customers moving in or out, where the reading date determines who pays

**The domain's core risk:** a reading is evidence that drives money, and it arrives from an untrusted, error-prone source. That source is a person squinting at a dial in a cellar.

---

## 2. Preparation: 40 minutes before the session

DevelopSense's Michael Bolton argues that "all requirements documents are to some degree ambiguous or incomplete." He says testers work not only to compare the product to requirements but "to discover and help refine requirements" ([DevelopSense, *Very Short Blog Posts (31)*](https://developsense.com/?p=2313)). In refinement there is no product yet to test, so you test the story. You don't show up hoping to spot gaps. You prepare models that expose them.

**Prep checklist (keep it to about 40 minutes):**

| Prep step | What you produce | Why |
|---|---|---|
| Find the oracle sources | Links to the current billing rules doc, regulatory obligations, the existing reading-validation code or config, and recent support tickets tagged "estimated bill" | You need to know what already exists before claiming something is missing |
| Trace one reading end-to-end | A rough sketch: app → reading API → validation → reading store → bill run → bill PDF/notification → payment | Each arrow is a place where "uses the reading" can fail |
| Draft 3–4 seed examples with real numbers | See §3 | Concrete numbers make disagreement visible quickly |
| Pre-write red cards | Questions you already know nobody has answered | Saves session time for questions you didn't foresee |
| Note who is missing | For example: "nobody from billing ops is invited" | That is often the biggest risk in the room |

**A seed example worth bringing:**

- Last actual reading: `12,480 kWh` on 31 Aug 2026.
- Customer submits: `13,102 kWh` dated 31 Oct 2026.
- Consumption: 622 kWh over 61 days ≈ **10.2 kWh/day**.
- Hypothetical estimated annual consumption: 3,200 kWh ≈ 8.77 kWh/day, so the expected value for 61 days is ≈ 535 kWh.
- Ratio of actual to expected: 622 / 535 ≈ **1.16**.

Anyone would accept that reading. Now ask the room how they would handle 2.9×, 0.1×, a negative value, or a reading dated *before* the last actual reading. Those are the examples that make the story's real size visible.

---

## 3. Running the conversation: Example Mapping with a tester's eye

Matt Wynne's [Example Mapping](https://cucumber.io/blog/bdd/example-mapping-introduction/) uses four card colours:

- yellow for the story
- blue for rules
- green for examples
- red for questions nobody in the room can answer

Wynne suggests about 25 minutes for a well-sized story and reads the table as a diagnostic:

- many red cards mean the team still has a lot to learn
- many blue cards suggest the story is too big
- a rule with many examples may hide several rules

At the end, a thumb vote decides whether the story is ready.

The tester's job is not to own the board. Your job is to keep pushing each rule toward a concrete example and to notice when an example breaks a rule.

### What the board looked like after 25 minutes (hypothetical session)

**🟨 Story:** Submit a meter reading in the app; the next bill uses it.

**🟦 R1 — A reading must be plausible against expected consumption.**
- 🟩 1.16× expected → accepted
- 🟩 2.9× expected → ? *(the room split: accept, ask for a photo, or reject)*
- 🟩 0.1× expected (e.g. an empty holiday home) → ?
- 🟥 *Who owns the plausibility thresholds, and are they config or code?* → owner: PO with billing ops

**🟦 R2 — A reading lower than the previous actual reading is not normal consumption.**
- 🟩 12,400 after 12,480, no meter exchange → reject with a "check the digits" message
- 🟩 00,120 after 99,950 on a 5-digit register → rollover, 170 kWh, accepted
- 🟩 Low reading after a recorded meter exchange → validate against the *new* meter's start reading
- 🟥 *Does the app know the register's digit count and exchange history, or only the billing system?* → owner: dev lead

**🟦 R3 — The reading date, not the submission time, determines which billing period it belongs to.**
- 🟩 Photo taken 31 Oct, submitted 3 Nov, period closed 31 Oct → ?
- 🟩 Reading dated before the last actual reading → ?
- 🟥 *If the bill run already produced an estimated October bill at 02:00 on 1 Nov, does a reading dated 31 Oct trigger a re-bill, a correction on the next bill, or nothing?* → owner: PO with billing ops

**🟦 R4 — Two-rate meters need a value for every register.**
- 🟩 Day and night submitted → accepted as one reading event
- 🟩 Only day submitted → ? (block submission, or accept partial?)

**🟥 Unassigned for now:** Can a corrected reading cause a catch-up charge that falls under the back-billing limit, and does billing already enforce that limit, or would a self-read create a new path around it?

**Thumb vote:** sideways. The board shows **four rules, at least five unresolved examples, and four red cards.** By Wynne's heuristics this story is not ready. The useful result is that the team now knows *why* it isn't ready.

### Three ambiguities that surfaced

1. **"Next bill"** could mean the bill for the period the reading falls in, the next bill to be produced, or a corrected version of a bill already issued. These have different code paths and different customer outcomes.
2. **"Validated"** could mean format validation (digits only, correct length), plausibility validation (R1), or physical verification (a photo). The developer heard the first, the PO meant the second, and support assumed the third.
3. **"Uses the reading"** could mean replacing the estimate, or storing the reading and letting the next scheduled bill pick it up. The first is a billing correction, with all of its regulatory and financial weight. The second is a data-capture feature.

---

## 4. Questions to ask, by audience

Phrase questions so they **ask for a decision, not an opinion.** "Have we thought about rollover?" invites "yes." "For 99,950 → 00,120, what should the customer see and what should the bill say?" demands an answer.

**To product:**
- What is the outcome we want to move: fewer estimated bills, fewer billing complaints, or fewer support calls? Each leads to a different minimum viable slice.
- When a reading is implausible, do we prefer rejecting it (some customers give up) or accepting it and flagging it (some wrong bills go out)?
- Which customers are excluded: prepayment, business, smart meters in smart mode, customers in the middle of moving?

**To development:**
- Where do the plausibility rules and register metadata live today? Is this new logic, or exposure of existing billing validation through a new API?
- What happens if the same reading is submitted twice, for example after a double tap or a network retry? Is the submission idempotent per meter, register and date?
- What happens when a reading arrives while the bill run is processing that account? Which one wins, and is that decided by a lock, a timestamp or luck?
- Which observable signal tells us a reading was used in a bill? Is there an event, a field, or nothing?

**To design:**
- How does a customer with a two-rate meter tell which register is which on their physical meter?
- What does the rejection message say, and does it help the customer find their mistake (for example "This is lower than your last reading of 12,480") or just block them?
- Is the photo optional, required on rejection, or not supported in this slice?

**To billing ops and support (invite them, or take their questions in yourself):**
- Today, which manual corrections follow a wrong customer reading, and how long do they take?
- Which complaint categories would this feature make worse if it went wrong?

---

## 5. Non-functional needs hidden in a "simple" form

Raise these in refinement. They are the usual place where "done" gets disputed later:

- **Auditability.** Who submitted what, when, from which channel, and which bill used it. Disputes and regulatory complaints depend on this record.
- **Privacy and retention.** If photos are added, they may show the inside of someone's home. Decide storage location, access rights and retention period before the first upload, not after.
- **Accessibility.** Number entry with screen readers. Clear errors linked to the right field. A route for customers who can't read their meter at all (Citizens Advice mentions extra support for older or disabled customers).
- **Timing.** A reading submitted at 23:58 on the last day of a period, with the client clock and server clock in different time zones.
- **Observability.** A metric for submitted readings vs accepted vs used in billing. Without it, nobody can tell whether the feature works in production.

---

## 6. Slicing: give the PO options, not a verdict

Slicing is a product decision. QA's contribution is to show the *risk and learning* each option carries:

| Slice | Delivers | Risk retired | Risk deferred |
|---|---|---|---|
| **A. Capture only.** Store validated single-register readings and let the next scheduled bill use them. No re-billing. | Fewer future estimates | Format and plausibility validation, idempotency, audit trail | Already-issued estimated bills stay as they are (support still handles those) |
| **B. A + two-rate meters** | Covers more customers | Register mapping | Same as A |
| **C. Correction of the most recent estimated bill** | What customers actually want when they receive a bad estimate | Bill-run race, re-bill logic | Back-billing interaction, financial reconciliation, high regulatory weight |
| **D. Photo evidence** | Faster dispute resolution | Plausibility disputes | Privacy, storage, review workflow |

A reasonable recommendation is **A first, with C as a separate story that gets its own refinement with billing ops in the room.** Say it as a recommendation with reasons. The PO owns the order.

---

## 7. What you leave the room with

A refinement session that produces only story points has failed. Leave with:

1. **A rules and examples table** (the blue and green cards) attached to the story. The examples become acceptance checks later, at API level where possible.
2. **A decision log.** For example: "D1: Slice A only. Readings are not used to correct issued bills (PO, 27 Nov)."
3. **Open questions, each with an owner and a due date.** A red card without an owner is not a question, it is a future bug.
4. **Testability asks**, agreed with developers:
   - an API to set a meter's last actual reading and register configuration in test environments
   - a way to trigger or simulate the bill run for one account
   - an event or field that records which reading a bill used
5. **A risk note** of three or four lines, for example: "If R3 is wrong, customers receive bills that ignore readings they submitted on time. Detection: compare submitted-on-time readings with readings used in bills."

### A reusable prompt for drafting your prep (review the output, don't paste it into the story)

```
You are helping a tester prepare for backlog refinement.
Story: <paste story and acceptance criteria>
Known domain rules and sources: <paste links or excerpts; mark each as verified or assumed>
Produce:
1. Candidate business rules implied by the story, each marked "stated" or "inferred".
2. For each rule, 3 concrete examples with numbers: one clearly valid, one boundary, one likely to cause disagreement.
3. Questions for product, development, design, and operations that ask for a decision, not an opinion.
4. Non-functional concerns (audit, privacy, accessibility, timing, observability).
Do not invent regulatory requirements. Where a rule depends on jurisdiction, say so and leave it as a question.
```

Treat what comes back as a **proposal**. Remove inferred rules you can't trace to a source, and never present a generated "rule" in the session as if someone had agreed it.

---

## 8. Two perspectives on the same story

- **QA perspective:** how a reading can be wrong, late, duplicated, racing the bill run, or silently ignored, and what evidence would show it.
- **Product perspective:** which outcome justifies building this. A **hypothesis**, not a verified cause: *estimated bills drive a large share of billing contacts, and self-submitted readings will reduce them.* The primary outcome would be the share of bills based on actual readings. Guardrails would be:
  - the rate of wrong-reading corrections
  - plausibility rejections that end without a successful submission (customers giving up)
  - billing complaints
  - support handling time

If wrong-reading corrections rise faster than estimated bills fall, the feature moved work around instead of reducing it.

**PO skill to practise:** offer to **co-facilitate** the next Example Mapping session with the PO. You keep time and push for examples. They own the rules and the thumb vote. Afterwards, ask them for one piece of feedback on whether your questions helped them decide.

---

## Practical challenge (45–60 minutes)

Pick one story in your team's upcoming backlog that has business rules (pricing, eligibility, limits, dates, money).

1. **Prep (20 min).** Write 3 candidate rules, each with 3 numeric examples (valid, boundary, contentious), and 5 decision-shaped questions addressed to named roles.
2. **Run or join refinement.** Use at least two of your contentious examples in the conversation.
3. **Leave with artifacts.** Record decisions with names and dates, open questions with owners, and one testability ask.

**Evidence that you completed it:**
- Your prep sheet and the post-session rules and examples table, side by side.
- A count of examples that changed or created a rule during the session.
- At least one red card that now has an owner.

**Checkpoint:** If none of your examples changed anything, either the story was already well understood (good, write down why) or your examples weren't contentious enough. Next time, pick boundaries where *money moves or time runs out*.

---

## Sources

- Michael Bolton, [*Very Short Blog Posts (31): Ambiguous or Incomplete Requirements*](https://developsense.com/?p=2313), DevelopSense, 2016: testing as a way to discover and refine requirements, not only to check against them.
- Matt Wynne, [*Introducing Example Mapping*](https://cucumber.io/blog/bdd/example-mapping-introduction/), Cucumber, 2015: card colours, the 25-minute timebox, reading the board, the thumb vote.
- Ofgem, [*What to do if you get a back bill*](https://ofgem.gov.uk/node/167395): the 12-month back-billing limit for households and microbusinesses in Great Britain, and its exceptions.
- Citizens Advice, [*If you think you've been charged too much for your energy*](https://www.citizensadvice.org.uk/consumer/energy/energy-supply/problems-with-your-energy-bill/energy-bill-too-high/): estimated bills, submitting readings, photos as proof, smart meters not in smart mode, support for customers who can't read their meter.
