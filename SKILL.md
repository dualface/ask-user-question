---
name: ask-user-question
description: >
  Make the agent ask the user to choose between options through its structured
  question tool (Claude Code's AskUserQuestion or an equivalent) instead of a
  text list, and define the numbered text format for when the tool cannot be
  used. Use whenever the agent is about to ask the user to decide, confirm, or
  pick between options, in any project. 让 Agent 请用户选择时使用结构化提问工具, 不在正文列
  文字选项; 工具不可用时按固定编号格式写. 在 Agent 准备请用户决定, 确认或选择时使用.
---

# ask-user-question：请用户决定时用结构化提问工具

本 skill 统一「请用户选择」的提问方式。适用于所有项目与所有 Agent。

「结构化提问工具」指 Agent 自带的、让用户点选答案的工具：Claude Code 的 `AskUserQuestion`，以及其他 Agent 中功能相同的工具。

## 硬性要求

- 用户能当场点选时，请用户在几个选项里做决定一律调用结构化提问工具，不在回复正文里列文字编号选项。
- 选项标签保留编号，例如 `1. 确认`、`2. 终止`。推荐项放第一，标签末尾标「（推荐）」。项目规则或 skill 要求编号选项时，这样即已满足，不构成改用文字列表的理由。
- 标签保持简短（`AskUserQuestion` 为 1–5 个词）。较长的说明和选项的后果写在选项的说明字段里（`AskUserQuestion` 为 `description`）。
- 问题前需要的背景（dry-run 结果、核对结果等）照常写在同一条回复的正文中。
- 工具自带自由输入入口时（`AskUserQuestion` 的 Other），不再单列「其他」选项。
- 项目或用户规定了输出语言时，问题、选项和推荐标记按规定的语言写。

## 例外：改用文字编号列表

只有以下情况改用文字编号列表：

- 选项数或问题数超过工具上限（`AskUserQuestion` 为每题 4 个选项，每次 4 个问题），且无法合理拆分。规则或流程固定了选项的编号与含义时，视为无法拆分，也不合并选项。
- 当前 Agent 或会话没有结构化提问工具，或调用失败。
- 用户无法当场点选工具答案：headless、子 Agent、用户只能经消息回复的后台会话。用户能直接在会话窗口里作答时不算。

改用文字列表时，在问题前用一句话说明原因。

## 确认文字需要留存时

规则要求把确认文字原样写入记录或消息时，照常调用结构化提问工具，另写一份文字版。这不改变上面的要求。

## 文字编号格式（硬性）

文字列表必须让每个答案在本轮回复里有唯一编号，用户只回 `1a` 或 `1a, 2b` 就能精确对应。问题用数字编号，选项用「问题号 + 小写字母」编号，缩进两格写在所属问题下：

```
1. 问题 1
  1a. 问题 1 的选项 a（推荐）— 后果
  1b. 问题 1 的选项 b — 后果
2. 问题 2
  2a. 问题 2 的选项 a — 后果
  2b. 问题 2 的选项 b — 后果
```

- 本轮回复只有一个问题时，只有一层，选项直接用 `1.` `2.` `3.` 编号，用户回 `1` 即可：

  ```
  问题
  1. 选项（推荐）— 后果
  2. 选项 — 后果
  ```

- 两层格式只在本轮回复有两个及以上问题时使用。同一条回复里编号不重复，不从 1 重新开始；回复中有多个提问块时，问题号接着往下编。
- 推荐项放在该问题的第一个选项，末尾标「（推荐）」。每个选项写一个动作和它的后果。
- 项目规则规定了确认文字（例如 `1. 确认`；`2. 终止`）时，选项文字照抄。该确认点单独提问时编号也照抄；与其他问题同时提问时，编号按两层格式改写，例如 `1a. 确认`、`1b. 终止`。
