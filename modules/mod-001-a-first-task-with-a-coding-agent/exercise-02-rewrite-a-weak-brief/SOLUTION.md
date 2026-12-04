# Exercise 02 — Rewrite a Weak Brief: Reference Solution

## 1. Solution overview

The exercise asks the learner to take a weak, under-specified brief and rewrite it into one a coding agent can actually execute without guessing. The skill being practiced is **naming the shape of the work**: what the inputs are, what the outputs must look like, what the agent is not allowed to do, and how a human will tell whether it succeeded.

A strong rewrite converts a prose wish into a contract. The reference answer below:

1. Diagnoses what the weak brief leaves ambiguous.
2. Produces a rewritten brief with five explicit sections: task, behavior, constraints, acceptance, context.
3. Explains the delta so the learner internalizes *why* each addition matters.
4. Provides a rubric so the learner (or a reviewer) can grade their own rewrites.

The paired learning file supplies its own weak brief for learners to rewrite ("Make the API return better errors"); this solution instead walks through a representative alternative — **"Make the login page better."** — to illustrate the same diagnostic and rewriting steps against a different domain. It is deliberately the kind of ticket that appears in real backlogs.

---

## 2. Worked answer or implementation

### 2.1 The weak brief (as given)

> **Ticket #482**: Make the login page better.

That is the entire ticket. In practice weak briefs look exactly like this: short, feature-shaped, and underspecified in every direction. Handing this to a coding agent gets a plausible but arbitrary diff — new copy, a new animation, a new library, maybe all three.

### 2.2 Diagnosis — what is missing

| Missing piece | What the agent will have to guess | Likely failure mode |
|---|---|---|
| **What "login page" means** | The URL, the file, which framework | Edits the wrong component. |
| **What "better" means** | Faster? More accessible? Nicer looking? Fewer bugs? | Optimizes the wrong axis. |
| **Who the user is** | End-users? Admins? Both? | Changes the wrong flow. |
| **What must not change** | Auth behavior, API contracts, URLs, analytics events | Silently breaks downstream systems. |
| **How we will know it worked** | Any acceptance criteria at all | Review becomes taste-based; no one knows when to merge. |
| **Context the agent needs** | Design system, auth backend, existing tests | Agent invents conventions that conflict with the repo. |

### 2.3 The rewrite

> **Task.** Improve perceived load time on the user-facing login page (`src/pages/Login.tsx`) so that the form is visible and interactive on first paint, without changing authentication behavior.
>
> **Behavior.**
> - The email and password fields and the submit button must be visible in the initial HTML response (no "flash of loading spinner" before the form appears).
> - All existing form validation, error messages, submit behavior, and analytics events fire exactly as before. The only user-observable change is that the form appears sooner.
> - Keyboard focus lands on the email field on first paint (unchanged from today — verify, do not remove).
>
> **Constraints.**
> - Do not add a new UI library, state manager, or auth library. Stay inside the existing React + Tailwind stack already used in `src/pages/`.
> - Do not change `POST /api/login` — request shape, response shape, status codes, cookies, and analytics events must be identical.
> - Do not change routing. The route is still `/login`.
> - All changes must respect the existing design tokens in `src/styles/tokens.css`. No new colors, spacings, or font sizes.
>
> **Acceptance.**
> 1. `npm run test` is green, including the existing `Login.test.tsx` suite.
> 2. Lighthouse on `/login` shows a Largest Contentful Paint no worse than main, and a First Contentful Paint no worse than main, measured on the same hardware.
> 3. Manual: load `/login` in Chrome with throttling set to "Fast 3G"; the form fields must be visible within one full second of first paint.
> 4. Manual: submit the form with valid and invalid credentials — both flows behave identically to main.
> 5. `git diff --stat` shows no changes under `src/api/` or `src/analytics/`.
>
> **Context.**
> - The page currently renders a `<Spinner />` while a `useAuth()` hook fetches session state; this is the root cause of the delayed form paint. The form does not actually depend on that fetch to render — see `src/pages/Login.tsx` lines 34–71.
> - Design system: `src/styles/tokens.css`, usage examples in `src/components/forms/*`.
> - Auth integration: `src/api/login.ts`. Do not edit.
> - Existing tests: `src/pages/Login.test.tsx`. Extend if needed; do not weaken.

### 2.4 Delta analysis (why each change matters)

- **"Make it better" → a single measurable goal (perceived load time).** An agent cannot optimize "better"; it can optimize one axis. Naming the axis prevents the agent from, say, rewriting the visual design when the real complaint is speed.
- **Added a scoped file path.** `src/pages/Login.tsx` tells the agent what to touch. Without this, it may edit a different `Login` component, a shared `AuthShell`, or both.
- **Enumerated forbidden changes.** Auth contract, routing, analytics — these are the invariants a well-meaning agent will break if not told explicitly. The brief now makes violating them a graded failure, not a surprise in review.
- **Acceptance is a mix of automated and manual checks.** Tests catch regressions; Lighthouse catches the actual goal; manual submit covers the invariant the tests may not exercise directly.
- **Context section tells the agent the suspected root cause.** The learner does not force an implementation, but names where to look and what *not* to touch. This cuts agent exploration time and nudges away from drive-by refactors.
- **Negative acceptance (`git diff --stat` shows nothing under `src/api/` or `src/analytics/`).** This is the fastest reviewable signal that an invariant held.

### 2.5 What the rewrite is deliberately *not*

- **Not a design document.** It does not dictate the solution (e.g., "use `Suspense`"). It names the goal, the invariants, and the fence.
- **Not exhaustive.** Five sections, each under a paragraph. A brief that becomes a specification document stops being delegable.
- **Not a wish list.** Everything in the acceptance section is something a human can actually check in a reasonable time.

---

## 3. Validation steps

A reviewer evaluating a learner's rewrite should walk the following checks:

1. **Read the rewritten brief without reading the original.** Could you implement it, or would you need to ask three clarifying questions? If you would need to ask, it is still weak.
2. **Find the one-sentence goal.** The rewrite should declare a single measurable objective. If there are three "goals" joined with "and," the brief is still under-specified; prioritize one.
3. **Enumerate the invariants.** List what must *not* change. If that list is empty, the rewrite is incomplete — every real system has invariants.
4. **Run the acceptance checks mentally.** Could you, as a human reviewer, tell within fifteen minutes whether the agent met them? If any check is subjective ("the page feels snappier"), rewrite it to be observable.
5. **Confirm the context section points, not teaches.** It should reference files and prior art, not re-explain the stack.
6. **Compare the rewrite to the original.** The learner should be able to show, for each added section, which specific gap it closes.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing rewrite scores ≥ 10/12 with no zeros.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Single measurable goal** | Vague ("better," "nicer"). | Measurable but bundled with other goals. | One axis, named, with a direction (reduce / add / preserve). |
| 2 | **Scoped surface** | No file or module named. | Names a module but not entry points. | Specific files, lines, or components. |
| 3 | **Enumerated invariants** | None. | Mentions one. | Lists the behaviors, contracts, and side-effects that must not change. |
| 4 | **Acceptance checks** | Subjective only. | Runnable but weak (tests only). | Mix of automated and manual, including at least one "negative" check that an invariant held. |
| 5 | **Context, not solution** | No context. | Context dictates implementation. | Points to prior art, names constraints, leaves the implementation to the agent. |
| 6 | **Delta explained** | Rewrite only, no reasoning. | Mentions some changes. | For each addition, learner can say which original gap it closes. |

Immediate fail conditions:
- Rewrite still contains the word "better," "nicer," or "cleaner" as the goal.
- No invariants listed.
- Acceptance is "the tests pass" alone (does not exercise the stated goal).

---

## 5. Common mistakes

- **Rewriting prose, not structure.** Adding adjectives ("make the login page *significantly* better, with *modern* design") does not help an agent. Structure does: task, behavior, constraints, acceptance, context.
- **Writing a design doc instead of a brief.** Prescribing the implementation ("use React Suspense with a streaming SSR shell") locks the agent out of simpler answers and merges two jobs — specifying the work and designing it — that should stay separate at this stage.
- **Acceptance that tests cannot fail.** "The page loads correctly" passes against any diff. Acceptance needs to be falsifiable.
- **Forgetting the invariants.** The most dangerous agent output is one that satisfies the stated goal while silently breaking an unspoken contract. Enumerating what must *not* change is as important as stating the goal.
- **Overloading one brief with three jobs.** "Make it faster, more accessible, and prettier" — split into three briefs. A coding agent will do a mediocre job of three goals or a good job of one.
- **Context sections that re-explain the codebase.** The context should *point*: file paths, doc links, "see also." If the context is longer than the task, it is probably doing the agent's exploration for it, which both bloats the prompt and encourages the agent to copy patterns verbatim rather than understand them.
- **Treating "add a new library" as neutral.** Weak briefs invite dependency sprawl. A good rewrite makes "no new deps" an explicit constraint when the task does not need one.

---

## 6. References

- Exercise brief: `lessons/mod-001-a-first-task-with-a-coding-agent/exercises/exercise-02-rewrite-a-weak-brief.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning) — ships the specific starter brief "Make the API return better errors."
- Module overview: `mod-001-a-first-task-with-a-coding-agent` in the learning repository — introduces the brief / run / review loop that this exercise reinforces.
- Next module: `mod-002-writing-briefs-and-spec-driven-delegation` extends brief-writing into spec-driven delegation and context packages.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.6* and *Measure 2.7*, which frame the practice of documenting intended behavior and acceptance before running an AI system on a task: https://www.nist.gov/itl/ai-risk-management-framework
