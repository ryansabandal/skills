# skills
Repository of reusable skills for daily coding

| Skill | What it does |
|---|---|
| [`blueprint`](skills/blueprint/README.md) | Turns a rough idea into a ticket that anyone can build from |
| [`plan-review`](skills/plan-review/README.md) | Checks an implementation plan against the code before any code is written |
| [`diff-review`](skills/diff-review/README.md) | Reviews uncommitted changes against the code, the plan and the project's rules |
| [`harness-audit`](skills/harness-audit/README.md) | Audits prompts, rules, skills, subagents, MCP servers, and hooks for bloat, drift, and bugs (supports single-tool scoping) |
| [`document`](skills/document/README.md) | Writes a clear, complete document with you, from what you ask for |
| [`prep-compact`](skills/prep-compact/README.md) | Saves the state of a session before compaction, so that work can continue after it |

To install a skill, run this with the name of the skill. It needs Node.js 22.20 or later:

```bash
npx skills add ryansabandal/skills --skill document -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not under "Universal", select it in the list, for example Claude Code. `-g` installs for all your projects. Leave it out to install only in the current one.

The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

If you want to edit the skills, or do not have Node.js, clone this repository and link the skill instead. Run this in the cloned folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/document" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. If yours uses another folder, put that folder in both commands.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.
