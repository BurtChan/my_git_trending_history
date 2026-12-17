# Passenger 项目分析

## 项目名称
**Passenger** — 基于 Avalonia 的免费开源 C#/.NET IDE：自带回退调试器、热重载、性能分析器与面向编码代理的 MCP 服务器
- **GitHub**: [Zaneris/passenger](https://github.com/Zaneris/passenger)
- **许可证**: MIT

---

## 项目概述
Passenger 是一个独立开发的全功能 C#/.NET 集成开发环境，用 C# 与 Avalonia UI 构建，原生支持 Windows、macOS（含 Apple Silicon）和 Linux。它的定位非常清晰：把通常只有付费 IDE（如 Rider）或收费插件才提供的「回退调试（Step Back Debugging）」「CPU/内存性能分析」「热重载」「数据库工具」等能力，做成一个 MIT 协议、无账号、无 license key、无遥测的免费 IDE。

项目基于 .NET 11 构建（IDE 内自带 .NET 11 运行时副本），能完整读取 C# 15 新语法，并且可以像书写的那样单步调试 .NET 11 的 runtime async 代码。对于 2024 年 8 月微软宣布退役 Visual Studio for Mac 后留下的 macOS .NET 开发空白，Passenger 是目前少数原生支持 Apple Silicon 的完整替代方案之一。

尤其值得注意的是它对 AI 编码代理的适配：Passenger 内置 MCP 服务器，Claude Code、Codex、GitHub Copilot、Antigravity 等 MCP 代理可以直接驱动 IDE 完成构建、测试、调试与性能分析，甚至能运行代理刚构建的应用或游戏——这是「代理时代的 IDE」这一新方向的早期落地实践。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| 回退调试 | 每个被调试的程序运行时自动录制（约 0.27µs/次调用），从任何断点（含未处理异常）可回退查看导致该状态的调用链与每步的变量值 |
| 调试器 + 热重载 | 条件断点、Smart Step Into、快照点（不停程序抓栈）、反编译无符号库、多程序并行调试；编辑代码即时热重载进运行中的程序 |
| CPU/内存分析器 | 基于 EventPipe 的采样分析：调用树、火焰图、堆快照对比，定位内存泄漏 |
| DB Deck 数据库工具 | SQLite/PostgreSQL/SQL Server/MySQL/MongoDB/Redis/DynamoDB 等的浏览、查询（基于 live schema 的补全）与事务内编辑 |
| XAML 工具链 | Avalonia/WPF/.NET MAUI 的 XAML 实时预览、绑定路径校验、Live Visual Tree、XAML 热重载；Windows 上还有 Windows Forms 设计器 |
| MCP 代理支持 | 内置 MCP 服务器，让 AI 编码代理像人一样使用 IDE 的构建/调试/性能分析能力 |
| 容器与 Aspire | 调试 compose 文件/Dockerfile/AppHost 中的每个 .NET 服务，Aspire 指标图表化 |
| 测试与覆盖 | 行/分支覆盖标注、保存即重跑受影响测试、支持 xUnit/NUnit/MSTest/TUnit 及 Godot 测试框架 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| IDE 框架 | Avalonia UI（跨平台） |
| 运行时 | .NET 11 / C# 15（支持面向 .NET 8+ 的项目） |
| 调试器底座 | 自研调试器（源自 SharpDbg 与 ICorDebugSharp，经 ICorDebug） |
| 性能分析 | EventPipe 采样分析器 |
| AI 集成 | MCP（Model Context Protocol）服务器 |
| 构建/包管理 | just recipes、NuGet（packages.lock.json 锁定） |

---

## 项目亮点
### 零配置的回退调试
录制器内嵌于被调试程序中、默认开启且几乎零开销，从第一个调试会话起就可用。断点处编辑器会灰显「按当前值判断不会执行」的代码并给出未来值，这在排查偶发异常时价值极大。

### AI 代理可完整驾驶的 IDE
通过 MCP，编码代理不仅能写代码，还能构建、跑测试、设断点、看性能曲线——把「代理写完代码没人验证」的痛点闭环了。这与当前 agent coding 工具链的发展方向高度契合。

### macOS .NET 生态的填补者
Visual Studio for Mac 退役后，macOS 上一直没有原生的完整 .NET IDE。Passenger 在 Apple Silicon 上原生运行，调试 attach 无需额外授权或签名，键位默认兼容 Visual Studio（可切 VS Code/Rider 风格）。

### MIT、无遥测、无账号
全部专业级工具免费开源，无 license key、无账号要求、无遥测（连构建期 Avalonia 遥测都主动关闭），对企业和个人一视同仁。

---

## 应用场景
### 企业 .NET 后端开发
热重载 + 数据库工具 + EF Core 迁移窗口 + 容器/Aspire 调试的组合，覆盖了典型的微服务开发工作流，可作为 Rider 的免费替代进行评估。

### 排查疑难 Bug
回退调试 + 快照点 + 异常卡片，专门对付「偶现异常」「状态被谁改了」这类传统断点调试难以定位的问题。

### AI 辅助开发的验证环节
把 Claude Code/Codex 等代理接入 MCP，让代理自己跑测试、看调试器输出、分析火焰图，实现 agent 自我验证的闭环。

### Avalonia/WPF 跨平台客户端
XAML 实时预览、绑定失败即 Problems 行提示可修、失败的无头测试附带窗口截图，是 Avalonia 生态目前工具支持最完整的开发环境之一。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| ⭐ Stars | 2,117 |
| 🍴 Forks | 148 |
| 📈 今日新增 | 388 stars today |
| 🐛 Open Issues | 194 |
| 创建时间 | 2026-10-11 |
| 语言 | C# |

---

## 📋 更新记录

### 更新 1 — 2026年12月18日（连续第二天在榜，第 2 次上榜）

**更新原因**：连续第二天登上 GitHub Trending（第 2 次上榜），Stars 从 1,764 增长至 2,117（+353，API 精确数据），Forks 从 129 增至 148（+19）。

**最新动态**：

- 修复评估/设计期构建读取「正在写入中文件」的问题：文件写入完成后会自动重新读取，保证分析结果基于最新内容
- 重构安全性增强：CSS 类名或 id 重命名现在全局同步修改，Find Usages 可列出全部引用位置
- IDE 状态记忆完善：手动移动的工具窗口在重启与主题切换后保持原位；CLAUDE.md 记录用户布局与操作偏好，AI 代理协作场景迭代活跃

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 1,764 | 2,117 | +353 |
| 总 Forks | 129 | 148 | +19 |

**核心变化概要**：

1. 总 Star 1,764 → 2,117（+353），连续第二天在榜，第 2 次上榜
2. 文件读写一致性修复与全局重命名重构提升日常开发可靠性
3. Open Issues 151 → 194，关注度上升伴随社区反馈增多

## 总结
Passenger 把回退调试、性能分析、热重载这些付费 IDE 的招牌能力做成了免费开源的跨平台 .NET IDE，并率先为 AI 编码代理开放了完整的 IDE 能力接口——创建仅两个多月即获 2,100+ stars（今日 +388），是「代理时代 IDE」方向最值得跟踪的新项目。

---

*数据来源：GitHub 仓库 (Zaneris/passenger)，2026 年 12 月访问*

*首次分析：见文件头部 | 最近更新：2026年12月18日*
