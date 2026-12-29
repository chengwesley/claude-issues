---
name: issue-tracker
description: >
  仿 GitLab Issue 的工單管理系統。用 Markdown 檔案持久化，跨 session 可存取。
  支援從任何非結構化文字自動建立 Issue，也可按 Issue 直接開發。
  當使用者說「/issue-tracker」、「收件」、「開工單」、「new-issue」、「看工單」、「list-issues」、
  「更新工單」、「update-issue」、「結案」、「close-issue」、「看某張工單」、「show-issue」、
  「開工」、「dev-issue」、「做 #xxx」、「這個幫我建 issue」時，立即使用此 skill。
metadata:
  author: Wesley
  language: zh-TW
  category: workflow
  short-description: Markdown-based Issue Tracker，自動收件 + 按工單開發
---

# Issue Tracker

用 Markdown 檔案管理開發工單，仿 GitLab Issue 工作流。所有資料存放在 `~/.claude/issues/`，跨 session 持久化。

核心能力：
1. **收件（intake）**：使用者貼入任何文字，自動轉成結構化 Issue 直接存檔
2. **開工（dev-issue）**：讀取 Issue 作為開發指令，按 Tasks 逐項開發

## 儲存結構

```
~/.claude/issues/
├── ISSUES.md              ← 主索引表
└── issues/
    ├── issue-001-xxx.md   ← 個別 Issue
    └── ...
```

## 初始化檢查

**每次執行任何操作前，先檢查 `~/.claude/issues/` 是否存在。** 如果不存在，自動建立：

```bash
mkdir -p ~/.claude/issues/issues
```

然後建立空的 ISSUES.md：

```markdown
# Issue Tracker

> 最後更新：{today}

## 進行中

| ID | 標題 | 狀態 | Labels | 專案 | 建立日期 |
|----|------|------|--------|------|---------|

## 已結案

| ID | 標題 | Labels | 專案 | 結案日期 |
|----|------|--------|------|---------|
```

---

## 操作零：intake（收件）— 核心功能

**觸發**：使用者貼入一段文字後說「收件」、「開工單」、「這個幫我建 issue」，或直接貼入看起來像需求/反映/bug 回報的文字。

這是最常用的操作。使用者可能從 Slack、Email、用戶回饋、自己的筆記等任何來源貼入文字，Claude Code 自動解析並建立 Issue。

### 步驟

1. **接收原始文字**：使用者貼入的任何內容，不限格式、不限語言。

2. **自動解析**：從原始文字中提煉出以下結構：
   - **標題**：一句話概括這個需求/問題（中文）
   - **Labels**：自動判斷類型（見預設 Labels 表）
     - 提到「壞了」「不能用」「error」「crash」→ `bug`
     - 提到「希望有」「可不可以」「新增」「想要」→ `feature`
     - 提到「太慢」「改善」「優化」→ `enhancement`
     - 不確定時預設 `feature`
   - **描述**：用自己的話整理需求，寫清楚「要做什麼」和「為什麼」
   - **Tasks**：拆解成 3-7 個可執行的子任務（技術面的實作步驟）
   - **原始需求**：完整保留使用者貼入的原文

3. **自動偵測專案**：執行 `git rev-parse --show-toplevel 2>/dev/null`。如果不在 git repo 內，project 留空。

4. **判斷來源標記**（`source` 欄位）：
   - 內容提到「用戶」「客戶」「使用者反映」→ `user-feedback`
   - 內容像 bug 回報 → `bug-report`
   - 內容是自己的想法/規劃 → `self`
   - 不確定 → `external`

5. **取得下一個 ID**：Glob 掃描 `~/.claude/issues/issues/issue-*.md`，取最大 ID +1。從 001 開始，三位數零補齊。

6. **產生英文 slug**：從標題產生 kebab-case slug 用於檔名。

7. **建立 Issue 檔案**，格式：

```markdown
---
id: "{ID}"
title: {標題}
status: open
labels: [{labels}]
project: {project}
milestone: ""
source: {source}
created: {today}
updated: {today}
closed: ""
---

## 描述

{整理後的需求描述}

## 原始需求

> {使用者貼入的原文，每行加 > 前綴}

## Tasks

- [ ] {子任務一}
- [ ] {子任務二}
- [ ] ...

## Notes

### {today} — 收件
從{source}自動建立。
```

8. **更新 ISSUES.md** 索引表。

9. **輸出確認**（不需使用者事先確認，直接存完後報告）：
   ```
   ✓ Issue #{id} 已收件：{title}
     檔案：~/.claude/issues/issues/issue-{id}-{slug}.md
     狀態：🟢 open ｜ Labels：{labels} ｜ 來源：{source}
   ```

---

## 操作一：new-issue（開工單）

**觸發**：使用者說「開工單」、「new-issue」、「建立 issue」或提供明確的開發任務需求。

### 步驟

1. **自動偵測專案**：執行 `git rev-parse --show-toplevel 2>/dev/null` 取得 repo 根目錄，再用 `basename` 取 repo name。如果不在 git repo 內，project 留空。

2. **取得下一個 ID**：用 Glob 掃描 `~/.claude/issues/issues/issue-*.md`，取最大 ID 數字 +1。如果沒有任何 issue 檔案，從 001 開始。ID 格式為三位數零補齊（001, 002, ...）。

3. **收集資訊**：用 AskUserQuestion 一次收集：
   - **標題**（必填）
   - **描述**（必填，這張工單要做什麼、為什麼）
   - **Labels**（選填，預設選項：feature / bug / enhancement / refactor / docs / chore）
   - **子任務**（選填，使用者可列出要做的子項目）

   如果使用者在觸發時已提供足夠資訊（例如「開工單：實作登入功能，需要做 A、B、C」），不需要再問，直接使用。

4. **產生英文 slug**：從標題產生簡短的英文 kebab-case slug（例如「實作登入功能」→ `implement-login`），用於檔名。

5. **建立 Issue 檔案**：在 `~/.claude/issues/issues/` 建立 `issue-{id}-{slug}.md`，格式參考 `references/issue-template.md`。

6. **更新 ISSUES.md**：在「## 進行中」表格中新增一行。更新「最後更新」日期。

7. **輸出確認**：
   ```
   ✓ Issue #{id} 已建立：{title}
     檔案：~/.claude/issues/issues/issue-{id}-{slug}.md
     狀態：🟢 open ｜ Labels：{labels} ｜ 專案：{project}
   ```

---

## 操作二：list-issues（看工單）

**觸發**：使用者說「看工單」、「list-issues」、「有哪些工單」。

### 步驟

1. 讀取 `~/.claude/issues/ISSUES.md`。
2. **預設**顯示「進行中」區塊（open + in-progress）。
3. 如果使用者指定篩選條件，過濾：
   - `--status closed` 或「看已結案」→ 顯示已結案區塊
   - `--status all` 或「看全部」→ 兩個區塊都顯示
   - `--label bug` 或「看 bug 工單」→ 只顯示該 label
   - `--project xxx` 或「看 xxx 的工單」→ 只顯示該專案
4. 輸出過濾後的表格。如果沒有任何工單，說明「目前沒有工單」。

---

## 操作三：show-issue（看某張工單）

**觸發**：使用者說「看工單 #003」、「show-issue 3」、「003 的進度」。

### 步驟

1. **解析 ID**：接受 `#003`、`003`、`3` 等格式，統一轉為三位數零補齊。
2. **找檔案**：Glob 搜尋 `~/.claude/issues/issues/issue-{id}-*.md`。
3. **讀取並顯示**完整內容。
4. **計算 Task 完成率**：統計 `- [x]` 和 `- [ ]` 的數量，顯示進度（例如 `Tasks: 2/5 完成 (40%)`）。

---

## 操作四：update-issue（更新工單）

**觸發**：使用者說「更新工單 #001」、「update-issue 1」、「001 狀態改 in-progress」、「勾選 001 的第一個 task」。

### 支援的子操作

#### 4a. 改狀態
- `open` → `in-progress`：開始開發
- `in-progress` → `closed`：完成（建議改用 close-issue 操作）
- 任何狀態 → `open`：重新開啟

修改 frontmatter 的 `status` 欄位。更新 ISSUES.md 表格中的狀態 emoji：
- 🟢 open
- 🔵 in-progress
- ⚫ closed

#### 4b. 勾選 Task
把指定的 `- [ ]` 改為 `- [x]`。使用者可以用任務文字或序號指定。

#### 4c. 加 Note
在 `## Notes` 標題之後、第一個既有 `###` 之前，插入新的 Note 區塊：

```markdown
### {today} — {摘要標題}
{內容}

```

（最新的 Note 在最上方）

#### 4d. 改 labels / milestone
修改 frontmatter 對應欄位，同步更新 ISSUES.md。

### 每次更新都要做

1. 修改 frontmatter 的 `updated` 為今天日期
2. 同步 ISSUES.md 索引表中對應行的資訊
3. 輸出確認訊息：`✓ Issue #{id} 已更新：{做了什麼}`

---

## 操作五：close-issue（結案）

**觸發**：使用者說「結案 #001」、「close-issue 1」、「001 完成了」。

### 步驟

1. **讀取 Issue**：找到並讀取對應檔案。
2. **檢查 Tasks**：統計未完成的 `- [ ]`。如果有未完成項目，警告使用者：
   ```
   ⚠ Issue #001 還有 2/5 個 Task 未完成：
   - [ ] 子任務三
   - [ ] 子任務五
   確定要結案嗎？
   ```
   等使用者確認後才繼續。
3. **收集結案摘要**：詢問使用者結案摘要（一句話），或使用者可以說「直接結案」跳過。
4. **更新 Issue 檔案**：
   - `status` → `closed`
   - `closed` → 今天日期
   - `updated` → 今天日期
   - 在 Notes 最上方插入結案紀錄：
     ```markdown
     ### {today} — 結案
     {結案摘要}
     ```
5. **更新 ISSUES.md**：
   - 從「## 進行中」表格刪除該行
   - 在「## 已結案」表格新增一行
   - 更新「最後更新」日期
6. **輸出確認**：
   ```
   ✓ Issue #{id} 已結案：{title}
   💡 記得用 /handoff 記錄本次 session 進度
   ```

---

## 預設 Labels

| Label | 用途 | 顏色提示 |
|-------|------|---------|
| `feature` | 新功能 | 🟣 |
| `bug` | 修復 | 🔴 |
| `enhancement` | 既有功能改善 | 🟡 |
| `refactor` | 重構 | 🟠 |
| `docs` | 文件 | 📘 |
| `chore` | 雜務 | ⚪ |

---

## 與既有工作流的整合

- **Git commit**：開發中的 commit message 建議帶 `cf. #001`，方便日後追溯。
- **Handoff**：close-issue 時會提醒執行 `/handoff`。
- **Catchup**：未來 catchup 可在掃描階段讀取 ISSUES.md 顯示待辦工單。

---

## 操作六：dev-issue（開工）

**觸發**：使用者說「開工」、「做 #002」、「dev-issue 2」、「開工 002」。

### 步驟

1. **選擇 Issue**：
   - 使用者指定 ID（`做 #002`）→ 直接讀取該 Issue
   - 使用者只說「開工」→ 讀取 ISSUES.md，列出所有 `open` 的工單，用 AskUserQuestion 讓使用者選

2. **讀取 Issue**：完整讀取 Issue 檔案，理解描述、原始需求、Tasks。

3. **更新狀態**：
   - 將 `status` 改為 `in-progress`
   - 在 Notes 最上方插入：`### {today} — 開始開發`
   - 同步 ISSUES.md（狀態改 🔵 in-progress）

4. **確認工作目錄**：
   - 如果 Issue 有 `project` 欄位且不為空 → 提醒使用者：「此 Issue 關聯專案 {project}，請確認你在正確的專案目錄下。」
   - 如果目前 cwd 的 git repo name 與 `project` 不符 → 警告並等使用者確認

5. **按 Tasks 逐項開發**：
   - 把每個 `- [ ]` 當作一個實作步驟
   - 完成一項就立刻勾選 `- [x]` 並更新 `updated` 日期
   - 遇到無法完成的 Task，在 Notes 記錄原因，不勾選

6. **開發完成後**：
   - 在 Notes 最上方插入開發摘要：
     ```markdown
     ### {today} — 開發完成
     - 修改檔案：{列出改動的檔案}
     - Commit：{commit hash}（如有）
     - 備註：{任何需要注意的事}
     ```
   - **不自動結案**，讓使用者自己決定是否 close-issue
   - 輸出：
     ```
     ✓ Issue #{id} 開發完成，Tasks {completed}/{total}
     💡 確認沒問題後可用「結案 #{id}」關閉
     ```

---

## 注意事項

- 所有 Issue 資料存在 `~/.claude/issues/`，不在 wesley-skills repo 內
- Issue 檔名只使用 ASCII 字元（英文 slug）
- ID 為全域遞增，不分專案
- v1 為單人使用，不支援 assign 或 priority
