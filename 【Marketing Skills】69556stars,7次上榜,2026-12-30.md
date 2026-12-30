# Marketing Skills 项目分析

## 项目名称

**Marketing Skills** — 面向 AI 代理的营销技能集合，43+ 种结构化营销专业知识与工作流

- **GitHub**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **许可证**: MIT License

---

## 项目概述

Marketing Skills for AI Agents 是一个面向 AI 代理的营销技能集合，专为技术营销人员和创始人打造。该项目为 Claude Code、OpenAI Codex、Cursor、Windsurf 等遵循 Agent Skills 规范的 AI 编码代理提供结构化的营销专业知识与工作流。

核心理念是将营销最佳实践以 Markdown 文件的形式封装为"技能（Skills）"，让 AI 代理能够像专业营销团队一样执行各类营销任务，包括转化率优化（CRO）、文案撰写、SEO、分析和增长工程等。项目由 Corey Haines（Conversion Factory 创始人、Swipe Files 创建者）主导开发。

v2.0 版本从 `.claude/` 目录迁移到通用的 `.agents/` 目录，增强了跨平台兼容性。项目在极短时间内获得超过 52,000 Star 和 7,900 Fork，证明了"AI + 营销"赛道的巨大市场潜力。

---

## 核心功能

| 技能类别 | 包含技能 |
|---------|---------|
| **转化率优化** | page-cro（页面转化）、form-cro（表单转化）、onboarding-cro（引导转化）、signup-cro（注册转化） |
| **内容与文案** | copywriting（文案撰写）、copy-editing（文案编辑）、email-sequence（邮件序列）、social-content（社交内容） |
| **SEO 与发现** | ai-seo（AI 搜索优化）、seo-audit（SEO 审计）、competitor-alternatives（竞品对比）、aso-audit（应用商店优化） |
| **付费与分发** | ad-creative（广告创意）、landing-page（落地页） |
| **分析与测试** | analytics-tracking（分析追踪）、ab-test-setup（A/B 测试） |
| **增长工程** | free-tool-strategy（免费工具策略）、referral-program（推荐计划）、community-marketing（社区营销）、churn-prevention（流失预防） |
| **策略与变现** | product-marketing-context（产品营销上下文）、launch-strategy（发布策略）、pricing-strategy（定价策略）、content-strategy（内容策略） |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| **技能文件格式** | Markdown |
| **主要语言** | JavaScript（CLI 工具和安装脚本） |
| **包管理** | Node.js / npx |
| **技能规范** | Agent Skills 开放规范 |
| **兼容平台** | Claude Code、OpenAI Codex、Cursor、Windsurf |

---

## 项目亮点

1. **结构化营销知识体系** — 每个技能都是精心构建的 Markdown 文件，包含经过验证的营销框架
2. **技能互联** — 技能之间相互引用，以 `product-marketing-context` 为基础构建共享上下文
3. **多平台兼容** — 不仅限于 Claude Code，还支持 Codex、Cursor、Windsurf 等多种 AI 代理
4. **多种安装方式** — 支持 CLI（`npx skills`）、Claude Code 插件、Git 克隆、Submodule、Fork 等 6 种方式

---

## 应用场景

1. **SaaS 创始人**：使用 AI 代理快速生成和优化产品营销策略
2. **技术营销团队**：让 AI 编码助手执行专业营销任务
3. **独立开发者**：使用免费工具策略规划增长，设置 GA4 追踪
4. **增长工程师**：构建自动化营销工作流，创建邮件序列

---

## Star 数据

| 指标 | 数值 |
|------|------|
| **总 Stars** | 69,556 |
| **Forks** | 10,439 |
| **今日新增** | 375 stars |
| **许可证** | MIT License |
| **主要语言** | JavaScript |

---

## 📋 更新记录

### 更新 1 — 2026 年 9 月 7 日（再次登上 Trending）

**更新原因**：时隔 4 个多月再次登上 GitHub Trending 榜单，Star 翻倍增长至 4.7 万（API 口径）

**最新动态**：
- Marketing Skills 时隔四个多月重回 Trending，Star 从 4 月的约 23,200 翻倍增长至 47,342（+24,142），完成 2 倍跃迁，正式逼近 5 万 Star 俱乐部。
- Forks 从约 3,700 翻倍至 7,379，469 次提交显示项目持续高频迭代；技能库已扩展至覆盖 CRO、SEO/AI-SEO、付费广告、留存、Growth Engineering、RevOps 等营销全链路 40+ 技能，并引入「product-marketing 基础技能 + 其他技能交叉引用」的网状架构。
- 商业化探索值得关注：Verified Partners（如 Converly 转化归因）以披露式赞助接入工具推荐，配套 Conversion Factory 咨询与 Magister AI CMO 产品形成商业闭环，是 Skills 生态中商业模型最清晰的项目之一。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | ~23,200 | 47,342 | +24,142 |
| 总 Forks | ~3,700 | 7,379 | +3,679 |

**核心变化概要**：
- 时隔 4 个月重回 Trending，Star 约 23,200 → 47,342（+24,142，翻倍）
- Forks 约 3,700 → 7,379（翻倍），469 次提交高频迭代
- 技能网络化：product-marketing 基础技能 + 40+ 营销技能交叉引用
- Verified Partners 披露式赞助 + 咨询/AI CMO 产品形成商业闭环

---

### 更新 2 — 2026 年 9 月 8 日（连续第 2 日登上 Trending）

**更新原因**：连续第 2 日登上 Trending（SnailDev 9/7 起在榜），Star 47,342 → 47,941（+599，API 口径）

**最新动态**：
- Marketing Skills 连续第二日在榜，Star 从 47,342 增长至 47,941（+599），Forks 从 7,379 增至 7,417（+38），昨日翻倍增长的动能仍在延续。
- 据 skills.sh 目录统计，该库以 281.9K 累计安装量居营销类技能榜首（49 个技能）；生态侧出现 mysticaltech 等预构建 .skill 文件的 fork 分发版本，插件市场 / SkillKit / npx skills add 等多渠道安装路径进一步降低采用门槛。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 47,342 | 47,941 | +599 |
| 总 Forks | 7,379 | 7,417 | +38 |

**核心变化概要**：
- 连续第 2 日在榜，Star 47,342 → 47,941（+599），营销技能赛道热度延续
- Forks 7,379 → 7,417（+38），安装量 281.9K 居 skills.sh 营销类榜首
- 生态衍生：预构建 fork、plugin marketplace、SkillKit 多渠道分发成型

---

### 更新 3 — 2026 年 9 月 9 日（连续第 3 日登上 Trending）

**更新原因**：Star 单日增长 +743，连续第 3 日在榜，增速较昨日（+599）继续加快。

**最新动态**：Marketing Skills 连续第三日在榜，Star 从 47,941 增长至 48,684（+743），Forks 从 7,417 增至 7,486（+69）。作为覆盖 CRO、SEO/AI-SEO、付费广告、留存、Growth Engineering、RevOps 等营销全链路的 40+ 技能库，随着 Agent Skills 生态（Claude Code / Codex / 插件市场）安装渠道的普及，其在营销科技人群中的采用率持续攀升，本周已稳定保持日均 +500 以上的增速。

| 指标 | 上次记录 | 最新数据 | 变化 |
|---|---|---|---|
| 总 Stars | 47,941 | 48,684 | +743 |
| 总 Forks | 7,417 | 7,486 | +69 |
| 今日新增 | — | 743 stars | — |

**核心变化**：
- Star 47,941 → 48,684（+743），Forks 7,417 → 7,486（+69）
- 连续第 3 日登上 Trending，持续保持 Trending 曝光


### 更新 4 — 2026年10月2日（时隔 23 天回归）

**更新原因**：项目再次登上 GitHub Trending 榜单，今日 +3,534 Stars

**最新动态**：

Marketing Skills 时隔 23 天重返 Trending，总星从 48,684 增至 52,218（+3,534），Fork 数增至 7,870。10 月 1 日发布 v2.11.6（post-merge review 修复，关闭 #611），保持高频迭代节奏。营销技能包覆盖 CRO、文案、SEO、分析与增长工程全链路，随着 AI 代理在企业营销场景的落地加速，该项目作为「营销知识工程化」的标杆持续吸量。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 48,684 | 52,218 | +3,534 |
| 总 Forks | 7,486 | 7,870 | +384 |
| 今日新增 | 743 | 3,534 | — |

**核心变化**：

- Stars 48,684 → 52,218，单日增量 3,534（API 口径，截至今日 19:00）
- Forks 7,486 → 7,870，社区贡献保持活跃
- 时隔多日/持续在榜，本次更新同步刷新主数据表与总结段数据

---

### 更新 5 — 2026年10月4日（再次登上 Trending）

**更新原因**：项目再次登上 GitHub Trending 榜单，今日新增 +345 Stars

- 连续在榜热度延续，总 Star 数从 52,218 增长至 52,799（+581），Forks 7,870 → 7,908
- 单日连发三个版本：v2.11.17 视频技能 2.2.0 → 2.2.1 并新增 Hyperframes 集成指南（#600）；v2.11.16 新增 OpenAI Codex 插件（#445，含 .codex-plugin/plugin.json）；v2.11.15 将四项社区贡献折叠进既有技能而非新增技能
- ad-creative 技能修复：校验评审数据结构、概念按钮改用 aria-pressed、likes 数据驱动化，工程质量持续打磨

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|---------|---------|------|
| 总 Stars | 52,218 | 52,799 | +581 |
| 总 Forks | 7,870 | 7,908 | +38 |
| 今日新增 | — | 345 stars | — |
### 更新 6 — 2026年12月30日（时隔约三个月再次上榜，第 7 次上榜）

**更新原因**：项目时隔约三个月再次登上 GitHub Trending 榜单，今日新增 +375 Stars

- 总 Star 数从 52,799 增长至 69,556（+16,757），Forks 7,908 → 10,439（+2,531），三个月增长约 32%
- v2.14.66（12 月 29 日）社区批量合入：revops 2.4.0 以 InsideSales.com/MIT（2007）与 HBR（2011）研究数据替换无出处的 speed-to-lead 倍数，新增 lead-response.md 参考（SLA 时钟规则、轮值公平性检查）；churn-prevention 2.1.0 新增 retention-math.md（GRR/NRR 计算实例）
- v2.14.65（12 月 22 日）基于 Smartlead State of Cold Email 2026 基准升级 cold-email 2.4.0：面向 AI 收件箱摘要写作、Email 1 限定 35-50 词（硬上限 75）、发送前垃圾词 lint 与 spintax 全覆盖

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|---------|---------|------|
| 总 Stars | 52,799 | 69,556 | +16,757 |
| 总 Forks | 7,908 | 10,439 | +2,531 |
| 今日新增 | 345 | 375 stars | — |

---

## 总结

coreyhaines31/marketingskills 是一个现象级的开源项目，创造性地将营销专业知识系统化为 AI 代理可以理解的"技能"文件。项目采用 MIT 许可证，提供 43+ 种覆盖营销全链路的技能，兼容主流 AI 编码代理平台，目前已有 69,000+ Star 和 10,400+ Fork。它代表了 AI 驱动的营销自动化的前沿方向，是技术营销人员和 AI 从业者都值得关注的标杆项目。

---

*数据来源：GitHub 仓库 (coreyhaines31/marketingskills)，2026 年 12 月访问*
*首次分析：2026 年 4 月 | 最近更新：2026 年 12 月 30 日*
