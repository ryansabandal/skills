# diff-review

Reviews your uncommitted changes against the surrounding code, the approved plan or ticket, and the project's rules. It changes nothing.

## When to use it

Use it before you commit. It covers unstaged changes, new files that Git does not track yet, and staged changes.

It is not for work that is already committed. If you name a branch that is not checked out in any worktree, the agent stops, tells you, and asks before it reviews committed history.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill diff-review -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update diff-review -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/diff-review" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

**Run it in a fresh session, not in the one where you made the changes.** An agent that wrote the code can carry the same assumptions into the review. A fresh session has only the changes, the code around them and the documents that you name.

Open the fresh session in the same folder or worktree, and name the plan or ticket, because it cannot see your earlier conversation. Your working session can stay open, but let it make no changes until the review is done. Then paste the full report into it.

Ask your agent to use the skill:

```text
Use the diff-review skill on my uncommitted changes
```

Many agents also have a shorter form, such as `/diff-review` or `$diff-review`.

If you name no place, it reviews the current workspace. You can also name a folder or a branch that is checked out in a worktree, and the plan or ticket to compare with:

```text
Use the diff-review skill on the branch feature/csv-export, against docs/tickets/csv-export.md
```

Your agent may also start the skill on its own when your request fits, for example: "check my uncommitted changes".

If the session made any of the changes, the skill tells the agent to say so, suggest a fresh session and stop. It reviews there only if you then ask it to.

## What it checks

The agent reads the changes and the code around them, then checks six areas:

1. The plan, the ticket and the project rules, including missing or weakened tests
2. Failures, retries and recovery
3. Security, and validators that the change would trip
4. Other code and generated files that depend on the change
5. Existing data, state and configuration that must keep working
6. Changes outside the task, and leftovers such as debug files

For changes that cover several files or a risky area, it also uses the [detailed checks](references/lenses.md).

## What you get

A report in two parts:

- **A short summary** with a verdict (`Ready`, `Ready after fixes` or `Blocked on decisions`), the most important problems, and links to the evidence.
- **A full report in one text block** that you can paste to the agent that will make the fixes. Each finding has a severity (`Critical`, `High`, `Medium` or `Low`), the problem, the evidence and a fix. Open decisions come with options and a recommendation.

To check the fixes, run the skill again and give it the earlier findings. The report then also says whether each one is closed, still open or has come back.

## Limits

- The skill tells the agent to change nothing. This is an instruction, not a technical block, so keep your agent's normal permission settings on.
- It does not run builds, linters or tests unless you ask, so `Ready` does not mean that the tests pass.

## Related

- [`plan-review`](https://github.com/ryansabandal/skills/blob/main/skills/plan-review/README.md) checks the plan before the code is written.
- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
