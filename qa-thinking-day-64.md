# QA Thinking — Day 64

## "14 Passed, 3 Healed": Check an AI Agent's Test Report Before You Trust the Green

You come in on Monday and find a report from the testing agent that ran overnight:

> Data export feature: 14/14 tests passing. 3 tests healed automatically (locator update, wait adjustment, expectation update). 1 test skipped: functionality appears broken. Download links verified to expire after 10 minutes.

There are two lazy ways to read this. One is "great, ship it." The other is "AI output, ignore it." Both skip the actual work, which is to check every claim in the report against the evidence behind it. A green run doesn't show that the product works. It shows that the checks that ran, with the expectations they had when they ran, didn't fail. If the agent changed some of those expectations overnight, you need to know which ones and who agreed to the change.

Day 50 set up the end-to-end agentic workflow, and Day 60 kept a business oracle intact through a reward journey. Today covers the last three stages: **execution evidence → diagnosis → reviewed repair**. In those stages a test suite can quietly stop testing the requirement it was written for.

---

### Prerequisites and terms

You should already be comfortable reading Playwright or similar test code, making HTTP requests to an API, and reading a CI log.

- **Oracle:** the source you use to decide whether a result is a problem. Examples include an agreed rule, a spec, a comparable product, or a user expectation.
- **Healer:** Playwright's built-in repair agent. According to the [Playwright test agents documentation](https://playwright.dev/docs/test-agents), when a test fails it replays the failing steps, looks at the current UI, suggests a patch such as a locator update, wait adjustment or data fix, and reruns the test. Its output is either a passing test or a *skipped* test if it decides the functionality itself is broken.
- **Mechanism change:** a change to *how* the test reaches the product, such as a locator, a navigation step, test-data setup, or waiting for a real readiness signal.
- **Oracle change:** a change to *what the product must do*, such as an expected status code, an expected value, a time limit that comes from a requirement, or a skip.
- **Claim ledger:** a table that splits an agent report into individual claims. Each claim records what kind of evidence backs it.

The working rule for today: **an agent may propose mechanism changes. Oracle changes are product decisions, and the agent's repair loop must not make them on its own.**

---

### The scenario (hypothetical)

This is an invented B2B SaaS product: a project-management workspace with a **workspace data export** feature. Admins use it for offboarding, audits, and data-portability requests. The API, rules and numbers below are made up for teaching.

| # | Rule agreed in refinement | Oracle source |
|---|---|---|
| R1 | Only workspace Owners and Admins can request exports. A workspace *Member* gets `403`. A non-member gets `404`. | Refinement notes + security review |
| R2 | Only one active export per workspace. Retrying with the same `Idempotency-Key` returns the same job. A *different* key while a job is active returns `409`. | API contract |
| R3 | Job states: `queued → running → ready \| failed`. For workspaces under 10k items, target time to `ready` is 15 min (an internal objective, not a customer SLA). | Product decision |
| R4 | `GET /exports/{id}/download` returns a fresh signed URL valid for 10 minutes and writes an audit record of *which app user* asked for it. | Contract + audit requirement |
| R5 | The export includes archived projects and excludes trashed projects. | Product rule, with examples |
| R6 | A demoted Admin can't get *new* links. Links already issued stay valid until they expire (accepted risk, signed off by PO). | Risk decision |

The test environment runs the real staging API. File storage is a **local S3-compatible emulator**, not the deployed cloud bucket. That detail matters below.

---

### Step 1: Turn the report into a claim ledger

Bach makes a point in [*Software Engineers Are Becoming More Like Lawyers*](https://www.satisfice.com/blog/archives/488216) that applies here. More of an engineer's job is becoming expert-witness work: reading large volumes of agent-produced material skeptically, running experiments, writing findings, and choosing which agent decisions to argue with. A claim ledger lets you do that reading systematically.

Give each claim one evidence status:

- **Executed + observed:** a check ran, and an artifact shows the product behavior (a trace, a response body, a DB row).
- **Executed, oracle changed:** it ran green, but only after its expectation was edited.
- **Inferred:** the agent concluded something from indirect data.
- **Environment-limited:** observed, but only in a mock or emulator that differs from production.
- **Not run:** skipped, `fixme`, or only proposed.

Worked ledger (hypothetical run):

| Claim in report | What the evidence shows | Status | Gap / next action |
|---|---|---|---|
| "Admin can request export" | API trace: `POST` → `202`, job id returned. UI trace shows button and toast. | Executed + observed | None |
| "Member is blocked" | Test passes, but the healer changed expected `403` → `404` | **Executed, oracle changed** | Reject repair. Raise as a contract question (Step 2B). |
| "Export completes" | UI test passes after the wait was raised from 60 s to 15 min. Job took 4 min 12 s. | **Executed, oracle changed** | Diagnose the slowdown (Step 3) |
| "Duplicate requests are safe" | Same-key retry checked. Different-key `409` **not** checked. | Partially executed | Add the missing check |
| "Trashed projects excluded" | `test.fixme`, never ran | **Not run** | Bug report plus a visible known failure (Step 2D) |
| "Links expire after 10 minutes" | Agent asserted `expiresAt == issuedAt + 600s` in the response | **Inferred** | A field says what the server *intends*, not what storage *enforces* (Step 4) |
| "Download works" | File downloaded from the **emulator** | Environment-limited | Needs one deployed-cloud check |
| "Audit record written" | Not mentioned | **Not run** | R4 has no evidence at all |

The report said "14/14 passing." The ledger shows six of the eight claims need follow-up, and one requirement (the audit record in R4) was never tested. You haven't proved anything is broken yet. You've shown what the run actually established.

---

### Step 2: Review each repair. Mechanism or oracle?

The code below is illustrative and was not executed.

**2A. Locator update: accept, after one check.**

```diff
- await page.getByRole('button', { name: 'Export data' }).click();
+ await page.getByRole('button', { name: 'Request export' }).click();
```

This is a mechanism change, but confirm the copy change was intentional: look at the design ticket or the UI PR. If nobody asked for new wording, a renamed button is a finding (possibly an untranslated or wrong string), not something to repair.

**2B. `403` → `404` for a Member: reject as a repair and escalate as a decision.**

```diff
- expect(res.status()).toBe(403);
+ expect(res.status()).toBe(404);
```

A developer may argue that `404` is more secure, and they have a point. [RFC 9110 §15.5.4](https://httpwg.org/specs/rfc9110.html#status.403) allows a server that wants to hide the existence of a forbidden resource to respond `404` instead of `403`. But the spec permitting both doesn't mean the team agreed on both. R1 deliberately separates the two cases: a Member already knows the workspace exists, and the UI uses `403` to show "Ask an admin to export." With `404`, a confused user sees "Workspace not found" and probably files a support ticket.

How to handle the disagreement without turning it into a contest:

> "The run shows Members now get 404 where R1 says 403. RFC 9110 allows either, so this is a choice, not a spec violation. The UI message depends on it. Was this change intended? If yes, let's update R1 and the UI copy together. If not, it's a regression. Either way I'd like the test to keep asserting R1 until we decide."

That message gives the observation and the rule, concedes what is valid in the other view, names who is affected, and offers two clear paths. It does not let the healer settle the question.

**2C. Wait raised from 60 s to 15 min: reject.**

The UI test uses a seeded 50-item workspace. Export used to be `ready` in about 20 seconds and took 4 minutes overnight. Raising the timeout to the 15-minute objective in R3 looks reasonable, but it throws away the most important observation in the run. A wait change counts as a mechanism change only when the test now waits for the *right signal*, for example polling job status instead of sleeping. It counts as an oracle change when it widens the window in which the product is allowed to succeed.

**2D. Skip with "functionality appears broken": keep the finding, refuse the silence.**

The healer did what its docs describe. But a skipped test in a green CI run is invisible. The [Playwright annotations docs](https://playwright.dev/docs/test-annotations) offer a better option: `test.fail()` *runs* the test and expects it to fail, and Playwright reports a problem if it unexpectedly passes. When the bug is fixed, the suite tells you.

```ts
// Hypothetical — not executed
test('export excludes trashed projects (R5)', async ({ request }) => {
  test.fail(true, 'BUG-412: trashed project "Q3 Offsite" appears in export');
  // ...seed one active, one archived, one trashed project; export; assert contents
});
```

Then write the bug report yourself: seed data, export manifest excerpt, rule R5, and the trace. Agent-drafted bug reports are fine as a starting point, but you own what the report claims.

---

### Step 3: Diagnose the slow export before anyone "fixes" it

Separate the observation from the hypotheses:

- **Observation (from the trace and job API):** `queued_at 02:10:03`, `started_at 02:13:58`, `finished_at 02:14:15`.
- That puts **3 m 55 s in the queue and 17 s running.** Processing isn't slow. The job waited.

Alternative explanations to rule in or out:

1. Another team's load test shared the staging export queue overnight. Check queue depth and the other team's schedule.
2. Worker count was reduced in a recent infrastructure change. Check the deployment diff.
3. A real regression: jobs are being held, for example by a new per-tenant concurrency limit.
4. The test's own earlier export got stuck as "active" and blocked the worker. Look at the cleanup logs.

Each explanation calls for a different action: an environment fix, a config question, a bug, or a test-data cleanup bug. None of them calls for a longer timeout. Record the duration as a finding, and suggest the API test assert queue time and run time **separately**, because they have different owners.

---

### Step 4: Upgrade the "inferred" claims into evidence

**Link expiry.** The agent read `expiresAt` from the response. That tells you what the server *requested* when it signed the URL. It doesn't tell you what storage enforces. The [AWS S3 presigned URL documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) adds three facts that turn into test ideas:

- A presigned URL expires at its configured time **or when the signing credentials expire, whichever is first**. If the service signs with short-lived role credentials, a "10-minute" link can die early. Test idea: request a link near the end of the service's credential session.
- Presigned URLs are **bearer tokens**: anyone holding the link can use it until it expires. This is why R6 needed an explicit risk sign-off. Test idea: confirm the link isn't logged, emailed, or put in a referrer-leaking page.
- S3 logs identify the **signer**, not the application user, and server access logs are best-effort, so a missing log record doesn't prove a request didn't happen. R4's audit record therefore has to come from the *application*. Test idea: request a link as Admin A, then verify the app's audit record names Admin A, not the service role.

**Design tradeoff for the expiry check:**

| Option | What it proves | Cost |
|---|---|---|
| Assert the `expiresAt` field | The server's intent | Cheap, every run |
| Short TTL (e.g. 30 s) via a test-env config seam, then call the URL after expiry | Enforcement logic, on the **emulator** | Fast. Emulator behavior can differ from the cloud. |
| One nightly check against a **deployed** bucket with real TTL | Real enforcement, including the credential-lifetime effect | 10+ minutes; needs a scoped test bucket |

Use all three, and label the middle one *environment-limited* in reports. For the deployed check, set the scope explicitly: a dedicated test bucket, a role allowed to sign only for that prefix, a lifecycle rule that deletes objects after one day, and a teardown step that removes the test export job.

---

### Step 5: Make CI enforce what you just did by hand

A review you only do when you remember to is a habit, not a control. As an SDET or test-architect task, propose two lightweight guards:

1. **Oracle-diff flag.** A CI step that labels any PR touching `expect(`, status-code literals, `test.skip`, `test.fixme`, `test.fail`, `timeout`, or files under `specs/` as `oracle-change`. That label requires review from a QA owner, plus the PO for rule changes.
2. **Evidence attached to the claim.** Configure trace capture (e.g. `trace: 'on-first-retry'`) so every failure and repair comes with a [Playwright trace](https://playwright.dev/docs/trace-viewer) containing DOM snapshots, network bodies and console logs. Require the repair PR to link the trace for both the failing run and the passing run.

Tradeoff: flagging every timeout edit will be noisy at first. Tune it by path, for example strict for `tests/api/` and `tests/journeys/`, looser for helper utilities, rather than dropping it.

---

### Reusable prompts

**Repair-agent constraint (put it in the healer or coding agent's instructions):**

```text
You may change locators, navigation steps, waits that switch to a real readiness
signal, and test-data setup. You must NOT change expected status codes, expected
values, time bounds derived from requirements, or add skip/fixme/fail.
If a test fails because the product behavior differs from the expectation,
stop and write: (1) the expectation and its rule ID, (2) the observed behavior,
(3) the trace path, (4) whether this looks like a product bug, an environment
problem, or a changed requirement — with your confidence and what would
confirm it. Do not edit the test in that case.
```

**Evidence-auditor prompt (a second pass, ideally from a separate session):**

```text
Here is a test-run report, the diff of all test changes since the last
reviewed commit, and the rule table. For each claim in the report, classify it
as: executed+observed, executed-with-changed-oracle, inferred,
environment-limited (name the mock/emulator), or not-run. Cite the artifact
for each. List every rule ID with no executed evidence. Do not judge whether
the product is correct; only judge what the evidence supports.
```

The second prompt doesn't make the auditor the decision-maker. It produces a draft ledger quickly, and you still check every row against the artifacts.

---

### Why the person stays responsible

Bach's [*Responsibility is the Human Moat*](https://www.satisfice.com/blog/archives/488082) argues that an AI agent is always a tool operated by a person, and the operator answers for its behavior. That includes having the authority and skill to reject its work. The same piece lists hazards that show up in this scenario: **automation bias** (trusting "14/14" because a machine said so), **cognitive surrender** (letting the healer decide whether 403 or 404 is correct), and the **moral crumple zone** (the tester who gets blamed for a skip nobody reviewed).

The claim ledger and the oracle-diff gate are how you put that principle into practice. They make it visible who agreed to what.

---

### Communicating the result (example message to dev + PO)

> **Export feature: overnight agent run, reviewed.**
> Confirmed with traces: admin request, idempotent retry, UI journey.
> **Needs a decision:** Members now get 404 instead of 403 (R1). RFC allows either, but our UI copy depends on it. Intended?
> **Bug:** trashed projects appear in exports (BUG-412, R5). The test now runs as a known failure instead of being skipped.
> **Investigating:** export queue wait went from about 0 s to 3 m 55 s. Run time is unchanged. Likely environmental, not confirmed.
> **Not yet evidenced:** link expiry enforcement (only the field was checked), audit record (R4, no check). I've rejected 2 of 3 agent repairs because they changed expectations. Details in the ledger.

It's short, sorted by what each reader needs to act on, and clear about what is confirmed, suspected, and unknown.

---

### Career connection

- **QA:** the claim ledger is bug advocacy applied to *your own tooling's* claims.
- **SDET / test architect:** repair constraints, the oracle-diff gate, and trace policies are test-architecture decisions about who may change what, and what evidence comes with each change.
- **DevOps / cloud:** the queue-wait diagnosis and the presigned-URL credential-lifetime check are operational questions. They need you to read job timestamps, deployment diffs, and IAM session behavior.
- **Product ownership:** the 403/404 question is about user experience and support load as much as security. Bringing it to the PO as a decision, not a defect, is product work.

---

### Practical challenge (45–60 minutes)

Pick a recent automated run from your team. It can be agent-assisted or not; human-written "fixes" drift the same way.

1. List every claim the run report or PR description makes. Build a claim ledger with the five statuses above.
2. Run `git log -p` over the test directory for the last two weeks. Mark every diff that changed an assertion, an expected value, a timeout, or added a skip/fixme. Classify each as *mechanism* or *oracle*.
3. For one oracle change, find the rule or decision that justified it. If you can't find one, write the two-path message from Step 2B.
4. Identify one claim that is **environment-limited** (mock, emulator, stubbed third party) and write down what deployed evidence would look like and its cost.

**Completion evidence:** a ledger with at least 8 claims, a list of classified diffs, and one sent or drafted decision message.
**Checkpoint:** can you name at least one requirement that currently has **no executed evidence** even though the suite is green? If not, look again at audit, cleanup, and expiry behavior. Those are the ones most often missing.

**Team responsibility to practice:** propose the oracle-diff label in your next retro or test-strategy sync, with one real example from step 2 as the motivation.

---

### Sources

- Playwright — [Test agents (planner, generator, healer)](https://playwright.dev/docs/test-agents)
- Playwright — [Test annotations: skip, fixme, fail, slow](https://playwright.dev/docs/test-annotations)
- Playwright — [Trace viewer](https://playwright.dev/docs/trace-viewer)
- James Bach / Satisfice — [Responsibility is the Human Moat](https://www.satisfice.com/blog/archives/488082)
- James Bach / Satisfice — [Software Engineers Are Becoming More Like Lawyers](https://www.satisfice.com/blog/archives/488216)
- IETF — [RFC 9110, HTTP Semantics, §15.5.4 403 Forbidden](https://httpwg.org/specs/rfc9110.html#status.403)
- AWS — [Download and upload objects with presigned URLs (Amazon S3 User Guide)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
