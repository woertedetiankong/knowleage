---
name: ep02a-calendar-tool
description: Pydantic AI 常驻助理第 2a 集通俗学习笔记：用“失忆小黑屋大脑”与 8 站全链路讲透第一个工具 list_events（2 次请求、5 条消息）、模型可见接口（docstring + JSON Schema）、iCal 重复规则展开（icalendar + recurring_ical_events）、37 行代码逐行大白话与参数校验/ModelRetry 退回机制。
tags: [pydantic-ai, tool-calling, icalendar, recurring-events, validation, model-retry, study-notes]
updated: 2026-12-07
source: Antigravity
---

# Pydantic AI 第 2a 集笔记：读日历，给助理装上第一个工具

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep02a](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a)（前序笔记：[[ep01a-typed-result]]、[[ep01b-telegram-polling]]）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（本集代码 [`assistant/history/bot_ep02a.py`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assistant/history/bot_ep02a.py)、作业 [`assignments/ep02a.zh.md`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assignments/ep02a.zh.md)）

---

## 一、一句话 + 一个生活故事看懂 2a 在干嘛

[[ep01b-telegram-polling]] 结束时，机器人已经能 24 小时在 Telegram 回消息，但它被关在“无网小黑屋”里——你问它“明天我的日历上有什么？”，它只能老实回答“我看不到你的日历”。

2a 的核心机制只有一句话：**大模型自己打不开网页、也运行不了任何代码；你交给它一个工具函数 `list_events`，让它需要数据时“开口点菜”，由你的 Python 程序先安检参数、再跑代码查日历，把结果塞回下一次请求，模型这才看图说话交卷。**

### 真人演戏版：4 个角色跑完 6 步

把整套系统想象成屋子里的 **4 个角色**：
1. **你**：拿着手机发 Telegram 的老板；
2. **跑腿小弟**：你电脑上运行着的 `bot.py` + Pydantic AI 框架；
3. **小黑屋大脑（Gemini）**：极聪明但有两大硬伤——**手脚被绑着**（不能上网/跑代码）、**金鱼记忆**（每次关门就忘掉刚才聊过什么）；
4. **Google 日历**：网上的一个私密 `.ics` 纯文本链接。

假设今天是 **2026-11-26（星期四）**，你问 **“明天我的日历上有什么？”**：

1. **上班前印菜单**：小弟把你写的 `list_events` 函数翻译成一张英文点菜单（只写菜名、说明书、参数格式，**绝不给大脑看 Python 代码体**）。
2. **第 1 次敲门**：小弟递进 3 样东西——“今天是 2026-11-26 星期四”、2 道可点的菜（`list_events` 和 `final_result`）、以及你的问题。
3. **大脑“点菜”**：大脑心算 `26 + 1 = 27`，递出一张 JSON 点菜单：`list_events(start="2026-11-27", end="2026-11-27")`。
4. **门外先安检、再干活**：小弟先检查 `"2026-11-27"` 是不是合法日期并转成 Python `date` 对象，再亲自上网下载 `.ics` 日历，算出 11 月 27 日的 4 个日程。
5. **第 2 次敲门（必须全量重传前情提要！）**：因为大脑关门就失忆，小弟把 **3 张纸条** 一起塞进去——① 老板原问题、② 你刚才点的菜、③ 我查回来的 4 个日程。
6. **大脑交卷**：大脑看完 4 个日程，调用 `final_result` 写出人话回复；小弟一看调用的是 `final_result`，就知道收工了，把 `Reply.text` 发回你的手机。

---

## 二、全链路时序图与 8 站拆解

### 1. 一次日历问答的完整时序（2 次请求、5 条消息）

```mermaid
sequenceDiagram
    participant U as "你的手机 (Telegram)"
    participant B as "bot.py + Pydantic AI (跑腿小弟)"
    participant G as "Gemini 大模型 (失忆大脑)"
    participant C as "Google 日历 (.ics 链接)"

    U->>B: 1. "明天我的日历上有什么？"
    Note over B: 启动时已通过 @agent.tool_plain 生成菜单与校验器

    B->>G: 2. 【第 1 次请求】带 1 条消息 + 当前时间(11-26) + 2 个工具菜单
    G-->>B: 3. 返回 ToolCallPart: list_events("2026-11-27", "2026-11-27")

    Note over B: CallToolsNode 先安检(str→date)，再执行 list_events
    B->>C: 4. httpx GET 下载私密 .ics 日历文件
    C-->>B: 5. 返回原始 .ics 纯文本
    Note over B: icalendar 拆包 → recurring_ical_events 展开周会 → 排序得 4 个事件

    B->>G: 6. 【第 2 次请求】打包重传 3 条消息(#1原问题 + #2点菜 + #3查到的4个事件)
    G-->>B: 7. 返回 ToolCallPart: final_result(Reply)
    Note over B: 校验 Reply 并追加第 5 条确认消息 → 运行结束

    B-->>U: 8. poll_once() 发送 Reply.text 到手机
```

### 2. Pydantic AI 三节点循环图（为什么走 2 趟 & 同一条“回头的箭头”）

```mermaid
flowchart TD
    U["用户发消息：明天我的日历上有什么？"] --> MRN["① ModelRequestNode<br/>带上：历史消息 + 当前时间 + 2 个工具菜单"]
    MRN --> LLM["Gemini 大模型<br/>(手脚被绑，不能跑代码，只能点菜)"]
    LLM -->|"返回 ToolCallPart"| CTN{"② CallToolsNode<br/>判断点的是哪道菜？"}
    CTN -->|"final_result (输出工具)"| END["③ End 运行结束<br/>校验 Reply → 发回 Telegram"]
    CTN -->|"list_events (普通工具)"| VAL["先安检：Pydantic 校验参数<br/>2026-11-27 → date 对象"]
    VAL --> EXEC["再干活：await list_events()<br/>下载 .ics → 展开周会 → 排序"]
    EXEC --> RET["打包 ToolReturnPart (success)<br/>沿同一条回头的箭头绕回下一轮"]
    RET --> MRN
```

### 3. 跟着课程走完 8 站（含视频定位）

- **第 1 站**（[02:50](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=170)）：`bot.py` 只新增不到 40 行代码（`Event`、`to_local`、`fetch_calendar`、`@agent.tool_plain list_events`），函数体内完全不知道大模型的存在。
- **第 2 站**（[03:49](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=229)）：`Agent.tool_plain()` → `FunctionToolset.add_function()` → `function_schema()` 扫描函数签名和 docstring，生成 **名称 + 描述 + JSON Schema + 参数校验器**。
- **第 3 站**（[04:42](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=282)）：`_prepare_request_parameters()` 把工具分成两类——**输出工具**（`final_result`）和**函数工具**（`list_events`），连同 `now()` 注入的当前时间一起发出第 1 次请求。
- **第 4 站**（[05:19](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=319)）：Gemini 根据当前时间算出明天是 11-27，不输出自然语言，直接返回 `ToolCallPart('list_events', ...)`，交由 `CallToolsNode` 处理。
- **第 5 站**（[05:49](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=349)）：`CallToolsNode` 内部严格遵循 **“先检查，再执行”**——`ToolManager._validate_tool_args()` 先把字符串校验并转为真正的 `date` 对象，再 `await` 执行你的 `list_events()`。
- **第 6 站**（[07:06](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=426)）：结果被包成 `ToolReturnPart(outcome='success')`。因为还没有最终输出，新建一个 `ModelRequestNode` 沿**“回头的箭头”**绕回下一轮（和 [[ep01a-typed-result]] 校验失败重试走的是**同一条箭头**，只是这次是正常要数据）。
- **第 7 站**（[07:38](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=458)）：第 2 次请求带上全部 3 条消息发给 Gemini；Gemini 拿到 4 个日程后调用 `final_result` 交卷，整次运行结束。
- **第 8 站**（[08:13](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=493)）：回到 1b 的 `poll_once()`（一行未改），把 `result.output.text` 发到手机。

---

## 三、四大最易迷糊的核心概念彻底拆解

### 1. 模型到底能看到我函数的哪些部分？

```svg
<svg viewBox="0 0 820 330" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="330" rx="12" fill="#f8fafc"/>

  <!-- 左卡：你写的 Python 代码 -->
  <rect x="20" y="16" width="360" height="298" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="36" y="40" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1e293b">你写在 bot.py 里的 Python 代码</text>

  <!-- 绿色可见区 -->
  <rect x="32" y="52" width="336" height="148" rx="8" fill="#f0fdf4" stroke="#10b981" stroke-width="1.6"/>
  <text x="44" y="72" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">✓ 模型可见（会被扫描翻译成菜单）</text>
  <text x="44" y="94" font-family="monospace" font-size="11.5" fill="#1e293b">@agent.tool_plain</text>
  <text x="44" y="112" font-family="monospace" font-size="11.5" fill="#1e293b">async def list_events(start: date, end: date):</text>
  <text x="44" y="132" font-family="monospace" font-size="11" fill="#0f766e">    """List the events on the owner's calendar</text>
  <text x="44" y="148" font-family="monospace" font-size="11" fill="#0f766e">    from start to end, both days included.</text>
  <text x="44" y="166" font-family="monospace" font-size="11" fill="#0f766e">    Args: start: First day / end: Last day"""</text>
  <text x="44" y="188" font-family="sans-serif" font-size="11" fill="#047857">函数名 + docstring + 类型标注 = 全部接口</text>

  <!-- 红色不可见区 -->
  <rect x="32" y="210" width="336" height="92" rx="8" fill="#fef2f2" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="5,4"/>
  <text x="44" y="230" font-family="sans-serif" font-size="11" font-weight="bold" fill="#dc2626">✗ 模型完全看不到（只在你本地电脑执行）</text>
  <text x="44" y="250" font-family="monospace" font-size="11" fill="#64748b">    calendar = Calendar.from_ical(await ...)</text>
  <text x="44" y="268" font-family="monospace" font-size="11" fill="#64748b">    events = recurring_ical_events.of(...)</text>
  <text x="44" y="286" font-family="monospace" font-size="11" fill="#64748b">    return sorted(events, key=...)</text>

  <!-- 中间转换箭头 -->
  <path d="M382 126 L434 126" stroke="#10b981" stroke-width="2.5" fill="none"/>
  <path d="M426 120 L436 126 L426 132" stroke="#10b981" stroke-width="2.5" fill="none"/>
  <text x="383" y="114" font-family="sans-serif" font-size="10.5" font-weight="bold" fill="#047857">扫描翻译</text>

  <!-- 右卡：模型真正收到的 JSON 说明书 -->
  <rect x="440" y="16" width="360" height="298" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="456" y="40" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1d4ed8">模型真正看到的：JSON 说明书</text>

  <rect x="452" y="52" width="336" height="162" rx="8" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="464" y="74" font-family="monospace" font-size="11.5" font-weight="bold" fill="#1d4ed8">name: "list_events"</text>
  <text x="464" y="96" font-family="monospace" font-size="11" fill="#334155">description: "List the events on ..."</text>
  <text x="464" y="118" font-family="monospace" font-size="11" font-weight="bold" fill="#334155">parameters (JSON Schema):</text>
  <text x="464" y="138" font-family="monospace" font-size="11" fill="#0f766e">  start: { type: "string", format: "date",</text>
  <text x="464" y="154" font-family="monospace" font-size="11" fill="#0f766e">           description: "The first day." }</text>
  <text x="464" y="176" font-family="monospace" font-size="11" fill="#0f766e">  end:   { type: "string", format: "date",</text>
  <text x="464" y="192" font-family="monospace" font-size="11" fill="#0f766e">           description: "The last day." }</text>

  <!-- 底部校验器提示 -->
  <rect x="452" y="226" width="336" height="76" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/>
  <text x="464" y="248" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">顺手副产物：自动生成 1 个门卫（校验器）</text>
  <text x="464" y="270" font-family="sans-serif" font-size="11.5" fill="#334155">模型传回的 JSON 参数先过门卫安检，确认合法并</text>
  <text x="464" y="288" font-family="sans-serif" font-size="11.5" fill="#334155">转成 Python date 后，才会真正执行你的函数。</text>
</svg>
```

| 函数组成 | 模型看得到吗？ | 实际作用 |
|---|---|---|
| 函数名（`list_events`） | ✅ 看得到 | 工具的名字 |
| 三引号 `docstring` 首行与 `Args:` | ✅ 看得到 | 工具说明与每个参数的用法；**写得含糊，模型就会用错** |
| 参数类型标注（`start: date, end: date`） | ✅ 转为 JSON Schema | 告诉模型传 `"YYYY-MM-DD"`，并自动生成入参校验器 |
| 函数体里的 Python 实现代码 | ❌ **完全看不到** | 永远只在你自己的电脑里跑 |

### 2. 为什么 1 次问话 = “2 次请求、第 2 次带 3 条消息、结束共 5 条消息”？

```svg
<svg viewBox="0 0 820 285" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="285" rx="12" fill="#f8fafc"/>
  <text x="24" y="30" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1e293b">5 条消息时间轴：一眼看清 “2 次请求 / 3 条消息 / 共 5 条”</text>

  <!-- 消息 #1 -->
  <rect x="20" y="46" width="146" height="96" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="32" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">消息 #1</text>
  <text x="32" y="86" font-family="sans-serif" font-size="11" fill="#64748b">你 → 模型</text>
  <text x="32" y="108" font-family="sans-serif" font-size="11.5" fill="#1e293b">用户提问：</text>
  <text x="32" y="126" font-family="sans-serif" font-size="11" fill="#334155">"明天日历有啥？"</text>

  <!-- 消息 #2 -->
  <rect x="178" y="46" width="146" height="96" rx="10" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.8"/>
  <text x="190" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#6d28d9">消息 #2</text>
  <text x="190" y="86" font-family="sans-serif" font-size="11" fill="#64748b">模型 → 你</text>
  <text x="190" y="108" font-family="sans-serif" font-size="11.5" fill="#1e293b">开口点菜：</text>
  <text x="190" y="126" font-family="monospace" font-size="10.5" fill="#6d28d9">list_events(27日)</text>

  <!-- 消息 #3 -->
  <rect x="336" y="46" width="146" height="96" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="348" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">消息 #3</text>
  <text x="348" y="86" font-family="sans-serif" font-size="11" fill="#64748b">你 → 模型</text>
  <text x="348" y="108" font-family="sans-serif" font-size="11.5" fill="#1e293b">工具结果：</text>
  <text x="348" y="126" font-family="sans-serif" font-size="11" fill="#047857">[查到 4 个日程]</text>

  <!-- 消息 #4 -->
  <rect x="494" y="46" width="146" height="96" rx="10" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.8"/>
  <text x="506" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#6d28d9">消息 #4</text>
  <text x="506" y="86" font-family="sans-serif" font-size="11" fill="#64748b">模型 → 你</text>
  <text x="506" y="108" font-family="sans-serif" font-size="11.5" fill="#1e293b">最终交卷：</text>
  <text x="506" y="126" font-family="monospace" font-size="10.5" fill="#6d28d9">final_result(...)</text>

  <!-- 消息 #5 -->
  <rect x="652" y="46" width="148" height="96" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="664" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#334155">消息 #5</text>
  <text x="664" y="86" font-family="sans-serif" font-size="11" fill="#64748b">框架内部记账</text>
  <text x="664" y="108" font-family="sans-serif" font-size="11.5" fill="#1e293b">盖章收工：</text>
  <text x="664" y="126" font-family="sans-serif" font-size="11" fill="#475569">final_result 已处理</text>

  <!-- 范围条 1：第 1 次请求 -->
  <rect x="20" y="160" width="146" height="28" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.4"/>
  <text x="30" y="178" font-family="sans-serif" font-size="11" font-weight="bold" fill="#1d4ed8">第 1 次请求：带 1 条</text>

  <!-- 范围条 2：第 2 次请求 -->
  <rect x="20" y="198" width="462" height="28" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.4"/>
  <text x="32" y="216" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">第 2 次请求（模型会失忆，必须全量重传）：打包带走 #1 + #2 + #3（共 3 条）</text>

  <!-- 范围条 3：结束总计 -->
  <rect x="20" y="236" width="780" height="30" rx="6" fill="#f1f5f9" stroke="#64748b" stroke-width="1.4"/>
  <text x="32" y="255" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1e293b">整次运行结束：一共发出 2 次模型请求，result.all_messages() 历史记录里共有 5 条消息</text>
</svg>
```

把 `result.all_messages()` 里的 5 条消息摊在桌上一数就清清楚楚：

1. **消息 #1（你 → 模型）**：`ModelRequest` — 你的问题 `"明天我的日历上有什么？"`（第 1 次请求只发这条）。
2. **消息 #2（模型 → 你）**：`ModelResponse` — `ToolCallPart('list_events', {'start': '2026-11-27', 'end': '2026-11-27'})`。
3. **消息 #3（你 → 模型）**：`ModelRequest` — `ToolReturnPart('list_events', [4个事件], outcome='success')`。  
   *（此时发起**第 2 次请求**，把 **#1 + #2 + #3 共 3 条消息**打包全发给失忆的大模型）*
4. **消息 #4（模型 → 你）**：`ModelResponse` — `ToolCallPart('final_result', {'kind': 'chat', 'text': '...'})`。
5. **消息 #5（框架记账）**：`ModelRequest` — `ToolReturnPart('final_result', 'Final result processed.')`（盖章收工）。

> [!NOTE] 为什么非要多出第 5 条消息？（“括号配对”铁规矩）
> 第 5 条消息**不会再发网络请求（不花钱、不耗时）**，只是 Pydantic AI 在本地顺手补进历史列表末尾的一张回执（[1a 集 07:17](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=443)、[3a 集 05:56](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=356)）。
> - 大模型 API 要求**每一次函数调用 `ToolCallPart`（左括号 `(`）都必须紧跟一个对应的返回结果 `ToolReturnPart`（右括号 `)`）**，不能悬在半空没人回应。
> - 因为我们用了 `output_type=Reply`，第 4 条消息 `final_result` 在模型眼里也是一个打开的左括号 `(`：`#2 list_events (` ↔ `#3 日历结果 )`，`#4 final_result (` ↔ **`#5 "Final result processed." )`**。
> - 如果不补第 5 条，等到以后做多轮对话（3a 集“接着聊”）把历史记录传回去时，API 看到上一次 `final_result` 没收到回音就会直接报错拒答！

> **工具设计的威力**（[视频 10:24](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=624)）：如果问“**这周**我的日历上有什么？”，因为 `list_events(start, end)` 接收的是**日期区间**，模型会只调用 **1 次** `list_events(周一, 周日)`，同样只需 **2 次请求**（而不是傻傻调用 7 次）。

### 3. `.ics` 日历文件：为什么必须用 `icalendar` + `recurring_ical_events` 两个库？

Google 日历导出的 `.ics` 本质是纯文本记事本。对于“每周三 9:30 开团队周会”这种重复日程，日历文件**不会把未来几百周全写出来**，而是偷懒**只存 1 条首次记录 + 一条重复规则**：

```text
BEGIN:VEVENT
SUMMARY:Team sync
DTSTART:20261104T093000        ◄─ 只写了首次开会日期 11月4日 09:30（T 隔开日期和时间）
DTEND:20261104T100000
RRULE:FREQ=WEEKLY              ◄─ 附注规则：以后每周三重复！
END:VEVENT

BEGIN:VEVENT
SUMMARY:Mom's birthday
DTSTART;VALUE=DATE:20261202    ◄─ 没有 T 和时刻，明确标了 VALUE=DATE → 全天事件
DTEND;VALUE=DATE:20261203
END:VEVENT
```

**本次学习重点澄清的误区**：假设我们要查 **`2026-12-02`（星期三）** 的日程，为什么只用 `icalendar` 会漏掉 **12 月 2 日那场团队周会**？

```svg
<svg viewBox="0 0 820 310" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="310" rx="12" fill="#f8fafc"/>

  <!-- 顶部原始文件卡片 -->
  <rect x="20" y="16" width="780" height="76" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="36" y="38" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1e293b">原始 .ics 文件内容（现在我们要查询：2026-12-02 星期三 的全部日程）</text>
  <text x="36" y="60" font-family="sans-serif" font-size="12" fill="#334155">卡片 1：Team sync ｜ 写死日期 2026-11-04 09:30 ｜ 附注 RRULE:FREQ=WEEKLY（每周三重复）</text>
  <text x="36" y="80" font-family="sans-serif" font-size="12" fill="#334155">卡片 2：Mom's birthday ｜ 2026-12-02 (全天)       卡片 3：Dentist ｜ 2026-12-02 15:00</text>

  <!-- 两条分叉连线 -->
  <path d="M210 92 L210 112" stroke="#f59e0b" stroke-width="2" fill="none"/>
  <path d="M610 92 L610 112" stroke="#10b981" stroke-width="2" fill="none"/>

  <!-- 左卡：只用 icalendar -->
  <rect x="20" y="112" width="378" height="180" rx="10" fill="#ffffff" stroke="#f59e0b" stroke-width="1.8"/>
  <text x="36" y="138" font-family="sans-serif" font-size="13" font-weight="bold" fill="#b45309">只用 icalendar（死板文字拆包，不会算账）</text>
  <text x="36" y="162" font-family="sans-serif" font-size="12" fill="#475569">它只把文本拆成字典，原封不动抄下 RRULE，不推算：</text>
  <text x="36" y="188" font-family="sans-serif" font-size="12" font-weight="bold" fill="#dc2626">✗ 卡片 1 写着 11-04 ≠ 12-02 → 被跳过！</text>
  <text x="36" y="208" font-family="sans-serif" font-size="12" fill="#dc2626">   导致 12-02 当天的团队周会直接漏掉（旷会！）</text>
  <text x="36" y="234" font-family="sans-serif" font-size="12" fill="#047857">✓ 卡片 2 写着 12-02 → 找到妈妈生日</text>
  <text x="36" y="254" font-family="sans-serif" font-size="12" fill="#047857">✓ 卡片 3 写着 12-02 → 找到看牙医</text>
  <text x="36" y="280" font-family="sans-serif" font-size="11" fill="#92400e">定位：翻译官——只负责把 .ics 文本读进 Python 对象</text>

  <!-- 右卡：加上 recurring_ical_events -->
  <rect x="422" y="112" width="378" height="180" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="438" y="138" font-family="sans-serif" font-size="13" font-weight="bold" fill="#047857">加上 recurring_ical_events（日历计算器）</text>
  <text x="438" y="162" font-family="sans-serif" font-size="12" fill="#475569">读懂 RRULE:WEEKLY，自动一路往后加 7 天展开：</text>
  <text x="438" y="188" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">11-04 → 11-11 → 11-18 → 11-25 → 12-02 ✓</text>
  <text x="438" y="212" font-family="sans-serif" font-size="12" fill="#047857">✓ 算出 12-02 09:30 Team sync（start 已换成当天）</text>
  <text x="438" y="234" font-family="sans-serif" font-size="12" fill="#047857">✓ 12-02 全天 Mom's birthday</text>
  <text x="438" y="254" font-family="sans-serif" font-size="12" fill="#047857">✓ 12-02 15:00 Dentist</text>
  <text x="438" y="280" font-family="sans-serif" font-size="11" fill="#047857">定位：计算器——处理每周/每月/跳过某天等复杂重复规则</text>
</svg>
```

### 4. 模型传错参数时怎么办？（安检拦截 vs `ModelRetry` 业务退回）

```mermaid
flowchart TD
    CALL["模型发出工具调用 list_events(...)"] --> GATE{"门卫安检：Pydantic 类型校验"}
    GATE -->|"格式错，如 start=tomorrow"| REJ1["直接拦下！list_events() 一行都不跑"]
    REJ1 --> BACK["打包 ToolReturnPart (outcome=retried)<br/>沿同一条回头的箭头发回模型"]
    GATE -->|"格式合法 (确实是 2 个 date)"| RUN["放行进入 list_events() 函数体"]
    RUN --> BIZ{"业务规则检查 (2a 作业)<br/>end 早于 start 或超过 31 天？"}
    BIZ -->|"不合理"| REJ2["手动抛出 raise ModelRetry(纠错提示)"]
    REJ2 --> BACK
    BIZ -->|"合法区间"| OK["下载 .ics → 展开周会 → 返回日程列表"]
    BACK --> LIM{"是否超过重试上限？<br/>(默认只允许重试 1 次)"}
    LIM -->|"第 1 次错"| AGAIN["模型读懂报错，多花 1 次请求改正重调"]
    LIM -->|"连续错 2 次"| FAIL["抛出异常终止运行<br/>由 1b 的 try/except 温和回复用户"]
```

---

## 四、`bot_ep02a.py` 新增 37 行代码：零基础逐段拆解

### 1. 定义日程数据结构 `Event`（L42–47）

```python
class Event(BaseModel):
    title: str
    start: datetime | date
    end: datetime | date
```
- `datetime | date` 中的竖线 `|` 就是 **“或者”**：普通会议用精确到几点几分的 `datetime`，全天事件（生日/节假日）用只有年月日的 `date`。

### 2. 本地时区转换 `to_local`（L50–52）

```python
def to_local(value: datetime | date) -> datetime | date:
    return value.astimezone() if isinstance(value, datetime) else value
```
- 先用 `isinstance(value, datetime)` 判断是不是带时刻的事件：是就调用 `.astimezone()` 换成本地时区；否则（全天 `date`）原样返回。

### 3. 下载日历文件 `fetch_calendar`（L55–60）

```python
async def fetch_calendar() -> bytes:
    async with httpx.AsyncClient(timeout=20) as http:
        response = await http.get(os.environ['CALENDAR_ICS_URL'])
        response.raise_for_status()
        return response.content
```
- 从环境变量读取 Google 日历的 **私密 iCal 地址**（无需折腾 OAuth），返回原始字节 `bytes`。
- **安全防泄露（[视频 09:11](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=551)）**：私密链接等于日历钥匙！如果下载报 404，`httpx` 的异常文本会包含完整 URL。因为 1b 的 `except Exception` 里只打印了 `type(error).__name__`，不会把私密地址打进终端日志。

### 4. 注册工具函数 `list_events`（L63–78）

```python
@agent.tool_plain
async def list_events(start: date, end: date) -> list[Event]:
    """List the events on the owner's calendar from start to end, both days included.

    Args:
        start: The first day.
        end: The last day.
    """
    calendar = icalendar.Calendar.from_ical(await fetch_calendar())
    since = datetime.combine(start, time.min).astimezone()
    until = datetime.combine(end + timedelta(days=1), time.min).astimezone()
    events = [
        Event(title=str(found.get('SUMMARY', '')), start=to_local(found.start), end=to_local(found.end))
        for found in recurring_ical_events.of(calendar).between(since, until)
    ]
    return sorted(events, key=lambda event: (isinstance(event.start, datetime), event.start))
```

4 个最容易卡壳的细节逐一拆开：

1. **`@agent.tool_plain`**：给函数贴上“注册为普通工具”的标签。`plain` 表示它不需要框架注入 `RunContext` 依赖（下集 2b 会升级成 `@agent.tool` + `deps`，取代直接读环境变量的临时写法）。
2. **为什么 `until` 要写 `end + timedelta(days=1)`？**
   - `time.min` 是 `00:00:00`（零点）。查 `2026-11-27` 一整天时，`since` 是 `11-27 00:00:00`；如果不加 1 天，`until` 也是 `11-27 00:00:00`（窗口长度为 0，啥也查不到）。加 1 天变成 `11-28 00:00:00`，`[11-27 00:00, 11-28 00:00)` 才严丝合缝包住 27 号整天。
3. **列表推导式的慢动作等价展开**：
   ```python
   events = []
   for found in recurring_ical_events.of(calendar).between(since, until):
       one_event = Event(
           title=str(found.get('SUMMARY', '')),  # 取标题，没有就给空字符串 ''
           start=to_local(found.start),          # recurring_ical_events 已把周会替换成当天 12-02 09:30！
           end=to_local(found.end),
       )
       events.append(one_event)
   ```
   查询 `2026-12-02` 时，循环刚好跑 3 圈，依次装入 `Team sync (12-02 09:30)`、`Dentist (12-02 15:00)`、`Mom's birthday (12-02 全天)`。
4. **排序键 `key=lambda event: (isinstance(event.start, datetime), event.start)` 的巧思**：
   - Python 不允许直接拿 `date` 和 `datetime` 比大小（会报 `TypeError`）。
   - 用二元组 `(是不是带时刻, start)` 后：全天事件第一位是 `False (0)`，定时事件第一位是 `True (1)`——比较时先比第一位，既彻底避免类型冲突，又天然把**全天事件排在最前面，定时事件按时间顺排**。

```svg
<svg viewBox="0 0 820 268" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="268" rx="12" fill="#f8fafc"/>

  <!-- 左卡：为什么 end 要加 1 天 -->
  <rect x="20" y="16" width="378" height="236" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="36" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1d4ed8">细节 A：为什么 until 要 end + 1 天？</text>
  <text x="36" y="64" font-family="sans-serif" font-size="11.5" fill="#475569">例：查 11 月 27 日一整天（start=27, end=27）</text>

  <!-- 错误示范 -->
  <rect x="34" y="78" width="350" height="58" rx="8" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.3"/>
  <text x="46" y="98" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#dc2626">✗ 不加 1 天：窗口宽度为 0（查不到任何事！）</text>
  <circle cx="80" cy="120" r="5" fill="#dc2626"/>
  <text x="94" y="124" font-family="sans-serif" font-size="11" fill="#7f1d1d">since = until = 11-27 00:00:00（同一点）</text>

  <!-- 正确示范 -->
  <rect x="34" y="148" width="350" height="88" rx="8" fill="#f0fdf4" stroke="#86efac" stroke-width="1.3"/>
  <text x="46" y="168" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">✓ end + timedelta(days=1)：严丝合缝包住 24h</text>
  <path d="M56 196 L354 196" stroke="#10b981" stroke-width="5" fill="none"/>
  <circle cx="56" cy="196" r="5.5" fill="#10b981"/>
  <circle cx="354" cy="196" r="5.5" fill="#ffffff" stroke="#10b981" stroke-width="2.5"/>
  <text x="46" y="218" font-family="sans-serif" font-size="10.5" fill="#047857">11-27 00:00 (since)</text>
  <text x="256" y="218" font-family="sans-serif" font-size="10.5" fill="#047857">11-28 00:00 (until)</text>

  <!-- 右卡：二元组排序巧思 -->
  <rect x="422" y="16" width="378" height="236" rx="10" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.8"/>
  <text x="438" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#6d28d9">细节 B：二元组排序为何能防崩溃？</text>
  <text x="438" y="64" font-family="sans-serif" font-size="11.5" fill="#dc2626">直接比 date &lt; datetime 会报 TypeError！</text>

  <rect x="436" y="80" width="350" height="36" rx="8" fill="#fffbeb" stroke="#f59e0b" stroke-width="1.4"/>
  <text x="448" y="102" font-family="monospace" font-size="11.5" font-weight="bold" fill="#b45309">1. (False, 12-02)       → 全天：妈妈生日</text>

  <rect x="436" y="126" width="350" height="36" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.4"/>
  <text x="448" y="148" font-family="monospace" font-size="11.5" fill="#1d4ed8">2. (True,  12-02 09:30) → 定时：团队周会</text>

  <rect x="436" y="172" width="350" height="36" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.4"/>
  <text x="448" y="194" font-family="monospace" font-size="11.5" fill="#1d4ed8">3. (True,  12-02 15:00) → 定时：看牙医</text>

  <text x="438" y="232" font-family="sans-serif" font-size="11.5" fill="#475569">先比第 1 位 (False=0 &lt; True=1)，全天稳排最前！</text>
</svg>
```

---

## 五、本集 3 条黄金要点 & 2a 作业速览

- **3 条核心结论**（[视频 09:56](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02a?t=596)）：
  1. **模型只看说明书，不看代码**：函数名 + docstring + 类型 Schema 就是全部接口。
  2. **一次工具调用就是一个完整来回**：结果包进新请求发回去，且前面所有历史消息全量重传。
  3. **先校验，再执行**：Pydantic 在函数执行前拦住坏类型，函数内部拿到的一定是真正的 `date`。
- **动手作业（`uv run pytest tests/test_ep02a.py`，共 11 个测试）**：
  1. 新增第二个 `@agent.tool_plain` 工具 `find_free_time(day, minutes)`，复用 `await list_events(day, day)`，返回当天 9:00–18:00 之间长度 ≥ `minutes` 分钟的空闲 `Slot(start, end)`（忽略全天事件）；
  2. 在 `list_events` 中校验 `end < start` 或跨度超过 31 天时抛出 `ModelRetry`；
  3. 真机运行时在 `assistant/.env` 补上 `CALENDAR_ICS_URL=<YOUR_SECRET_ICAL_URL>`。
