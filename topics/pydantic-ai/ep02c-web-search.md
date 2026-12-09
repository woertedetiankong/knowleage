---
name: ep02c-web-search
description: Pydantic AI 常驻助理第 2c 集通俗学习笔记：函数工具 vs 原生工具对比、capabilities=[WebSearch()] 六站源码数据流、端到端输入输出全景串联、Reply 输出无来源链接与 usage 漏计搜索次数（Issue #15148）、混合工具调用、FunctionModel 离线测试替身及 2b→2c 新增语法逐行大白话。
tags: [pydantic-ai, web-search, native-tools, capabilities, gemini, function-model, testing, study-notes]
updated: 2026-12-09
source: Antigravity
---

# Pydantic AI 第 2c 集笔记：上网搜索（原生工具与 `capabilities`）

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep02c](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c)（前序笔记：[[ep01a-typed-result]]、[[ep01b-telegram-polling]]、[[ep02a-calendar-tool]]、[[ep02b-email-and-deps]]）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（本集代码 [`assistant/history/bot_ep02c.py`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assistant/history/bot_ep02c.py)、作业 [`assignments/ep02c.zh.md`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assignments/ep02c.zh.md)、测试 [`assistant/tests/test_ep02c.py`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assistant/tests/test_ep02c.py)）  
> **框架版本**：`pydantic-ai v2.71.0`（与仓库 `assistant/pyproject.toml` 锁定版本一致）

## 当前结论

- **本集核心改动仅 2 行**（2026-12-09，源自 `bot_ep02c.py`）：导入 `from pydantic_ai.capabilities import WebSearch`，在 `Agent(...)` 中添加 `capabilities=[WebSearch()]`。
- **原生工具（Native Tool）是“声明”不是函数**（2026-12-09，ep02c 视频）：请求中只附带空的 `google_search: {}`，搜索在 Google 服务端同一次请求内完成，本机 Python 不执行任何搜索代码，也**不增加额外模型请求次数**。
- **控制权与计费权衡**（2026-12-09，ep02c 视频）：省掉一次来回请求，但交出参数检查与 `ModelRetry` 控制权；在 Gemini 3 上，Google 在 token 之外**按每个搜索词单独收费**。
- **Reply 结构化输出下的两大实测限制**（2026-12-09，基于 `pydantic-ai v2.71.0` + `google:gemini-3.8-flash` 4 次实测）：使用 `Reply`（`final_result`）输出时，Gemini 不返回 `grounding metadata`，导致 ① 搜索结果里**没有网页来源链接**（仅有 `NativeToolCallPart` 中的搜索词 `queries` 靠得住）；② 框架 `result.usage.web_searches` **永远漏记为 0**（已报告上游 `pydantic/pydantic-ai#15148`），必须自己从 `result.new_messages()` 中统计搜索词。
- **离线测试必须用 `FunctionModel`**（2026-12-09，`test_ep02c.py`）：`TestModel` 会直接拒绝含原生工具的请求；改用 `FunctionModel` 手写含 `NativeToolCallPart` + `NativeToolReturnPart` 的响应剧本，离线扮演 Google。
- **课程仓库演进规律**（2026-12-09，实查仓库 `assistant/history/`）：除 `1a → 1b` 例外，自 `2a` 起每集视频代码均已合并上一集作业答案；`main` 分支的 `assistant/bot.py` 是所有已发布作业的完成版。
- **本文其余章节**：一、两种工具对比 → 二、输入输出全景串联 → 三、源码六站拆解 → 四、两大实战坑解剖 → 五、混合调用与离线测试 → 六、2b→2c 代码与语法逐行拆解 → 七、时间戳索引与作业目标。

---

## 一、开场痛点与核心思路：两种工具的本质区别

### 1. 痛点：助理被关在“私人房间”里
到 [[ep02b-email-and-deps]] 结尾，机器人只能查你的私人日历和邮箱。问它 **“湖人昨晚赢了吗？”**（[视频 00:26](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=26)），它拼命翻邮件搜 `Lakers`、搜周四以来的邮件、查日历，白烧 **4 次模型请求**后认输：“我没法获取实时比分，也上不了网。”因为比分不在邮箱里，在公网上。

### 2. 生活化比喻：你亲自跑腿（函数工具） vs 顾问顺手查电脑（原生工具）
把之前的**函数工具（Function Tool）**和今天的**原生工具（Native Tool）**放一起，就像你给远程“私人顾问（AI 模型）”打电话办事（[视频 01:42](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=102)）：

```svg
<svg viewBox="0 0 820 315" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="315" rx="12" fill="#f8fafc"/>

  <!-- 标题栏 -->
  <text x="24" y="34" font-family="sans-serif" font-size="14" font-weight="bold" fill="#0f172a">图 1：两种工具全方位对比 —— “自己跑腿” vs “服务商原地代查”</text>

  <!-- 左卡：函数工具 -->
  <rect x="20" y="50" width="380" height="248" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <rect x="34" y="64" width="352" height="36" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
  <text x="48" y="87" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">函数工具 Function Tool（list_events / search_email）</text>

  <text x="36" y="122" font-family="sans-serif" font-size="12" font-weight="bold" fill="#334155">比喻：你亲自跑腿翻桌上的本子</text>
  <text x="36" y="146" font-family="sans-serif" font-size="11.5" fill="#475569">• 谁来执行：你的 Python 代码（越过“界线”到线下运行）</text>
  <text x="36" y="168" font-family="sans-serif" font-size="11.5" fill="#475569">• 请求次数：每次调用都要多发 1 次回程请求（回头箭头）</text>
  <text x="36" y="190" font-family="sans-serif" font-size="11.5" fill="#047857">• 控制权高：看得到参数、能校验、能抛 ModelRetry 要求重试</text>
  <text x="36" y="212" font-family="sans-serif" font-size="11.5" fill="#475569">• 额外费用：无额外工具费（仅消耗对话 token）</text>
  <text x="36" y="234" font-family="sans-serif" font-size="11.5" fill="#475569">• 消息记录：ToolCallPart + 本机发回 ToolReturnPart</text>
  <text x="36" y="256" font-family="sans-serif" font-size="11.5" fill="#475569">• 离线测试：TestModel 可直接自动调用，通过假 Deps 测</text>
  <text x="36" y="282" font-family="sans-serif" font-size="11" font-weight="bold" fill="#1d4ed8">核心特点：可控、可重试，但多一趟往返延迟</text>

  <!-- 右卡：原生工具 -->
  <rect x="420" y="50" width="380" height="248" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <rect x="434" y="64" width="352" height="36" rx="8" fill="#f0fdf4" stroke="#86efac" stroke-width="1.2"/>
  <text x="448" y="87" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">原生工具 Native Tool（capabilities=[WebSearch()]）</text>

  <text x="436" y="122" font-family="sans-serif" font-size="12" font-weight="bold" fill="#334155">比喻：顾问桌上有电脑，你口头允许他顺手搜</text>
  <text x="436" y="146" font-family="sans-serif" font-size="11.5" fill="#475569">• 谁来执行：Google 服务端原地运行（本机代码啥都不跑）</text>
  <text x="436" y="168" font-family="sans-serif" font-size="11.5" fill="#047857">• 请求次数：不越界！在同一次请求里做完（+0 次额外请求）</text>
  <text x="436" y="190" font-family="sans-serif" font-size="11.5" fill="#b45309">• 控制权低：无法提前检查搜索词、无法拦截、无法要求重试</text>
  <text x="436" y="212" font-family="sans-serif" font-size="11.5" fill="#dc2626">• 额外费用：Gemini 3 按每个搜索词额外收费（token 之外）</text>
  <text x="436" y="234" font-family="sans-serif" font-size="11.5" fill="#475569">• 消息记录：NativeToolCallPart + NativeToolReturnPart</text>
  <text x="436" y="256" font-family="sans-serif" font-size="11.5" fill="#475569">• 离线测试：TestModel 拒绝！必须用 FunctionModel 扮演 Google</text>
  <text x="436" y="282" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">核心特点：省一趟往返，但交出控制权且按词计费</text>
</svg>
```

---

## 二、输入输出全景串联：消息如何从 Telegram 走到 Google 再回到手机？

想彻底看懂 2c，最重要的是把整条**“输入 → 处理 → 输出”流水线**，以及视频里反复强调的那条**“界线”**（线上面 = Google 服务端，线下面 = 你的本机 Python 代码）放到一张图里看清：

```svg
<svg viewBox="0 0 820 435" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="435" rx="12" fill="#f8fafc"/>
  <text x="24" y="30" font-family="sans-serif" font-size="14" font-weight="bold" fill="#0f172a">图 2：2c 端到端输入输出流水线 &amp; “界线”上下数据流转</text>

  <!-- 线上面：Google / 模型服务端 -->
  <rect x="20" y="46" width="780" height="142" rx="10" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="36" y="70" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1d4ed8">【线上面：Google Gemini 服务端】 —— 网页搜索全程发生在这里，绝不越线</text>

  <!-- Google 请求箱 -->
  <rect x="36" y="84" width="236" height="90" rx="8" fill="#ffffff" stroke="#93c5fd" stroke-width="1.3"/>
  <text x="48" y="104" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#1e3a8a">收到请求（输入给模型）</text>
  <text x="48" y="123" font-family="sans-serif" font-size="11" fill="#334155">1. 用户问题："Did the Lakers..."</text>
  <text x="48" y="140" font-family="sans-serif" font-size="11" fill="#334155">2. 说明书 + now() 当前日期时间</text>
  <text x="48" y="157" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">3. 工具清单：google_search + 5 函数</text>

  <!-- 箭头 -->
  <path d="M272 129 L302 129" stroke="#3b82f6" stroke-width="2" fill="none"/>
  <polygon points="302,124 312,129 302,134" fill="#3b82f6"/>

  <!-- Google 原地搜索 -->
  <rect x="314" y="84" width="204" height="90" rx="8" fill="#dcfce7" stroke="#10b981" stroke-width="1.5"/>
  <text x="326" y="105" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#065f46">原地执行 Google 搜索</text>
  <text x="326" y="124" font-family="sans-serif" font-size="11" fill="#064e3b">• 结合 now() 决定搜 2 个词</text>
  <text x="326" y="141" font-family="sans-serif" font-size="11" fill="#064e3b">• Google 搜网页 → 模型读结果</text>
  <text x="326" y="158" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">• 同一次请求内直接生成答案!</text>

  <!-- 箭头 -->
  <path d="M518 129 L548 129" stroke="#10b981" stroke-width="2" fill="none"/>
  <polygon points="548,124 558,129 548,134" fill="#10b981"/>

  <!-- Google 返回 3 个零件 -->
  <rect x="560" y="84" width="224" height="90" rx="8" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.4"/>
  <text x="572" y="104" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#5b21b6">一次吐回 3 个零件（输出）</text>
  <text x="572" y="123" font-family="sans-serif" font-size="10.5" fill="#334155">① NativeToolCallPart (搜的词)</text>
  <text x="572" y="140" font-family="sans-serif" font-size="10.5" fill="#334155">② NativeToolReturnPart (无链接)</text>
  <text x="572" y="157" font-family="sans-serif" font-size="10.5" font-weight="bold" fill="#6d28d9">③ ToolCallPart(final_result)</text>

  <!-- 界线虚线 -->
  <line x1="20" y1="210" x2="800" y2="210" stroke="#94a3b8" stroke-width="2" stroke-dasharray="7,5"/>
  <rect x="295" y="198" width="230" height="24" rx="12" fill="#e2e8f0"/>
  <text x="315" y="214" font-family="sans-serif" font-size="11" font-weight="bold" fill="#334155">════ 网络界线（请求与响应） ════</text>

  <!-- 跨界箭头：左下发请求上去，右上拿回答下来 -->
  <path d="M154 246 L154 182" stroke="#3b82f6" stroke-width="2.2" fill="none"/>
  <polygon points="149,184 154,174 159,184" fill="#3b82f6"/>
  <path d="M672 174 L672 238" stroke="#8b5cf6" stroke-width="2.2" fill="none"/>
  <polygon points="667,236 672,246 677,236" fill="#8b5cf6"/>

  <!-- 线下面：本机 Python 代码 -->
  <rect x="20" y="232" width="780" height="186" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.8"/>
  <text x="36" y="256" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1e293b">【线下面：本机 Python 代码】 —— 仅负责打包、跳过原生记录、发回 Telegram</text>

  <!-- 左下：输入起点 -->
  <rect x="36" y="270" width="232" height="132" rx="8" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.3"/>
  <text x="48" y="290" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#0f172a">① 外部输入与打包</text>
  <text x="48" y="310" font-family="sans-serif" font-size="11" fill="#334155">• .env 配置 → main() 建 Deps</text>
  <text x="48" y="328" font-family="sans-serif" font-size="10.5" fill="#64748b">  (Deps 留在本机，绝不发给 Google!)</text>
  <text x="48" y="348" font-family="sans-serif" font-size="11" fill="#334155">• Telegram 收到主人消息</text>
  <text x="48" y="366" font-family="sans-serif" font-size="11" fill="#334155">• poll_once() 调 agent.run()</text>
  <text x="48" y="388" font-family="sans-serif" font-size="10.5" font-weight="bold" fill="#b45309">• [作业] web_search_tool(ctx) 控开关</text>

  <!-- 中下：最终输出给用户 -->
  <rect x="292" y="270" width="232" height="132" rx="8" fill="#fefce8" stroke="#f59e0b" stroke-width="1.4"/>
  <text x="304" y="290" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#92400e">③ 发回主人手机（最终输出）</text>
  <text x="304" y="310" font-family="sans-serif" font-size="11" fill="#334155">• 视频版：只发 result.output.text</text>
  <text x="304" y="328" font-family="monospace" font-size="10.5" fill="#1e293b">  "No, the Lakers lost 99-96."</text>
  <text x="304" y="348" font-family="sans-serif" font-size="11" font-weight="bold" fill="#b45309">• [作业版] 调 searches(new_messages)</text>
  <text x="304" y="366" font-family="sans-serif" font-size="10.5" fill="#78350f">  有搜索词时末尾空一行追加：</text>
  <text x="304" y="384" font-family="monospace" font-size="10" fill="#78350f">  Searched: 词1; 词2</text>

  <!-- 右下：CallToolsNode 验收 -->
  <rect x="548" y="270" width="236" height="132" rx="8" fill="#f5f3ff" stroke="#8b5cf6" stroke-width="1.4"/>
  <text x="560" y="290" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#5b21b6">② CallToolsNode 验收 3 零件</text>
  <text x="560" y="310" font-family="sans-serif" font-size="11" fill="#475569">• 零件① NativeToolCall → 跳过!</text>
  <text x="560" y="328" font-family="sans-serif" font-size="11" fill="#475569">• 零件② NativeToolReturn → 跳过!</text>
  <text x="560" y="346" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">• 零件③ final_result → 校验 Reply</text>
  <text x="560" y="368" font-family="sans-serif" font-size="11" fill="#334155">交货 result（output + new_messages）</text>
  <text x="560" y="388" font-family="sans-serif" font-size="10.5" fill="#dc2626">注意：usage.web_searches 误报为 0</text>

  <!-- 右下 → 中下箭头 -->
  <path d="M548 336 L532 336" stroke="#f59e0b" stroke-width="2" fill="none"/>
  <polygon points="534,331 524,336 534,341" fill="#f59e0b"/>
</svg>
```

### 3 个最容易搞混的输入输出细节
1. **`Deps` 不是发给 Google 的输入**：你的邮箱密码、私密日历链接和时区永远只留在本机进程里，供 `now()` 和本地工具使用；真正跨网发给 Google 的只是问题、说明书、和 6 项工具声明。
2. **`google_search` 声明里是空的**：发给 Google 的只是“允许你用 Google 搜索”的许可条，外加一条设置要求 Gemini 把做过的搜索记录随回答发回来。
3. **`agent.run()` 返回的 `result` 包含两份关键输出**：
   - `result.output`：校验通过的 `Reply` 对象（给主人看的回复正文 `result.output.text`）；
   - `result.new_messages()`：本次运行的完整消息列表，里面原样保存着 `NativeToolCallPart` 和 `NativeToolReturnPart`（作业里的 `searches()` 就靠翻它来抓搜索词）。

---

## 三、跟踪“湖人昨晚赢了吗？”走完源码六站

视频顺着这一个问题，带读了 `pydantic-ai v2.71.0` 的 6 处核心源码站点（[视频 02:44 – 07:26](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=164)）：

**图 3：源码六站执行流转图（从 `capabilities` 到 `usage` 漏记）**

```mermaid
flowchart TD
    S0["bot.py 改动：Agent(..., capabilities=[WebSearch()])"] --> S1
    S1["第 1 站：WebSearch 只是一份描述，不是搜索<br/>capabilities/web_search.py → 生成 WebSearchTool(kind='web_search')"] --> S2
    S2["第 2 站：这个模型能运行它吗？<br/>models/__init__.py:_supported_native_tools() 查模型档案"]
    S2 -- "不支持且无本地备用" --> ERR["发请求前直接抛 UserError 停下"]
    S2 -- "老 Gemini 模型" --> FALL["把 Reply 降级为提示词输出"]
    S2 -- "Gemini 3.8 Flash 档案通过" --> S3
    S3["第 3 站：组装发给 Google 的请求<br/>models/google.py:_get_native_tools() + _get_tool_config()<br/>工具列表 = 1 个 google_search + 5 个函数声明 (含 final_result)"] --> S4
    S4["第 4 站：Google 搜完，回答回来被翻译成 3 个 Parts<br/>_process_response_from_parts() + _map_tool_call()<br/>NativeToolCallPart + NativeToolReturnPart + final_result"] --> S5
    S5["第 5 站：本机 CallToolsNode._run_stream() 遍历 Parts<br/>跳过 Native* 两个记录 → 验收 final_result → 运行结束 (+0 次请求)"] --> S6
    S6["第 6 站：算账时刻 _grounding_searches()<br/>因 Reply 模式无 grounding metadata → 提前返回 → usage 记为 0 (Bug #15148)"]
```

### 6 站对应的核心源码坐标（`pydantic-ai v2.71.0`）
| 站点 | 源码位置 | 干了什么 |
| :--- | :--- | :--- |
| 第 1 站 | `pydantic_ai/capabilities/web_search.py:19-31, 88-102` | `WebSearch` 是一个“能力包（Capability）”，默认产出只含描述的 `WebSearchTool`（`kind = 'web_search'`），**不包含任何搜索代码** |
| 第 2 站 | `pydantic_ai/models/__init__.py:4139-4146`、`models/google.py:867-880`、`profiles/google.py:308-333` | 发请求前核对模型档案：不能跑且没开备用直接抛 `UserError`；Gemini 3.8 Flash 支持同时搜索 + 输出工具 |
| 第 3 站 | `pydantic_ai/models/google.py:1093-1095, 1138-1159` | 把 `WebSearchTool` 变成空的 `google_search`，与 4 个自定义工具 + `final_result`（共 **5 个函数声明**）放进同一个工具列表 |
| 第 4 站 | `pydantic_ai/models/google.py:2661-2673, 2959-2964` | 结合 `now()` 提供的日期，Gemini 选出 2 个搜索词（如 `Lakers game November 27 2026` 和 `Lakers schedule November 2026`），适配器将其译为 `NativeToolCallPart` 与 `NativeToolReturnPart` |
| 第 5 站 | `pydantic_ai/_agent_graph.py:4409-4424` | `CallToolsNode` 只把普通 `ToolCallPart` 留下来跑，对 `NativeToolCallPart` / `NativeToolReturnPart` 直接**从旁边走过（跳过）** |
| 第 6 站 | `pydantic_ai/models/google.py:2769-2789, 3003-3016` | `_web_search_sources()` 和 `_grounding_searches()` 都依赖 `grounding metadata`；缺失时既无网页链接，`usage` 也数不到搜索次数 |

> **视频实测花絮**：录课问“湖人昨晚赢了吗？”那次，模型先主动调用了两次 `search_email`（每次越线多 1 次请求），在第 3 个回答里既上网搜索又调用了 `final_result`，全程 **3 次请求**；若去掉查邮件，搜索+回答本身**只需 1 次请求**（[视频 05:16](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=316)）。

---

## 四、两大实战坑：来源链接去哪了？为什么 `usage` 数不到搜索费？

这是第 2c 集最具工程价值的实测发现（[视频 06:04](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=364) & [视频 06:45](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=405)）：

```svg
<svg viewBox="0 0 820 305" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="305" rx="12" fill="#f8fafc"/>
  <text x="24" y="32" font-family="sans-serif" font-size="14" font-weight="bold" fill="#0f172a">图 4：Google 返回的 3 个零件解剖 &amp; Bug #15148 因果链</text>

  <!-- 上排：3 个零件 -->
  <rect x="20" y="48" width="252" height="106" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="34" y="70" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">零件 ① NativeToolCallPart</text>
  <text x="34" y="90" font-family="monospace" font-size="10.5" fill="#334155">tool_name = 'web_search'</text>
  <text x="34" y="108" font-family="monospace" font-size="10.5" fill="#334155">args = {'queries': [词1, 词2]}</text>
  <text x="34" y="132" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">✓ 唯一靠得住的账本（有搜索词）</text>

  <rect x="284" y="48" width="252" height="106" rx="10" fill="#ffffff" stroke="#f59e0b" stroke-width="1.8"/>
  <text x="298" y="70" font-family="sans-serif" font-size="12" font-weight="bold" fill="#b45309">零件 ② NativeToolReturnPart</text>
  <text x="298" y="90" font-family="monospace" font-size="10.5" fill="#334155">tool_name = 'web_search'</text>
  <text x="298" y="108" font-family="monospace" font-size="9.8" fill="#78350f">content = {'search_suggestions': HTML}</text>
  <text x="298" y="132" font-family="sans-serif" font-size="11" font-weight="bold" fill="#b45309">✗ 一条网页链接都没有！</text>

  <rect x="548" y="48" width="252" height="106" rx="10" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.8"/>
  <text x="562" y="70" font-family="sans-serif" font-size="12" font-weight="bold" fill="#6d28d9">零件 ③ ToolCallPart (交卷)</text>
  <text x="562" y="90" font-family="monospace" font-size="10.5" fill="#334155">tool_name = 'final_result'</text>
  <text x="562" y="108" font-family="monospace" font-size="10.5" fill="#334155">args = {'kind':'chat', 'text':...}</text>
  <text x="562" y="132" font-family="sans-serif" font-size="11" fill="#5b21b6">因为回答是函数调用，而非纯文字</text>

  <!-- 因果链盒子 -->
  <rect x="20" y="172" width="780" height="116" rx="10" fill="#fef2f2" stroke="#ef4444" stroke-width="1.6"/>
  <text x="36" y="196" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#b91c1c">为什么会连带引发两个坑？（对照实验已验证）</text>

  <rect x="36" y="208" width="222" height="66" rx="8" fill="#ffffff" stroke="#fca5a5" stroke-width="1.2"/>
  <text x="46" y="228" font-family="sans-serif" font-size="11" font-weight="bold" fill="#991b1b">原因：输出是 Reply (工具调用)</text>
  <text x="46" y="246" font-family="sans-serif" font-size="10.5" fill="#475569">• 用 Reply 跑 4 次 → 0 次发 metadata</text>
  <text x="46" y="262" font-family="sans-serif" font-size="10.5" fill="#047857">• 改纯文本跑 1 次 → 带回 2 个来源!</text>

  <path d="M258 241 L286 241" stroke="#ef4444" stroke-width="2" fill="none"/>
  <polygon points="286,236 296,241 286,246" fill="#ef4444"/>

  <rect x="298" y="208" width="222" height="66" rx="8" fill="#ffffff" stroke="#fca5a5" stroke-width="1.2"/>
  <text x="308" y="228" font-family="sans-serif" font-size="11" font-weight="bold" fill="#991b1b">后果 ①：缺 grounding metadata</text>
  <text x="308" y="246" font-family="sans-serif" font-size="10.5" fill="#475569">Gemini 原本靠它把文字句子和网页对上</text>
  <text x="308" y="262" font-family="sans-serif" font-size="10.5" fill="#475569">没发它 → 搜索结果里就没有网页链接</text>

  <path d="M520 241 L548 241" stroke="#ef4444" stroke-width="2" fill="none"/>
  <polygon points="548,236 558,241 548,246" fill="#ef4444"/>

  <rect x="560" y="208" width="224" height="66" rx="8" fill="#ffffff" stroke="#fca5a5" stroke-width="1.2"/>
  <text x="570" y="228" font-family="sans-serif" font-size="11" font-weight="bold" fill="#991b1b">后果 ②：usage 漏记 (#15148)</text>
  <text x="570" y="246" font-family="sans-serif" font-size="10.5" fill="#475569">框架只从 metadata 里数搜索次数</text>
  <text x="570" y="262" font-family="sans-serif" font-size="10.5" font-weight="bold" fill="#dc2626">实搜 2 词，usage 却报 0 → 必须自己数!</text>
</svg>
```

---

## 五、混合调用实战 & 如何离线测试一个只在 Google 跑的工具？

### 1. 混合场景：一次回答里既查私人日历，又上网搜赛程
问机器人：**“周三有湖人的比赛吗？我有空看吗？”**（[视频 07:27](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=447)）
- 自己的工具（`list_events`、`search_email`）必须**越线**回本机运行，所以增加了请求次数；
- 上网搜索**不越线**，最后一次请求里直接和 `final_result` 一起完成——**全程 3 次请求，其中 0 次是为搜索多花的！**

**图 5：混合工具调用时序图（日历 + 邮件 + 联网搜索）**

```mermaid
sequenceDiagram
    participant U as "本机 bot.py (线下面)"
    participant G as "Google Gemini (线上面)"

    U->>G: 第 1 次请求：周三有湖人比赛吗？我有空看吗？(带 google_search + 5 函数)
    G-->>U: 要求调用本机工具：list_events(周三) + search_email(...)
    Note over U: 本机工具越线！运行 Python 查日历和邮件（1~2 轮）
    U->>G: 第 3 次请求：送上日历结果（周三 18:00-20:00 团队晚餐）与邮件结果
    Note over G: 线上原地 Google 搜索“湖人周三赛程” → 读出 17:00 对鹈鹕<br/>不越线！直接对比晚餐时间，一次吐回：
    G-->>U: NativeToolCallPart + NativeToolReturnPart + final_result("5点对鹈鹕，和6-8点晚餐大半重叠")
    Note over U: 跳过原生记录 → 校验 Reply 通过 → 结束！(搜索占 0 次额外请求)
```

### 2. 离线测试困局：`TestModel` 为什么炸了？`FunctionModel` 怎么扮演 Google？
真正的搜索只在 Google 服务器跑，而自动化单元测试要求**不联网、不要 API key**（[视频 07:56](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=476)）：

```svg
<svg viewBox="0 0 820 270" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="270" rx="12" fill="#f8fafc"/>
  <text x="24" y="32" font-family="sans-serif" font-size="14" font-weight="bold" fill="#0f172a">图 6：离线测试方案对比 &amp; 2c 作业两大功能插槽</text>

  <!-- 左卡：TestModel vs FunctionModel -->
  <rect x="20" y="48" width="380" height="206" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="36" y="72" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1e293b">为什么本集测试换掉了 TestModel？</text>

  <rect x="34" y="84" width="352" height="66" rx="8" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
  <text x="46" y="104" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#dc2626">✗ TestModel（models/test.py:254-255）</text>
  <text x="46" y="122" font-family="sans-serif" font-size="11" fill="#7f1d1d">框架自动替身，不支持任何原生工具；</text>
  <text x="46" y="138" font-family="sans-serif" font-size="11" fill="#7f1d1d">只要请求带着 WebSearchTool，直接报错拒绝！</text>

  <rect x="34" y="160" width="352" height="80" rx="8" fill="#f0fdf4" stroke="#86efac" stroke-width="1.2"/>
  <text x="46" y="180" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">✓ FunctionModel（models/function.py:255-260）</text>
  <text x="46" y="198" font-family="sans-serif" font-size="11" fill="#065f46">允许手写“剧本 Script”扮演 Google：</text>
  <text x="46" y="214" font-family="sans-serif" font-size="11" fill="#065f46">照着 Gemini 真实格式伪造 NativeToolCallPart(有词)</text>
  <text x="46" y="230" font-family="sans-serif" font-size="11" fill="#065f46">+ NativeToolReturnPart(无来源) + final_result。</text>

  <!-- 右卡：2c 作业两个插槽 -->
  <rect x="420" y="48" width="380" height="206" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
  <text x="436" y="72" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1d4ed8">2c 作业：往流水线里插入的两个新零件</text>

  <rect x="434" y="84" width="352" height="72" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
  <text x="446" y="104" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#1d4ed8">Part 1：searches(messages) -&gt; list[str]</text>
  <text x="446" y="122" font-family="sans-serif" font-size="11" fill="#1e3a8a">输入：result.new_messages()（拿完答案后）</text>
  <text x="446" y="140" font-family="sans-serif" font-size="11" fill="#1e3a8a">输出：去重保序搜索词 → poll_once 追加 Searched: 行</text>

  <rect x="434" y="166" width="352" height="74" rx="8" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.2"/>
  <text x="446" y="186" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#b45309">Part 2：WEB_SEARCH 开关（on / off）</text>
  <text x="446" y="204" font-family="sans-serif" font-size="11" fill="#78350f">WebSearch(native=web_search_tool) 每次请求前调用</text>
  <text x="446" y="222" font-family="sans-serif" font-size="11" fill="#78350f">ctx.deps.web_search 为 True 返工具，False 返 None</text>
</svg>
```

---

## 六、2b → 2c 代码演进与陌生 Python 语法逐行拆解

> [!NOTE] 仓库对比避坑指南
> 经实查仓库 `assistant/history/`（2026-12-09）：**除 `1a → 1b` 这唯一一次例外，从 `2a` 开始，每一集的新代码都会先把上一集的作业答案合并进来作为起点。**  
> 因此直接对比 `bot_ep02b.py` 与 `bot_ep02c.py` 会看到两层变化：**A. 本集 2c 真正新增的 2 行代码**，以及 **B. 从 2b 作业继承过来的时区与读邮件正文代码**。

### A. 本集（2c）真正新增的核心代码（仅 2 行）

```python
# 【变化 1】从 pydantic_ai 的能力模块导入 WebSearch
from pydantic_ai.capabilities import WebSearch

agent = Agent(
    'google:gemini-3.8-flash',
    deps_type=Deps,
    output_type=Reply,
    instructions='You are a personal assistant. Decide what the message is, and write a short reply.',
    capabilities=[WebSearch()],  # 【变化 2】挂上“上网搜索”能力包
)
```
- `capabilities=[...]`：`capabilities` 接收一个**列表**，每个“能力”可以一次性给 Agent 增加工具、说明或设置；`WebSearch` 后面加括号 `()` 表示把类实例化成对象，它只生成工具描述，不会立刻联网。

### B. 从 2b 作业继承到 `bot_ep02c.py` 的关键陌生语法

#### 1. 主人时区改造（`ZoneInfo`、`to_local` 三元式、`model_copy`）
```python
from zoneinfo import ZoneInfo  # Python 标准库时区工具，如 ZoneInfo('America/Los_Angeles')

@agent.instructions
def now(ctx: RunContext[Deps]) -> str:  # 相比 2b：现在接收 ctx，用主人时区而非服务器时区
    return f'The current time is {datetime.now(ctx.deps.tz):%A %Y-%m-%d %H:%M %z}.'

def to_local(value: datetime | date, tz: ZoneInfo) -> datetime | date:
    if not isinstance(value, datetime):
        return value
    return value.astimezone(tz) if value.tzinfo else value.replace(tzinfo=tz)
```
- `datetime | date`：竖线 `|` 表示“或者”（联合类型）。
- `A if 条件 else B`：三元表达式——有原生时区就换算成 `tz`（`.astimezone(tz)`），没有时区（浮动时间）就直接贴上 `tz` 标签（`.replace(tzinfo=tz)`）。
- `[e.model_copy(update={'received': e.received.astimezone(ctx.deps.tz)}) for e in found]`：列表推导式 + Pydantic 的 `model_copy`，把每封邮件复印一份并把收件时间改为主人时区。

#### 2. 读取邮件正文（`Mailbox.read` & `read_email`）
```python
def read(self, uid: int) -> str | None:
    with self.opened() as imap:
        _, data = imap.uid('FETCH', str(uid), '(BODY.PEEK[])')  # PEEK：读正文但不标已读
    raw = next((part[1] for part in data if isinstance(part, tuple)), None)
    if raw is None:
        return None
    message = email.message_from_bytes(raw, policy=email.policy.default)
    body = message.get_body(preferencelist=('plain', 'html'))
    return body.get_content() if body else ''
```
- `_, data = ...`：下划线 `_` 表示丢弃不需要的第 1 个返回值（状态码）。
- `next((...), None)`：在生成器里取第一个匹配的元素；找不到时不抛 `StopIteration`，安全返回默认值 `None`。
- `read_email` 末尾的 `return text[:10_000]`：`10_000` 的下划线仅用于人类读千位，等价于 `10000`；切片防止超长广告邮件撑爆模型上下文。

#### 3. 读懂 `tests/test_ep02c.py` 的新语法
```python
def search(*queries: str) -> list[ModelResponsePart]:
    call_id = f'search_{next(ids)}'
    return [
        NativeToolCallPart('web_search', {'queries': list(queries)}, tool_call_id=call_id, provider_name='google-gla'),
        NativeToolReturnPart('web_search', {'search_suggestions': '<style>…</style>'}, tool_call_id=call_id, provider_name='google-gla'),
    ]
```
- `*queries: str`：星号表示可变位置参数，可传任意多个搜索词字符串，内部自动打包成元组。
- 区分 `ToolCallPart`（你自己的函数工具）与 `NativeToolCallPart`（Google 等服务商原生工具，`tool_name == WebSearchTool.kind == 'web_search'`）。

### 附：仓库各集作业继承关系速查
| 文件 | 包含哪些前序作业 | 如何做作业 / 对答案 |
| :--- | :--- | :--- |
| `bot_ep01b.py` | 无（唯一未合并 `1a` 作业的过渡集） | `git checkout epNN-start` 切到该集视频结束状态开始做作业 |
| `bot_ep02a.py` | 1a + 1b 作业 | — |
| `bot_ep02b.py` | 1a + 1b + 2a 作业 | — |
| `bot_ep02c.py` | 1a + 1b + 2a + 2b 作业 | `bot_ep03a.py` 已含 2c 作业答案 |
| `assistant/bot.py` (`main`) | **全部已发布集数作业** | `main` 即成品，也是做完后对照标准答案的地方 |

---

## 七、视频时间戳索引、三件要记住的事与 2c 作业目标

### 1. 视频章节时间戳索引
| 时间 | 章节 | 跳转链接 |
| :--- | :--- | :--- |
| 00:00 / 00:26 | 开篇与“湖人昨晚赢了吗”4 次请求失败 | [00:00](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c) / [00:26](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=26) |
| 00:52 / 01:42 | 整体思路（那条界线）与两种工具对比 | [00:52](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=52) / [01:42](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=102) |
| 02:18 | 一行代码与 `capabilities=[WebSearch()]` | [02:18](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=138) |
| 02:44 – 04:52 | 第 1～5 站：描述 → 模型检查 → 请求 → 3 零件回答 → `CallToolsNode` 跳过 | [第1站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=164) / [第2站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=182) / [第3站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=213) / [第4站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=245) / [第5站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=292) |
| 06:04 / 06:45 | 记录里无来源的原因 & 第 6 站 `usage` 漏记（#15148） | [06:04](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=364) / [06:45](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=405) |
| 07:27 / 07:56 | 周三混合调用（搜索+日历）& `FunctionModel` 离线测试 | [07:27](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=447) / [07:56](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=476) |
| 08:29 / 09:04 / 09:31 | 跳过的 3 件事、三件要记住的事与作业布置 | [08:29](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=509) / [09:04](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=544) / [09:31](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=571) |

### 2. 三件要记住的事 + 故意跳过的三件事
- **三件要记住的事**：
  1. 原生工具是**声明**，不是函数——列在请求里，由服务商运行；
  2. 它省掉一趟往返，但交出了控制权（无参数检查、无重试），且 Gemini 3 按搜索词计费；
  3. 你拿回来的是消息历史里的一份记录（搜了什么词），测试写的也正是这份记录。
- **本集故意跳过的三件事**（[视频 08:29](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02c?t=509)）：
  1. 本地备用方案（DuckDuckGo 本地搜索，默认关闭）；
  2. `allowed_domains`、`max_uses` 等过滤选项（在 Gemini 上不可用，设置会直接停止运行）；
  3. 公网网页属于陌生人写的**不可信输入**（Prompt Injection 防护留到第 6 章，主动打开网页留到 7f）。

### 3. 本集作业目标（`uv run pytest tests/test_ep02c.py`：初始 5 通过 / 7 失败 → 目标 12 全通过）
1. **第一部分：把搜索词展示给主人**
   - 实现 `searches(messages: list[ModelMessage]) -> list[str]`：遍历 `ModelResponse`，收集 `NativeToolCallPart`（且 `tool_name == WebSearchTool.kind`）中 `part.args_as_dict().get('queries', [])` 的搜索词，按首次出现顺序去重，排除普通 `ToolCallPart`。
   - 在 `poll_once` 中拿到 `text = result.output.text` 后，若有搜索词，追加 `\n\nSearched: ` + `"; ".join(...)`；无搜索词则不加。
2. **第二部分：加一个关闭搜索的环境变量 `WEB_SEARCH`（`on` / `off`，默认 `on`）**
   - 给 `Deps` 增加 `web_search: bool = True`。
   - 在 `Deps` 之后、`Agent` 之前定义函数并用 `WebSearch(native=web_search_tool)` 挂载：依据 `ctx.deps.web_search` 返回 `WebSearchTool()` 或 `None`。
   - 在 `main()` 启动前读取 `WEB_SEARCH`，若值不是 `on` 或 `off` 则立刻抛 `ValueError`（报错信息包含 `WEB_SEARCH`），实现 Fail Fast。
