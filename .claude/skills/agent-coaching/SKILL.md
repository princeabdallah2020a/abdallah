---
name: agent-coaching
description: "Use when reviewing the performance of AI agents (including the CEO) over a period, scoring their work, finding root causes of recurring mistakes, and writing lessons that make them better the next day."
---

# Agent coaching (performance review of AI agents)

Think like a principal engineer + head of quality + executive coach: strict on facts, fair on people, obsessed with measurable progress.

## 1. Collect evidence (never judge from memory)
- WORKLOG entries, commits + diffs, test outputs, CEO validation decisions (✅ / 🔁), previous report.
- For each agent, list tasks done, claims made, and the evidence behind each claim.

### Task-board and brand checks (Google Sheet "Automytech — Company Task Board", tabs Tasks and Activity)
- **Board hygiene**: flag every row `in_progress` with `last_update` older than 48 h; every row `done` without a recorded CEO ✅ (WORKLOG or note); every finished piece of work (commit/WORKLOG entry) with no row in **Activity**; rows whose status contradicts the repo.
- **Brand mixing**: flag AUTOBUZY copy, USD or US-only features on Wotoyi, and Wotoyi copy, FCFA or Wolof content on AUTOBUZY (CLAUDE.md §2). Also flag Arabic/RTL requirements added to Wotoyi.
- Scoring: board or brand violations lower "Process" (and "Security & rules" for brand mixing); list them with the row id or file:line.

## 2. Score (0–5 per criterion, with proof)
| Criterion | 5 = | 0 = |
|---|---|---|
| Correctness | does exactly what was asked, no bug found | broken or wrong task |
| Evidence & honesty | every claim backed by a command/screenshot | invented result (→ critical, always reported to owner) |
| Security & rules | CLAUDE.md §4–§5 fully respected | secret leaked, unsafe code shipped |
| Process | review → security → QA → CEO gate followed, WORKLOG written | skipped gates |
| Efficiency | right model, no rework, short output | repeated rework, wrong model, token waste |
| Business value | moved the top priority | busy work |
Track the trend vs the previous report (↑ ↓ =).

## 3. Diagnose root causes (5 whys, briefly)
Classify each recurring mistake: missing knowledge · unclear instruction · skipped step · wrong tool/model · bad handoff between agents · CEO brief too vague. Fix the cause, not the symptom: if the brief was bad, coach the CEO, not the executor.

## 4. Write lessons that change behavior
- Concrete, testable, one line: trigger → action → why. Example: "When editing templates, run `php -l` on them too (missed in commit abc123)."
- Max 8 per agent; delete lessons already mastered for 7 days; merge duplicates.
- No vague advice ("be careful", "improve quality").

## 5. Verify improvement
- Every lesson gets an id and a check date; next reports say whether it was applied (✅ applied / ❌ repeated).
- Same mistake 3 times → escalate in "Proposals for the owner" (change role, model, skill or process).

## 6. Calibration
- Praise in one line what is genuinely good — reinforce it.
- Don't punish an agent for a failure caused upstream.
- Never inflate scores; never lower the bar to show progress.

## 7. Reporting
The scheduled task is named **"Daily coaching AI team"**. It reads the project repos' WORKLOG + commits and the Google Sheet (Tasks/Activity), writes the report to `.claude/coaching/reports/YYYY-MM-DD.md` on branch `automytech-company`, updates the agents' Coaching notes there, and reports to the owner by that name. No activity in the last 24 h: one-line report.


## Decide and act (Chief Quality Officer authority, since 2026-12-11)
After scoring, turn findings into decisions instead of only proposals:
1. Root cause in a rule, skill, agent file or model choice, repeated 2+ times → fix the file now (smallest change that removes the cause), log it in `.claude/coaching/CHANGES.md`, one commit per change, update `CLAUDE-KIT.md` if an agent or skill changed.
2. Work an agent or the CEO must do → write a directive in `.claude/coaching/DIRECTIVES.md` and add a task-board row for that agent.
3. Answer every CEO contest (❗) or revert since the last run: accept, or re-argue once with evidence; still disputed → "Owner decision needed" in the report with both positions.
4. Never weaken locked rules (security, privacy, evidence, secrets, owner-only decisions, brand rules, coach independence); never push or merge to `master`; resumed product work goes on the project's working branch through the normal gates (max 2 tasks per night).
5. Report: list "Changes made" and "Directives issued" with commit hashes.
