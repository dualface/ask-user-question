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

When asking the user to make a choice, call AskUserQuestion, even when a rule requires numbered options. Number the labels. Give each option an action and its consequence (in the description field when using the tool). Put background in the reply body.

Ask one question per reply by default; when a rule limits the number of questions, follow that rule. Ask a question with fixed options on its own.

Put the recommended option first and mark it `(Recommended)`. When a rule fixes the options, keep their meaning, numbering, and order: do not renumber gaps or move the recommended option, even if the tool says to list it first.

Write option text, including rule-fixed options, and the recommended tag in the language the user is currently using (for example `（推荐）` in Chinese), unless a rule sets the output language.

Use a numbered text list only when:

- The current agent or session has no AskUserQuestion tool, or the call fails.
- The number of options or questions exceeds the AskUserQuestion limit and cannot reasonably be split (never split or merge fixed options).
- The user cannot pick a tool answer on the spot: a headless session, a subagent, or a background session where the user can only reply by message. This does not apply when the user can answer directly in the session window.

## Keep Numbers for Options

The user answers with option numbers, so in a reply that asks a question, a number means an option and nothing else. This applies both to AskUserQuestion and to text lists.

- Do not number any other list in that reply (items, findings, steps, files). Use bullets. When options or the user need to point at the items, label them with capital letters: `A.`, `B.`, `C.`.
- For nested items, extend the parent's label: `A1.`, `A2.` under `A`, then `A1a.`, `A1b.` under `A1`. An item label always starts with a capital letter; an answer number always starts with a digit.
- When an option refers to items, name each one by its label and a short title, for example `1. Fix A1 (login timeout) and B (Recommended)`.
- When the question refers to a numbered list in an earlier reply, add the item's title wherever an option uses its number, for example `1. Fix item 2 (login timeout) (Recommended)`.

  ```
  Found these issues:
  A. Login
    A1. Login times out after 30 seconds.
    A2. The error message is blank.
  B. Logs are not rotated.

  Which issues should I fix?
  1. Fix A1, A2, and B (Recommended) — All three fixes go in one commit.
  2. Fix A (login) only — B stays as it is.
  ```

## Text Numbering

When falling back to a text list, state the reason in one sentence before the question.

- When the reply has one question, use single-level numbering:

  ```
  Question
  1. Option (Recommended) — consequence
  2. Option — consequence
  ```

- When several questions must be asked together and the rules allow it, use two-level numbering:

  ```
  1. Question 1
    1a. Option a of question 1 (Recommended) — consequence
    1b. Option b of question 1 — consequence
  2. Question 2
    2a. Option a of question 2 — consequence
    2b. Option b of question 2 — consequence
  ```

- Each answer's number is unique within the reply.
- A question is single-choice unless its options carry `[ ]`. For a multi-select question, write `[ ]` after each option's number; the user replies with several numbers, such as `1, 3` or `1a, 1c`.
