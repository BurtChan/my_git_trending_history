# Khazix Skills 项目分析

## 项目名称
**Khazix Skills（卡兹克技能集）** — 一套作者日用的开源 AI Agent Skill 合集，7 个实用技能遵循 Agent Skills 开放标准
- **GitHub**: [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)
- **许可证**: MIT

---

## 项目概述
Khazix Skills 是自媒体作者「卡兹克」开源的个人 AI 技能合集，收录了他在自己项目中每天实际使用、跑通一段时间确实省事后才开源的 7 个 Skill。每个 Skill 都是 Agent 可直接加载的结构化指令集，遵循 Agent Skills（agentskills.io）开放标准，可安装在 Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 支持该标准的 Agent 中。

项目的定位非常朴素——「没什么花活，就是几个挺实用的东西」：从多模型协作、模糊想法目标化，到整机磁盘清理、AI 资讯速查、项目文档对齐、深度研究报告生成和公众号写作风格复刻，覆盖了 AI Agent 日常高频工作场景。这种「作者日用优先、真实场景验证」的筛选机制，使其在大量炫技型 Skill 仓库中脱颖而出，单日 +175 Star 冲上 Trending。

值得一提的是，作者还为每个 Skill 配套了公众号详细讲解文章，安装方式也极为友好——直接用自然语言让 Agent「帮我安装这个 skill：<GitHub 链接>」，或作为 Claude Code/Codex 插件一键安装并支持自动更新，把 Skill 分发的体验做到了开箱即用。

---

## 核心功能
| Skill | 功能 |
|-------|------|
| 🎭 agent-cast（多模型协作） | 让当前 AI 助手随时召唤电脑上装的其他 AI 过来一起出方案、看方案、干活、审改动 |
| 🧭 leader（领导） | 把一句模糊的想法定义成清晰目标，让 Agent 自己跑几个小时直到完成 |
| 💽 storage-analyzer（清理垃圾） | 一句话扫描 Mac/Windows/Linux 整机磁盘，三色分级给出清理决策，网页一键移废纸篓 |
| 🔥 aihot（AI HOT 资讯） | 一句话获取 aihot.news 每日 AI HOT 日报与全部 AI 动态，无需 API Key |
| 🧹 neat-freak（洁癖） | 干完活跑 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则执行情况 |
| 🔭 hv-analysis（横纵分析法） | 丢给它一个产品/公司/概念，产出一份万字 PDF 研究报告 |
| ✍️ khazix-writer（卡兹克写作） | 让 Agent 用作者的口吻和节奏写公众号长文 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| Skill 标准 | Agent Skills 开放标准（SKILL.md + 配套脚本 + 参考资料） |
| 兼容平台 | Claude Code、Codex、Cursor、Qoder、Kimi Code、iFlow、CodeBuddy 等 40+ Agent |
| 主要语言 | Python（配套脚本）+ Markdown（结构化指令） |
| 分发方式 | GitHub 仓库 / Claude Code & Codex 插件市场 / Releases 压缩包 |

---

## 项目亮点
### 日用验证的实用主义筛选
7 个 Skill 全部来自作者真实工作流，「跑通一段时间、确实省事」才开源。相比为蹭热点堆砌的 Skill 仓库，这套技能的每个都解决了具体痛点：磁盘清理三色分级、模糊想法目标化、文档-记忆-规则三方对齐，都是 Agent 使用中的高频摩擦点。

### 多模型协作（agent-cast）独具想象力
agent-cast 让正在使用的 AI 助手能「召唤」本机安装的其他 AI 模型协同工作——出方案时多模型碰撞、审改动时交叉验证，把单 Agent 会话升级为本地多模型协作网络，这在同类 Skill 合集中相当少见。

### 完整的分发与配套生态
每个 Skill 带 AgentSkills 标准目录结构（SKILL.md + 脚本 + 参考资料而非单文件），安装支持自然语言指令、插件市场、手动目录三种方式，且每个 Skill 配有公众号深度讲解文章，中文用户上手成本极低。

---

## 应用场景
### 个人效率工作流
storage-analyzer 定期清理开发机磁盘、aihot 每日速览 AI 动态、neat-freak 在长会话后对齐项目文档与 Agent 记忆——三者组成日常 AI 编程工作流的「保养三件套」。

### 深度研究与内容创作
hv-analysis 把「搞懂一个产品/公司/概念」变成一句话指令并输出万字 PDF 报告；khazix-writer 则面向公众号创作者，用固定的口吻与节奏产出长文，适合内容团队做风格一致性管理。

### 多模型协同开发
agent-cast 适合已有多个 CLI Agent（Claude Code + Codex + Gemini CLI 等）的重度用户：让主力 Agent 在方案评审、代码审查环节自动拉入其他模型交叉验证，提升输出质量。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 23,408 |
| 总 Forks | 2,460 |
| 今日新增 | +175 stars |
| Open Issues | 9 |
| 许可证 | MIT |


## 📋 更新记录

### 更新 1 — 2026 年 12 月 12 日（连续第二日在榜）

- **更新原因**: 首次更新记录：连续第二日登上 GitHub Trending，Star 23,305 → 23,408（+103），今日再增 +175

**最新动态**：12 月 9 日单日连发 v1.4.0 至 v1.4.3 四个版本：新增 agent-cast Skill 并置顶展示（支持 Windows 跨平台并接入三端 CI 测试）、重写引导与说明文案、清理技能安装目录并统一测试与发版打包结构、润色中英文首页文案并将维护说明移至页尾。Skill 集合延续「作者日用、真实跑通」的筛选标准，多模型协作、深度研究等核心 Skill 指令已按当前模型完成重写。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 23,305 | 23,408 | +103 |
| 总 Forks | 2,438 | 2,460 | +22 |
| 今日新增 | +175 stars | +175 stars | — |

**核心变化概要**：
- Star 23,305 → 23,408（+103），连续第二日在榜，2.4 万 Star 量级稳步爬升
- v1.4.0-v1.4.3 四连发：agent-cast 新 Skill 上线（Windows 跨平台 + 三端 CI）
- 打包结构与文档文案同步打磨，中文 Agent Skill 生态标杆地位巩固

---

## 总结
Khazix Skills 用「作者日用、真实跑通」的朴素筛选标准，把 7 个覆盖多模型协作、磁盘清理、深度研究、内容创作的高频 Agent Skill 打造成开箱即用的中文生态标杆，2.3 万 Star 印证了实用主义在 Skill 生态中的号召力。

---

*数据来源：GitHub 仓库 (KKKKhazix/khazix-skills)，2026 年 12 月访问*
