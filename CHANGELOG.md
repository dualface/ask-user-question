# Changelog

## 2026-11-23

### Added

- In a reply that asks a question, only the questions and options carry numbers. Other lists use bullets or letter labels (`A`, nested `A1`, `A1a`). Options name the items they refer to, and add the title when an item must keep its number.
- An "Examples" section with copyable formats for AskUserQuestion, a multi-select text list, and a several-question text list.

### Changed

- Replaced the abstract numbering templates with the examples.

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
