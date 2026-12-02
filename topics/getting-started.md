---
name: getting-started
description: 跨三端 /wiki 沉淀、[[slug]] 双向内链、CONFLICT 冲突标注、原生 SVG / Mermaid 图表美化与一键导出可编辑 Word 的完整用法
tags: [workflow, guide, mdtool]
updated: 2026-12-01
source: MDTool 示例
---

# MDTool 使用与工作流指南

## 一句话结论 (TL;DR)

平时在 **Antigravity / Claude Code / Codex** 聊完有价值的技术细节，直接敲 `/wiki` 自动增量沉淀到本地 Markdown；积累多了运行 `/wiki organize` 自动整理合并；平时在本网页秒搜查阅、实时微调架构图；需要交付时点右上角 **导出 Word** 一键带走图文。

## 整体架构图（原生高颜值 SVG 渲染）

相比默认流程图，原生 `svg` 代码块视觉质感更接近专业技术白皮书，且导出 Word 后右键 **「转换为形状」** 可直接拆散编辑：

```svg
<svg viewBox="0 0 820 340" xmlns="http://www.w3.org/2000/svg" font-family="PingFang SC, Microsoft YaHei, Segoe UI, sans-serif">
  <defs>
    <filter id="cardShadow" x="-8%" y="-8%" width="116%" height="120%">
      <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.06" />
    </filter>
    <marker id="arrowBlue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#3b82f6" />
    </marker>
    <marker id="arrowSlate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#64748b" />
    </marker>
  </defs>

  <rect x="0" y="0" width="820" height="340" rx="14" fill="#ffffff" />

  <!-- Column 1: AI Coding Agents -->
  <rect x="20" y="20" width="198" height="278" rx="12" fill="#eff6ff" stroke="#bfdbfe" stroke-width="1.5" />
  <text x="119" y="48" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1d4ed8">AI 编程对话入口</text>

  <rect x="36" y="66" width="166" height="42" rx="8" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2" filter="url(#cardShadow)" />
  <text x="119" y="92" text-anchor="middle" font-size="13" font-weight="600" fill="#0f172a">Antigravity</text>

  <rect x="36" y="120" width="166" height="42" rx="8" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2" filter="url(#cardShadow)" />
  <text x="119" y="146" text-anchor="middle" font-size="13" font-weight="600" fill="#0f172a">Claude Code</text>

  <rect x="36" y="174" width="166" height="42" rx="8" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2" filter="url(#cardShadow)" />
  <text x="119" y="200" text-anchor="middle" font-size="13" font-weight="600" fill="#0f172a">Codex CLI</text>

  <rect x="36" y="236" width="166" height="40" rx="20" fill="#2563eb" filter="url(#cardShadow)" />
  <text x="119" y="261" text-anchor="middle" font-size="12.5" font-weight="600" fill="#ffffff">输入 /wiki 即时沉淀</text>

  <!-- Arrow 1 -> 2 -->
  <line x1="218" y1="158" x2="268" y2="158" stroke="#3b82f6" stroke-width="2" marker-end="url(#arrowBlue)" />
  <text x="243" y="148" text-anchor="middle" font-size="11" font-weight="600" fill="#2563eb">热上下文</text>

  <!-- Column 2: Local Living Wiki Core -->
  <rect x="276" y="20" width="268" height="278" rx="12" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5" />
  <text x="410" y="48" text-anchor="middle" font-size="13.5" font-weight="700" fill="#0f172a">本地活体 Wiki (~/ai-wiki)</text>

  <rect x="292" y="66" width="236" height="50" rx="8" fill="#ffffff" stroke="#3b82f6" stroke-width="1.4" filter="url(#cardShadow)" />
  <text x="410" y="88" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">_index.md 导航地图</text>
  <text x="410" y="106" text-anchor="middle" font-size="11" fill="#64748b">先查地图，拒绝碎片文档堆砌</text>

  <line x1="360" y1="116" x2="348" y2="136" stroke="#64748b" stroke-width="1.4" marker-end="url(#arrowSlate)" />
  <line x1="460" y1="116" x2="472" y2="136" stroke="#64748b" stroke-width="1.4" marker-end="url(#arrowSlate)" />

  <rect x="292" y="142" width="112" height="58" rx="8" fill="#ecfdf5" stroke="#10b981" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="348" y="167" text-anchor="middle" font-size="12.5" font-weight="700" fill="#065f46">增量合并旧词条</text>
  <text x="348" y="186" text-anchor="middle" font-size="11" fill="#047857">CONFLICT 显式标注</text>

  <rect x="416" y="142" width="112" height="58" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="472" y="167" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e40af">新建主题词条</text>
  <text x="472" y="186" text-anchor="middle" font-size="11" fill="#2563eb">标准 Frontmatter</text>

  <line x1="348" y1="200" x2="365" y2="220" stroke="#64748b" stroke-width="1.4" marker-end="url(#arrowSlate)" />
  <line x1="472" y1="200" x2="455" y2="220" stroke="#64748b" stroke-width="1.4" marker-end="url(#arrowSlate)" />

  <rect x="292" y="226" width="236" height="54" rx="8" fill="#fffbeb" stroke="#f59e0b" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="410" y="249" text-anchor="middle" font-size="12.5" font-weight="700" fill="#92400e">Git 自动留痕 + /wiki organize</text>
  <text x="410" y="268" text-anchor="middle" font-size="11" fill="#b45309">随时 Diff 回滚 · 定期去重修复内链</text>

  <!-- Arrow 2 -> 3 -->
  <line x1="544" y1="158" x2="594" y2="158" stroke="#3b82f6" stroke-width="2" marker-end="url(#arrowBlue)" />
  <text x="569" y="148" text-anchor="middle" font-size="11" font-weight="600" fill="#2563eb">消费交付</text>

  <!-- Column 3: Consumption & Delivery -->
  <rect x="602" y="20" width="198" height="278" rx="12" fill="#f5f3ff" stroke="#ddd6fe" stroke-width="1.5" />
  <text x="701" y="48" text-anchor="middle" font-size="13.5" font-weight="700" fill="#5b21b6">查阅、微调与交付</text>

  <rect x="618" y="68" width="166" height="58" rx="8" fill="#ffffff" stroke="#8b5cf6" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="701" y="92" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">本地 Web 工作台</text>
  <text x="701" y="111" text-anchor="middle" font-size="11" fill="#64748b">秒搜 · 内链 · 在线改图</text>

  <rect x="618" y="142" width="166" height="58" rx="8" fill="#ffffff" stroke="#6366f1" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="701" y="166" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">一键导出 Word</text>
  <text x="701" y="185" text-anchor="middle" font-size="11" fill="#64748b">矢量 SVG + 高清 PNG</text>

  <rect x="618" y="216" width="166" height="58" rx="8" fill="#ffffff" stroke="#10b981" stroke-width="1.3" filter="url(#cardShadow)" />
  <text x="701" y="240" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">按需反哺 AI</text>
  <text x="701" y="259" text-anchor="middle" font-size="11" fill="#64748b">/wiki 查 · 不污染上下文</text>

  <!-- Footer Strip -->
  <text x="410" y="322" text-anchor="middle" font-size="11.5" fill="#64748b">纯本地 Markdown + Git · 零第三方 API Key · 三端共享知识资产</text>
</svg>
```

## 轻量流程图对比（现代美化版 Mermaid · 可一键切手绘风）

日常轻量流程仍可继续用 Mermaid（已升级现代简约圆角配色，点右上角 **「切手绘风」** 还能一键变身手绘白板风格）：

```mermaid
flowchart TD
    A["排查完 Bug / 理清架构"] -->|"/wiki 记住要点"| B{"_index.md 已有词条？"}
    B -->|"是"| C["增量合并 + 标出 CONFLICT"]
    B -->|"否"| D["新建 topics/*.md 词条"]
    C --> E["自动 git commit 留痕"]
    D --> E
```

![Excalidraw 白板图](../assets/getting-started/diagram-mx4bzapx.excalidraw.svg)

> [!TIP] 试试在线改图与双向内链
> - 点击上面 SVG 或 Mermaid 图右上角的 **「编辑」** / **「放大」** / **「切手绘风」** 实时体验；
> - 点击类似 [[_index]] 或其他词条的 `[[slug]]` 标签可以直接在工作台内跳转；
> - 点击右上角 **「导出 Word」** 会自动嵌入矢量 SVG（Word 2019+/365 右键「转换为形状」即可编辑）及 2x 高清 PNG 兜底图。

## 冲突与演进标注示例

当遇到不同环境或互相矛盾的经验时，AI 不会擅自猜谁对，而是显式标出 `CONFLICT` 交给人裁决：

> [!WARNING] CONFLICT (示例：不同环境的超时策略)
> - **来源 A（2026-12-01 / 本地开发环境）**：建议将连接超时设为 `30s` 方便断点调试。
> - **来源 B（2026-12-01 / 生产环境）**：核心链路连接超时不得超过 `3s`，避免雪崩阻塞线程池。

## 关键命令速查

```bash
# 1. 初始化知识库并安装跨三端 /wiki Skill
mdtool init

# 2. 启动本地知识库工作台
mdtool serve --open

# 3. 在任意 AI 对话中沉淀、查阅或全库大整理
/wiki 记住刚才排查 Redis 分布式锁续期失败的根因
/wiki 查 Redis
/wiki organize
```

## 支持的表格与排版效果

| 能力 | 本地工作台 | 导出 Word (.docx) |
| :--- | :--- | :--- |
| Frontmatter 元信息 | 顶部标签卡片展示 | 清晰摘要信息呈现 |
| `[[slug]]` 双向内链 | 一键跳转到对应词条 | 保留清晰词条引用 |
| 原生 `svg` 架构图 | 现代白皮书质感 + 在线编辑 | 纯矢量 SVG + 2x 高清 PNG 双轨嵌入 |
| `mermaid` 流程图 | 现代简约 / 手绘风一键切换 | 矢量 SVG + 2x 高清 PNG 双轨嵌入 |
| 历史变更追溯 | 右上角「更新记录」看 Git Diff | 始终导出最新精炼版本 |
