# Changelog

## 2026-12-07

### Removed

- Removed the text-list fallback exception for when options or questions exceed the tool's limit.

## 2026-11-23

### Added

- In a reply that asks a question, by tool or text, only questions and options carry numbers, and each answer number is unique. Other lists use bullets or letter labels (`A`, nested `A1`, `A1a`). When another list must keep its numbers, it is shown in a reply without a question. Options name the items they refer to.

### Changed

- Replaced the numbering templates with examples for a multi-select text question and grouped text questions.
- Condensed `SKILL.md`: rules as bullets, the text-list rules merged into the numbering section.
- README: the structured question tool is the default, not used in every case.
- Fall back to a text list when the tool does not support the answer type the question needs, for example a multi-select question on a single-choice tool.
- A multi-select answer may pick one option. Fixed options that skip numbers go in a code block, so Markdown does not renumber them.
- README: `/ask-user-question` is the manual command in Claude Code.
- When the tool has no description field, the consequence goes after the option text.

## 2026-11-01

### Added

- Rewrote the global rule `ask-user-question.md` as a standalone skill.
- Made the structured question tool the default, with defined exceptions for numbered text lists.
- Defined single-level and two-level numbering for text lists.

### Changed

- Ask one question per reply by default, and follow any rule that limits the number of questions.
- When a rule fixes the option order, the recommended option stays in place and only gets the recommended tag, even if the tool says to list it first.
- When a rule fixes the options, keep their meaning, numbering, and order, do not renumber gaps, and write the wording in the output language instead of copying it verbatim.
- Trimmed `SKILL.md`: removed the clauses on label length, tool limit values, Other, and keeping confirmation text, which the tools or the original rules already cover.
- Translated `SKILL.md` to English. Option text and the recommended tag use the user's current language, unless a rule sets the output language.
- Multi-select questions in text lists carry `[ ]` after each option's number. Unmarked questions are single-choice.
- Split the README into English `README.md` and Chinese `README_CN.md`.
- Translated `CHANGELOG.md` to English.
