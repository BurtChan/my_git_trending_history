# Flectar Mail 项目分析

## 项目名称
**Flectar Mail** — Rust 原生邮件客户端：为速度而生，空闲内存仅约 20 MB
- **GitHub**: [flectar/mail](https://github.com/flectar/mail)
- **许可证**: AGPL-3.0

---

## 项目概述
Flectar Mail 是一款从零开始用 Rust 构建的轻量级原生邮件客户端，整合邮件、日历与联系人。它的核心目标是解决现代邮件客户端的通病：Electron/WebView 套壳带来的臃肿与迟缓。实测数据非常激进——空闲时私有内存仅 19.6–19.8 MiB（含代码与库的 PSS 约 102 MiB），同一邮箱下约为 Thunderbird 私有内存的十二分之一，启动即开、全程离线可用。

技术架构上最有胆量的一点：Flectar Mail **不用任何浏览器引擎渲染邮件 HTML**，而是采用 Dioxus 团队的 Blitz（Rust 原生 HTML/CSS 渲染器），UI 基于 Slint 原生 UI 工具包。这既带来了内存优势，也构成安全架构优势——邮件永不进入 WebView，Rust 管线渲染 HTML/CSS 时不执行邮件脚本，消除了嵌入式浏览器攻击面。官方坦承 HTML 渲染是当前最实验性的部分，复杂邮件可能仍有布局问题。

项目已进入 beta 阶段（0.1.0-beta.1，含自 alpha 7 以来的 2,173 个提交），新增端到端加密的多设备同步、浏览器式标签页、规则与可选 AI 能力，并修复了多个安全漏洞。跨平台覆盖 Windows、macOS、Linux、Android、iOS（侧载），甚至有 OpenHarmony 社区移植版。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| 极致内存效率 | 空闲私有内存约 20 MB，较 Thunderbird/Evolution/Mailspring 低 540%–1490% |
| 多协议账户支持 | Gmail、Outlook/M365 OAuth + IMAP、POP3、SMTP、JMAP、CalDAV、CardDAV |
| Rust 原生 HTML 渲染 | Blitz 渲染器（CPU/GPU），邮件永不进 WebView，不执行邮件脚本 |
| 邮件 + 日历 + 联系人一体化 | 会话线程、标签页、配置文件分组与账户配色 |
| Flectar Mail Sync | 端到端加密的多设备同步，QR 码添加设备 |
| 隐私默认 | 远程图片默认阻断（防跟踪像素）、OpenPGP/MIME 签名加密 |
| 规则与自动化 | 服务器端规则（Gmail/Outlook）、自动回复、可选自托管 AI（摘要/建议回复） |
| 本地 MCP 服务器 | AI Agent 可按授权访问邮件，AI 时代的新接口 |
| 全平台覆盖 | Windows/macOS/Linux x64+arm64、Android 8+、iOS 17+（侧载）、OpenHarmony 社区移植 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 语言 | Rust |
| UI 工具包 | Slint（原生 UI） |
| HTML/CSS 渲染 | Blitz（Dioxus 团队，Rust 原生，无 WebView） |
| 协议 | IMAP/POP3/SMTP/JMAP/CalDAV/CardDAV/WebDAV |
| 加密 | OpenPGP（GnuPG）、端到端加密 Sync |
| 许可证 | AGPLv3 |

---

## 项目亮点
### 十二分之一的内存占用
官方基准（Linux、单 IMAP 账户 860 封邮件、打开 HTML 通讯 60 秒后测量）：Flectar Mail 空闲私有内存 19.8 MiB，Thunderbird 248 MiB（+1149%）、Mailspring 315 MiB（+1490%）、Aerion 437 MiB（+2081%）。Windows 上 7 账户 6.9 万封未读仅 37.8 MiB。这不是小优化，是数量级差距。

### 无浏览器的安全架构
邮件客户端最大的攻击面是 WebView 渲染不可信 HTML。Flectar Mail 用 Rust 管线替代浏览器引擎，从架构上消除脚本执行；beta 1 还修复了本地文件读取、附件路径逃逸等高危漏洞，安全响应迅速。

### 无所不包的平台覆盖
从桌面三平台到 Android/iOS 再到 OpenHarmony 社区移植，同类开源邮件客户端中覆盖面罕见。RPM 签名仓库、SHA256 校验、构建溯源齐备，工程规范程度高。

### 诚实的工程叙事
README 明确标注实验性部分（HTML 渲染兼容性）、Gmail OAuth 需 CASA 年度安全评估而依赖赞助的限制、各平台签名状态——对社区项目的能力边界极度坦诚，信任度高。

---

## 应用场景
### 低配设备与老机器复用
内存敏感场景（老旧笔记本、轻量 Linux 桌面、树莓派级设备）的日常邮件处理，替代臃肿的 Thunderbird/浏览器标签页方案。

### 隐私敏感用户
默认阻断远程图片与跟踪像素、OpenPGP 加密、本地优先存储、可选自托管 AI——为不想让邮件数据经过第三方云的用户提供完整闭环。

### 多协议多账户聚合
同时管理 Gmail、企业 M365、自有域名 IMAP 邮箱的用户，用配置文件分组、账户配色、统一收件箱整理混乱的多账户生活。

### AI Agent 邮件自动化
内置本地 MCP 服务器，AI Agent 可按授权粒度读写邮件，适合构建「邮件摘要、智能归档、起草回复」等个人自动化流。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 2,566 |
| 总 Forks | 188 |
| 今日新增 | 268 stars |
| 主要语言 | Rust |
| 许可证 | AGPL-3.0 |
| 创建时间 | 2026-09-03 |

---

## 总结
Flectar Mail 用 Rust 把邮件客户端的内存占用压缩到同类产品的十二分之一，以「无 WebView 的 Blitz 渲染 + 全平台 + 端到端加密同步」重新定义了原生邮件客户端的安全与效率基线，是 2026 年桌面软件「去 Electron 化」浪潮中最彻底的实践之一。

---

*数据来源：GitHub 仓库 (flectar/mail)，2026 年 12 月 7 日访问*
