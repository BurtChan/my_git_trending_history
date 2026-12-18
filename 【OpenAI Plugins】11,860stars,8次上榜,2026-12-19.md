# OpenAI Plugins 项目分析

## 概述

**OpenAI Plugins** 是 OpenAI 官方维护的 Codex 插件示例仓库，收录了一系列精心策划的插件（Plugin）集合。Codex 是 OpenAI 推出的 AI 编码代理，支持终端 CLI 运行、macOS 桌面应用以及 JetBrains IDE 集成，被誉为"AI 代理的指挥中心"。插件系统于 2026 年 3 月正式上线，旨在让开发者能够为 Codex 配置特定任务的工作流，使其从单纯的编码工具扩展为覆盖设计、协作、部署等全流程的智能开发平台。

每个插件存放在 `plugins/<name>/` 目录下，包含必需的 `.codex-plugin/plugin.json` 清单文件，以及可选的 `skills/`（技能工作流）、`.mcp.json`（MCP 服务集成）、`agents/`（子代理）、`commands/`（自定义命令）、`hooks.json`（钩子脚本）和 `assets/`（资源文件）等扩展组件。

## 核心功能

### 插件清单系统

每个插件通过 `.codex-plugin/plugin.json` 清单文件定义元数据和配置，这是插件系统的核心入口。清单文件描述了插件的功能、依赖关系和可用的扩展面（surfaces），确保 Codex 能够正确加载和识别插件能力。

### 技能工作流（Skills）

插件可包含 `skills/` 目录，内含预定义的工作流提示（prompts），指导 Codex 按特定流程执行任务。这种预打包的脚本避免了 Codex 每次从头生成代码，从而降低了幻觉风险并减少推理开销。

### MCP 服务器集成

通过 `.mcp.json` 配置，插件可以接入 Model Context Protocol（MCP）服务器，实现与外部服务（如 GitHub、Gmail、Cloudflare、Vercel 等）的深度集成，使 Codex 获得调用外部 API 和工具的能力。

### 子代理（Sub-agents）

插件可定义专门的子代理，针对特定任务集进行优化，实现多代理协作的开发模式。

### 自定义命令与钩子

`commands/` 目录支持自定义命令，`hooks.json` 支持在特定生命周期事件中自动触发脚本，增强了插件的自动化能力。

## 技术栈

| 技术组件 | 说明 |
|---------|------|
| 主语言 | JavaScript |
| 插件清单 | `.codex-plugin/plugin.json`（JSON 配置） |
| 技能系统 | `skills/` 目录（基于提示词的工作流） |
| 外部集成 | MCP（Model Context Protocol）服务器 |
| 代理扩展 | 插件级别 `agents/` 子代理 |
| 命令系统 | `commands/` 自定义命令 |
| 钩子机制 | `hooks.json` 生命周期钩子 |
| 应用配置 | `.app.json` 应用集成配置 |
| 运行环境 | OpenAI Codex CLI / macOS App / JetBrains IDE |
| 许可证 | 未声明 |

## 亮点

### 官方出品，生态标杆

作为 OpenAI 官方维护的仓库，这是 Codex 插件生态的参考实现和最佳实践模板。仓库不仅提供现成可用的插件，还为社区开发者展示了如何构建高质量的 Codex 插件，具有很高的示范价值。

### 场景覆盖广泛

仓库收录的插件覆盖了从设计到部署的完整开发链路：
- **Figma 插件**：包含 use_figma 工具、Code to Canvas（代码转画布）、Code Connect、设计系统规则等
- **Notion 插件**：支持规划、研究、会议管理和知识捕获
- **iOS/macOS/Web 构建插件**：分别覆盖 SwiftUI 实现、重构、性能优化、调试和 Web 部署
- **Expo/Netlify/Remotion/Google Slides 插件**：支持跨平台移动开发、自动化部署、视频生成和演示文稿制作

### 竞品生态追赶的战略意义

插件系统的推出是 OpenAI 对 Anthropic Claude Code 和 Google Gemini CLI 类似功能的重要回应。通过插件机制，Codex 正从"编码助手"进化为"通用知识工作代理"，扩展至非编码场景。值得注意的是，OpenAI 甚至为 Claude Code 发布了官方 Codex 插件，实现跨平台代理协作。

### 可复制的组织级配置

插件使 Codex 的配置能够在团队成员间标准化和复用，对于企业级部署具有重要价值。开发者可以上传防火墙配置脚本等预打包工作流，确保团队使用一致的开发规范。

## 适用场景

### 设计与开发桥接

通过 Figma 插件，设计师的创意可以无缝转化为代码。Code to Canvas 功能将代码映射回设计稿，Code Connect 建立设计与代码的双向关联，实现真正意义上的设计与开发一体化。

### 全平台应用开发

- **iOS 开发**：利用 build-ios-apps 插件，Codex 可处理 SwiftUI 实现、代码重构、性能优化和调试
- **macOS 开发**：build-macos-apps 插件覆盖 SwiftUI 和 AppKit 工作流
- **Web 开发**：build-web-apps 插件支持部署、UI 构建、支付集成和数据库操作
- **跨平台移动开发**：Expo 插件支持 Expo 和 React Native 生态

### 团队协作与知识管理

Notion 插件将项目规划、技术研究、会议记录和知识沉淀纳入 Codex 工作流，使 AI 代理能够参与团队协作的全过程。

### DevOps 与内容创作

Netlify 插件支持自动化部署流水线；Remotion 插件支持用代码生成视频内容；Google Slides 插件支持自动化演示文稿制作，展现了插件系统超越传统编码的潜力。

## Star 数据

| 指标 | 数值 |
|------|------|
| GitHub Stars | 11,860 |
| Forks | 1,398 |
| 今日新增 Stars | +934 |
| 主语言 | JavaScript |
| 许可证 | 未声明 |
| 创建时间 | 2026-03-04 |
| 仓库地址 | https://github.com/openai/plugins |

---

## 📋 更新记录

### 更新 1 — 2026年9月8日（再次登上 Trending）

**更新原因**：时隔 3 个月再次登上 GitHub Trending 榜单（45 stars today）

**最新动态**：
- Star 数 1,949 → 5,529（+3,580，约 +184%），三个月内接近三倍增长；今日新增 45 Stars，重回性榜
- 作为 OpenAI 官方的 Codex 插件生态参考实现，收录 Figma、Notion、Expo、Netlify、Remotion、Google Slides 等场景的插件示例，持续扩充
- 许可证仍未声明（API license 字段为空），但作为官方仓库对理解 AI 代理插件化方向具有权威参考价值

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| GitHub Stars | 1,949 | 5,529 | +3,580 |
| Forks | 267 | 791 | +524 |

**核心变化概要**：
- Star 增长 3,580，第 2 次登上 Trending
- 插件示例持续丰富，覆盖设计/协作/部署/演示全场景
- Codex 插件化是 OpenAI 将编码代理推向知识工作领域的核心路线


---

### 更新 2 — 2026年9月9日（再次登上 Trending）

**更新原因**：连续第 2 天登上 GitHub Trending 榜单（今日 +105 Stars）

**最新动态**：

- 连续第 2 天在榜，Star 从 5,529 增至 6,048（+519），Forks 从 791 增至 812（+21），官方仓库的持续曝光带来稳定增长。
- 作为 Codex AI 编码代理插件生态的官方参考实现，收录 Figma、Notion、Expo、Netlify、Remotion、Google Slides 等场景插件示例，清单文件 + 技能工作流 + MCP 集成 + 子代理的模块化设计成为社区插件开发的模板。
- 许可证仍未声明（API license 字段为空），但插件化作为 OpenAI 将编码代理推向知识工作领域的核心路线，其参考价值持续放大。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| GitHub Stars | 5,529 | 6,048 | +519 |
| Forks | 791 | 812 | +21 |

**核心变化概要**：

- 连续第 2 天在榜，+519 Stars
- Codex 插件生态官方参考实现持续扩充
- 插件化是 OpenAI 编码代理的核心扩展路线


---

### 更新 3 — 2026年9月10日（连续第三天登上 Trending（9/8-9/10））

**更新原因**：连续第三天登上 GitHub Trending 榜单（9/8-9/10，今日 +83 Stars，API 精确数据）

**最新动态**：

- 连续第 3 天在榜，Star 从 6,048 增至 6,131（+83），Forks 从 812 增至 823（+11），官方仓库曝光带来的增长趋于平稳。
- Codex 插件生态参考实现持续被社区当作插件开发模板，清单文件 + 技能工作流 + MCP 集成 + 子代理的模块化架构成为事实标准。
- 许可证仍未声明（API license 字段为空），插件化路线作为 OpenAI 编码代理战略核心的信号进一步确认。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| GitHub Stars | 6,048 | 6,131 | +83 |
| Forks | 812 | 823 | +11 |

**核心变化概要**：

- 连续第 3 天在榜，+83 Stars
- 插件开发模板价值被社区确认
- 增速放缓但 Fork 仍在增长，派生活跃

### 更新 4 — 2026年12月15日（时隔三个月再次登上 Trending，第 5 次上榜）

**更新原因**：时隔约三个月（9/10 → 12/15）再次登上 GitHub Trending（第 5 次上榜），API 精确数据总 Stars 从 6,131 增至 8,853（+2,722），Forks 从 823 增至 1,169（+346）。

**最新动态**：

- 近期插件目录持续扩张：12 月 14 日 Daybreak local security skills 上架 Codex API-key 目录并更新原型依赖（#450/#444），12 月 10 日 Stack Overflow for Agents 进入 API-key 插件市场（#428），12 月 9 日 Daybreak Red Team 加入目录（#441）
- 安全类插件（Daybreak local security / Red Team、Codex Security 0.1.33）成为近一个月上架主力，插件生态从开发协作向安全运营扩展
- 许可证仍未声明（API license 字段为空），作为 OpenAI 官方 Codex 插件生态参考实现的地位未变

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| GitHub Stars | 6,131 | 8,853 | +2,722 |
| Forks | 823 | 1,169 | +346 |

**核心变化概要**：

1. Stars 6,131 → 8,853（+2,722），三个月潜伏后单日爆发式回归 Trending
2. 安全类插件密集上架：Daybreak local security / Red Team、Stack Overflow for Agents
3. Forks 823 → 1,169（+346），派生与集成活跃度同步回升

---

### 更新 5 — 2026年12月17日（再次登上 Trending，第 6 次上榜）

**更新原因**：再次登上 GitHub Trending（第 6 次上榜），API 精确数据总 Stars 从 8,853 增至 9,876（+1,023），今日新增 1,023 Stars。

**最新动态**：12 月 14 日安全类插件继续扩充：Daybreak local security skills 上架 Codex API-key 目录（#450），Data Analytics 与 Product Design 原型依赖同步更新（#444）。12 月 10 日 Stack Overflow for Agents 加入 API-key 插件市场（#428），12 月 9 日 Daybreak Red Team 上架（#441）。Forks 从 1,169 增至 1,248（+79），安全与数据类插件生态持续扩张。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| GitHub Stars | 8,853 | 9,876 | +1,023 |
| Forks | 1,169 | 1,248 | +79 |

**核心变化概要**：
1. 时隔一天重回榜单，+1,023 Stars，回归热度延续
2. 安全类插件密集上架：Daybreak local security / Red Team、Stack Overflow for Agents
3. Forks 1,169 → 1,248（+79），派生与集成生态持续扩张


---

### 更新 6 — 2026年12月18日（连续第二日登上 Trending，第 7 次上榜）

**更新原因**：连续第二日登上 GitHub Trending（第 7 次上榜），API 精确数据总 Stars 从 9,876 增至 10,926（+1,050），今日新增 1,238 Stars。

**最新动态**：仓库最新提交仍停留在 12 月 14 日（Daybreak local security skills 上架 Codex API-key 目录 #450），本轮上榜无新内容发布，主要由 Codex 生态关注度驱动。Forks 从 1,248 增至 1,319（+71），插件派生与集成持续活跃。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| GitHub Stars | 9,876 | 10,926 | +1,050 |
| Forks | 1,248 | 1,319 | +71 |

**核心变化概要**：
1. 连续第二日在榜（12-17 +1,023 → 12-18 +1,050），正式突破 1 万 Star
2. 无新提交仍单日吸粉过千，官方插件生态的示范效应显著
3. Forks 1,248 → 1,319（+71），第三方插件开发持续升温

### 更新 7 — 2026年12月19日（连续第三日登上 Trending，第 8 次上榜）

**更新原因**：连续第三日登上 GitHub Trending（第 8 次上榜），API 精确数据总 Stars 从 10,926 增至 11,860（+934），今日新增 934 Stars。

**最新动态**：Daybreak Red Team 安全审计插件连升两个版本（12 月 17 日 0.1.14、12 月 18 日 0.1.15，均面向 API-key 用户），安全方向内容更新节奏明显加快。Forks 从 1,319 增至 1,398（+79），插件派生与集成持续活跃。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| GitHub Stars | 10,926 | 11,860 | +934 |
| Forks | 1,319 | 1,398 | +79 |

**核心变化概要**：
1. 连续第三日在榜（12-18 +1,050 → 12-19 +934），总 Star 突破 1.1 万
2. Daybreak Red Team 两日两版本迭代，安全插件成为内容更新主线
3. Forks 1,319 → 1,398（+79），第三方插件开发持续升温

## 总结

OpenAI Plugins 仓库是 Codex AI 编码代理插件生态的官方参考实现，标志着 OpenAI 将 Codex 从编码工具推向更广阔的知识工作领域。插件系统的设计理念强调模块化、可组合和可复用——通过清单文件、技能工作流、MCP 集成和子代理等组件，开发者可以为 Codex 定制专属能力。当前仓库已收录涵盖 Figma 设计、Notion 协作、iOS/macOS/Web 全平台开发、Expo 跨平台、Netlify 部署、Remotion 视频和 Google Slides 演示等场景的插件示例，单日新增 1,238 Star 的回归热度反映出社区对 AI 代理插件化趋势的强烈关注。尽管许可证尚未声明，但作为 OpenAI 官方出品，该仓库对理解 AI 编码代理的未来发展方向具有重要的参考价值。

*数据来源：GitHub 仓库 (openai/plugins)，2026 年 12 月 19 日访问*
*首次分析：2026 年 6 月 | 最近更新：2026 年 12 月 19 日*
