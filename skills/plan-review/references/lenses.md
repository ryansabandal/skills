# Deep Plan-Review Lenses

Load this reference when reviewing multi-file plans or any plan touching parsers/regexes, CLI/state schemas, security/redaction, migrations, or cross-module workflows.

## 1. Workflow & Self-Contradiction Checks
- **Order-of-operations / TDD traps:** Does a proposed pre-edit gate require files or artifacts that cannot exist yet (e.g., rejecting nonexistent new test files before implementation begins)?
- **Phase leakage:** Does a "plan-only / no edits yet" step accidentally instruct the executor to write test files, edit docs, or mutate state?
- **Stop-condition collisions:** Do the plan's stop rules forbid the exact changes the plan itself requires (e.g., "stop if adding a CLI flag or state key" when a feature clearly needs additive flags/keys)? Distinguish **approved additive changes** from **unapproved or breaking changes**.
- **Git & branch hygiene:** Compare local branch HEAD against the remote base ref (`origin/main` or target base). Catch stale local branches, existing identically named branches, or implicit commit/push rules that conflict with repo handoff instructions.

## 2. Validator, Parser & Regex Traps
- **Read the actual regexes:** Never assume what a validator allows from its error message alone. Inspect exact character classes, anchors, negative lookaheads, and keyword blocklists.
- **Proposed workarounds vs existing checks:** Test proposed doc workarounds mentally (or by reading the exact rule) against existing parsers (e.g., adverse-word filters rejecting `"failed"`/`"skipped"` inside a parenthetical note).
- **Generated output vs self-checks:** Verify that any newly rendered text (e.g., `"pending"`, `"open"`, `"TBD"`, `"not verified"`, vault/local paths) will not trip downstream redaction, placeholder, or paste-safety validators.
- **Call-site completeness:** When relaxing or tightening a regex/helper (like a path validator), search for every call site and duplicate regex across the repo.

## 3. Downstream & Cross-Module Couplings
- **Audit every "no change" / "already safe" claim:** Explicitly verify the plan's claims about untouched callers, pass-through wrappers, baselines, or schemas (e.g. a wrapper that drops new return keys, or a "no change" script that shares a reader). Plans rarely misstate what they *do* edit; major misses hide in what they assumed needed no change.
- **Shared writers & sibling CLIs:** If restricting a subcommand (e.g., blocking certain event types in one CLI), check whether sibling scripts write to the same log, database, or state file—and check whether existing tests rely on them.
- **Audit, redaction & security scanners:** Check which file extensions and directories repo/vault scanners inspect. A newly introduced script folder, JSON field, or markdown note can trigger redaction or policy failures downstream.
- **Metrics, progression & reporting readers:** Check whether new statuses, work types, or evidence sections alter downstream scoring, eligibility tables, dashboards, or reports.
- **Generated artifacts & budgets:** Check build-generated outputs (adapters, lockfiles, catalogs, schemas) and automated caps (byte budgets, preload totals, lint rules). Recommend moving verbose instructions to on-demand reference files when preloaded docs are capped.

## 4. Source-to-Plan Fidelity
- **Verify repro/evidence coverage:** Confirm which findings an attached repro script, log, or bug report actually reproduces versus which ones need separate checks.
- **Check for silent drops or misattributions:** Every issue in the source report should map to an explicit fix, workaround, decision question, or conscious deferral—with accurate root-cause attribution.
- **Portable inputs:** Flag machine-specific paths (e.g., `~/Downloads/...`) or optional CLI dependencies (`pandoc`, `jq`) and suggest a lightweight fallback if missing.

## 5. Real Backward-Compatibility Surfaces
- **Verify actual legacy surfaces:** Replace generic or wrong-subsystem compatibility items with the real legacy states of the code being changed (e.g., old schema versions, unbound vs bound records, existing state files missing new keys, alternate execution modes).
- **Idempotency & retry paths:** Check what happens when stateful commands (close, migrate, publish, approve) are re-run after partial failure or on already-completed items.

## 6. Efficiency & Repo-Rule Hygiene
- **Honor local engineering rules:** Check `AGENTS.md` / `HANDOFF.md` / `CONTRIBUTING.md` for test-placement rules (e.g., reuse existing test files/fixtures instead of creating per-item copies, lowest-level unit tables over heavy subprocess tests), required verification records, and handoff updates.
- **Avoid duplicate heavy runs:** For multi-commit plans, run focused tests per commit and consolidate full-suite runs, builds, and independent diff reviews where safe instead of repeating expensive passes unnecessarily.
- **Tool-agnostic handoff hygiene:** Ensure the copy-pastable review report (or opt-in revised plan/brief) works cleanly in any agent/CLI (no Antigravity-only tool names, no broken local `file://` URLs, explicit repo/branch/check/stop criteria).
