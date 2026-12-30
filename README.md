# skills
Repository of reusable skills for daily coding

| Skill | What it does |
|---|---|
| [`blueprint`](skills/blueprint/SKILL.md) | Turns a rough idea into a ticket that anyone can build from |
| [`plan-review`](skills/plan-review/SKILL.md) | Checks an implementation plan against the code before any code is written |
| [`diff-review`](skills/diff-review/SKILL.md) | Reviews uncommitted changes against the code, the plan and the project's rules |
| [`harness-audit`](skills/harness-audit/SKILL.md) | Audits prompts, rules, skills, subagents, MCP servers, and hooks for bloat, drift, and bugs (supports single-tool scoping) |
| [`document`](skills/document/SKILL.md) | Writes a clear, complete document with you, from what you ask for |
| [`prep-compact`](skills/prep-compact/SKILL.md) | Saves the state of a session before compaction, so that work can continue after it |

To install a skill for Claude Code, run this in the folder of this repository, with the name of the skill:

```bash
ln -s "$PWD/skills/document" ~/.claude/skills/document
```
