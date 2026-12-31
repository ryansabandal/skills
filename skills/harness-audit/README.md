# harness-audit

Checks the setup of your coding agent for bloat, contradictions and faults. It changes nothing.

The setup, or agent harness, is everything that steers the agent: instruction files such as `AGENTS.md`, rules, skills, subagents, MCP servers, plugins, permissions and hooks. The skill is not related to the Harness CI/CD platform.

## When to use it

- Your instruction files have grown, and you want to know what to cut.
- You moved to a newer model or a new release of your agent, and old instructions may no longer help.
- A hook, permission or MCP server does not behave as you expect.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill harness-audit -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update harness-audit -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/harness-audit" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

Ask your agent to use the skill:

```text
Use the harness-audit skill
```

Many agents also have a shorter form, such as `/harness-audit` or `$harness-audit`.

Without anything else, it audits the agent that you run it in. If it cannot tell which agent that is, it audits all of them.

To narrow the audit, add one or more of these, in any order:

| Add | To audit only |
|---|---|
| `antigravity`, `claude`, `codex`, `cursor`, `gemini`, `copilot` or `opencode` | The setup of that agent. Use `all` for every agent |
| `workspace-only` | The agent's files in the current project |
| `global-only` | The agent's files in your home folder |
| `prompts-only` | Instructions, rules, skills, commands and subagents |
| `harness-only` | Settings, hooks, MCP servers, plugins and permissions |
| A path | Only that file or folder in the project. It must still belong to the agent that you audit. Add `workspace-only` to skip your home folder |

For example, to audit only the instructions in the current project:

```text
Use the harness-audit skill: workspace-only prompts-only
```

Your agent may also start the skill on its own when your request fits, for example: "audit my agent instructions and hooks".

## What it checks

1. Instructions that a current model no longer needs
2. Text and tools that load on every turn but are rarely used
3. Rules that conflict, repeat, or point to files that do not exist
4. Hooks that loop, run too often or fail without a message
5. Permissions, subagents and MCP servers that allow too much or clash
6. Written rules that a linter, a test or a hook could enforce instead

The [detailed checks](references/lenses.md) and the [list of files for each agent](references/tool-scopes.md) are in `references/`.

## What you get

A report in two parts:

- **A short summary** with a verdict (`Lean`, `Trim recommended`, `Fixes required` or `Not configured in scope`), the size of the instructions that always load, and links to the evidence.
- **A full report in one text block** that you can paste to the agent that will make the changes. Each finding has a severity (`Critical`, `High`, `Medium` or `Low`), the problem, the evidence and a fix. If a cut could change how the agent behaves, the report includes a plan to compare results before and after.

## Limits

- The skill tells the agent to change nothing. This is an instruction, not a technical block, so keep your agent's normal permission settings on.
- Unless you use `workspace-only`, it can also read the agent's settings in your home folder. The skill tells the agent never to print secret values.
- Some files are shared by several agents. When you audit one agent, a finding on a shared file names the other agents that it affects.

## Related

- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
- The name and the idea were inspired by the `harness-audit` command in Claude Code. This skill is independent work, and Anthropic does not endorse it.
