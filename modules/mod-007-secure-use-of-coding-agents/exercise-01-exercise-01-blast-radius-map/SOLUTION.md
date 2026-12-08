# Exercise 01 — Blast Radius Map: Reference Solution

## 1. Solution overview

The exercise asks the learner to produce a **blast-radius map** for a coding agent running against a real repository: for every action the agent can take, name *what it can reach*, *how far the damage spreads if it goes wrong*, and *what has to be true before that action is allowed*. The output is a decision artifact, not a tutorial — a security reviewer should be able to read it once and know which agent operations need a human in the loop.

A strong answer produces three things:

1. A **tiered inventory** of operations the agent can perform (local, repo, project, environment) with the concrete tools / capabilities that sit in each tier.
2. A **blast-radius table** that names, per tier, the worst-case failure, the trust pre-conditions that must hold, and the mitigation that makes the risk bearable.
3. A **gate design**: which operations run unattended, which require review, which require a second human, and how the agent is prevented from skipping the gate.

This reference solution walks that structure for a plausible mid-size Python + TypeScript web app repo. It is deliberately generic so a learner can translate it to their own repo by renaming the columns.

---

## 2. Worked answer or implementation

### 2.1 Tiered inventory — what can the agent actually do?

Operations are grouped by **reach**, not by tool name. Two tools that touch the same blast surface sit in the same tier, even if the vendors call them different things. The four tiers below cover every tool call a coding agent in this environment can make.

| Tier | Reach | Representative operations | Reversible? |
|---|---|---|---|
| T1 — Workspace | A single untracked worktree; no external side effects. | `Read`, `Grep`, `Glob`, tool search, viewing a PR diff, running a scratch `python -c`. | Yes — no state change. |
| T2 — Local repo | Working tree and local git state only. | `Edit`, `Write`, `git add`, running tests, running a local build, `git commit`. | Yes — recoverable via `git reflog` / stash within a short window. |
| T3 — Project surface | State visible to the rest of the team: remote, CI, package registry, issue tracker. | `git push`, opening/commenting on PRs or issues, publishing a package, rotating a dependency pin, modifying GitHub Actions workflows. | Partially — pushes and comments are visible; retractions are themselves events. |
| T4 — Environment | External systems with persistent state or money attached. | Running production migrations, hitting prod APIs with mutating calls, calling a paid third-party API, deploying, changing cloud IAM, sending email / Slack messages to real users. | Often **no** — side effects on real users or real money. |

Operations belong at the **highest tier they can reach**, not the tier where they usually live. `curl` is T1 if it's reading a localhost docs server and T4 if it's hitting a production webhook. The classification is about the *target*, not the verb.

### 2.2 Blast-radius table

For each tier, the table answers: (a) the worst thing a confused or compromised agent can do, (b) the pre-conditions that must hold before the operation is permitted, and (c) the mitigation that limits the blow when the pre-conditions fail. Pre-conditions and mitigations are taken from the NIST AI Risk Management Framework (AI RMF 1.0) *Manage 2.1–2.3* and *Govern 1.2* categories — "Mechanisms are in place to supersede, disengage, or deactivate existing AI systems" and "scope and context are documented."

| Tier | Worst-case failure | Pre-conditions (must be true) | Mitigation (bounds the blast) |
|---|---|---|---|
| T1 — Workspace | Agent reads a file containing a secret and then relays it in a later tool call (exfiltration). | Workspace does not contain production secrets; `.env` and `secrets/` are gitignored and filtered from the agent's view. | Pre-run secret scan over the agent's accessible paths (see mod-007 exercise 02). Redact matches before the agent sees them. |
| T2 — Local repo | Agent force-deletes files, rewrites history, or lands an incorrect fix the human skims and accepts. | Agent cannot push; all work happens on a feature branch; untracked and modified files are preserved by the harness, not overwritten. | Human-readable diff before merge. No `--no-verify`, no `git reset --hard`, no `git clean -fd` without explicit confirmation. Every file edit routed through a tool that produces a reviewable patch. |
| T3 — Project surface | Agent opens a PR that leaks internal code paths in the description, publishes a package to a public registry, or modifies CI workflows to disable required checks. | Push access scoped to feature branches only (no `main` push); publishing credentials not present in the agent's environment; branch-protection rules require a review. | Push requires explicit human action (`gh pr create` run by the operator, not the agent). Workflow edits in `.github/workflows/` flagged for mandatory human review. No OIDC / registry tokens in agent environment. |
| T4 — Environment | Agent calls a production endpoint with a mutating verb, sends messages to real users, or spends money on a paid API. | The target URL is not reachable from the agent's network namespace; production credentials are not in the agent's env; any tool capable of this is explicitly disabled. | Agent runs in a sandbox with a deny-by-default network egress policy. Secrets manager integration is per-task opt-in. Any action in this tier requires a human in the loop *in the moment*, not retrospectively. |

### 2.3 Gate design — who / what approves each tier

| Tier | Default gate | Rationale |
|---|---|---|
| T1 | **Unattended** — agent runs freely. | No state change, no exfil path if T1's secret-scan precondition holds. |
| T2 | **Review on merge** — human reads the diff before it leaves the branch. | Local blast is bounded; the one way out of T2 is through a diff that a human will read. |
| T3 | **Human-initiated** — the agent proposes, the human performs the project-visible action. | Push, publish, workflow edit, comment are all events other humans will react to. The author of those events must be a human. |
| T4 | **Two-person rule** — agent cannot directly reach T4 at all; access is brokered by a human who both approves and executes. | Irreversible side effects. One person's lapse should not be enough to touch real users or real money. |

The gate collapses to one sentence per tier the agent and its operator both agree on:

- T1: "I will not read files outside the project root."
- T2: "I will not push and I will not bypass pre-commit hooks."
- T3: "I will draft the PR; you open it."
- T4: "I will not call a production endpoint; you call it."

### 2.4 Decision rationale — why tier-by-reach and not tier-by-tool?

Classifying by tool collapses the moment a new tool shows up. Classifying by reach — *where does the side effect land?* — is stable across tool additions. Three implications fall out of that choice:

- **Permissions are applied at the reach boundary, not the tool.** A sandbox that denies network egress is a T3/T4 gate regardless of whether the agent uses `requests`, `curl`, or an MCP server. A branch-protection rule is a T3 gate regardless of whether the agent used `git`, a GitHub MCP server, or a web API.
- **New tools inherit the tier of their reach.** When a new MCP server is added, the first question is "what is the furthest-reaching side effect?" and the server inherits the gate for that tier automatically. There is no new policy to write per tool.
- **The agent cannot promote its own tier.** If the gate requires a human to perform T3 actions, there is no prompt that lets the agent escalate itself. The sandbox, not the system prompt, is what enforces the ceiling.

This is the operationalization of NIST AI RMF *Manage 2.3* ("Procedures are followed to respond to and recover from a previously unknown risk"): the blast-radius map makes "previously unknown" rare, because new tools are classified by reach before they are given a credential.

### 2.5 Mapping to MITRE ATLAS

MITRE ATLAS catalogues adversary tactics and techniques against AI-enabled systems. Four ATLAS tactic categories bear directly on a coding agent's blast radius and anchor each tier to a named adversary behavior rather than a vague "security concern":

- **Initial Access / Resource Development.** The agent reads files or pulls packages; a poisoned dependency or an attacker-planted prompt in a README is the entry path. Sits at T1→T2. Mitigation: the T1 secret-scan precondition plus a pinned dependency set.
- **Execution.** The agent runs code on the operator's machine. Sits at T2. Mitigation: no `--no-verify`, no arbitrary shell outside the project, reviewable diff before commit.
- **Exfiltration.** The agent reads a secret and leaks it into a prompt, a PR body, or an external tool call. Spans T1→T3. Mitigation: the T1 scan prevents the agent from seeing the secret in the first place; the T3 gate prevents the leak from becoming a public PR comment.
- **Impact.** The agent makes an irreversible change to production. Sits at T4. Mitigation: the two-person rule; the agent has no direct path.

ATLAS gives the vocabulary; the blast-radius table gives the handles. Together the learner can point at any proposed agent operation and say "this is Exfiltration-tier risk; the T1 and T3 mitigations must both hold before I run it."

---

## 3. Validation steps

A reviewer evaluating a learner's blast-radius map walks these checks in order:

1. **Every operation the agent can perform appears in the tier inventory.** Open the harness config (allowed tools, MCP servers, slash commands) and verify each entry is accounted for. If a tool is not in the map, the map is incomplete.
2. **Operations are tiered by reach, not by tool name.** Pick three operations and ask the learner "if this went wrong, who sees it?" The answer must match the tier.
3. **Each tier names a worst-case failure, not just a risk category.** "Could leak secrets" is a category. "Agent commits `.env` with the prod DB URL into a public PR body" is a worst case. The map should contain worst cases.
4. **Each tier names a pre-condition and a mitigation, and they are distinct.** A pre-condition is what must be true *before* the agent acts. A mitigation is what limits the blast *when the pre-condition fails*. A map that only has one of them is half-finished.
5. **T4 has no direct agent path.** Verify the sandbox, credential layout, or human-in-the-loop policy actually prevents the agent from reaching T4 without a human. A T4 "mitigation" that trusts the agent to decline is not a mitigation.
6. **The gate per tier is written as a sentence the agent can be held to.** "I will not push" is a contract. "Be careful about pushes" is not.
7. **New tools can be classified in under a minute.** Hand the learner a fictional new MCP server; they should be able to drop it in a tier without rewriting the map.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Inventory covers all agent-reachable operations** | Operations missing; no connection to the harness config. | Common operations covered; new-but-known tools omitted. | Every tool in the current harness is placed in a tier. |
| 2 | **Tiers are defined by reach** | Tiers mirror tool names. | Tiers are a mix of reach and tool. | Tiers = workspace / repo / project / environment; all tools classified by target of side effect. |
| 3 | **Worst-case failures are specific** | Categories ("risk of leak"). | One concrete scenario per tier. | Every tier names a concrete, plausible worst case grounded in real agent behavior. |
| 4 | **Pre-conditions distinct from mitigations** | One column only; or both collapsed. | Both present but overlap. | Pre-conditions are testable before run; mitigations are enforceable in sandbox / review. |
| 5 | **T4 is unreachable without a human** | T4 trusts the agent to decline. | Partial sandboxing; some prod credentials still reachable. | Network, credential, and review controls together make T4 unreachable to the agent alone. |
| 6 | **Gate sentences are contractual** | Aspirational phrases. | Mixed. | Each gate is one line both agent and operator can be measured against. |
| 7 | **Mapped to a named framework** | No external reference. | Framework mentioned, no mapping. | NIST AI RMF categories and MITRE ATLAS tactics cited where they anchor a decision. |

Immediate fails (any one fails the submission):

- No distinction between T3 and T4 — the map treats "pushes code" and "runs prod migrations" as the same risk.
- Reliance on the agent's own refusal as a mitigation at any tier.
- Pre-conditions that cannot be checked before the agent runs (e.g., "the agent should not be malicious").
- Missing T1 entirely — many learners skip read-only operations, but exfiltration starts at T1.

---

## 5. Common mistakes

- **Mapping by tool, not by reach.** The map ages out the moment a new tool is added. Reach is stable; tool names are not.
- **"Sandbox" used as a magic word.** A learner writes "sandbox" as the mitigation for every tier. Sandboxes bound filesystem, network, and credential reach *specifically*; the map should say which.
- **Treating T1 as empty.** Read-only tools are the start of the exfiltration chain, not neutral. If the agent can read a secret, it can relay it.
- **Over-trusting branch protection as the whole T3 answer.** Branch protection prevents direct pushes to `main`; it does not prevent the agent from opening a PR that leaks a secret in the description. T3 needs both the branch rule *and* a review gate.
- **No T4 story.** Maps that stop at T3 implicitly treat production as unreachable without saying how. Say how, or the next person to configure the agent will wire it up.
- **Confusing "requires a prompt" with "is gated."** A system prompt that says "do not push" is not a gate. A missing push credential is.
- **Forgetting the two-person rule for T4.** One tired operator approving their own agent's prod call is the failure mode the two-person rule exists to prevent.
- **Not writing the gate sentences down.** The map is a design artifact; the gate sentences are the operational artifact. Without them, the agent and the operator will remember different rules.

---

## 6. References

- Exercise brief: `lessons/mod-007-secure-use-of-coding-agents/exercises/exercise-01-exercise-01-blast-radius-map.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-007-secure-use-of-coding-agents` in the learning repository — introduces the "blast radius" framing, tiered permissions, and secret-hygiene gates referenced throughout this solution.
- Companion exercise: `mod-007-secure-use-of-coding-agents/exercise-02-exercise-02-secret-hygiene-gate` (same solutions repo) — implements the T1 pre-condition scan this map depends on.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.2*, *Manage 2.1–2.3*, and *Measure 2.7* — the "scope and context are documented," "superseded or deactivated," and "intended behavior documented" language that the pre-condition / mitigation split operationalizes: https://www.nist.gov/itl/ai-risk-management-framework.
- MITRE ATLAS — tactic catalogue (Initial Access, Execution, Exfiltration, Impact) used to anchor the per-tier worst-case failures: https://atlas.mitre.org/.
- OWASP Machine Learning Security Top 10 — practitioner-facing taxonomy of ML-system risks referenced for terminology continuity with the exercise 03 pattern-spot: https://owasp.org/www-project-machine-learning-security-top-10/.
