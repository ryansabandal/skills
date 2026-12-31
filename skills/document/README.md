# document

Writes a document together with you. The agent drafts early, then asks only for what is missing.

## When to use it

Use it for a document that someone else must be able to use without asking you anything, such as a runbook, a setup guide or a README.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill document -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update document -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/document" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

Type your agent's command for the skill, then your request. The form depends on the agent, and is often `/document` or `$document`:

```text
/document how to roll back a release, for a developer on call for the first time
```

Use the command, not a request in ordinary words. The skill is set to start only when you start it yourself. Without the command, an agent that follows this setting does not use the skill, and may write the document without these steps. This setting, `disable-model-invocation`, is not part of the [open skill format](https://agentskills.io/specification), so other agents may ignore it and start the skill on their own.

## What happens

1. The agent reads the code, tickets, notes and existing documents that your request touches, and the official documentation of the tools.
2. It asks at most one round of questions, then shows you a draft. Each gap is in [brackets].
3. It closes the gaps with you in rounds of at most four questions. It suggests answers where it can, so that you can just confirm them. If you skip a question, the gap stays in brackets and it does not ask again.

The work is finished when the reader could do the job with the document alone, or when you say it is enough.

## What you get

- A Markdown file where your project keeps its documents, or in `docs/`. If a document on the subject exists, the agent updates it.
- A list of what is still open. The skill tells the agent not to fill a gap with a guess, and to mark what nobody has confirmed or tested.

The agent publishes to Confluence only if you ask. It first shows you the space, the parent page and the title, and waits for your yes.

## Limits

- One document does one job for one reader. If yours starts to do two, the agent suggests a split.
- The skill includes no connection to Confluence. To publish there, your agent needs its own access.
- The skill tells the agent to leave out passwords, keys and personal data, and to wait for your yes before it publishes. These are instructions, not technical blocks, so keep your agent's normal permission settings on.

## Related

- [`blueprint`](https://github.com/ryansabandal/skills/blob/main/skills/blueprint/README.md) writes a ticket for work that is still to be built.
- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
