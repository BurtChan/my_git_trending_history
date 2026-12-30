# Moltskin Browser 项目分析

## 项目名称
**Moltskin Browser** — 开源反检测指纹浏览器，面向多账号运营与 AI Agent 的浏览器环境隔离
- **GitHub**: [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)
- **许可证**: MIT

---

## 项目概述

Moltskin 是一个本地优先（local-first）的开源反检测指纹浏览器，基于打了补丁的 Chromium 159 内核构建。它的核心能力是让每个浏览器窗口运行在完全隔离的 Profile 目录中，拥有各自一致连贯的硬件/操作系统指纹、Cookie 与代理配置——既服务于电商、社媒运营等场景的**可视化多账号操作**，也可以作为 **Antigravity、Claude Code、Codex、Cursor、Playwright 等 AI 编码代理的 Profile 隔离浏览器**使用。

与市面上多数指纹浏览器（如 AdsPower、BitBrowser）采用商业闭源收费模式不同，Moltskin 走了「永久开源、零付费插件」的路线：本地 FastAPI 守护进程监听 127.0.0.1，SQLite WAL 存储 + 操作系统钥匙串/DPAPI 加密敏感凭据，无云端账号、无遥测、无内购。项目对 AI Agent 生态的支持相当激进——README 直接内置了「AI 零 GUI 引导手册」（AI_QUICKSTART.md、SKILL.md、llms.txt），用户只需把仓库地址丢给 AI 代理，代理即可自行完成安装、创建 Profile/代理配置并执行任务。

项目由 LINUX DO 社区孵化，当前发布 v1.0.20（macOS 版），提供 macOS arm64 / Windows x64 / Linux x86_64 全平台安装包，内置独立 Chromium 内核下载（159/158/156 三通道）。值得注意的是，项目明确声明不提供任何代理/翻墙网络服务、不含验证码绕过工具，定位为合规的浏览器隐私研究与多环境 QA 工具。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| C++ 内核指纹隔离 | Chromium 159 上打 10 个正交 C++ 补丁（40/40 原生能力探测通过），每窗口独立的 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹，硬件随机采样不放回，WebRTC 防泄漏 |
| 智能代理池与地理对齐 | 直接粘贴 SOCKS5/HTTP(S) 链接、curl 命令、Clash/Mihomo listeners YAML 或端口段；支持前置代理链（本地 Clash → 住宅 IP，无需 TUN）、动态 IP 轮换、出口 IP 查重与时区/语言自动对齐 |
| 原生 Chrome 翻译 | 无需扩展的地址栏/右键全页翻译（替换/双语视图），本地 SQLite 缓存，严格走各窗口绑定代理且不改 navigator.language |
| 批量操作与一键迁移 | 批量代理/标签/启动/缓存工具、扩展自动挂载、2FA TOTP 自动填充的本地加密凭据库、多窗口同步器、Excel/CSV/AdsPower/BitBrowser 导入与 Local API 兼容桥 |
| 内置与外部 AI 控制 | 多供应商 API 切换器与带人工审批门的 Side Agent；moltskin-browser CLI、moltskin-mcp（71 个 MCP 工具）、Playwright/browser-use/Stagehand 三行 CDP 接入 |
| 100% 本地优先 | FastAPI 本地守护进程（23 个模块化 APIRouter）+ SQLite WAL + OS Keychain/DPAPI 加密，无云账号、无遥测、无付费层 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 浏览器内核 | Chromium 159.0.8154.113（10 个正交 C++ 指纹补丁） |
| 本地服务 | Python 3.12 + FastAPI（23 个模块化 APIRouter） |
| 存储 | SQLite（WAL 模式）+ OS Keychain / Windows DPAPI 凭据加密 |
| AI 接入 | MCP Server（71 工具）、Python/Node SDK（pip/npm install moltskin）、CDP 协议 |
| 自动化 | Playwright / browser-use / Stagehand 三行接入 |
| 平台 | macOS arm64（签名+公证）、Windows x64（安装版/便携版）、Linux x86_64 |

---

## 项目亮点

### 内核级指纹伪造而非 JS 层注入

大多数指纹浏览器依赖 JavaScript 注入改写 navigator 等接口，容易被深层探测识破。Moltskin 直接在 Chromium C++ 层打补丁，实现了 10 个正交补丁并通过 40/40 项原生能力探测——OS/GPU/屏幕/字体/Canvas/WebAudio 指纹在渲染引擎层面就是一致的，抗探测能力有本质区别。

### 为 AI Agent 而生的「零 GUI」工作流

项目把「让 AI 代理自己配置浏览器」做成了一等公民：AI_QUICKSTART.md + SKILL.md + llms.txt 构成完整的机器可读引导链，71 个 MCP 工具覆盖 Profile/指纹/代理/页面控制/凭据/社交排程全生命周期，敏感操作还带人工审批门。这让它从「多账号工具」升级为「AI Agent 的浏览器基础设施」。

### 真机级多账号运营细节

从 Clash listeners YAML 直接粘贴、前置代理链（无需 TUN 全局代理）、出口 IP 查重告警，到 2FA TOTP 自动填充、AdsPower/BitBrowser 无缝迁移与 Local API 兼容桥，项目对多账号运营者的真实工作流理解很深，迁移成本几乎为零。

### 永久免费开源的商业模式差异化

在指纹浏览器普遍按窗口数/月订阅收费（AdsPower、BitBrowser 均数百元/月）的市场里，MIT 协议 + 零付费插件的承诺形成了鲜明差异化，社区（LINUX DO + 微信群）驱动迭代。

---

## 应用场景

### 跨境电商与社媒多账号运营

每个店铺/账号一个隔离 Profile，指纹、Cookie、代理、时区完全独立；Excel/CSV 批量导入与 AdsPower/BitBrowser 一键迁移让存量账号平滑搬家；多窗口同步器支持批量操作。

### AI Agent 的浏览器执行环境

为 Claude Code/Codex/Cursor 提供 Profile 隔离的真实浏览器：代理给 Agent 一个带住宅 IP 的浏览器环境执行搜索、发帖、数据采集任务，MCP 三行接入，敏感操作保留人工审批。

### 隐私防护与反关联研究

安全研究者可用本地自检脚本（verify_moltskin.py）验证指纹隔离覆盖率，配合 BENCHMARKS.md 的基准数据做多环境 QA 与隐私合规测试。

### 内容发布与社交排程

内置 stage_social_media、schedule_social_post 等 12 个社交域 MCP 工具，支持多窗口内容排程与日历任务，配合「仿人类输入」（paste_as_human）降低自动化痕迹。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ 总 Star 数 | **2,769** |
| 🍴 总 Fork 数 | **423** |
| 📈 今日新增 Star | **+600（12 月 31 日）** |
| 📅 创建时间 | 2026-10-25 |
| 📄 开源协议 | MIT |
| 🏷️ 主要标签 | anti-detect-browser, fingerprint-browser, chromium, mcp, ai-agent |


## 📋 更新记录

### 更新 1 — 2026 年 12 月 29 日

**更新原因**：连续第二天登上 GitHub Trending（今日 +532 stars，总 Star 数从 1,034 增至 1,642，单日净增 +608）。

**最新动态**：

Moltskin 在 12 月 28 日迎来一轮密集更新：MCP 能力正式闭环（#215），补齐 AI 账号池化、视频下载暂存与社交分发全链路，MCP 工具数量已达 72 个；Windows 端新增原生无边框 WCO 面板标题栏与跨平台快捷键（#219）；修复了 X（Twitter）`/i/jf/onboarding` 登录墙重定向检测（#220）。内核方面，159.0.8154.113（v120）成为主力通道，158/156/.59 已标记为 legacy 内核并引导用户升级。社区生态同步扩张——法语 README 落地（#214），双语贡献指南升级并新增 PR 模板（#212）。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 1,034 | 1,642 | +608 |
| 总 Forks | 218 | 281 | +63 |
| 今日新增 Stars | — | +532 | — |

**核心变化概要**：
- MCP 闭环：AI 账号池、视频下载暂存、社交 fanout 全链路打通，MCP 工具达 72 个
- Windows 原生无边框 WCO 面板标题栏 + 跨平台快捷键
- X 登录墙重定向检测修复，社媒自动化稳定性提升
- 内核策略调整：159.0.8154.113（v120）为主力，158/156 标记 legacy
- 国际化推进：法语 README、双语贡献指南、PR 模板

### 更新 2 — 2026 年 12 月 30 日（连续第二日在榜）

**更新原因**：连续第二天登上 GitHub Trending（今日 +480 stars，总 Star 数从 1,642 增至 2,550，单日净增 +908）。

**最新动态**：
- 12 月 30 日连续保持高频迭代：内置 OpenAI Provider 新增 Responses API 支持（#336），Agent 接入能力进一步增强
- Web 端代理批量导入预览适配暗色模式（#332）
- POSIX 环境修复非 UTF-8 ps 输出容错，并新增智谱 GLM 文字模型自动回退，环境兼容性持续提升

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 1,642 | 2,550 | +908 |
| 总 Forks | 281 | 406 | +125 |
| 今日新增 Stars | +532 | +480 | — |

**核心变化概要**：
- 连续第二日在榜，单日净增 +908（较昨日 +608 进一步放大），总量突破 2,500
- 内置 OpenAI Provider 支持 Responses API（#336），Agent 接入层持续增强
- Forks 281 → 406（+125），社区贡献活跃度显著上升



### 更新 3 — 2026 年 12 月 31 日（连续第三日在榜）

**更新原因**：连续第三天登上 GitHub Trending（页面显示今日 +600 stars），总 Star 数从 2,550 增至 2,769（+219，API 精确数据），Forks 从 406 增至 423（+17）。

**最新动态**：
- v1.0.21 发布（12 月 30 日）：Chromium 159.0.8154.113 内核，macOS/Windows 指纹对抗测试 40/40 全过
- 外部 Agent harness 支持扩展至 31 个目标（新增 WorkBuddy、CodeBuddy、Grok Build、Hermes 等）
- 可见推理摘要、DeepSeek thinking 模式与逐轮 CoT 块支持落地（#345），Agent 透明度增强

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 2,550 | 2,769 | +219 |
| 总 Forks | 406 | 423 | +17 |
| 今日新增 Stars | +480 | +600 | — |

**核心变化概要**：
- 连续第三日在榜，总量 2,550 → 2,769（+219）
- v1.0.21 发布，Chromium 159 内核指纹隐身能力持续对齐
- Agent 生态接入扩展至 31 个 harness 目标，Hermes 等主流框架被官方支持


---

## 总结

Moltskin 把商业指纹浏览器的核心能力（内核级指纹隔离 + 代理池 + 多账号批量运营）做成了 MIT 开源免费产品，并率先为 AI Agent 时代设计了完整的 MCP/CLI/Skill 接入层——在多账号运营工具收费高昂、AI Agent 缺乏真实浏览器执行环境的双重背景下，它切入了一个正在快速升温的交叉赛道。

---

*数据来源：GitHub 仓库 (yushui2022/Moltskin-Browser)，2026 年 12 月访问*
