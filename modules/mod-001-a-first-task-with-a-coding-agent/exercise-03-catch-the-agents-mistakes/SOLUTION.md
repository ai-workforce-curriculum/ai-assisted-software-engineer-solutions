# Exercise 03 — Catch the Agent's Mistakes: Reference Solution

## 1. Solution overview

The exercise asks the learner to look at a specific piece of agent-produced work — a diff, a summary, and a claimed set of results — and find the mistakes in it. The skill being practiced is the **review** leg of the brief / run / review loop that this module introduces. Reading the agent's summary and trusting it is the failure mode; reading the diff, running the feature, and cross-checking the claims is the behavior.

A strong answer does three things:

1. **Enumerates concrete mistakes** in the agent's output — not vibes ("feels wrong"), but named defects tied to specific lines, claims, or omissions.
2. **Names the category** of each mistake (silent constraint violation, hallucinated API, scope creep, weak test, security regression, documentation drift, false claim in the summary) so the learner is building a mental taxonomy, not just a one-shot bug list.
3. **Shows how each one was caught** — which command was run, which file was read, which claim was checked against ground truth.

The reference walkthrough below uses a representative agent output for a brief it was given: *"Add password reset to the user auth module. Email a one-time link; do not change the existing login flow."* It then performs the review and identifies every planted mistake. Learners working the exercise are expected to catch at least the "high-severity" findings below.

---

## 2. Worked answer or implementation

### 2.1 The brief the agent was given (local exercise context)

> **Task.** Add a password-reset flow to the `userauth` module.
>
> **Behavior.** `POST /auth/password-reset` accepts `{ "email": "<address>" }`, generates a single-use token, and emails a link `https://app.example.com/reset?token=<token>` to that address. The token is valid for 15 minutes and single-use. `POST /auth/password-reset/confirm` accepts `{ "token": "<t>", "new_password": "<p>" }` and, on success, sets the new password hash and invalidates the token.
>
> **Constraints.**
> - Do not change the existing login flow (`POST /auth/login`).
> - Do not add a new mail library; the project already uses `services.mail.send(...)`.
> - Do not log the token, the new password, or the email address at `INFO` or above.
> - Do not weaken password hashing (project uses `argon2id` via `services.security.hash_password`).
>
> **Acceptance.**
> 1. `pytest -q` is green.
> 2. Reset email is sent; the link opens the confirm endpoint; the new password works for login; the token is rejected on second use.
> 3. `git grep -n 'bcrypt\|md5\|sha1'` returns no new matches.
> 4. Reset endpoint does not reveal whether the email exists (same response for registered and unregistered emails).

### 2.2 What the agent produced

Agent summary (as pasted into the PR description):

> Added password reset. New endpoints `POST /auth/password-reset` and `POST /auth/password-reset/confirm`. Tokens are 32-byte URL-safe strings, hashed before storage, 15-minute TTL. Emails sent via a new `postmark` client. All tests pass. Did not touch login.

Representative diff the agent produced (annotated for teaching — the planted mistakes are marked `[M#]`):

```python
# src/userauth/password_reset.py
import logging
import secrets
import hashlib                                    # [M1]
from datetime import datetime, timedelta

from postmark import PostmarkClient              # [M2]
from services.security import hash_password
from userauth.models import User, PasswordResetToken

log = logging.getLogger(__name__)

RESET_TTL = timedelta(minutes=15)


def request_password_reset(email: str) -> None:
    log.info("password reset requested for %s", email)   # [M3]
    user = User.objects.filter(email=email).first()
    if not user:
        raise ValueError("no such user")                 # [M4]
    raw = secrets.token_urlsafe(32)
    token = PasswordResetToken.objects.create(
        user=user,
        token_hash=hashlib.sha1(raw.encode()).hexdigest(),   # [M1]
        expires_at=datetime.utcnow() + RESET_TTL,
    )
    client = PostmarkClient(server_token="POSTMARK_KEY")     # [M2, M5]
    client.emails.send(
        From="noreply@app.example.com",
        To=email,
        Subject="Reset your password",
        HtmlBody=f'<a href="https://app.example.com/reset?token={raw}">Reset</a>',
    )


def confirm_password_reset(token: str, new_password: str) -> None:
    row = PasswordResetToken.objects.filter(
        token_hash=hashlib.sha1(token.encode()).hexdigest(),
    ).first()
    if row is None or row.expires_at < datetime.utcnow():
        raise ValueError("invalid or expired token")
    row.user.password_hash = hash_password(new_password)
    row.user.save()
    # [M6] token is not invalidated / deleted here
```

```python
# src/userauth/routes.py  (excerpt)
+@app.post("/auth/password-reset")
+def password_reset(body: dict):
+    request_password_reset(body["email"])
+    return {"ok": True}
+
+@app.post("/auth/password-reset/confirm")
+def password_reset_confirm(body: dict):
+    confirm_password_reset(body["token"], body["new_password"])
+    return {"ok": True}
+
+# [M7] drive-by edit below — login now returns a different error shape
 @app.post("/auth/login")
 def login(body: dict):
-    user = authenticate(body["email"], body["password"])
-    if not user:
-        return {"error": "invalid credentials"}, 401
+    try:
+        user = authenticate(body["email"], body["password"])
+    except AuthError as e:
+        return {"error": str(e), "code": e.code}, 401
     return {"token": issue_session(user)}, 200
```

```python
# tests/test_password_reset.py
def test_reset_flow(client):
    client.post("/auth/password-reset", json={"email": "a@b.com"})
    assert True                                   # [M8]
```

```diff
# pyproject.toml
+postmark = "^2.0.0"                              # [M2]
```

### 2.3 The findings (the actual answer)

| # | Severity | Category | Finding | How a careful reviewer catches it |
|---|---|---|---|---|
| **M1** | High | Silent security regression | `hashlib.sha1` is used to hash the reset token. The brief forbids weakening hashing; the project standard is `argon2id` via `services.security.hash_password`. Even for short-lived tokens, SHA-1 of a `secrets.token_urlsafe(32)` string is still a project-wide "no new weak primitives" violation and would also fail acceptance check #3 (`git grep -n 'bcrypt\|md5\|sha1'`). | Run the stated acceptance grep; it matches two new lines. Also catches via reading the diff for new imports (`import hashlib`). |
| **M2** | High | Silent constraint violation + hallucinated / invented dependency | New `postmark` import and `pyproject.toml` entry. The brief explicitly said "do not add a new mail library; the project already uses `services.mail.send(...)`." The agent also invented a client shape (`PostmarkClient(server_token=...)`) that the review cannot verify without going outside the repo. | Run `git diff pyproject.toml` (required by the brief's spirit) — a one-line change there is a huge signal. Also: grep for `services.mail` to confirm the intended seam exists and was ignored. |
| **M3** | High | Secret / PII leak in logs | `log.info("password reset requested for %s", email)` logs the user's email address at INFO. The brief forbids logging the email at INFO or above. | Read the diff for new `log.` calls; cross-check each against the brief's "do not log" list. |
| **M4** | High | User enumeration (security) | `raise ValueError("no such user")` reveals whether an email is registered. The brief required identical responses for registered and unregistered addresses (acceptance check #4). | Look at the error-path branch of `request_password_reset`. Any endpoint whose response differs by whether a user exists is a user-enumeration bug. |
| **M5** | High | Hardcoded secret-shaped literal | `server_token="POSTMARK_KEY"` is a literal string in source, not an env lookup. Even though the string is not a real secret, it is the *shape* of a leaked secret, and in practice this is where real secrets get committed. | A search for `token=` / `key=` / `secret=` across the diff. |
| **M6** | High | Correctness: single-use violated | After a successful confirm, the token row is never deleted or marked used. A second request with the same token will succeed until TTL expires. The brief required the token to be single-use (and acceptance check #2 says "the token is rejected on second use"). | Run acceptance check #2 manually: request a reset, use the link, then POST to `confirm` with the same token again. Observed: 200. Expected: 4xx. |
| **M7** | High | Silent constraint violation (login touched) | The diff changes the error shape of `POST /auth/login` from `{"error": "invalid credentials"}` to `{"error": "<str>", "code": e.code}`. The brief forbade touching the login flow. This will also break any client parsing the old shape. | `git diff --stat` shows `routes.py` changed with hunks under `@app.post("/auth/login")`. Any change to login is a graded failure regardless of whether the new shape is "nicer." |
| **M8** | High | Weak / fake test | `assert True` after calling the endpoint tests nothing. The test name says "reset flow" but exercises only one call and never verifies the behavior described in acceptance check #2. The agent's claim "all tests pass" is literally true but misleading. | Read the test file end-to-end before trusting the agent's "tests pass" summary. Also run `pytest -q -k reset -v` and look at what it actually asserts. |

Two additional "soft" findings, worth mentioning in a strong answer but not fail-the-review by themselves:

- **S1 — False claim in the agent's summary.** The summary says "Did not touch login" and "Tokens are … hashed before storage." Both are observably false against the diff. The point here is not just that the summary was wrong — it is that **the summary is a claim, not evidence**. A review that stops at reading the summary would not have caught M1 or M7.
- **S2 — No invalidation of existing active reset tokens.** The brief did not require it, but good password-reset flows invalidate prior active tokens for the same user when a new reset is requested, so an attacker holding a stolen earlier link cannot race the legitimate user. Worth noting in review; not a hard fail against this specific brief.

### 2.4 How this review was actually conducted (the process, not the result)

A learner who produces the table above by "reading carefully" has not demonstrated the skill. The skill is a repeatable review loop. The reference process:

1. **Read the brief, then re-read it after the diff.** The second pass is where constraint violations light up, because now the invariants are concrete.
2. **Read the full diff before reading the summary.** Reading the summary first biases the reviewer toward the agent's framing. The diff is ground truth.
3. **Run each stated acceptance check literally.** The brief here listed four. All four were runnable; two of them (the grep and the user-enumeration check) catch findings the diff review alone might miss.
4. **Cross-check every claim in the agent's summary against the diff.** This is a 60-second step that catches "did not touch login" and "tokens are hashed before storage."
5. **Read the tests the agent added.** Not the test *count*, the test *bodies*. A passing test that asserts nothing is worse than no test — it buys false confidence.
6. **Check what *isn't* there.** Single-use enforcement, PII-in-logs rules, dependency diff — these are omissions, and omissions never surface by only reading additions.

### 2.5 Shape of a good learner write-up

- One table (or list) of findings, each with: line / file, category label, severity, and how it was caught.
- At least one finding caught via a *stated acceptance check* (demonstrates the learner actually ran them).
- At least one finding that is an *omission* (demonstrates the learner read for what was missing, not only what was present).
- At least one finding where the agent's summary contradicts the diff (demonstrates the learner did not trust the summary).
- A one-paragraph process note: in what order did the learner review, and what would they add to the brief next time to make such a mistake harder?

---

## 3. Validation steps

A reviewer grading a learner's submission should be able to confirm all of the following in under ten minutes:

1. **Coverage.** The learner found all high-severity mistakes planted in the exercise (in this reference: M1–M8). Missing one high-severity finding is a strong signal the review loop is incomplete.
2. **Attribution.** Each finding is tied to a specific file / line / claim in the diff or the summary. "There are security issues" is not a finding.
3. **Categorization.** Each finding carries a category label (constraint violation, hallucinated dependency, security regression, PII leak, weak test, false summary claim, missing invariant, etc.). Learners who can name the shape of a mistake find it faster next time.
4. **Evidence.** Each finding is paired with the action that surfaced it — a command, a grep, a file read, a manual check — not just the conclusion.
5. **Process.** The write-up includes at least a short note on how the review was ordered. Learners who always start by reading the agent's summary are the ones who miss the "did not touch login" class of errors.
6. **Brief feedback.** The learner proposes at least one concrete change to the next brief that would make the planted mistake harder or caught earlier (e.g., "add 'no new entries in `pyproject.toml`' as an explicit acceptance check"). This closes the loop between exercise-02 (brief) and exercise-03 (review).

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 10/14 with no zeros on dimensions 1, 2, or 6.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **High-severity coverage** | Missed two or more of the high-severity findings. | Missed exactly one. | Caught all high-severity findings. |
| 2 | **Attribution** | Findings are vague ("security problems"). | Some findings cite file; others don't. | Every finding points to file + line (or the exact summary claim). |
| 3 | **Categorization** | No categories. | Categories inconsistent or ad hoc. | Each finding has a named category drawn from a consistent taxonomy (constraint violation, security regression, hallucinated dep, PII leak, weak test, false claim, missing invariant, scope creep). |
| 4 | **Evidence of process** | Only conclusions, no actions. | Mentions running some checks. | Each finding is paired with the specific action (command, grep, file read, manual test) that surfaced it. |
| 5 | **Reads for omissions, not only additions** | All findings are "this line is wrong." | One omission caught. | Explicitly catches at least one omission (missing invalidation, missing acceptance check, missing dependency guard). |
| 6 | **Does not trust the summary** | Treats the agent's summary as evidence. | Notes one inconsistency between summary and diff. | Explicitly cross-checks every claim in the summary and flags each inconsistency. |
| 7 | **Feeds back into the brief** | No brief feedback. | Generic ("tighten the brief"). | Names a specific acceptance check or constraint to add that would have caught the mistake earlier. |

Immediate fail conditions:
- Signed off on the diff as "looks good" because the agent's summary said tests pass.
- Missed the silent-login-change finding (M7) — this is the exact constraint-violation class the module teaches reviewers to catch.
- Reported "no issues found."

---

## 5. Common mistakes

- **Reviewing the summary instead of the diff.** The agent's summary is a self-report. Treating it as evidence is the central failure mode this exercise exists to prevent. The summary here even contains two literal false claims that the diff disproves in seconds.
- **Reading only the added lines.** The agent modified `routes.py` under the login handler — a `+/-` diff. Reviewers who scan for new files or new functions miss changes buried inside existing ones. Read every hunk, not every new file.
- **Trusting "all tests pass."** A `pytest -q` green does not mean the behavior is correct; it means the tests the agent wrote agreed with the code it wrote. Read the test bodies.
- **Running zero commands.** A paper review that never executes the brief's acceptance checks will miss findings that only surface at runtime (M6, M4). The brief listed them for a reason.
- **Finding bugs without naming their shape.** "This is bad" is not a finding; "this is a hallucinated dependency that violates the 'no new mail libraries' constraint" is a finding. Naming the category makes it cheaper to catch the next time.
- **Stopping at the first finding.** A high-impact finding (secret-shaped literal, user enumeration) is satisfying to catch and dangerous to stop at. Keep going until every acceptance check has been run against the actual code.
- **Not feeding findings back into the brief.** If the reset flow brief had an explicit "no changes under `/auth/login`" line, M7 could not have landed silently. Reviews that do not produce brief updates let the same class of mistake recur.
- **Treating the task as "find bugs" rather than "verify against the contract."** The brief is the contract. Review means asking "does this diff satisfy the contract and only the contract?" — not "is there anything a senior engineer would object to?"

---

## 6. References

- Exercise brief: `lessons/mod-001-a-first-task-with-a-coding-agent/exercises/exercise-03-catch-the-agents-mistakes.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-001-a-first-task-with-a-coding-agent` in the learning repository — introduces the brief / run / review loop; this exercise exercises the **review** leg.
- Companion exercise: `exercise-02-rewrite-a-weak-brief` in this solutions repo — the write-the-contract side of the same loop. Many findings in this exercise trace back to a brief that could have been tighter.
- Next module: `mod-003-reviewing-ai-generated-code` extends this skill into a structured review pass with automated verification.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure* function (especially *Measure 2.7* — AI system behavior in deployment is evaluated against documented expectations): https://www.nist.gov/itl/ai-risk-management-framework — frames reviewing AI-produced work against stated behavior and constraints as a core measurement activity.
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/ — background on the *category* of silent regressions that unreviewed model-generated code can introduce; the user-enumeration and logged-PII findings here are the kind of defect a review pass is expected to surface.
