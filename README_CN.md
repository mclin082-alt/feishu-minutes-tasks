[English](README.md) | 中文

# 飞书妙记行动项（Feishu 中文版）

一个 AI Agent skill：读取飞书妙记逐字稿，提取行动项，然后直接帮你把事办了。不是生成待办清单，是真的去执行。

> **飞书中文版适配** — 本 fork 针对飞书中文版（feishu.cn）进行了本地化适配，包括域名、API 版本参数等。

## 它能做什么

给它一个妙记链接（或者会议纪要文档链接），它会：

1. 读取完整的逐字稿
2. 扫描你设置的 Wake Word（你在会议中对 agent 说的指令）
3. 提取所有行动项，包括明确说出来的和隐含的
4. 对每一项制定执行方案（约会、起草消息、搜索信息、创建文档等）
5. 展示一个编号列表，你选哪些让 agent 来处理
6. 执行。搞定。

## Wake Word

设一个触发词（随便什么词都行）。开会时说出来，会后 agent 会从逐字稿里把你的指令捞出来。你不需要记住自己在会上说了什么，agent 替你记着。

## 安装

### 通过 npx skills 安装（推荐）

```bash
npx skills add https://github.com/<你的用户名>/lark-minutes-tasks-feishu -g
```

### 手动安装

把 `SKILL.md` 放到你的 agent 的 skills 目录下：

```bash
# Cline / Claude Code
cp SKILL.md ~/.claude/skills/lark-minutes-tasks/SKILL.md
```

## 前置条件

- 安装并配置好 [Lark CLI](https://github.com/larksuite/cli)（`lark-cli config init`）
- brand 设置为 `feishu`（飞书中文版）
- 完成用户授权（`lark-cli auth login --domain all`）

## 使用

```
给我分析这个妙记：https://xxx.feishu.cn/minutes/your-minute-token
```

也可以传会议纪要文档的链接：

```
给我分析这个会议纪要：https://xxx.feishu.cn/docx/your-doc-token
```

Agent 会引导你完成后续步骤。

## 支持的行动类型

| 类型     | Agent 怎么做                               |
| -------- | ------------------------------------------ |
| 发消息   | 起草消息内容，复制到剪贴板让你粘贴发送     |
| 约会议   | 查日历空闲时间，创建日程                   |
| 写文档   | 创建飞书文档                               |
| 查信息   | 搜索网页或飞书文档，整理摘要               |
| 试用产品 | 找到链接和安装方式，发给你                 |
| 创建任务 | 在飞书任务里创建待办，设好负责人和截止时间 |
| 读文档   | 拉取文档，读完给你摘要                     |

## 与原版的差异

| 项目 | 原版 (lark-minutes-tasks) | 本 fork (feishu) |
|------|--------------------------|-----------------|
| 域名 | `bytedance.us.larkoffice.com` | `xxx.feishu.cn` |
| 文档 API | `docs +fetch` (v1) | `docs +fetch --api-version v2` |
| 文档搜索 | `docs +search` (已废弃) | `drive +search` |
| 品牌 | Lark (国际版) | Feishu (飞书中文版) |
| 格式 | `minutes.md` (command) | `SKILL.md` (标准 skill) |

## License

MIT
