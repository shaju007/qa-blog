# QA Interview Q&A — Day 37

## Question: Security wants the customer portal's idle timeout cut from 30 minutes to 5. The ticket says, "One config value — no QA needed." Do you agree?

*This is an invented scenario. The utility, portal, numbers and log samples are hypothetical and illustrate the reasoning. They are not measured results from a real system.*

**Context:** A household energy supplier runs a web portal. Customers use it to submit meter readings, download bills, change the bank account (IBAN) their direct debit comes from, and apply for a hardship payment plan. The plan application is a long form: income, outgoings, uploaded documents and a free-text explanation. After a penetration test, the security lead opens a ticket: "Set session idle timeout to 5 minutes. OWASP recommends 2–5 minutes for high-value apps. One config value, no QA needed." The sprint is nearly full, and the engineering manager asks QA in planning whether that's fine.

## Answer

### The short answer

No. That doesn't mean the security goal is wrong, and it doesn't mean QA gets to pick the number. An idle timeout is not one value. It is how several layers behave together: the identity provider's session, the app session, API tokens, front-end timers and background requests. It also touches three quality areas that people usually test separately:

- **Security:** Does the timeout actually end the session on the server?
- **Accessibility:** Can people who need more time keep it, without losing their work?
- **Performance:** What happens when slow pages, uploads or a busy login service use up those five minutes?

Bach's [Heuristic Test Strategy Model](https://www.satisfice.com/download/heuristic-test-strategy-model) makes "quality criteria categories" their own focus area so that testers ask which criteria a change touches. This ticket touches at least three, and they pull against each other.

Keep two questions apart:

1. **What should the value be?** That is a risk decision owned by security and product, possibly per feature.
2. **Does the system behave as intended at that value?** That is testable, and it is where QA adds evidence.

### Step 1: Find out what problem the change is meant to solve

Before discussing minutes, ask for the exact pen-test finding. Teams often turn findings into the nearest thing they can configure. Common session findings include:

- the session is still valid on the server after logout
- there is no absolute timeout, so the session lives as long as there is activity
- the session ID is not renewed after login
- the timeout is enforced only in browser JavaScript

A 5-minute idle timeout fixes none of these. If the finding was "logout doesn't invalidate the server session," the ticket could ship and the vulnerability would remain.

Then check what the standards actually say:

- The [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) says common idle timeouts are "2-5 minutes for high-value applications and 15-30 minutes for low risk applications." It describes those as common ranges, not a rule. It also says every session should have an absolute timeout, and that expiry "must be enforced server-side."
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/session) (2025) says that at authentication assurance level AAL2, the inactivity timeout SHOULD be no more than one hour. It also says that "Session activity SHALL reset the inactivity timeout" and that the relying party MAY warn users before the session ends.

So 30 minutes is not obviously non-compliant, and 5 minutes is a choice, not a requirement. The portal also isn't uniformly high-value. Submitting a meter reading is low risk. Changing the IBAN that receives refunds is high risk.

A useful option to put on the table, not a recommendation to impose: keep a moderate idle timeout and require step-up re-authentication for sensitive actions such as changing the IBAN or contact email. That may lower risk more than a short global timeout, which mostly punishes slow users.

### Step 2: Show why "one config value" isn't one value

Ask the developers to draw, on a whiteboard or in the ticket, every timer involved:

| Layer | Question to ask |
|---|---|
| Identity provider (SSO) session | If the app session expires but the IdP session is still alive, does the user get logged straight back in silently? If so, the change does nothing for security. |
| App session (server) | What counts as "activity"? Is it any request, or only user-initiated requests? |
| Access/refresh tokens | Does a 15-minute access token outlive a 5-minute session? Does the refresh flow quietly extend the session? |
| Front-end timer | When does the warning appear? Is it timed from page load or from the server's last-seen request? |
| Background calls | The consumption chart refreshes every 60 seconds. Does that count as activity? |

The last row is where the system can fail in two opposite directions:

- **The timeout never fires.** If the chart's polling counts as activity, an unattended tab on a shared family computer stays logged in forever. The security control is ineffective, and nothing in the config shows it. The [OWASP testing guide](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout) measures idle time from the last HTTP request the server received. Automatic requests count unless the code excludes them.
- **The timeout fires while the user is working.** Typing into a form usually sends no requests. Someone spending eight minutes writing why they can't pay this month looks idle to the server. They press Submit, get the login page, and their explanation may be gone.

### Step 3: Accessibility is a requirement here, not a nice-to-have

[WCAG 2.2 Success Criterion 2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html) is Level A, the baseline most accessibility policies require. For each time limit set by the content, users must be able to turn it off, adjust it to at least ten times the default, or be warned and given at least 20 seconds to extend it with a simple action. The real-time, essential and 20-hour exceptions don't fit here.

The Understanding document says directly that a time limit set for security reasons still counts as set by the content. "It's a security control" is not an exemption.

The criterion does not dictate the number. It dictates what has to surround the number. Things to test:

- **Screen reader users:** Is the warning announced? Does focus move to the dialog, or does the warning only appear visually in a corner? Does a ticking countdown announce every second and drown out everything else? Test with at least one real screen reader/browser pair, such as NVDA with Firefox or VoiceOver with Safari, not just an automated scanner.
- **Keyboard and switch users:** Can "Stay signed in" be reached and pressed easily? Someone using a switch device may need well over 20 seconds just to get to the button if focus isn't moved to it.
- **Cognitive load and zoom:** Is the warning clear at 400% zoom? Does it say what will be lost?
- **Data loss:** [SC 2.2.6 Timeouts](https://www.w3.org/WAI/WCAG22/Understanding/timeouts.html) is Level AAA, so it is often not mandated. It asks that users be warned about inactivity that could cause data loss, unless the data is kept for more than 20 hours. For a hardship application, saving a draft is the most humane fix, whatever the legal minimum.

The people a 5-minute timeout hurts most overlap heavily with the people applying for hardship plans: older customers, people with disabilities, and people under stress gathering documents from another room.

### Step 4: Performance eats the timer

- **Slow responses:** If uploading a scanned bank statement takes 90 seconds on a weak mobile connection, does that count as activity, or does the session expire mid-upload? Test with network throttling, such as Chrome DevTools' "Slow 4G" preset.
- **Slow "extend" call:** At peak load, if the extend request takes 25 seconds, the user can press the button in time and still lose the session.
- **Background tabs:** Browsers may throttle timers in background tabs, so the client's countdown can drift from the server's clock. The warning may appear after the server has already expired the session.
- **Login load:** Shorter sessions mean more logins. Rough hypothetical numbers: 40,000 daily sessions, with 20% hitting the new timeout and re-authenticating once, adds 8,000 logins a day. If MFA sends a text message each time, that is 8,000 extra messages with real cost, all concentrated in busy periods such as an annual meter-reading campaign. Ask whether the identity provider and the SMS budget can handle that.

### Step 5: Evidence before the decision

Gather this before anyone argues about minutes:

1. **The original pen-test finding**, quoted exactly.
2. **How long users actually pause, per flow.** From server logs, a distribution of the longest gap between requests in a session. Illustrative only: if 18% of completed hardship applications include a gap longer than 5 minutes, a global 5-minute timeout would interrupt almost one in five people applying for help.
3. **Support tickets** that mention "logged out," "lost my form" or "had to start again" under the current 30 minutes.
4. **A short spike** (a time-boxed technical investigation) in a test environment at the new setting, run through a test matrix.

That matrix covers:

- **Server side:** after 5:01 of idle time, replaying the old session cookie gets a 401 Unauthorized or a redirect; logout invalidates the session on the server; the absolute timeout fires even with continuous activity.
- **Browser side:** the warning appears, is announced and can be used from the keyboard; "extend" works and is fast; two open tabs stay consistent; background polling does not count as activity; form data survives re-authentication, or the loss is at least announced.
- **What's local and what's deployed:** results from a local stack with a mocked IdP are not results against the real identity provider and CDN. Label which is which.

### What to say in the meeting

> "I'm not arguing with the security goal, and the number isn't my call. I'm flagging that this isn't a single value: we have at least four timers, and the chart's polling may stop the timeout from ever firing. I'd like the exact pen-test finding attached, because if it was about logout or absolute expiry, five minutes doesn't fix it. WCAG 2.2.1 is Level A, so whatever value we pick needs an accessible warning and a working extend action. I'd also like to see the log data on long gaps in the hardship flow before we pick a number. I can bring that and a test matrix to Thursday. If security needs a fix this sprint, step-up authentication on the IBAN change might cut more risk with less harm. Security and product should make that call."

This stays within QA's role. It names risks, asks for evidence, offers options and leaves the decision with the owners.

### Common weak answers

- **"Sure, it's config."** This ignores the interactions between layers and the chance that the control doesn't work at all.
- **"Five minutes is bad UX, so I'll push back."** That is an opinion against a security finding. Bring the gap data and the accessibility criterion instead.
- **"OWASP says 2–5, so it's correct."** That treats common ranges as a mandate and skips asking what the finding actually was.
- **"Run axe on the warning dialog."** Automated scanners won't tell you whether a switch user can extend in time or whether a countdown floods the screen reader.
- **Testing only that the logout happens.** The security test that matters is that the server rejects the old token. A redirect in the browser proves nothing.

### Practice artifact

For an app you know, write a **timeout behavior table** with one row per timer (IdP, app session, access token, refresh token, front-end warning). Give each row four columns: the configured value, what resets it, where it is enforced, and what the user loses when it fires. Then add one row per long flow showing the observed pause length. Gaps in that table usually point to the bugs.

### Follow-up questions

1. *Security agrees to step-up authentication for the IBAN change, but wants it to apply to the mobile app too, which uses long-lived refresh tokens. What changes in your test approach?* Hint: biometric re-authentication, backgrounded apps, token revocation, and what "idle" means on a phone.
2. *Product proposes autosaving the hardship form every 30 seconds. Doesn't that just reintroduce the keep-alive problem?* Hint: separate saving the draft from extending the session, and decide where the draft is stored and for how long, given that it holds sensitive financial data.

## Sources

- [W3C — Understanding SC 2.2.1 Timing Adjustable (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html): the turn-off/adjust/extend options, the 20-second minimum, and the explicit statement that security time limits count as set by the content. This is the core accessibility oracle for the answer.
- [W3C — Understanding SC 2.2.6 Timeouts (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Understanding/timeouts.html): the AAA criterion on warning about data loss from inactivity, with the 20-hour preservation alternative. Used for the draft-saving argument.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html): the 2–5 / 15–30 minute ranges, absolute timeouts, and server-side enforcement. Shows the ticket's "OWASP recommends" claim is a common range, not a mandate.
- [OWASP Web Security Testing Guide — Testing Session Timeout](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout): idle time is measured from the last HTTP request received, and expiry must be verified on the server. This is the basis for the polling and token-replay tests.
- [NIST SP 800-63B-4 — Session Management](https://pages.nist.gov/800-63-4/sp800-63b/session): activity resets the inactivity timer, a warning before expiry is optional, and the AAL2 inactivity guidance is "no more than 1 hour." Puts the 30-minute baseline in context.
- [Satisfice — Heuristic Test Strategy Model (James Bach, v6.3)](https://www.satisfice.com/download/heuristic-test-strategy-model): treats quality criteria categories as a distinct focus area of test strategy. Used to frame the change as touching security, usability/accessibility and performance at once, rather than as a single config check.
