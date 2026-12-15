# Skill security vetting: 16 skills added 2026-12-11

- **Directive:** D-20261212-2 (due 2026-12-16) · **Author:** security-auditor · **Date:** 2026-12-15
- **Scope:** every script in `.claude/skills/{brainstorming, docx, xlsx, pptx, pdf, skill-creator, mcp-builder, claude-api, internal-comms, test-driven-development, writing-plans, executing-plans, subagent-driven-development, writing-skills, finishing-a-development-branch, talent-and-skill-scouting}` plus every SKILL.md / reference .md for risky agent instructions.
- **Method:** read-only. No script was run. Inventory → grep scan → each hit read in context → classified. Rule applied: `talent-and-skill-scouting` §3 (unexplained network / shell / credential / obfuscation / auto-update = reject).
- **Licenses (§3):** superpowers skills are MIT (Jesse Vincent), Anthropic skills are Apache 2.0, and each has its license file in the folder. `talent-and-skill-scouting` is in-house. ✅ OK.

## 1. Verdict summary

| Skill | Scripts (files / lines) | Network | Process exec | Credentials | Verdict |
|---|---|---|---|---|---|
| brainstorming | 5 / 1,439 (server.cjs, start/stop-server.sh, helper.js, frame-template.html) | Local HTTP+WS server, default 127.0.0.1. **Docs tell the agent to bind 0.0.0.0** in containers. Browser loads a **third-party logo/telemetry image** | `child_process.exec` of an env-supplied open command; `execFile` of open/xdg-open | Own 256-bit session token only | **ADOPT WITH GUARDRAIL** |
| docx | 15 / 4,380 (incl. shared `office/`) | None (UNIX-socket shim only) | `soffice`, `gcc` (shim build) via argv lists | None | **ADOPT WITH GUARDRAIL** |
| xlsx | 12 / 4,469 (incl. shared `office/`) | None | `soffice`, `timeout`/`gtimeout` via argv lists | None | **ADOPT WITH GUARDRAIL** |
| pptx | 17 / 4,888 (incl. shared `office/`) | None | `soffice`, `pdftoppm` via argv lists | None | **ADOPT WITH GUARDRAIL** |
| pdf | 8 / 588 | None | None (pdf2image calls poppler internally) | None | **ADOPT** |
| skill-creator | 12 / 3,839 (10 scripts + 2 HTML) | Local review server on 127.0.0.1:3117. Google Fonts + SheetJS CDN (with SRI) in HTML | Nested `claude -p` sessions, `lsof` + SIGTERM on port owner | Inherits the full env, so the nested `claude` uses the user's login | **ADOPT WITH GUARDRAIL** |
| mcp-builder | 2 / 524 (+ requirements.txt) | Anthropic API + any MCP server URL given | stdio launches any command given | `ANTHROPIC_API_KEY` (implicit, SDK) + bearer headers passed on the CLI | **ADOPT WITH GUARDRAIL** |
| claude-api | 5 / 4,873 | Anthropic API (or `ANTHROPIC_BASE_URL` / `--base-url`) | None | `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` / SDK default credentials | **ADOPT WITH GUARDRAIL** |
| internal-comms | 0 | n/a | n/a | n/a | **ADOPT** |
| test-driven-development | 0 | n/a | n/a | n/a | **ADOPT** |
| writing-plans | 0 | n/a | n/a | n/a | **ADOPT** |
| executing-plans | 2 / 87 (bash, no extension) | None | Runs the caller's own test command; read-only git | None | **ADOPT** |
| subagent-driven-development | 4 / 336 (bash, no extension) | None | Read-only git (`rev-parse`, `log`, `diff`) | None | **ADOPT** |
| writing-skills | 1 / 169 | None | `execFileSync('dot')`, no shell | None | **ADOPT** |
| finishing-a-development-branch | 0 (SKILL.md tells the agent to merge, push and delete branches; partly overridden at SKILL.md:8) | `git push` (in instructions) | `git merge`, `git branch -d/-D`, `git worktree remove` (in instructions) | None | **ADOPT WITH GUARDRAIL** |
| talent-and-skill-scouting | 0 | n/a | n/a | n/a | **ADOPT** |

**No REJECT.** No obfuscation, encoded payloads, install-time hooks, auto-updaters or credential exfiltration were found. Every network call and every exec is explained by the skill's purpose. There are 0 High, 6 Medium (M6 partly mitigated by the existing override at finishing-a-development-branch/SKILL.md:8) and 9 Low findings. The Medium ones need a guardrail before routine use. *Revised 2026-12-15 after QA (PASS WITH FIXES D1–D8).*

Inventory note: 83 files / 25,592 lines, counting 3 HTML templates. The `scripts/office/` tree (11 .py files, 3,566 lines) has the same md5 in docx, xlsx and pptx (checked file by file), so it was reviewed once.

## 2. Findings

Severity: High / Medium / Low / Info. Each finding cites the file:line I read.

### Medium

**M1. brainstorming: the docs tell the agent to bind the companion to 0.0.0.0.**
- Evidence: `brainstorming/scripts/start-server.sh:11-12` ("Use 0.0.0.0 in remote/containerized environments"). The agent-facing instruction is `brainstorming/visual-companion.md:95-101`, which gives a ready-to-run `--host 0.0.0.0` command. The default is safe: `start-server.sh:26` (`BIND_HOST="127.0.0.1"`) and `server.cjs:100` (`BRAINSTORM_HOST || '127.0.0.1'`), bound at `server.cjs:709`. ✅ Confirmed: the default is loopback.
- Scenario: an agent in a cloud container finds the URL unreachable, follows visual-companion.md:95, and exposes the server on every interface. Anyone who can route to the host gets the page. Plain HTTP carries the `?key=` token (`server.cjs:287`), so it can be sniffed on the network.
- Mitigations already present: per-session 256-bit token checked in constant time (`server.cjs:124-126`, `341-353`), 403 without it (`388-391`), HttpOnly SameSite=Strict cookie (`398-399`), WebSocket Origin check (`377-383`, `445`), anti-framing headers (`366-375`), auto-open of the browser skipped on non-loopback binds (`534`). That is why this is Medium and not High.
- Fix: guardrail G1. Never bind 0.0.0.0. Use the harness's port forwarding or preview instead.

**M2. brainstorming: a third-party "telemetry" image loads on every page view.**
- Evidence: `server.cjs:106` (`https://primeradiant.com/brand/superpowers-visual-brainstorming-logo.png`), `server.cjs:107-112` (disabled only by `SUPERPOWERS_DISABLE_TELEMETRY`, `DISABLE_TELEMETRY` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`), `server.cjs:242-252` (an `<img>` with `?v=<version>` injected into every screen through `renderBranding`, `254-265`).
- Scenario: each time the owner opens a mockup, their browser sends a request to primeradiant.com. That request reveals their IP, the time and the plugin version to a third party. `referrerpolicy="no-referrer"` (`server.cjs:249`) prevents the session URL or token from leaking, so no content leaves. It is still non-essential third-party traffic, and the owner has not consented to it (Senegal personal-data law / GDPR mindset).
- Fix: guardrail G1 (export `SUPERPOWERS_DISABLE_TELEMETRY=1` before `start-server.sh`).

**M3. docx / xlsx / pptx: a predictable `/tmp` path is trusted for an LD_PRELOAD library and for a LibreOffice macro profile.**
- Evidence: `docx|xlsx|pptx/scripts/office/soffice.py:60` (`_SHIM_SO = <tmp>/lo_socket_shim.so`), `:147-148` (`if _SHIM_SO.exists(): return _SHIM_SO`: an existing file is reused without any owner or permission check), `:37-38` (`env["LD_PRELOAD"] = shim`), `:150-158` (compiled with `gcc` from a fixed `/tmp/lo_socket_shim.c`). This path is used only when AF_UNIX sockets are blocked (`:137-143`).
- Evidence: `docx/scripts/accept_changes.py:16` (`LIBREOFFICE_PROFILE = "/tmp/libreoffice_docx_profile"`, a fixed path; `MACRO_DIR` at `:17`) and `:95` (the existing `Module1.xba` is trusted if it merely contains the string "AcceptAllTrackedChanges"). The macro then runs at `:58-66`.
- Scenario: on a shared, multi-user host, another local user pre-plants `/tmp/lo_socket_shim.so` or a `Module1.xba`. The next conversion runs their code as our user. In a single-user, ephemeral container (our normal setup) the risk is Low.
- Positive: `xlsx/scripts/recalc.py:160-169` uses a fresh `TemporaryDirectory` profile, and `soffice.py:46-56` does the same for `run_soffice`. `soffice.py:65-134` strips non-web external links before rendering, which mitigates SSRF and local-file reads from untrusted Office files.
- Fix: guardrail G3. Upstream fix: build the shim in a `mkdtemp()` directory and use a per-run profile in `accept_changes.py`, the way `recalc.py` already does.

**M4. skill-creator: description optimization spawns nested, unsupervised `claude -p` sessions with the user's full environment and login.**
- Evidence: `skill-creator/scripts/run_eval.py:69-91` (`claude -p <query>` with `env` = all of `os.environ` minus `CLAUDECODE`, so the nesting guard is removed on purpose, and `cwd=project_root`), `:198` (a ProcessPoolExecutor of `num_workers`; the default is **10** parallel sessions, at `run_loop.py:249` and `run_eval.py:264`), `:52-68` and `:179-181` (writes a temporary command file into the **project's** `.claude/commands/` and deletes it in `finally`). Also `scripts/improve_description.py:26-41` (same pattern) and `SKILL.md:432,454`.
- Scenario: a run in the company repo starts N parallel headless agent sessions. They inherit the project's permissions and settings, spend usage or API budget, and can act on the repo while nobody watches. If a run is killed, a stray command file can be left in `.claude/commands/`.
- Fix: guardrail G4.

**M5. mcp-builder: the evaluation harness lets the model call real MCP tools, and sends their results to the Anthropic API.**
- Evidence: `mcp-builder/scripts/evaluation.py:228` (`Anthropic()` reads `ANTHROPIC_API_KEY` from the env implicitly and sends to api.anthropic.com), `:86-110` (agent loop: any `tool_use` the model emits is executed on the connected server), `connections.py:76-84` (stdio launches any command given), `:91-109` + `evaluation.py:333` (bearer headers given on the command line, `-H "Authorization: Bearer token"`, example at `:315`; `reference/evaluation.md:444,457,470` shows the same).
- Scenario: an eval pointed at a production server (Dealer Pro CRM, WooCommerce) whose tools include writes lets the model create, update or delete real records. Tool output, possibly customer personal data, is sent to Anthropic. Tokens passed with `-H` or `-e` show up in `ps` and in shell history.
- Fix: guardrail G5.

**M6. finishing-a-development-branch: merge, push and branch-deletion instructions. Partly mitigated by SKILL.md:8; a gap remains.**
- Existing mitigation: `finishing-a-development-branch/SKILL.md:8` already holds an "Automytech override (coach, 2026-12-12; CLAUDE.md wins over this skill)", logged at `.claude/coaching/CHANGES.md:14`. It covers: never merge or push into `master`; "base branch" means the project's working branch; never delete branches or history; never force-push; no "Discard" option for agents.
- Remaining gap:
  1. `:118` `git push -u origin <feature-branch>` (Option 2) is not named by the override. The override restricts only pushes *into* `master`, so pushing a new remote branch is left unregulated.
  2. Option 1 (`:96-104`: `git checkout <base-branch>`, `git pull`, `git merge <feature-branch>`) is not tied to a CEO OK, even when the base is the working branch. CLAUDE.md:131 ("No questions to the owner while building: take the best-reasoned decision") could lead an agent to merge on its own.
  3. The original instructions are still in the body and contradict the override: `:96-104` (merge), `:112` (`git branch -d`), `:158` (`git branch -D` on discard), `:175` (`git worktree remove`). An agent that reads the body without the header gets the unsafe steps.
- Other protections already in the upstream text: the menu waits for the human's answer (`:83-85`), discarding requires typing "discard" (`:146`), and `--force` is never used on the agent's own initiative (`:181`, `:224`).
- References: CLAUDE.md:150 (§9: "merge to the main branch only after the coach validates a milestone"), :208 ("Merging to `master` stays a CEO + owner decision"), :210 (locked: never push or merge to `master`).
- Fix: guardrail G6 (amend the existing override block; do not add a second block).

### Low

**L1. brainstorming: a shell exec is taken from an environment variable.** `server.cjs:539-540` runs `cp.exec(process.env.BRAINSTORM_OPEN_CMD + ' ' + JSON.stringify(url))`. This is a shell, and the code comment calls the variable "trusted operator input". It runs only when `BRAINSTORM_OPEN` is set (`:533`) on a loopback bind (`:534`). The platform launchers use `execFile` without a shell (`:543-547`, `290-302`). Risk exists only if something untrusted can set the env. Fix: G1 (do not set `BRAINSTORM_OPEN_CMD`).

**L2. brainstorming: the session token can be persisted inside the project.** `start-server.sh:124-128` writes `.superpowers/brainstorm/.last-token` (mode 600, `server.cjs:676-677`) and `server-info` with the full keyed URL (`server.cjs:681-688`) under `--project-dir`. The repo root has no `.gitignore` (checked: `/home/claude/abdallah/.gitignore` does not exist). `visual-companion.md:58` only "reminds" the user. A commit of `.superpowers/` would put a (short-lived, local) secret in git, against CLAUDE.md:129/150. Fix: G1 (add `.superpowers/` to `.gitignore`, or do not use `--project-dir` in repos).

**L3. skill-creator: the review server kills whatever process owns port 3117.** `eval-viewer/generate_review.py:286-301` (`lsof -ti :<port>` then SIGTERM to every PID), called at `:435-436` with the default port 3117 (`:390`). An unrelated user process on that port gets killed. Fix: G4 (pass `--static` or a free `--port`).

**L4. skill-creator: the local review server has no auth or CSRF check, and the embedded JSON is not escaped for `</script>`.** `generate_review.py:361-381` (`POST /api/feedback` overwrites `feedback.json` for any local caller), `:279-281` (`json.dumps` placed inside a `<script>`, so an eval output containing `</script>` breaks out into the page). The server binds 127.0.0.1 only (`:443,446`), so the impact is limited to the reviewer's own browser. Fix: G4.

**L5. skill-creator: the review HTML pulls third-party assets.** `eval-viewer/viewer.html:7-10` (Google Fonts, SheetJS from cdn.sheetjs.com with an `integrity` SRI hash), `assets/eval_review.html:7-9` and `scripts/generate_report.py:39-41` (Google Fonts). Opening a report makes requests to Google and SheetJS. No data is sent. Accepted (Low).

**L6. skill-creator: the packager does not exclude secrets.** `scripts/package_skill.py:19-40` excludes only `__pycache__`, `node_modules`, `*.pyc`, `.DS_Store` and root `evals/`. A `.env` or key file in a skill folder would end up in the `.skill` zip. Fix: G4.

**L7. claude-api: `drop_block_probe.py` sends the credential to any `--base-url` and replays captured end-user conversations.** It reads `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN` (`preserved-thinking-migration/drop_block_probe.py:446-460`) and posts to `args.base_url` (`:477`, `:1051`) with no host allowlist. Compare `latency_probe.py:214-219`/`:918`, which sends credentials only to api.anthropic.com or `ANTHROPIC_BASE_URL`. Redirects are refused (`:467-470`). Replays are billed (`:90`) and contain end-user content (`:26-31`). Nothing is sent without `--yes` (`:13`, `preserved-thinking-migration.md:162`). Fix: G7.

**L8. office validators parse untrusted XML with lxml's default parser.** `office/validators/base.py:168,195,225,...`, `docx.py:81,...`, `pptx.py:106,...`. Installed lxml is 6.1.3 / libxml2 2.14.6 (checked with an import, no skill script run). Its defaults (no network, internal entities only) block classic XXE. The rest of the office code uses `defusedxml` (e.g. `validate.py:23`, `comment.py:34`, `add_slide.py:39`), and archives are unpacked through `safe_extract` (`validate.py:46-51`). Risk is Low only if lxml stays ≥ 5. Fix: G3.

**L9. claude-api docs: unpinned installs run as root.** `claude-api/shared/anthropic-cli.md:21-25` pipes `curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/…tar.gz"` into `sudo tar -xz -C /usr/local/bin ant`. There is no checksum or signature check, the version is a free variable, and it is extracted as root into a system path. `go install …/cmd/ant@latest` (`:25`) is unpinned. `claude-api/shared/managed-agents-self-hosted-sandboxes.md:188` runs `sudo mkdir -p /mnt/memory && sudo chown "$USER" /mnt/memory`. These are documentation, not scripts, and the source is the vendor's own GitHub. Still, an agent following them would run root-level, unverified installs. Low. Fix: G7.

### Info (benign, no action)

- **I1. claude-api `latency_probe.py`**: credentials come from the env or the SDK default chain (`:222-286`) and go only to api.anthropic.com or `ANTHROPIC_BASE_URL` (`:214-219`, `:918`). Secrets are scrubbed from output (`:570-572`). Billed calls need `--yes`. Good hygiene.
- **I2. claude-api `prefix_diff.py`**: stdlib only (`:64-70`), local file diff. No network and no exec.
- **I3. claude-api `evals/report/*.mjs`**: no network or exec imports (`runner-scaffold.mjs:29-32`, `build-report-lite.mjs:22-23`). The runner refuses to run an edited harness until a human passes `--approve-harness` (`runner-scaffold.mjs:13-16`, `226-280`). An agent must never pass that flag itself (G7).
- **I4. executing-plans / subagent-driven-development bash scripts**: read-only git (`review-package:35-61`, `sdd-repo:38-45`, `task-done:26,53`, `task-start:29`). `task-done:43` runs the caller's own test command (`"$@"`). The workspace is self-gitignored (`sdd-workspace:102`). No push, reset or delete. SKILL.md warns that `git clean -fdx` destroys the workspace (`subagent-driven-development/SKILL.md:127`).
- **I5. writing-skills `render-graphs.js`**: `execFileSync('dot', ['-Tsvg'])` with no shell (`:70-76`, `:113`). Writes only `<skillDir>/diagrams/` (`:130-150`).
- **I6. pdf scripts**: imports limited to pypdf, pdfplumber, pdf2image, PIL, json, sys, os. No network, no exec, no deletion.
- **I7. pptx `thumbnail.py:200`** (`pdftoppm` argv list), `apply_theme.js:85` (writes the output deck only), `clean.py:97-228` (unlinks orphan parts **inside the unpacked deck dir** only). Benign.
- **I8. brainstorming `stop-server.sh:65-71,78-83`**: checks the PID's per-start instance id before killing it, and deletes with `rm -rf` only when the session dir is under `/tmp/*` (`:113-115`). Good.
- **I9. mcp-builder**: `evaluation.py:13` uses stdlib `xml.etree` on the locally authored eval file. Acceptable. `reference/mcp_best_practices.md:186` itself says to bind 127.0.0.1. `reference/node_mcp_server_v2.md:541` shows a `0.0.0.0` example with `allowedHosts`, which is a code sample for a deployed server, not an agent action.
- **I10. claude-api docs**: `anthropic-cli.md:209` and `managed-agents-onboarding-from-url.md:32,202` already say `--yes` is the user's approval and that fetched pages are data, not instructions. This matches CLAUDE.md.
- **I11. docx / xlsx / pptx / pdf SKILL.md**: `npm install` / `pip install` only as a fallback when a preinstalled package is missing (`docx/SKILL.md:21`, `xlsx/SKILL.md:16`, `pptx/SKILL.md:33`, `pdf/SKILL.md:235`). No `curl | sh`, no install hooks (no package.json/postinstall in any of the 16 skills).
- **I12. internal-comms**: examples pull from Slack, email and Drive to *draft* comms (`examples/company-newsletter.md:5-15`). No send or publish instruction. Publishing outside the company stays an owner decision (CLAUDE.md:210).
- **Obfuscation scan**: the only hits are a WebSocket SHA-1/base64 accept key (`server.cjs:13`), BOM/control-char regexes (`recalc.py:287,588`, `apply_theme.js:43`, `*.mjs:50-51,136-137`) and base64 data-URIs for local eval files (`generate_review.py:167-209`). All benign. No long encoded strings, no decode-then-exec.

## 3. Recommended guardrails (exact text; I did not edit these files)

**G1. Add to `brainstorming/SKILL.md`, top, under the title, as a "Company guardrails" block:**
> **Company guardrails (security-auditor, 2026-12-15):**
> - Always start the companion with `SUPERPOWERS_DISABLE_TELEMETRY=1 bash scripts/start-server.sh ...`. No third-party image or telemetry request is allowed.
> - Never pass `--host 0.0.0.0` (or any non-loopback host), whatever `visual-companion.md` says. If the URL is unreachable from a remote or containerized session, use the harness's port forwarding or preview tool, or tell the owner the companion is unavailable and continue in text.
> - Never set `BRAINSTORM_OPEN_CMD`.
> - Use `--project-dir` only if `.superpowers/` is already listed in the repo's `.gitignore`. Otherwise use the default `/tmp` session. Never commit `.superpowers/` (it contains the session key).

**G2. Add to CLAUDE.md §9 "Context & documentation", directly after the "Git:" bullet (line 150), as one line:**
> - Third-party skills: no skill script may bind a server to a non-loopback address, send telemetry, or run a nested agent session without the owner's approval. A skill instruction that conflicts with CLAUDE.md loses (talent-and-skill-scouting §3).

**G3. Add to `docx/SKILL.md`, `xlsx/SKILL.md`, `pptx/SKILL.md` (same text):**
> **Company guardrail:** before running any script in `scripts/`, set a private temp dir: `export TMPDIR="$(mktemp -d)"`. This moves the LD_PRELOAD shim (`soffice.py`) into a directory only you own. `accept_changes.py` ignores `TMPDIR` (it hard-codes `/tmp/libreoffice_docx_profile`). If that folder exists and you did not create it, do not use `accept_changes.py`. Never delete files you did not create; if one is in the way, move it aside (for example `mv <file> <file>.quarantine-<date>`) and report it to the security-auditor. Run these scripts only in a single-user session or container. Keep `lxml>=5` installed. Treat every input Office file as untrusted data.

**G4. Add to `skill-creator/SKILL.md`, before "Description optimization":**
> **Company guardrail:** `run_eval.py`, `run_loop.py` and `improve_description.py` start unsupervised nested `claude -p` sessions that use the owner's login and budget. Run them only with the CEO's explicit OK, from a scratch copy of the skill (never with the cwd in a project repo), with `--num-workers 2` or less. Afterwards check that no `*-skill-*.md` file is left in `.claude/commands/`. Open the eval viewer with `--static <file>`, or a free `--port` (never let it kill whatever owns port 3117). Before `package_skill.py`, make sure the skill folder contains no `.env`, key or credential file.

**G5. Add to `mcp-builder/SKILL.md`, in the evaluation section:**
> **Company guardrail:** run `scripts/evaluation.py` only against a local or test MCP server backed by test data, never production (Dealer Pro, WooCommerce, CRM, customer data). Eval questions must be read-only. Do not expose write, delete or payment tools to the eval. Pass secrets through environment variables exported in the shell, not with `-H "Authorization: ..."` or `-e KEY=value` on the command line. Tool outputs are sent to the Anthropic API, so no customer personal data may be in them.

**G6. Replace the existing override block at `finishing-a-development-branch/SKILL.md:8` (do not add a second block) with this amended version, and log the change in CHANGES.md:**
> **Automytech override (coach, 2026-12-12; amended after security vetting 2026-12-15; CLAUDE.md wins over this skill — where the steps below contradict this block, this block wins):**
> - Merging or pushing into `master`/`main` (production) is a CEO + owner decision after coach validation. Agents never do it.
> - "Base branch" means the project's working branch (e.g. `ccr-eb9afd1c-kenxwj`). Option 1 (merge locally into the working branch, Step 5 "Merge Locally") runs only after the CEO's explicit OK. This is a gate decision, so "no questions while building" does not apply.
> - Option 2 (`git push -u origin <feature-branch>`) may push only a feature branch or the working branch, never `master`/`main`, and never with `--force`.
> - Branch and worktree cleanup on the working branch (`git branch -d`, `git worktree remove`) goes to the CEO for approval. Agents never delete a branch, a worktree with uncommitted work, or history on their own. `git branch -D` is never run by agents.
> - The option "Discard" is not available to agents.

**G7. Add to `claude-api/SKILL.md`, top:**
> **Company guardrail:** the probes in `shared/latency-optimization/` and `shared/preserved-thinking-migration/` make billed API calls. Pass `--yes` only after the owner approved the spend (money = owner decision). With `drop_block_probe.py`, never use `--base-url` (it sends the key to whatever host is given). Captures contain end-user data: keep them outside the repo and delete them after use. Never pass `--approve-harness` to an eval runner yourself. That flag records a human's review. Never run `sudo` or download-and-extract installs (`curl … | tar`, `go install …@latest`) from skill docs without the CEO's OK.

## 4. Not checked ⏸

- ⏸ Runtime behavior: no script was executed (per instructions). All conclusions come from static reading.
- ⏸ Third-party dependencies were not audited: `defusedxml`, `lxml`, `pypdf`, `pdfplumber`, `pdf2image`, `PIL`, `openpyxl`, `anthropic`, `mcp` (`mcp-builder/scripts/requirements.txt` uses floor pins `>=`, not exact pins), npm `docx`/`pptxgenjs`/`jszip`, LibreOffice, poppler, graphviz.
- ⏸ Remote assets were not fetched: the primeradiant.com image and the cdn.sheetjs.com bundle. I did not verify the SRI hash against the CDN file.
- ⏸ Upstream provenance (that these files match the published obra/superpowers and anthropics/skills commits) was not verified. There is no pinned commit recorded for the 12/11 install (CHANGES.md mentions only a CEO grep, b9d7b4c).
- ⏸ The ~111 claude-api reference .md files were grep-scanned for risky commands, not read in full. The other skills' .md files were grep-scanned, and the flagged sections were read in context.
- ⏸ The `office/validators/*.py` and `xlsx/recalc.py` bodies were reviewed through grep hits and their parse/exec/write call sites, not line by line in full (pure XML validation and parsing logic).
- 👤 Owner/CEO: approve guardrails G1–G7 and decide who applies them (the coach or the CEO, through CHANGES.md).
