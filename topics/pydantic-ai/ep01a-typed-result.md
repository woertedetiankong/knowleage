---
name: ep01a-typed-result
description: Pydantic AI 常驻助理课程第 1a 集通俗学习笔记：用大白话、流程图与 32 行代码逐行解析强类型输出（output_type）、final_result 伪装函数调用与自动校验重试，适合基础薄弱时反复回顾。
tags: [pydantic-ai, structured-output, agent, python, study-notes]
updated: 2026-12-02
source: Antigravity
---

# Pydantic AI 第 1a 集笔记：一条消息进，一个带类型的结果出

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep01a](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a)（源码固定在 `pydantic-ai v2.71.0`）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（起始标签 `ep01a-start`，参考状态 `assistant/history/bot_ep01a.py`）

---

## 一、一句话看懂这集在解决什么痛点

假设用户对私人助理发消息：**“提醒我明天下午 3 点给牙医打电话。”**

* **普通聊天模式**：大模型回一句“好的，明天下午三点记得打给牙医哦！”——人看得懂，但**程序看不懂**，没法直接拿去设闹钟；从自然语言里硬抠时间全靠猜，而且每次措辞都不一样。
* **1a 集的目标**：不让大模型自由发挥写作文，而是**逼它按我们画好的“标准表格”填答案**，并由程序自动质检，最终交给我们一个**能直接计算的 Python 对象**（例如真正的 `datetime` 时间）。

---

## 二、先掌握外层：自己写的 32 行核心代码（大白话逐行版）

初学者先吃透 `assistant/history/bot_ep01a.py` 这 4 小段代码，就掌握了 80% 的日常用法：

```python
from datetime import datetime
from typing import Literal

from pydantic import BaseModel
from pydantic_ai import Agent


# 1. 画一张空白登记表：规定答案的严格形状
class Reply(BaseModel):
    """What the assistant does with one incoming message."""

    kind: Literal['chat', 'task', 'reminder']  # 单选框：只能三选一
    text: str                                  # 文本框：简短回复
    due: datetime | None = None                # 时间框：真正的日期时间，或者留空(默认空)


# 2. 雇一个助理：指定模型 + 强制交表(output_type) + 岗位说明书(instructions)
agent = Agent(
    'google:gemini-3.8-flash',
    output_type=Reply,
    instructions='You are a personal assistant. Decide what the message is, and write a short reply.',
)


# 3. 每次干活前先看一眼电脑表，把“当前时间”拼进说明书
@agent.instructions
def now() -> str:
    return f'The current time is {datetime.now().astimezone():%A %Y-%m-%d %H:%M %z}.'


# 4. 启动一次运行，拿回验收合格的 Reply 对象
if __name__ == '__main__':
    result = agent.run_sync('Remind me to call the dentist tomorrow at 3pm.')
    print(repr(result.output))
```

### 零基础语法速查

| 代码片段 | 大白话解释 |
|---|---|
| `class Reply(BaseModel)` | 继承 Pydantic 的 `BaseModel`，相当于给这张表配了**自动质检员**：填错类型立刻报错，填对的字符串时间会自动转成 `datetime` 对象。 |
| `Literal['chat', 'task', 'reminder']` | **三选一单选框**，大模型只能填这三个词之一，填别的算违规。 |
| `datetime \| None = None` | 值可以是真正的日期时间（`datetime`），也可以是空（`None`）；不填时默认是空（比如普通闲聊就没有到期时间）。 |
| `output_type=Reply` | 告诉框架：“我要带类型的答案”。**注意：就在创建 `agent` 的这一刻**，框架已经把 `Reply` 翻译成了一份给大模型看的填表说明书（`final_result`）。 |
| `@agent.instructions` | `@` 装饰器像贴便利贴：把 `now()` 挂到 `agent` 上，**每次**问大模型前自动跑一遍，把当前时间拼在说明书后面，否则关在小黑屋里的大模型根本不知道“明天”是几号。 |
| `result.output` | 最终拿到的不是字符串，而是货真价实的 `Reply` 实例，可以直接用 `result.output.due` 算星期几、比大小、设闹钟。 |

---

## 三、看懂内外两层分工（不再被框架源码吓到）

学习时把知识拆成**你写的外层**与**框架干的内层**，源码只是用来“祛魅”（证明背后没有黑魔法）：

```svg
<svg viewBox="0 0 720 304" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <defs>
    <marker id="headInk" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#17211c" />
    </marker>
  </defs>

  <!-- 第一层：业务代码 -->
  <rect x="0" y="0" width="720" height="114" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">第一层：你写的业务代码（先掌握这层就够用）</text>
  <text x="706" y="26" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">bot.py · 32 lines</text>

  <rect x="14" y="44" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="67" font-size="12.5" font-weight="600" fill="#17211c">1. 定义表格 Reply</text>
  <text x="28" y="86" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">Reply(BaseModel)</text>

  <rect x="190" y="44" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="204" y="67" font-size="12.5" font-weight="600" fill="#17211c">2. 创建 Agent</text>
  <text x="204" y="86" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">output_type=Reply</text>

  <rect x="366" y="44" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="380" y="67" font-size="12.5" font-weight="600" fill="#17211c">3. 注入当前时间</text>
  <text x="380" y="86" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">@agent.instructions</text>

  <rect x="542" y="44" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="556" y="67" font-size="12.5" font-weight="600" fill="#17211c">4. 同步调用拿对象</text>
  <text x="556" y="86" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">run_sync → Reply</text>

  <!-- 层间连接 -->
  <path d="M 360 120 V 154" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="372" y="142" font-size="11" fill="#56625b">交给框架编排执行</text>

  <!-- 第二层：框架幕后工作（焦点面板） -->
  <rect x="0.6" y="162.6" width="718.8" height="112.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="14" y="188" font-size="12" font-weight="600" fill="#1d6b52">第二层：Pydantic AI 框架在幕后干的活（源码只为看清原理）</text>
  <text x="706" y="188" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">pydantic-ai v2.71.0</text>

  <rect x="14" y="206" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="229" font-size="12.5" font-weight="600" fill="#17211c">翻译表格说明</text>
  <text x="28" y="248" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">Reply → final_result</text>

  <rect x="190" y="206" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="204" y="229" font-size="12.5" font-weight="600" fill="#17211c">打包寄给大模型</text>
  <text x="204" y="248" font-size="11" fill="#56625b">指令 · 时间 · 消息 · 说明</text>

  <rect x="366" y="206" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="380" y="229" font-size="12.5" font-weight="600" fill="#17211c">Pydantic 质检转换</text>
  <text x="380" y="248" font-size="11" fill="#56625b">字符串 → datetime</text>

  <rect x="542" y="206" width="164" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="556" y="229" font-size="12.5" font-weight="600" fill="#17211c">错单自动打回重填</text>
  <text x="556" y="248" font-size="11" fill="#8a4b12">默认最多重试 1 次</text>

  <text x="0" y="298" font-size="11" fill="#56625b">日常开发只写第一层；排查校验报错或扩展字段约束时，再对照第二层回看源码。</text>
</svg>
```

---

## 四、一条消息的完整旅程（含正常结束 & 出错重试）

把三个角色记在心里：**你（老板 `bot.py`）**、**Pydantic AI（跑腿+质检大总管）**、**Gemini（云端外包员工，只会打字不会跑 Python）**。

![Excalidraw 白板图](../../assets/ep01a-typed-result/diagram-mx5tniau.excalidraw.svg)
<!-- mdtool-origin-mermaid:Zmxvd2NoYXJ0IFREDQogICAgUzBbIuWHhuWkh+mYtuautTog5Yib5bu6IEFnZW50KG91dHB1dF90eXBlPVJlcGx5KTxici8+5oqKIFJlcGx5IOe/u+ivkeaIkOW3peWFt+ivtOaYjiBmaW5hbF9yZXN1bHQgKEpTT04gU2NoZW1hKSJdDQogICAgUzFbIjEuIFVzZXJQcm9tcHROb2RlICjmiZPljIXmtojmga8pPGJyLz7miornlKjmiLfmloflrZfoo4XlhaXjgJDmtojmga8xOiBNb2RlbFJlcXVlc3TjgJEiXQ0KICAgIFMyWyIyLiBNb2RlbFJlcXVlc3ROb2RlICjlj5Hlv6vpgJLnu5kgR2VtaW5pKTxici8+5a+E5Ye65LiJ5Lu25aWXOiDmjIfku6TkuI7lvZPliY3ml7bpl7QgKyDnlKjmiLfmtojmga8gKyBmaW5hbF9yZXN1bHQg6K+05piO5LmmIl0NCiAgICBTM1siR2VtaW5pIOi/lOWbnuOAkOa2iOaBrzI6IE1vZGVsUmVzcG9uc2XjgJE8YnIvPuS4jeaYr+mXsuiBiuaWh+Wtl++8jOiAjOaYr+iwg+eUqCBmaW5hbF9yZXN1bHQg55qEIEpTT04g5Y+C5pWwPGJyLz4o5rOo5oSPOiDmraTml7YgZHVlIOi/mOaYr+aZrumAmuWtl+espuS4sikiXQ0KICAgIFM0eyIzLiBDYWxsVG9vbHNOb2RlICjotKjmo4Dlj6MpPGJyLz7nlKggUHlkYW50aWMg5oyJIFJlcGx5IOajgOafpeW5tui9rOaNouWPguaVsCJ9DQogICAgT0tbIuagoemqjOmAmui/hyE8YnIvPjEuIGR1ZSDlrZfnrKbkuLLovazkuLrnnJ/mraPnmoQgZGF0ZXRpbWUg5a+56LGhPGJyLz4yLiDooaXkuIrjgJDmtojmga8zOiDlm57miafjgJFGaW5hbCByZXN1bHQgcHJvY2Vzc2VkPGJyLz4zLiDov5Tlm54gRW5kKFJlcGx5KSDnu5PmnZ/lvqrnjq8iXQ0KICAgIE9VVFsi5Zue5YiwIGJvdC5weTog5ou/5Yiw5by657G75Z6LIFJlcGx5IOWvueixoTxici8+cmVzdWx0Lm91dHB1dC5kdWUg5Y+v55u05o6l5ou/5p2l6K6h566XIl0NCiAgICBFUlJ7IuagoemqjOWksei0pSE8YnIvPijlpoIgZHVlPSd0b21vcnJvdyBhdCAzcG0nKTxici8+5piv5ZCm6LaF6L+H6YeN6K+V5LiK6ZmQICjpu5jorqQx5qyhKT8ifQ0KICAgIFJFVFJZWyLmjqXkvY/miqXplJnkuI3ltKnmuoM8YnIvPuaKiuWFt+S9k+mUmeWboOaJk+WMheS4uiByZXRyaWVkIOWbnumfszxici8+5LiL5LiA56uZ6YeN5paw5oyH5ZueIE1vZGVsUmVxdWVzdE5vZGUiXQ0KICAgIEZBSUxbIui2heWHuuS4iumZkDog5oqb5Ye65byC5bi457uI5q2i6L+Q6KGMIl0NCg0KICAgIFMwIC0tPiBTMQ0KICAgIFMxIC0tPiBTMg0KICAgIFMyIC0tPiBTMw0KICAgIFMzIC0tPiBTNA0KICAgIFM0IC0tICLlkIjmoLwiIC0tPiBPSw0KICAgIE9LIC0tPiBPVVQNCiAgICBTNCAtLSAi5LiN5ZCI5qC8IiAtLT4gRVJSDQogICAgRVJSIC0tICLmnKrotoXpmZAgKOesrDHmrKHplJkpIiAtLT4gUkVUUlkNCiAgICBSRVRSWSAtLT4gUzINCiAgICBFUlIgLS0gIuW3sui2hemZkCAo6L+e6ZSZMuasoSkiIC0tPiBGQUlM -->

---

## 五、4 个最容易懵的细节（复习必看）

1. **为什么模型是“调用 `final_result` 函数”，而不是直接回复 JSON 文字？**（[1:44 玩具例子](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=104)）
   * 几乎所有大模型都专门训练过“工具/函数调用”能力。框架借壳上市：把你的 `Reply` 类伪装成一个叫 `final_result` 的唯一可用函数发给模型，模型按参数格式“调用”它，兼容性最好。
2. **为什么只问了大模型 1 次，结束后历史记录里却有 3 条消息？**（[7:11 运行结束](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=431)）
   * ① 用户发的请求（`ModelRequest`）；
   * ② 模型回的工具调用（`ModelResponse` 里的 `ToolCallPart`）；
   * ③ 框架自己补的一句回执：**`"Final result processed"`**。
   * **原因**：模型发起工具调用必须“有叫必有应”，否则历史会停在一个没人回应的悬空调用上，后续多轮对话就没法接着聊。
3. **“字符串变对象”发生在哪一步？**（[5:42](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=342) → [6:24](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=384)）
   * 大模型通过网络发回来的 `due` 永远只是一串字符（如 `"2026-11-24T15:00:00..."`）；是在 `CallToolsNode` 交给 Pydantic 校验时，顺手把字符串解析成了真正的 Python `datetime` 对象。
4. **参数填错时到底会发生什么？**（[9:02 参数不对的时候](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=542)）
   * 不会崩溃，也不会返回坏掉的 `Reply`；
   * 校验报错被接住并作为回音发回模型重试；若第二次答对，总计变成 **2 次请求、5 条历史消息**；
   * 默认**只重试 1 次**，如果连续两次填错才抛异常。
   * **延伸（本集动手作业思路）**：如果你给 `Reply` 加自定义规则（如 `due` 必须在未来），当模型返回昨天的日期时，同样会在校验口失败并走这条重试回路回到 `ModelRequestNode`（[11:03 轮到你了](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=663)）。

---

## 六、进阶查源码对照表（以后想深挖时再看）

不需要死记，需要看框架源码时按图索骥即可（固定版本 `pydantic-ai v2.71.0`）：

| 视频站次 | 大白话职责 | 对应框架源码位置 | 视频直达 |
|---|---|---|---|
| 第 1 站 | 创建 Agent 时把 `Reply` 转成 `final_result` 工具定义 | `_output.py:1721-1729` (`OutputToolset.build`) | [2:36](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=156) |
| 第 2 站 | `run_sync` 包装异步 `run()`，启动节点图循环直到 `End` | `agent/abstract.py:865-867`, `697-705` | [3:57](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=237) |
| 第 3 站 | 把用户文本包成 `UserPromptPart` → `ModelRequest` | `_agent_graph.py:1385-1392` (`UserPromptNode.run`) | [4:35](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=275) |
| 第 4 站 | 组装发送三件套（指令+时间、消息、`final_result`） | `_agent_graph.py:1842-1902` (`_prepare_request_parameters`) | [5:02](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=302) |
| 第 5 站 | 发请求给 Gemini，收 `ModelResponse` (`ToolCallPart`) | `_agent_graph.py:2247-2249`, `4089-4090` | [5:42](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=342) |
| 第 6 站 | 识别 `final_result`，用 Pydantic 校验并构造 `Reply` | `tool_manager.py:1140-1142`, `_output.py:1129-1136` | [6:24](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=384) |
| 第 7 站 | 补第 3 条消息回执，返回 `End(reply)` 停止循环 | `_agent_graph.py:4645-4647`, `4755-4760` | [7:11](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=431) |
| 重试分支 | 捕获校验失败，标记 `retried` 并回到 `ModelRequestNode` | `tool_manager.py:1170-1173`, `_agent_graph.py:4645-4653` | [9:02](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=542) |

---

## 七、考前 3 句话速记（[10:38 本集要点](https://buildautonomy.dev/zh/courses/pydantic-ai/ep01a?t=638)）

1. **带类型的输出就是一个伪装函数**：写个 `Reply(BaseModel)` 传给 `output_type`，框架把它变成 `final_result` 让模型填。
2. **一次运行是三个节点上的循环**：`UserPromptNode` → `ModelRequestNode` → `CallToolsNode`，合格才 `End`，不合格自动带报错重试（默认 1 次）。
3. **代码拿到的是对象，不是一坨文字**：`result.output.due` 是真 `datetime`，后续每一集都建在这块地基之上。
