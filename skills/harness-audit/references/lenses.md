# Deep Prompt & Harness Audit Lenses

Load this reference to evaluate prompts, instruction files, skills, subagents, MCP configs, permissions, plugins, and lifecycle hooks against current model capabilities and the detected harness's contracts.

## 1. Model-Capability Delta & Obsolete Scaffolding
Classify every instruction and orchestration step against a timeless four-bucket test whenever a stronger model generation ships:
- **Keep (Local ground truth & hard boundaries):** Non-obvious repo facts contradicting training priors, environment/version pins, domain invariants, and irreversible safety/authority/redaction boundaries. Even a superhuman model cannot guess private repo history or org policy.
- **Cut or A/B-test (Compensatory model babysitting):**
  - *Reasoning crutches:* `"Think step by step"`, forced XML scratchpads, or mandatory pre-tool prose recaps that fight native reasoning models and inflate output tokens (which cost multiples of input tokens).
  - *Instruction shouting:* Repeated `CRITICAL` / `ALWAYS` / `NEVER` / `YOU MUST` boosters that cause frontier instruction-following models to over-trigger, refuse benign edge cases, or ignore surrounding nuance.
  - *Competence restatements:* Tutorials on standard libraries, generic git/testing lectures, or rigid step-by-step micro-recipes dictating *how* to search/read files when goal + verification criteria suffice.
  - *Redundant agent layers:* Multi-agent ceremonies or repeat full-suite verifier loops kept for low-risk edits where a single fresh pass plus deterministic test/digest checks achieves equal defect catch at a fraction of context cost.
  - *Stale model pins:* Hardcoded legacy model IDs, obsolete context-window assumptions, or workarounds explicitly targeting retired model quirks.

## 2. Context Budget & Progressive Disclosure
- **Always-on tax:** Measure every always-loaded instruction file (`AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`, unscoped rule files, and global equivalents). Flag reference tables, rare runbooks, stack tutorials, or historical changelogs sitting in always-on context; move them to path/glob-scoped rules (e.g., `.claude/rules/` with `paths:`, `.cursor/rules/` with `globs:`, `.github/instructions/` with `applyTo:`), an on-demand `SKILL.md`, or `skills/<name>/references/`.
- **Truncation & adherence dilution:** Check per-file and aggregate instruction sizes (including expanded `@import` / file-reference includes) against the detected harness's documented limits. Even below hard truncation caps, sprawling instruction files dilute compliance on load-bearing rules—flag bloated sections and competing priorities.
- **Skill routing signal:** Check `SKILL.md` frontmatter (`name` matching folder name, concise third-person `description` stating *what* and *when*, manual-only flags like `disable-model-invocation: true` for explicit workflows). Flag vague descriptions causing false activations or missed routing, and bloated `SKILL.md` bodies inlining bulky examples instead of linking `references/` or `scripts/`.
- **Unused active tool/MCP tax:** Flag enabled heavy MCP servers or plugins unrelated to the active workspace whose tool schemas load into every turn or add startup latency.

## 3. Rule Conflicts, Drift & Stale References
- **Precedence collisions:** Compare user-global rules against repo-root and subdirectory instruction files, skills, and subagent prompts for contradictory directives (e.g., conflicting test runners, package managers, commit/branch policies, or formatters).
- **Dead pointers:** Verify every file path, `@import` target, helper script, CLI subcommand/flag, MCP tool name, and slash command named in rules/skills actually exists.
- **Cross-file duplication:** Flag copy-pasted rule blocks across `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, and skills. Prefer one canonical source plus a thin import shim or symlink so edits do not drift. During single-tool audits (`Tool scope != all`), never recommend trimming or relocating rules inside shared cross-tool files (`AGENTS.md`, `GEMINI.md`, `.agents/skills/`, `.mcp.json`, or `@`-imported files) without flagging **cross-tool blast radius** and preferring tool-exclusive paths for tool-specific directives.
- **Free-text parser fragility:** Flag workflows where prompts beg models to match brittle Markdown/regex layouts instead of validating structured JSON/records via a helper CLI or schema inside the worker's turn.

## 4. Lifecycle Hooks, Loops & Schema Traps
Verify against the **detected harness's** hook contract (never assume Claude Code, Cursor, Gemini CLI, Codex, or custom harnesses share field names or exit-code semantics):
- **Un-debounced per-step/per-tool bloat:** Hooks running on every model call, prompt submit, or tool use that inject reminders without gating on first-turn / idempotent state duplicate context on every step.
- **Infinite `Stop` / continuation loops:** Flag `Stop` or post-turn hooks that block stopping or force continuation without checking a loop-guard flag (e.g., `stop_hook_active`) or a bounded retry counter.
- **Fail-open schema, stdout & exit-code bugs:** Flag hook outputs with unknown/wrong-harness field names, stray non-JSON logging on `stdout` breaking JSON-mode parsers, wrong exit codes for blocking vs warning, missing executable bits (`chmod +x`), or unquoted paths containing spaces.
- **Matcher drift:** Flag overly broad wildcards (`*` / empty matchers) firing expensive hooks on read-only tools, or regex/tool-name typos that silently never match.
- **Critical-path latency:** Hooks execute synchronously in the agent loop; flag slow network/build/full-test commands or missing tight timeouts.

## 5. Subagent, MCP & Permission Hygiene
- **Least-privilege subagents:** Check subagent frontmatter (`tools:`, `disallowedTools:`, read-only/sandbox mode, max turns, model selection). Flag read-only reviewers or researchers that inherit write/shell tools, invalid tool names for the target harness, or overlapping subagent descriptions that confuse routing.
- **Namespace & config collisions:** Check user-level and project-level MCP configs, plugins, and custom commands/skills for duplicate names that silently shadow or drop entries.
- **MCP transport, path & secret hygiene:** Flag hardcoded API keys/tokens in committed MCP configs (use env-var indirection and keep local secrets untracked), deprecated transports (e.g., legacy SSE where Streamable HTTP or stdio is expected), fragile relative paths or unpinned `npx` packages (`@latest` or unversioned commands on untrusted registries), and redundant MCP servers wrapping CLIs already installed locally.
- **Permission & allowlist hygiene:** Audit settings allow/deny lists for overly permissive shell wildcards (e.g., unrestricted `Bash(*)`, `sudo`, `rm -rf`, `curl | sh`), bypass flags left enabled by default, or contradictory allow/deny rules where order of precedence silently weakens a boundary.

## 6. Prose-to-Code Promotion & Upgrade Ablation
- **Escalate repeating faults out of prose:** When a rule forbids a recurring defect ("never coerce unknown to 0", "never import X in Y", "never edit generated files", "always redact Z"), recommend promoting it to a type, linter rule, pre-commit/CI check, or blocking pre-tool hook—shrinking the prose note to a 1-line pointer.
- **Empirical ablation over blind deletion:** When recommending removal of non-obvious prompt constraints or review passes after a model upgrade, tag them `[A/B test on new model]` and define 1–2 concrete representative tasks + pass/revert metrics (defect parity, tool turns, non-cache/output token delta) so cuts are verified rather than guessed.
