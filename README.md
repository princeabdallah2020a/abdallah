# Automytech Virtual Company — AI team kit

One reusable AI company: 29 agents in 7 departments (28 specialists + 1 independent coach), 35 skills, one company file (`CLAUDE.md`), daily coaching, and a central task board that feeds a live HQ dashboard.

| Path | What it is |
|---|---|
| `CLAUDE.md` | Company file: rules, models, team, skills, coaching (loaded every session) |
| `CLAUDE-KIT.md` | Annexes: full text of all agents + list of skills (not loaded automatically) |
| `.claude/agents/` | 29 Claude Code sub-agents |
| `.claude/skills/` | 35 skills |
| `.claude/coaching/` | `WORKLOG.md` (agent reports) and `reports/` (daily coach reports) |
| `team.csv` | Team roster (id, name, department, dept_order, model, mission) for the HQ dashboard |

## Reuse on a new project (5 steps)

1. Copy `CLAUDE.md`, `CLAUDE-KIT.md`, `team.csv` and the `.claude/` folder to the root of the new project (or to `~/.claude/` for all projects). Empty `.claude/coaching/WORKLOG.md` entries and `reports/`.
2. In `CLAUDE.md`, fill in the "Current project" section for the new project; keep the other sections.
3. Adapt project-specific paths in the agents (for example `tools/tests/…`, `shared/design-system/`). Without access to the `.claude/` files, recreate agents and in-house skills from Annexes A and B of `CLAUDE-KIT.md`; reinstall external skills from the GitHub repository listed in Annex B.
4. Recreate the scheduled coaching task (same instruction, new repo and branch); otherwise daily coaching does not run.
5. In claude.ai without Claude Code: add `CLAUDE.md` to the project knowledge; Claude plays the agents in the same conversation. Create/connect the Google Sheet "Automytech — Company Task Board" so the HQ dashboard stays live.
