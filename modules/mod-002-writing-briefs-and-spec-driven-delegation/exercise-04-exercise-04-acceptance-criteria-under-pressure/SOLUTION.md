# Exercise 04 — Acceptance Criteria Under Pressure: Reference Solution

## 1. Solution overview

The exercise asks the learner to write acceptance criteria for a brief under conditions where the obvious criteria will not hold: the deadline is short, the scope is broader than one afternoon, the system is partially observable, and the "good enough" line is genuinely ambiguous. "Under pressure" is not a mood — it is a set of real constraints that force the brief author to choose which criteria earn their spot in the brief and which get deferred.

A learner who has written acceptance criteria only for clean, small briefs tends to default to one of two bad shapes when the pressure rises:

- **Everything matters** — a ten-item acceptance list that nobody has time to run, so reviewers skip half of it and silently merge.
- **Nothing specific matters** — "it works and tests pass," which is unfalsifiable.

Neither of those is acceptance criteria; both are abdications. The skill being practiced here is **ruthless prioritization** of acceptance checks: which three to five criteria are the ones that, if they fail, force a rollback — and which "nice to verify" items get moved to a follow-up, logged explicitly, and delegated to monitoring rather than to the PR gate.

This solution walks through a worked example — shipping a payment-method update to a live checkout flow with 48 hours before a holiday freeze — and shows how acceptance criteria compress under that pressure while preserving the parts that must not be dropped.

---

## 2. Worked answer or implementation

### 2.1 The scenario (grounding for the acceptance criteria)

> **Brief.** The checkout page currently supports credit card only. The product team has asked for Apple Pay to be added as a second payment option on `/checkout` by Friday (48 hours from now), so that it is live before the holiday freeze.
>
> **Context.** Checkout is the single highest-revenue surface in the product. The existing credit-card flow must not change. The payment processor (`src/payments/processor.ts`) already exposes an `applePay()` method. The team has eight engineers but only one can review a checkout PR this week. Rollback is a feature-flag flip (`FLAG_APPLE_PAY`), which is already wired to default off.

The brief itself is normal shape. The pressure is on the acceptance criteria: a long list stalls the ship; a vague list ships risk. What follows is the acceptance section that would actually land.

### 2.2 The acceptance criteria that ship

> **Acceptance.** All five criteria must pass before `FLAG_APPLE_PAY` is enabled in production. Feature-flag rollback is the first-line response to any failure after launch.
>
> 1. **Credit-card happy path is byte-identical.** A diff of the credit-card submit payload before and after this change, captured via the existing `tests/e2e/checkout-cc.spec.ts` harness, shows zero bytes changed. (Negative acceptance: the primary invariant.)
> 2. **Apple Pay happy path works end-to-end on staging.** Submit a $1.00 test order via Apple Pay in Safari on iOS 17, using the sandbox processor. The order appears in the `orders` admin console with `payment_method='apple_pay'`, `status='authorized'`, and the sandbox processor logs show a single successful call.
> 3. **Flag off = no visible change.** With `FLAG_APPLE_PAY=false` (default), the checkout page is pixel-identical to the main-branch build — same markup, same tests, same network traffic. `tests/e2e/checkout-cc.spec.ts` passes unchanged.
> 4. **Rollback rehearsed.** Flip `FLAG_APPLE_PAY` from true to false in staging under live traffic (via the existing `scripts/flag.sh`), confirm the Apple Pay button disappears within 30 seconds, confirm no in-flight credit-card submissions failed during the flip. Recorded in `docs/launches/apple-pay-rehearsal.md`.
> 5. **Error paths return money, not silence.** With the sandbox processor configured to fail the authorize call, submitting Apple Pay shows the user a "Payment failed. Please try another method." error, logs the failure to Sentry with `payment_method='apple_pay'`, and does *not* create an order record.
>
> **Explicitly deferred to post-launch monitoring (not gated on launch, but tracked):**
>
> - Apple Pay button visual QA across all supported browsers (only Safari gated).
> - Analytics parity: Apple Pay orders should fire the same `order_submitted` event as credit-card orders. Verified via the staging analytics dashboard within 24h of ramp-up; a dashboard alert is in place.
> - Accessibility audit of the Apple Pay button. Logged as a follow-up ticket (`ACC-4821`) with a one-week SLA.
> - Load test of the Apple Pay flow at sustained peak traffic. Not required for 10% ramp-up; required before 100%.

### 2.3 Decision rationale — why these five, not more, not fewer

The underlying triage: for each candidate acceptance criterion, ask **"if this fails after launch, does it force a rollback?"** If yes, it gates the launch. If no, it gets deferred to monitoring, a follow-up ticket, or a later ramp stage.

| Candidate | Rollback-worthy? | Verdict | Where it went |
|---|---|---|---|
| Credit-card byte-identical. | Yes — breaking the dominant revenue path is a P0. | **Gates launch** | Acceptance #1. |
| Apple Pay sandbox happy path. | Yes — if the new flow is broken, nothing works. | **Gates launch** | Acceptance #2. |
| Flag-off parity with main. | Yes — if the flag doesn't actually isolate the change, we have no rollback. | **Gates launch** | Acceptance #3. |
| Rollback rehearsal. | Yes — unrehearsed rollbacks fail during real incidents. | **Gates launch** | Acceptance #4. |
| Error path handling. | Yes — silent failures leak money and erode trust, hard to roll back after the fact. | **Gates launch** | Acceptance #5. |
| Cross-browser visual QA. | No — one browser's cosmetic issue does not justify a rollback; is cheap to fix in a hotfix. | Defer | Monitoring + follow-up ticket. |
| Analytics parity. | No — rollback for a missing event is overkill; alerting catches regression. | Defer | Dashboard alert, 24h window. |
| Accessibility audit. | No — ethically important, but a two-day freeze is not when to add an audit bottleneck. | Defer | Follow-up with one-week SLA. |
| Load test at 100% traffic. | No — we aren't going to 100% at launch; 10% ramp doesn't need it. | Defer | Prerequisite for 100% ramp. |

Five gates, four explicit deferrals. The deferrals are not quiet omissions; they are named with an owner and a next step.

### 2.4 The explicit-deferral discipline

Pressure does not reduce the number of things that matter. It reduces the number of things that can be checked *before launch*. The author's job is to decide which checks live on which side of the launch line and to make that boundary visible.

Three rules for deferrals:

1. **Every deferred criterion must be written down somewhere the launch owner can see it.** Silent deferrals become excuses in the postmortem.
2. **Every deferred criterion gets an owner and a time-box.** "We'll get to the accessibility audit someday" is not a deferral; it is a lie.
3. **Monitoring replaces the pre-launch check only if the monitoring actually exists and alerts.** "We'll watch the dashboard" without an alert is not monitoring; it is wishful thinking.

### 2.5 Negative acceptance under pressure

The one category that becomes *more* important under pressure, not less, is **negative acceptance** — checks that something that was true before is still true. These are cheap to verify (diff tools, byte compare, test re-run) and catch the worst class of failure (silent regression of the dominant flow).

In this brief, negative acceptance is the first criterion for a reason: the single largest risk of a Friday payment change is not that the new flow breaks (the feature flag catches that), but that the old flow quietly stops working at 100% traffic.

### 2.6 What a learner should *not* do under pressure

- **Not: drop the rehearsal to save a day.** Launch rehearsal is the single most skipped item under time pressure and the single most frequent root cause in rollback-failure postmortems.
- **Not: delete the negative acceptance line because it's "obvious."** The fastest-reviewable, most important check is the first to get cut; recover it before cutting anything else.
- **Not: ship with analytics skew unmonitored.** Deferral requires an alerting path. If no alert exists, add one or keep the acceptance.
- **Not: define acceptance by what tests exist today.** Pressure tempts authors to say "ship when tests pass." Tests cover what was written; pressure usually means you are writing new behavior for which tests do not yet exist.

---

## 3. Validation steps

A reviewer evaluating a learner's acceptance criteria submission under pressure should:

1. **Count the gates.** More than seven? Almost certainly over-specified under time pressure and nobody will run them all. Fewer than three? Almost certainly under-specified. The sweet spot for a short-fuse launch is three to five.
2. **Find the negative acceptance.** At least one criterion must verify that something that was true before is still true (byte diff, test suite unchanged, no file touched under a path). If no negative criterion, the submission is incomplete.
3. **Find the rollback rehearsal.** For any change that ships behind a flag, the flag must have been exercised. For changes without a flag, rollback should be via `git revert` with the revert PR pre-drafted. Absence of rollback discipline is a fail.
4. **Find the error path.** Payment, auth, data, and any destructive operation must have an explicit error-path acceptance. "The happy path works" is not acceptance for anything that touches money or state.
5. **Find the deferral list.** Pressure makes deferral necessary; deferral discipline is what distinguishes a thoughtful "ship small, monitor hard" from a hopeful "ship and pray." Each deferred item should have an owner and a time-box.
6. **Ask: for each gate, who runs it, and can they finish it before the deadline?** An acceptance criterion that requires access to a resource the author does not have is aspirational, not real.
7. **Ask: if two of these criteria failed silently, which would you discover first?** If the answer is "I wouldn't," that criterion is monitoring, not acceptance. Move it.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 12/14 with no zeros.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Ruthless gate count** | 10+ items, unreviewable in time. | 6–9 items, some unneeded. | 3–5 items, all rollback-worthy. |
| 2 | **Negative acceptance** | None. | One vague ("nothing broke"). | Specific byte / diff / test-unchanged assertion on the dominant pre-existing flow. |
| 3 | **Rollback discipline** | None. | Flag mentioned but not exercised. | Rehearsed rollback with a written owner and a time-stamped artifact. |
| 4 | **Error path acceptance** | Only happy path. | Mentions failure but not how it's observable. | Specific failure injection + specific user-visible + logging behavior. |
| 5 | **Explicit deferral list** | Silent omissions. | Says "we'll handle these later." | Each deferred item named with owner, time-box, and monitoring path. |
| 6 | **Runnability within the deadline** | Requires resources the author doesn't have. | Could be done, but not by the named deadline. | Every gate has a named runner who can finish it in time. |
| 7 | **Match to the actual risk shape** | Criteria don't match where the risk is. | Some match, some don't. | Every gate maps to a specific thing that would force rollback if it fell. |

Immediate fail conditions:

- Acceptance is "all tests pass" with no specific behavioral checks.
- The dominant pre-existing flow has no negative-acceptance line.
- No rollback plan, or a plan that has not been rehearsed.
- Deferrals are silent (not listed anywhere).
- Error paths for money/auth/data are not covered.

---

## 5. Common mistakes

- **Writing acceptance that cannot be run.** "The user experience is improved" is a wish. Every acceptance line must have a runnable check, even if the runner is a human doing a specific action.
- **Over-specifying under pressure.** Fifteen acceptance criteria under a 48-hour deadline means reviewers will skip most of them. Choose the five that matter and name the rest as deferrals.
- **Under-specifying under pressure.** The opposite error: "ship when it looks right." This is not acceptance; it is abdication. Even under pressure, the five criteria must be concrete.
- **Silent deferrals.** Pressure forces trade-offs. Trade-offs have to be *visible*. Deferring an accessibility audit without logging a follow-up is how exercises in ruthless prioritization become excuses in postmortems.
- **Confusing acceptance with monitoring.** Acceptance happens before launch; monitoring happens after. "We'll watch the dashboard" is monitoring. Move it to the monitoring section and name the alert. If no alert exists, you have no monitoring.
- **Treating the feature flag as magic.** Flags only enable rollback if the rollback has been rehearsed. Flipping a flag for the first time during an incident is itself a risk.
- **Dropping negative acceptance to save time.** Negative acceptance is the cheapest check and catches the worst class of failure. It is the last thing to cut, not the first.
- **Ignoring the error path for money/auth/data.** Any change that touches money, authentication, or persistent state must have an explicit error-path acceptance, even under pressure. Silent failures in these domains are catastrophic.
- **Writing acceptance in isolation from the rollback path.** The acceptance criteria and the rollback plan are two halves of one artifact. Writing one without the other is why launches fail.

---

## 6. References

- Exercise brief: `lessons/mod-002-writing-briefs-and-spec-driven-delegation/exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning) — supplies the specific pressure scenario; the triage method (gates vs. deferrals, negative acceptance, rehearsed rollback) applies regardless of the specific scenario shipped.
- Companion exercises in the same module: `exercise-01-exercise-01-brief-three-genres` and `exercise-02-exercise-02-triage-five-weak-briefs` — both produce briefs; this exercise turns up the heat on their acceptance sections.
- Module overview: `mod-002-writing-briefs-and-spec-driven-delegation` in the learning repository — introduces the five-section brief template; "acceptance" is section four.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure 2.7* and *Manage 2.2*, which frame the practice of defining pre-deployment acceptance criteria and post-deployment monitoring as paired artifacts: https://www.nist.gov/itl/ai-risk-management-framework
