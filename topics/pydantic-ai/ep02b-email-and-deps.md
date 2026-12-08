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
<svg viewBox="0 0 820 265" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="265" rx="12" fill="#f8fafc"/>

  <!-- 左卡：2a 偷懒做法 -->
  <rect x="20" y="16" width="378" height="232" rx="10" fill="#ffffff" stroke="#f59e0b" stroke-width="1.8"/>
  <text x="36" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#b45309">2a 写法：工具内部自己翻 os.environ</text>
  <rect x="34" y="56" width="350" height="82" rx="8" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.3"/>
  <text x="46" y="78" font-family="sans-serif" font-size="12" font-weight="bold" fill="#dc2626">✗ 隐患 1：Fail Late（白烧钱才发现缺配置）</text>
  <text x="46" y="98" font-family="sans-serif" font-size="11.5" fill="#7f1d1d">没设日历链接照样能开机 → 收到消息花钱等 6.5s</text>
  <text x="46" y="118" font-family="sans-serif" font-size="11.5" fill="#7f1d1d">问完 Gemini → 跑进工具才啪叽报 KeyError！</text>
  <rect x="34" y="148" width="350" height="84" rx="8" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.3"/>
  <text x="46" y="170" font-family="sans-serif" font-size="12" font-weight="bold" fill="#b45309">✗ 隐患 2：测试被迫“伸手进肚子里换零件”</text>
  <text x="46" y="190" font-family="sans-serif" font-size="11.5" fill="#78350f">测试必须偷偷替换 bot.fetch_calendar 函数，</text>
  <text x="46" y="210" font-family="sans-serif" font-size="11.5" fill="#78350f">只要 bot.py 内部重构改名，测试就会碎一地。</text>

  <!-- 右卡：2b 正规 Deps 做法 -->
  <rect x="422" y="16" width="378" height="232" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="438" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#047857">2b 写法：main() 统一装进 Deps 公文包</text>
  <rect x="436" y="56" width="350" height="82" rx="8" fill="#f0fdf4" stroke="#86efac" stroke-width="1.3"/>
  <text x="448" y="78" font-family="sans-serif" font-size="12" font-weight="bold" fill="#047857">✓ 优势 1：Fail Fast（开机 &lt;1ms 立刻报错）</text>
  <text x="448" y="98" font-family="sans-serif" font-size="11.5" fill="#065f46">少填 IMAP_PASSWORD 等配置时启动瞬间停下，</text>
  <text x="448" y="118" font-family="sans-serif" font-size="11.5" fill="#065f46">不连 Telegram、不连邮箱、不花一分模型钱！</text>
  <rect x="436" y="148" width="350" height="84" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.3"/>
  <text x="448" y="170" font-family="sans-serif" font-size="12" font-weight="bold" fill="#1d4ed8">✓ 优势 2：测试从正门换一个假 Deps 即可</text>
  <text x="448" y="190" font-family="sans-serif" font-size="11.5" fill="#1e3a8a">传进装了假 HTTP + 假 IMAP 的 Deps，0 密码、</text>
  <text x="448" y="210" font-family="sans-serif" font-size="11.5" fill="#1e3a8a">不联网测通同一份真代码，绝不碰内部实现。</text>
</svg>
```

---

## 二、双轨隔离：`Deps` 如何绕过大模型，精准递到工具手里？

整个 2b 最精妙的设计是**“上下两条路严格隔离”**（[视频 01:17](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=77)、[第 2~7 站](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=258)）：
- **上路（发给 Gemini）**：只有用户消息和“删掉了 `ctx` 的工具菜单”；
- **下路（永远留在本机进程）**：`Deps` 存进 `user_deps`，等工具要运行时由 `build_run_context()` 塞进 `ctx.deps` 拼在第 1 参数位置。

课程实测检查了发给 Gemini 的全部 **7,029 个字符**：里面 **0 个应用专用密码、0 个日历私密地址、0 个邮箱账号**（[视频 08:12](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=492)）。

```svg
<svg viewBox="0 0 820 326" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="326" rx="12" fill="#f8fafc"/>

  <!-- 顶部启动入口 -->
  <rect x="20" y="14" width="780" height="50" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.6"/>
  <text x="36" y="36" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1e293b">开机建 1 次：deps = Deps(http, calendar_url, mailbox)  →  每条消息调用：agent.run(message.text, deps=deps)</text>
  <text x="36" y="55" font-family="sans-serif" font-size="11.5" fill="#475569">运行一开始立刻分流成上下两条严格隔离的通道：</text>

  <!-- 上路：发给大模型 -->
  <rect x="20" y="80" width="510" height="94" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="36" y="104" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#1d4ed8">【上路：跨网发给 Gemini 大模型】</text>
  <text x="36" y="126" font-family="sans-serif" font-size="11.5" fill="#334155">1. 工具菜单里的第 1 参数 ctx 被自动撕掉！Gemini 只看到 text 和 since</text>
  <text x="36" y="146" font-family="sans-serif" font-size="11.5" fill="#334155">2. Gemini 点菜返回：search_email(text="", since="2026-11-22")</text>
  <text x="36" y="165" font-family="sans-serif" font-size="11" font-weight="bold" fill="#047857">✓ 实测全部 7,029 字符里：无密码、无日历链接、无邮箱账号</text>

  <!-- 下路：留在本机内存 -->
  <rect x="20" y="190" width="510" height="118" rx="10" fill="#ffffff" stroke="#10b981" stroke-width="1.8"/>
  <text x="36" y="214" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#047857">【下路：永远留在本机 Python 进程内存里】</text>
  <text x="36" y="236" font-family="sans-serif" font-size="11.5" fill="#334155">1. agent.run 将 deps 存为本次运行状态 user_deps（整次运行共享同一对象）</text>
  <text x="36" y="256" font-family="sans-serif" font-size="11.5" fill="#334155">2. 执行工具前，build_run_context() 将 user_deps 装入 ctx.deps</text>
  <text x="36" y="276" font-family="sans-serif" font-size="11.5" fill="#334155">3. 框架自动把 ctx 放在 args[0]（第 1 个参数位）传给你的工具函数</text>
  <text x="36" y="296" font-family="sans-serif" font-size="11" fill="#047857">安全边界：钥匙永远不出你的电脑，发回模型的只有查到的邮件摘要</text>

  <!-- 汇合箭头 -->
  <path d="M530 127 L564 127 L564 185 L580 185" stroke="#3b82f6" stroke-width="2" fill="none"/>
  <path d="M530 248 L564 248 L564 205 L580 205" stroke="#10b981" stroke-width="2" fill="none"/>

  <!-- 右侧汇合框：执行工具 -->
  <rect x="580" y="114" width="220" height="162" rx="10" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.8"/>
  <text x="594" y="140" font-family="sans-serif" font-size="12.5" font-weight="bold" fill="#6d28d9">在工具门口拼齐 3 个参数！</text>
  <rect x="592" y="152" width="196" height="58" rx="6" fill="#f5f3ff" stroke="#c4b5fd" stroke-width="1.2"/>
  <text x="600" y="172" font-family="monospace" font-size="11" fill="#4c1d95">search_email(</text>
  <text x="600" y="188" font-family="monospace" font-size="11" font-weight="bold" fill="#047857">  ctx,        # 下路给</text>
  <text x="600" y="203" font-family="monospace" font-size="11" font-weight="bold" fill="#1d4ed8">  text, since # 上路给</text>
  <text x="594" y="232" font-family="sans-serif" font-size="11.5" fill="#334155">函数内部直接调：</text>
  <text x="594" y="252" font-family="monospace" font-size="10.5" fill="#6d28d9">ctx.deps.mailbox.search()</text>
</svg>
```

---

## 三、重点攻克：`@agent.tool_plain` vs `@agent.tool` 到底差在哪？

这是学习 2b 时最容易晕的地方，直接看两个真实函数对比（[视频 04:25](https://buildautonomy.dev/zh/courses/pydantic-ai/ep02b?t=265)）：
- 底层源码里，两个装饰器**只差 1 个布尔开关**：`@agent.tool_plain` 是 `takes_ctx=False`，`@agent.tool` 是 `takes_ctx=True`。

```svg
<svg viewBox="0 0 820 290" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="820" height="290" rx="12" fill="#f8fafc"/>

  <!-- 左卡：@agent.tool_plain -->
  <rect x="20" y="16" width="378" height="258" rx="10" fill="#ffffff" stroke="#64748b" stroke-width="1.8"/>
  <text x="36" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#334155">@agent.tool_plain（takes_ctx = False）</text>
  <text x="36" y="62" font-family="sans-serif" font-size="11.5" fill="#64748b">适用：纯计算、不需要密码/客户端等外部依赖</text>

  <rect x="34" y="76" width="350" height="72" rx="8" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.2"/>
  <text x="46" y="96" font-family="monospace" font-size="11.5" fill="#334155">@agent.tool_plain</text>
  <text x="46" y="114" font-family="monospace" font-size="11.5" font-weight="bold" fill="#1d4ed8">def add(a: int, b: int) -&gt; int:</text>
  <text x="46" y="134" font-family="monospace" font-size="11.5" fill="#475569">    return a + b</text>

  <text x="36" y="172" font-family="sans-serif" font-size="12" fill="#1e293b">• 第 1 个参数：直接写给模型填的参数 (a, b)</text>
  <text x="36" y="196" font-family="sans-serif" font-size="12" fill="#1e293b">• 模型看到的菜单：全部参数 (a, b)</text>
  <text x="36" y="220" font-family="sans-serif" font-size="12" fill="#1e293b">• 框架执行方式：add(a=2, b=3)</text>
  <text x="36" y="246" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#dc2626">• 无法访问 ctx.deps（根本没传 ctx）</text>

  <!-- 右卡：@agent.tool -->
  <rect x="422" y="16" width="378" height="258" rx="10" fill="#ffffff" stroke="#3b82f6" stroke-width="1.8"/>
  <text x="438" y="42" font-family="sans-serif" font-size="13" font-weight="bold" fill="#1d4ed8">@agent.tool（takes_ctx = True）</text>
  <text x="438" y="62" font-family="sans-serif" font-size="11.5" fill="#475569">适用：需要用 ctx.deps 里的密码、http、邮箱等</text>

  <rect x="436" y="76" width="350" height="72" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
  <text x="448" y="96" font-family="monospace" font-size="11.5" fill="#1d4ed8">@agent.tool</text>
  <text x="448" y="114" font-family="monospace" font-size="11" font-weight="bold" fill="#047857">def search_email(ctx: RunContext[Deps],</text>
  <text x="448" y="132" font-family="monospace" font-size="11" font-weight="bold" fill="#1d4ed8">                 text: str, since: date):</text>

  <text x="438" y="172" font-family="sans-serif" font-size="12" fill="#1e293b">• 第 1 个参数：必须是 ctx: RunContext[Deps]</text>
  <text x="438" y="196" font-family="sans-serif" font-size="12" fill="#1e293b">• 模型看到的菜单：自动跳过 ctx，只看 (text, since)</text>
  <text x="438" y="220" font-family="sans-serif" font-size="12" fill="#1e293b">• 框架执行方式：search_email(ctx, text=..., since=...)</text>
  <text x="438" y="246" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#047857">• 函数里用 ctx.deps.mailbox 安全拿到邮箱！</text>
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
