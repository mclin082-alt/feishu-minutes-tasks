# Feishu Minutes Tasks

> 把飞书妙记从“会后记录”推进到“经用户确认的行动执行”。

这是一个面向飞书中文版的 AI Agent skill。它读取飞书妙记或会议纪要，识别明确与隐含的行动项，为每项任务生成执行方案，并在用户确认后调用日历、任务、文档和搜索等工具继续处理。

本仓库是基于开源项目 [`lark-minutes-tasks`](https://github.com/zarazhangrui/lark-minutes-tasks) 完成的 **Feishu 中文版 adaptation**，不是从零原创。我的工作重点是按 `feishu.cn`、当前 Docs API 和标准 skill 结构改写原有 workflow，并进一步梳理它的产品边界和验证方式。

## 30 秒读懂

1. **用户问题：** 会议已经被转写和总结，但会后任务仍散落在纪要、聊天和人的记忆里。
2. **产品判断：** 摘要解决“发生了什么”，行动项解决“谁在什么时候做什么”，执行闭环才解决“事情有没有完成”。
3. **核心方案：** `逐字稿 → 行动项 → 执行方案 → 用户确认 → 工具执行 → 结果反馈`。
4. **安全边界：** 所有外部动作先展示计划并等待确认；无法执行时明确报告卡点，不伪装成功。
5. **当前证据：** 仓库定义了 skill workflow 并完成 Feishu adaptation；尚无完整 live run、真实用户留存、抽取 benchmark 或生产部署数据。

## 为什么做

典型会议产品已经能完成录音、转写和摘要，但用户仍要手动完成这些工作：

- 从长篇纪要中找出承诺、负责人和 deadline。
- 把“下周再聊”转成日历事件。
- 把“整理后发给某人”转成文档和消息。
- 判断哪些任务可以交给 Agent，哪些必须亲自处理。
- 在第三方 API 失败时重新确认结果。

这个项目关注的不是再生成一份更长的总结，而是补上 **meeting intelligence 与 task execution 之间的断点**。

## Core Workflow

```mermaid
flowchart LR
    A[妙记或会议纪要] --> B[读取元信息与逐字稿]
    B --> C[扫描用户 Wake Word]
    B --> D[提取明确与隐含行动项]
    C --> E[生成编号执行计划]
    D --> E
    E --> F{用户确认?}
    F -->|修改或跳过| E
    F -->|确认| G[调用日历/任务/文档/搜索等工具]
    G --> H[报告成功、失败或 workaround]
```

核心输入可以是：

- 飞书妙记 URL 或 `minute_token`。
- 飞书会议纪要文档 URL。
- 当逐字稿链接缺失时，直接使用纪要中的总结和待办作为降级输入。

## 三个关键产品取舍

### 1. 从 to-do 到 done，但不越过用户

只输出待办列表不能闭环，但让 Agent 直接发消息、约会议也存在误操作风险。因此系统先给出带编号的行动计划，用户可以选择、修改或跳过，再进入执行。

这里的原则是：**instructions 描述意图，approval 和权限控制真实动作。**

### 2. Wake Word 采用会后识别，而非实时触发

用户可以在会议中说出预设 Wake Word，例如“帮我约一下下周的 follow-up”。系统在会后逐字稿中识别这类直接指令，并把它们置于普通行动项之前。

这样牺牲了实时性，但降低了音频流、实时 ASR 和在线执行带来的复杂度，更适合作为第一版验证。

### 3. 同时覆盖明确和隐含任务

只识别“我来做”“你发一下”会漏掉大量真实任务；但隐含任务的误判成本更高。因此系统要求：

- 标注负责人、事项和 deadline。
- 说明准备如何执行。
- 隐含任务要能解释依据。
- 所有结果进入同一确认列表，而不是自动触发。

## 支持的行动类型

| 行动类型 | Agent 的处理方式 |
|---|---|
| 发消息 | 生成可发送内容，交给用户确认和发送 |
| 约会议 | 查询空闲时间并创建日程 |
| 写文档 | 整理内容并创建飞书文档 |
| 查信息 | 搜索网页或飞书内部文档并总结 |
| 创建任务 | 创建待办，补充负责人和截止时间 |
| 阅读 / Review | 找到文档、读取并返回摘要 |
| 需要人工处理 | 说明无法代办的原因和下一步 |

## 我完成的 Feishu Adaptation

| 项目 | 上游 Lark 版本 | 本仓库 |
|---|---|---|
| 使用环境 | `larkoffice.com` | `feishu.cn` |
| 文档读取 | `docs +fetch` | `docs +fetch --api-version v2` |
| 文档搜索 | `docs +search` | `drive +search` |
| 交付格式 | `minutes.md` command | 标准 `SKILL.md` 与 metadata |
| 使用语言 | Lark / English-first | Feishu 中文场景与示例 |

这不是简单翻译。域名、资源发现方式、API 版本和 skill packaging 都会影响同一条 workflow 能否在目标环境中运行；是否完整跑通仍需要 live validation。

## 如果迁移到智能穿戴 AI 会议场景

智能耳机或 AI 眼镜让链路比“读取现成逐字稿”更长：

> 设备采集 → Bluetooth / App 连接 → ASR / 翻译 → 会议摘要 → 行动项确认 → 导出或执行

我的优先级判断是：

1. **P0：可靠采集。** 先保证连接、录音、权限和数据完整，避免“后面的 AI 很强，但输入不可用”。
2. **P1：结果可信。** 让转写、摘要和行动项可编辑、可追溯，并处理口音、噪声、多语混说和 speaker attribution。
3. **P2：轻量闭环。** 优先支持导出到日历、任务和文档，验证用户是否真的使用会后结果。
4. **P3：受控执行。** 数据证明存在需求后，再加入用户授权下的 Agent execution。

这是一条待验证的产品假设，不代表任何具体公司的既定 roadmap。

## 如何验证

| 层级 | 核心问题 | 建议指标 |
|---|---|---|
| 抽取质量 | 行动项是否找全、找准 | precision、recall、owner / deadline 准确率 |
| Workflow | 用户是否愿意确认并执行 | 确认率、修改率、执行成功率、第三方 API 失败率 |
| 用户结果 | 是否真正减少会后负担 | 任务完成率、节省时间、周复用率 |
| 安全与信任 | 是否出现错误外部动作 | 撤销率、重复执行率、越权和隐私 incident |

当前仓库还没有上述真实用户数据。这些指标是下一步 eval 设计，而不是已经取得的效果。

## 当前边界

- 这是 Agent skill 和 workflow adaptation，不是独立的 ASR、翻译模型或完整会议 App。
- Wake Word 来自会后逐字稿，不是实时语音唤醒。
- 行动项质量受原始转写、speaker attribution 和 LLM 判断影响。
- 日历、文档、任务等动作依赖用户授权及对应 Feishu API 权限。
- 公开仓库暂未提供自动化 eval、真实用户实验或 production reliability 证明。
- 会议内容可能包含敏感信息，真实产品还需要补充数据最小化、访问控制、留存和删除策略。

## 安装与使用

前置条件：

- 已安装并配置 [Lark CLI](https://github.com/larksuite/cli)。
- brand 设置为 `feishu`。
- 已完成用户授权：`lark-cli auth login --domain all`。

安装：

```bash
npx skills add https://github.com/mclin082-alt/feishu-minutes-tasks -g
```

使用示例：

```text
给我分析这个妙记：https://example.feishu.cn/minutes/your-minute-token
```

或者：

```text
给我分析这个会议纪要：https://example.feishu.cn/docx/your-doc-token
```

完整 workflow 和命令约束见 [`SKILL.md`](SKILL.md)。

## 值得继续讨论的问题

1. AI 会议产品应该停在“转写与总结”，还是继续进入“行动与执行”？
2. 对隐含行动项，应该优先 recall 还是 precision？不同错误的代价是什么？
3. 哪些动作可以一次确认批量执行，哪些必须逐项确认？
4. 消费级智能穿戴与企业协同场景，对 integration、隐私和商业化的要求有什么不同？
5. 在做更多 AI 功能之前，如何判断当前瓶颈在设备连接、ASR、摘要还是会后 workflow？

## Attribution

- Upstream: [`zarazhangrui/lark-minutes-tasks`](https://github.com/zarazhangrui/lark-minutes-tasks)
- Feishu adaptation: [`mclin082-alt/feishu-minutes-tasks`](https://github.com/mclin082-alt/feishu-minutes-tasks)
- License: [MIT](LICENSE)

感谢上游作者提供原始产品思路和 workflow。本仓库明确保留 attribution，并将贡献边界限定为 Feishu adaptation、skill packaging 与相关产品分析。
