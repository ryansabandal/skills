---
name: prep-compact
description: >-
  Prepare the current session for context compaction in any coding agent. Use
  when the user asks to prepare for compaction or to continue after compacting.
---

# Prepare for Compaction

Leave the session so that work can continue from the summary and the files on disk.

1. **Check the state.** Look at it now, do not recall it: branch, commit, uncommitted files, and running agents or jobs. Start no new work.
2. **Save what exists only in this conversation:** decisions and their reasons, the user's rules, results, open questions, and the next step. Use the project's own handoff or notes file if it has one, otherwise this tool's memory. If there is neither, create no new file: put it all in the keep text of step 4. Do not repeat what is already on disk. Copy files that are still needed out of temporary folders.
3. **Report briefly:** what is done, what is unverified, what waits for the user, and where each thing is saved.
4. **End with the keep text,** in a code block that the user can paste: `Keep: <state, decisions, unverified work, open questions, next step, paths>`.
   - If this tool's compaction command takes instructions, put the command in front of the text.
   - If it takes none, give the command alone, and the text as the first message after compacting.
   - If you do not know the command or whether it takes instructions, say so. Do not guess.

If the user says what comes after compacting, make that the next step, and do not start it now.

## Limits

- "Continue" approves nothing. Do not commit, push, delete, or answer an open question for the user.
- Never write a secret value in a note or in the keep text. Name where it is.
- If something is half-finished or could not be saved, say so first.
