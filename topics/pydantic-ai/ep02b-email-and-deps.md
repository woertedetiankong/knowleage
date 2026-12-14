---
name: ep02b-email-and-deps
description: Pydantic AI 常驻助理第 2b 集通俗学习笔记：用“公文包 Deps + 托盘 ctx”讲透依赖注入、@agent.tool 与 @agent.tool_plain 区别、Gmail IMAP 只读双锁（EXAMINE + BODY.PEEK）、同步 def 后台工作线程并发调度（含 dentist/dental 近义词双搜）及 4 段 Python 新语法逐行大白话。
tags: [pydantic-ai, deps, run-context, imap, gmail, concurrency, dataclass, contextmanager, study-notes]
updated: 2026-12-08
source: Antigravity
---

# Pydantic AI 第 2b 集笔记：读邮件与 `Deps`（工具需要的东西）

> **对应课程**：BuildAutonomy [《用 Pydantic AI 做一个常驻助理》ep02b](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b)（前序笔记：[[ep01a-typed-result]]、[[ep01b-telegram-polling]]、[[ep02a-calendar-tool]]）  
> **配套仓库**：[woertedetiankong/always-on-assistant](https://github.com/woertedetiankong/always-on-assistant)（本集代码 [`assistant/history/bot_ep02b.py`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assistant/history/bot_ep02b.py)、作业 [`assignments/ep02b.zh.md`](https://github.com/woertedetiankong/always-on-assistant/blob/main/assignments/ep02b.zh.md)）

---

## 一、先看 2a 留下的两个隐疾：为什么要发明 `Deps`？

[[ep02a-calendar-tool]] 里，查日历的 `fetch_calendar()` 直接在函数内部去翻环境变量 `os.environ['CALENDAR_ICS_URL']`。到了 2b 要加邮箱（需要服务器、账号、密码、文件夹名），这种写法立刻暴露出 **两大硬伤**（[视频 00:27](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=27)）：

1. **忘填配置时，白烧钱等 6.5 秒才炸**：2a 不设日历地址照样能启动成功；等你发消息问它，它先花钱+等 6.5 秒问完 Gemini，直到工具执行时才啪叽报 `KeyError`！
2. **写测试极拧巴**：2a 的测试必须偷偷伸手改掉 `bot.fetch_calendar` 函数；以后内部一改名，测试就全坏。

**2b 的正规解法**：在机器人 `main()` 启动时，把所有跟大模型无关的外部资源（`http` 客户端、日历私密链接、邮箱对象）**一次性检查并装进一个“专属公文包” `Deps`**，每次调用 `agent.run(msg, deps=deps)` 时交由框架保管并递给需要的工具！

```svg
<svg viewBox="0 0 720 278" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <!-- 左面板：2a 做法 -->
  <rect x="0" y="0" width="352" height="252" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">2a 写法：工具内部自己翻 os.environ</text>

  <rect x="14" y="42" width="324" height="92" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="65" font-size="12.5" font-weight="600" fill="#b42318">隐患 1：Fail Late（白烧钱才发现缺配置）</text>
  <text x="28" y="88" font-size="11" fill="#56625b">没设日历链接照样能开机，收到消息先花钱等 6.5s</text>
  <text x="28" y="108" font-size="11" fill="#56625b">问完 Gemini，跑进工具时才报 KeyError。</text>

  <rect x="14" y="146" width="324" height="92" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="169" font-size="12.5" font-weight="600" fill="#8a4b12">隐患 2：测试被迫伸手进内部换零件</text>
  <text x="28" y="192" font-size="11" fill="#56625b">测试必须偷偷替换 bot.fetch_calendar 函数，</text>
  <text x="28" y="212" font-size="11" fill="#56625b">只要 bot.py 内部重构改名，测试就会碎一地。</text>

  <!-- 右面板（焦点）：2b Deps 做法 -->
  <rect x="368.6" y="0.6" width="350.8" height="250.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="382" y="26" font-size="12" font-weight="600" fill="#1d6b52">2b 写法：main() 统一装进 Deps 公文包</text>

  <rect x="382" y="42" width="324" height="92" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="65" font-size="12.5" font-weight="600" fill="#17211c">优势 1：Fail Fast（开机 &lt; 1ms 立刻报错）</text>
  <text x="396" y="88" font-size="11" fill="#56625b">少填 IMAP_PASSWORD 启动瞬间立刻停下，</text>
  <text x="396" y="108" font-size="11" fill="#56625b">不连 Telegram、不连邮箱、不花一分模型钱。</text>

  <rect x="382" y="146" width="324" height="92" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="169" font-size="12.5" font-weight="600" fill="#17211c">优势 2：测试从正门换入一个假 Deps</text>
  <text x="396" y="192" font-size="11" fill="#56625b">传入装了假 HTTP + 假 IMAP 的 Deps，0 密码</text>
  <text x="396" y="212" font-size="11" fill="#56625b">离线跑通同一份真代码，绝不碰内部实现。</text>

  <text x="0" y="272" font-size="11" fill="#56625b">依赖注入的价值：启动期一次性校验配置（快速失败），并让测试与生产走同一入口。</text>
</svg>
```

---

## 二、双轨隔离：`Deps` 如何绕过大模型，精准递到工具手里？

整个 2b 最精妙的设计是**“上下两条路严格隔离”**（[视频 01:17](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=77)、[第 2~7 站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=258)）：
- **上路（发给 Gemini）**：只有用户消息和“删掉了 `ctx` 的工具菜单”；
- **下路（永远留在本机进程）**：`Deps` 存进 `user_deps`，等工具要运行时由 `build_run_context()` 塞进 `ctx.deps` 拼在第 1 参数位置。

课程实测检查了发给 Gemini 的全部 **7,029 个字符**：里面 **0 个应用专用密码、0 个日历私密地址、0 个邮箱账号**（[视频 08:12](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=492)）。

```svg
<svg viewBox="0 0 720 338" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <defs>
    <marker id="headInk" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#17211c" />
    </marker>
  </defs>

  <!-- 顶部启动入口 -->
  <rect x="0" y="0" width="720" height="52" rx="10" fill="#f3f6f4" />
  <text x="14" y="23" font-size="12" font-weight="600" fill="#17211c">开机建 1 次 Deps(http, calendar_url, mailbox)</text>
  <text x="706" y="23" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">agent.run(text, deps=deps)</text>
  <text x="14" y="42" font-size="11" fill="#56625b">运行启动后立刻分流成上下两条严格隔离的通道，密钥绝不跨网：</text>

  <!-- 上路：发给大模型 -->
  <rect x="0" y="68" width="448" height="110" rx="10" fill="#f3f6f4" />
  <text x="14" y="92" font-size="12" font-weight="600" fill="#56625b">上路：跨网发给 Gemini 大模型</text>
  <rect x="14" y="104" width="420" height="62" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="124" font-size="11" fill="#17211c">1. 工具菜单自动撕掉第 1 参数 ctx，模型只见 text 与 since</text>
  <text x="28" y="141" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">2. 模型点菜：search_email(text="", since="2026-11-22")</text>
  <text x="28" y="158" font-size="11" font-weight="600" fill="#1d6b52">实测 7,029 字符：0 密码 · 0 日历链接 · 0 邮箱账号</text>

  <!-- 下路（焦点）：留在本机内存 -->
  <rect x="0.6" y="194.6" width="446.8" height="116.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="14" y="218" font-size="12" font-weight="600" fill="#1d6b52">下路：永远留在本机 Python 进程内存</text>
  <rect x="14" y="230" width="420" height="70" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="250" font-size="11" fill="#17211c">1. agent.run 将 deps 存为本次运行状态 user_deps</text>
  <text x="28" y="269" font-size="11" fill="#17211c">2. 执行前 build_run_context() 将 user_deps 装入 ctx.deps</text>
  <text x="28" y="288" font-size="11" fill="#17211c">3. 框架自动把 ctx 放在第 1 参数位（args[0]）递给工具</text>

  <!-- 共干汇合 -->
  <path d="M 448 123 H 472 V 253 H 448" fill="none" stroke="#56625b" stroke-width="1.2" />
  <path d="M 472 190 H 492" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />

  <!-- 右侧汇合框：执行工具 -->
  <rect x="500" y="102" width="220" height="176" rx="10" fill="#f3f6f4" />
  <text x="514" y="126" font-size="12" font-weight="600" fill="#56625b">工具门口拼齐 3 个参数</text>
  <rect x="514" y="138" width="192" height="82" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="526" y="158" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">search_email(</text>
  <text x="526" y="175" font-size="10.5" font-weight="600" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#1d6b52">  ctx,        # 下路给</text>
  <text x="526" y="192" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">  text, since # 上路给</text>
  <text x="526" y="209" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">)</text>
  <text x="514" y="242" font-size="11" fill="#56625b">函数内部直接调：</text>
  <text x="514" y="261" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">ctx.deps.mailbox.search()</text>

  <text x="0" y="332" font-size="11" fill="#56625b">安全边界：密钥与连接句柄永远不出本机进程，发回模型的只有查到的邮件摘要。</text>
</svg>
```

---

## 三、重点攻克：`@agent.tool_plain` vs `@agent.tool` 到底差在哪？

这是学习 2b 时最容易晕的地方，直接看两个真实函数对比（[视频 04:25](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=265)）：
- 底层源码里，两个装饰器**只差 1 个布尔开关**：`@agent.tool_plain` 是 `takes_ctx=False`，`@agent.tool` 是 `takes_ctx=True`。

```svg
<svg viewBox="0 0 720 292" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <!-- 左面板：@agent.tool_plain -->
  <rect x="0" y="0" width="352" height="266" rx="10" fill="#f3f6f4" />
  <text x="14" y="26" font-size="12" font-weight="600" fill="#56625b">@agent.tool_plain</text>
  <text x="338" y="26" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">takes_ctx = False</text>

  <rect x="14" y="42" width="324" height="70" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="63" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">@agent.tool_plain</text>
  <text x="28" y="81" font-size="10.5" font-weight="600" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">def add(a: int, b: int) -&gt; int:</text>
  <text x="28" y="99" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">    return a + b</text>

  <rect x="14" y="124" width="324" height="128" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="146" font-size="11" fill="#56625b">适用：纯计算，不需要密码或客户端依赖</text>
  <text x="28" y="169" font-size="11.5" fill="#17211c">第 1 参数：直接写给模型填的 (a, b)</text>
  <text x="28" y="191" font-size="11.5" fill="#17211c">模型菜单：暴露全部参数 (a, b)</text>
  <text x="28" y="213" font-size="11.5" fill="#17211c">框架执行：add(a=2, b=3)</text>
  <text x="28" y="236" font-size="11.5" font-weight="600" fill="#8a4b12">限制：无法访问 ctx.deps（根本没传 ctx）</text>

  <!-- 右面板（焦点）：@agent.tool -->
  <rect x="368.6" y="0.6" width="350.8" height="264.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="382" y="26" font-size="12" font-weight="600" fill="#1d6b52">@agent.tool</text>
  <text x="706" y="26" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">takes_ctx = True</text>

  <rect x="382" y="42" width="324" height="70" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="63" font-size="10.5" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#1d6b52">@agent.tool</text>
  <text x="396" y="81" font-size="10" font-weight="600" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#17211c">def search_email(ctx: RunContext[Deps],</text>
  <text x="396" y="99" font-size="10" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">                 text: str, since: date):</text>

  <rect x="382" y="124" width="324" height="128" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="396" y="146" font-size="11" fill="#56625b">适用：需要用 ctx.deps 里的密码、http、邮箱</text>
  <text x="396" y="169" font-size="11.5" fill="#17211c">第 1 参数：必须是 ctx: RunContext[Deps]</text>
  <text x="396" y="191" font-size="11.5" fill="#17211c">模型菜单：自动跳过 ctx，只看 (text, since)</text>
  <text x="396" y="213" font-size="11.5" fill="#17211c">框架执行：search_email(ctx, text=..., ...)</text>
  <text x="396" y="236" font-size="11.5" font-weight="600" fill="#1d6b52">能力：通过 ctx.deps.mailbox 安全拿到邮箱</text>

  <text x="0" y="286" font-size="11" fill="#56625b">源码底层只差 takes_ctx 布尔开关；若 @agent.tool 忘了把第 1 参数标成 RunContext 启动即报错。</text>
</svg>
```

### 肉眼对比：`list_events` 从 2a 升级到 2b 只改了 3 处

```python
# ========== 2a 写法（用 @agent.tool_plain，自己翻环境变量） ==========
@agent.tool_plain
async def list_events(start: date, end: date):
    raw = await fetch_calendar()

# ========== 2b 写法（用 @agent.tool，从 ctx.deps 拿） ==========
@agent.tool
async def list_events(ctx: RunContext[Deps], start: date, end: date):
    raw = await fetch_calendar(ctx.deps)
```

> **提示**：`Agent(..., deps_type=Deps)` 中的 `deps_type` 主要是给静态类型检查器（IDE / mypy）看的；如果给 `@agent.tool` 忘了把第 1 个参数标成 `RunContext[Deps]`，装饰器在机器人启动前就会直接报错拦住你。

---

## 四、程序怎么安全读 Gmail？（6 条 IMAP 命令与两道只读锁）

Python 自带标准库 `imaplib`，用 **IMAP 协议** + **Gmail 应用专用密码** 连接 Gmail 里的一个指定标签（在 IMAP 里，每个 Gmail 标签就是一个文件夹）。

因为应用专用密码本身对整个邮箱有读写删权限，代码给自己戴了 **两道只读安全锁**（[视频 06:58](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=418)）：
1. **锁 ① `select(folder, readonly=True)`**：底层发 `EXAMINE` 命令，只读打开这一个文件夹，啥都改不了、删不掉；
2. **锁 ② `BODY.PEEK[HEADER.FIELDS (FROM SUBJECT DATE)]`**：
   - 只读“信封封面”（发件人、主题、日期），不拉正文（省流量、防爆上下文；看正文留给作业里的 `read_email(uid)`）；
   - **`PEEK` = 偷看一眼不碰**：看完之后，未读邮件在 Gmail 里**依然保持未读小红点**！

```mermaid
sequenceDiagram
    participant M as "Mailbox.search() (你电脑)"
    participant G as "Gmail IMAP 服务器"

    M->>G: 1. IMAP4_SSL("imap.gmail.com", timeout=20)
    G-->>M: 加密连接建立 (约 2.4s)

    M->>G: 2. LOGIN(邮箱账号, 应用专用密码)
    G-->>M: 登录成功

    M->>G: 3. select("标签名", readonly=True) → 发送 EXAMINE
    G-->>M: 【安全锁①】只读打开，报告共有 5 封邮件

    M->>G: 4. UID SEARCH CHARSET UTF-8 SINCE 22-Nov-2026
    Note over M: 注意：text 为空时不发 TEXT，否则 Gmail 报 infeasible query 拒答！
    G-->>M: 返回永久编号 UID: 7, 8, 9 (最多截取最后 20 封)

    M->>G: 5. UID FETCH 7,8,9 (FLAGS BODY.PEEK[HEADER.FIELDS (FROM SUBJECT DATE)])
    Note over M: 【安全锁②】PEEK 偷看信封，绝不标已读！
    G-->>M: 返回 3 封邮件的元信息与信封头

    M->>G: 6. 离开 with 块自动 LOGOUT 退出登录 (全程约 4.6s)
```

---

## 五、同步 `def` 工作线程 + 一次回复并发跑 3 个工具

### 1. 为什么 `search_email` 是普通 `def`，却不会卡死机器人？（奶茶店比喻）

- **`list_events` 是 `async def`**：`httpx` 支持异步 `await`，就像奶茶店里按下“全自动煮茶机”，主店员（asyncio 事件循环）不用傻等，能立刻去干别的。
- **`search_email` 是普通 `def`**：Python 老牌标准库 `imaplib` **不支持 `await`**，连 Gmail 会原地干等 4.6 秒！
- **Pydantic AI 的自动托管**（[视频 06:39](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=399)）：框架看到普通 `def` 工具，会自动调用 `run_in_executor()` 把它丢进 **AnyIO 后台工作线程**（临时工）里跑，完全不卡死主循环！

### 2. 彩蛋实战：问两件事，为什么 Gemini 同时搜了 `"dentist"` 和 `"dental"`？

课程第二个录制问的是：**“牙医诊所（dentist's office）这周给我发邮件了吗？周五日历上有什么？”**（[视频 09:06](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=546)）

- 因为 Gmail 搜索是**字面精准匹配**，诊所名字叫 **`Bright Smile Dental`**（写的是 `Dental` 牙科，而不是 `Dentist` 牙医！）。
- Gemini 为了防止搜漏掉，就像你在微信里先搜“快递”再搜“顺丰”一样，在**同一条回复里一口气发出 3 个工具调用**，Pydantic AI 在 **1 毫秒内让 3 个任务同时起跑**，一共仍只需 **2 次模型请求**！

```mermaid
flowchart TD
    Q["第 1 次请求：牙医诊所这周发邮件了吗？周五日历有什么？"] --> G1["Gemini 第 1 次回复：一口气点 3 道菜！"]
    G1 --> T1["search_email('dentist')<br/>普通 def → AnyIO 工作线程 #1"]
    G1 --> T2["search_email('dental')<br/>普通 def → AnyIO 工作线程 #2<br/>(抓到 Bright Smile Dental!)"]
    G1 --> T3["list_events(周五, 周五)<br/>async def → asyncio 主事件循环"]
    T1 --> JOIN["1ms 内同时起跑，共用同一个 deps<br/>全部跑完攒齐 3 份 ToolReturnPart"]
    T2 --> JOIN
    T3 --> JOIN
    JOIN --> G2["第 2 次请求：3 份结果打包送回 Gemini → 调用 final_result 交卷"]
```

---

## 六、`bot_ep02b.py` 里最陌生的 4 段 Python 新语法逐行拆解

### 1. `@dataclass` + `field(repr=False)`（L59–67）
```python
@dataclass
class Mailbox:
    host: str
    user: str
    password: str = field(repr=False)
    folder: str
    connect: Callable[..., imaplib.IMAP4] = imaplib.IMAP4_SSL
```
- **`@dataclass`**：自动生成 `__init__`，不用手写一堆 `self.xxx = xxx`。
- **`field(repr=False)`**：**防密码泄露神器**——万一调试时 `print(mailbox)`，Python 会自动隐藏 `password` 字段不印出来。
- **`connect = imaplib.IMAP4_SSL`**：平时默认连真 Gmail；测试时往这里塞一个**假 IMAP 服务器类**，就能 0 密码、不联网测真代码。

### 2. `@contextmanager` + `yield imap`（“借门禁卡”执行顺序，L69–77）
```python
@contextmanager
def opened(self) -> Iterator[imaplib.IMAP4]:
    with self.connect(self.host, timeout=20) as imap:              # ① 加密拨号连接
        imap.login(self.user, self.password)                     # ② 账号密码登录
        status, _ = imap.select(f'"{self.folder}"', readonly=True)  # ③ 只读打开文件夹
        if status != 'OK':
            raise LookupError(f'there is no folder named {self.folder!r}')
        yield imap                                               # ④ 暂停，把 imap 借给外面的 with 块
    # ⑥ 外面 with 块跑完（哪怕报错），自动回到这里退出登录并关闭连接！
```

```mermaid
flowchart TD
    A["① 拨号连接 IMAP4_SSL"] --> B["② 登录 LOGIN"]
    B --> C["③ select(readonly=True) 只读打开"]
    C --> D["④ yield imap：暂停并把连接借给外部 with 块"]
    D --> E["⑤ 外部 search() 执行搜邮件 / 拉信封"]
    E --> F["⑥ 离开 with 缩进（无论成功或异常），自动登出并关连接"]
```

### 3. `Mailbox.search()` 的字节串、切片与排序（L79–94）
```python
uids = found[0].split()[-20:]     # b'1 2 ... 25' 按空格拆开，[-20:] 只取最新最多 20 封防爆上下文
if not uids:
    return []
_, data = imap.uid('FETCH', b','.join(uids), '(FLAGS BODY.PEEK[HEADER.FIELDS (FROM SUBJECT DATE)])')
# b','.join([b'7', b'8', b'9']) → b'7,8,9'，一次打包拉取，不用发 3 次请求
return sorted(emails, key=lambda found: found.received, reverse=True)  # reverse=True 最新排最前
```

### 4. `to_email(meta, header)` 抠出 `UID` 和未读标记（L47–56）
Gmail 返回的 `meta` 原始字节类似：`b'1 (UID 7 FLAGS (\\Seen) BODY[...] {120}'`
- `int(re.search(rb'UID (\d+)', meta)[1])`：`rb` 表示在字节串里用正则查找，`(\d+)` 抓出 `UID ` 后面的纯数字 `7` 并转成整数；
- `b'\\Seen' not in imaplib.ParseFlags(meta)`：IMAP 里已读邮件带 `\Seen` 标记，所以**没有 `\Seen` = 未读（`unread=True`）**！

---

## 七、本集 3 条黄金要点 & 2b 作业速览

- **3 条核心结论**（[视频 11:09](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=669)）：
  1. **`deps` 装工具需要的东西**：启动时建一次，交给每一次 `agent.run`（少配置 1ms 内立刻报错，不烧模型钱）；
  2. **`ctx` 只给你的代码用，模型永远看不到**：工具 schema 里没有 `ctx`，密码/链接不出本机进程；
  3. **测试只换 `deps`，不伸手进 `bot.py`**：传假 `Deps`（假 HTTP + 假 IMAP）即可全离线测试。
- **动手作业（`uv run pytest tests/test_ep02b.py`，共 16 个测试）**：
  1. 新增 `@agent.tool` 工具 `read_email(ctx, uid)`：通过 `Mailbox.read(uid)` 用 `BODY.PEEK[]` 读取邮件正文并**保持未读**，优先返回纯文本（`preferencelist=('plain', 'html')`），查不到 `uid` 抛出 `ModelRetry`；
  2. 把主人的时区 `tz: ZoneInfo` 放进 `Deps`：让 `now()`（`@agent.instructions` 同样支持接收 `ctx`！）、`list_events`、`find_free_time`、`search_email` 全部按主人时区计算；
  3. 真机运行需在 `assistant/.env` 补齐 `IMAP_HOST`、`IMAP_USER`、`IMAP_PASSWORD=<YOUR_APP_PASSWORD>`、`IMAP_FOLDER`、`TIME_ZONE`。
