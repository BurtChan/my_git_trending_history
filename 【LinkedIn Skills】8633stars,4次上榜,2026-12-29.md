# LinkedIn Skills 项目分析

## 项目名称
**LinkedIn Marketing Skills** — 12 个为 Claude Code / Codex 打造的 LinkedIn 营销技能包
- **GitHub**: [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)
- **许可证**: MIT
- **主要语言**: Python（技能层为 SKILL.md + 脚本）
- **创建时间**: 2026-04-14
- **同系列**: x-skills / instagram-skills / youtube-skills / tiktok-skills / threads-skills / facebook-skills

---

## 项目概述

LinkedIn Skills 是一套面向 LinkedIn 营销场景的开源 Claude Code / Codex 技能包：12 个技能分工覆盖从选题、写帖、评论、回帖、审计、去 AI 味，到内容排期、互动监控、主页优化、团队倡导计划的完整工作流。它的差异化不在于「替你发帖」，而在于三层工程化设计——所有内容先给草稿、等待用户明确批准后才做任何对外动作；内置 2026 年版 LinkedIn 算法规则与 AI 痕迹（AI tells）检测库；再通过「个人语气规则库（rubric）+ Story Bank」让技能越用越像用户本人。

技能包兼容面极广：Claude Code、Codex CLI、claude.ai 网页版、Claude Desktop、OpenClaw、Hermes Agent（作者在 README 中专门写明了 Hermes 的 skills 目录安装方式）以及任何读取 SKILL.md 的 agent（`npx skills add` 一行安装）。数据读取层可选接 Apify（免费额度即可支撑日常使用），发布层可选接 Publora API，配图层可选接 Pixfaro 图像 API，三层都有 connector/MCP 免密方案与 .env 密钥方案两种接入路径，且全部可缺省降级为「草稿+手动粘贴」模式。

项目于 2026 年 12 月 26 日登上 GitHub Trending（今日 +33），并已被 awesome-claude-code 收录。

---

## 核心功能

| 技能 | 功能 |
|------|------|
| Post Writer | 用 20 种 2026 年验证过的 hook 公式起草帖文，提供 2-3 个不同角度的钩子选项，用 `[MY TAKE]` 标记缺观点处而不替用户编造，逐字保留引用 |
| Humanizer | 按 2026 AI 词汇密度、排比堆叠、表演式真诚等维度去 AI 味；捆绑多检测器（GPTZero/Originality.ai/ZeroGPT 等）分歧度测试与规则解释器；支持 rubric-setup / judge / learn 三种模式 |
| Post Audit | 发布前对照 2026 算法规则与 AI 检测模式审计草稿 |
| Comment Drafter / Reply Handler | 从任意帖子 URL 起草评论/回复；可整线程扫描、过滤低价值评论后批量起草 |
| Hook Extractor | 从爆款帖逆向提取 hook 公式，返回可填空模板 |
| Content Planner | 生成 7 天内容排期（选题/格式/hook/发布时间/评论目标），含创始人专属计划 |
| Engagement Monitor | 跟踪自己评论线程的作者回复并在 6-24h 窗口起草跟进；拉取帖子点赞/评论者并按 ICP 分组 |
| Profile Optimizer | 按 2026 转化模式重写 headline、About、Featured、Experience |
| Employee Advocacy | 规划 14 天团队 LinkedIn 计划：节奏、品牌治理、ROI 追踪 |
| Repurposer | 把其他平台内容改写成 LinkedIn 原生帖（重新 hook、900-1300 字 sweet spot、链接移至首评） |
| Interviewer | 访谈用户沉淀 Story Bank（真实数字、转折点、立场），供其他技能取材，零发帖历史也能用 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 技能层 | SKILL.md（agentskills.io 开放标准）+ Python 脚本 |
| 数据读取 | Apify 无 cookie actors（帖子详情/评论/互动者，约 $1-5/千次） |
| 发布 | Publora API（免费档 15 帖/月，或 MCP connector 免密） |
| 配图 | Pixfaro 图像 API（品牌元素像素级叠加 + 服务端排版 quote card） |
| 记忆 | 本地 gitignore 的 linkedin-memory/ 目录（rubric.md + gold/ 精选帖库） |
| 许可证 | MIT |

---

## 项目亮点

### 「先审批后动作」的硬性交互契约

每个技能都先展示草稿并等待用户明确 OK——没有批准就不会发布、不会写规则、不会学习。rubric.md 明确规定「任何技能不得自行写入规则」，学习模式（learn）也只是对比草稿与实际发布版、提出带日期的修订建议，等用户点头才落盘。这在营销自动化工具普遍「一键代发」的风气下是难得的克制。

### 语气规则库让输出收敛到「像我自己」

通用语气规则只能写到「还行」，个人规则才能写到「像我」。用户交上自己改过的草稿或手写帖，rubric-setup 模式据此提议带严重级别的规则（severe/mild）；judge 模式在干净上下文（全新子 agent/独立进程）中按规则库打分，0 severe 且最多 5 mild 才算通过，最多三轮修改循环；learn 模式从实际发布的版本里继续沉淀规则。整个记忆是用户可手改的纯文本文件。

### 创始人专属层：优化「少数关键读者」而非曝光量

为创始人定制了 10 个 fill-in 角度模板（重新定价品类、content-to-pipeline、稀缺机会数学等）与 4 个结构型 hook 公式（F17-F20），目标从「刷量」切换到打动下一个投资人/下一个关键雇员——这是对 LinkedIn 营销工具同质化竞争的精准切位。

### 全链路可降级的集成设计

Apify 读取、Publora 发布、Pixfaro 配图三层全部可选：没配置时技能自动退回「请你粘贴文本/给你图片 prompt」，`scripts/selftest.py` 一条命令诊断三层各自的连通状态并点名缺什么。官方 README 还专门写明了在 Hermes Agent 中的安装路径。

---

## 应用场景

### 创始人/B2B 创业者的个人品牌运营

用 Interviewer 沉淀 Story Bank，Post Writer 按 founder angles 产出面向投资人/关键人才的帖文，Content Planner 排一周节奏，Engagement Monitor 保证评论区 6-24h 内跟进——一个人跑通原本需要内容团队的工作流。

### 团队规模化内容生产

Employee Advocacy 技能规划 14 天员工倡导计划与品牌治理；rubric + judge 机制保证多个成员产出的内容风格一致且过 AI 检测；团队语料持续回流 rubric。

### 爆款逆向工程与账号诊断

Hook Extractor 拆解任意爆款帖的 hook 公式生成填空模板；Post Audit 在发布前按 2026 算法规则拦下降权风险；Profile Optimizer 把主页改写成转化导向。

### 多平台营销矩阵的 LinkedIn 支线

同系列 x/instagram/youtube/tiktok/threads/facebook 技能包共享同一套语气引擎与审批流程，Repurposer 负责跨平台内容迁移到 LinkedIn。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| GitHub Stars | 8,633 |
| GitHub Forks | 1,182 |
| 主要语言 | Python |
| 许可证 | MIT |
| 创建时间 | 2026-04-14 |
| 今日新增 Stars | 880 |
| Open Issues | 28 |

## 📋 更新记录

### 更新 1 — 2026 年 12 月 27 日（再次登上 Trending，第 2 次上榜）

再次登上 GitHub Trending，总 Star 数 6,886 → 7,127（+241）。本次在榜单日新增 +214（Trending 口径）。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 6,886 | 7,127 | +241 |
| 总 Forks | 1,101 | 1,112 | +11 |

**核心变化概要**：

1. v1.1.33 发布：内容清洗（scrub）决定权交还作者本人，审批闸门更尊重用户意图
2. 近期版本主线清晰：v1.1.32 让 engager-analytics 不再猜测 ICP、基准数据按公司粒度提供；v1.1.31 将规则覆盖到全部技能并保证 profile 更新不丢失
3. 依赖维护正常（dependabot 持续合并 pyyaml 等升级），工程健康度良好


### 更新 2 — 2026 年 12 月 28 日（连续第二天在榜，第 3 次上榜）

连续第二天登上 GitHub Trending，总 Star 数 7,127 → 7,753（+626，API 口径）。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 7,127 | 7,753 | +626 |
| 总 Forks | 1,112 | 1,139 | +27 |

**核心变化概要**：

1. 仓库热度延续：连续两天在榜，v1.1.33 的「作者决定清洗范围」改进获社区认可
2. 工程质量持续维护：v1.1.31 以来的规则全覆盖与 profile 保持机制让技能包更新不丢用户记忆
3. 两日在榜累计涨星 867（6,886 → 7,753），成为 Claude Code 垂直技能生态的现象级项目


---

## 总结

LinkedIn Skills 把「AI 代写营销内容」做成了带审批闸门、可学习个人语气、能自查算法风险的工程化技能包：12 个技能覆盖从选题到互动的全流程，而 rubric + Story Bank 的记忆设计让它越用越像用户本人，是 Claude Code 技能生态中完成度最高的垂直领域范本之一。
### 更新 3 — 2026 年 12 月 29 日（连续第三天在榜，第 4 次上榜）

连续第三天登上 GitHub Trending，总 Star 数 7,753 → 8,633（+880，API 口径）。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 7,753 | 8,633 | +880 |
| 总 Forks | 1,139 | 1,182 | +43 |

**核心变化概要**：

1. 三日连榜累计涨星 1,747（6,886 → 8,633），v1.1.33 后进入稳定增星期
2. 审批闸门 + 个人语气记忆（rubric + Story Bank）的差异化定位持续获垂直用户认可
3. 系列 skills 生态（x / instagram / youtube / tiktok 等）矩阵成型，反哺主仓库热度



---

*数据来源：GitHub 仓库 (sergebulaev/linkedin-skills)，2026 年 12 月访问*
*首次分析：2026 年 12 月 | 最近更新：2026 年 12 月 29 日*
