# Tool Scope Map & Cross-Tool Boundaries

Load this reference in **Batch 1 before listing, measuring, or reading workspace or global files** whenever resolving a single-tool audit or separating sibling harnesses.

## 1. Supported Tool Aliases & Argument Resolution

| Canonical Target | Accepted Aliases |
|---|---|
| `antigravity` | `antigravity` |
| `claude` | `claude`, `claude-code` |
| `codex` | `codex` |
| `cursor` | `cursor` |
| `gemini` | `gemini`, `gemini-cli` |
| `copilot` | `copilot`, `github-copilot` |
| `opencode` | `opencode` |
| `all` | `all` |

- **Combinable modifiers (any order):** `workspace-only`, `global-only`, `prompts-only`, `harness-only`, or a target `<path>`. Multiple valid tool aliases may be unioned (`Tool scope: claude, antigravity`).
- **No tool argument:** Default to the active runtime harness if unambiguously identifiable (recording detected sibling roots under `Excluded tools/roots`); otherwise default to `all`.
- **Path vs unknown tool name:** Treat an argument as `<path>` only if it contains `/` or `\`, starts with `.` or `~`, has a file extension, or resolves to an existing file/directory on disk. For any other unrecognized token, **stop immediately** before listing or reading files, list the supported aliases above, and ask the user to confirm a supported alias or explicit path(s).
- **Zero matching files:** If no in-scope files exist for the resolved tool, do not audit neighboring tools. Emit the standard two-section report with Verdict `Not configured in scope`, `Tool scope`, `Excluded tools/roots`, and the canonical paths checked.

## 2. Per-Tool Path Matrix

All paths are evaluated relative to the repository root (workspace) and `$HOME` (global). Always apply secret-safe redaction before inspecting JSON/TOML/YAML configs.

| Tool | Tool-Exclusive Workspace Paths | Tool-Exclusive Global Paths | Shared Cross-Tool Paths (Flag Blast Radius) |
|---|---|---|---|
| `antigravity` | `.agents/rules/`, `.agents/hooks.json`, `.agents/plugins/`, `.agents/skills.json`, `.agents/plugins.json`, `.agent/`, `_agents/`, `_agent/` | `~/.gemini/config/` (`rules/`, `skills/`, `plugins/`, `hooks.json`, `mcp_config.json`, `skills.json`, `plugins.json`, `config.json`), `~/.gemini/antigravity/` *(user config only; skip transcripts/brain/caches)* | `AGENTS.md`, `GEMINI.md` *(with `gemini`)*, `.agents/skills/`, `~/.gemini/GEMINI.md` *(with `gemini`)*, `~/.agents/skills/`, `@[label](path)` / manifest `entries` targets |
| `claude` | `CLAUDE.md`, `CLAUDE.local.md`, `.claude/` (`CLAUDE.md`, `settings.json`, `settings.local.json`, `rules/`, `skills/`, `agents/`, `commands/`, `hooks/`), `.claude-plugin/` | `~/.claude/` (`CLAUDE.md`, `settings.json`, `rules/`, `skills/`, `agents/`, `commands/`, `plugins/`), `~/.claude.json` *(MCP/config keys only; redact auth/state)* | `.mcp.json` *(with `copilot`/MCP clients)*, explicit `@`-import or symlink targets (e.g. `@AGENTS.md`) — *skip `AGENTS.md` and `.agents/` unless explicitly imported or symlinked* |
| `codex` | `.codex/` (`config.toml`, `hooks.json`, `AGENTS.md`, `skills/`, `rules/`), `AGENTS.override.md` | `~/.codex/` (`AGENTS.md`, `AGENTS.override.md`, `config.toml`, `hooks.json`, `skills/`, `rules/`) | `AGENTS.md`, `.agents/skills/`, `~/.agents/skills/` |
| `cursor` | `.cursor/` (`rules/*.mdc`, `rules/*.md`, `skills/`, `hooks.json`, `hooks/`, `mcp.json`, `agents/`, `commands/`), `.cursorrules`, `.cursorignore` | `~/.cursor/` (`rules/`, `skills/`, `hooks.json`, `mcp.json`, `agents/`, `commands/`) | `AGENTS.md`, `.agents/skills/`, `~/.agents/skills/` |
| `gemini` | `.gemini/` (`GEMINI.md`, `settings.json`, `skills/`, `commands/`, `agents/`, `policies/`, `extensions/`, `hooks/`), `gemini-extension.json` | `~/.gemini/settings.json`, `~/.gemini/skills/`, `~/.gemini/commands/`, `~/.gemini/agents/`, `~/.gemini/policies/`, `~/.gemini/extensions/` *(exclude `~/.gemini/config/` & `~/.gemini/antigravity/`)* | `GEMINI.md` *(with `antigravity`)*, `~/.gemini/GEMINI.md` *(with `antigravity`)*, `.agents/skills/`, `~/.agents/skills/`, `@`-import targets *(and `AGENTS.md` only if configured via `context.fileName`)* |
| `copilot` | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `.github/agents/*.agent.md`, `.github/hooks/*.json`, `.github/skills/`, `.github/prompts/*.prompt.md`, `.github/mcp.json`, `.vscode/mcp.json` | `~/.copilot/` (`copilot-instructions.md`, `mcp-config.json`, `hooks/`, `skills/`, `agents/`, `config.json`) | `AGENTS.md`, `.agents/skills/`, `~/.agents/skills/`, `.mcp.json` |
| `opencode` | `opencode.json`, `opencode.jsonc`, `.opencode/` (`opencode.json*`, `skills/`, `agents/`, `commands/`, `plugins/`, `rules/`) | `~/.config/opencode/` (`opencode.json*`, `AGENTS.md`, `skills/`, `agents/`, `commands/`, `plugins/`) | `AGENTS.md`, `.agents/skills/`, `~/.agents/skills/` *(note `CLAUDE.md` only as fallback if `AGENTS.md` is absent; never audit `.claude/`)* |
| `all` | Union of all detected workspace harness roots | Union of all detected global harness roots | Evaluated jointly across all detected harnesses |

Nested `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md`, and `GEMINI.md` in subdirectories follow the same tool ownership as their repo-root counterparts.

## 3. Strict Exclusion & Sibling-Boundary Rules

- **Never read excluded tools:** When `Tool scope != all`, never list contents, run `wc`, or read files inside any other tool's exclusive paths. Run only a lightweight existence check on top-level markers (`.claude/`, `CLAUDE.md`, `CLAUDE.local.md`, `.codex/`, `.cursor/`, `.cursorrules`, `.gemini/`, `.github/copilot-instructions.md`, `.github/instructions/`, `.opencode/`, `opencode.json*`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `.mcp.json`) so skipped roots can be listed under `Excluded tools/roots`.
- **`.agents/` boundary:** `.agents/skills/` and `~/.agents/skills/` are shared cross-tool Agent Skills paths (`antigravity`, `codex`, `cursor`, `gemini`, `copilot`, `opencode`). By contrast, `.agents/rules/`, `.agents/hooks.json`, `.agents/plugins/`, `.agents/skills.json`, and `.agents/plugins.json` are `antigravity`-exclusive and must be skipped when auditing other tools.
- **`~/.gemini/` boundary:** `~/.gemini/config/` and `~/.gemini/antigravity/` belong to `antigravity`; `~/.gemini/{settings.json,skills,commands,agents,policies,extensions}` belong to `gemini`; `~/.gemini/GEMINI.md` is shared by both.
- **Explicit imports & symlinks:** Only read a file outside the target tool's exclusive paths if an in-scope file explicitly imports (`@path`, `@[label](path)`) or symlinks to it, and tag that target as shared.

## 4. Scope Modifier Interactions

- **`workspace-only`:** Omit all global paths; record `global roots skipped (workspace-only)` in `Excluded tools/roots`.
- **`global-only`:** Omit all workspace paths; record `workspace roots skipped (global-only)` in `Excluded tools/roots`.
- **`prompts-only`:** Within the resolved tool's paths, include only instruction, rule, skill, command, and subagent markdown files (skip hooks, MCP configs, plugins manifests, and permission settings).
- **`harness-only`:** Within the resolved tool's paths, include only settings, hooks, MCP configs, plugins, and permissions (skip prose instruction files unless referenced by hooks/settings).
- **`<path>`:** Restrict workspace discovery to that file or directory while still enforcing the resolved tool filter.

## 5. Cross-Tool Blast-Radius Requirement

During any single-tool audit (`Tool scope != all`), whenever a finding recommends editing, trimming, relocating, or deleting a **shared cross-tool file** (`AGENTS.md`, `GEMINI.md`, `~/.gemini/GEMINI.md`, `.agents/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md`, `.mcp.json`, or an `@`-imported/symlinked file):

1. Add a **`Cross-tool blast radius:`** note in the finding's `Problem:` or `Fix:` naming the other harness(es) that consume that file (highlighting any sibling roots actually detected in the workspace/global probe).
2. Prefer moving tool-specific directives out of the shared file into a **tool-exclusive path** (e.g., `.agents/rules/` for Antigravity, `.claude/rules/` for Claude, `.cursor/rules/` for Cursor, `.github/instructions/` for Copilot) while preserving genuinely cross-tool invariants in the shared file.
