# Exercise 01 — Brief Three Genres: Reference Solution

## 1. Solution overview

The exercise asks the learner to write briefs for three different **genres** of work and notice how the shape of a good brief changes with the shape of the job. One generic brief template does not survive contact with the real backlog; what you specify, what you leave open, and what counts as "done" all vary by genre.

The three genres practiced in this reference answer:

1. **Bug fix.** A specific, observable defect must stop happening; the goal is narrow correctness and no collateral damage.
2. **Feature addition.** A new user-visible capability must exist where none did; the goal is a working surface the learner can demo and keep.
3. **Refactor.** No behavior changes, but the internal shape of some code must change; the goal is an invariant held under a diff.

A strong answer for this exercise does two things: it produces one concrete brief per genre that is tight enough to delegate, and it names — in plain language — how the genres differ in what the brief has to say. Most learners nail one genre and treat the other two as variations of it; this solution models all three head-to-head so the deltas are visible.

---

## 2. Worked answer or implementation

Each brief below uses the same five sections the module teaches — **task, behavior, constraints, acceptance, context** — so the per-genre differences are isolated to the content, not the shape.

### 2.1 Genre A — Bug fix

> **Task.** Fix the bug where submitting the signup form twice in quick succession creates two user records for the same email.
>
> **Behavior.**
> - Submitting the signup form more than once for the same email in the same session results in exactly one user record, regardless of how fast the clicks arrive or whether the form was resubmitted after a slow network round-trip.
> - On the second submission, the user sees the same success state they would have seen from the first.
> - All existing validation (email format, password length, terms-of-service checkbox) continues to fire exactly as before.
>
> **Constraints.**
> - Fix must handle the race on the server side. A pure client-side button-disable is not sufficient (the bug reproduces via `curl` and via the mobile app, both of which bypass the web button).
> - Do not change the response shape of `POST /api/signup` (clients depend on `{ id, email, created_at }`).
> - Do not add a new dependency. We already have Postgres unique constraints and a Redis instance; use one of those.
> - Do not alter the password-hashing code path in any way.
>
> **Acceptance.**
> 1. A new test in `tests/api/test_signup.py` sends two concurrent `POST /api/signup` requests with the same email (using `asyncio.gather` + the test client) and asserts exactly one user row exists in the DB afterward.
> 2. The existing signup happy-path and validation tests remain green (`pytest tests/api/test_signup.py`).
> 3. Manual: `curl -X POST /api/signup ...` fired twice in a shell loop produces one user row (check with `psql -c "select count(*) from users where email='...'"`).
> 4. `git diff --stat` shows no changes under `src/auth/hashing/` or `src/api/schemas/`.
>
> **Context.**
> - Current handler: `src/api/signup.py`, function `create_user`.
> - The `users` table already has a `unique` index on `lower(email)` (see migration `0023_users_email_unique.sql`). The current code catches the `IntegrityError` but re-raises as a 500 instead of returning the existing row.
> - A ticket from the mobile team notes the same bug reproduced on a flaky-network retry, which is why a client disable alone will not close this out.

### 2.2 Genre B — Feature addition

> **Task.** Add an "Export to CSV" button to the user-facing `/reports` page that lets a signed-in user download the currently filtered report as a CSV file.
>
> **Behavior.**
> - A new button labeled "Export to CSV" appears on `/reports`, visually consistent with the existing "Print" button (same component, same position — right-aligned in the header bar).
> - Clicking the button downloads a file named `report-<YYYY-MM-DD>.csv` containing the exact rows the user currently sees after filters are applied (not the unfiltered dataset).
> - The CSV columns match the on-screen columns in the same order, with human-readable headers (not DB column names).
> - Dates render as ISO-8601 (`YYYY-MM-DD`); currencies render with no symbol, two decimals, and a period decimal separator; booleans render as `true` / `false`.
> - The button is disabled while an export is in flight and shows a spinner inside it; it re-enables on success or error.
>
> **Constraints.**
> - Server-side generation only. Do not stream the full result set to the browser and serialize there. Our tables routinely have 50k+ rows and the browser lock-up is not acceptable.
> - Reuse the existing `ReportsQuery` class in `src/reports/query.py` for filter evaluation. Do not re-implement filter logic.
> - No new frontend dependency. We already have `papaparse` and a `useDownload` hook; do not add a second CSV lib or a new download util.
> - Respect the existing permission check on `/reports`; a user who cannot see the page cannot hit the export endpoint either.
>
> **Acceptance.**
> 1. New endpoint `GET /api/reports/export.csv?...filters` returns `text/csv` with the correct `Content-Disposition` filename and the filtered rows.
> 2. New Playwright test `e2e/reports-export.spec.ts` logs in, applies two filters, clicks Export, and verifies the downloaded file's first row (headers) and row count match the on-screen view.
> 3. Existing `/reports` tests (`tests/pages/reports.test.tsx`) remain green.
> 4. Manual: a user with no reports access gets a 403 from the export endpoint (same as they would from the page).
> 5. `git diff --stat` shows no changes under `src/auth/` or `src/reports/query.py` (the latter is reused, not modified).
>
> **Context.**
> - Page component: `src/pages/Reports.tsx`.
> - Existing report-rendering route: `GET /api/reports?...filters`. The new export route should accept the identical filter query-string parameters.
> - Filter evaluation: `src/reports/query.py`, class `ReportsQuery`.
> - CSV helper already in repo: `src/utils/csv.ts` (wraps `papaparse`).
> - Design: match `src/components/ui/Button.tsx` "secondary" variant used by the Print button.

### 2.3 Genre C — Refactor

> **Task.** Extract the duplicated pagination logic currently inlined into `UsersList`, `OrdersList`, and `AuditLogList` into a single `usePaginatedQuery` hook, and change the three call sites to use it.
>
> **Behavior.**
> - User-observable behavior of all three pages is unchanged: same URL params (`page`, `page_size`), same default page size, same loading states, same empty state, same error state, same keyboard shortcuts, same analytics events.
> - The three list pages all import the new hook from `src/hooks/usePaginatedQuery.ts` and no longer contain their own `useState` for page, `useEffect` for refetch, or inlined URL-sync logic.
> - `grep -r "usePaginatedQuery" src/` returns exactly four locations: the hook definition, and the three call sites.
>
> **Constraints.**
> - Pure refactor. No change in behavior, no change in URL shape, no change in rendered markup, no change in network traffic (including the order of requests).
> - No change to the backend API.
> - Do not introduce a state-management library (Redux, Zustand, etc.) — the hook stays local.
> - Do not merge any other outstanding work into this diff. If you see a small adjacent bug, open a separate ticket; do not mix fix and refactor.
>
> **Acceptance.**
> 1. The existing component tests for all three pages (`tests/pages/Users.test.tsx`, `Orders.test.tsx`, `AuditLog.test.tsx`) pass unchanged — no test modifications permitted except typing adjustments.
> 2. A new unit test `tests/hooks/usePaginatedQuery.test.ts` covers: initial page from URL, page navigation updates URL, URL change updates fetch params, loading / error / empty states.
> 3. Playwright suite `e2e/lists.spec.ts` (if present) is green with no changes.
> 4. `git log -- src/pages/UsersList.tsx src/pages/OrdersList.tsx src/pages/AuditLogList.tsx` shows a single commit on top of main (the refactor); the diff per file deletes more lines than it adds.
> 5. Line count of each list page is lower than before; `wc -l` on the three files combined is reduced by at least 60 lines.
>
> **Context.**
> - Call sites (current inlined versions):
>   - `src/pages/UsersList.tsx`, lines 22–104.
>   - `src/pages/OrdersList.tsx`, lines 19–91.
>   - `src/pages/AuditLogList.tsx`, lines 25–118.
> - URL-sync utility already in repo: `src/hooks/useSearchParamState.ts`. Reuse it.
> - Data fetching: all three use the same `useQuery` from `@tanstack/react-query`; the hook should wrap it, not replace it.

### 2.4 Decision rationale — how the three genres differ

A learner who has written only one of these briefs will notice that each section leans different in each genre:

| Section | Bug fix | Feature | Refactor |
|---|---|---|---|
| **Task** | Names the defect. | Names the capability + the user. | Names the structural change. |
| **Behavior** | What must stop happening. | What now exists where nothing did. | *Nothing changes* — the hardest sentence to write. |
| **Constraints** | Where the fix must live; what not to touch. | What tech stack to stay inside; perf shape. | What must stay byte-identical: URL, markup, network traffic. |
| **Acceptance** | A failing test becomes a passing test. | A new flow is demoable; an invariant (auth, perms) still holds. | **Negative acceptance dominates**: diffstat, grep, line counts, byte-identical tests. |
| **Context** | Points at the exact line and prior art. | Points at adjacent features to mimic. | Enumerates every call site that must change together. |

The headline for the learner is:

- **A bug-fix brief lives or dies on its failing test.** If you can't describe the failing test precisely, you don't yet understand the bug and should not delegate it.
- **A feature brief lives or dies on its acceptance demo.** If you can't say what a human would click to see it work, the agent can't tell either.
- **A refactor brief lives or dies on its invariants.** If you can't name what must *not* change, you're asking the agent to make a change and also judge whether the change was okay — two jobs, bad outcomes.

### 2.5 What this exercise is deliberately *not* teaching

- **Not: "every brief follows an identical template."** It doesn't. The five section headers stay; the weight inside them shifts.
- **Not: "every brief fits in one screen."** The refactor brief listed three line ranges. If your feature touches ten files, the context section grows. The budget is "as short as possible without forcing the agent to guess."
- **Not: "briefs replace design docs."** Where a real design decision exists (which pagination model, which schema shape), that belongs upstream of the brief, not inside it.

---

## 3. Validation steps

A reviewer evaluating a learner's three briefs should walk these checks in order:

1. **Can you sort the three briefs by genre without reading the title?** If the three briefs look interchangeable, the learner wrote the same brief three times. The genre should be legible from the acceptance section alone.
2. **For the bug-fix brief: is there a failing test described?** Not "add a test," but a specific scenario with inputs and expected outputs. If no, send it back.
3. **For the feature brief: can you say what you would click, in what order, to see it work?** The acceptance section should answer this without you reading the context.
4. **For the refactor brief: is there a negative-acceptance line?** Something like `git diff --stat`, `grep`, or "no changes under X." If the entire acceptance is "tests pass," the brief is weak — passing tests do not prove no behavior changed.
5. **Scan all three for forbidden phrases.** "Make it better," "clean up," "improve," "nicer." These belong in retrospectives, not briefs.
6. **Check the constraints section of each brief.** The bug fix should list files it must not touch. The feature should list libraries it must not add. The refactor should list the user-observable shape it must not change.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2 per brief, then sum across genres. 15/18 is a passing total; no single brief may score below 4/6.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Genre-appropriate task sentence** | Could be any genre. | Names scope but not the specific defect / capability / structural change. | Reader can identify genre in one line. |
| 2 | **Behavior tuned to genre** | Generic prose. | Describes positive behavior only (misses the genre-specific flavor). | Bug: names the defect; feature: names the surface; refactor: asserts "nothing changes." |
| 3 | **Constraints that reflect the genre's risks** | None. | Mentions one. | Bug: fences the fix; feature: fences stack and perf; refactor: fences URL/markup/network. |
| 4 | **Acceptance that proves the genre goal** | Subjective. | Tests pass only. | Bug: new failing-test-becomes-passing; feature: demoable flow; refactor: negative checks (diffstat, grep, byte-identical tests). |
| 5 | **Context that points, not teaches** | No file paths. | File paths without line numbers or prior art. | Precise references + "see also" for adjacent patterns. |
| 6 | **Explicit delta vs. the other two genres** | No comparison. | Mentions differences vaguely. | Can articulate why the same template produced three different acceptance sections. |

Immediate fail conditions (any single one fails the submission):

- A refactor brief whose acceptance does not include at least one "nothing changed" check.
- A bug-fix brief that lacks a specific reproduction or failing-test description.
- A feature brief that leaves the user-visible surface unstated.
- All three briefs identical in structure and emphasis.

---

## 5. Common mistakes

- **Writing one brief three times.** Learners pick a template and plug in different nouns. The "behavior" section of a refactor brief should look *different* from the "behavior" section of a feature brief — not the same prose with a different verb.
- **Treating a refactor like a mini-feature.** If the acceptance section says "users can now…," you wrote a feature brief, not a refactor brief. A refactor's win condition is invisibility.
- **Treating a feature like a design doc.** If the brief dictates how to lay out the component, which hooks to use, and where to store state, the agent has nothing to decide. Over-specifying the implementation is almost as bad as under-specifying the behavior.
- **Bug fixes without a reproduction.** "Fix the duplicate signups bug" is a wish. "Fix the race where two concurrent POSTs to `/api/signup` with the same email create two users" is a brief. The reproduction is the brief.
- **No negative acceptance.** Every genre benefits from a check that something *did not* happen (no new deps, no change in URL shape, no file touched under X). Feature briefs skip this most often because the author is focused on the new surface.
- **Mixing jobs.** A refactor brief that mentions "and while you're there, also fix this small bug" produces a diff no one can review. Each brief = one job.
- **Forgetting the agent will take constraints at face value.** "Prefer not to add a dependency" reads as optional. "Do not add a new dependency" reads as a hard line. The brief is a contract, not an aspirational prose.
- **Context that re-explains the stack.** "This project uses React with TypeScript…" — the agent can read `package.json`. Context should be "look at `src/components/forms/Form.tsx` for the pattern we follow here," not a tutorial.

---

## 6. References

- Exercise brief: `lessons/mod-002-writing-briefs-and-spec-driven-delegation/exercises/exercise-01-exercise-01-brief-three-genres.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-002-writing-briefs-and-spec-driven-delegation` in the learning repository — introduces the five-section brief template (task / behavior / constraints / acceptance / context) that each of the three genre briefs above follows.
- Previous exercise in the sequence: `mod-001-a-first-task-with-a-coding-agent/exercise-02-rewrite-a-weak-brief` (same solutions repo) — practices the same five-section structure against a single under-specified brief; this exercise generalizes that skill across genres.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.6* and *Measure 2.7*, which frame the practice of documenting intended behavior and acceptance before running an AI system on a task: https://www.nist.gov/itl/ai-risk-management-framework
