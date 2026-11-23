# ask-user-question：请用户决定时用结构化提问工具

[English](README.md) | 简体中文

Agent 需要用户做决定时，会调用自带的结构化提问工具，让用户点选答案。

但如果结构化提问工具不可用时，Agent 常常把选项混在正文里。用户要读完整段才能回答，回答还可能对不上选项。

本 skill 让每次提问都有明确的选项、推荐项和后果。

> 💡 本 skill 仅规范 Agent 向用户提问的方式，不影响项目代码、注释、Commit 信息及生成的文件内容。

---

## 为什么需要 ask-user-question？

**常见 AI 提问（选项混在正文里）：**

> 「改动已经完成了。日志清理这部分不在原范围内，你看是撤回还是保留？如果保留的话也可以单独提交，或者我再看看别的办法。」

**支持结构化提问工具时（用户点选）：**

| 选项              | 说明                         |
| ----------------- | ---------------------------- |
| `1. 撤回（推荐）` | 本次提交只含登录修复。       |
| `2. 保留`         | 日志清理和登录修复一起提交。 |

**工具不可用时（文字编号，用户回 `1`）：**

```
提问工具不可用，改用文字提问。

是否保留日志清理的改动：
1. 撤回（推荐）— 本次提交只含登录修复。
2. 保留 — 日志清理和登录修复一起提交。
```

---

## 核心特性

- **工具优先**：默认使用结构化提问工具，不在正文列文字选项。
- **选项可决策**：标签带编号，推荐项放第一，后果写在说明字段，工具没有说明字段时附在选项文字后。规则固定选项时，含义、编号和顺序不变。
- **一次一问**：默认一条回复只问一个问题，规则限制问题数时从其规定。
- **例外明确**：只有超过工具上限且无法拆分、没有工具、调用失败或工具不支持题目要求的作答方式（如题目允许多选，而工具只支持单选）、用户无法当场点选时，才改用文字列表，并说明原因。
- **编号无歧义**：带提问的回复里只有问题和选项带编号，每个答案编号唯一：单个问题回 `1`，多个问题回 `1a`、`2b`。其他列表改用圆点或字母标记（`A`、`B`，嵌套项用 `A1`、`A2`），答案不会和事项混淆。

---

## 安装

### 推荐：使用 `skills` CLI 安装

[`skills`](https://github.com/vercel-labs/skills) 是 Vercel Labs 推出的 Agent Skill 管理工具，支持 Claude Code、Cursor、Codex 等主流环境。

全局安装（所有项目通用）：

```bash
npx skills add dualface/ask-user-question -g
```

安装到当前项目：

```bash
npx skills add dualface/ask-user-question
```

仅为指定 Agent 安装（例如 Claude Code）：

```bash
npx skills add dualface/ask-user-question -g -a claude-code
```

更新与卸载全局安装：

```bash
npx skills update ask-user-question -g
npx skills remove --global ask-user-question
```

### 手动安装

将本仓库克隆至 Agent 的 skills 目录下即可，目标目录命名为 `ask-user-question`：

**Claude Code（全局）：**

```bash
git clone https://github.com/dualface/ask-user-question.git ~/.claude/skills/ask-user-question
```

其他支持 `SKILL.md` 规范的 Agent，参考各自文档将文件放置在对应的 skills 路径下。

---

## 使用方式

安装后无需激活。Agent 准备请用户决定、确认或选择时，按 skill 描述自动加载本 skill。在 Claude Code 中也可以手动输入 `/ask-user-question`。

### 注意事项

- **运行机制**：本 skill 靠 Agent 遵守上下文中的指令生效，没有程序强制执行。
- **加载时机**：skill 按需加载，Agent 可能在没有加载时直接提问。
- **全局常驻**：如希望每次提问都遵守，可将「每个会话开始时读取 ask-user-question skill 并遵守」写入 Agent 的全局规则中（例如 Claude Code 的 `~/.claude/CLAUDE.md` 或 `~/.claude/rules/` 规则文件）。

---

## 核心文件

| 路径       | 说明                                                                         |
| ---------- | ---------------------------------------------------------------------------- |
| `SKILL.md` | skill 入口：提问规则、改用文字列表的条件、问题和选项的编号格式、可照搬的示例 |

---

## 许可证

基于 MIT 协议开源。详见 [LICENSE](LICENSE)。

---

## 作者的其他项目

欢迎体验作者 [dualface](https://dualface.dev/) 的其他项目：

- [Kander](https://github.com/dualface/kander)：规则驱动的多 Agent 看板调度，内置独立审核与交付门禁。
- [Ullage](https://github.com/dualface/ullage-cli)：本地守护进程 + CLI，查看 Claude、ChatGPT、Grok、Cursor 等订阅的用量。
- [QuickTUI](https://quicktui.ai/)：手机上的完整终端，适用于任何编码 Agent。自托管直连，单台主机免费。
