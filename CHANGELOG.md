# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Hooks: the PreToolUse hooks now fail closed (ADR 0013). On unreadable input or an internal error, `block-force-push` blocks and `guard-secrets` asks, instead of letting the call through. Detection cases taken from `atta/spine/guard.py` (github.com/esneyder/atta, MIT).
- `block-force-push` also blocks `eval` with a quoted argument, here-strings, `pwsh -Command`/`-EncodedCommand` (decoded), `cmd /c`, `git -c`/`--config-env` and `git config` writes of `alias.*`, `remote.*`, `url.*`, `include*` or `core.hooksPath`, `GIT_CONFIG*`/`GIT_ALIAS*` in the environment, a shell or `pwsh` that reads its commands from a pipe or stdin (`curl … | sh`), `xargs` feeding a shell, `eval`, `pwsh`, `cmd` or `git` with no visible subcommand, and `git push` fed by `xargs`. Only `$env:` is case-insensitive for `GIT_CONFIG*`/`GIT_ALIAS*`. Shells only count in command position (`cat a | grep sh` passes). The git alias and quoted `eval` gaps are closed.
- `guard-secrets` inspects the same forms for secrets (including the values of `git -c`, `GIT_CONFIG*` and each quoted value of `GIT_CONFIG_PARAMETERS`) and asks when it cannot see what runs, `xargs` into a shell included.

### Added

- `/orch-stats`: `t%` column (share of total worker time), `*` on agents that are not relevo workers (e.g. `general-purpose`), rejections per reason in the level block (`obligatorio:32(R:9)`) and a line for reasons outside §5.2. New hints for mandatory-route overuse and turn caps.
- `Explore` reports `ESTADO: OK | NO_ENCONTRADO | PENDIENTE_APROBACION` as its first line, so telemetry no longer counts it as `SIN_ESTADO`.
- `guard-workers` hook (PreToolUse on Write, Edit, MultiEdit, NotebookEdit and Bash): for `verificador`, `Explore` and `clasificador` (by `agent_type`) it blocks the write tools and the Bash writes it recognizes (redirections, `tee`, `sed -i`, `rm`, `mv`, `cp`, `tar -x`, `git stash`/`checkout`/`restore`…) unless the target is a temporary directory outside the project, such as one from `mktemp -d`. Registered by the installer, removed by the uninstaller and checked by `/orch-doctor`. ADR 0013.
- E2E: a real `verificador` cannot write to the repository or run `git stash`, can write under `mktemp -d`, and the main session is not affected (audit-pending #9).
- `trim-test-output` hook (opt-in: installed but not registered; add the `PreToolUse` Bash entry to enable): rewrites known test/lint/build commands to a wrapper that keeps the exit code and returns only the failure lines and the tail of outputs over 120 lines (full log in `$TMPDIR`). It never sets a permission decision. End-to-end result: Claude Code evaluates permissions on the rewritten command, which asks for approval even if `allow` covers the original, hence opt-in. See ADR 0020.
- `/orch-stats` shows an estimated cost (`$~` per agent, total, and the `verificador` by level and model) from a single price table.
- `/orch-doctor` check `claude:version` and an `env` warning for `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`.
- Policy §11 "Compact instructions", and an optional `statusline.py` (never registered by the installer).
- `implementador` quality rules (simplicity, comments, efficiency, steps, final review of the diff) and a non-blocking `[advertencia]` from the level 2 `verificador` for avoidable complexity visible in the diff. See ADR 0018.
- Telemetry: `nivel` and `motivo` (a slug, never free text) on `verificador` records, read from a new `Nivel:` report line.
- Policy §9 "Relevo de sesión": in long sessions, after a compaction or before closing with work left, the router overwrites `HANDOFF.md` (done, pending, key files, decisions, open questions, §3 budget); a new session reads it before acting. Workers ignore §9.
- `/orchestrator-init` detects three modes: inside a git repo, a multi-repo root (no git, git subfolders at level 1 or 2: init each subrepo, then a root `orchestrator.md`, `CLAUDE.md` and `settings.json` with `<subrepo>/`-prefixed sensitive paths) and no repo (skips the `.gitignore` step). It also detects `pubspec.yaml` and fixes only stale data in an existing `orchestrator.md`.

### Fixed

- `orch-telemetry`: a worker that ends with `SubagentHandback` was logged as `SIN_ESTADO` because the async hook read the transcript before that line was flushed (and `last_assistant_message` arrives empty). With no status found, the hook now re-reads the transcript up to 5 times, 0.5 s apart (`ORCH_TELEMETRY_RETRY_DELAY` can only shorten the delay; invalid values fall back to 0.5 s), recomputing the whole summary, and still always exits 0.

### Changed

- Installer (ADR 0023): a reinstall rewrites the relevo block of `CLAUDE.md` to the current template, with a backup; text outside the marks is never touched, and a begin mark without its end is left alone. `/orchestrator-init` removes `verificador obligatorio` and `verificador_modelo` from an existing project config, and `/orch-doctor` warns while they remain.
- Policy §2 (A4-A7), §3, §5, §7, §8 and table B (ADR 0022, user decision): reviews only run when the user orders them, on the scope the user names ("only step 2 of the form"). Without "independent" the router reviews that scope in line; with it, `verificador` (opus, clean context) does a full review of the scope. Automatic levels 0/1/2, project `verificador obligatorio` routes and the level 1 sonnet experiment (ADR 0019 M3) are gone. Findings go to the user and are fixed only if they ask. `ciclos: N/2` now counts red deterministic gates. The brief gains `alcance`; `/orch-stats` keeps reading older motivo slugs.
- Policy §0, §2 (A5, A7, table B), §3 and §5.2 (ADR 0021): with an opus main session, `arquitectura` and `bug_dificil` are designed in line (wide reads still go to `Explore`, tests and logs to `rapido`) and the plan is written to `.claude/work/<task>/plan.md` in the `arquitecto` format. Waves of 2 or more steps still get one `implementador` per step; a step alone in its wave is implemented in line by the router that planned it, unless it is high risk. With a non-opus session nothing changes. The budget becomes 1 design pass per task, in line or `arquitecto` (the counter keeps the name `arquitecto: N/1`), and an in-line design gets a level 2 `verificador` with `motivo: arquitecto`. It runs as an experiment, with rollback criteria in the ADR.
- `templates/CLAUDE.md.example` no longer says that architecture always goes through `arquitecto`; `/orch-doctor` warns (`claude-md:import`) when an installed `CLAUDE.md` block still has the old line (ADR 0021).
- Policy §10 (ADR 0017, user decision): by default everything written (work files, plans, reports, audits, docs, ADRs, CHANGELOG, commits, PRs) is for another model: one imperative line per instruction, no prose. Docs, ADRs and CHANGELOG only when asked or required by the project. README, chat replies, §7, third-party texts and explicit requests stay human. A project opts out with `formato de salida: humano`; relevo itself does (`.claude/orchestrator.md`).
- Policy §0, §2B and §3 (ADR 0016): cost is a reason to delegate. Searches stay inline only for ≤2 known files in one batch of ≤2 calls (>3 sequential searches → `Explore`); mechanical work stays inline only for 1 file and ≤10 lines, otherwise `rapido`; mechanical subtasks of a wave go to `rapido`. `rapido` covers mechanical multi-file changes without design, follows the parallel-worker rules and gets `maxTurns` 25 (was 15).
- Policy §3 (ADR 0015): the router splits a request into subtasks with `depende de` before delegating (inline, or from the `arquitecto` plan when there is design), groups tiny ones and splits those over ~200 lines or 5 files. Independent subtasks with disjoint files (shared indexes, routes, config, lockfiles and migrations count) run in waves of up to 4 workers launched in one message; gate 1 runs when a wave closes. Replaces the ~100+ lines threshold. `arquitecto` plans declare dependencies and waves; `implementador` avoids repo-wide formatters and tree-changing git when running in parallel.
- Policy §5.2 (ADR 0014, user decision): the `verificador` only runs for medium or high risk, docs that act as code, a project's mandatory routes touched by the diff, `arquitecto` output, replans, `revision` tasks and changes over 200 lines or 5 production files. A low-risk change up to that size goes with gate 1 alone (level 0). Mandatory routes now ask for level 1 instead of 2.
- `arquitecto` `maxTurns` 45 → 35, and its prompt asks for an early plan skeleton in `.claude/work/<task>/plan.md`.
- Experiment: the level 1 `verificador` in `normal` mode runs with `model: "sonnet"` and escalates to opus (`Nivel: 2 (escalado)`, no cycle used); level 2, recheck and everything §5.2 sends to level 2 stay on opus, and `verificador_modelo: opus` in a project's `orchestrator.md` turns it off. Applies on top of the ADR 0014 levels. It has a revert criterion at 30 days. See ADR 0019.
- Policy §9: after a closed, unrelated task the router suggests `/rename` and `/clear` instead of `/compact`.
- `maxTurns`: `arquitecto` 30 → 45 and `verificador` 25 → 35 (agents, ADR 0002 and agent cards).
- The `verificador` no longer runs on "risk medium+ or >1 file". The router picks a level from the real diff after the deterministic gate: 0 (no reviewer), 1 (focused) or 2 (full). See ADR 0012.
- The `verificador` receives the gate result and runs only targeted tests when it suspects something; the §5.3 router check is skipped if the router already ran that command on the same state.
- Effort capped at `medium` for every worker, enforced by a repository test: `verificador` high → medium, `arquitecto` xhigh → medium, `implementador` high → medium.
- `/orch-stats` shows median duration instead of the mean, plus a per-level block for the `verificador`.

## [0.2.0] - 2026-10-29

### Added

- Numbered high-risk list (policy §6bis), shared with `clasificador`, and a mandatory `Riesgo:` line in the `implementador` and `rapido` reports that feeds the final risk.
- `verificador` receives `base_commit`: a finding blocks only if the change caused it and it does not reproduce on the base; precision gate; `recheck` mode that reviews only the previous findings.
- Brief: `## Superficie permitida` section (never `.` or absolute paths), `base_commit`, `modo` and `recheck_findings[]`.
- Router check before the final summary: re-run 1 reported command and open 1 `Explore` citation.
- ADR 0009 and consistency tests for the risk line, the high-risk list and the `busqueda` row.
- `orchestrator/routing.json`, the single source of table B (rows and thresholds), and `scripts/render_routing.py`, which rewrites both copies (policy §2B and `clasificador`) between `relevo:routing` markers. `--check` runs in `make docs-check` and CI.
- Task logbook `.claude/work/<task>/estado.md` (policy §3) with the request, route, `arquitecto: N/1`, `ciclos: N/2`, slices, last verdict and next step; its counters win over the chat memory after a compaction and never go down.
- `orch-resume` hook (SessionStart, matchers `compact` and `resume`, 5 s timeout) that prints the open logbook of the current git root. It refuses when `.claude/work/` is not gitignored.
- Installer: `--pin-backup` and a `backups` command (`--pin`, `--unpin`) to list and pin backups.
- ADR 0010.
- `orchestrator/doctor.py` and the `/orch-doctor` command: a read-only diagnosis with nine checks (`python:version`, `frontmatter:valid`, `hooks:executable`, `hooks:registered`, `env`, `manifest:drift`, `claude-md:import`, `gitignore:work`, `routing:sync`). Each one has a stable id, a `pass`/`warn`/`fail` status and a remedy that is never applied automatically. Exit code 1 if any check fails.
- The installer also copies `doctor.py`, `routing.json` and `scripts/render_routing.py` into `orchestrator/` (recorded in the manifest), so `routing:sync` reuses the same render as CI.
- End-to-end tests in `tests/e2e/`: the real Claude Code CLI against a local fake of the Messages API (`ANTHROPIC_BASE_URL`), with scripted replies. They cover force push, `.env` reads, worker reports and telemetry, `maxTurns`, worker API errors, the spawn depth limit, the `Explore` override, and `orch-resume` on `compact` and `resume`. Opt-in with `make e2e`; not part of `make check` or CI. No API key and no cost.
- ADR 0011.

### Changed

- `busqueda` stays inline only if it also fits in 1 batch of ≤3 calls (~10k tokens); >5 sequential searches go to `Explore`.
- The 2nd cycle after a `RECHAZADO` for implementation is a recheck; a new finding is a warning and does not use a cycle.
- Parallel workers only for independent behaviour units (~100+ lines each, code + tests + docs together).
- Blocking prompts (`PENDIENTE_APROBACION`, `AMPLIAR`) are relayed with every option verbatim.
- Backups are deduplicated by checksum and only the 5 most recently used are kept, plus pinned ones and those holding an original replaced with `--force`.
- The `settings.json` merge fails without writing anything if the file has comments (JSONC) or duplicate keys.
- The hook merge may register one template command under several matchers; a command the user already has for that event is still left alone.
- `orch-resume` walks `.claude/work` through directory file descriptors (`O_NOFOLLOW` relative to each parent, `os.listdir(fd)`) instead of a path `islink` check followed by path access.
- Docs: audit-pending checks #1, #2, #3, #4 and #8 are closed by the end-to-end tests (#5 partly). With Claude Code 2.1.312, a worker stopped by `maxTurns` or by an API error does not fire `SubagentStop`, and in `claude -p` the async `orch-telemetry` hook never runs, so none of those leave a telemetry line. `docs/ARCHITECTURE.md` no longer claims that every worker is logged.

## [0.1.0] - 2026-10-22

First public release (alpha).

### Added

- Orchestration policy (`orchestrator/policy.md`): classification, routing tables, budget, two-gate verification and the list of sensitive actions that need human approval.
- Six workers: `clasificador`, `Explore` and `rapido` (haiku), `implementador` (sonnet), `arquitecto` and `verificador` (opus).
- Three hooks: `block-force-push` (blocks force pushes and remote branch deletions), `guard-secrets` (asks for confirmation before touching `.env`, private keys or credentials) and `orch-telemetry` (one local log line per finished worker).
- `orchestrator/stats.py` and the `/orch-stats` command to summarize the telemetry.
- `/orchestrator-init` command and `orchestrator/project-template.md` to enable the orchestrator per project.
- Technical documentation in `docs/` (in Spanish): architecture, routing, failure modes, glossary, agent data sheets, JSON Schemas for the worker contracts, decision records and examples.
- Installer and uninstaller (`scripts/install.sh`, `scripts/uninstall.sh`) with `--dry-run`, backups and a manifest, and templates for `settings.json` and `CLAUDE.md`.
- Test suite, linting, type checks and documentation checks, runnable with `make check`.
- Continuous integration and security tooling: CI, docs checks, secret scanning, CodeQL, dependency review, DCO check, automatic `security-sensitive` labeling of pull requests, `CODEOWNERS` and Dependabot.
- Community files: README (English and Spanish), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `GOVERNANCE.md`, issue forms and a pull request template.
- MIT license.

[Unreleased]: https://github.com/Turing0x/relevo/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/Turing0x/relevo/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Turing0x/relevo/releases/tag/v0.1.0
