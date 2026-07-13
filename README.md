# Claude Issues

A Markdown-based issue tracker for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), inspired by GitLab Issues.

Paste any text — user feedback, Slack messages, your own ideas — and Claude Code automatically turns it into a structured, actionable issue. Pick up any issue later and develop it step by step.

## Why

- **Cross-session persistence**: Issues survive after your Claude Code session ends
- **Unstructured input → structured output**: Paste raw text, get a well-organized issue with tasks
- **Agent-readable backlog**: Issues double as development specs — say "開工" and Claude Code builds from the issue
- **Plain Markdown**: Readable by any tool, any editor, any AI

## How It Works

```
Raw text (feedback, idea, bug report)
    ↓  paste into Claude Code + say "收件"
Structured Issue (.md file)
    ↓  say "開工 #002"
Claude Code reads issue → develops → checks off tasks
```

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/chengwesley/claude-issues ~/.claude/issues
```

### 2. Install the Skill

Copy the `issue-tracker` skill to your Claude Code skills directory, or add it from [kdan-skills](https://github.com/chengwesley/kdan-skills):

```
~/.claude/skills/issue-tracker/
├── SKILL.md
└── references/
    └── issue-template.md
```

### 3. Use it

| Command | What it does |
|---------|-------------|
| **收件** / intake | Paste any text → auto-create a structured issue |
| **開工單** / new-issue | Manually create an issue with prompts |
| **看工單** / list-issues | List open issues |
| **看工單 #001** / show-issue | Show issue details + task progress |
| **更新工單 #001** / update-issue | Update status, check off tasks, add notes |
| **結案 #001** / close-issue | Close an issue with summary |
| **開工** / dev-issue | Pick up an issue and start developing |

## Issue Format

Each issue is a Markdown file with YAML frontmatter:

```markdown
---
id: "002"
title: Export candidates to CSV
status: open            # open | in-progress | closed
labels: [feature]       # feature, bug, enhancement, refactor, docs, chore
project: teamdoor-cli
source: user-feedback   # user-feedback, bug-report, self, external
created: 2026-07-13
updated: 2026-07-13
closed: ""
---

## Description

What needs to be done and why.

## Original Request

> The raw text that was pasted in, preserved verbatim.

## Tasks

- [ ] Step 1
- [ ] Step 2
- [ ] Step 3

## Notes

### 2026-07-13 — Intake
Auto-created from user feedback.
```

## Directory Structure

```
~/.claude/issues/
├── README.md          ← You are here
├── ISSUES.md          ← Master index (active + closed tables)
└── issues/
    ├── issue-001-*.md
    ├── issue-002-*.md
    └── ...
```

## For Forkers

1. Fork this repo
2. Clear the `issues/` directory and reset `ISSUES.md` to start fresh
3. Install the [issue-tracker skill](https://github.com/chengwesley/kdan-skills/tree/master/issue-tracker) in your `~/.claude/skills/`
4. Start pasting requirements

## License

MIT
