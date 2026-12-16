# Rusty Teams 项目分析

## 项目名称
**Rusty Teams** — 用 Rust 编写的原生 Microsoft Teams 客户端，无需管理员批准即可在 Windows、Linux 和 macOS 上运行
- **GitHub**: [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
- **许可证**: MIT

---

## 项目概述

Rusty Teams 是一个非官方的第三方 Microsoft Teams 桌面客户端，用 Rust 从零构建，基于 Zed 编辑器同款的 GPUI 界面框架渲染。它解决的核心痛点非常明确：微软官方 Teams 客户端以臃肿、资源占用高著称，而在 Linux 上更长期只有功能残缺的 PWA 包装版本本；同时企业员工安装官方客户端往往需要 IT 管理员授权。Rusty Teams 使用与 Teams 网页版完全相同的 Web API，因此可以直接在企业租户中使用——无需应用注册、无需管理员同意，用工作账号登录即可。

技术实现上，项目的架构颇具巧思：它通过一个隐藏的浏览器页面（Windows 上是 WebView2，Linux/macOS 上是本机 Chrome 调试端口）加载 Teams 网页版，从页面的 MSAL 缓存中提取令牌，再由 Rust 侧自行发起所有 API 请求。访问令牌只保存在内存中、从不落盘；微软登录会话则留在浏览器的独立 profile 里。实时消息通过 Rust 直接打开 Trouter 长连接 socket，本地 SQLite 缓存 + FTS5 全文索引让应用启动即渲染、搜索完全离线可用。

项目于 2026 年 10 月 7 日创建，仅两个多月即登上 GitHub Trending，对 Microsoft Teams 这一企业刚需场景与 Rust 桌面应用的组合提供了少见的高质量开源实现。内置的本地 MCP 服务器（默认关闭）还让 Claude Code、Codex CLI、Cursor 等编码 Agent 可以读取允许的聊天记录并起草回复，是「AI Agent 接入办公通讯」方向的前瞻探索。

---

## 核心功能

| 功能域 | 说明 |
|--------|------|
| 聊天与频道 | 置顶顺序、聊天文件夹、隐藏团队、已读回执、输入指示器、在线状态、@提及动态源 |
| 消息与编辑器 | 发送/编辑/删除/表情/引用回复/转发/保存/置顶，Markdown 快捷键、定时发送、草稿跨重启保留 |
| 通话与会议 | 1:1 与群组通话、从会议聊天加入会议、视频/屏幕共享/背景虚化/实时字幕、主持人控制 |
| 日历 | Outlook 日历，可选合并 Google Calendar 账号 |
| Agents (MCP) | 本地 MCP 服务器，Agent 只能起草回复由人工发送；一键配置 Claude Code / Codex CLI / Copilot CLI / VS Code / Cursor |
| 应用体验 | 离线全文搜索、Ctrl+K 切换器、访客组织切换、系统托盘、自动更新、Teams 原生键盘快捷键 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 语言 | Rust 2024 edition |
| UI 框架 | GPUI（Zed 编辑器同款） |
| 通话引擎 | libwebrtc + Teams 信令、SDP 翻译 |
| 本地存储 | SQLite 缓存 + FTS5 全文搜索 + 图片文件缓存 |
| 微软集成 | Microsoft Graph 类型化客户端（批量与分页）、Teams chat service（ic3）、Trouter 实时 socket |
| 会话层 | 隐藏浏览器页面 CDP 协议 + MSAL 令牌提取（WebView2 / Chrome） |
| AI 接口 | 本地 MCP 服务器（默认关闭） |
| 打包 | Windows exe / Linux AppImage、deb、rpm、Flatpak、Arch / macOS .app |

---

## 项目亮点

### 无需管理员批准的企业租户直连

复用 Teams 网页版的同一套 API，账号已能用网页版就能用客户端——无需应用注册、无需 IT 管理员同意流程，绕开了企业软件落地最常见的组织阻力。

### 深度原生体验而非网页套壳

从频道帖子卡片、会议聊天的大厅/名册/发言指示器，到 Adaptive Cards、GIF、贴纸、定时发送、草稿持久化，消息体验对齐官方客户端；Wayland 屏幕共享走桌面 ScreenCast portal，Linux 托盘兼容 StatusNotifierItem。

### 安全设计克制而周全

密码永远不经手客户端；访问令牌仅存内存；Google Calendar refresh token 写入操作系统 keyring 且先写后清；通话后生成匿名化通话报告且可在设置中关闭。

### 面向 AI Agent 的前瞻接口

内置本地 MCP 服务器，编码 Agent（Claude Code、Codex CLI、Cursor 等）可读取允许的聊天并起草回复——但发送权始终在人手中，还可从消息工具栏直接把消息交给编码 Agent CLI 处理。

---

## 应用场景

### Linux 企业用户的 Teams 替代方案

官方 Teams 在 Linux 上长期只有功能受限的 PWA，Rusty Teams 提供了通话、屏幕共享、托盘、自动更新俱全的原生体验，是 Linux 桌面企业用户的最佳选择。

### 受限企业环境下的轻量接入

无法通过管理员审批安装官方客户端、但可使用 Teams 网页版的员工，可直接下载绿色版客户端登录工作账号，配合便携安装与本地缓存实现快速上手。

### 跨平台办公一致性需求

Windows / Linux / macOS 三端功能对齐，访客组织切换与未读计数让同时服务多个租户的顾问、外包人员获得一致体验。

### AI Agent 与办公通讯的实验场

通过 MCP 把团队聊天接入编码 Agent 工作流，适合探索「Agent 起草、人工发送」的人机协作模式的团队与开发者。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ Stars | 2,472 |
| 🍴 Forks | 282 |
| 📈 今日新增 | +777 stars today |
| 📅 创建时间 | 2026-10-07 |
| 🌐 主要语言 | Rust |
| 📝 许可证 | MIT |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 16 日（连续第二天登上 Trending）

**更新原因**：Rusty Teams 连续第二天登上 GitHub Trending，Stars 1,385 → 1,695（+310，API 精确数据），Forks 171 → 202（+31）。

**最新动态**：迭代极为活跃——v0.9.0 正式版 12 月 14 日发布、v0.10.0 nightly 同日跟进；12 月 15 日集中合并一批修复：Flatpak 场景改用 Flathub 浏览器完成登录、快捷键对话框恢复列出所有快捷键、编辑消息保留图片、联系人真实在线状态与头像加载；通话侧接通音频不再等待麦克风、Windows 摄像头首次打开即成功、VA-API 硬件编码兼容填充帧与回退 surface 上传。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 1,385 | 1,695 | +310 |
| 🍴 Forks | 171 | 202 | +31 |

**核心变化概要**：

- v0.9.0 正式版发布（12-14），v0.10.0 nightly 同日跟进，发布节奏快
- 一批个人体验修复落地：消息编辑保留图片、联系人在线状态与头像恢复正常
- 通话与视频稳定性增强：Windows 摄像头即开即用、VA-API 硬件编码修复

---

### 更新 2 — 2026 年 12 月 17 日（连续第三天登上 Trending）

**更新原因**：Rusty Teams 连续第三天登上 GitHub Trending，Stars 1,695 → 2,472（+777，API 精确数据），Forks 202 → 282（+80），单日增速较昨日（+310）翻倍以上。

**最新动态**：12 月 16 日发布 v0.10.1 正式版与 v0.11.0 nightly，迭代节奏加快；通知系统新增按周计划暂停通知（#701）；一批聊天与本地化修复落地：@ 提及选择器不再跨组织推荐人员（#893）、消息编辑保留视频片段（#730）、转发会议本地化为法语（#923）、消息时间不再遮挡从右到左文本（#666）。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| ⭐ Stars | 1,695 | 2,472 | +777 |
| 🍴 Forks | 202 | 282 | +80 |

**核心变化概要**：
1. 连续第三天在榜，单日 +777 较昨日（+310）显著放量
2. v0.10.1 正式版与 v0.11.0 nightly 同日发布
3. 按周暂停通知等体验功能落地，多语言与 RTL 文本修复持续


## 总结

Rusty Teams 用 Rust 与 GPUI 打造了 Microsoft Teams 缺位已久的高质量原生第三方客户端：复用 Teams 网页版 API 实现零管理员审批的企业租户直连，令牌仅存内存、凭据走系统 keyring 的克制安全设计，加上本地 MCP 服务器对 AI Agent 工作流的前瞻接入，让它上线两个多月即冲上 Trending——对 Linux 企业用户是刚需解法，对 Rust 桌面开发者是一份优秀的真实复杂度参考实现。

---

*数据来源：GitHub 仓库 (danieldaeschle/rusty-teams)，2026 年 12 月访问*

*首次分析：2026 年 12 月 15 日 | 最近更新：2026 年 12 月 17 日*
