# Deep Diff-Review Lenses

Load this reference when auditing multi-file diffs or any diff touching parsers/regexes, git/filesystem boundaries, CLI/state schemas, security/redaction, migrations, or generated artifacts.

## 1. Spec, Plan & Project-Rule Compliance
- **Requirement & AC traceability:** Map every requirement, acceptance criterion, and decision in the approved plan/ticket to both production logic and a corresponding test. Flag silent omissions or unapproved scope additions.
- **Adversarial red-first test coverage:** Check that tests cover negative and boundary inputs—not just happy paths: malformed inputs, empty/zero-item sets, exact-ID vs prefix/substring collisions, symlink/traversal rejections, Unicode line-break/quote escaping, and rollback on failure.
- **Test-level & fixture discipline:** Check local rules (such as `AGENTS.md`) for lowest-level unit/in-process testing, reusing existing test files/fixtures rather than adding per-item copies, and pinning rule tokens rather than brittle whole-sentence prose checks.
- **No weakened assertions:** Inspect every edit to an existing test file—flag relaxed assertions, deleted legacy-pin checks, or altered fixtures that silently weaken prior guarantees.
- **No tautological tests:** Flag tests that mock the unit under test, duplicate the implementation's own regex/formula instead of asserting hand-derived expected values, or check only `returncode == 0` without asserting persisted state, file contents, or output shape.

## 2. Failure Paths, Atomicity & Recovery
- **Validate before mutating:** Ensure prechecks (config validity, permissions, symlink checks, scope validation, `deepcopy` trial runs) complete *before* any file, journal/log, or git state is mutated on disk.
- **Crash & retry idempotency:** Trace interruption points between multi-step writes (marker save → git/IO action → state update → marker clear). Verify that retrying the same command after a crash at any boundary either recovers cleanly or refuses without corrupting user state.
- **Rollback ordering:** Verify `try/except/finally` and shell `EXIT` traps restore backups *before* deleting temporary directories, and never reset/destroy external user commits or pre-existing files on retry.
- **Exit-code & error-contract fidelity:** Check that new failure paths return the documented exit codes / exception types without leaking raw tracebacks or sensitive values.

## 3. Security, Containment & Validator/Regex Traps
- **Filesystem & git containment:** Check `realpath` vs lexical path handling, symlink components, parent-directory traversal (`..`), `.git` gitfiles / linked worktrees writing outside the allowed root, and environment overrides (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_COMMON_DIR`, `XDG_CONFIG_HOME`).
- **Argument & line-break injection:** Check leading `-` flags passed to subprocesses (`--` separators, `GIT_LITERAL_PATHSPECS=1` on glob-named paths) and Unicode line separators (`\r`, `\u2028`, `\u2029`, `\x85`, `\x0b`, `\x0c`, `\x1c`) in single-line logs, journals, or frontmatter.
- **Read-only query & downstream scanner collisions:** Verify every helper call against strict allowlists (e.g., allowed git verbs/options) and verify newly emitted strings, logs, or docs will not trip downstream redaction, secret, local-path, placeholder, or all-caps prose linters.

## 4. Cross-Module & Generated-Artifact Couplings
- **Call-site & export completeness:** Search all callers of changed signatures, return shapes, or state keys; verify package/bootstrap export lists (`__all__`, `bootstrap.py`), CLI subparser tables, and contract baselines.
- **Source-of-truth vs generated outputs:** Check whether generated files/adapters were hand-edited instead of at their source (or left stale after a source edit), and verify coupled files (such as `.gitignore` ↔ audit/handover exclusions, templates ↔ schema validators, byte/preload ceilings).

## 5. Backward Compatibility & Legacy State
- **Pre-existing state & config files:** Trace what happens when new code reads existing state, config, ledger, or checkpoint files created before this change (missing optional keys, older schema versions, unbound legacy records).
- **Untouched modes & older readers:** Verify untouched execution modes (e.g., the default mode vs opt-in modes) still emit backward-compatible schemas and zero unintended side effects.

## 6. Diff Hygiene & Scope Discipline
- **Porcelain & whitespace audit:** Check `git status --porcelain=v1 -uall` and `git diff --check` for untracked scratch/debug files, `.pyc`/`__pycache__`, `.local` files, trailing whitespace, or conflict markers.
- **Staged vs unstaged split:** Flag partial staging (`MM`, `AM`, `M `) where the index and working tree diverge, or unintended edits to evidence baselines, lockfiles, or unrelated modules.
- **Tool-agnostic report hygiene:** Keep the copy-pastable report block free of IDE-specific tool names and `file://` URLs, using exact target-worktree-relative `path:line` references so any agent or CLI can act on it directly.
