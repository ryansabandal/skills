---
name: harness-audit
description: >-
  Perform a strictly read-only, harness-agnostic prompt-audit and harness-audit
  of agent instructions (AGENTS.md, CLAUDE.md, GEMINI.md, rules), skills,
  subagents, MCP servers, plugins, permissions, and lifecycle hooks. Use when
  the user asks to audit, slim, de-scaffold, or optimize prompts, rules,
  context footprint, or coding-agent harness configuration—especially after
  upgrading to a newer model or harness release.
argument-hint: "[antigravity|claude|codex|cursor|gemini|copilot|opencode|all] [workspace-only|global-only|prompts-only|harness-only|<path>]"
---

# Prompt & Harness Audit

Perform a **strictly read-only, secret-safe, evidence-first audit** of active prompts and coding-agent harness customizations to remove dead model-babysitting scaffolding, cut always-on context tax, fix broken hook/MCP/subagent/permission plumbing, and promote fragile prose rules into deterministic checks.

## Guardrails

- **Strictly read-only & lock-free:** Never edit files, mutate harness settings or caches, install/uninstall plugins, or run builds or test suites. Pass `--no-optional-locks` on any `git` command.
- **Secret-safe inspection:** Never echo secret values, tokens, API keys, passwords, cookies, or `Authorization` headers from MCP configs, settings files, `.env`, or TOML/YAML configs. Redact sensitive keys before printing JSON (`jq 'walk(if type=="object" then with_entries(if (.key|test("(?i)token|key|secret|pass|auth|cred|cookie|header")) then (if (.value|type)=="string" then .value="<redacted>" elif (.value|type)=="object" then .value=(.value|with_entries(.value="<redacted>")) else . end) else . end) else . end)'`) or inspect key names only for TOML/YAML/env files (or when `jq` is unavailable), citing variable/key names only.
- **Harness-aware & future-proof baseline:** Never rely on hardcoded model names, memorized cutoff assumptions, or static byte/token caps, and never apply one harness's schema to another. Anchor every audit dynamically against:
  1. **Detected harness(es)** actually present in scope (e.g., Antigravity, Claude Code, Codex, Cursor, Gemini CLI, OpenCode, GitHub Copilot, or custom `.agents/` setups) and their current documented contracts (local schemas, `<cli> --help`, or official docs when accessible). Mark any schema limit or field behavior that cannot be verified locally as unverified instead of guessing.
  2. **Active model capabilities** in the target runtime (native reasoning/thinking effort, parallel tool calls, subagent/delegation primitives, structured output, progressive skill loading, lazy MCP/tool loading).
- **Protect load-bearing guards:** Separate compensatory model-babysitting from true local ground truth and irreversible safety/authority guards (redaction, sandbox/git boundaries, approval/digest gates). Never recommend deleting a behavioral guard without either replacing it with a deterministic check or pairing it with an ablation check.
- **Scale depth to risk:** Use [references/tool-scopes.md](./references/tool-scopes.md) in Batch 1 whenever resolving single-tool path boundaries or sibling exclusions. Use a fast pass for 1–2 small instruction files; whenever auditing multiple files, hooks, subagents, MCP servers, permissions, plugins, or post-model-upgrade scaffolding, read [references/lenses.md](./references/lenses.md) before finalizing findings.

## Workflow (Target: 2–3 Parallel Tool Batches)

1. **Batch 1 (resolve tool scope first, then scoped inventory):**
   **Resolve the tool filter *before* listing, measuring, or reading any files** from invocation arguments or the user request: optional tool target (`antigravity`, `claude`/`claude-code`, `codex`, `cursor`, `gemini`/`gemini-cli`, `copilot`/`github-copilot`, `opencode`, `all`) combinable in any order with modifiers (`workspace-only`, `global-only`, `prompts-only`, `harness-only`, or `<path>`).
   - *Default (no tool argument):* Target the active runtime harness if unambiguous; otherwise `all`.
   - *Unknown tool name:* Treat a token as `<path>` only if it contains `/` or `\`, starts with `.` or `~`, has a file extension, or exists on disk. Stop immediately on any other unrecognized token without scanning files, list supported tool aliases, and ask the user to confirm an alias or explicit path(s).
   - Load [references/tool-scopes.md](./references/tool-scopes.md) before scanning so excluded tools' files are never listed, `wc`-measured, or read into context. Then, in parallel:
     - Inventory and measure (`wc -c -l`) *only* the resolved tool's in-scope workspace/global paths and shared cross-tool paths (honoring active modifiers), and check whether repo-local doc-contract, lint, or skill-validation scripts exist.
     - Probe only top-level marker presence (never reading contents) for excluded sibling harness roots to populate `Excluded tools/roots`. If zero in-scope files exist for the requested tool, stop without auditing neighboring tools and emit the two-section report with Verdict `Not configured in scope` plus the canonical paths checked.
2. **Batch 2 (content read & mechanical path/schema verification):**
   Read only in-scope files discovered in Batch 1 (always-on instruction/rule files, skill/command frontmatter and bodies, subagent definitions, hook configs, permission settings, secret-redacted MCP configs) plus explicit `@`-import, `@[label](path)`, or symlink targets referenced by those files (marking cross-tool targets as shared). Verify every referenced file path, helper script, CLI flag, glob pattern, and relative link exists on disk. Never read excluded tools' files.
3. **Batch 3 (only if triggered — deep couplings, hook scripts & docs):**
   Inspect referenced hook scripts for debounce, exit-code, and termination safety; check cross-file or cross-plugin name/MCP collisions; check local harness docs/schemas (or official docs if online access is available) for unfamiliar config or hook fields.
4. **Run the six future-proof lenses, calibrate severity & filter for signal** (see [references/lenses.md](./references/lenses.md)):
   1. **Model-capability delta & obsolete scaffolding** — CoT/scratchpad crutches fighting native reasoning, all-caps shouting, micro-recipes restating base competence, redundant subagent/verifier ceremonies, stale pinned model IDs or retired-model workarounds.
   2. **Context budget & progressive disclosure** — always-on reference bloat better served by path/glob-scoped rules, on-demand `SKILL.md`, or `references/`; oversized instruction files risking truncation or adherence dilution; vague skill descriptions; unused active MCP servers/plugins adding per-turn tool-schema tax.
   3. **Rule conflicts, drift & stale references** — global-vs-workspace or subdirectory contradictions, dead paths/scripts/flags/imports, copy-pasted rules across `AGENTS.md`/`CLAUDE.md`/skills, brittle free-text formatting prose.
   4. **Lifecycle hooks, loops & schema traps** — un-debounced per-step/per-tool context injections, unbounded `Stop`/continuation loops, harness schema or exit-code/stdout mismatches failing open silently, bad matchers or unquoted paths, slow synchronous hooks without tight timeouts.
   5. **Subagent, MCP & permission hygiene** — over-broad or invalid subagent `tools:`, silent plugin/MCP name collisions, deprecated transports or hardcoded secrets in MCP configs, relative-path/env traps, overly permissive shell allowlists or contradictory allow/deny rules.
   6. **Prose-to-code promotion & upgrade ablation** — repeating prose bans convertible to zero-token types/linters/CI checks/blocking hooks, plus A/B ablation checks for non-obvious model-upgrade trims.

   Drop stylistic nitpicks. Calibrate severity:
   - `Critical` = infinite loop, security/secret leak, overly broad privilege bypass, or silent component drop/break;
   - `High` = conflicting rules, un-debounced per-step context injection, truncation cliff, broken hook/path/import, or failing-open guard;
   - `Medium` = meaningful always-on token/schema waste or compensatory scaffolding removable on current models;
   - `Low` = minor description or hygiene improvement.
   - **Concrete counterexample rule:** Every `Critical`/`High` finding — and any hook, matcher, permission, or schema finding — must include a minimal concrete failing trigger/input and traced outcome, not a speculative concern.
   - **Shared-file blast-radius rule:** During single-tool audits (`Tool scope != all`), any finding touching a shared cross-tool file (`AGENTS.md`, `GEMINI.md`, `.agents/skills/`, `.mcp.json`, or `@`-imported/symlinked targets) must include a `Cross-tool blast radius:` note naming sibling harnesses that consume it (see [references/tool-scopes.md](./references/tool-scopes.md)).

## Output Format

Deliver this **two-section Audit Report** so findings are written once (never duplicated outside and inside the fence):

### 1. Executive Summary & Action Index
- **Plain-language summary (2–4 short bullets):**
  - Verdict (`Lean`, `Trim recommended`, `Fixes required`, or `Not configured in scope`), resolved `Tool scope`, and measured always-on footprint (bytes/lines across always-on files; count of active skills, subagents, MCP servers, hooks, and plugins).
  - Top 2–4 context, reliability, or model-upgrade wins found.
  - Any open policy or workflow choices for the user (`Q1`, …).
- **Clickable action index:** Compact table (`| ID | Severity & Action | Evidence |`) mapping each finding ID (`F1`, `F2`, …; `Decision` for `Q1`, …) to clickable `file://` line links (`[AGENTS.md](file:///abs/path/AGENTS.md#L10-L25)`) where supported, or exact `path:line` references.

### 2. Prompt & Harness Audit Report (Copy-Pastable)
Provide the complete report inside **one** fenced plain-text block (` ```text `) — tool-agnostic, secret-free, no IDE-specific tool names or `file://` URLs, and no conversational preamble:

1. **Instruction Header (2–3 lines):**
   Instruct the applying agent to verify each finding against primary files and the target harness's current docs, push back with `path:line` evidence if wrong, apply approved mechanical fixes/trims, run any local schema/lint/doc-contract validation checks, report a **Before → After** byte and component delta mapping each `F<n>` to accepted/rejected with rationale, and run the Ablation Plan before permanently retiring non-obvious behavioral guards.
2. **Baseline & Footprint Summary:**
   - `Tool scope: <tool | all>` (with active scope modifiers/path if set) and `Excluded tools/roots: <list or None>`.
   - Detected harness(es) in scope and active model tier observed.
   - Always-on instruction footprint (bytes and lines per file + aggregate) and counts of active skills, subagents, MCP servers, hooks, and plugins.
   - `Verified Clean`: 1–3 concise bullets naming high-risk surfaces explicitly checked and confirmed sound.
   - Verdict (`Lean` | `Trim recommended` | `Fixes required` | `Not configured in scope`).
   - Unverified items *(include only if applicable — harness limits, schemas, or files that could not be verified locally, with how to check them)*.
3. **Findings & Trims (`F1`, `F2`, … ordered `Critical` → `Low`):**
   - `F<n> [<Severity>] [<Delete | Demote to on-demand | Promote to code/check | Fix bug/schema | A/B test on new model>] (<Lens>) — <short title>`
   - `Problem:` Concrete failure, conflict, or per-turn token/latency tax (with minimal concrete failing trigger/input and traced outcome for `Critical`/`High` and hook/matcher/permission/schema findings).
   - `Evidence:` Exact `path:line` references, byte/line counts, or redacted config keys.
   - `Fix:` Surgical edit, progressive-disclosure move, deterministic script/check replacement, or config/permission adjustment.
4. **Model-Upgrade Ablation Plan *(include when `A/B test on new model` items exist; else `None needed — mechanical fixes only.`)*:**
   1–2 representative repo tasks comparing baseline vs trimmed configuration on outcome correctness, tool turns, and token/context footprint, with explicit keep/revert criteria.
5. **Open Decisions & Recommendations (`Q1`, `Q2`, …):**
   Policy or workflow tradeoffs requiring user choice, with `(Recommended)` option first and concise reasoning. *(Write `None.` if none remain.)*
