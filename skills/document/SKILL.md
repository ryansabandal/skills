---
name: document
description: Write a clear, complete document with the user, from what they ask for. Drafts early, then asks only for what is missing.
argument-hint: <what to document, and for whom>
disable-model-invocation: true
---

# Document

Request: $ARGUMENTS

**Goal:** a document that its reader can use without asking the user anything.

**Read first.** Look at the code, tickets, notes and existing documents that the request touches, and at the official docs of the tools. Ask the user only what these cannot tell: why something is done this way, what goes wrong, the team's own rules. If the reader or the purpose is not clear, ask that first.

**Draft early.** Ask at most one round of questions before the first draft. Then show the draft, with each gap in [brackets].

**Close the gaps in rounds.**
- Put all questions of a round in one message, at most four, the most important first.
- Ask only about a gap that would stop or mislead the reader. Suggest an answer where you can, so that the user can just confirm it.
- If the user skips a question, keep the bracket and do not ask again.
- After each round, update the document and say in one or two lines what changed and what is still open.

**Keep it true.**
- Never fill a gap with a guess. Mark what nobody has confirmed or tested.
- If the user and the official docs disagree, say so and ask.
- Link to official docs instead of repeating them.
- Leave out passwords, keys and personal data.

**Keep it short.** One document does one job for one reader. If it starts to do two, suggest a split.

**Save** it as Markdown where the project keeps its documents, or in `docs/`. If a document on the subject exists, update it.

**Done** when the reader could finish the job with the document alone, or when the user says it is enough. List what is still open.

**Publish** to Confluence only if the user asks. Show the space, the parent page and the title, and wait for a yes. The Markdown file stays the source.
