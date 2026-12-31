# skills

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="skills: reusable skills for coding agents showing the delivery workflow (/blueprint, /plan-review, /diff-review, /document) and session and setup guardrails (/prep-compact, /harness-audit)" src="assets/banner-light.png">
</picture>

Reusable skills for daily work with a coding agent, such as Claude Code, Codex, Cursor or Google Antigravity.

A skill is a folder of instructions that your agent loads when it needs them. You install it once. Then you start it with a short command, and do not have to explain the same way of working again in every session.

**New here?** [Install the skills](#install), then [try your first one](#try-your-first-skill).

## The skills

| Skill | Use it when | What you get |
|---|---|---|
| [`blueprint`](skills/blueprint/README.md) | You have a rough idea | A ticket that anyone can build from |
| [`plan-review`](skills/plan-review/README.md) | A plan is written, but no code yet | A report of what would go wrong, checked against your code |
| [`diff-review`](skills/diff-review/README.md) | You have changes that are not committed yet | A review against the code, the plan and the project's rules |
| [`document`](skills/document/README.md) | Someone else must be able to use what you know | A document, written together with you |
| [`harness-audit`](skills/harness-audit/README.md) | Your agent's setup has grown or misbehaves | A report on its prompts, rules, skills, subagents, MCP servers and hooks |
| [`prep-compact`](skills/prep-compact/README.md) | A long session is about to be compacted (replaced with a summary) | Saved notes, and a text to paste so that work can continue |

Each name links to a page with examples, details and limits.

## Install

You need a coding agent that supports skills, and Node.js 22.20 or later. To check your version, run `node --version`. If you do not have Node.js, [install from a clone](#install-from-a-clone).

1. Run this command in a terminal:

   ```bash
   npx skills add ryansabandal/skills -g
   ```

2. Select the skills that you want. Press Space to select and Enter to confirm.
3. Check the agents after "Selected:". If yours is missing, type its name to find it, and press Space to add it. For Google Antigravity, select `Antigravity`: its folder works in the app, the CLI and the IDE. Press Enter to confirm.
4. Confirm the installation. The tool shows where it installed each skill.
5. If the tool offers to install `find-skills`, you can say no. It is not part of this repository.
6. Start a new session in your agent, so that it finds the skills.

`-g` installs for all your projects. Leave it out to install only in the current one.

To install one skill, add its name:

```bash
npx skills add ryansabandal/skills --skill blueprint -g
```

The installer is the open-source [`skills` tool](https://github.com/vercel-labs/skills). It sends anonymous usage data, unless you set `DISABLE_TELEMETRY=1`.

A skill steers an agent that can read and change your files. Read its `SKILL.md` before you use it, and keep your agent's normal permission settings on.

## Try your first skill

Start with `blueprint`. It works in any project, needs no preparation and tells the agent to change no code.

1. Open your agent in one of your projects.
2. Type the command, then your idea in a sentence or two. In Claude Code or Antigravity:

   ```text
   /blueprint Let users export their order history as a CSV file
   ```

   In Codex, type `$blueprint` instead. For another agent, look up how it starts a skill.

3. Answer the questions, at most four. Each comes with a suggested answer, and you can skip any of them.
4. Read the ticket, and ask for changes until you accept it.

You now have a Markdown ticket that says exactly when the work is done.

### How to start the others

- **`blueprint` and `document`** are set to start only with their command.
- **The other four** also start when you ask in ordinary words, for example: "Use the diff-review skill on my uncommitted changes".

## Use them together

Each skill works on its own. For a larger change, you can use them in this order:

1. **`blueprint`** turns the idea into a ticket.
2. Your agent writes a plan from the ticket. Save the plan to a file.
3. **`plan-review`** checks the plan. Run it in a fresh session.
4. Your agent builds it.
5. **`diff-review`** checks the changes before you commit. Run it in a fresh session.
6. **`document`** writes the guide or runbook for the people who will use it.

The two reviews need a fresh session because an agent that wrote the work can carry the same assumptions into the review. Name the plan or ticket when you start, because the new session cannot see your earlier conversation.

Use `prep-compact` whenever a session gets long, and `harness-audit` when you change your agent's setup or move to a newer model.

### Try the idea first

If you are not sure that the idea is worth building, ask your agent for a throwaway prototype after step 1. This needs no skill. In a test with Claude Code on four tickets, this plain request passed the same checks as a skill written for the job:

```text
Build only the happy path of <ticket file> as a throwaway prototype in a separate git worktree. Change nothing in this folder.
```

A git worktree is a second folder with its own copy of the project's files, so your own folder stays as it is. The prototype shows only the normal case. It proves nothing about bad input or about the risks that the ticket names, so try it, decide, and never merge it. Then delete it, in the same session or in a new one:

```text
Delete the throwaway prototype for <ticket file> and everything it created.
```

## Use them in your own way

The examples here are a start, not a limit. If what a skill does fits your task, try it, also outside of code. Some ideas, each tried on a small test project:

| Skill | Another way to use it |
|---|---|
| `blueprint` | Describe a change to a team process, with clear conditions for when it is done |
| `plan-review` | Check a migration or rollback plan against the scripts and configuration in your repository |
| `diff-review` | Check edits to documentation or infrastructure code before you commit them |
| `document` | Write an onboarding guide, a handover or a record of a decision |
| `harness-audit` | Check a skill that you wrote before you share it. Put it in your agent's skills folder in the project, and name that folder when you start |
| `prep-compact` | Save where you are before you stop for the day. The next day, paste the text it gave you into a new session |

Found a good one? [Open an issue](https://github.com/ryansabandal/skills/issues) and tell us, so that others can use it too.

## Update or remove

| To | Run |
|---|---|
| See what is installed | `npx skills list -g` |
| Get the latest versions of the skills from this repository | `npx skills update --source ryansabandal/skills -g` |
| Remove a skill | `npx skills remove blueprint -g` |

For skills that you installed in one project only, run the command in that project. Leave out `-g` to list or remove, and use `-p` in place of `-g` to update.

## Install from a clone

Use this if you want to edit the skills, or do not have Node.js. Run the commands in a Linux or macOS shell.

1. Clone the repository and open its folder:

   ```bash
   git clone https://github.com/ryansabandal/skills.git
   cd skills
   ```

2. Link the skill that you want. For Claude Code:

   ```bash
   mkdir -p ~/.claude/skills
   ln -s "$PWD/skills/blueprint" ~/.claude/skills/
   ```

   For [Antigravity](https://antigravity.google/docs/skills), use `~/.gemini/config/skills` in both commands.

   [Many other agents](https://agentskills.io/client-implementation/adding-skills-support) load skills from `~/.agents/skills`. For those, use that folder in both commands. Your agent's documentation says which folder it uses.

3. Start a new session in your agent.

Keep the cloned folder, because the installed skill is a link to it. To update, run `git pull` in it.

## If something does not work

| Problem | What to do |
|---|---|
| The agent does not know the skill | Start a new session. Then run `npx skills list -g` (without `-g` if you installed in one project only) and check that your agent is listed for the skill. If it is not, install again and select it. For a clone, check that the link is in your agent's skills folder |
| `blueprint` or `document` does not start | Use the command, not a request in ordinary words |
| A review stops and suggests a fresh session | This is intended: the session helped to make the work. Open a new session, or tell the agent to review there anyway |
| `ln` says `File exists` | Something is already installed under that name. Remove it first if you want to replace it |

The skills are written for any coding agent, but have not been tested with all of them. If one does not work with yours, please [open an issue](https://github.com/ryansabandal/skills/issues) and name the agent.

## Contribute

We are open to collaborators, and you do not have to write code to help.

- **Report a problem or share an idea:** [open an issue](https://github.com/ryansabandal/skills/issues). For a problem, say which skill and agent you used, what you typed, and what happened.
- **Improve a skill:** fork the repository, [link your clone](#install-from-a-clone), try your change on a real task, and open a pull request that says what got better.
- **Add a skill or join as a collaborator:** open an issue first and say what you have in mind.

Each skill has its own folder in `skills/`, with a `SKILL.md` for the agent and a `README.md` for people. The [Agent Skills specification](https://agentskills.io/specification) describes the format.

## Give it a star

If one of these skills helped you, please [star the repository](https://github.com/ryansabandal/skills). It helps other people find it.

## License

[MIT](LICENSE). You can use, change and share the skills, as long as you keep the copyright and license notice.
