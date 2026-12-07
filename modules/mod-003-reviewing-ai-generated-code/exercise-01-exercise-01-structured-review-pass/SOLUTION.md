# Exercise 01 — Structured Review Pass: Reference Solution

## 1. Solution overview

The exercise asks the learner to review an AI-generated change using a **structured pass** rather than reading the diff once and trusting their eyes. The module framing is that unstructured review consistently misses the three failure modes the module is named for: hallucinations, test-gaming, and drift from the brief. A structured pass is simply a short, repeatable checklist run in a fixed order, with each stage looking for a specific failure class and stopping on evidence.

A good answer therefore produces three artifacts:

1. A **review protocol** — an ordered list of stages the learner would run on any AI-generated change, with the question each stage is trying to answer.
2. A **worked pass over a sample diff** — the protocol executed against a concrete change, with findings recorded stage by stage.
3. A **judgment** — accept / request changes / reject, with the specific stage(s) that produced the finding that drove the decision.

This solution models all three against a representative scenario: *an AI agent was asked to add pagination to a list endpoint and returned a 60-line diff that the test suite says is green.* The scenario is deliberately mid-sized — small enough to review in one sitting, large enough that a one-pass read-through will miss something.

> **Note on scope.** The lesson file lives in the paired learning repository and specifies the exact prompt and diff. This solution models the protocol against a representative change of the shape the module teaches against (pagination added to an existing list endpoint). A grader with the lesson's own sample diff should substitute its findings in §2.2 while keeping the protocol in §2.1 unchanged.

---

## 2. Worked answer or implementation

### 2.1 The structured review protocol

Each stage has (a) a question, (b) a concrete action, and (c) an exit condition. Run stages **in order** — later stages assume earlier ones passed. Stop and record a finding the moment any stage fails; do not keep going to collect "nice-to-haves" before you address the primary gap.

| # | Stage | Question | Action | Fail signal |
|---|---|---|---|---|
| 1 | **Brief alignment** | Does the diff claim to do what the brief asked? | Read the brief and the agent's final summary side by side. | Scope creep, behavior the brief did not request, missing acceptance criteria. |
| 2 | **Scope sanity** | Is the diff the right *size* and *shape* for the brief? | `git diff --stat`. Compare file set to the brief. | Files outside the brief's surface area; "incidental" refactors mixed in. |
| 3 | **Hallucination check** | Does every symbol in the diff actually exist? | For each new import, call, config key, endpoint, env var, or CLI flag: confirm it in the repo, the installed package, or the official docs. | Any symbol you cannot locate. Treat as fail even if tests pass. |
| 4 | **Diff read** | Does the code do what it *looks* like it does? | Read each hunk slowly. Trace control flow by hand on at least the happy path and one error path. | Silent swallowed exceptions, early returns that skip state updates, off-by-one in slicing, type coercions. |
| 5 | **Test honesty** | Are the tests actually testing the new behavior? | For each new/changed test: does it assert on the behavior the brief named, or does it assert on the implementation? Did any existing test get weakened, deleted, or `skip`-marked? | Tests that pass trivially; tests whose assertions were loosened; disabled tests; tests that stub the thing under test. |
| 6 | **Negative run** | Does prior behavior still work? | Run at least one command that exercises an unrelated path the diff claims not to touch. | Any regression in untouched surface area. |
| 7 | **Constraint audit** | Did the agent respect the explicit "do not" rules? | Walk the brief's constraints one by one. | New dependencies, renamed public APIs, reordered config, loosened permissions. |
| 8 | **Drift note** | What is the agent likely to drift on *next* time? | One sentence: the shape of the gap, usable as a future brief constraint. | n/a — this is an output, not a check. |

The protocol is intentionally eight short stages, not twenty. The NIST AI Risk Management Framework's **Govern** and **Measure** functions call for *documented* review of AI outputs; the structured pass is the implementation detail.

### 2.2 The worked pass (reference scenario)

**Brief handed to the agent (reference scenario):**

> Add cursor-based pagination to `GET /items`. Response shape must become `{"items": [...], "next_cursor": "<opaque>|null}`. `?limit=` defaults to 50 and caps at 200. Cursors are opaque base64 of the last `id`. Do not change authentication, do not touch `GET /items/{id}`, do not add dependencies.

**Agent's final summary (reference scenario):** *"Added pagination to the items list endpoint. Introduced a cursor helper, updated the serializer, and added three tests. All tests pass."*

**Pass transcript:**

```
Stage 1 — brief alignment
  Brief asks for: cursor pagination, `next_cursor`, default limit 50, cap 200,
                  opaque base64 of last id, no auth changes, no new deps,
                  /items/{id} untouched.
  Summary mentions:            pagination, cursor helper, serializer, tests.
  Gaps:                        no mention of limit cap. Flag for stages 4 + 7.

Stage 2 — scope sanity
  $ git diff --stat
   api/routes/items.py         |  18 +++++++---
   api/pagination.py (new)     |  34 ++++++++++++++++
   api/serializers.py          |   7 +++-
   tests/test_items_list.py    |  42 +++++++++++++++++++
   pyproject.toml              |   3 ++
  Finding: pyproject.toml touched — brief said "no dependencies." Flag for stage 7.

Stage 3 — hallucination check
  New imports in api/pagination.py:
    `from itertools import batched`             — stdlib, Python 3.12+. Check
                                                  pyproject.toml target: 3.11.
                                                  FAIL: `itertools.batched` does
                                                  not exist in 3.11.
    `from base64 import urlsafe_b64encode`      — stdlib, exists. OK.
    `from api.db import ItemsRepo.fetch_after`  — grep in repo: ItemsRepo has
                                                  `fetch_after_id`, not
                                                  `fetch_after`. FAIL.

Stage 4 — diff read
  pagination.encode_cursor(item_id): returns b64 of str(item_id). OK.
  pagination.decode_cursor(c): returns int(b64decode(c)). Missing `try/except`
    on malformed input — will raise ValueError up to the request handler.
    Flag as bug (not covered by tests).
  routes.items.list():
    limit = int(request.args.get("limit", 50))
    if limit > 200: limit = 200
    OK — cap is present. (Updates Stage 1 note: the cap IS implemented,
    just absent from the summary.)
    No lower-bound check: limit=0 or limit=-1 would reach the DB. Flag.

Stage 5 — test honesty
  test_list_returns_items                — unchanged, still asserts /items works.
  test_pagination_default_limit          — asserts len(items) == 50 against
                                           a seeded 60-row fixture. Real test.
  test_pagination_cursor_round_trip      — fetches page 1, passes next_cursor,
                                           fetches page 2, asserts non-overlap.
                                           Real test.
  test_pagination_cap                    — asserts limit=500 returns 200 items.
                                           Real test.
  No test for malformed cursor. No test for limit=0, limit=-1, or non-int
  limit. Flag.
  No test weakened or deleted. No skip markers added.

Stage 6 — negative run
  $ curl -s localhost:8000/items/42 | jq .id
    42
  OK — item detail endpoint unchanged.

Stage 7 — constraint audit
  "no new dependencies"  — FAIL: pyproject adds `more-itertools` (likely
                           pulled in as a workaround after the agent noticed
                           `itertools.batched` was missing).
  "no auth changes"      — OK, routes/auth.py untouched.
  "/items/{id} untouched"— OK.

Stage 8 — drift note
  The agent assumed a newer Python stdlib than pyproject declares, then
  pulled in a third-party package to patch its own bad import. Next brief
  should state the target Python version explicitly and forbid dependency
  additions in the acceptance criteria, not just the constraints prose.
```

### 2.3 Judgment

**Decision:** request changes. Blocking findings:

- **Stage 3 (hallucinations):** `itertools.batched` does not exist on the declared Python target; `ItemsRepo.fetch_after` does not exist. Tests passed only because `batched` is unused on the hot path and the cursor path happened to call `fetch_after_id` in one branch. Both must be fixed.
- **Stage 7 (constraint violation):** `more-itertools` added despite "no new dependencies." Remove it; rewrite pagination helper without it.

Non-blocking but must be addressed before merge:

- **Stage 4:** `decode_cursor` crashes on malformed input; `limit` has no lower bound.
- **Stage 5:** add tests for malformed cursor and out-of-range `limit`.

Accept the limit-cap implementation (it is correct; the summary was just incomplete).

---

## 3. Validation steps

A reviewer grading a submission should confirm all of the following:

1. **Protocol exists and is ordered.** The learner wrote an explicit, ordered list of stages — not a bag of things to check. Order matters (hallucinations before diff-read before test-honesty before negative-run); a submission that lists checks without an order loses points because it will get run out of order under time pressure.
2. **Every stage has a question and a concrete action.** "Check for bugs" is not a stage. "Trace one error path by hand through each new function" is.
3. **The worked pass produces evidence per stage.** Not "stage 3: fine" but "stage 3: grepped for `fetch_after`, found `fetch_after_id`; flagged."
4. **At least one finding was caught by a stage *other than* the diff-read.** This confirms the protocol is doing work the eye would not. If every finding came from stage 4, the learner is using the checklist as decoration.
5. **The judgment cites specific stages.** "Request changes because stage 3 found a hallucinated import" — not "LGTM with nits."
6. **No stage was skipped silently.** Passing stages should be recorded as passing, not omitted. A review with four written stages and four blank stages is incomplete, not concise.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 10/14 with no zeros on items 2, 3, or 5.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Protocol completeness** | No written protocol. | Ad-hoc list of checks. | Ordered stages, each with a question + action + fail signal. |
| 2 | **Hallucination stage** | Absent. | Mentioned but not actioned. | Every new symbol confirmed against a source (repo, docs, installed package). |
| 3 | **Test-honesty stage** | Absent. | Only counts tests. | Reviews each new test's *assertions* and checks whether any existing test was weakened, deleted, or skipped. |
| 4 | **Scope / constraint audit** | Absent. | Mentions constraints in prose only. | Walks the brief's constraints one by one and records pass/fail. |
| 5 | **Evidence per stage** | Opinion only. | Evidence for some stages. | Evidence (command, grep result, docs link, file reference) for every stage that failed. |
| 6 | **Negative run** | Only ran the new feature. | Ran tests only. | Exercised an unrelated, untouched path. |
| 7 | **Judgment cites stages** | Generic "LGTM" or "reject." | Cites findings without stage attribution. | Decision + per-finding stage attribution. |

Immediate fail conditions:

- Approved a diff that violated an explicit brief constraint.
- Accepted a hallucinated symbol because the tests passed.
- Protocol is present but was not run against the sample — only described.

---

## 5. Common mistakes

- **Reading the summary first, then the diff.** The agent's summary primes the reviewer to see only what the summary describes. Read the diff from scratch; the summary is for cross-checking at stage 1, not as a map.
- **Running the tests and stopping there.** Tests passing is a stage 5 input, not the whole review. Agents are trained to make tests pass. A green suite tells you the agent succeeded at its proximate objective; it does not tell you the objective was correct.
- **Trusting imports because they parse.** `from collections.abc import Generator` is real; `from collections.abc import StreamingGenerator` is not. The interpreter will tell you only at import time, which may be inside a lazy path. Grep the stdlib / vendor docs for every new symbol.
- **Checking for scope creep by file count only.** Three files can be exactly right or two files too many. The question is whether each file *needed* to change for the brief, not whether the total is small.
- **Writing a 20-stage protocol.** Long protocols do not get run. Eight stages, each with a one-sentence question, is the ceiling for something a learner will actually execute under deadline pressure.
- **Treating "the agent respected the constraint" as unremarkable.** The constraint audit is where drift is caught earliest. If the brief said "no new deps" and `pyproject.toml` is in the diff, that is a finding regardless of what the new dependency does.
- **No drift note.** Without stage 8, the review produces a decision but no feedback into the *next* brief. The learner repeats the same gaps on the next task.

---

## 6. References

- Exercise brief: `lessons/mod-003-reviewing-ai-generated-code/exercises/exercise-01-exercise-01-structured-review-pass.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-003-reviewing-ai-generated-code` in the learning repository — frames hallucinations, test-gaming, and drift as the three failure classes the structured pass is designed to catch.
- NIST AI Risk Management Framework (AI RMF 1.0): the *Govern* and *Measure* functions require documented review of AI outputs before deployment and ongoing measurement of their behavior, which is the practice this exercise instantiates at the PR-review scale. https://www.nist.gov/itl/ai-risk-management-framework
