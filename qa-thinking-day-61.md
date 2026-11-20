# QA Thinking — Day 61

## Testing a PATCH Endpoint: Every Field Has an Owner, a Rule, and a History

**Focus:** Practical API testing: contracts, business rules, permissions, and persistence
**Domain:** Energy retail (customer accounts and monthly instalment payments)
**Career thread:** SDET and test architecture: turning one analysis artifact into a test suite that stays maintainable

---

### Why today's lesson exists

Day 47 tested an API that made a single business change. Day 6 showed that hiding a button is not security. Today's problem is narrower and more common: **a partial-update endpoint where different fields have different owners.**

`PATCH` endpoints are easy to under-test. The happy path takes one request: send `{"monthlyInstalment": "95.00"}`, get `200`, done. But one URL can hide several separate problems:

- **Fields with different owners.** Some are owned by the customer, some by support staff, some by billing jobs. Some are computed and should never be written at all.
- **A merge format where `null` means something specific.** It is not "no change".
- **Two people editing the same record at the same time.** One of them silently undoes the other.
- **A write that touches more than one row.** It should leave an audit record, a regenerated payment schedule, and probably a notification.

The goal is a test design that treats the endpoint as **a set of fields, each with an owner, a rule, a lifecycle, and side effects**, not as one URL with one response code.

---

### Prerequisites and terms

You should already be comfortable sending HTTP requests from a client (curl, Postman, or a test framework) and reading status codes. New terms:

| Term | Meaning in this lesson |
|---|---|
| **Monthly instalment** (also "budget billing" or "advance payment") | A fixed amount the customer pays each month toward an estimated annual energy bill. A later reconciliation bill settles the difference between instalments paid and energy actually used. |
| **Recommended instalment** | A value the supplier computes from forecast consumption and price. It is read-only to the customer. |
| **Dunning block** | A flag that pauses payment reminders and collection, for example while a complaint is open. It is a support/finance decision. |
| **JSON Merge Patch** | A patch format (`application/merge-patch+json`, [RFC 7396](https://www.rfc-editor.org/rfc/rfc7396)). The patch document looks like the target. Members present are replaced, and **a member set to `null` is removed**. |
| **ETag / `If-Match`** | A version tag for a resource. The client sends `If-Match: "<etag>"` so the server only applies the write if the resource has not changed since the client last read it ([RFC 9110 §13.1.1](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match)). |
| **BOPLA** | *Broken Object Property Level Authorization*, [OWASP API3:2023](https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization). The user may access the object but reads or writes properties they shouldn't. This category merged the older "excessive data exposure" and "mass assignment" categories. |

---

### The scenario (hypothetical)

A fictional energy supplier exposes this endpoint to its customer app and its support-agent tool:

```http
PATCH /v1/supply-accounts/{accountId}
Content-Type: application/merge-patch+json
If-Match: "v17"
Authorization: Bearer <token>

{ "monthlyInstalment": "95.00", "instalmentEffectiveFrom": "2027-01-01" }
```

The story in the backlog says: *"As a customer, I can change my monthly instalment in the app so that my payments match my expected usage."*

That sentence leaves out most of what you need to test. Before writing any checks, take an idea from James Bach's [Heuristic Test Strategy Model](https://www.satisfice.com/download/heuristic-test-strategy-model): **analyse the product's elements, not just the feature description.** The HTSM's Product Factors include *Data*, with guidewords like **persistent data** and **lifecycle** (how a piece of data is created, modified, and deleted over time). They also include *Time*, with guidewords like **concurrency**. Read the story through those three guidewords and the hidden questions appear:

- **Persistent:** where does a changed instalment end up? The account row, the payment schedule, the collection service, the next bill, the audit log?
- **Lifecycle:** who created `recommendedInstalment`, who may change `dunningBlock`, what happens to `billingEmail` when it is removed?
- **Concurrency:** what if a support agent changes the account during a phone call while the customer edits it in the app?

The HTSM does not give you test cases. It gives you prompts for questions you would otherwise skip. The way to apply it at work is to bring those questions into refinement as a concrete table, not as a list of worries.

---

### The core artifact: a field-ownership matrix

This is the most useful thing you can bring to refinement for any `PATCH` or `PUT` endpoint. Every value below is **hypothetical**. In a real team, product and development fill in the cells, and you bring the empty table plus your questions.

| Field | Account holder | Authorized viewer | Support agent | System only | Business rule | Persists to / side effects |
|---|---|---|---|---|---|---|
| `monthlyInstalment` | write | read | write | — | ≥ 70% and ≤ 300% of `recommendedInstalment`; 2 decimals; EUR only | account, payment schedule, audit, confirmation email |
| `instalmentEffectiveFrom` | write | read | write | — | 1st of a month; change received by the 25th (Europe/Berlin) affects next month, later goes to the month after | payment schedule |
| `billingEmail` | write | read | write | — | valid address; **cannot be removed** (needed for legal notices) | account, audit, verification email to the new address |
| `recommendedInstalment` | read | read | read | write (forecast job) | computed | — |
| `dunningBlock` | **not visible** | not visible | write, reason code required | — | must carry `reasonCode` | collection service, audit |
| `internalRiskBand` | not visible | not visible | read | write | — | must **never** appear in customer responses |

Two things happen when you bring this to refinement:

1. **Empty or disputed cells become decisions.** Can an authorized viewer (say, a flatmate added to the account) change the billing email? If nobody knows, that is a product decision, and you have found it before the code exists.
2. **The matrix becomes the test design.** Each row × role becomes a parameterized check. This is where the SDET thread comes in, below.

---

### Questions to settle in refinement

These are the questions that change the test design. Ask them before the build, and leave with written answers:

1. **A forbidden field mixed with allowed ones.** A customer sends `{"monthlyInstalment": "95.00", "dunningBlock": true}`. Do we **reject the whole request** (my recommendation: atomic, explicit, easy to test) or **apply the allowed field and ignore the other**? Ignoring is friendlier to old clients, but it hides attacks and client bugs. Either answer is testable. *"Undecided"* is not.
2. **Unknown fields.** `{"monthlyInstalmnt": "95.00"}` (typo). Silently ignoring it means the customer sees `200` and nothing changed. Should that be a `400`/`422` that names the field?
3. **`null` semantics.** Under Merge Patch, `{"billingEmail": null}` means *remove the email*. If the rule says it cannot be removed, which error comes back, and is anything else in the patch applied?
4. **Concurrency policy.** Is `If-Match` **required**? A server can refuse unconditional writes with `428 Precondition Required` ([RFC 6585](https://www.rfc-editor.org/rfc/rfc6585#section-3)). If it is optional, which clients will skip it?
5. **Another customer's account ID.** `403` or `404`? Many teams pick `404` so they don't confirm the account exists. Agree on it so the check isn't guessing.
6. **What "done" means for persistence.** Is the change done when the account row is updated, or when the payment schedule and collection service reflect it? If the second part is asynchronous, what is the expected delay, and where can a tester observe it?

---

### Worked test design

Here is how the matrix turns into checks. Group them by the risk they address, not by HTTP method.

#### 1. Contract: the request and response shape

- `Content-Type: application/json` instead of `application/merge-patch+json`. Is it rejected with `415`, or quietly treated as the same thing? Either way, it should be **documented**.
- The response body follows the role-specific schema. A customer response **must not contain** `internalRiskBand` or `dunningBlock`. This is the "excessive data exposure" half of BOPLA, and OWASP's prevention advice applies directly: [validate responses against a schema that defines what each endpoint may return](https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization). Test it with a **strict** schema (`additionalProperties: false` for the customer view). A permissive schema passes even when internal fields leak.
- The response carries a new `ETag`, different from the one in the request.

#### 2. Business rules: boundaries with real numbers

Assume a hypothetical `recommendedInstalment` of **120.00 EUR**:

| Input | Expected | Why |
|---|---|---|
| `"84.00"` | accepted | exactly 70% |
| `"83.99"` | `422`, rule-specific error code | just under the minimum |
| `"360.00"` | accepted | exactly 300% |
| `"360.01"` | `422` | just over the maximum |
| `"95.005"` | `422` (or a documented rounding rule) | three decimals: is it rounded or rejected? |
| `95` (number, not string) | per the contract | type drift between clients |
| `"-10.00"`, `"0.00"` | `422` | nonsense values |

Then the **dependency** the boundaries hide: the limits depend on `recommendedInstalment`, which the forecast job recalculates. So test this: the customer reads the account (recommended = 120.00), the job recalculates to 100.00, and then the customer submits 84.00, now below 70% of the new value. **Which recommendation does the server validate against?** That is a real business question, and a concurrency question too.

For `instalmentEffectiveFrom`, test the cutoff at **24th 23:59** and **25th 00:00 Europe/Berlin**, sent from a client in a different time zone. Day 29 covered why the zone matters.

#### 3. Permissions: object level, then property level

**Object level (BOLA):** customer A's token on customer B's `accountId` gets `404` (or whatever was agreed). Check that B's record **has not changed** afterwards. Don't stop at the status code.

**Property level (BOPLA / mass assignment):** for each role, send every field that role is *not* allowed to write, alone and **mixed with an allowed field**. OWASP's [Web Security Testing Guide on mass assignment](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/20-Testing_for_Mass_Assignment) describes the same technique: find property names from responses, docs, and other endpoints, then try writing them. The mixed case is where real bugs live:

> A customer sends `{"monthlyInstalment": "95.00", "dunningBlock": true}`.
> The response is `403`. But the instalment **is** 95.00 on the next `GET`.

The server checked permissions *after* applying part of the patch. A status-code-only check passes here. Only a read-back catches it.

Also test:

- **Computed fields:** a customer writes `recommendedInstalment: "60.00"`. If accepted, it lowers their own minimum, so the customer can now set an instalment below the real rule.
- **Role downgrade:** an authorized viewer who was an account holder yesterday, with a token issued before the change. Does the API check the role at request time or trust what the token claims?
- **Agent writes:** allowed, but the audit record must show the **agent's identity and channel**, not the customer's.

#### 4. Persistence: prove where the change went

A `200` tells you the request was handled. It doesn't tell you the change persisted. For a successful instalment change, check:

1. `GET` returns the new value and a new `ETag`. Check through **every read path**: the customer-facing summary may be served from a cache or read model that refreshes later.
2. **Exactly one** audit record exists, with the old value, new value, actor, channel, and timestamp.
3. The payment schedule shows the new amount from the right month, **and the month before it still shows the old amount**. A schedule that rewrites past or already-submitted debits is a money bug.
4. Exactly one confirmation is sent. Replaying the request should not send a second email or write a second audit record.
5. If the collection service is asynchronous, the change reaches it within the agreed time. Where possible, test what happens when that service is **unavailable** at write time: does the change sit in a durable outbox, or is it lost while the API already said `200`?

#### 5. Concurrency: the lost update

This is the check most `PATCH` suites skip, and it is where `If-Match` matters. Per [RFC 9110 §13.1.1](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match), `If-Match` exists to prevent accidental overwrites when several clients act on the same resource. If the condition fails, the server must not perform the method, and it can respond `412 Precondition Failed`.

Scenario:

```
t0  Customer app   GET  → ETag "v17", instalment 120.00
t1  Support agent  GET  → ETag "v17"
t2  Support agent  PATCH If-Match "v17" {"monthlyInstalment": "150.00"}  → 200, ETag "v18"
t3  Customer app   PATCH If-Match "v17" {"monthlyInstalment": "95.00"}   → expected 412
```

Expected: the customer gets `412`, the value stays at 150.00, and the app shows a "this account changed, please review" message instead of a generic error.

Details to check:

- **Without `If-Match` at all**, what happens? If unconditional writes are accepted, the protection only works for clients that choose to use it.
- **Weak ETags.** RFC 9110 requires *strong* comparison for `If-Match`, so a weak tag (`W/"v17"`) never matches. If a proxy or compression layer turns strong ETags into weak ones, every conditional write fails. That shows up in a deployed environment, not on a developer's laptop.
- **The RFC's 2xx exception.** The same section lets a server return a success code when the requested change *appears to have already been applied*. So test lost-update protection with **different** payloads. A retried identical request may legitimately succeed.
- **Different fields edited at the same time.** The agent changes `dunningBlock` and the customer changes `billingEmail`. Merge Patch could combine both safely, but a version-based `If-Match` still rejects the second write. Is that the intended experience? This is a product question, so bring it to the PO with the evidence.

---

### An example check (unexecuted sketch)

This is **illustrative and not run against any system**. It shows the shape of the most important check: no partial application. It assumes hypothetical `api`, `fixtures`, and `audit` helpers.

```python
import pytest

FORBIDDEN_FOR_CUSTOMER = {
    "dunningBlock": True,
    "recommendedInstalment": "60.00",
    "internalRiskBand": "A",
}

@pytest.mark.parametrize("field,value", FORBIDDEN_FOR_CUSTOMER.items())
def test_forbidden_field_rejects_whole_patch(api, fixtures, audit, field, value):
    account = fixtures.account(recommended="120.00", instalment="120.00")
    before = api.as_holder(account).get_account()

    resp = api.as_holder(account).patch_account(
        {"monthlyInstalment": "95.00", field: value},
        if_match=before.etag,
    )

    # Assert the agreed status, not "any 4xx": a 422 for a bad amount
    # would wrongly pass a lenient check.
    assert resp.status_code == 403
    assert resp.json()["code"] == "FIELD_NOT_WRITABLE"
    assert resp.json()["field"] == field

    after = api.as_agent().get_account(account.id)   # privileged read-back
    assert after.monthly_instalment == "120.00"       # nothing applied
    assert after.etag == before.etag                  # no version bump
    assert getattr(after, field, None) != value
    assert audit.records_for(account.id, since=before.read_at) == []
```

Points to look at when this is reviewed:

- The read-back uses a **privileged** client. Reading back as the customer can't see `dunningBlock`, so the check would pass for the wrong reason.
- The status assertion is **exact**. If someone later loosens it to `assert resp.status_code >= 400`, that is a change to the oracle and should be reviewed as one.
- The test data comes from a fixture that creates its own account. Add cleanup, or an isolated tenant, so parallel runs don't share state.

---

### The SDET and test-architecture angle

The field-ownership matrix is **data**, not documentation. On a team with SDET or test-architecture responsibilities:

- Store the matrix as a versioned file next to the API spec (YAML or a table in the repo) and **generate** the role × field permission checks from it. When product adds a field, the matrix gets a new row in the same pull request. The missing row is visible in review.
- Add one **contract-level guard**: a check that fails when the API's schema has a writable field that has no row in the matrix. This turns "someone forgot to decide who owns this field" into a CI failure instead of a production bug.
- Keep the expensive checks (concurrency, async persistence, collection-service outage) as a small, named set in a slower pipeline stage. Run the cheap generated permission checks on every change.

That is the difference between writing tests and designing a check portfolio: one artifact drives the decisions, the checks, and the review.

---

### Reporting it: an example bug report

> **Title:** Customer PATCH applies `monthlyInstalment` even when the request is rejected for a forbidden field
>
> **Risk:** A request rejected with 403 still changes money-relevant data, with no audit record. Customers and support see an error but the payment schedule has changed.
>
> **Steps (staging, test account T-0412, hypothetical):** As account holder, `PATCH {"monthlyInstalment":"95.00","dunningBlock":true}` with a valid `If-Match`.
>
> **Observed:** `403 FIELD_NOT_WRITABLE`. A follow-up agent `GET` shows instalment 95.00 and ETag changed v17→v18. No audit record. The January payment schedule shows 95.00.
>
> **Expected (agreed in refinement on [date]):** The whole patch is rejected, with no changes and no version bump.
>
> **Not yet known:** whether the collection service received the new schedule, and whether other forbidden fields behave the same. I tested `dunningBlock` only.

Notice the last line. Saying what you have **not** verified keeps the report credible and tells the developer where to look next.

---

### Soft skill: arguing for atomic rejection without owning the decision

Developers may prefer "ignore unknown or forbidden fields" because it is forgiving to older app versions. That is a fair point, so don't treat it as an argument to win. Put the tradeoff in front of the PO in one paragraph:

> "If we ignore forbidden fields, a customer whose app sends a stale field sees success and believes something changed that didn't, and attempts to write protected fields leave no trace. If we reject the whole request, old clients that send extra fields will break, so we need to know which app versions send what. I can check production request logs for which fields clients actually send before we decide."

You have offered evidence you can collect, named the cost of each option, and left the decision with the people who own it.

---

### Practical challenge

**Scenario (hypothetical, sports-data domain):** A live-match data platform has `PATCH /v1/matches/{matchId}/events/{eventId}` for correcting recorded events (goal scorer, minute, event type). Roles: **data scout** (records events live), **supervisor** (approves corrections), **customer feed consumer** (read-only API client), and **system** (official-result import).

**Your tasks (about 60 to 90 minutes):**

1. Build a **field-ownership matrix** for at least six fields, including one computed field (for example `scoreAfterEvent`) and one that should be locked after the match is marked *official*.
2. Write **five refinement questions** whose answers would change your tests. At least one must cover `null` under Merge Patch, and one must cover what happens to downstream feeds when a goal's scorer is corrected.
3. Design **one lost-update scenario** (scout and supervisor editing at once) as a timeline like the one above, with the expected status codes and final stored state.
4. Write **one no-partial-application check** (pseudocode is fine) with a privileged read-back.

**Completion evidence:** one page (or a pull request to your team's test-design folder) containing the matrix, questions, timeline, and check. **Checkpoint:** someone else should be able to tell, for any cell in your matrix, which check covers it. If a cell has no check, either add one or write down why it is out of scope.

**Try it at work this week:** pick one real `PATCH` or `PUT` endpoint on your team. Bring an empty field-ownership matrix to the next refinement or code review, and count how many cells nobody could answer immediately. That number is a better argument for testability work than any general warning.

---

### Sources

- James Bach, [Heuristic Test Strategy Model (Satisfice)](https://www.satisfice.com/download/heuristic-test-strategy-model): Product Factors (Data: persistence and lifecycle; Time: concurrency) used to derive the question set. Also hosted by DevelopSense: [developsense.com/htsm](https://developsense.com/htsm).
- OWASP, [API3:2023 Broken Object Property Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization): property-level exposure and mass assignment, with prevention guidance (allowlist writable fields, schema-validate responses).
- OWASP, [Web Security Testing Guide: Testing for Mass Assignment](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/20-Testing_for_Mass_Assignment).
- IETF, [RFC 9110 §13.1.1 If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match): preventing lost updates, `412`, strong comparison, the "already applied" 2xx exception.
- IETF, [RFC 7396 JSON Merge Patch](https://www.rfc-editor.org/rfc/rfc7396): `null` removes a member.
- IETF, [RFC 6585 §3, 428 Precondition Required](https://www.rfc-editor.org/rfc/rfc6585#section-3).
- MDN, [If-Match header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Match): practical reference for client behaviour.

*All accounts, amounts, thresholds, roles, endpoints, and rules in this post are invented for teaching and do not describe any real supplier or platform.*
