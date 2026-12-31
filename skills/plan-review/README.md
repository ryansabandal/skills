# plan-review

Checks an implementation plan, a task prompt or a handoff brief against your actual code before anyone writes code. It changes nothing.

## When to use it

Use it when a plan is written and you want to know what would go wrong if someone followed it as it is. For example, the plan may name a file that does not exist, miss a caller, or contradict a project rule.

## Install

With Node.js 22.20 or later, run:

```bash
npx skills add ryansabandal/skills --skill plan-review -g
```

The [`skills` tool](https://github.com/vercel-labs/skills) asks which agents to install for. If yours is not named after "Selected:", type its name to find it, and press Space to add it. `-g` installs for all your projects. Leave it out to install only in the current one.

It installs the version that is on GitHub. To get a newer one later, run `npx skills update plan-review -g`, with `-p` in place of `-g` if you installed in one project only. The tool sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

The skill is written for any coding agent, but it has not been tested with all of them.

### Install from a clone

Use this if you want to edit the skill, or do not have Node.js. Clone this repository. Then run these commands in its root folder, in a Linux or macOS shell:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/plan-review" ~/.agents/skills/
```

[Many agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. Claude Code uses `~/.claude/skills`. If your agent uses another folder than `~/.agents/skills`, put that folder in both commands. Your agent's documentation says which one it uses.

Keep the cloned folder, because the installed skill is a link to it. If `ln` says `File exists`, something is already installed under that name. Remove it first if you want to replace it.

## Start it

**Run it in a fresh session, not in the one where you wrote the plan.** An agent that helped to write a plan can carry the same assumptions into the review. A fresh session has only the plan, its sources and the code.

The fresh session cannot see your earlier conversation, so save the plan to a file or paste it. When the review is done, paste the full report into the session where you are working.

Ask your agent to use the skill:

```text
Use the plan-review skill on docs/plans/csv-export.md
```

Many agents also have a shorter form, such as `/plan-review` or `$plan-review`.

If a ticket or bug report is behind the plan, name it too.

Your agent may also start the skill on its own when your request fits, for example: "review this plan before I build it".

If the session helped to write the plan, the skill tells the agent to say so, suggest a fresh session and stop. It reviews there only if you then ask it to.

## What it checks

The agent looks up the files, symbols, branches and other claims in the plan, then checks six areas:

1. Order of the steps, and rules that contradict each other
2. Validators, parsers and regular expressions that the plan would trip
3. Other code that depends on what the plan changes
4. Whether the plan matches the ticket or bug report behind it
5. Existing data, state and configuration that must keep working
6. Project rules, and wasted work

For a plan that covers several files or a risky area, it also uses the [detailed checks](references/lenses.md).

## What you get

A report in two parts:

- **A short summary** with a verdict (`Ready`, `Ready after fixes` or `Blocked on decisions`), the biggest problems, and links to the evidence.
- **A full report in one text block** that you can paste to the agent that wrote the plan or will build from it. Each finding has a severity (`Critical`, `High`, `Medium` or `Low`), the problem, the evidence and a fix. Open decisions come with options and a recommendation.

To get a corrected plan in place of the full report, ask for a rewrite.

## Limits

- The skill tells the agent to change nothing. This is an instruction, not a technical block, so keep your agent's normal permission settings on.
- It does not run builds or full test suites. The report lists what it could not verify.

## Related

- [`diff-review`](https://github.com/ryansabandal/skills/blob/main/skills/diff-review/README.md) reviews the changes after the code is written.
- [`SKILL.md`](SKILL.md) holds the full instructions that the agent follows.
