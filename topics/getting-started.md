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
<svg viewBox="0 0 720 318" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif">
  <defs>
    <marker id="headInk" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#17211c" />
    </marker>
    <marker id="headMuted" viewBox="0 0 10 10" refX="8" refY="5" markerUnits="userSpaceOnUse" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#56625b" />
    </marker>
  </defs>

  <rect x="0" y="0" width="172" height="282" rx="10" fill="#f3f6f4" />
  <text x="14" y="27" font-size="12" font-weight="600" fill="#56625b">AI 编程对话入口</text>
  <rect x="14" y="46" width="144" height="44" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="73" font-size="13" font-weight="600" fill="#17211c">Antigravity</text>
  <rect x="14" y="98" width="144" height="44" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="125" font-size="13" font-weight="600" fill="#17211c">Claude Code</text>
  <rect x="14" y="150" width="144" height="44" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="28" y="177" font-size="13" font-weight="600" fill="#17211c">Codex CLI</text>
  <path d="M 86 198 V 214.5" fill="none" stroke="#56625b" stroke-width="1.2" marker-end="url(#headMuted)" />
  <rect x="14" y="218" width="144" height="44" rx="6" fill="#1d6b52" />
  <text x="28" y="245" font-size="12.5" font-weight="600" fill="#ffffff">输入 /wiki 即时沉淀</text>

  <path d="M 180 141 H 218.5" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="200" y="130" text-anchor="middle" font-size="11" fill="#56625b">热上下文</text>

  <rect x="228" y="0.6" width="264" height="280.8" rx="10" fill="#f3f6f4" stroke="#1d6b52" stroke-width="1.2" />
  <text x="242" y="27" font-size="12" font-weight="600" fill="#1d6b52">本地活体 Wiki</text>
  <text x="478" y="27" text-anchor="end" font-size="11" font-family="'SF Mono', Menlo, Consolas, monospace" fill="#56625b">~/ai-wiki</text>
  <rect x="242" y="46" width="236" height="50" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="256" y="67" font-size="13" font-weight="600" fill="#17211c">_index.md 导航地图</text>
  <text x="256" y="85" font-size="11" fill="#56625b">先查地图，拒绝碎片文档堆砌</text>
  <path d="M 360 96 V 110 H 298 V 120.5" fill="none" stroke="#56625b" stroke-width="1.2" marker-end="url(#headMuted)" />
  <path d="M 360 110 H 422 V 120.5" fill="none" stroke="#56625b" stroke-width="1.2" marker-end="url(#headMuted)" />
  <rect x="242" y="124" width="113" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="254" y="147" font-size="12.5" font-weight="600" fill="#17211c">增量合并旧词条</text>
  <text x="254" y="166" font-size="11" fill="#8a4b12">标出 CONFLICT</text>
  <rect x="365" y="124" width="113" height="56" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="377" y="147" font-size="12.5" font-weight="600" fill="#17211c">新建主题词条</text>
  <text x="377" y="166" font-size="11" fill="#56625b">标准 Frontmatter</text>
  <path d="M 298 180 V 194 H 422 V 180" fill="none" stroke="#56625b" stroke-width="1.2" />
  <path d="M 360 194 V 204.5" fill="none" stroke="#56625b" stroke-width="1.2" marker-end="url(#headMuted)" />
  <rect x="242" y="208" width="236" height="54" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="256" y="230" font-size="12.5" font-weight="600" fill="#17211c">Git 自动留痕 + /wiki organize</text>
  <text x="256" y="248" font-size="11" fill="#56625b">随时 Diff 回滚 · 定期去重修复内链</text>

  <path d="M 500 141 H 538.5" fill="none" stroke="#17211c" stroke-width="1.4" marker-end="url(#headInk)" />
  <text x="520" y="130" text-anchor="middle" font-size="11" fill="#56625b">消费交付</text>

  <rect x="548" y="0" width="172" height="282" rx="10" fill="#f3f6f4" />
  <text x="562" y="27" font-size="12" font-weight="600" fill="#56625b">查阅、微调与交付</text>
  <rect x="562" y="46" width="144" height="60" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="576" y="72" font-size="13" font-weight="600" fill="#17211c">本地 Web 工作台</text>
  <text x="576" y="91" font-size="11" fill="#56625b">秒搜 · 内链 · 在线改图</text>
  <rect x="562" y="124" width="144" height="60" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="576" y="150" font-size="13" font-weight="600" fill="#17211c">一键导出 Word</text>
  <text x="576" y="169" font-size="11" fill="#56625b">矢量 SVG + 高清 PNG</text>
  <rect x="562" y="202" width="144" height="60" rx="6" fill="#ffffff" stroke="#c9d3cd" />
  <text x="576" y="228" font-size="13" font-weight="600" fill="#17211c">按需反哺 AI</text>
  <text x="576" y="247" font-size="11" fill="#56625b">/wiki 查 · 不污染上下文</text>

  <text x="0" y="310" font-size="11" fill="#56625b">纯本地 Markdown + Git · 零第三方 API Key · 三端共享知识资产</text>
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
