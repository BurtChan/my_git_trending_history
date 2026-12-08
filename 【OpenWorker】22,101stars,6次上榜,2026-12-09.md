# OpenWorker 项目分析

## 项目名称

**OpenWorker** — 吴恩达开源的桌面 AI 同事（Desktop AI Coworker）+ Agent Harness SDK

- **GitHub**: [andrewyng/openworker](https://github.com/andrewyng/openworker)
- **许可证**: MIT

---

## 项目概述

OpenWorker 是吴恩达（Andrew Ng）GitHub 账号下的开源项目，定位为「每天真实干活的桌面应用 + 驱动你 AI 创意的 Harness SDK」。它不只是一个聊天机器人，而是一个能在你自己的电脑上完成任务的 AI 同事：从一句请求出发，交付一份整理好的简报、一个组织好的文件夹，或一个已审查过的 Pull Request。项目最初在 aisuite 仓库内部孵化，后独立成库，官方站点为 [openworker.com](https://openworker.com)。

项目分两条产品线：**OpenWorker Desktop App** 是本地优先（local-first）的桌面应用，连接你的文件、终端和 25+ 连接器（GitHub、Slack、邮件、日历等，支持 MCP 扩展），自带审批、审计和沙箱治理机制；**OpenWorker Harness SDK** 则把同一套 agent 循环能力（工具调用、审批、流式输出、持久会话、子代理、沙箱）以 TypeScript SDK（npm 包 `@openworkerai/harness-sdk`）和 Rust 引擎的形式开放给开发者，用于构建自己的 agentic 桌面/Web 应用。

架构上，桌面应用采用 Tauri 外壳 + React GUI + 本地 Python agent 服务器（引擎构建在吴恩达自家的 [aisuite](https://github.com/andrewyng/aisuite) 统一模型层之上），另有 Rust 实现的语音转写 sidecar（`stt/`）。模型完全自选：OpenAI、Anthropic、Google Gemini、OpenRouter 等云端 provider，或通过 Ollama、LM Studio、llama.cpp、vLLM 跑本地模型。除一个负责连接器 OAuth 握手的小型云服务外，一切数据（对话、令牌、模型密钥）都留在本机，且可以完全不登录使用。项目 2026 年 7 月创建，约四个半月即收获 2 万 Stars，增长势头强劲。

---

## 核心功能

| 功能 | 描述 |
|------|------|
| **研究与创作** | 把笔记、文件和研究素材变成简报、文档、表格和报告 |
| **安全风险审查** | 扫描代码与依赖、审查云配置、调查安全事件；建议的代码修复在批准前会再次扫描复核 |
| **跨工具协作** | 打通 GitHub、Slack、邮件、日历等已连接应用，通过 MCP 添加更多工具 |
| **Slack 委派任务** | 在 Slack 中 @OpenWorker，任务在你桌面运行，结果直接回到会话线程 |
| **定时自动化** | 排程晨报、周报等重复性任务，全程留有可审查的执行记录 |
| **模型任选** | 云端 provider 或本地模型（Ollama 等）随时切换，密钥存本地 |
| **Harness SDK** | TypeScript SDK + Rust 引擎，把 agent 循环、审批、会话、子代理能力嵌入你自己的应用 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| **Agent 引擎** | Python（构建于 aisuite 统一模型层） |
| **Harness SDK** | TypeScript SDK（npm）+ Rust agent 运行时 |
| **桌面外壳** | Tauri + React GUI（Vite） |
| **语音输入** | Rust STT sidecar |
| **沙箱** | NVIDIA OpenShell / macOS 内置沙箱 / Windows 隐藏本地账户 |
| **打包** | macOS DMG（签名公证、自动更新）、Windows 安装包 |

---

## 项目亮点

### 1. 「Governed by design」——治理即架构
审批与安全不是插件而是架构本身：代理无法给自己提权，任何提示词都绕不过闸门。四层设计——① 不可降低的硬性底线（危险/不可逆操作永远升级给人）；② 可 earned 的自主性阶梯（一次性审批 → 长期规则 → 配置白名单，自动模式下由 reviewer 模型放行常规操作、存疑即升级，连续拒绝触发熔断）；③ 完整审计链（每次工具调用都记录审批来源与 reviewer 推理）；④ 沙箱执行（OpenShell 每代理一个容器，无密钥、无多余文件、网络白名单）。无人值守运行永不自我批准，请求进入收件箱等人答复。

### 2. 本地优先 + 自带模型
agent 循环、对话、连接器令牌、模型密钥全部留在本机 secret store，唯一的云组件是 OAuth 握手代理服务，且可完全免登录使用。对安全团队特别有吸引力——吴恩达本人在发布推文中强调：harness 完全开源，安全团队可以审计它确保没有后门。

### 3. 双产品线：能用的 App + 能建的 SDK
普通用户直接下载桌面 App（macOS Apple Silicon 已签名公证 + 自动更新；Windows 版签名进行中）；开发者用同一能力的 Harness SDK 构建自己的 agentic 应用，从单个代理起步，按需加入子代理、团队协作、OpenShell 沙箱和可观测性。

### 4. aisuite 生态的旗舰参考实现
引擎构建在 aisuite 之上，官方明确表态：如果你想自己造 agent harness，可以从 aisuite 开始，OpenWorker 就是「aisuite 能承载什么」的工作级参考。这让项目在吴恩达的 AI 基础设施布局（aisuite → OpenWorker）中处于承上启下的位置。

---

## 应用场景

### 1. 日常办公自动化
把一个文件夹的会议纪要变成一页简报（关键决策、待决问题、下一步行动），再追加一句「把下一步写得更具体、标注无负责人项」继续迭代——官方的第一个任务示例，无需连接任何外部应用。

### 2. 安全运维与代码审查
扫描代码与依赖供应链、审查云配置、调查安全事件；修复建议在批准前自动二次扫描。官方表示安全（Security）类专员同事最先上线，因为「攻击者已经在用 AI，防御者需要同样的杠杆」。

### 3. 开发者构建自己的 agentic 应用
用 Harness SDK（npm 安装）给自己的桌面/Web 应用接入 agent 循环、审批流、持久会话和沙箱，官方提供桌面应用与 Web 应用两套实战指南，并支持用 Claude Code、Codex、Cursor、Gemini CLI 等编码代理配合 app-building skill 开发。

### 4. 隐私敏感环境的本地部署
密钥与数据不出本机、支持纯本地模型（Ollama/llama.cpp/vLLM）、命令可入沙箱执行——适合企业内网、合规要求高或不想把代码传给第三方云的团队。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| 总 Stars | 22,101 |
| 总 Forks | 3,286 |
| 主要语言 | Python |
| 许可证 | MIT |
| 创建时间 | 2026-07-20 |

---

## 总结

OpenWorker 是吴恩达交出的「AI 干活」答卷——不只是又一个 agent 框架，而是把桌面应用（给用户）和 Harness SDK（给开发者）打包在同一仓库的双产品线开源项目。约四个半月 20K+ Stars 的增速印证了市场对「本地优先 + 可治理 + 自带模型」组合的需求；其「治理即架构」的四层安全设计（硬底线、自主性阶梯、审计链、OpenShell 沙箱）是目前开源 agent 项目中最系统化的安全叙事之一，加之 aisuite 生态的背书，值得持续关注其 Harness SDK 的生态成长与 Windows 签名等工程完善进展。

## 📋 更新记录

### 更新 1 — 2026年12月5日

**更新原因**：时隔一天再次登上 Trending（第 2 次上榜），单日 +123 Stars，Harness Builder SDK 进入 beta.9 快速迭代。

**最新动态**：
- Harness Builder skill 升级至 0.1.0-beta.9（PR #990 release 分支合并），SDK 迭代节奏明显加快；
- builder skill 新增 agent memory 指南（PR #992），补齐 Agent 长期记忆的构建指引；
- 修复 SDK 开发工具指纹识别问题（PR #991），开发工具编辑后保存的 SDK 会话得以保留。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 20,197 | 20,320 | +123 |
| 总 Forks | 2,906 | 2,928 | +22 |

**核心变化概要**：
1. Stars 20,197 → 20,320（+123），连续第二日登上 Trending；
2. Harness Builder SDK beta.9 发布，agent memory 指南补齐开发者文档短板；
3. 开发工具指纹修复提升 SDK 会话稳定性，面向 Harness 生态开发者的体验持续打磨。
### 更新 2 — 2026年12月6日

**更新原因**：连续第三日登上 Trending（第 3 次上榜），单日 +719 Stars，模型目录持续扩充。

**最新动态**：OpenWorker 在榜热度延续，总 Stars 从 20,320 增至 21,039（+719），Forks 从 2,928 增至 3,053（+125）。12 月 3 日模型目录一天内两度扩充：Amazon Ergo 1.0 经 OpenRouter、Bedrock 与 Hugging Face router 三通道接入 catalog 与价格表（OPE-328），GLM 5.4 经 OpenRouter 同步上架（OPE-327）；SDK 会话现在可跨版本升级保留并新增 compaction 控制入口（PR #984）；macOS supervisor 关闭信号序列化与退出等待修复（PR #982）提升桌面端稳定性。aisuite 统一模型层的 catalog 扩张速度成为其桌面 agent 差异化的核心抓手之一。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 20,320 | 21,039 | +719 |
| 总 Forks | 2,928 | 3,053 | +125 |

**核心变化概要**：
1. Stars 20,320 → 21,039（+719），连续第三日登上 Trending；
2. Amazon Ergo 1.0（三通道）与 GLM 5.4 同日入列模型目录，价格表同步更新；
3. SDK 会话跨升级保留 + compaction 控制，macOS supervisor 关闭链路修复。


### 更新 3 — 2026年12月7日

**更新原因**：连续第四日登上 Trending（第 4 次上榜），单日 +226 Stars（API 口径 21,039 → 21,265），Forks 3,053 → 3,094（+41）。

**最新动态**：OpenWorker 连续第四日在榜，总 Stars 从 21,039 增至 21,265（+226），Forks 从 3,053 增至 3,094（+41）。12 月 4 日开发主线聚焦 SDK 与记忆：Harness builder 技能新增 agent memory 指南（PR #992），saved SDK 会话现在可跨开发工具编辑保留（fingerprinting 修复，PR #991），harness-builder-beta9 发布（PR #990）。「治理即架构」叙事延续，桌面双产品线（桌面应用 + Harness SDK）进入生态建设期。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 21,039 | 21,265 | +226 |
| 总 Forks | 3,053 | 3,094 | +41 |

**核心变化概要**：
1. Stars 21,039 → 21,265（+226），连续第四日登上 Trending；
2. Harness builder 技能新增 agent memory 指南（PR #992）+ beta9 发布（PR #990）；
3. SDK 会话跨开发工具编辑保留（fingerprinting 修复，PR #991）。

### 更新 4 — 2026年12月8日

**更新原因**：连续第四日登上 Trending（第 5 次上榜），API 精确数据总 Stars 从 21,265 增至 22,024（+759），Forks 从 3,094 增至 3,275（+181）。

**最新动态**：在榜热度延续，单日 +759 为四天连榜以来最高（+123 → +719 → +226 → +759）。主干最近一次提交停在12 月 4 日（builder skill 纳入 agent memory 指南、harness-builder beta9、SDK fingerprinting 修复），本轮增量主要由社区自然关注与口碑传播驱动，属于热度惯性阶段；模型 catalog 经 OpenRouter / Bedrock / Hugging Face router 三通道持续扩充的差异化路线不变。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 21,265 | 22,024 | +759 |
| 总 Forks | 3,094 | 3,275 | +181 |

**核心变化概要**：

1. Stars 单日 +759（+3.6%），为四天连榜最高单日增量；
2. 主干提交自 12 月 4 日后暂歇，本轮热度以社区自然增长为主；
3. 总量突破 22K，保持「四个半月 22K」的高速增长曲线。


---

*数据来源：GitHub 仓库 (andrewyng/openworker)，2026 年 12 月访问*


---

### 更新 5 — 2026年12月9日

**更新原因**：连续第五日登上 Trending（第 6 次上榜），API 精确数据总 Stars 从 22,024 增至 22,101（+76），Forks 从 3,275 增至 3,286（+11）。增量继续回落，热度长尾延续。

**最新动态**：连续第五日在榜，单日增量回落至 +76（五日序列：+123 → +719 → +226 → +759 → +76），热度从峰值进入长尾。主干提交仍停在 12 月 4 日（builder memory 指南、harness-builder beta9、SDK fingerprinting 修复），本轮增长完全由社区自然关注驱动。五日累计 +1,904，总量站稳 22K，保持「四个半月 22K+」的高增长曲线。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 22,024 | 22,101 | +76 |
| 总 Forks | 3,275 | 3,286 | +11 |

**核心变化概要**：

- 连续第五天在榜，单日 +76，五日累计 +1,904，热度进入长尾
- 主干提交自 12 月 4 日后暂歇，本轮增量由社区自然增长驱动
- 桌面应用 + Harness SDK 双产品线进入生态建设期
