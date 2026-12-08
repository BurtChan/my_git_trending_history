# ICM Architect 项目分析

## 项目名称

**icm-architect** — 把任何流程、想法或问题设计成 ICM 工作区的 Agent Skill（用文件夹结构充当 Agent 架构）

- **GitHub**: [RinDig/icm-architect](https://github.com/RinDig/icm-architect)
- **许可证**: MIT
- **语言**: Python（标准库脚本，可选）
- **创建时间**: 2026 年 7 月
- **关联论文**: [Interpretable Context Methodology: Folder Structure as Agent Architecture](https://arxiv.org/abs/2603.16021)（Van Clief & McDermott）

---

## 项目概述

icm-architect 是一个遵循开放 [Agent Skills](https://agentskills.io) 格式的 Agent 技能，作用是把任何流程、想法或问题「ICM 化」——即设计成一个 **ICM 工作区**（Interpretable Context Methodology，可解释上下文方法论），或者把既有的文件夹、仓库、笔记库重构为这种形态。它的核心主张极为激进：**用结构替代编排代码**。编号文件夹承载执行顺序，层级目录承载上下文范围，纯 Markdown 文件承载状态——一个 Agent 只要在正确的时机读到正确的文件，就能完成多 Agent 框架需要整套编排代码才能做到的事，而人随时可以打开任意文件夹直接查看系统状态。

项目自带一篇 arXiv 论文背书，方法论层面提出了三种原语：**sequence**（编号步骤，每步输出即下步输入）、**shelf**（同构文件的文件夹）、**catalog**（指向下级的小文件）。五种形态（Pipeline 流水线、Record library 记录库、Knowledge bundle 知识包、Context map 上下文地图、System map 系统地图）都是这三种原语上的「配方」，且可以相互嵌套。由于输出物是纯文件夹 + Markdown、以 `AGENTS.md` 为入口文件，工作区不依赖任何一家厂商——Codex、Gemini CLI、Claude Code、Cursor、GitHub Copilot、Hermes Agent 等所有读取 SKILL.md 的 Agent 都能直接使用。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| Build 构建模式 | 从你对工作的描述中提取已有结构（阶段、检查点、稳定项 vs 每次运行的变量），选定形态，脚手架出最小可用工作区 |
| Restructure 重构模式 | 审计既有文件夹，将每个文件分类（catalog / contract / factory / product / dead），找出引用关系，生成迁移地图待批准后执行迁移并验证 |
| 五种工作区形态 | Pipeline、Record library、Knowledge bundle（含从转录与研究材料构建、逐句溯源的特例）、Context map、System map，可混合嵌套 |
| 每步检查点 | 每个步骤以 check 结尾（一个人、一个脚本或一个小模型），错误在下一步放大前被截获 |
| Walk test 验证 | 用「无记忆 Agent」做走查测试：仅凭文件即可定位、行动并报告状态，否则不通过 |
| 附属工具脚本 | 标准库 Python 3 脚本：链接/输入路径解析检查、工作区交互式关系图绘制、索引生成、引用与原文比对 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 技能格式 | 开放 Agent Skills 格式（SKILL.md + references/ + assets/templates/ + scripts/） |
| 工作区载体 | 纯文件夹 + Markdown，入口文件 `AGENTS.md` |
| 工具脚本 | Python 3 标准库（无第三方依赖），可选、可跳过 |
| 方法论 | ICM（Interpretable Context Methodology），配 arXiv 论文 |
| 兼容客户端 | Codex、Gemini CLI、Claude Code、Claude apps、Cursor、GitHub Copilot、Hermes Agent 等一切读 SKILL.md 的 Agent |

---

## 项目亮点

### 1. 「结构即架构」的反框架思路

主流多 Agent 方案比拼的是编排框架的代码能力，ICM 反其道而行：把编排职责全部下放给文件系统结构，Agent 的「工作流引擎」就是一个个编号文件夹。这带来两个直接收益——系统状态对人类完全可读（打开文件夹即审计），且零供应商锁定（换任何模型、任何 Agent 客户端，工作区原样可用）。

### 2. 方法论有论文背书 + 可验证

不是又一个「prompt 集合」型技能：ICM 方法论发表了 arXiv 论文，且内置 walk test 验收标准——一个没有记忆的 Agent 必须仅凭文件完成定位、行动、汇报。这把「工作区设计得好不好」从主观感觉变成了可执行的测试。

### 3. Restructure 模式把存量资产迁移做成了安全流程

对已有文件夹/仓库/笔记库的重构不是直接动手，而是先分类每个文件的角色（catalog/contract/factory/product/dead）、扫描引用关系、生成迁移地图、等待人工批准，再迁移并验证。对有大量存量笔记或老仓库的用户，这是低风险的接入路径。

### 4. 一次安装多端可用

一份拷贝放在 `~/.agents/skills/` 即可同时服务 Codex 与 Gemini CLI，Hermes Agent 通过 `skills.external_dirs` 指向同一目录，Claude apps 则打包 zip 上传。技能本身 23 个文件、945 行，体量轻，标准库 Python 脚本对无 shell 环境的 Agent 也友好（可跳过）。

---

## 应用场景

### 个人知识库与笔记库结构化

Obsidian/笔记库常年累积后文件角色混乱，用 Restructure 模式审计分类、生成迁移地图后一次性梳理成可导航的知识包（Knowledge bundle），且每个引用都能溯源到原文。

### 把团队 SOP 变成 Agent 可执行的工作区

团队的流程文档往往是散文，Agent 无法可靠执行。用 Build 模式把 SOP 的阶段、检查点、稳定输入输出抽取出来，脚手架成 Pipeline 工作区，任何 Agent 拿到文件夹即可按编号步骤执行，人工 check 点自然嵌入。

### 多 Agent 项目替代方案

小团队想用多 Agent 框架又苦于编排代码维护成本，可用 ICM 的 Context map / System map 形态把「多 Agent 协作」降维成「一个 Agent 按结构走查」，用目录约定替代 Agent 间通信。

### 研究/尽调类任务的溯源型知识包

Knowledge bundle 特例支持从访谈转录与研究材料构建知识包，每条引用都被脚本自动与原文比对——适合尽调、文献综述、竞品分析等对引用真实性敏感的任务。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ Stars | 9,758 |
| 🍴 Forks | 953 |
| 📈 Open Issues | 30 |
| 创建时间 | 2026-07-18 |

---

## 总结

icm-architect 用一篇论文 + 一个技能把「文件夹结构 = Agent 架构」的方法论工程化，是 Agent Skills 生态中少见的方法论驱动型项目——对被多 Agent 框架编排代码折磨过的开发者，它提供了一条零代码、可审计、零锁定的替代路径。

## 📋 更新记录

### 更新 1 — 2026 年 12 月 7 日（连续第二日在榜）

**更新原因**：连续第二日登上 GitHub Trending（第 2 次上榜），API 口径总 Stars 从 6,545 增至 7,041（+496），Forks 从 565 增至 602（+37）。

**最新动态**：icm-architect 连续第二日在榜且热度上升，总 Stars 从 6,545 增至 7,041（+496，Trending 当日 +2,810 为首榜单日峰值），Forks 从 565 增至 602（+37）。仓库近期无新提交（最新提交停在 10 月 24 日：any-harness 分支合入让技能适配任意 Agent，AGENTS.md 入口 + scripts/ + README 重写；三原语收敛让每种形态都以 check 收尾），本轮回榜属方法论社区的持续自然扩散——项目在 Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor 等 Agent Skills 客户端的安装路径文档完善后进入长尾传播期。

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 6,545 | 7,041 | +496 |
| 总 Forks | 565 | 602 | +37 |

**核心变化**：
1. 总 Stars 6,545 → 7,041（+496），连续第二日在榜，第 2 次上榜
2. 仓库无新提交（最新停在 10/24 any-harness 合入），回榜属方法论自然扩散
3. Forks +37 至 602，跨 Agent 客户端移植与二开开始起量

### 更新 2 — 2026 年 12 月 8 日（连续第三日在榜）

**更新原因**：连续第三日登上 GitHub Trending（第 3 次上榜），API 口径总 Stars 从 7,041 增至 9,076（+2,035），Forks 从 602 增至 849（+247）。

**最新动态**：icm-architect 热度继续攀升，单日 +2,035 Stars 为上榜以来最大增量，总 Stars 突破 9,000。仓库自 10 月 24 日 any-harness 合入后仍无新提交，本轮增长完全来自方法论在 Agent Skills 社区的自发扩散——从首日 +2,810 的峰值到连续三日在榜，icm-architect 已从「单日爆款」进入「稳定长尾」传播阶段，各 Agent 客户端（Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor）的安装使用分享持续出现在社区时间线。Forks 单日 +247 显著高于昨日（+37），跨客户端移植与二开明显起量。

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 7,041 | 9,076 | +2,035 |
| 总 Forks | 602 | 849 | +247 |

**核心变化**：
1. 总 Stars 7,041 → 9,076（+2,035），连续第三日在榜，单日增量为上榜以来最大
2. 仓库无新提交（最新仍停在 10/24 any-harness 合入），增长属社区自发扩散
3. Forks +247 至 849（昨日仅 +37），跨客户端移植与二开起量

### 更新 3 — 2026 年 12 月 9 日（连续第四日在榜）

**更新原因**：连续第四日登上 GitHub Trending（第 4 次上榜），API 口径总 Stars 从 9,076 增至 9,758（+682），Forks 从 849 增至 953（+104）。

**最新动态**：仓库仍无新提交（最新提交停留在 10 月 24 日 any-harness 合入），增长持续来自方法论在 Agent Skills 社区的自发扩散。单日增量从昨日峰值 +2,035 回落至 +682，符合「爆款 → 稳定长尾」的传播曲线；Forks 增速较昨日（+247）回落至 +104，跨客户端移植潮趋于平稳。各 Agent 客户端（Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor）的安装分享仍是主要传播载体。

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 9,076 | 9,758 | +682 |
| 总 Forks | 849 | 953 | +104 |

**核心变化**：
1. 总 Stars 9,076 → 9,758（+682），连续第四日在榜，第 4 次上榜
2. 增量回落至 +682（昨日 +2,035），进入长尾传播阶段
3. 仓库无新提交，热度完全由社区自发扩散驱动

---

*数据来源：GitHub 仓库 (RinDig/icm-architect)，2026 年 12 月访问*
