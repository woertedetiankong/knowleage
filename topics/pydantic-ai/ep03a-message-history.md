---
name: ep03a-message-history
description: Pydantic AI 常驻助理第 3a 集通俗学习笔记：用“金鱼记忆小本本”与 6 站全链路讲透多轮对话（message_history / all_messages / new_messages）、5 行核心改动、为什么 searches() 必须用 new_messages() 不翻旧账、相邻 ModelRequest 合并导致 10+5=14 条的真相，以及跨天对话时间失忆坑与 /new 作业。
tags: [pydantic-ai, message-history, multi-turn, conversation, token-cost, timestamp, study-notes]
updated: 2026-12-11
source: Antigravity
---

# Pydantic AI 第 3a 集笔记：接着聊（多轮对话与消息历史）

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep03a](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a)（前序笔记：[[ep01a-typed-result]]、[[ep01b-telegram-polling]]、[[ep02a-calendar-tool]]、[[ep02b-email-and-deps]]、[[ep02c-web-search]]）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（本集代码 [`assistant/history/bot_ep03a.py`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assistant/history/bot_ep03a.py)、作业 [`assignments/ep03a.zh.md`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assignments/ep03a.zh.md)）

---

## 一、开场翻车现场：没有“记忆本”的机器人有多疯？

在 [视频 00:24](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=24) 里，你先对机器人说：**“明天下午三点提醒我给牙医打电话。”**，接着像对真人一样追问：**“改成下午四点吧。”**（Make it 4pm instead.）

- **没有记忆本（2c 结尾）**：机器人完全忘了上一句，对着“它”满世界乱翻邮件、日历、甚至上网搜自己的系统指令和收件箱人名——硬生生耗了 **326 秒**（中间卡死 2 分钟重来，成功那次用了 **9 次请求、154 秒、7,991 个输入 token**），最后随口回了句闲聊，提醒压根没改！
- **加上 3a 的 5 行代码**：只用 **1 次请求、4 秒**，精准把明天给牙医打电话的提醒改到了下午 4:00！

```svg
<svg viewBox="0 0 820 245" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="245" rx="12" fill="#f8fafc"/>

  <!-- 左卡：2c 失忆翻车 -->
  <rect x="20" y="16" width="378" height="212" rx="10" fill="#ffffff" stroke="#ef4444" stroke-width="1.8"/>
  <text x="36" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#dc2626">2c 失忆机器人：收到“改成四点吧”</text>
  <rect x="34" y="56" width="350" height="92" rx="8" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.3"/>
  <text x="46" y="78" font-family="sans-serif" font-size="11.5" fill="#7f1d1d">请求里只有 1 条消息：“Make it 4pm instead.”</text>
  <text x="46" y="98" font-family="sans-serif" font-size="11.5" fill="#7f1d1d">找不到“它”是谁 → 疯狂翻邮件、翻日历、甚至</text>
  <text x="46" y="118" font-family="sans-serif" font-size="11.5" fill="#7f1d1d">上网搜自己的指令与收件箱人名……</text>
  <text x="46" y="138" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#dc2626">最后瞎回一句闲聊，牙医提醒纹丝不动！</text>
  <text x="36" y="176" font-family="sans-serif" font-size="12" font-weight="bold" fill="#b91c1c">耗时：326 秒（给出回复那次 9 请求 / 154s）</text>
  <text x="36" y="200" font-family="sans-serif" font-size="12" fill="#7f1d1d">末次输入膨胀到：7,991 tokens</text>

  <!-- 右卡：3a 加上记忆本 -->
  <rect x="422" y="16" width="378" height="212" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="438" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#047857">3a 记忆本机器人：加了 5 行代码之后</text>
  <rect x="436" y="56" width="350" height="92" rx="8" fill="#f0fdf4" stroke="#86efac" stroke-width="1.3"/>
  <text x="448" y="78" font-family="sans-serif" font-size="11.5" fill="#065f46">请求里打包带齐全部 4 条消息（上一轮牙医提醒 +</text>
  <text x="448" y="98" font-family="sans-serif" font-size="11.5" fill="#065f46">模型回复 + 收尾回执 + “Make it 4pm instead.”）</text>
  <text x="448" y="118" font-family="sans-serif" font-size="11.5" fill="#065f46">秒懂“它”就是明天 3 点的牙医提醒！</text>
  <text x="448" y="138" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">直接调用 final_result 把提醒改成下午 4:00 ✓</text>
  <text x="438" y="176" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">耗时：仅 1 次请求、4 秒搞定！</text>
  <text x="438" y="200" font-family="sans-serif" font-size="12" fill="#065f46">输入 token：仅从 561 涨到 937 tokens</text>
</svg>
```

---

## 二、一句话看懂机制 + 6 站全链路时序

**核心真相**（[视频 01:48](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=108)）：**大模型两次请求之间什么都不记得！** 所谓“接着聊”，是你的 `bot.py` 自己用字典 `histories` 按聊天 ID 存下每轮消息列表，每次问模型时**把整个列表全塞进去**，答完再把更长的列表存起来。

> **呼应 [[ep02a-calendar-tool]] 的“第 5 条消息括号配对”伏笔**：第 1 轮结束时框架专门在末尾补了第 3 条 `"Final result processed."` 关上右括号，正是为了今天第 2 轮能无缝把历史递进去接着聊！

```mermaid
sequenceDiagram
    participant U as "你的手机 (Telegram)"
    participant B as "poll_once() + histories 字典"
    participant P as "Pydantic AI (agent.run)"
    participant G as "Gemini 大模型 (失忆大脑)"

    Note over B: 第 1 轮结束时，histories[chat_id] 已存 3 条：<br/>#1 明天三点找牙医 / #2 final_result(3点) / #3 Final result processed.

    U->>B: 1. 发来追问："改成下午四点吧。"
    B->>P: 2. 【第 1 站】agent.run(msg, message_history=histories.get(chat_id))
    Note over P: 【第 2 站】先把传入的 3 条列表浅拷贝一份副本！(防中途报错污染旧历史)<br/>同时记下刻度 new_message_index = 3
    Note over P: 【第 3 站】UserPromptNode 整理旧历史，再把新消息包成第 4 条 ModelRequest

    P->>G: 3. 【第 4 站】盖上 run_id + 同一 conversation_id，重跑 now()，<br/>打包全部 4 条发给 Google (561 → 937 tokens)
    G-->>P: 4. 【第 5 站】返回 #5: final_result(提醒: 明天 4 点找牙医)
    Note over P: CallToolsNode 校验 Reply，并补上 #6: "Final result processed."<br/>副本列表共 6 条！

    P-->>B: 5. 返回 result
    Note over B: 【第 6 站】① histories[chat_id] = result.all_messages() (存下 6 条)<br/>② searches(result.new_messages()) (只看本轮新增查搜索词)
    B-->>U: 6. 发送回复："已更新提醒为明天下午 4:00" (1 次请求 / 4 秒)
```

---

## 三、`bot_ep03a.py` 的 5 行核心改动（修改前后完整对比）+ 三件套分工

相比 2c 作业完成版，整个 3a 机器人代码**只动了 5 处**（[视频 02:52](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=172)）。

### 1. 一眼看清只改了哪 5 行（`diff` 红删绿增视图）

```diff
- async def poll_once(telegram: httpx.AsyncClient, offset: int, deps: Deps) -> int:
+ async def poll_once(telegram: httpx.AsyncClient, offset: int, deps: Deps, histories: dict[int, list[ModelMessage]]) -> int:
      for raw in await call(telegram, 'getUpdates', offset=offset, timeout=30):
          update = Update.model_validate(raw)
          offset = update.update_id + 1
          message = update.message
          if not (message and message.text):
              continue
          if OWNER_ID is not None and message.chat.id != OWNER_ID:
              continue
          try:
-             result = await agent.run(message.text, deps=deps)
+             result = await agent.run(message.text, deps=deps, message_history=histories.get(message.chat.id))
+             histories[message.chat.id] = result.all_messages()
              text = result.output.text
              if found := searches(result.new_messages()):
                  text += '\n\nSearched: ' + '; '.join(found)
          except Exception as error:
              print(f'run failed: {type(error).__name__}')
              text = 'Sorry, that one failed. Please send it again.'
          await call(telegram, 'sendMessage', chat_id=message.chat.id, text=text)
      return offset


  async def main() -> None:
      ...
      async with httpx.AsyncClient(base_url=url, timeout=40) as telegram, httpx.AsyncClient(timeout=20) as http:
          deps = Deps(http=http, calendar_url=calendar_url, mailbox=mailbox, tz=tz, web_search=web_search == 'on')
+         histories: dict[int, list[ModelMessage]] = {}
          offset = 0
          while True:
-             offset = await poll_once(telegram, offset, deps)
+             offset = await poll_once(telegram, offset, deps, histories)
```

### 2. 修改前 vs 修改后 完整代码对照

**修改前（2c 作业完成后：每次 `agent.run` 都是失忆新对话）**：

```python
async def poll_once(telegram: httpx.AsyncClient, offset: int, deps: Deps) -> int:
    for raw in await call(telegram, 'getUpdates', offset=offset, timeout=30):
        update = Update.model_validate(raw)
        offset = update.update_id + 1
        message = update.message
        if not (message and message.text):
            continue
        if OWNER_ID is not None and message.chat.id != OWNER_ID:
            continue
        try:
            result = await agent.run(message.text, deps=deps)
            text = result.output.text
            if found := searches(result.new_messages()):
                text += '\n\nSearched: ' + '; '.join(found)
        except Exception as error:
            print(f'run failed: {type(error).__name__}')
            text = 'Sorry, that one failed. Please send it again.'
        await call(telegram, 'sendMessage', chat_id=message.chat.id, text=text)
    return offset


async def main() -> None:
    ...
    async with httpx.AsyncClient(base_url=url, timeout=40) as telegram, httpx.AsyncClient(timeout=20) as http:
        deps = Deps(http=http, calendar_url=calendar_url, mailbox=mailbox, tz=tz, web_search=web_search == 'on')
        offset = 0
        while True:
            offset = await poll_once(telegram, offset, deps)
```

**修改后（3a 版：加上 `histories` 记事本，实现“接着聊”）**：

```python
# 改动 ②：poll_once 多收一个参数 histories
async def poll_once(
    telegram: httpx.AsyncClient,
    offset: int,
    deps: Deps,
    histories: dict[int, list[ModelMessage]],
) -> int:
    for raw in await call(telegram, 'getUpdates', offset=offset, timeout=30):
        update = Update.model_validate(raw)
        offset = update.update_id + 1
        message = update.message
        if not (message and message.text):
            continue
        if OWNER_ID is not None and message.chat.id != OWNER_ID:
            continue
        try:
            # 改动 ③：进门用 .get() 取该聊天的旧列表（首次聊天没记录时返回 None，绝不报 KeyError！）
            result = await agent.run(
                message.text,
                deps=deps,
                message_history=histories.get(message.chat.id),
            )
            # 改动 ④：出门只有成功才把“旧+新”整本写回（报错跳进 except 时不会污染老历史！）
            histories[message.chat.id] = result.all_messages()
            text = result.output.text
            # （2c 作业原本就用 new_messages()，刚好天然避免翻旧账）
            if found := searches(result.new_messages()):
                text += '\n\nSearched: ' + '; '.join(found)
        except Exception as error:
            print(f'run failed: {type(error).__name__}')
            text = 'Sorry, that one failed. Please send it again.'
        await call(telegram, 'sendMessage', chat_id=message.chat.id, text=text)
    return offset


async def main() -> None:
    ...
    async with httpx.AsyncClient(base_url=url, timeout=40) as telegram, httpx.AsyncClient(timeout=20) as http:
        deps = Deps(http=http, calendar_url=calendar_url, mailbox=mailbox, tz=tz, web_search=web_search == 'on')
        # 改动 ①：开机时在 while True 外面新建空字典（放外面才不会每次循环被清空；目前仅存内存，3b 改存 SQLite）
        histories: dict[int, list[ModelMessage]] = {}
        offset = 0
        while True:
            # 改动 ⑤：每次轮询都把 histories 传给 poll_once
            offset = await poll_once(telegram, offset, deps, histories)
```

> **4 步接力路线**：`main()` 在 `while True:` 外建空字典 `histories = {}` → 每轮传给 `poll_once(..., histories)` → 调 `agent.run` 前用 `.get(chat_id)` 取出旧历史 → 成功后用 `result.all_messages()` 写回变长的新历史。

### 本次学习重点答疑：`all_messages()` vs `new_messages()` —— 为什么查搜索词必须用 `new_messages()`？

1. **所有消息都经过同一个 `poll_once()` 统一安检口**：因为课程是“滚雪球造同一个机器人”（3a 依然带着 2c 的联网搜索功能），每次 `agent.run` 完都会顺手检查 `searches(result.new_messages())`——如果这轮像“改牙医提醒”一样**没上网搜索**，就返回空列表 `[]`，直接跳过、什么也不贴；
2. **如果错写成 `searches(result.all_messages())` 就会“翻旧账社死”**：只要第 1 轮问过一次联网问题（比如查湖人比分），以后第 2、3、4 轮哪怕只闲聊设提醒，每条回复尾巴都会把第 1 轮搜过的词反复贴一遍！

```svg
<svg viewBox="0 0 820 278" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="278" rx="12" fill="#f8fafc"/>

  <!-- 顶部场景条 -->
  <rect x="20" y="14" width="780" height="54" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="36" y="36" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1e293b">场景：第 1 轮问“湖人昨晚赢了吗？”（上网搜了 Lakers） → 第 2 轮说“明晚 3 点提醒看回放”（没搜网）</text>
  <text x="36" y="56" font-family="sans-serif" font-size="11.5" fill="#475569">第 2 轮运行结束后，result 提供两个截然不同的切片视角：</text>

  <!-- 左卡：all_messages() -->
  <rect x="20" y="84" width="378" height="178" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="36" y="110" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1d4ed8">result.all_messages()（整本大账：旧 + 新）</text>
  <rect x="34" y="124" width="350" height="44" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
  <text x="44" y="143" font-family="sans-serif" font-size="11.5" fill="#1e3a8a">包含：[第 1 轮全部消息(含 Lakers 搜索) + 第 2 轮消息]</text>
  <text x="44" y="160" font-family="sans-serif" font-size="11" fill="#3b82f6">正确用途：存回 histories[chat_id]，把记忆延续到下一轮 ✓</text>

  <rect x="34" y="178" width="350" height="70" rx="6" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
  <text x="44" y="198" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#dc2626">✗ 千万别丢给 searches()！否则翻旧账社死：</text>
  <text x="44" y="218" font-family="sans-serif" font-size="11" fill="#7f1d1d">“好的，已设好提醒！”</text>
  <text x="44" y="236" font-family="monospace" font-size="10.5" fill="#dc2626">Searched: Lakers game last night  ← 每轮都挂着！</text>

  <!-- 右卡：new_messages() -->
  <rect x="422" y="84" width="378" height="178" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="438" y="110" font-family="sans-serif" font-size="13" font-weight="bold" fill="#047857">result.new_messages()（只切本轮新增）</text>
  <rect x="436" y="124" width="350" height="44" rx="6" fill="#f0fdf4" stroke="#86efac" stroke-width="1.2"/>
  <text x="446" y="143" font-family="sans-serif" font-size="11.5" fill="#065f46">按整理后的 new_message_index 切出：[只有第 2 轮消息]</text>
  <text x="446" y="160" font-family="sans-serif" font-size="11" fill="#047857">正确用途：传给 searches()，只检查刚刚这一轮有没有搜网 ✓</text>

  <rect x="436" y="178" width="350" height="70" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
  <text x="446" y="198" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">✓ 本轮没搜网 → 返回空列表 []，干净跳过：</text>
  <text x="446" y="218" font-family="sans-serif" font-size="11.5" fill="#065f46">“好的，已设好明天 3 点提醒！”（尾巴清爽不贴旧账）</text>
  <text x="446" y="238" font-family="sans-serif" font-size="11" fill="#047857">如果本轮确实搜网了，才只展示本轮的新搜索词。</text>
</svg>
```

---

## 四、课程后半段揭示的 3 个深度规律与大坑

### 1. 工具结果也在历史里：追问省请求，但 Token 滚雪球（[视频 07:16](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=436)）

连续问 5 句日历问题时，前面查回来的日历结果（`ToolReturnPart`）全都留在记忆本里，所以第 4 句问 **“这两天哪天更忙？”** 时，机器人 **0 次重读日历、只花 1 次请求** 直接对比作答！

```mermaid
flowchart TD
    M1["第 1 句：明天有啥安排？<br/>(查日历 → 5 条消息 | 556 tokens)"] --> M2["第 2 句：后天呢？<br/>(查日历 → 10 条消息)"]
    M2 --> M3["第 3 句：那天下午 2 点有空吗？<br/>(→ 14 条消息，不是 15！)"]
    M3 --> M4["第 4 句：这两天哪天更忙？<br/>★ 0 次读日历！1 次请求直接翻旧工具结果答出！(16 条)"]
    M4 --> M5["第 5 句：我问你的第一件事是什么？<br/>(→ 18 条消息 | 2,654 tokens)"]
    M5 --> CMP["对比无记忆机器人：<br/>总请求骤降 27 → 8 次 ✓<br/>代价：单次输入从 556 滚到 2,654 tokens ⚠"]
```

### 2. 为什么 10 条旧消息 + 5 条新消息 = **14 条** 而不是 15 条？（[视频 08:26](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=506)）

上一轮末尾的回执是 `ModelRequest`，新一轮用户的提问也是 `ModelRequest`。很多模型服务商**不允许两个 `ModelRequest` 紧挨着出现**，所以第 3 站整理历史（`_clean_message_history`）时会把相邻两个 `ModelRequest` **合并成 1 条**！

```svg
<svg viewBox="0 0 820 262" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="262" rx="12" fill="#f8fafc"/>
  <text x="24" y="30" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1e293b">算术揭秘：为什么 10 条旧消息 + 5 条新消息，存下来只有 14 条？</text>

  <!-- 上半部：合并前 -->
  <rect x="20" y="46" width="230" height="74" rx="8" fill="#ffffff" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="34" y="70" font-family="sans-serif" font-size="12" font-weight="bold" fill="#475569">旧消息 #1 ~ #9</text>
  <text x="34" y="92" font-family="sans-serif" font-size="11.5" fill="#64748b">（前两轮问答与工具记录）</text>

  <rect x="264" y="46" width="248" height="74" rx="8" fill="#fffbeb" stroke="#f59e0b" stroke-width="1.8"/>
  <text x="278" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#b45309">旧消息 #10（ModelRequest）</text>
  <text x="278" y="88" font-family="monospace" font-size="11" fill="#78350f">ToolReturnPart:</text>
  <text x="278" y="106" font-family="monospace" font-size="10.5" fill="#78350f">"Final result processed."</text>

  <rect x="526" y="46" width="274" height="74" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="540" y="68" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">新消息第 1 条（也是 ModelRequest!）</text>
  <text x="540" y="88" font-family="monospace" font-size="11" fill="#1e3a8a">UserPromptPart:</text>
  <text x="540" y="106" font-family="sans-serif" font-size="11" fill="#1e3a8a">"那天下午两点有空吗？"</text>

  <!-- 合并箭头 -->
  <path d="M388 120 L388 144 L520 144 L520 156" stroke="#ef4444" stroke-width="2" fill="none"/>
  <path d="M660 120 L660 144 L520 144" stroke="#ef4444" stroke-width="2" fill="none"/>
  <text x="272" y="140" font-family="sans-serif" font-size="11" font-weight="bold" fill="#dc2626">第 3 站 _clean_message_history 合并相邻请求！</text>

  <!-- 下半部：合并后 -->
  <rect x="20" y="160" width="230" height="82" rx="8" fill="#ffffff" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="34" y="196" font-family="sans-serif" font-size="12" font-weight="bold" fill="#475569">旧消息 #1 ~ #9（9 条）</text>

  <rect x="264" y="160" width="380" height="82" rx="8" fill="#f0fdf4" stroke="#10b981" stroke-width="1.8"/>
  <text x="278" y="182" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">合体成 1 条 ModelRequest（含 2 个 parts）</text>
  <text x="278" y="204" font-family="monospace" font-size="10.5" fill="#065f46">1) ToolReturnPart("Final result processed.")</text>
  <text x="278" y="224" font-family="monospace" font-size="10.5" fill="#065f46">2) UserPromptPart("那天下午两点有空吗？")</text>

  <rect x="658" y="160" width="142" height="82" rx="8" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.5"/>
  <text x="670" y="188" font-family="sans-serif" font-size="12" font-weight="bold" fill="#6d28d9">本轮剩余 4 条</text>
  <text x="670" y="212" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">9 + 1 + 4 = 14！</text>
  <text x="670" y="230" font-family="sans-serif" font-size="10.5" fill="#64748b">勿手算，信 new_messages</text>
</svg>
```

### 3. 跨天聊天的“时间失忆坑”（[视频 09:07](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=547)）

每次请求只发送**最新一份** `instructions`（即 `now()` 算出的**今天**时间），历史消息本身不带时间戳：

```mermaid
flowchart TD
    A["昨天 (周四 15:00) 发：提醒我明天下午三点找牙医<br/>今天 (周五 09:30) 追问：改成四点吧"] --> B{"老消息有没有盖时间戳？"}
    B -->|"没盖戳 (视频原版)"| C["模型只看到最新 now()=周五<br/>误以为“明天”是今天说的 → 实测 4 次错 2 次 (改到周六！)"]
    B -->|"盖上戳 (作业第 2 部分)"| D["每条消息前加 [Thursday 2026-12-03 15:00] ...<br/>并在 instructions 说明方括号含义 → 实测 4 次全对 ✓"]
```

---

## 五、本集 3 条黄金要点 & 3a 作业速览

- **3 条核心结论**（[视频 10:17](https://buildautonomy.dev/zh/courses/pydantic-ai/ep03a?t=617)）：
  1. **模型什么都不留**：对话就是你保存在本地的消息列表，每次请求全量重传。
  2. **进出三件套**：`message_history` 进（内部拷贝防破坏），`all_messages()` 出并存起来，`new_messages()` 用来可靠截取本轮新增。
  3. **工具结果也在列表里**：追问省掉大量重复工具调用，但输入 token 会随对话变长滚雪球。
- **动手作业（`uv run pytest tests/test_ep03a.py`，共 16 个测试）**：
  1. **`/new` 命令**：在 `poll_once` 里检查主人身份后、运行 `agent` 之前直接拦截 `/new`（**不发给模型、不花钱**），清空该聊天的 `histories` 并回复确认（陌生人发 `/new` 忽略，`"What does /new do?"` 照常交模型）；
  2. **每条消息盖时间戳**：给 `Message` 加 Telegram 自带的 `date: datetime` 字段，写 `stamped(message, deps.tz)` 在正文前加上 `[星期 年-月-日 时:分] `，并在 `Agent` 的 `instructions` 里告诉模型方括号是发送时间。
- **下一集预告（3b）**：目前 `histories` 只在内存里，重启就会全忘；下一集把对话历史持久化存进 **SQLite**！
