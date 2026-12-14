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
<svg viewBox="0 0 720 326" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <!-- 左面板：函数工具 -->
  <rect x="0" y="0" width="352" height="300" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">函数工具 Function Tool</text>
  <text x="338" y="26" text-anchor="end" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">list_events / search</text>

  <rect x="14" y="42" width="324" height="244" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="66" font-size="12" font-weight="600" fill="#17211c">比喻：你亲自跑腿翻桌上的本子</text>
  <text x="28" y="92" font-size="11" fill="#56625b">执行位置：你的 Python 代码（越线到本机跑）</text>
  <text x="28" y="114" font-size="11" fill="#56625b">请求次数：每次调用多发 1 次回程请求</text>
  <text x="28" y="136" font-size="11" fill="#17211c">控制权高：能校验入参、能抛 ModelRetry</text>
  <text x="28" y="158" font-size="11" fill="#56625b">额外费用：无额外工具费（仅耗对话 token）</text>
  <text x="28" y="180" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">ToolCallPart + ToolReturnPart</text>
  <text x="28" y="202" font-size="11" fill="#56625b">离线测试：TestModel 自动调用 + 假 Deps</text>
  <line x1="28" y1="226" x2="324" y2="226" stroke="#c9d3cd" stroke-width="1" />
  <text x="28" y="252" font-size="11.5" font-weight="600" fill="#17211c">特点：可控、可重试，但多一趟往返延迟</text>
  <text x="28" y="272" font-size="11" fill="#56625b">适合访问你的私有日历、邮箱与本地数据库</text>

  <!-- 右面板（焦点）：原生工具 -->
  <rect x="368.6" y="0.6" width="350.8" height="298.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="382" y="26" font-size="12" font-weight="600" fill="#1d6b52">原生工具 Native Tool</text>
  <text x="706" y="26" text-anchor="end" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">WebSearch()</text>

  <rect x="382" y="42" width="324" height="244" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="66" font-size="12" font-weight="600" fill="#17211c">比喻：顾问桌上有电脑，你允许他顺手搜</text>
  <text x="396" y="92" font-size="11" fill="#56625b">执行位置：Google 服务端原地跑（本机零代码）</text>
  <text x="396" y="114" font-size="11" font-weight="600" fill="#1d6b52">请求次数：不越线，同一次请求完成（+0 次）</text>
  <text x="396" y="136" font-size="11" fill="#8a4b12">控制权低：不能提前检查搜索词或拦截重试</text>
  <text x="396" y="158" font-size="11" fill="#b42318">额外费用：Gemini 3 按每个搜索词单独收费</text>
  <text x="396" y="180" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">NativeToolCall + NativeToolReturn</text>
  <text x="396" y="202" font-size="11" fill="#56625b">离线测试：TestModel 拒绝，须 FunctionModel</text>
  <line x1="396" y1="226" x2="692" y2="226" stroke="#c9d3cd" stroke-width="1" />
  <text x="396" y="252" font-size="11.5" font-weight="600" fill="#1d6b52">特点：省一趟往返，但交出控制权且按词计费</text>
  <text x="396" y="272" font-size="11" fill="#56625b">适合获取公网实时信息，声明即用无需写实现</text>

  <text x="0" y="320" font-size="11" fill="#56625b">核心取舍：函数工具把控制权留在本机，原生工具换取零额外往返延迟。</text>
</svg>
```

---

## 二、输入输出全景串联：消息如何从 Telegram 走到 Google 再回到手机？

想彻底看懂 2c，最重要的是把整条**“输入 → 处理 → 输出”流水线**，以及视频里反复强调的那条**“界线”**（线上面 = Google 服务端，线下面 = 你的本机 Python 代码）放到一张图里看清：

```svg
<svg viewBox="0 0 720 430" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <defs>
    <marker id="headInk" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#17211c" />
    </marker>
  </defs>

  <!-- 线上面：Google 服务端（焦点） -->
  <rect x="0.6" y="0.6" width="718.8" height="154.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#1d6b52">线上面：Google Gemini 服务端（网页搜索全程发生在此，绝不越线）</text>

  <rect x="14" y="42" width="212" height="100" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="26" y="64" font-size="12" font-weight="600" fill="#17211c">收到请求（输入给模型）</text>
  <text x="26" y="84" font-size="10.5" fill="#56625b">1. 问题："Did the Lakers..."</text>
  <text x="26" y="102" font-size="10.5" fill="#56625b">2. 说明书 + now() 当前日期</text>
  <text x="26" y="122" font-size="10.5" font-weight="600" fill="#1d6b52">3. google_search + 5 函数</text>

  <path d="M 230 92 H 248" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <rect x="254" y="42" width="212" height="100" rx="6" fill="#ffffff" stroke="#1d6b52" stroke-width="1.2" />
  <text x="266" y="64" font-size="12" font-weight="600" fill="#1d6b52">原地执行 Google 搜索</text>
  <text x="266" y="84" font-size="10.5" fill="#56625b">结合 now() 决定搜 2 个词</text>
  <text x="266" y="102" font-size="10.5" fill="#56625b">服务端查网页 → 模型读结果</text>
  <text x="266" y="122" font-size="10.5" font-weight="600" fill="#17211c">同一次请求内直接生成答案</text>

  <path d="M 470 92 H 488" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <rect x="494" y="42" width="212" height="100" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="506" y="64" font-size="12" font-weight="600" fill="#17211c">一次吐回 3 个零件（输出）</text>
  <text x="506" y="84" font-size="10.5" fill="#56625b">1) NativeToolCall (搜索词)</text>
  <text x="506" y="102" font-size="10.5" fill="#56625b">2) NativeToolReturn (无链接)</text>
  <text x="506" y="122" font-size="10.5" font-weight="600" fill="#17211c">3) ToolCall(final_result)</text>

  <!-- 网络界线与跨界箭头 -->
  <line x1="0" y1="188" x2="720" y2="188" stroke="#c9d3cd" stroke-width="1.2" stroke-dasharray="5 4" />
  <text x="360" y="182" text-anchor="middle" font-size="11" fill="#56625b">网络界线（请求与响应）</text>
  <path d="M 120 218 V 162" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="130" y="206" font-size="11" fill="#56625b">发出请求</text>
  <path d="M 600 158 V 214" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="610" y="206" font-size="11" fill="#56625b">返回 3 零件</text>

  <!-- 线下面：本机 Python 代码 -->
  <rect x="0" y="220" width="720" height="184" rx="10" fill="#f3f6f4" />
  <text x="14" y="246" font-size="12" font-weight="600" fill="#56625b">线下面：本机 Python 代码（打包请求、跳过原生记录、发回 Telegram）</text>

  <rect x="14" y="260" width="212" height="130" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="26" y="282" font-size="12" font-weight="600" fill="#17211c">1. 外部输入与打包</text>
  <text x="26" y="303" font-size="10.5" fill="#56625b">.env 配置 → main() 建 Deps</text>
  <text x="26" y="321" font-size="10.5" fill="#56625b">Deps 留本机，绝不发给 Google</text>
  <text x="26" y="339" font-size="10.5" fill="#56625b">Telegram 收消息 → agent.run</text>
  <text x="26" y="362" font-size="10.5" fill="#8a4b12">[作业] web_search_tool 控开关</text>

  <rect x="254" y="260" width="212" height="130" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="266" y="282" font-size="12" font-weight="600" fill="#17211c">3. 发回主人手机（终态）</text>
  <text x="266" y="303" font-size="10.5" fill="#56625b">视频版：发 result.output.text</text>
  <text x="266" y="321" font-size="9.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">"Lakers lost 99-96."</text>
  <text x="266" y="343" font-size="10.5" fill="#8a4b12">[作业] searches(new_messages)</text>
  <text x="266" y="362" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">Searched: 词1; 词2</text>

  <path d="M 490 325 H 472" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <rect x="494" y="260" width="212" height="130" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="506" y="282" font-size="12" font-weight="600" fill="#17211c">2. CallToolsNode 验收</text>
  <text x="506" y="303" font-size="10.5" fill="#56625b">NativeToolCall → 直接跳过</text>
  <text x="506" y="321" font-size="10.5" fill="#56625b">NativeToolReturn → 直接跳过</text>
  <text x="506" y="341" font-size="10.5" font-weight="600" fill="#1d6b52">final_result → 校验 Reply</text>
  <text x="506" y="364" font-size="10.5" fill="#b42318">注意：usage.web_searches=0</text>

  <text x="0" y="424" font-size="11" fill="#56625b">Deps 密钥永不跨线；agent.run() 交回的 result 同时包含 output 与 new_messages()。</text>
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
<svg viewBox="0 0 720 332" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <defs>
    <marker id="headInk" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#17211c" />
    </marker>
  </defs>

  <!-- 上排：Google 返回的 3 个零件 -->
  <rect x="0" y="0" width="720" height="134" rx="10" fill="#f3f6f4" />
  <text x="14" y="25" font-size="12" font-weight="600" fill="#56625b">Google 一次返回的 3 个零件解剖</text>

  <rect x="14" y="38" width="220" height="82" rx="6" fill="#ffffff" stroke="#1d6b52" stroke-width="1.2" />
  <text x="26" y="58" font-size="12" font-weight="600" fill="#1d6b52">零件 1：NativeToolCallPart</text>
  <text x="26" y="76" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">tool_name = 'web_search'</text>
  <text x="26" y="92" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">args = {'queries': [...]}</text>
  <text x="26" y="110" font-size="11" font-weight="600" fill="#1d6b52">唯一靠得住的搜索词账本</text>

  <rect x="250" y="38" width="220" height="82" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="262" y="58" font-size="12" font-weight="600" fill="#17211c">零件 2：NativeToolReturnPart</text>
  <text x="262" y="76" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">tool_name = 'web_search'</text>
  <text x="262" y="92" font-size="9.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">content = {'search_suggestions'}</text>
  <text x="262" y="110" font-size="11" font-weight="600" fill="#8a4b12">一条网页来源链接都没有</text>

  <rect x="486" y="38" width="220" height="82" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="498" y="58" font-size="12" font-weight="600" fill="#17211c">零件 3：ToolCallPart（交卷）</text>
  <text x="498" y="76" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">tool_name = 'final_result'</text>
  <text x="498" y="92" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">args = {'kind':'chat', ...}</text>
  <text x="498" y="110" font-size="11" fill="#56625b">回答是函数调用，非纯文字</text>

  <!-- 向下连线 -->
  <path d="M 360 138 V 170" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="372" y="159" font-size="11" fill="#56625b">结构化输出引发的因果链（对照实验已验证）</text>

  <!-- 下排：因果链 -->
  <rect x="0" y="178" width="720" height="128" rx="10" fill="#f3f6f4" />
  <text x="14" y="203" font-size="12" font-weight="600" fill="#b42318">为什么会连带引发两个坑？（Issue #15148）</text>

  <rect x="14" y="216" width="212" height="76" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="26" y="237" font-size="11.5" font-weight="600" fill="#17211c">原因：输出是 Reply 调用</text>
  <text x="26" y="256" font-size="10.5" fill="#56625b">Reply 跑 4 次 → 0 次 metadata</text>
  <text x="26" y="274" font-size="10.5" fill="#1d6b52">改纯文本跑 1 次 → 带回 2 来源</text>

  <path d="M 230 254 H 248" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <rect x="254" y="216" width="212" height="76" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="266" y="237" font-size="11.5" font-weight="600" fill="#8a4b12">后果 1：缺 grounding metadata</text>
  <text x="266" y="256" font-size="10.5" fill="#56625b">原本靠它把句子和网页对上，</text>
  <text x="266" y="274" font-size="10.5" fill="#56625b">缺失后结果里无来源链接。</text>

  <path d="M 470 254 H 488" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <rect x="494" y="216" width="212" height="76" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="506" y="237" font-size="11.5" font-weight="600" fill="#b42318">后果 2：usage 漏记为 0</text>
  <text x="506" y="256" font-size="10.5" fill="#56625b">框架只从 metadata 数搜索次数</text>
  <text x="506" y="274" font-size="10.5" font-weight="600" fill="#b42318">实搜 2 词报 0 → 必须自己数</text>

  <text x="0" y="326" font-size="11" fill="#56625b">基于 pydantic-ai v2.71.0 + google:gemini-3.8-flash 实测；须从 new_messages() 提取搜索词。</text>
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
<svg viewBox="0 0 720 296" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <!-- 左面板：TestModel vs FunctionModel -->
  <rect x="0" y="0" width="352" height="270" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">为什么本集测试换掉了 TestModel？</text>

  <rect x="14" y="42" width="324" height="96" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="64" font-size="12" font-weight="600" fill="#b42318">TestModel（models/test.py）</text>
  <text x="28" y="86" font-size="11" fill="#56625b">框架自动替身，不支持任何原生工具；</text>
  <text x="28" y="106" font-size="11" fill="#56625b">只要请求带着 WebSearchTool，直接报错拒绝。</text>

  <rect x="14" y="150" width="324" height="106" rx="6" fill="#ffffff" stroke="#1d6b52" stroke-width="1.2" />
  <text x="28" y="172" font-size="12" font-weight="600" fill="#1d6b52">FunctionModel（models/function.py）</text>
  <text x="28" y="194" font-size="11" fill="#17211c">允许手写响应剧本，离线扮演 Google：</text>
  <text x="28" y="214" font-size="10.5" fill="#56625b">按真实格式伪造 NativeToolCallPart（有词）</text>
  <text x="28" y="234" font-size="10.5" fill="#56625b">+ NativeToolReturnPart（无来源）+ final_result。</text>

  <!-- 右面板：2c 作业两个插槽 -->
  <rect x="368" y="0" width="352" height="270" rx="10" fill="#f3f6f4" />
  <text x="382" y="26" font-size="12" font-weight="600" fill="#56625b">2c 作业：流水线插入的两个新零件</text>

  <rect x="382" y="42" width="324" height="96" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="64" font-size="11.5" font-weight="600" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">Part 1: searches(messages)</text>
  <text x="396" y="86" font-size="11" fill="#56625b">输入：result.new_messages()（拿完答案后）</text>
  <text x="396" y="106" font-size="11" fill="#56625b">输出：去重保序搜索词 → 末尾追加 Searched: 行</text>

  <rect x="382" y="150" width="324" height="106" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="172" font-size="12" font-weight="600" fill="#17211c">Part 2：WEB_SEARCH 开关（on / off）</text>
  <text x="396" y="194" font-size="10.5" fill="#56625b">WebSearch(native=web_search_tool) 请求前调用</text>
  <text x="396" y="214" font-size="10.5" fill="#56625b">ctx.deps.web_search 为 True 返工具，False 返 None</text>
  <text x="396" y="236" font-size="10.5" fill="#8a4b12">非法环境变量值在 main() 启动前直接抛 ValueError</text>

  <text x="0" y="290" font-size="11" fill="#56625b">原生工具在云端执行；离线单测检验的是本机对消息记录的解析与运行时开关控制。</text>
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
