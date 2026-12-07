# Exercise 03 — Build a Context Package: Reference Solution

## 1. Solution overview

The exercise asks the learner to assemble a **context package** for a brief — not the brief itself, but the ancillary set of file pointers, snippets, prior decisions, and conventions the agent needs to do the work without inventing its own version of the codebase's norms.

The context package sits between two failure modes:

- **Too little context.** The agent invents patterns that conflict with the repo, reads unrelated files to figure out conventions, and produces diffs that look reasonable but violate unwritten rules.
- **Too much context.** The agent gets a dump of thirty files, loses the signal in noise, and spends its budget summarizing the context instead of doing the work. Worse, large dumps leak unrelated code into agent-visible surface area.

A good context package is *curated*, not *comprehensive*. It names the handful of files the agent should read, the handful of patterns it should imitate, and the handful of decisions already made that the agent should treat as settled. It explicitly *excludes* everything else.

This solution builds a worked context package for a representative brief — adding a new "recently viewed items" widget to a dashboard — and walks through the curation decisions. The brief itself is not the artifact being graded; the *package attached to the brief* is. A learner who can produce a tight context package has also implicitly learned what a brief should *not* contain.

---

## 2. Worked answer or implementation

### 2.1 The companion brief (short form, for grounding only)

> **Task.** Add a "Recently Viewed Items" widget to the user dashboard (`/dashboard`) that shows the five most recently viewed catalog items for the signed-in user.
>
> **Behavior.** Widget appears in the left sidebar of the dashboard, under the existing "Shortcuts" widget. Shows up to five items, most recent first. Each item renders the item thumbnail, name, and last-viewed timestamp. Clicking an item navigates to its detail page. Empty state: "No items viewed yet."
>
> **Constraints.** Match the existing widget visual pattern (card + header + list). No new UI library. No new API dependency beyond what's listed in the context package.
>
> **Acceptance.** [see brief for runnable checks]

The rest of this solution focuses on the context package that ships *with* this brief.

### 2.2 The context package

Delivered as a single Markdown file (`context.md`) attached to the brief. Six sections, each tight on purpose.

```markdown
# Context package: "Recently Viewed Items" widget

## 1. Where the work lives
- Target page: `src/pages/Dashboard.tsx` (lines 48–96 render the sidebar).
- New component goes at: `src/components/widgets/RecentlyViewed.tsx` (file does not exist yet).
- Widget export goes at: `src/components/widgets/index.ts`.

## 2. Patterns to imitate (not re-derive)
- Widget shape: see `src/components/widgets/Shortcuts.tsx` — the widget you are adding sits directly below this one. Match its card wrapper, header styling, list density, and keyboard behavior exactly. Deviations will be rejected at review.
- List-item row shape: see `src/components/lists/ItemRow.tsx` (thumbnail + name + timestamp pattern already exists).
- Empty state: see `src/components/widgets/Shortcuts.tsx` lines 61–74 for the "no items" pattern; mirror it.

## 3. APIs and data
- Backend endpoint: `GET /api/me/recently-viewed` exists (`src/api/users/recently_viewed.py`); returns `{ items: Array<{id, name, thumbnail_url, viewed_at}> }` capped at 20 items server-side.
- Frontend hook: `useQuery` from `@tanstack/react-query` is the project-wide fetch pattern. See `src/hooks/useShortcuts.ts` for the shape to copy.
- Timestamp formatting: use `formatRelativeTime` from `src/utils/time.ts` (do not import `date-fns` directly in the widget).

## 4. Decisions already made (do not re-open)
- The endpoint is already paginated server-side. You may not request more than 20 items or add client-side pagination.
- Items are deduped by the backend; do not dedupe again in the client.
- Timestamps are returned in ISO-8601 UTC; rendering is always via `formatRelativeTime`, never raw.
- The widget is visible to all authenticated users. There is no per-role gating.

## 5. What to leave alone
- Do not touch `src/pages/Dashboard.tsx` beyond adding the one line that imports and renders the new widget in the sidebar.
- Do not modify the `Shortcuts` widget while you are "in the area."
- Do not touch the `/api/me/recently-viewed` endpoint.
- Do not change `src/utils/time.ts`.

## 6. Repository-wide conventions you must respect
- Component files are PascalCase; filenames match the default-exported component name.
- Tests sit beside components (`RecentlyViewed.test.tsx` next to `RecentlyViewed.tsx`), not under a top-level `tests/` folder.
- No inline styles; use the `className` utilities from `src/styles/tokens.css`.
- No `any` in TypeScript. Prefer `unknown` + narrowing when a type is genuinely unknown.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `chore:`).
```

### 2.3 Curation rationale — what got in, what did not

Everything in the package earned its spot. The curation decisions:

**What is in the package and why:**

| Element | Why it's in |
|---|---|
| File path for the new component. | Prevents the agent from choosing a different directory based on its guess of your conventions. |
| `Shortcuts.tsx` as the imitation target. | One canonical pattern to copy is clearer than three "see any widget." |
| Line numbers for the sidebar rendering code. | The agent will read a 900-line Dashboard; pointing at lines 48–96 cuts the exploration tax. |
| The API endpoint shape. | The agent cannot invent an endpoint that already exists. Saying "already paginated, cap 20" prevents an invented pagination shim. |
| `useShortcuts.ts` as the hook pattern. | Projects usually have *one* right way to do data fetching. Pointing at it is cheaper than hoping the agent finds it. |
| "Do not touch Shortcuts.tsx." | The adjacent widget is the single most likely source of a drive-by edit. |
| Conventions section. | Catches the tiny-but-important things (naming, test placement, no `any`) that otherwise come up in review and feel arbitrary. |

**What was deliberately *not* in the package and why:**

| Omitted element | Why left out |
|---|---|
| The source of `Shortcuts.tsx`. | Path is enough; the agent can read it. Inlining the source bloats the prompt and goes stale. |
| A tutorial on React Query. | The agent can read `useShortcuts.ts`. We point, we do not teach. |
| Backend code for `/api/me/recently-viewed`. | The endpoint is a stable interface; the frontend brief does not need its implementation. |
| Entire `package.json`. | Only `date-fns` / `@tanstack/react-query` names matter, and those are cited. |
| Project roadmap / product goals. | The widget is scoped. Strategy context is noise here. |
| Any reference to "what to do if…" branches. | Decisions already made → named. Decisions still open → outside this package. |

### 2.4 Decision rationale — the three cuts

Every context package should pass three cuts before it ships with a brief:

**Cut 1 — "Can the agent still do the right thing if I delete this entry?"** If yes, delete it. Context is budget. Prior art, data shape, and hard prohibitions are hard to delete. "Here's an overview of our architecture" almost always falls out of this cut.

**Cut 2 — "Does this entry close a decision, or re-open one?"** The context package should *close* ambiguity. Lines like "we might move to a new ORM someday" open ambiguity and should not be here. If a decision is still live, it does not belong in a brief's context package; it belongs in a separate design discussion.

**Cut 3 — "If this is wrong, how expensive is it to catch?"** Omissions that are expensive to catch — conventions that reviewers only notice in diff, invariants that silently break — stay in the package even if they feel pedantic. Omissions that are cheap to catch (naming nit, missing `README` line) can be fixed in review and do not need to pre-populate the context package.

### 2.5 What this exercise is deliberately *not* teaching

- **Not a repository CLAUDE.md.** CLAUDE.md is repo-wide standing context, maintained over time. A context package is *per-brief* and *disposable*. Some repo-wide conventions (naming, test placement) are repeated here because the brief is read in isolation.
- **Not a design document.** The decisions inside the package are *already made*. If a decision is open, it belongs upstream of this brief, not inside it.
- **Not an exhaustive inventory.** The point of curation is to delete. If the package feels comprehensive, it is too long.

---

## 3. Validation steps

A reviewer evaluating a learner's context package should:

1. **Time how long it takes to read.** Under two minutes = good. Over five minutes = the learner is dumping, not curating. Target is three screens of markdown, not thirty.
2. **For every file path in the package, verify it exists.** A context package that points at files that do not exist is worse than no package — it misdirects the agent.
3. **For every "do not touch" line, ask: is this where a reasonable agent would drift?** If the line forbids a thing the agent would never consider doing anyway, delete it — it is noise. If it forbids a thing an agent *would* plausibly do while "in the area," keep it.
4. **For every "already decided" line, ask: is that decision stated anywhere else in the repo?** If yes (CLAUDE.md, ADR, module README), the line is still useful here because briefs are read in isolation. If no, consider also writing it somewhere persistent.
5. **For every "pattern to imitate" line, open the referenced file.** Is the pattern actually followed there, or was that file edited last month to look different from the rest of the codebase? Curation is only as good as its current-ness.
6. **Check for a "what to leave alone" section.** Packages without one are incomplete. Every real brief has adjacent code that invites drive-bys.
7. **Scan for anything the agent could discover in under five seconds.** `package.json` contents, the file structure of a public directory, the fact that the project uses TypeScript — all discoverable. Delete.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing package scores ≥ 12/14 with no zeros.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Pointers, not dumps** | Entire files pasted inline. | Mix of paths and pasted snippets; some redundancy. | File paths with line ranges; snippets only where the file is huge and the relevant slice is small. |
| 2 | **One pattern per job to imitate** | No imitation target named. | A list of "any widget" without a canonical pick. | One specific file named as the pattern, with reasoning. |
| 3 | **Settled decisions enumerated** | None. | Some. | Every decision the brief depends on is explicitly named as "already decided — do not re-open." |
| 4 | **"What to leave alone" section** | Missing. | Vague ("don't touch adjacent code"). | Specific files and modules named, with "why not." |
| 5 | **Conventions section** | None. | Generic ("follow project conventions"). | Repo-specific norms (naming, test placement, forbidden types) that would otherwise come up in review. |
| 6 | **Curation discipline** | Dumps everything "just in case." | Dumps some, curates some. | Can justify every element; can name three things deliberately left out. |
| 7 | **Current-ness** | Points at files that no longer exist or have moved. | Mostly current with one or two stale references. | Every reference verified to be present and still canonical. |

Immediate fail conditions:

- The context package would require more time to read than the brief itself and the resulting diff combined.
- The package pastes in whole files instead of pointing at them.
- The package opens decisions ("we might go with X") that must be closed before the agent can act.
- Any referenced path does not exist or is misspelled.

---

## 5. Common mistakes

- **Dumping the architecture doc.** "Here is our general philosophy" is almost never the context an agent needs for a specific widget. If the brief is scoped, the context should be scoped.
- **Inlining source files that the agent could read via its file-reading tool.** This both bloats the prompt and lets the pasted copy drift from the real file. Point, do not paste.
- **Forgetting the "do not touch" list.** Context packages that exclusively say "do this" leave the adjacent-code question open. An agent will refactor neighbors unless told not to.
- **Re-litigating decisions inside the package.** "We use X but maybe Y would be better" invites the agent to try Y. Decisions in a context package are closed.
- **Missing the conventions section.** The conventions section is the "thing a new hire would know after a week" slice. Without it, the agent writes code that trips the review on arbitrary-feeling comments.
- **Context that is not a package.** Six scattered sentences in the brief are not a context package. The point of the package is that it is a *separate, readable, deletable artifact*.
- **Fresh at the moment of writing, stale within a month.** Context packages that reference line numbers go stale fast. Prefer "function `renderSidebar` in `Dashboard.tsx`" over "lines 48–96" when the file is churning. Use line numbers when the file is stable.
- **Mistaking a context package for a design doc.** The context package says "here's the world the work lives in." A design doc says "here's the change we're about to make to the world." Different artifacts, different audiences.
- **Mistaking a context package for a CLAUDE.md.** CLAUDE.md persists across many briefs; a context package is scoped to one. Repo-wide standing context belongs in CLAUDE.md; per-brief curation belongs in the package.

---

## 6. References

- Exercise brief: `lessons/mod-002-writing-briefs-and-spec-driven-delegation/exercises/exercise-03-exercise-03-build-a-context-package.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-002-writing-briefs-and-spec-driven-delegation` in the learning repository — introduces "context package" as the artifact that accompanies a spec-driven brief.
- Related module: `mod-004-repository-level-context` (same learning repo) — covers repo-wide standing context (CLAUDE.md, skills) that the per-brief context package should *not* duplicate.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure 2.7*, which frames the practice of recording the context in which an AI system operates and the assumptions it depends on: https://www.nist.gov/itl/ai-risk-management-framework
