---
name: agent-evals-flight
description: 用订机票的例子，互动理解结果核验、重复试验与回归评测。
tags: [ai-evals, agent-eval, anthropic, explainer]
updated: 2026-12-15
source: Codex
---

# 机票真的订好了吗？三张图读懂 Agent 评测

[打开完整交互图解](../../assets/agent-evals-flight/explainer.html)

![回复相同，订单状态决定是否通过。](../../assets/agent-evals-flight/explainer.html#order)

![单次成功率 75%，独立试 3 次，至少成功一次的概率约 98%，次次成功只有约 42%。](../../assets/agent-evals-flight/explainer.html#trials)

![改签进步抵消了退票退化，总分掩盖了问题。](../../assets/agent-evals-flight/explainer.html#release)

改编自 Anthropic 的 [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)。机票案例细节及六道测试题为演示设计。