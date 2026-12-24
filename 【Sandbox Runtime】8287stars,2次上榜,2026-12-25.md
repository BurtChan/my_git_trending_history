# Sandbox Runtime 项目分析

## 项目名称
**Sandbox Runtime (srt)** — Anthropic 出品的无容器 OS 级进程沙箱（为 AI Agent 而生）
- **GitHub**: [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)
- **许可证**: Apache-2.0

---

## 项目概述
Sandbox Runtime 是 Anthropic 为 Claude Code 开发的轻量沙箱工具，用于在操作系统层面对任意进程强制执行文件系统与网络限制，无需容器。它以 Beta 研究预览形式开源，目标是让整个生态都能构建「默认安全」的 Agent 系统。

核心哲学是 secure-by-default：进程默认以最小权限启动，只显式打开需要的口子。作为 CLI 和库双形态提供，可沙箱化 Agent 行为、本地 MCP 服务器、bash 命令与任意进程。上榜当日 8,000+ Stars（今日 +205），Agent 安全基础设施正成为刚需赛道。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| 网络限制 | 按域名/主机控制 HTTP/HTTPS 及其他协议的出站访问（允许/拒绝列表） |
| 文件系统限制 | 精细控制读/写路径：读默认放开可收窄，写默认全禁需显式允许 |
| Unix socket 限制 | 控制对本地 IPC socket 的访问 |
| 违规监控 | macOS 上接入系统沙箱违规日志，实时告警 |
| MCP 服务器沙箱化 | 一行配置把任意 MCP 服务器套进 srt，限制其文件/网络能力 |
| 跨平台 | macOS sandbox-exec（Seatbelt profile）、Linux bubblewrap + 网络命名空间、Windows 专用账户 + WFP 出站围栏 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| macOS 隔离 | sandbox-exec + 动态生成 Seatbelt profiles |
| Linux 隔离 | bubblewrap 容器化 + network namespace |
| Windows 隔离 | 专用 srt-sandbox 本地账户 + Windows Filtering Platform（WFP）出站围栏 + 写限 token |
| 网络过滤 | 代理层域名允许/拒绝列表 |
| 分发 | npm 全局安装（@anthropic-ai/sandbox-runtime） |

---

## 项目亮点
### 双重隔离模型
文件隔离和网络隔离缺一不可：没有文件隔离，被攻陷的进程可以外传 SSH 私钥；没有网络隔离，进程可以穿透沙箱获取不受限的网络。srt 把两者作为整体设计，而非可选附加。

### 无容器的毫秒级开销
针对 Agent 高频执行短命令的场景，绕开 Docker/VM 的启动延迟与资源开销，直接复用 OS 原生沙箱原语——这正是容器方案在 Agent 场景的最大痛点。

### 写默认全禁、读默认放开的非对称策略
写访问采用 allow-only 模式（空允许列表 = 零写权限），读访问采用 deny-then-allow（先禁大区域再放行具体路径），denyRead 更具体条目始终生效——策略语义清晰且可预测。

---

## 应用场景
### AI Agent 安全运行
让 Claude Code 等 Agent 在沙箱内执行任意命令，文件误删、私钥外传、恶意出站请求均被 OS 层兜底。

### MCP 服务器权限收敛
第三方 MCP 服务器能力不可信时，用 srt 包裹后仅授予工作区写权限、禁止访问敏感目录与未授权域名。

### CI 与本地脚本隔离
对来路不明的构建脚本、安装脚本做网络与文件限制，替代重量级容器方案。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 8,287 |
| 总 Forks | 748 |
| 今日新增 Stars | 205 |
| Open Issues | 424 |
| 语言 | TypeScript |
| 创建时间 | 2025-10-20 |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 25 日（再次登上 Trending，第 2 次上榜）

- 时隔一天再次登上 Trending（第 2 次上榜）：v0.0.84（12 月 18 日）新增 networkOnly macOS 限制档位与网络请求默认 allow/deny 规则
- 12 月 23 日 srt-proxy 连续落地 --parent-proxy（上游代理链）与 --basic-credential-class（HTTP Basic 凭证分级），代理场景管控颗粒度持续细化
- Agent 安全基础设施需求走强：Stars 8,082 → 8,287（+205），Open Issues 稳定在 424

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 8,082 | 8,287 | +205 |
| 总 Forks | 734 | 748 | +14 |
| Open Issues | 423 | 424 | +1 |

---

## 总结
Anthropic 把 Claude Code 的 Agent 沙箱能力以研究预览形式开源：用 OS 原语替代容器实现毫秒级隔离，双隔离模型与默认全禁写的策略设计，为「Agent 默认安全」提供了生态级基础设施候选。

---

*数据来源：GitHub 仓库 (anthropics/sandbox-runtime)，2026 年 12 月访问*
*首次分析：2026 年 12 月 24 日 | 最近更新：2026 年 12 月 25 日*
