# blueprint

Turns a rough idea into a ticket that a developer or a coding agent can build without asking you anything. It changes no code.

## When to use it

Use it before you plan or build, when you know what you want but not yet exactly when the work is done.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill blueprint -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update blueprint -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/blueprint" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

Type your agent's command for the skill, then your request. The form depends on the agent, and is often `/blueprint` or `$blueprint`:

```text
/blueprint Let users export their order history as a CSV file
```

Use the command, not a request in ordinary words. The skill is set to start only when you start it yourself. Without the command, an agent that follows this setting does not use the skill, and may start to change code instead of writing a ticket. This setting, `disable-model-invocation`, is not part of the [open skill format](https://agentskills.io/specification), so other agents may ignore it and start the skill on their own.

## What happens

1. The agent reads the code, documents and earlier tickets that your request touches.
2. It asks at most one round of up to four questions before the first draft, each with a suggested answer. If you skip a question, it uses its suggestion and marks it as an assumption.
3. It shows you the ticket. If the work needs more than eight conditions, it first shows you how it would split the work into several tickets.

The work is finished when you accept the ticket.

## What you get

A Markdown ticket with these sections. Empty ones are left out.

| Section | What it holds |
|---|---|
| Why | The reason for the work |
| Done when | At most eight conditions, written as "Given, when, then". Each one can fail a test, and at least one covers bad input |
| Must not change, Out of scope | The limits of the work |
| Risks | For example sign-in, personal data, money, a migration or deletion. Each risk adds a condition that says what must never happen |
| Decisions, Assumptions | What was decided and why, and what nobody has confirmed |

The agent saves the ticket where your project keeps its tickets, or in `docs/tickets/`. It creates an issue in a tracker only if you ask.

## Limits

- The skill tells the agent to change no code. This is an instruction, not a technical block, so keep your agent's normal permission settings on.
- The skill includes no connection to an issue tracker. To create an issue there, your agent needs its own access.

## Related

- [`plan-review`](https://github.com/ryansabandal/skills/blob/main/skills/plan-review/README.md) checks an implementation plan before any code is written.
- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
