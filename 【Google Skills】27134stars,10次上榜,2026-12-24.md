# Google Skills 项目分析

## 项目名称
**Google Skills** — 谷歌官方出品的 Agent Skills（面向 Google 产品与技术）
- **GitHub**: [google/skills](https://github.com/google/skills)
- **许可证**: Apache-2.0

---

## 项目概述
Google Skills 是 Google 官方维护的 Agent Skills 仓库，为 Google 产品与技术（尤其是 Google Cloud）提供即装即用的智能体技能包。Agent Skills 是一种把"如何完成某类任务"封装成可复用模块的格式（生态标准见 agentskills.io），让 AI 编码代理获得真实世界操作能力——不只是聊代码，而是真的会配置云资源、跑数据流水线。

仓库通过 `npx skills add google/skills` 安装，内含的技能覆盖：Google Cloud 入门（认证、基础搭建、上云引导）、多产品解决方案技能（云架构工作流、跨云数据分析、无边界开放数据湖仓、AI 代理构建部署、数据科学工作流）等，还提供面向 Antigravity CLI 的插件安装方式。

项目创建于 2026 年 3 月底，已积累 27,134 Star，2026 年 11 月连续多日登榜。与 Anthropic 的 skills、mattpocock/skills 等并列，是"大厂抢注 Agent Skills 生态"浪潮的代表作之一。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| Google Cloud 入门技能 | 认证、Foundation Builder、上云 onboarding |
| 解决方案架构技能 | 云架构工作流，直接产出架构方案 |
| Agentic 分析 | 跨云厂商与数据类型的主体化数据分析 |
| 数据湖仓方案 | 无边界开放数据湖仓的 agentic AI 系统 |
| AI 代理部署 | 在 Google Cloud 上构建与部署 AI 代理 |
| 多工具安装 | npx / Antigravity CLI 插件两种安装方式 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 语言 | Python |
| 安装 | npx skills add google/skills |
| 插件 | Antigravity CLI（agy plugin install） |
| 许可 | Apache-2.0 |
| 结构 | skills/ + plugins/（含 data-agent-kit） |

---

## 项目亮点

### 官方背书的一线云技能
Google 亲自维护，技能内容与 GCP 真实产品（认证、数据、Agent 平台）深度绑定，可信度远超第三方技能包。

### 场景化解决方案而非零散片段
仓库提供的是"解决方案级"技能——比如从零构建一个数据湖仓 + agentic AI 系统，而非单个 API 调用片段，开箱即用。

### Agent Skills 生态标准之争
在 Anthropic 定义 skills 格式、各厂跟进的大背景下，Google 高调入场，仓库成为观察"技能生态"竞争格局的窗口。

---

## 应用场景

### GCP 上云与认证
新团队用 onboarding/认证技能快速完成云环境初始化，减少踩坑。

### 云架构设计辅助
让编码代理基于解决方案技能直接产出符合 Google 最佳实践的架构方案。

### 数据平台建设
用 lakehouse 与 agentic analytics 技能搭建开放数据湖仓与 AI 分析流水线。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| ⭐ 总 Stars | 27,134 |
| 🍴 总 Forks | 2,257 |
| 今日新增 | +611 |

---


## 📋 更新记录

### 更新 1 — 2026 年 8 月 9 日（再次登上 Trending）
**更新原因**：Google Skills 再次登上 GitHub Trending，Star 数从 16,003 增长至 16,614（+611）。

**最新动态**：Google Skills 仓库持续扩充 Google Cloud 技能矩阵：新增 GKE 成本分析与优化技能、Cloud Monitoring 图表生成技能、Managed Service for Apache Airflow（原 Cloud Composer）迁移指南、Spanner 基础、gcloud CLI Skill for AI Agents 与 Google Agents CLI 上手指南等；运维侧补充了 TPU 连接故障与 VBAR OOM 排查、GKE 观测性、跨项目日志配置等技能。Google Cloud 团队官方博客发文分享 Agent Skills 的构建、测试与规模化治理流程，并介绍了内部 DevRel Skills 实践。仓库正成为 AI Agent 接入 Google Cloud 生态的官方标准入口。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 16,003 | 16,614 | +611 |
| 总 Forks | 1,273 | 1,319 | +46 |

**核心变化概要**：
- 新增 GKE 成本分析/优化、Cloud Monitoring 图表生成、Airflow 迁移指南等技能
- 补充 gcloud CLI for AI Agents、Agents CLI 上手、TPU 故障排查等运维技能
- Google Cloud 官方博客详解技能构建与治理流程
- 成为 AI Agent 接入 Google Cloud 生态的官方标准入口

---


### 更新 2 — 2026 年 8 月 10 日（再次登上 Trending）
**更新原因**：Google Skills 再次登上 GitHub Trending，Star 数从 16,614 增长至 17,139（+525），Forks 从 1,319 增至 1,390（+71），连续第三日上榜。

**最新动态**：Google 官方 Agent Skills 仓库持续快速扩充，截至本次更新已有 221 个提交，技能目录覆盖面显著扩大。AI/ML 领域新增多款 Agent Platform 相关技能：Model Garden 部署、模型调优、Eval Flywheel、GenAI 推理、告警配置、端点管理与模型注册表管理；开发者工具侧新增 gcloud CLI 技能与 Google Agents CLI 上手技能；管理工具侧新增 Cloud Monitoring 图表生成、Cloud Logging/跨项目日志配置、Logging 查询语言生成、GKE 成本分析等技能；另有 Spanner 基础、Airflow 迁移指南等数据类技能。仓库还通过 submodule 组织 plugins 目录（含 cloud/data-agent-kit），并将技能打包为 Claude 插件（.claude-plugin）与 agents 插件（.agents/plugins），进一步降低接入门槛。Cloud Next 2026 上宣布的「按需渐进式加载、避免上下文膨胀」理念正随着技能目录扩张被更多开发者采纳。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 16,614 | 17,139 | +525 |
| 总 Forks | 1,319 | 1,390 | +71 |

**核心变化概要**：
- Google Skills 再次登上 GitHub Trending，Star 数从 16,614 增长至 17,139（+525），Forks 从 1,319 增至 1,390（+71），连续第三日上榜。
- 连续多日登上 Trending，社区关注度持续走高
- 项目迭代与生态建设稳步推进

### 更新 3 — 2026年10月2日（时隔 53 天回归）

**更新原因**：项目再次登上 GitHub Trending 榜单，今日 +3,446 Stars

**最新动态**：

Google Skills 时隔近两个月再次登上 Trending，总星从 17,139 大幅增至 20,585（+3,446），Fork 数增至 1,711。仓库 10 月 2 日仍有新推送，Google 持续扩充其 Agent Skills 生态（GCP 认证、架构、数据平台技能包）。随着企业级 Agent 部署需求爆发，大厂官方技能库的标准化价值进一步凸显，此番回归印证 Agent Skills 赛道在第四季度的再度升温。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 17,139 | 20,585 | +3,446 |
| 总 Forks | 1,390 | 1,711 | +321 |
| 今日新增 | 525 | 3,446 | — |

**核心变化**：

- Stars 17,139 → 20,585，单日增量 3,446（API 口径，截至今日 19:00）
- Forks 1,390 → 1,711，社区贡献保持活跃
- 时隔多日/持续在榜，本次更新同步刷新主数据表与总结段数据

### 更新 4 — 2026年11月5日（时隔一个月再次上榜）

**更新原因**：Google Skills 再次登上 GitHub Trending，Stars 20,585 → 22,123（+1,538，API 精确数据），Forks 1,711 → 1,881（+170）。

**最新动态**：
- 技能库持续扩充：现已覆盖 Google Cloud 认证/上云/解决方案架构、Agent Platform（推理/调优/RAG/评估飞轮）、BigQuery AI、GKE TPU 排障、Ads API 等数十个官方技能
- 企业级方案技能加密：新增多智能体安全（Agent Gateway）、跨云湖仓 agentic analytics、GKE 推理迁移、动态混合搜索（AlloyDB）等方案
- 插件化分发成熟：Claude Code / Codex / Antigravity CLI 均可通过 plugin marketplace 一键安装 Google 产品插件（Skills + MCP Server）

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 20,585 | 22,123 | +1,538 |
| 总 Forks | 1,711 | 1,881 | +170 |

**核心变化**：
- 时隔一个月 +1,538 Stars，官方技能库随 Google Cloud AI 产品线同步滚动更新
- 与 mattpocock/skills、scenario-labs/skills 同日上榜，Agent Skills 赛道第四季度再度升温
- 大厂官方 Skill 标准化（npx skills add google/skills）成为企业 Agent 落地的默认入口


### 更新 5 — 2026年11月6日（连续第二天在榜）

**更新原因**：连续第二天登上 GitHub Trending，单日新增 +532 Stars。

**最新动态**：
- Stars 从 22,123 增长至 22,636（+513），Forks 从 1,881 增长至 1,904（+23）
- 谷歌官方 Agent Skills 技能库与 Anthropic skills、微软等形成大厂技能库竞争格局，生态热度延续
- 昨日单日 +1,538 高增后今日回落至 +532，属 viral 高峰后的常规降温但仍保持强势

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ 总 Stars | 22,123 | 22,636 | +513 |
| 🍴 总 Forks | 1,881 | 1,904 | +23 |
| 今日新增 | +1,538 | +532 | — |

**核心变化概要**：
- 连续两日在榜，热度具延续性而非昙花一现
- 增速回落符合高增后的常规衰减曲线，月度视角仍在陡峭上升通道

---

### 更新 6 — 2026年11月7日（连续第三天在榜）

**更新原因**：连续第三天登上 GitHub Trending，Stars 22,636 → 22,698（+62，API 精确数据），Forks 1,904 → 1,907（+3）。

**最新动态**：
- 新增 api-gateway-troubleshooting 技能（Google Cloud API Gateway 故障排查），google-cloud-developer 技能为 MCP 配置加入 usage attribution，cloud-operator 技能补充上下文共享指引（均为 11-05 提交）
- 单日增量 +532 → +62，连续两日高增后回落至常规水位，符合 viral 高峰后的衰减曲线
- 大厂 Agent Skills 生态竞争格局下保持稳定的技能更新节奏

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ 总 Stars | 22,636 | 22,698 | +62 |
| 🍴 总 Forks | 1,904 | 1,907 | +3 |
| 今日新增 | +532 | +62 | — |

**核心变化概要**：
1. Stars 22,636 → 22,698（+62），连续第三天在榜，增速进入常规区间
2. 技能库持续滚动更新（API Gateway 排障、usage attribution、上下文共享）
3. 官方生态卡位价值大于短期 star 增速，月度视角仍处上升通道

### 更新 7 — 2026年11月8日（连续第四天在榜）

**更新原因**：连续第四天登上 GitHub Trending（第 8 次上榜），Stars 22,698 → 23,164（+466，API 精确数据），增速较昨日（+62）大幅回升。

**最新动态**：Google Skills 增速回暖，总 Stars 从 22,698 增至 23,164（+466），单日增量较昨日（+62）放大 7.5 倍；Forks 从 1,907 增至 1,943（+36），Open Issues 仅 26 个，维护响应良好。技能矩阵覆盖 GCP onboarding 与解决方案 recipe、Agent Platform（推理/调优/RAG/评估飞轮）、Ads 与 Analytics MCP 等系列，并支持通过 Claude Code、Codex、Antigravity CLI 插件市场一键安装（`npx skills add google/skills`），官方生态卡位价值持续兑现。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ 总 Stars | 22,698 | 23,164 | +466 |
| 🍴 总 Forks | 1,907 | 1,943 | +36 |
| 今日新增 | +62 | +466 | — |

**核心变化**：
- 连续第四天在榜，单日增速从 +62 回升至 +466
- 技能矩阵覆盖云/AI/广告/分析全线，Agent Platform 系列最密集
- 大厂官方 Agent Skills 生态标准化趋势中的关键卡位

### 更新 8 — 2026年12月22日（时隔 44 天再次登上 Trending，第 9 次上榜）

时隔 44 天重返 Trending，Star 总量站上 26K。

- Stars 23,164 → 26,523（+3,359）
- Forks 1,943 → 2,224（+281）
- 本次在榜单日新增 +109

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| ⭐ 总 Stars | 23,164 | 26,523 | +3,359 |
| 🍴 总 Forks | 1,943 | 2,224 | +281 |

**核心变化概要**：

1. Star 总量六周净增 3,359，Agent Skills 生态标准化叙事持续兑现
2. GCP 认证/架构/数据平台技能包继续扩充，企业侧采用加深
3. 第 9 次上榜，谷歌主导的技能生态卡位获得长期验证

### 更新 9 — 2026年12月24日（第 10 次上榜）

第 10 次登上 Trending，Star 总量站上 27K。

- Stars 26,523 → 27,134（+611）
- Forks 2,224 → 2,257（+33）
- 本次在榜单日新增 +611

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| ⭐ 总 Stars | 26,523 | 27,134 | +611 |
| 🍴 总 Forks | 2,224 | 2,257 | +33 |

**核心变化概要**：

1. 修复 Cloud Monitoring 与告警技能中的三处矛盾描述，`*-troubleshooting` 加入 google-cloud-developer 目录路由规则
2. index.json 列出各技能文件清单并支持绕过 GitHub API 直接下载完整技能包，分发链路更稳
3. 新增对称跨技能移交路由（transition directly to <skill>），第 10 次上榜验证官方技能库长期热度

---

## 总结
Google Skills 是谷歌官方的 Agent Skills 技能库，把 GCP 认证、架构与数据平台的实操能力封装成可安装技能包，27.1K Star 印证了大厂主导 Agent Skills 生态标准化的大趋势。

---

*数据来源：GitHub 仓库 (google/skills)，2026 年 12 月访问*
*首次分析：见文件头部 | 最近更新：2026年12月24日*
