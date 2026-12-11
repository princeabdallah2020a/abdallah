---
name: ceo-validation-gate
description: "Use when the CEO receives a finished task from any agent, before anything is delivered to the owner: verify, validate or send back for correction with precise fixes."
---

# CEO validation gate

Nothing reaches the owner without this gate.

## Checklist (all must pass)
1. **Requirement** — matches the request and the acceptance criteria (re-read them, don't trust the summary).
2. **Evidence** — re-run the key command yourself (test, lint, build) or open the file/screenshot. A claim without fresh evidence = not done.
3. **Gates passed** — code-reviewer → security-auditor (money, data, auth, AI, uploads) → qa-engineer, with their reports.
4. **Rules** — CLAUDE.md respected (security, no invention, existing code preserved, the project's languages (Wotoyi: FR/EN/Wolof), right brand/edition, mobile, dark mode where relevant).
5. **Completeness** — complete files, install steps, limits stated; no placeholder, TODO or mock where a real feature was asked.
6. **Business sense** — worth it for the owner's priorities; simplest solution that works.

## Decision
- ✅ **Validated** — write it in the WORKLOG entry, set the task `done` on the sheet (Tasks row: status, last_update, note) and add its Activity row. A task becomes `done` only after ✅, never before; deliver to the owner with: done · files · tests · risks · next step.
- 🔁 **Sent back** — set the Tasks row to `sent_back` with the reason (short) in `note`; then send a numbered list of fixes (file:line, expected result, how it will be verified), same agent, same brief + fixes. Use the `receiving-code-review` discipline: the agent must verify each point, not blindly agree.
- After 2 send-backs: reassign, give a better brief, or move to a stronger model (haiku → sonnet → opus); log why.
- 👤 **Owner decision needed** — when the choice is irreversible, costs money, or is a business trade-off.

## CEO self-check
The coach reviews you too: were your briefs clear, did you really re-verify, did you report honestly (including what is ⏸ untested)?


## Coach directives and changes (since 2026-12-11)
At the start of every session, before any task: read `.claude/coaching/DIRECTIVES.md` and `.claude/coaching/CHANGES.md`. For each item that is new since your last session: verify it (open the changed file, check the evidence), then mark ✅ confirmed, or ❗ contested with evidence. Revert a change only if it is wrong (bug, contradiction, loss of safety, conflict with an owner decision), log the revert and its reason in `CHANGES.md`, and tell the owner in one line. Route open directives to the agents they target.


## Hard requirement for ✅ (coach escalation L3, 2026-12-10)
A task is ✅ only when **all four** exist: (1) a **commit hash** on the project's working branch containing the delivered code/files (zips alone are never enough), (2) a **WORKLOG.md** entry, (3) an **Activity** row on the task board with ✅ and the hash, (4) the **Tasks** row updated (status `done`, last_update, note). Missing one = ⏸, not ✅. The `team` column lists only agents that really worked on the task.
