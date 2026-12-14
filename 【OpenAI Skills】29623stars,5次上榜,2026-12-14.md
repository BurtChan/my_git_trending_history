# OpenAI Skills 项目分析

## 项目名称
**OpenAI Skills** — OpenAI 官方的 Codex 技能（Agent Skills）目录仓库：以「文件夹即技能」的形式为 AI 智能体打包可复用能力，一次编写、处处可用
- **GitHub**: [openai/skills](https://github.com/openai/skills)
- **许可证**: 各技能目录内含独立 LICENSE.txt（仓库级无统一许可证）

---

## 项目概述
openai/skills 是 OpenAI 官方维护的 **Skills Catalog for Codex**——Codex 智能体的技能目录仓库。所谓 Agent Skills，是指令（instructions）、脚本（scripts）与资源（resources）组成的文件夹，AI 智能体可以自动发现并调用它们去完成特定任务，实现「一次编写、处处使用」（write once, use everywhere）。这一机制遵循 agentskills.io 的开放标准，是 2025 年以来 Agent Skills 生态（Anthropic、Google、社区技能库先后爆发）在 OpenAI 阵营的官方落子。

仓库创建于 2025 年 11 月，共 114 次提交。技能按三层目录组织：`.system`（Codex 最新版自动内置）、`.curated`（官方精选，可按名安装）、`.experimental`（实验性技能，需指定目录安装）。安装方式统一通过 Codex 内置的 `$skill-installer` 命令完成，支持按名安装、按目录安装或直接给 GitHub 目录 URL 安装，安装后重启 Codex 即生效。

值得注意的是，仓库首页已标注 **deprecated（已弃用）**：当前 Codex 技能与插件示例已迁移至 openai/plugins 仓库，自定义技能请按官方 Build plugins 指南构建 skill-only 插件。因此本项目更接近一个「历史里程碑 + 生态引爆点」——它是 Agent Skills 浪潮中 OpenAI 的起点仓库，即便已宣布弃用仍在持续吸星（当前 25.5K stars、1.7K forks，今日 +44），说明社区对官方技能目录的高度关注。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| 技能目录 | `.system`（自动内置）、`.curated`（官方精选）、`.experimental`（实验性）三层组织 |
| $skill-installer | Codex 内置安装器，支持按名/按目录/按 GitHub URL 三种安装方式 |
| gh-address-comments 等精选技能 | 官方精选技能可 `$skill-installer gh-address-comments` 一键安装 |
| create-plan 等实验技能 | 实验性技能从 `.experimental` 文件夹指定安装 |
| 开放标准对齐 | 遵循 agentskills.io 的 Agent Skills 开放标准 |
| 贡献机制 | contributing.md 规范社区技能提交流程 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 技能载体 | Markdown 指令 + 脚本 + 资源的文件夹结构 |
| 运行环境 | OpenAI Codex CLI / IDE 集成 |
| 安装通道 | $skill-installer（Codex 内置） |
| 标准协议 | agentskills.io Agent Skills 开放标准 |
| 语言 | Python（主语言） |

---

## 项目亮点

### 官方背书的技能生态起点
作为 OpenAI 官方仓库，它是 Codex 技能生态的规范制定者与首发目录。虽然已宣布迁移到 openai/plugins，但其三层目录结构（system/curated/experimental）与安装器交互范式被后续生态广泛沿用。

### 「文件夹即技能」的极简哲学
技能不需要注册中心、不需要包管理器，就是一个含指令与脚本的文件夹——这与 Claude Skills、agentskills.io 开放标准完全同构，跨厂商通用。

### 弃用后仍在增长的星标曲线
25.5K stars / 1.7K forks / 138 watchers，即便 README 顶部挂着 deprecated 警告仍在吸星，反映出 Agent Skills 是当前 AI 工具生态最热的赛道之一，官方动作天然自带流量。

---

## 应用场景

### Codex 用户扩展智能体能力
安装官方精选技能（如 gh-address-comments）让 Codex 获得处理 PR 评论、规划任务等专项能力，无需自行编写提示词工程。

### 技能开发者学习官方范式
研究 `.curated` 与 `.experimental` 目录中官方技能的写法（指令组织、脚本封装、LICENSE 规范），是开发自定义 skill-only 插件的最佳参考。

### 跨生态技能标准研究者
对齐 agentskills.io 开放标准，可与 Anthropic Skills、Google Skills 等横向对比，理解「技能」作为 Agent 生态通用原语的演进路径。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ Stars | 29,623 |
| 🍴 Forks | 2,116 |
| 📈 今日新增 | 99 stars |
| 💬 主要语言 | Python |
| 📅 创建时间 | 2025-11-25 |

---

## 📋 更新记录

### 更新 1 — 2026 年 9 月 7 日（再次登上 Trending）
**原因：同日再度上榜（早间首登后持续吸星），单日累计 +240 stars。**


**最新动态**：
- 该仓库已标注 deprecated，Codex 技能与插件示例正式迁移至 openai/plugins 仓库，但社区关注热度不减反增
- 半日内 Star 从 25,548 增至 25,788（+240），Forks 增至 1,736
- Agent Skills 赛道整体持续发酵，官方起点仓库的「生态考古」价值被持续挖掘

**核心变化概要**：
- 单日累计 +240 stars，deprecated 状态下仍保持高吸星速度
- Forks +10，生态迁移讨论带动示例代码引用
- 仓库本身代码冻结，热度完全由 Agent Skills 生态话题驱动

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 25,548 | 25,788 | +240 |
| 总 Forks | 1,726 | 1,736 | +10 |

---

### 更新 2 — 2026 年 9 月 8 日（连续第三日在榜（streak 特例更新））
**原因：连续第 3 天出现在 Trending（9/6-9/8），虽单日 +159 未达 500 阈值，按连续在榜特例更新。**


**最新动态**：
- Star 数从 25,788 增至 25,947（+159），Forks 从 1,736 增至 1,745（+9）
- 仓库维持 deprecated 状态（技能与插件示例已迁移至 openai/plugins），但「生态起点」的考古与引用价值使其连续 3 日在榜
- Agent Skills 赛道整体热度不减，官方规范仓库的示范效应仍在持续引流

**核心变化概要**：
- 连续 3 日在榜（9/6、9/7、9/8），deprecated 仓库的持续吸星能力罕见
- 单日 +159 stars，增速较昨日（+240）有所回落但仍稳定
- 代码冻结状态下热度完全由生态话题驱动

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 25,788 | 25,947 | +159 |
| 总 Forks | 1,736 | 1,745 | +9 |


---

### 更新 3 — 2026 年 9 月 9 日（连续第四日在榜（streak 特例更新））

**更新原因**：连续第 4 日在榜，Star 单日增长 +483（streak 特例）。

**最新动态**：OpenAI Skills 连续第四日在榜，Star 从 25,947 增长至 26,430（+483），Forks 从 1,745 增至 1,773（+28）。作为 OpenAI 官方的 Agent Skills 仓库，处于「skills 生态取代 plugins 生态」讨论的中心——榜单上 Marketing Skills、Andrej Karpathy Skills、Superpowers 等多个 skills 类项目同时高频在榜，整个 Agent Skills 赛道正在形成集体爆发。

| 指标 | 上次记录 | 最新数据 | 变化 |
|---|---|---|---|
| 总 Stars | 25,947 | 26,430 | +483 |
| 总 Forks | 1,745 | 1,773 | +28 |
| 今日新增 | — | 483 stars | — |

**核心变化**：
- Star 25,947 → 26,430（+483），Forks 1,745 → 1,773（+28）
- 连续第四日在榜（streak 特例更新），持续保持 Trending 曝光


### 更新 4 — 2026 年 12 月 14 日（时隔三个多月再次上榜）

**更新原因**：项目时隔三个多月（9 月 9 日 → 12 月 14 日）再次登上 GitHub Trending，Stars 26,430 → 29,623（+3,193），Forks 1,773 → 2,116（+343）。

**最新动态**：
- 仓库自 6 月 22 日宣布弃用（Deprecate skills repository，#496）后已停止功能更新，最后一次提交停留在 6 月 24 日的 skill installer 指引调整
- 弃用不影响吸星：官方将用户导向 openai/plugins 插件目录，但本仓库作为 Agent Skills 范式的起源样本，三个多月仍净增 3,193 Star，今日单日 +99
- 现象解读：Agent Skills 生态热度由社区侧（各类 awesome-skills、Karpathy Skills 等衍生项目）持续反哺，开发者溯源地访问推高本仓库数据

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|---|---|---|---|
| 总 Stars | 26,430 | 29,623 | +3,193 |
| 总 Forks | 1,773 | 2,116 | +343 |
| 今日新增 | — | 99 stars | — |

**核心变化概要**：
- 已弃用仓库三个月净增 3,193 Star（+12.1%），「死了还在涨」印证 Agent Skills 已成为独立生态概念
- 官方重心转向 openai/plugins，本仓库定位从活跃目录转为范式起源的参考样本
- 第 5 次上榜

---

## 总结
OpenAI 官方 Codex 技能目录仓库，Agent Skills 浪潮在 OpenAI 阵营的起点；虽已宣布迁移至 openai/plugins，仍是理解官方技能组织范式与生态演进的关键样本。

---

*数据来源：GitHub 仓库 (openai/skills)，2026 年 12 月访问*
*首次分析：2026 年 9 月 7 日 | 最近更新：2026 年 12 月 14 日*
