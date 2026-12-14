---
name: ep01b-telegram-polling
description: Pydantic AI 常驻助理课程第 1b 集通俗学习笔记：用大白话+时序图+时间轴讲透 Telegram 长轮询（30s/40s 超时）、队列与 offset 签收机制、38 行异步代码逐行符号拆解及视频三大实操实验。
tags: [pydantic-ai, telegram, long-polling, async, httpx, queue, study-notes]
updated: 2026-12-03
source: Antigravity
---

# Pydantic AI 第 1b 集笔记：把它接到 Telegram 上

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep01b](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b)（前序笔记：[[ep01a-typed-result]]）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（参考状态 `assistant/history/bot_ep01b.py`，测试替身 `assistant/tests/fake_telegram.py`）

---

## 一、一句话看懂 1b 在干嘛

[[ep01a-typed-result]] 结束时，`bot.py` 只是一个“跑完一句话就退出”的一次性脚本。

1b 的目标很简单：**把 1a 的大脑装进一个“24 小时值班室”，用 `httpx` 直接连上 Telegram（不依赖第三方机器人库），让你用手机随时发消息、收回复。**  
最省心的是：1a 写的 `Reply`、`agent`、`now()` **一行都没改**，只是在外面套了一层收发壳。

---

## 二、先分清 3 个角色：消息到底是谁发给谁的？

初学最容易把“Telegram 服务器”和“自己电脑跑的 `bot.py`”混为一谈，看下面这张时序图就彻底分清了：

```mermaid
sequenceDiagram
    participant U as 你的手机 (Telegram App)
    participant T as Telegram 服务器 (快递驿站)
    participant B as 你电脑里的 bot.py (机器人程序)
    participant G as Gemini 大模型 (大脑)

    U->>T: 1. 发消息：提醒我明天找牙医
    Note over T: 放入待取件队列，贴上流水号 update_id=500

    B->>T: 2. getUpdates(offset=0, timeout=30) 有新快递吗？
    T-->>B: 3. 返回 500 号消息（此时驿站队列里还没删！）

    B->>G: 4. await agent.run("提醒我明天找牙医")
    G-->>B: 5. 返回强类型 Reply 对象

    B->>T: 6. sendMessage(chat_id=111, text=Reply.text)
    T-->>U: 7. 手机收到回复

    B->>T: 8. getUpdates(offset=501, timeout=30) 500号办完了，要501以后的
    Note over T: 看到 offset=501 大于 500，把 500 号从待取件队列清除 ✓
```

---

## 三、三大核心概念大白话（本次学习重点攻克）

### 1. 长轮询（Long Polling）：`timeout=30` 与 `timeout=40` 到底谁在等？

* **两边谁都不会“休息”！** 30 秒和 40 秒是**第 0 秒同时启动的两个闹钟**，不是 30+40=70 秒：
  * **`timeout=30`（给 Telegram 的指令）**：没有新消息就帮我守着，**最多 30 秒**；如果第 5 秒来了消息就**立刻返回**（不等满 30 秒）；如果 30 秒没人找我就回个空列表 `[]`，我的 `while True` 会立刻发起下一轮。
  * **`timeout=40`（自己电脑 `httpx` 的最大耐心）**：比 30 秒多留 10 秒给网络延迟，正常情况下永远不会触发；只有真断网卡死超过 40 秒才会报错断开。如果设得比 30 秒短（如 20 秒），自己会先没耐心报 `ReadTimeout`。

```svg
<svg viewBox="0 0 720 322" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <rect x="0" y="0" width="720" height="296" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">长轮询双闹钟时间轴对比</text>
  <text x="706" y="26" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">getUpdates(30s) · httpx(40s)</text>

  <!-- 场景 A（焦点：正常秒回） -->
  <rect x="14" y="42" width="692" height="74" rx="6" fill="#ffffff" stroke="#1d6b52" stroke-width="1.2" />
  <text x="28" y="64" font-size="12.5" font-weight="600" fill="#1d6b52">场景 A：第 5 秒来了新消息（立刻返回，不等满 30 秒）</text>
  <line x1="28" y1="84" x2="508" y2="84" stroke="#c9d3cd" stroke-width="1" />
  <line x1="28" y1="84" x2="88" y2="84" stroke="#1d6b52" stroke-width="3" />
  <line x1="28" y1="78" x2="28" y2="90" stroke="#1d6b52" stroke-width="1.5" />
  <line x1="88" y1="78" x2="88" y2="90" stroke="#1d6b52" stroke-width="1.5" />
  <line x1="388" y1="80" x2="388" y2="88" stroke="#c9d3cd" stroke-width="1" />
  <line x1="508" y1="80" x2="508" y2="88" stroke="#c9d3cd" stroke-width="1" />
  <text x="28" y="104" font-size="11" fill="#56625b">0s 拨通</text>
  <text x="88" y="104" font-size="11" fill="#1d6b52">5s 消息到达 → 秒回并处理 → 立刻开启下一轮</text>

  <!-- 场景 B（正常空返） -->
  <rect x="14" y="126" width="692" height="74" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="148" font-size="12.5" font-weight="600" fill="#17211c">场景 B：30 秒没人发消息（回空列表 [] 后立刻重拨，1 分钟仅 2 次请求）</text>
  <line x1="28" y1="168" x2="388" y2="168" stroke="#17211c" stroke-width="3" />
  <line x1="388" y1="168" x2="508" y2="168" stroke="#56625b" stroke-width="1.4" stroke-dasharray="4 3" />
  <line x1="28" y1="162" x2="28" y2="174" stroke="#17211c" stroke-width="1.5" />
  <line x1="388" y1="162" x2="388" y2="174" stroke="#17211c" stroke-width="1.5" />
  <line x1="508" y1="162" x2="508" y2="174" stroke="#56625b" stroke-width="1.2" />
  <text x="28" y="188" font-size="11" fill="#56625b">0s 双闹钟同启</text>
  <text x="318" y="188" font-size="11" fill="#17211c">30s 回 [] 立刻重拨</text>
  <text x="508" y="188" font-size="11" fill="#56625b">40s httpx 兜底（未触发）</text>

  <!-- 反例（客户端超时过短） -->
  <rect x="14" y="210" width="692" height="74" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="232" font-size="12.5" font-weight="600" fill="#b42318">反例：把 httpx 超时设成 20s（小于 30s），客户端先急眼报错</text>
  <line x1="28" y1="252" x2="268" y2="252" stroke="#b42318" stroke-width="3" />
  <line x1="268" y1="252" x2="388" y2="252" stroke="#8a4b12" stroke-width="1.4" stroke-dasharray="4 3" />
  <line x1="28" y1="246" x2="28" y2="258" stroke="#b42318" stroke-width="1.5" />
  <line x1="268" y1="246" x2="268" y2="258" stroke="#b42318" stroke-width="1.5" />
  <line x1="388" y1="246" x2="388" y2="258" stroke="#8a4b12" stroke-width="1.2" />
  <text x="28" y="272" font-size="11" fill="#56625b">0s 拨通</text>
  <text x="180" y="272" font-size="11" fill="#b42318">20s 报 ReadTimeout 崩溃</text>
  <text x="388" y="272" font-size="11" fill="#8a4b12">30s 服务器原本还在守着</text>

  <text x="0" y="316" font-size="11" fill="#56625b">原则：客户端 httpx 超时必须大于 getUpdates 的 timeout（通常多留 10 秒吸收网络抖动）。</text>
</svg>
```

### 2. 队列（Queue）是什么？为什么程序里非要有它？

* **本质**：就是日常生活里的 **“排队”**（先进先出 FIFO，先来先服务，不插队）。
* **三大核心应用场景**：
  1. **忙不过来当等候区（削峰缓冲）**：1 秒连发 3 条消息，大模型思考慢，队列把它们排成 `#500 → #501 → #502` 挨个处理不挤崩（同理：双十一秒杀、12306 抢票）。
  2. **关机断网当暂存箱（防丢件）**：电脑关机时你发消息，Telegram 队列先替你存着（最多 24 小时），开机重启立刻补处理。
  3. **保顺序**：先发“记提醒”再发“改四点”，保证处理顺序不乱。
* **知识迁移**：后端常听到的 **Kafka、RabbitMQ、Redis 队列**，本质都是这种“排队 + 缓冲 + 签收防丢”的超级加强版。

### 3. `offset` 是 Telegram 官方原生机制，千万分清“三本账”

* **官方规则（[2:12 邮局柜台玩具例子](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=132)）**：队列里有 `7、8、9` 三条消息，问 `offset=7` 拿走它们**并不会删掉**；只有下一次带着更大的 `offset=10` 再来问，Telegram 才认定“10 以下全处理完了”并从队列清除（防止程序刚领走消息还没回复就断电丢消息）。
* **易混点澄清——“清除队列” ≠ “忘记聊天记录”**：

| 三本完全不同的账 | 相当于什么？ | `offset` 确认清除后怎样？ |
|---|---|---|
| **1. Telegram 的 `getUpdates` 队列** | 驿站的“未取件货架” / 外卖“待配送列表” | **会清除**，防止同一条消息被反复取走当复读机。 |
| **2. 你手机上的 Telegram 聊天界面** | 聊天窗口历史 | **完全不受影响**，消息一直都在。 |
| **3. 大模型记不记得上一句话** | `bot.py` 传给大模型的备忘录 | **与 Telegram 无关**！1b 失忆是因为 `bot.py` 没把历史消息传给 `agent.run()`（第 3 集解决）。 |

---

## 四、1b 新增的 38 行代码：零基础逐段精讲

### 第 1 段：3 个“俄罗斯套娃”类（用 Pydantic 拆 Telegram 的嵌套 JSON）
```python
class Chat(BaseModel):
    id: int                        # 聊天房间号（回信靠它）

class Message(BaseModel):
    chat: Chat                     # 属于哪个房间
    text: str | None = None        # 文字（贴纸/图片没文字，允许为空）

class Update(BaseModel):
    update_id: int                 # 递增流水号（靠它挪 offset）
    message: Message | None = None # 有些事件不是普通消息，允许为空
```
* **呼应 1a**：1a 用 Pydantic 管**大模型吐出的数据**；1b 用 Pydantic 管**Telegram 发来的数据**（多余的几十个杂项字段 Pydantic 会自动忽略）。

### 第 2 段：通用跑腿函数 `call`
```python
async def call(telegram: httpx.AsyncClient, method: str, **params: Any) -> Any:
    response = await telegram.post(method, json=params)
    response.raise_for_status()
    return response.json()['result']
```
* 冒号后的 `httpx.AsyncClient`、`str` 和 `-> Any` 都是**类型标签**（给人和编辑器看的说明书）。
* **`**params`（双星号打包）**：把调用时额外传入的所有 `键=值` 自动打包成字典。例如 `call(telegram, 'getUpdates', offset=0, timeout=30)` 会把 `params` 打包成 `{'offset': 0, 'timeout': 30}`；收消息和发消息因此能共用同一个 `call`。
* `response.raise_for_status()`：遇到 400/404/500 等错误状态码立刻报错不装没事。
* `response.json()['result']`：Telegram 返回格式固定为 `{"ok": true, "result": ...}`，这里只抠出 `'result'`。

### 第 3 段：值班一轮的核心 `poll_once`
```python
async def poll_once(telegram: httpx.AsyncClient, offset: int) -> int:
    for raw in await call(telegram, 'getUpdates', offset=offset, timeout=30):
        update = Update.model_validate(raw)      # 把脏乱 JSON 字典体检洗成 Update 对象
        offset = update.update_id + 1            # 书签立刻后移一格
        if update.message and update.message.text:  # 先判 message 存在再判 text，防 None.text 报错
            result = await agent.run(update.message.text)
            await call(telegram, 'sendMessage', chat_id=update.message.chat.id, text=result.output.text)
    return offset
```
* **为什么单独拆出 `poll_once`？** 为了写单元测试！没法测试永不结束的 `while True`，拆出单轮函数后，就能配合 `fake_telegram.py` 不用 token 也不联网直接测试。
* **为什么从 1a 的 `run_sync` 改成 `await agent.run`？（[6:35](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=395)）**：`main()` 已经在 `asyncio.run` 的事件循环里跑着了，此时调用 `run_sync` 会试图再启循环直接报错。
* **为什么每次运行都“失忆”？**：`agent` 对象只存配置、不存聊天记录；每次 `agent.run()` 内部拷贝 `message_history` 时我们没传，因此都从空列表 `[]` 开始，取完 `result.output.text` 就把 `result` 丢了。

### 第 4 段：开机总开关 `main`
```python
async def main() -> None:
    url = f'https://api.telegram.org/bot{os.environ["TELEGRAM_BOT_TOKEN"]}/'
    async with httpx.AsyncClient(base_url=url, timeout=40) as telegram:
        offset = 0
        while True:
            offset = await poll_once(telegram, offset)


if __name__ == '__main__':
    asyncio.run(main())
```
* `f'...'`：把大括号里的变量填进字符串；`os.environ["TELEGRAM_BOT_TOKEN"]` 从环境变量（`.env`）读密钥，绝不写死进代码。
* `async with ... as telegram`：“借工具自动归还”，整个生命周期复用同一个 HTTP 客户端连接并设好 `base_url` 和 `timeout=40`。
* `if __name__ == '__main__':`：只有直接运行 `bot.py` 才启动死循环；被测试文件 `import` 时不会误启动。
* ⚠️ **安全提醒**：`httpx` 报错信息会打印包含 `<YOUR_TELEGRAM_BOT_TOKEN>` 的完整请求地址，**切勿未经检查就公开粘贴 traceback**；万一泄露立刻找 `@BotFather` 发 `/revoke`。

---

## 五、视频里的 3 个真实实验 & 两个作业漏洞

### 三大验证实验
1. **删掉 `offset = update.update_id + 1`**（[9:10](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=550)）：发一条消息后机器人变烧钱复读机，每轮都被 Telegram 发回同一条旧消息，连续回答直到被强停。
2. **追问“改成下午四点吧”**（[10:02](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=602)）：第二次请求里没有“牙医”，模型完全失忆（多轮记忆留待第 3 集）。
3. **关机时发“你还在吗？”，再重启**（[12:15](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=735)）：虽然新进程 `offset=0`，但重启后立刻回答——因为收件箱在 Telegram 服务器上，24 小时内关机不会漏消息。

### 留给 1b 作业修补的 2 个漏洞
1. **无权限隔离**：任何人找到机器人都能消耗你的 API key（需加 `OWNER_ID` 过滤，注意跳过陌生人消息时 `offset` 仍需前移）。
2. **无异常兜底**：`agent.run()` 一旦抛异常（如模型两次校验失败或 Gemini 临时不可用），循环直接崩溃，重启后因未发新 `offset` 确认，同一条坏消息会回来把机器人再次毒死。

---

## 六、考前 3 句话速记 + 视频 7 站直达

1. **机器人就是不停提问的循环**：消息排队存在 Telegram 服务器上，靠长轮询 `getUpdates(timeout=30)` 守着收。
2. **`offset` 是机器人唯一的状态**：既指明从哪条读起，发回去又等于签收确认旧消息。
3. **每条消息都是一次全新的 `agent.run`**：`agent` 只存配置不存记忆，除非显式传历史，否则每轮从空开始。

**视频章节速查**：
[3:06 第1站 main循环](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=186) ·
[4:02 第2站 会等的提问](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=242) ·
[5:05 第3站 真实JSON](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=305) ·
[5:47 第4站 JSON变Update](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=347) ·
[6:35 第5站 全新运行](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=395) ·
[7:39 第6站 发回Reply.text](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=459) ·
[8:15 第7站 offset确认](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=495) ·
[11:08 跳过了什么(Webhook/双开/串行)](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01b?t=668)
