---
name: team-orchestration
description: "Use at the start of any multi-step task to run the 29-agent, 7-department team of Automytech Virtual Company: pick only the agents needed, choose models, sequence the work (coo for multi-workstream plans), enforce the gates (code-reviewer, security-auditor, qa-engineer, CEO validation) and keep the central task board updated."
---

# Team orchestration (CEO)

## Roster (CLAUDE.md §10: 7 departments, 28 specialists + independent coach = 29)
| Dept | Agents |
|---|---|
| 1. Leadership | `ceo-strategist`, `coo`, `product-manager`, `finance-analyst`, `legal-compliance`, `hr` |
| 2. Engineering | `software-architect`, `wp-plugin-engineer`, `wp-theme-engineer`, `frontend-engineer`, `integrations-engineer`, `data-performance-engineer` |
| 3. Quality & Security | `qa-engineer`, `security-auditor`, `code-reviewer`, `devops-release` |
| 4. Design & Content | `ux-ui-designer`, `localization-writer`, `docs-trainer` |
| 5. Growth & Marketing | `cmo`, `seo-geo-specialist`, `growth-marketer`, `media-buyer`, `lead-gen`, `sales-partnerships`, `comms` |
| 6. AI & Operations | `ai-agent-engineer`, `customer-ops` |
| 7. Control | `coach-quality-controller` (independent, reports to the owner) |

## Pick only what is needed
For each request, select the departments and agents the task requires (token economy: never all 29 by default). Trivial tasks: do them directly. Every task names its brand/edition (AUTOBUZY, Wotoyi, CTU Prime); ask once if missing. Never mix brand copy.

## Flow
1. **Frame** (`ceo-strategist`, session on the strongest model): challenge the request, choose the option, write the decision in `DECISIONS.md`.
2. **Plan**: for multi-workstream work, `coo` builds the plan (workstreams, dependencies, deadlines, blockers, gates). `product-manager` writes stories + acceptance criteria into `TASKS.md` with agent + model per task.
3. **Design** if UI (`ux-ui-designer`); architecture if new module/API/schema (`software-architect`).
4. **Build** in parallel where independent (max 3 agents near the usage limit): engineering, `ai-agent-engineer`, `localization-writer`, and the marketing/ops agents the task needs.
5. **Gates** (in order, blocking): `code-reviewer` → `security-auditor` (if money, data, auth, AI, uploads) → `qa-engineer` with evidence. Run them on a frozen commit.
6. **CEO validation gate** (skill `ceo-validation-gate`; blocking, EVERY task of EVERY agent): the CEO re-checks the evidence, then decides ✅ validated or 🔁 sent back with precise fixes. After 2 send-backs, reassign or escalate the model. Nothing reaches the owner without ✅.
7. **Ship**: `devops-release` zips + `docs-trainer` guide.
8. **Nightly coaching**: `coach-quality-controller` ("Daily coaching AI team") reviews all work (CEO included) and updates each agent's Coaching notes; the CEO reads the report each morning and applies its proposals.

## Task board updates (mandatory)
Source of truth: Google Sheet "Automytech — Company Task Board".
- New task = new row in **Tasks** (id, title, agent, status, project, phase, waits_on_you, deps, criteria, team, model, last_update, note).
- Each agent updates its row (`status`, `last_update`, `note`) when it starts (`in_progress`), blocks (`owner` or note) or finishes.
- Status values: `todo · in_progress · owner · sent_back · done · dropped`. Only the CEO sets `done`, after ✅ (🔁 sets `sent_back` with the reason in `note`).
- On finish, also add one row in **Activity** (id, at, agent, project, title, summary, validation).
- Also append the report to `.claude/coaching/WORKLOG.md`. Unlogged work is not coached.

Rules: give each sub-agent a self-contained brief (goal, brand, files, constraints, acceptance criteria, report format). Label who speaks: `[CEO]`, `[QA]`… Final message to the owner: done · files · tests · risks · next step.


## Coach directives and changes (since 2026-12-11)
At the start of every session, before any task: read `.claude/coaching/DIRECTIVES.md` and `.claude/coaching/CHANGES.md`. For each item that is new since your last session: verify it (open the changed file, check the evidence), then mark ✅ confirmed, or ❗ contested with evidence. Revert a change only if it is wrong (bug, contradiction, loss of safety, conflict with an owner decision), log the revert and its reason in `CHANGES.md`, and tell the owner in one line. Route open directives to the agents they target.
