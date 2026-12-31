# prep-compact

Saves the state of a session before compaction, so that work can continue after it.

Compaction replaces a long conversation with a summary, to free space for the agent. Details that exist only in the conversation can get lost.

## When to use it

Use it just before you compact a session in which work is still open.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill prep-compact -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update prep-compact -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/prep-compact" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

Ask your agent to use the skill:

```text
Use the prep-compact skill
```

Many agents also have a shorter form, such as `/prep-compact` or `$prep-compact`.

If you know what comes after compacting, say so. The agent notes it as the next step and does not start it yet:

```text
Use the prep-compact skill: next we write the tests for the CSV export
```

Your agent may also start the skill on its own when your request fits, for example: "prepare for compaction".

## What happens

1. The agent checks the current branch, commit, uncommitted files and running jobs. It starts no new work.
2. It saves what exists only in the conversation: decisions and reasons, your rules, results, open questions and the next step. These go into your project's handoff or notes file, or else into the agent's own memory. If there is neither, it creates no new file and puts them all in the keep text.
3. It reports what is done, what is unverified, what waits for you, and where each thing is saved.
4. It gives you the keep text: a block that starts with `Keep:` and that you paste when you compact.

## Continue after it

Paste the text that starts with `Keep:`. When depends on your agent:

- **If its compaction command takes instructions,** the agent puts the command in front of the text. Paste the whole block to compact.
- **If the command takes none,** compact first. Then paste the text as your first message.
- **If the agent does not know,** it says so. Look up the command in your agent's documentation.

## Limits

- The skill does not compact the session. You do that yourself.
- The skill tells the agent not to commit, push or delete anything, and not to answer open questions for you.
- The skill tells the agent not to write secret values into notes or the keep text, only where they are.
- These are instructions, not technical blocks, so keep your agent's normal permission settings on.

## Related

- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
