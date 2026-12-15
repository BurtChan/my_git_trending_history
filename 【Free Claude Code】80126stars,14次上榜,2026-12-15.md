# Free Claude Code 项目分析

## 项目名称

**Free Claude Code** — 免费使用 Claude Code 的 API 代理服务器，将请求路由到免费或本地 LLM

- **GitHub**: [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)
- **许可证**: MIT License

---

## 项目概述

free-claude-code 是一个轻量级的 API 代理服务器，它拦截 Claude Code 的 API 请求，并将其路由到免费的或本地的 LLM 提供商（如 NVIDIA NIM、OpenRouter、LM Studio、llama.cpp 等），使用户无需 Anthropic API Key 即可免费使用 Claude Code CLI 和 VSCode 扩展。

该项目的核心理念是作为 Claude Code 的**即插即用替代品（Drop-in Replacement）**，只需设置 2 个环境变量即可使用，无需修改 Claude Code 本身的任何代码。此外，它还创新性地支持通过 Discord 或 Telegram 机器人远程控制 Claude Code 进行编程，甚至支持语音消息输入。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| **零成本使用** | 通过 NVIDIA NIM（40 请求/分钟）、OpenRouter 等免费额度实现免费使用 |
| **即插即用** | 无需修改 Claude Code，直接作为代理替换，仅需 2 个环境变量 |
| **多提供商支持** | 支持 NVIDIA NIM、OpenRouter、DeepSeek、LM Studio、llama.cpp 五大后端 |
| **按模型映射** | 可将特定的 Claude 模型路由到不同的提供商 |
| **思维链支持** | 解析 `<thinking>` 标签，支持 Claude 的思考块输出 |
| **智能限流** | 智能节流机制防止 API 过度使用 |
| **Discord/Telegram 机器人** | 通过消息平台远程编程，支持会话持久化和实时进度显示 |
| **语音笔记** | 支持语音消息，自动转录并作为常规提示处理 |
| **子代理控制** | 防止子代理失控 |
| **高度可扩展** | 可轻松添加自定义提供商和消息平台 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| **Web 框架** | FastAPI（uvicorn ASGI 服务器） |
| **AI SDK** | OpenAI Python SDK |
| **消息平台** | discord.py + python-telegram-bot |
| **语音处理** | Whisper（语音转文字） |
| **包管理** | uv（现代 Python 包管理工具） |
| **主要语言** | Python（99.5%）+ Shell（0.5%） |

---

## 项目亮点

1. **零门槛入门** — 仅需 2 个环境变量配置，极大降低了使用门槛
2. **多后端冗余** — 支持多个免费 LLM 后端提供商，确保可用性和灵活性
3. **本地运行能力** — 通过 LM Studio 和 llama.cpp 支持完全离线/本地运行
4. **远程编程能力** — 通过 Discord/Telegram 可随时随地使用 Claude Code

---

## 应用场景

1. **个人开发者免费使用 Claude Code**：无需 Anthropic API Key 即可体验 Claude Code 编程辅助
2. **本地隐私开发**：通过 LM Studio/llama.cpp 本地部署，完全离线 AI 编程助手
3. **远程编程协作**：通过 Discord/Telegram 机器人随时随地发起编程任务
4. **多模型对比测试**：利用不同提供商的模型进行对比测试，选择最优方案

---

## Star 数据

| 指标 | 数值 |
|------|------|
| **总 Stars** | 80,126 |
| **Forks** | 12,465 |
| **今日新增** | +533 |
| **许可证** | AGPL-3.0 |
| **主要语言** | Python |

---

## 总结

free-claude-code 是一个巧妙的开源项目，通过代理机制让开发者无需 Anthropic API Key 即可免费使用 Claude Code。项目基于 FastAPI 构建轻量级代理服务，支持 NVIDIA NIM、OpenRouter、LM Studio 等多个后端，还集成了 Discord/Telegram 远程控制和语音输入等特色功能。凭借 MIT 协议、极低的使用门槛和丰富的功能，在短时间内吸引了近 4,000 Star，是 AI 编程工具领域值得关注的开源项目。
---

## 📋 更新记录

### 更新 1 — 2026 年 8 月 3 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单，Star 数出现爆发式增长

**最新动态**：
free-claude-code 自首次分析以来实现了惊人的 **10 倍以上增长**，Star 数从约 3,900 飙升至 **43,847**（+39,947）。这一爆发式增长与 2025-2026 年 AI 编程工具的浪潮高度吻合——Claude Code 成为最受开发者欢迎的 AI 编程助手之一，而 free-claude-code 作为零成本使用 Claude Code 的唯一可行方案，自然成为社区关注的焦点。项目持续支持 NVIDIA NIM、OpenRouter、LM Studio、llama.cpp 等后端，Discord/Telegram 远程编程功能也持续迭代。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | ~3,900 | 43,847 | +39,947 |

**核心变化概要**：
- Star 数从约 3,900 增长至 43,847，增幅超 **10 倍**，进入 GitHub 4 万 Star 俱乐部
- AI 编程工具（特别是 Claude Code）在 2025-2026 年成为主流开发方式，免费代理需求井喷
- 项目作为「零成本使用 Claude Code」的唯一可行方案，持续获得社区高度关注
- 多后端支持（NVIDIA NIM、OpenRouter、DeepSeek、LM Studio、llama.cpp）确保了灵活性和可用性

### 更新 2 — 2026 年 8 月 4 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单

**最新动态**：
- 项目已支持 **30+ 提供商**，包括 Claude Code、Codex CLI、Pi 等主流 AI 编码代理，生态覆盖面持续扩大
- 技术栈升级至 **Python 3.14**，采用 uv 包管理和 Pytest 测试框架，累计提交达 871 次
- 新增 **Claude Code 分层路由**（Fable/Opus/Sonnet/Haiku），支持根据任务复杂度智能选择模型层级
- 支持语音输入，集成**桌面系统集成**（系统托盘/菜单栏），管理后台可通过 localhost:8082 访问

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 43,847 | 43,913 | +66 |
| 总 Forks | — | 7,247 | — |

**核心变化概要**：
- Star 数从 43,847 增至 43,913（+66），增长趋于平稳，进入成熟期
- 提供商数量从 5 大后端扩展至 30+，覆盖几乎所有主流 AI 编码代理
- Claude Code 分层路由（Fable/Opus/Sonnet/Haiku）实现精细化成本控制
- 桌面集成和管理后台使项目从 CLI 工具升级为完整的桌面应用方案

### 更新 3 — 2026年8月4日（再次登上 Trending）

**最新 Star 数据**：

| 总 Stars | 43,913 | 44,169 | +256 |

- Star 数从 43,913 增至 44,169（+256），日增 278 颗 Star

**更新原因**：项目再次登上 GitHub Trending 榜单，Star 数从 43,913 增长至 44,169（+256），日增 278 颗 Star

Star 增长 256 颗，日增 278 颗（Trending）。Use Claude Code, Codex and Pi for free from your terminal, app, IDE, or phone like OpenClaw (voice supported)

> 更新依据：GitHub Trending 2026-08-04 数据，Star 数由 GitHub API 实时获取

---

### 更新 4 — 2026 年 8 月 24 日（再次登上 Trending）
**更新原因**：项目时隔 20 天再次登上 GitHub Trending 榜单，Star 持续高速增长

**最新动态**：
- Star 数从 44,169 增至 47,717（+3,548），今日单日新增 1,040 Stars，免费使用 Claude Code 的需求持续旺盛。
- 项目已支持从终端、App、IDE、手机多种入口免费使用 Claude Code / Codex / Pi，并支持类 OpenClaw 的语音输入。
- Fork 数增至 7,852，社区围绕多后端（NVIDIA NIM、OpenRouter、LM Studio、llama.cpp）的部署与定制活跃。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 44,169 | 47,717 | +3,548 |
| 总 Forks | 7,247 | 7,852 | +605 |

**核心变化概要**：
1. Star 从 44,169 增至 47,717（+3,548），第 4 次登上 Trending
2. 支持终端/App/IDE/手机多入口 + 语音输入
3. Fork 增至 7,852，多后端部署生态活跃

---

---

### 更新 5 — 2026 年 8 月 25 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单

**最新动态**：Free Claude Code 持续在榜，Star 单日再增 1,057（47,717 → 48,774），Fork 从 7,852 增至 7,975（+123）。作为 Claude Code 免费替代接入方案的代表项目，其增长与 Claude Code 生态热度高度联动，逼近 49K。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 47,717 | 48,774 | +1,057 |
| 总 Forks | 7,852 | 7,975 | +123 |

**核心变化概要**：
- Star 增至 48,774（+1,057），与 Claude Code 生态热度联动增长
- Fork 增至 7,975，主表 Fork 数据本次一并修正（原 ~740 为早期估算残留）
- 主表 Star/Fork/今日新增三项全部由估算值修正为精确值

---

### 更新 6 — 2026 年 8 月 26 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单

**最新动态**：Free Claude Code 连续多日在榜，Star 突破 5 万大关（48,774 → 50,095，+1,321），Fork 从 7,975 增至 8,130（+155）。零成本使用 Claude Code 的需求持续旺盛，项目稳居 5 万 Star 俱乐部，增长动能不减。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 48,774 | 50,095 | +1,321 |
| 总 Forks | 7,975 | 8,130 | +155 |

**核心变化概要**：
- Star 突破 50,000（+1,321），持续与 Claude Code 生态热度联动
- Fork 增至 8,130，社区二次开发活跃
- 主表 Star/Fork/今日新增三项同步更新


---

### 更新 7 — 2026 年 10 月 12 日（时隔 47 天再次登上 Trending）

**更新原因**：free-claude-code 时隔 47 天（8 月 26 日后）再次登上 GitHub Trending（第 7 次上榜），API 口径总 Stars 从 50,095 增至 58,352（+8,257，离榜期间累计），Forks 从 8,130 增至 9,262（+1,132）。

**最新动态**：

项目离榜近两个月仍保持日均约 175 Star 的自然增速，Star 总量从 50K 跨越 55K 直逼 58K。免费/本地路由 Claude Code 的需求在 Claude 官方订阅持续涨价与使用限额收紧的背景下依然旺盛，社区持续活跃（Fork 突破 9,200）。本次回榜单日 +506，属长间隔回榜的存量曝光叠加，无重大版本变化。

**核心变化**：

- Star 50,095 → 58,352（+8,257 离榜累计），第 7 次上榜
- Fork 8,130 → 9,262（+1,132），社区二次开发持续活跃
- 无重大版本发布，增长由 Claude 生态需求长期驱动

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 50,095 | 58,352 | +8,257 |
| 总 Forks | 7,975 | 9,262 | +1,287 |

### 更新 8 — 2026 年 10 月 13 日（连续第二天在榜）

**更新原因**：free-claude-code 连续第二天登上 GitHub Trending（第 8 次上榜），API 口径总 Stars 从 58,352 增至 58,987（+635），Forks 从 9,262 增至 9,302（+40）。

**最新动态**：

项目进入新一轮密集开发：10 月 12 日连发多个 PR——支持为每个 provider 配置多个 API Key 并在请求间自动选择（#2057/#2058）、新增模型路由与 fallback effort 配置（#2055）、跨模型 fallback 时保留 classifier policy（#2056）。项目正从「单一免费代理」向「多后端智能路由网关」演进，与 Anthropic 官方行为兼容性持续打磨。

**核心变化**：

- Star 58,352 → 58,987（+635），连续第二天在榜，第 8 次上榜
- Fork 9,262 → 9,302（+40）
- 新增多 API Key 池化与自动 fallback 选择、模型路由/fallback effort 配置（#2055–#2058）

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 58,352 | 58,987 | +635 |
| 总 Forks | 9,262 | 9,302 | +40 |



---

*数据来源：GitHub 仓库 (Alishahryar1/free-claude-code)，2026 年 12 月访问*
*首次分析：2026 年 8 月 | 最近更新：2026 年 12 月 15 日*

### 更新 9 — 2026 年 11 月 12 日

**更新原因**：再次登上 GitHub Trending（第 9 次上榜），API 口径总 Stars 从 58,987 增至 68,820（+9,833），Forks 从 9,302 增至 10,717（+1,415）。

**最新动态**：
时隔一个月再次登上 Trending（第 9 次上榜），API 口径总 Stars 从 58,987 增至 68,820（+9,833，离榜期间累计），Forks 从 9,302 增至 10,717（+1,415）。项目进入高频发版期：11 月 12 日单日连发 v6.19.10/v6.19.11 两个版本，近期 commits 集中在协议翻译层稳定性——完整 tool call 缓冲后再翻译（#2362）、空流式 tool 参数解析修复（#2360）、web_fetch 无 charset Content-Type 的 RuntimeError 修复（#2344）。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 58,987 | 68,820 | +9,833 |
| 总 Forks | 9,302 | 10,717 | +1,415 |
| Open Issues | — | 388 | — |

**核心变化概要**：

1. 总 Stars 58,987 → 68,820（+9,833，离榜一个月累计），逼近 7 万关口
2. Forks 9,302 → 10,717（+1,415），社区生态持续扩张
3. 单日双版本（v6.19.10/v6.19.11），协议翻译层稳定性修复密集落地

---

### 更新 10 — 2026 年 11 月 13 日（连续第二天在榜）

**更新原因**：连续第二天登上 GitHub Trending（第 10 次上榜），API 精确数据总 Stars 从 68,820 增至 69,436（+616），Forks 从 10,717 增至 10,777（+60），Open Issues 388 → 396。

**最新动态**：
项目延续高频发版维护节奏：11 月 12 日 v6.19.9 → v6.19.11 三连发，commits 集中在协议翻译层稳定性——长上游 cooldown 期间自动回退（#2359）、web_fetch 对无 charset Content-Type 的 RuntimeError 修复（#2344）、空流式 tool 参数回落到 start input（#2360）、完整 tool call 缓冲后再做协议翻译（#2362），另批量升级 13 项依赖（#2298）。零成本使用 Claude Code 的核心需求持续旺盛。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 68,820 | 69,436 | +616 |
| 总 Forks | 10,717 | 10,777 | +60 |
| Open Issues | 388 | 396 | +8 |

**核心变化概要**：

1. 总 Stars 68,820 → 69,436（+616），突破 6.9 万
2. Forks 10,717 → 10,777（+60），社区生态稳步扩张
3. 单日三版本连发（v6.19.9→v6.19.11），5 个 patch 集中于协议翻译层稳定性

---

### 更新 11 — 2026 年 12 月 5 日（时隔 22 天再次登上 Trending，第 11 次上榜）

**更新原因**：项目再次登上 GitHub Trending（第 11 次上榜），API 精确数据总 Stars 从 69,436 增至 76,843（+7,407），Forks 从 10,777 增至 11,965（+1,188），Open Issues 457。

**最新动态**：
项目延续高频发版节奏：12 月 3 日 v6.19.69 → v6.19.71 三连发，commits 集中在安装器与 provider 架构收敛——Windows PowerShell 环境下丢弃 PowerShell 7 模块路径（#2618）、内置 provider 改为单表驱动并清理失效代码（#2616）、attempt loop 统一接管 provider 执行并移除 Chat stream runner（#2615）。FCC 现聚合 61 个 provider（含 NVIDIA NIM、OpenRouter、Groq、Google AI Studio 等免费额度）与本地模型（Ollama/LM Studio/llama.cpp），月度免费 token 池超 13 亿，并支持原生浏览器会话（multi-harness + multi-model）与 Discord/Telegram 远程操控。许可证口径经社区文档核实更正为 AGPL-3.0。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 69,436 | 76,843 | +7,407 |
| 总 Forks | 10,777 | 11,965 | +1,188 |
| Open Issues | 396 | 457 | +61 |

**核心变化概要**：

1. 总 Stars 69,436 → 76,843（+7,407），逼近 7.7 万
2. v6.19.69–71 三连发：安装器修复 + provider 单表架构收敛
3. Forks 10,777 → 11,965（+1,188）；61 provider / 1.3B+ 免费 token 生态持续扩张

---

### 更新 12 — 2026 年 12 月 6 日（连续第二天在榜，第 12 次上榜）

**更新原因**：项目连续第二天登上 GitHub Trending（第 12 次上榜），API 精确数据总 Stars 从 76,843 增至 77,393（+550），Forks 从 11,965 增至 12,101（+136），Open Issues 457 → 461。

**最新动态**：
项目保持活跃迭代：12 月 3 日单日合并 4 个 patch——Windows PowerShell 环境下安装器丢弃 PowerShell 7 模块路径（#2618）、内置 provider 改为单表驱动构建并清理失效代码（#2616）、attempt loop 统一接管 provider 执行并移除 Chat stream runner（#2615）、Telegram/Discord markdown 改用统一 walker 渲染（#2612）；12 月 2 日引入 per-request ProviderCall 结构（#2608）并收紧类型检查（对 Any 返回、未知属性直接报错，#2607）。61 provider 聚合（NVIDIA NIM、OpenRouter、Groq、Google AI Studio 等免费额度）与本地模型支持格局不变，月度免费 token 池保持 13 亿以上。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 76,843 | 77,393 | +550 |
| 总 Forks | 11,965 | 12,101 | +136 |
| Open Issues | 457 | 461 | +4 |

**核心变化概要**：

1. 总 Stars 76,843 → 77,393（+550），突破 7.7 万
2. Telegram/Discord markdown 统一 walker 渲染，消息平台输出一致性提升
3. Forks 11,965 → 12,101（+136）；61 provider / 1.3B+ 免费 token 生态持续扩张

---

### 更新 13 — 2026 年 12 月 14 日（时隔 8 天再次上榜，第 13 次上榜）

**更新原因**：项目时隔 8 天（12 月 6 日 → 12 月 14 日）再次登上 GitHub Trending，Stars 77,393 → 79,593（+2,200），Forks 12,101 → 12,345（+244），Open Issues 461 → 487。

**最新动态**：
- 连日发版：v6.19.79（12 月 13 日）、v6.19.80（12 月 14 日），保持高频 patch 节奏
- Telegram 接入安全收紧：默认忽略所有 Telegram 用户直至白名单放行（#586），杜绝陌生账号误触发送指令
- 工程细节修补：Windows 下 uv 安装器以 execution-policy bypass 运行（#2666）、web_fetch 按 meta charset 读取页面编码（#2659）、Claude Code 可请求服务端 Auto mode 检查（#2686）

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 77,393 | 79,593 | +2,200 |
| 总 Forks | 12,101 | 12,345 | +244 |
| Open Issues | 461 | 487 | +26 |

**核心变化概要**：

1. 总 Stars 77,393 → 79,593（+2,200），逼近 8 万关口
2. Telegram 默认拒绝策略上线，远程编程入口的安全性显著增强
3. 第 13 次上榜，隔 8 天回榜，增长曲线在 7.7 万-8 万区间保持陡峭

---

### 更新 14 — 2026 年 12 月 15 日（连续第二天在榜，第 14 次上榜）

**更新原因**：项目连续第二天登上 GitHub Trending（第 14 次上榜），API 精确数据总 Stars 从 79,593 增至 80,126（+533），Forks 从 12,345 增至 12,465（+120），Open Issues 487 → 488。

**最新动态**：
- 本日为纯趋势延续日：自 12 月 14 日 v6.19.80（Telegram 默认白名单策略，#586）后暂无新 release，近期 commits 与上一更新块覆盖内容一致，无新增代码动态
- Star 总量突破 8 万关口：离榜一周（12 月 6 日 → 12 月 14 日）累计 +2,200 后，连续第二天在榜再增 533，增长曲线在 8 万区间保持陡峭
- 61 provider 聚合（NVIDIA NIM、OpenRouter、Groq、Google AI Studio 等免费额度）+ 本地模型支持格局不变，月度免费 token 池保持 13 亿以上

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 79,593 | 80,126 | +533 |
| 总 Forks | 12,345 | 12,465 | +120 |
| Open Issues | 487 | 488 | +1 |

**核心变化概要**：

1. 总 Stars 79,593 → 80,126（+533），突破 8 万关口
2. 连续第二天在榜（第 14 次上榜），纯趋势延续、无新发版
3. Forks 12,345 → 12,465（+120），生态稳步扩张
