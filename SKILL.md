---
name: ask-user-question
description: >
  Make the agent ask the user to choose between options through its structured
  question tool (Claude Code's AskUserQuestion or an equivalent) instead of a
  text list, and define the numbered text format for when the tool cannot be
  used. Use whenever the agent is about to ask the user to decide, confirm, or
  pick between options, in any project.
---

# ask-user-question: Use the Structured Question Tool for User Decisions

This skill standardizes how the agent asks the user to choose. It applies to all agents.

The "structured question tool" is the agent's built-in tool that lets the user pick an answer: Claude Code's `AskUserQuestion`, and the equivalent tool in other agents.

Below, it is called AskUserQuestion.

## Rules

When asking the user to make a choice, call AskUserQuestion, even when a rule requires numbered options. Number the labels. Give each option an action and its consequence. Put the consequence in the tool's description field; when the tool has none, append it to the option text. Put background in the reply body.

Ask one question per reply by default; when a rule limits the number of questions, follow that rule. Ask a question with fixed options on its own.

Put the recommended option first and mark it `(Recommended)`. When a rule fixes the options, keep their meaning, numbering, and order: do not renumber gaps or move the recommended option, even if the tool says to list it first.

Write option text, including rule-fixed options, and the recommended tag in the language the user is currently using (for example `（推荐）` in Chinese), unless a rule sets the output language.

Use a numbered text list only when:

- The current agent or session has no AskUserQuestion tool, the call fails, or the tool does not support the answer type the question needs, for example a multi-select question on a single-choice tool.
- The number of options or questions exceeds the AskUserQuestion limit and cannot reasonably be split (never split or merge fixed options).
- The user cannot pick a tool answer on the spot: a headless session, a subagent, or a background session where the user can only reply by message. This does not apply when the user can answer directly in the session window.

## Numbering Questions and Options

In a reply that asks a question, by tool or text, only the questions and options carry numbers, and each answer number is unique within the reply.

- One question: number the options `1.`, `2.`. Several questions, only when the rules allow: number the questions `1.`, `2.` and their options `1a.`, `1b.`, `2a.`.
- Other lists in the reply (items, findings, steps) use bullets, or capital-letter labels when they must be referenced. Nested items extend the parent's label: `A1`, then `A1a`.
- When another list (items, findings, steps) must keep its numbers, for example because a rule requires them, show it in a reply without a question and ask in a later reply.
- Options that refer to items name the label and a short title: `1. Fix A1 (login timeout) (Recommended)`. For a numbered list in an earlier reply, add the title next to the item number: `1. Fix item 2 (login timeout)`.

## Text Lists

- State the reason for using text in one sentence before the question.
- A multi-select question has `[ ]` after each option's number, and the user replies with the numbers they pick, such as `1` or `1, 3`. A question without `[ ]` is single-choice.
- When fixed options skip numbers, put the list in a code block. Markdown renumbers ordered lists, so `1.`, `3.` would display as `1.`, `2.`.

## Examples

Copy the structure and replace the content.

AskUserQuestion, with items in the reply body. The call shows only the question and option text; fill the other fields the tool requires:

```
Found these issues:
A. Login
  A1. Login times out after 30 seconds.
  A2. The error message is blank.
B. Logs are not rotated.
```

```
question: Which issues should I fix?
options:
  - label: 1. Fix all three (Recommended)
    description: A1 (login timeout), A2 (blank error message), and B (log rotation) go in one commit.
  - label: 2. Fix A (login) only
    description: B (log rotation) stays as it is.
```

Text list, one multi-select question:

```
You can only reply by message in this session, so I am asking in text.

Found these issues:
A. Login
  A1. Login times out after 30 seconds.
  A2. The error message is blank.
B. Logs are not rotated.

Which fixes should go in this release?
1. [ ] Fix A1 (login timeout) (Recommended) — Users on slow networks can log in.
2. [ ] Fix A2 (blank error message) — Failed logins show the reason.
3. [ ] Fix B (log rotation) — Disk usage stops growing.
```

Text list, several questions, after the same reason and items:

```
1. How should I fix A1 (login timeout)?
  1a. Raise the timeout to 120 seconds (Recommended) — Slow networks can finish logging in.
  1b. Retry once — Login takes longer when the first attempt fails.
2. How should the fixes be committed?
  2a. One commit (Recommended) — All fixes ship together.
  2b. One commit per item — Each fix can be reverted alone.
```
