# 本地 AI 技术知识库地图

> 本文件是整个知识库的导航索引（借鉴 Anthropic `knowledge-wiki` 规范）。在 Antigravity / Claude Code / Codex 中输入 `/wiki` 时，AI 会先读此索引决定**增量合并**还是**新建**；积累较多后运行 `/wiki organize` 执行全库去重、归类与内链修复。

## 工作流与指南
- [[getting-started]] — 跨三端 `/wiki` 沉淀、双向内链、Mermaid 在线改图与一键导出可编辑 Word 的实战说明（`topics/getting-started.md`）

## AI Agent 与 Pydantic AI
- [[ep01a-typed-result]] — Pydantic AI 常驻助理第 1a 集通俗学习笔记：32 行代码逐行大白话、`output_type` 转 `final_result` 伪装函数机制、三节点循环与自动校验重试（`topics/pydantic-ai/ep01a-typed-result.md`）
- [[ep01b-telegram-polling]] — Pydantic AI 常驻助理第 1b 集通俗学习笔记：Telegram 长轮询（30s/40s 双闹钟）、队列与 `offset` 签收三本账、38 行异步代码逐行符号拆解与三大验证实验（`topics/pydantic-ai/ep01b-telegram-polling.md`）
- [[ep02a-calendar-tool]] — Pydantic AI 常驻助理第 2a 集通俗学习笔记：工具调用 2 次请求 / 5 条消息全链路、模型可见接口（docstring + JSON Schema）、`icalendar` 与 `recurring_ical_events` 重复日程展开、37 行代码逐行大白话与参数校验 / `ModelRetry` 退回机制（`topics/pydantic-ai/ep02a-calendar-tool.md`）
- [[ep02b-email-and-deps]] — Pydantic AI 常驻助理第 2b 集通俗学习笔记：`Deps` 公文包与 `RunContext` 依赖注入、`@agent.tool` vs `@agent.tool_plain`、Gmail IMAP 只读双锁（`EXAMINE` + `BODY.PEEK`）、同步工作线程并发 3 工具（`dentist`/`dental` 双搜）与 4 段 Python 新语法逐行拆解（`topics/pydantic-ai/ep02b-email-and-deps.md`）
- [[ep02c-web-search]] — Pydantic AI 常驻助理第 2c 集通俗学习笔记：函数工具 vs 原生工具、`capabilities=[WebSearch()]` 六站源码流转、端到端输入输出流水线、Reply 无来源链接与 `usage` 漏计搜索词（Bug #15148）、`FunctionModel` 离线测试替身及 2b→2c 代码语法逐行拆解（`topics/pydantic-ai/ep02c-web-search.md`）
- [[ep03a-message-history]] — Pydantic AI 常驻助理第 3a 集通俗学习笔记：`message_history` / `all_messages()` / `new_messages()` 三件套与 6 站全链路、5 行核心改动、`searches()` 用 `new_messages()` 不翻旧账、相邻 `ModelRequest` 合并致 10+5=14 条真相及跨天时间失忆坑与 `/new` 作业（`topics/pydantic-ai/ep03a-message-history.md`）

## AI 评测工程（Evals）
- [[ai-agent-evals-guide]] — AI Agent 评测工程全景指南：对比《Evals for AI Engineers》与 Anthropic 2026 评测博客、厘清 AI 评测与传统测试及框架选型，并记录 `always-on-assistant` 上 `ai-eval-engineering` Skill 隔离 A/B 实验（0/10 vs 5/10 vs 10/10）与融合版 22 题瑞士奶酪评测落地（`topics/ai-evals/ai-agent-evals-guide.md`）
- [[demystifying-agent-evals]] — Anthropic《Demystifying evals for AI agents》动画图解：将全文压缩为 8 个带双轨动画、AI 指令模板与验收方法的动态评测概念（`Outcome verification`、`pass@k vs pass^k`、`Capability vs Regression`、`Balanced problem sets`、`Isolated trial environment`、`Grade outcomes, not paths`、`Transcript review`、`Eval saturation`）（`topics/ai-evals/demystifying-agent-evals.md`）
- [[agent-evals-loops]] — 三段订票动画看懂 Agent 评测：查订单、测稳定性、分开看进步与退步（topics/ai-evals/agent-evals-loops.md）

