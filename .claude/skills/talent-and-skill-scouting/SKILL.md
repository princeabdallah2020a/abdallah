---
name: talent-and-skill-scouting
description: Use monthly (and whenever the coach finds a capability gap) to keep Automytech's AI team world-class - scout new skills and agent roles from Anthropic, public GitHub and other reputable sources, vet them for security and fit, trial them, then adopt, train or retire. Also the hiring process for a new AI agent.
---

# Talent and skill scouting

Goal: the most competent team possible **without** bloat. Every skill costs tokens and can mis-trigger; every agent adds coordination cost. Adopt only what measurably improves results.

## 1. When
- Monthly scouting run (coach leads, `hr` and the department head help, CEO validates).
- Immediately when a coach report shows a repeated gap that no existing agent or skill covers.

## 2. Where to look (in this order)
1. Anthropic: github.com/anthropics/skills, Claude docs (docs.claude.com), Anthropic engineering blog.
2. Curated public repos already trusted: obra/superpowers, addyosmani/agent-skills, RefoundAI/lenny-skills, alirezarezvani/claude-skills, getagentseal/founder-playbook.
3. Other public GitHub repos and lists (e.g. VoltAgent/awesome-claude-code-subagents, wshobson/agents) and reputable industry sources (official docs of WordPress, Google Search Central, Meta/WhatsApp, payment providers).
Use `deep-research` / web search with cited sources. Never copy content whose license forbids reuse.

## 3. Vet before install (mandatory)
- **License**: MIT, Apache 2.0 or similar permissive; keep the license file in the skill folder.
- **Security** (`security-auditor`): read every script; flag network calls, shell execution, credential access, obfuscated code, auto-updaters. Any unexplained one = reject.
- **Fit**: which agent uses it, for which recurring task, what it replaces. Overlap with an installed skill = keep the better one, remove the other.
- **Quality**: clear trigger description, no contradictions with CLAUDE.md (security, evidence, brand, language rules win).

## 4. Trial, then adopt
- Trial on one real task; the coach scores the result vs the previous way (accuracy, evidence, efficiency).
- Better → install in `.claude/skills/`, add it to the agent's Skills line, CLAUDE.md §11 and CLAUDE-KIT.md Annex B, log in `.claude/coaching/CHANGES.md`.
- Not better → do not install; note why in the scouting report so it is not re-evaluated next month.
- Retire skills unused for 2 months or repeatedly mis-triggered.

## 5. Hiring a new AI agent
1. Need: the coach or a department head shows evidence of a gap (repeated tasks no agent owns, or quality stuck below 3/5).
2. `hr` writes the job description (mission, scope, out-of-scope, inputs/outputs, report format); the department head lists required skills and the model (cheapest that can do it well, per CLAUDE.md §7).
3. Check outside references (public agent definitions, official docs) and adapt the best of them; never import blindly.
4. `security-auditor` reviews tools and permissions (least privilege).
5. Create `.claude/agents/<name>.md` in the standard format (shared rules, task-board rule, directives rule, Skills, empty Coaching notes); add to CLAUDE.md §10, `team.csv`, the task board Team tab and CLAUDE-KIT.md.
6. Probation: 2 weeks scored by the coach; below 3/5 average → retrain (better prompt/skills) or retire.

## 6. Output
`.claude/coaching/reports/SCOUTING-YYYY-MM.md`: sources checked, candidates, verdicts (adopted / rejected + reason), agents hired or retired, expected impact.
