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

When the agent asks the user to choose, it uses its structured question tool: Claude Code's `AskUserQuestion` or the equivalent in other agents, called AskUserQuestion below.

## Rules

- Call AskUserQuestion, even when a rule requires numbered options. Put background in the reply body.
- Give each option a number, an action, and its consequence. The consequence goes in the description field, or after the option text when the tool has none.
- Ask one question per reply by default; when a rule limits the number of questions, follow that rule. Ask a question with fixed options on its own.
- Put the recommended option first and mark it `(Recommended)`. Fixed options keep their meaning, numbering, and order: do not fill gaps or move the recommended option, even if the tool says to list it first.
- Write all option text, fixed options included, and the recommended tag in the user's current language (`（推荐）` in Chinese), unless a rule sets the output language.

Fall back to a numbered text list, and state the reason in one sentence before the question, only when:

- There is no AskUserQuestion, the call fails, or the tool does not support the answer type, such as multi-select.
- The options or questions exceed the tool's limit and cannot reasonably be split. Never split or merge fixed options.
- The user cannot pick on the spot: a headless session, a subagent, or a background session where the user can only reply by message.

## Numbering

In a reply that asks a question, only questions and options carry numbers, and each answer number is unique.

- One question: options `1.`, `2.`. Several questions, only when a rule allows: questions `1.`, `2.`, options `1a.`, `1b.`, `2a.`.
- Other lists (items, findings, steps) use bullets, or capital-letter labels when referenced: `A`, nested `A1`, `A1a`. If such a list must keep its numbers, show it in a reply without a question and ask later.
- Options name the items they refer to by label and short title: `Fix A1 (login timeout)`. For a numbered list in an earlier reply, use its number and title: `Fix item 2 (login timeout)`.
- In a text list, a multi-select question has `[ ]` after each option number, and the user replies with the numbers they pick, such as `1` or `1, 3`. A question without `[ ]` is single-choice. Fixed options that skip numbers go in a code block, because Markdown renumbers ordered lists.

## Examples

Copy the structure and replace the content.

One multi-select question in a text list:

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

Several questions, after the same reason and items:

```
1. How should I fix A1 (login timeout)?
  1a. Raise the timeout to 120 seconds (Recommended) — Slow networks can finish logging in.
  1b. Retry once — Login takes longer when the first attempt fails.
2. How should the fixes be committed?
  2a. One commit (Recommended) — All fixes ship together.
  2b. One commit per item — Each fix can be reverted alone.
```

With AskUserQuestion, the same options become labels such as `1. Fix A1 (login timeout) (Recommended)`, with the consequence in the description field.
