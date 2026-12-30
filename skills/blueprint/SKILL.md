---
name: blueprint
description: Turn a rough idea into a ticket that anyone can build from, with conditions that a test can prove wrong. Changes no code.
argument-hint: <what you want, in a sentence or two>
disable-model-invocation: true
---

# Blueprint

Request: $ARGUMENTS

**Goal:** a ticket that a developer or a coding agent can build without asking the user anything, and that says exactly when the work is done. Change no code.

**Read first.** Look at the code, the documents and earlier tickets that the request touches. Ask the user only what these cannot tell: what they want, why, and which of the real alternatives they prefer.

**Draft early.** Ask at most one round of questions before the first draft. Put all questions of a round in one message, at most four, the most important first, and suggest an answer to each. If the user skips one, use your suggestion and mark it as an assumption.

**Write the ticket in Markdown:**

```markdown
# <What the user gets, in one line>

**Why:** <the reason, in the user's own words where possible>

## Done when
1. Given <state>, when <action>, then <result that can be observed>

## Must not change
## Out of scope
## Risks
## Decisions
- <question>: <answer>, because <reason>
## Assumptions
```

Leave out a section that would be empty.

**Conditions**
- At most eight. If it needs more, split it into tickets that each give a result of their own, and show the split before you write them.
- Each one can fail. "Works well" and "is fast" cannot; a figure or a visible result can.
- For every value that is shown or stored, say exactly what it is: which one counts if there are several, in what order, and what appears if it is unknown.
- At least one covers bad input: missing, empty, damaged, duplicated, late or out of order.
- For a screen, name the sizes at which it must work.
- Say what must happen, not how to code it. If existing behaviour is the model, name the place.

**Risks.** Name it if the change touches sign-in or permissions, personal data, money, a migration, deletion, or data that leaves the system. Then add a condition that says what must never happen.

**Before you show it,** read each condition as a developer who wants to do the least work. If a wrong build could still pass, make the condition sharper.

**Save** it where the project keeps its tickets, or in `docs/tickets/`. Create an issue in a tracker only if the user asks.

**Done** when the user accepts the ticket. Tell them the goal, the conditions, the risks and the assumptions.
