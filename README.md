# Claude Issues

給 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 使用的 Markdown 工單管理系統，靈感來自 GitLab Issues。

把任何文字 — 用戶回饋、Slack 訊息、自己的想法 — 貼給 Claude Code，它會自動整理成結構化的 Issue。之後隨時可以按照 Issue 直接開發。

## 為什麼需要這個

- **跨 Session 持久化**：Issue 不會隨 Claude Code 對話結束而消失
- **非結構化輸入 → 結構化輸出**：貼原始文字，自動產出有標題、描述、子任務的工單
- **Agent 可讀的待辦清單**：Issue 就是開發規格書 — 說「開工」Claude Code 就按照 Issue 開發
- **純 Markdown**：任何工具、任何編輯器、任何 AI 都能讀

## 運作流程

```
原始文字（回饋、想法、bug 回報）
    ↓  貼進 Claude Code，說「收件」
結構化 Issue（.md 檔案）
    ↓  說「開工 #002」
Claude Code 讀取 Issue → 逐項開發 → 勾選完成
```

## 安裝

### 1. Clone 這個 repo

```bash
git clone https://github.com/chengwesley/claude-issues ~/.claude/issues
```

### 2. 安裝 Skill

把 `skill/` 資料夾的內容複製到 Claude Code 的 skills 目錄：

```bash
cp -r ~/.claude/issues/skill ~/.claude/skills/issue-tracker
```

### 3. 開始使用

| 指令 | 說明 |
|------|------|
| **收件** / intake | 貼入任何文字 → 自動建立結構化 Issue |
| **開工單** / new-issue | 手動填寫建立 Issue |
| **看工單** / list-issues | 列出進行中的工單 |
| **看工單 #001** / show-issue | 查看特定 Issue 的詳情與進度 |
| **更新工單 #001** / update-issue | 更新狀態、勾選子任務、加備註 |
| **結案 #001** / close-issue | 結案並記錄摘要 |
| **開工** / dev-issue | 選一張 Issue 開始開發 |

## Issue 格式

每張 Issue 是一個帶 YAML frontmatter 的 Markdown 檔案：

```markdown
---
id: "002"
title: 匯出候選人 CSV 功能
status: open            # open | in-progress | closed
labels: [feature]       # feature, bug, enhancement, refactor, docs, chore
project: teamdoor-cli
source: user-feedback   # user-feedback, bug-report, self, external
created: 2026-07-13
updated: 2026-07-13
closed: ""
---

## 描述

要做什麼、為什麼要做。

## 原始需求

> 使用者貼入的原文，原封不動保留。

## Tasks

- [ ] 步驟一
- [ ] 步驟二
- [ ] 步驟三

## Notes

### 2026-07-13 — 收件
從用戶回饋自動建立。
```

## 目錄結構

```
claude-issues/
├── README.md          ← 你正在看的這個檔案
├── ISSUES.md          ← 主索引表（進行中 + 已結案）
├── issues/            ← 個別 Issue 檔案
└── skill/             ← Claude Code Skill 定義
    ├── SKILL.md
    └── references/
        └── issue-template.md
```

## Fork 使用方式

1. Fork 這個 repo
2. Clone 到 `~/.claude/issues/`
3. 把 `skill/` 複製到 `~/.claude/skills/issue-tracker/`
4. 開始貼需求

## 授權

MIT
