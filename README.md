English | [中文](README_CN.md)

# Lark Minutes Tasks (Feishu 中文版)

An AI agent skill that reads Feishu/Lark meeting transcripts, extracts action items, and actually gets them done. Not just a to-do list generator. The agent executes the tasks for you.

> **Feishu 中文版适配** — 本 fork 针对飞书中文版（feishu.cn）进行了本地化适配，包括域名、API 版本参数等。

## What it does

You give it a meeting transcript (Feishu Minutes URL or meeting notes doc). It:

1. Reads the full transcript
2. Scans for Wake Word commands (phrases you said during the meeting to directly instruct the agent)
3. Extracts every action item, both explicit ("I'll send you that doc") and implied
4. For each item, figures out the best way to execute it (schedule a meeting, draft a message, search for info, create a doc, etc.)
5. Shows you a numbered list. You pick which ones the agent should handle.
6. Executes them. Done.

## Wake Word

Set a trigger phrase (like "帮我" or anything you want). Say it during a meeting, and the agent will pick up your command from the transcript after the meeting. You don't need to remember what you said. The agent remembers for you.

## Install

### Via npx skills (recommended)

```bash
npx skills add https://github.com/<your-username>/lark-minutes-tasks-feishu -g
```

### Manual install

Copy `SKILL.md` to your agent's skills directory:

```bash
# For Cline / Claude Code
cp SKILL.md ~/.claude/skills/lark-minutes-tasks/SKILL.md
```

## Prerequisites

- [Lark CLI](https://github.com/larksuite/cli) installed and configured (`lark-cli config init`)
- Brand set to `feishu` (`lark-cli config init` with feishu brand)
- User authentication completed (`lark-cli auth login --domain all`)

## Usage

```
给我分析这个妙记：https://xxx.feishu.cn/minutes/your-minute-token
```

Or pass a meeting notes document URL:

```
给我分析这个会议纪要：https://xxx.feishu.cn/docx/your-doc-token
```

The agent will walk you through the rest.

## Supported action types

| Type             | What the agent does                                      |
| ---------------- | -------------------------------------------------------- |
| Send message     | Drafts the message, copies to clipboard for you to paste |
| Schedule meeting | Checks calendars, finds free slots, creates the event    |
| Write document   | Creates a Feishu doc with the content                    |
| Research         | Searches web or Feishu docs, summarizes findings         |
| Try a product    | Finds the link/install instructions, sends to you        |
| Create task      | Creates a Feishu task with assignee and due date         |
| Read/review doc  | Fetches the doc, reads it, gives you a summary           |

## Differences from upstream

| Item | Upstream (lark-minutes-tasks) | This fork (feishu) |
|------|------------------------------|-------------------|
| Domain | `bytedance.us.larkoffice.com` | `xxx.feishu.cn` |
| Docs API | `docs +fetch` (v1) | `docs +fetch --api-version v2` |
| Doc search | `docs +search` (deprecated) | `drive +search` |
| Brand | Lark (国际版) | Feishu (飞书中文版) |
| Format | `minutes.md` (command) | `SKILL.md` (standard skill) |

## License

MIT
