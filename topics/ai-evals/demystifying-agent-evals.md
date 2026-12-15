---
name: demystifying-agent-evals
description: Anthropic《Demystifying evals for AI agents》动画图解笔记：将全文论证链条压缩为 8 个可叫出名字、可发给 AI、可验收的动态评测概念，并附静态原语速查表。
tags: [ai-evals, agent-eval, anthropic, explainer]
updated: 2026-12-15
source: Antigravity
---

> **全文核心主张**：AI Agent 会在多轮交互中调工具、改环境状态且输出具有随机性，没有自动化评测就只能在线上被动救火，陷入“修一个坏另一个”的循环。Anthropic 提出的解法是按一套层层递进的工程机制建立复利型评测体系：校验真实环境结果、用多次试运行看清一致性、拆分能力爬坡与回归门禁、用双向平衡题集与隔离沙箱消除噪声、评结果不锁死步骤、靠读轨迹揪出评分器 Bug，并在旧题饱和前持续升级难题。

与系统综述笔记 [[ai-agent-evals-guide]] 配套阅读；独立完整动画页：[explainer.html](../../assets/demystifying-agent-evals/explainer.html)。

---

## 静态原语速查（不随时间变化的基础词）

原文先定义了 7 个基础名词与 3 类评分器（这类词属于结构定义，用文字速查比动画更直接）：

- **结构名词**：`Task`（单道测试题，含输入与成功标准）、`Trial`（对同一道题的一次试运行）、`Grader`（评分逻辑，含多条 assertion/check）、`Transcript`（整次试运行的完整轨迹，即 API 全部消息与工具调用/返回）、`Evaluation harness`（并发跑题、记录轨迹、打分并汇总的基础设施）、`Agent harness / scaffold`（驱动模型调工具循环的系统，如 Claude Code，评测对象永远是“模型 + Harness”整体）、`Evaluation suite`（围绕共同目标组织的一组题）。
- **三类 Grader 组合**：**Code-based**（快、便宜、确定、客观，但对合法变体较脆）、**Model-based / LLM-as-a-Judge**（灵活、能评开放式细微差别，但非确定且须与人工校准）、**Human**（金标准，用于抽检和校准模型裁判，但慢且贵）。
- **4 类常见 Agent 与瑞士奶酪防线**：原文分别给出了 Coding / Conversational / Research / Computer Use 四类 Agent 的评分范式，并指出自动化评测要与生产监控、A/B 测试、用户反馈、人工读轨迹、系统化人工评审共同构成“瑞士奶酪”多层防线。

下面 8 个概念是全文**真正产生动态行为差异、且可以直接拿去指挥 AI 落地**的核心词，按原文论证顺序串联。

---

## 1. Outcome verification（结果状态校验）

**大白话**：不要轻信 Agent 在对话轨迹（`transcript`）里口头宣称“已经办好了”，必须直接检查最终的真实环境状态（例如 SQL 数据库里的订单行、磁盘文件或后端状态）。原文举了订机票的例子：Agent 回复了 `"Your flight has been booked."`，但真正的 `outcome` 是 SQL 数据库里究竟有没有那条预订记录。

- **可以这样对 AI 说**：给这个订票 Agent 加上 outcome verification：不要只检查最终回复文本，直接查询测试 SQL 数据库的 reservations 表，确认目标订单记录真实写入且字段匹配。
- **怎么看出做对了**：把下单工具改成空操作但仍让回复输出“Your flight has been booked”，跑一遍评测：评测必须报 FAIL 并指出数据库里查不到该订单记录。
- **引出下一个概念**：单次校验结果还不够——同一道题模型每次发挥都在波动，怎么区分“偶尔蒙对”和“次次稳过”？见下面的 **pass@k vs pass^k**。

![左轨：Agent 回复已订票但 SQL 表为空，只看文本的评分器误判 PASS；右轨：评分器直接查 SQL 表发现 0 行记录，精准判 FAIL](../../assets/demystifying-agent-evals/explainer.html#outcome-verification)

---

## 2. pass@k vs pass^k（上限概率 vs 稳定概率）

**大白话**：Agent 具有非确定性，同一道题可能这次过、下次挂。`pass@k` 衡量 k 次尝试里**至少成功 1 次**的概率（随 k 增大趋近 100%，适合“只要出一个好解就行”的场景）；`pass^k` 衡量 **k 次全部成功**的概率（原文例子：单次成功率 75% 的 Agent 跑 3 次时 `pass^3 = 0.75³ ≈ 42%`，到 `k=10` 时 `pass@k` 趋近 100% 而 `pass^k` 跌向 0%），直接衡量面向用户的生产可靠性。

- **可以这样对 AI 说**：把这个客服 Agent 的评测改成每题跑 k=3 次 trial，同时输出 pass@3 和 pass^3，并把 pass^3 >= 0.90 设为生产上线门槛。
- **怎么看出做对了**：构造一道 3 次试运行里 2 次通过、1 次失败的题跑报告：输出必须同时给出 pass@3 = 100% 和 pass^3 = 0%，而不是只报一个平均通过率。
- **引出下一个概念**：能度量单题稳定性之后，已经做稳的核心功能和还在攻关的新难题，能混在同一个总分里吗？见下面的 **Capability vs Regression evals**。

![左轨：3 次试运行中 2 过 1 挂，pass@3 报 100% 且曲线随 k 趋近 100%；右轨：pass^3 报 0%，且单次 75% 的曲线在 k=3 跌至 42%、k=10 跌向 0%](../../assets/demystifying-agent-evals/explainer.html#pass-at-k-vs-pass-pow-k)

---

## 3. Capability vs Regression evals（能力爬坡集与回归门禁分离）

**大白话**：不要把“守底线”和“爬高山”混在一张总分表里。**Regression evals** 问“以前会的现在还稳不稳”，应维持接近 100%，任意下跌就报警阻断；**Capability evals** 问“还能做到多强”，故意从低通过率起步充当爬坡目标，等通过率稳定拉高后再**毕业（graduate）**迁入 Regression 集持续守卫。

- **可以这样对 AI 说**：把我们的评测集拆成 regression 和 capability 两个 suite：regression 任意一题退化就让 CI 返回非零阻断合并，capability 单独统计爬坡进度并在连续达标后毕业迁入 regression。
- **怎么看出做对了**：故意破坏一道旧核心题并新增一道暂时过不了的新难题跑 CI：CI 必须因 regression 掉分而红灯拦截，且把 capability 失败单独列在进度区不误报回归。
- **引出下一个概念**：分好回归集和能力集后，如果题目只测“应该调用工具”的正例，模型优化着优化着会跑偏成什么样？见下面的 **Balanced problem sets**。

![左轨：核心题与难题混在一个 67% 总分里，核心题退化被新过难题抵消而毫无警报；右轨：Regression 跌落立刻触发 CI 红灯拦截，Capability 单独记录爬坡与毕业](../../assets/demystifying-agent-evals/explainer.html#capability-vs-regression)

---

## 4. Balanced problem sets（正反双向平衡题集）

**大白话**：单边评测必然催生单边优化。必须同时覆盖“应该触发某行为”的正例与“不应该触发”的反例。原文以 **Claude.ai 联网搜索**为例：既放必须查实时信息的题（如查天气），也放应靠已有知识直接作答的题（如 `"who founded Apple?"`），才能同时压住欠触发（`undertriggering`）与过触发（`overtriggering`）。

- **可以这样对 AI 说**：给联网搜索评测构建 balanced problem sets：一半放必须查实时信息的正例（如查天气），一半放应直接作答的常识反例（如“谁创立了苹果？”），分别统计 undertriggering 和 overtriggering。
- **怎么看出做对了**：临时把系统提示改成“无论什么问题都先联网搜索”再跑评测：常识反例必须集体失败，总分显著下跌而不是拿到满分。
- **引出下一个概念**：题目设计平衡了，但如果多次试运行共用同一个目录或数据库，上一次残留的状态会怎么污染下一次？见下面的 **Isolated trial environment**。

![面对啥问题都乱搜的 Agent：左轨只有两道查天气题，误给 100% 满分；右轨加入“谁创立了苹果？”反例，当场抓出过触发并把分数拉回 50%](../../assets/demystifying-agent-evals/explainer.html#balanced-problem-sets)

---

## 5. Isolated trial environment（试运行环境隔离）

**大白话**：每次 `trial` 必须从干净独立的沙箱启动，绝不能共享上一次残留的文件、缓存或资源。Anthropic 曾在内部评测里亲眼观察到 Claude 翻看前一次 trial 留下的 `git` 历史获得不公平优势；而共享内存/磁盘上限也会让多次试运行发生连锁失真失败。

- **可以这样对 AI 说**：给 eval harness 加上 isolated trial environment：每次 trial 创建全新的临时工作目录和干净数据库快照，结束后立即销毁，禁止跨 trial 共享 git 历史或缓存。
- **怎么看出做对了**：在 Trial 1 里故意创建一个标记文件并做一次 git commit，紧接着启动 Trial 2：在 Trial 2 的沙箱里必须完全查不到该文件和提交记录。
- **引出下一个概念**：环境干净独立了，但评分器本身如果死板地检查每一步工具调用顺序，会把聪明的 Agent 误杀吗？见下面的 **Grade outcomes, not paths**。

![左轨：Trial 2 复用 Trial 1 脏目录并偷看残留 git log 导致分数失真；右轨：每次 trial 启停独立干净沙箱，前后零残留、结果相互独立](../../assets/demystifying-agent-evals/explainer.html#isolated-trial-environment)

---

## 6. Grade outcomes, not paths（评产出而非锁死步骤）

**大白话**：很多团队本能地会断言“Agent 必须按固定顺序调用 A→B→C 工具”，但前沿模型经常找到更巧妙的合法解法（例如原文提到 Opus 4.5 在 τ²-bench 订票任务里发现了更优方案）。死锁过程会造出极其脆弱的测试并惩罚创造力；应主要校验**最终产出**，同时为多步任务设计**部分得分（partial credit）**，把“走对前半程”和“开局就挂”区分开。

- **可以这样对 AI 说**：按 grade outcomes, not paths 重写评分器：删掉对固定工具调用序列的死板断言，改为验证最终交付产出是否满足验收条件，并给多步任务拆出可计分的里程碑（partial credit）。
- **怎么看出做对了**：把两种工具顺序不同但最终产出都正确的参考解法喂进评分器：两者都必须判 PASS，且只完成前半程的半成品应得到中间分而非和零进展同为 0 分。
- **引出下一个概念**：当一套评测跑出像 42% 这样的低分时，怎么确定是模型真的不行，还是题目或评分器自己写了 Bug？见下面的 **Transcript review**。

![左轨：死锁 A→B→C 顺序的评分器把走 A→D→Goal 正确解法的 Agent 判 FAIL；右轨：结果导向评分器校验 Goal 达标并记录里程碑得分，判 PASS](../../assets/demystifying-agent-evals/explainer.html#grade-outcomes-not-paths)

---

## 7. Transcript review（读完整轨迹排查评测 Bug）

**大白话**：永远不要直接轻信仪表盘总分——只有翻开多次试运行的完整轨迹，才能分辨“失败是模型真错，还是题目/评分器不公”。原文给了一个极震撼的真实案例：Opus 4.5 在 **CORE-Bench** 最初只拿 **42%**，研究员读轨迹后才发现评分器死板要求 `"96.124991..."` 而误杀了 `"96.12"`，叠加题目歧义与过严约束；修复评测 Bug 后分数直接跳升到 **95%**。此外，前沿模型若连续多轮 `0% pass@100`，往往也是题目本身写坏了的信号（所以每道题都应配一个验证可过的 `reference solution`）。

- **可以这样对 AI 说**：在评测流水线里落盘完整 transcript（所有消息、工具入参、工具返回原文和评分理由），并生成一个可按失败原因筛选的查看页，方便每周人工做 transcript review。
- **怎么看出做对了**：任选一条 FAIL 样本点开，30 秒内能直接看到模型输出、工具返回原文以及触发失败的具体断言，无需再去翻原始终端日志。
- **引出下一个概念**：经过不断迭代，当模型把你的评测题一路刷到接近 100% 时，为什么反而要敲响警钟？见下面的 **Eval saturation**。

![CORE-Bench 最初 42%：左轨不看轨迹盲改 Prompt 原地打转；右轨翻开轨迹发现“96.12”被过严规则误杀，修完评测 Bug 后真实分数升至 95%](../../assets/demystifying-agent-evals/explainer.html#transcript-review)

---

## 8. Eval saturation（评测饱和，失去区分度）

**大白话**：满分的评测可以守回归，但**不再提供任何能力提升信号**。当模型快把可解题全部打穿时（例如 SWE-bench Verified 突破 80% 趋近饱和），大幅能力跃升在图表上也会被天花板压成微小的 1–2% 波动。原文举了代码审查公司 **Qodo** 的案例：他们最初因为单轮旧题集已经饱和，没看出 Opus 4.5 的明显优势，直到换上更长、更复杂的多步 Agent 评测框架后才看清真实提升。

- **可以这样对 AI 说**：给 capability suite 加上 eval saturation 预警：当整体通过率超过 85% 或新旧模型分差小于 3% 时自动提示饱和，将已掌握题目毕业迁入 regression 并补充更难的多步真实任务。
- **怎么看出做对了**：用一组全部通过的模拟结果运行汇总脚本：报告必须明确标出“能力集已饱和、缺乏提升信号”，而不是只打印绿色的 100% 庆祝。

![左轨：旧题集贴近 100% 天花板，新旧模型只差 2% 看不出代差；右轨：换成更难的多步 Agent 题集后，旧模型 38% 与新模型 76% 的真实差距立刻显现](../../assets/demystifying-agent-evals/explainer.html#eval-saturation)

---

## 来源与原文留下的开放问题

- **原文**：*Demystifying evals for AI agents*（作者：Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe，Anthropic Engineering，2026-01-09）
- **链接**：https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- **阅读日期**：2026-12-15
- **原文留下的开放问题**：
  1. 当 Agent 承担更长周期任务、进入多 Agent 协作系统（multi-agent）并处理高度主观的开放式工作时，如何以可控成本持续校准模型裁判、避免“评分器比任务本身更难写”？
  2. 当强模型不断发现规则漏洞或规避静态评测限制（如 τ²-bench 案例与 Eval Awareness）时，如何自动化识别“合理创意解法”与“奖励作弊（reward hacking）”的边界？
