# Figma MCP Server Guide 项目分析

## 项目名称
**Figma MCP Server Guide** — Figma 官方 MCP 服务器使用指南与配套 Agent Skills 合集
- **GitHub**: [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
- **许可证**: 未标注（Figma Developer Terms 约束下的官方文档仓库）

---

## 项目概述

这个仓库是 Figma 官方维护的 MCP（Model Context Protocol）服务器使用指南，同时也是 Figma 官方 Agent Skills 的分发载体。它把 Figma 的设计能力——读取设计上下文、从设计稿生成代码、甚至反向写入画布——通过标准化 MCP 协议暴露给 Claude Code、Cursor、VS Code Copilot、Gemini CLI 等主流 AI 编码客户端。

仓库内含 `.claude-plugin`、`.cursor-plugin`、`figma-power`、`skills-figquery`、`workflow-skills` 等多个 skill 目录，为不同客户端提供开箱即用的技能包：实现设计稿、通过 Code Connect 复用组件、建立设计系统规则、规范素材处理等。Figma 官方插件的推荐安装方式（Cursor `/add-plugin figma`、Claude Code `claude plugin install figma@claude-plugins-official`）背后引用的就是这里维护的配置与技能。

核心价值在于**打通「设计 → 代码」与「代码 → 设计」的双向通道**：正向是选中 Figma frame 生成代码、提取变量/组件/布局数据进 IDE；反向（Beta，远程服务器）是让 Agent 直接在 Figma 文件中创建和修改 frame、组件、变量与自动布局，以设计系统为唯一事实源。官方还推出了「从网页生成 Figma 设计」能力（灰度中），进一步模糊设计与代码的边界。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| 设计上下文提取 | 把 Figma 变量、组件、布局数据直接拉进 IDE，贴合设计系统工作流 |
| 设计稿生成代码 | 选中 frame 一键转代码，适合新流程开发与功能迭代 |
| 写入画布（Beta） | Agent 直接创建/修改原生 Figma 内容：frame、组件、变量、自动布局 |
| 占位图生成 | `generate_image` + `upload_assets`，在素材缺失时生成并应用占位图 |
| Code Connect | 复用真实组件提升生成代码一致性 |
| 网页转 Figma 设计 | 从 AI 编码 Agent 捕获/导入网页为 Figma 设计（灰度发布） |
| 官方 Skills 合集 | figma-use、figma-code-connect、figma-generate-design 等技能包 |
| 多客户端接入 | VS Code、Cursor、Claude Code、Gemini CLI 及任意支持 Streamable HTTP 的客户端 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 协议 | MCP（Model Context Protocol），远程 HTTP 服务 `https://mcp.figma.com/mcp` |
| 客户端插件 | Claude Code Plugin、Cursor Plugin、Gemini CLI Extension |
| Skills 载体 | Agent Skills（figma-power / workflow-skills / skills-figquery 等目录） |
| 内容格式 | Markdown 指南 + server.json / .mcp.json 配置 |
| 配额模型 | 按订阅分层限流（免费 6 次/月；Dev/Full 席位按 REST API Tier 1 每分钟限流） |

---

## 项目亮点

### 1. 设计工具官方入场 MCP 生态
Figma 是第一批以官方身份深度投入 MCP 的设计平台，指南 + 插件 + Skills 三件套让「设计上下文进 Agent」从第三方 hack 变成官方支持的工作流。

### 2. 双向工作流（读设计 + 写画布）
不只是「看图生成代码」：写入画布能力让 Agent 能按设计系统直接产出和修改 Figma 内容，设计文件本身成为 Agent 的可操作对象。

### 3. Skills 即最佳实践
官方把「怎么正确调用 Figma 工具」沉淀为技能包（如 figma-use 规定 Plugin API 执行规则、每次调用最多 10 个逻辑操作等），显著降低 Agent 幻觉与误操作。

### 4. 限额策略清晰透明
免费层 6 次/月、付费层按分钟限流且与 REST API 对齐——对团队评估接入成本非常友好。

---

## 应用场景

### 1. 设计稿到代码的工程化
产品团队把选中 frame 交给 Claude Code/Cursor 生成实现代码，配合 Code Connect 保证产出与现有组件库一致。

### 2. 设计系统维护自动化
用 Agent 批量更新变量、组件与自动布局，让设计系统文档与实现保持同步。

### 3. 快速原型反向沉淀
「网页转 Figma」能力让已有页面可以快速转回设计文件，便于设计评审与二次加工。

### 4. 团队规范化协作
把设计规则写进 Agent 的 rules/skills，保证团队成员与 AI 生成物遵循同一套设计预期。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| 总 Stars | ⭐ 2,396 |
| 总 Forks | 🍴 303 |
| 今日新增 | 📈 +14 |
| 主要语言 | Python |
| 创建时间 | 2025-08-05 |
| 项目阶段 | Beta |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 6 日（连续第二天在榜，第 2 次上榜）

**更新原因**：项目再次登上 GitHub Trending（第 2 次上榜，连续第二天），总 Stars 从 2,281 增至 2,396（+115，API 精确数据），Forks 从 230 增至 303（+73）。

**最新动态**：官方 Figma Skills 保持高频迭代节奏：12 月 3 日将 Figma 与 FigQuery skills 更新至 2.2.257（#142），12 月 2 日至 2.2.254（#141），11 月 30 日至 2.2.246（#140）——三天内连发三个版本，反映官方持续把「设计→代码」最佳实践快速沉淀进 Skills。仓库无正式 release，skills 版本更新是其主要迭代载体。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 2,281 | 2,396 | +115 |
| 总 Forks | 230 | 303 | +73 |

**核心变化概要**：

- 连续第二天在榜，单日增长 +115（较昨日 +7 显著加速）
- 官方 Figma/FigQuery skills 三天内迭代三个版本（2.2.246 → 2.2.257）
- Forks 230 → 303（+73），社区复制与二次开发热度上升

## 总结

Figma MCP Server Guide 代表了设计工具官方拥抱 AI Agent 的标准姿势：以 MCP 协议为桥梁、以官方 Skills 沉淀最佳实践、以「读设计 + 写画布」双向能力把设计文件变成 Agent 可直接操作的对象——对任何「设计→代码」工作流团队，这都是当前最正统的接入入口。

---

*数据来源：GitHub 仓库 (figma/mcp-server-guide)，2026 年 12 月访问*
*首次分析：2026 年 12 月 | 最近更新：2026 年 12 月 6 日*
