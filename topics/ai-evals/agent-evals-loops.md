---
name: agent-evals-loops
description: 三段订票动画，讲清结果核验、重复试验与分组评测。
tags: [ai-evals, agent-eval, anthropic, explainer]
updated: 2026-12-15
source: Codex
---

# Agent 评测：机票真的订好了吗？

查订单，测稳定性，再看升级有没有弄坏老功能。[打开动画整页](../../assets/agent-evals-loops/explainer.html)

## 1. 订票成功了吗？

原文用订机票举例。Agent 说订好了，评分时还要在数据库里查到对应订单。

![只看回复会误判。查订单才能发现预订失败。](../../assets/agent-evals-loops/explainer.html#order)

## 2. 这次能订到，下次呢？

原文假设单次成功率为 75%。独立试三次，至少成功一次（pass@3）和次次成功（pass^3）差多远？

![允许重试，至少一次成功的概率为 98.4%。要求三次全成功，概率只有 42.2%。](../../assets/agent-evals-loops/explainer.html#repeat)

## 3. 升级后总分没变，能放心吗？

回归集查旧功能是否退步，能力集看难题有没有进展。原文建议把稳定通过的难题转入回归集。

![新版改签通过，退票失败。总分仍是 4/6，分开看才发现退步。](../../assets/agent-evals-loops/explainer.html#update)

六道题与版本变化为演示情节。实际应用时，你会把哪些订票操作列为每版必测项？

来源为 Anthropic 的 [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)，2026-01-09 发布，2026-12-15 阅读。