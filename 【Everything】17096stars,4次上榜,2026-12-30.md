# Everything 项目分析

## 项目名称
**Everything** — 重建并开源全世界软件的巨型 monorepo（Puter 生态）
- **GitHub**: [HeyPuter/everything](https://github.com/HeyPuter/everything)
- **许可证**: MIT

---

## 项目概述

Everything 项目（The Everything Project）是一个极具野心的开源计划：从零开始重建并开源"全世界的软件"。从 Office 到 Slack、从 Photoshop 到 AutoCAD，团队正在为所有主流商业专有软件打造免费、开源的替代品，并将所有应用集中在这一个 monorepo 中统一维护。该项目由 Puter 团队（HeyPuter）主导，是 Puter 开源云操作系统生态的自然延伸。

截至分析时，仓库已包含超过 50 个可直接使用的应用，涵盖办公（表格/文档/演示）、协作（会议/团队聊天/邮件/日历）、创意工具（图像/视频/矢量/音频/音乐/3D 工作室）、工程（CAD/参数化建模/电路设计）、生产力（任务/项目/wiki/时间追踪）、财务（记账/发票/股权管理）、商业（CRM/客服工单）以及开发者工具和游戏等九大类。每个应用都可以在线直接试用（*.puter.com 子域名），也可以本地克隆运行。

这种"一个仓库装下整个软件世界"的做法，本质上是把商业软件的"单一供应商依赖"转化为"开放生态的自由选择"。所有应用基于统一的 Web 技术栈构建，相互之间可以组合复用，且天然适合与 AI Agent 结合——这正是它登上 Trending 并在短时间内获得上万 Star 的核心原因。

---

## 核心功能

| 类别 | 代表应用 | 替代的商业软件 |
|------|----------|----------------|
| 办公 | Spreadsheet / Documents / Presentation | Excel、Google Sheets、Word、PowerPoint |
| 协作 | Meetings / Teamchat / Email / Calendar | Zoom、Slack、Gmail、Outlook Calendar |
| 创意 | Photo Studio / Video Studio / Vector Studio / Audio Studio | Photoshop、Premiere Pro、Illustrator、Audition |
| 工程 | CAD / Parametric / Circuits / Building Design | AutoCAD、SolidWorks、Altium Designer、Revit |
| 生产力 | Tasks / Projects / Wiki / Time Tracking | Todoist、Trello、Notion、Toggl |
| 财务 | Accounting / Invoicing / Cap Table | QuickBooks、FreshBooks、Carta |
| 商业 | CRM / Help Desk | Salesforce、Zendesk |
| 开发者 | API Client | Postman、Insomnia |
| 游戏 | Chess / Sudoku / Solitaire 等 | 各类休闲游戏 |

**统一入口与在线试用**：每个应用都有独立的在线地址（如 spreadsheet.puter.com、ps.puter.com），点开即用，无需注册流程即可体验大部分功能。

**本地开发简单**：要求 Node.js 22.12+，`git clone` 后进入对应 `src/[app-name]` 目录，`npm install && npm run dev` 即可启动单个应用，各应用相互独立、按需取用。

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 运行时 | Node.js 22.12+ |
| 前端 | JavaScript / Web 技术栈（各应用独立子目录） |
| 架构 | Monorepo（src/ 下每应用一个独立模块） |
| 部署 | 静态 Web 应用 + Puter 云平台托管 |
| 许可证 | MIT（仓库整体，第三方库各自遵守其许可证） |

---

## 项目亮点

### 一仓库 = 一个开源软件生态
不是做一个"开源 Office"，而是同时做 Office、Zoom、Photoshop、AutoCAD 等几十个品类。monorepo 形式让代码、设计语言和组件在应用间复用，边际成本递减——做完表格组件后，文档、演示应用可以直接继承。

### 与 Puter 云操作系统深度协同
所有应用都挂在 puter.com 域名下运行，背后是 Puter 的开源云平台（此前已独立登上 Trending）。文件存储、账号体系、部署均为一体化方案，形成了"开源版 Google Workspace + Adobe 套件"的完整闭环。

### 天然的 AI Agent 应用层
Web 应用 + 标准化 UI 的组合非常适合 AI Agent 操控（computer use / browser use 类技术栈）。把专有软件替换为开源 Web 版，等于给 Agent 提供了无需授权、可自由编排的软件运行环境——这一想象空间是其社区热度的关键放大器。

### 工程进度惊人
仓库创建于 2026 年 10 月中旬，仅两个多月即积累 50+ 应用和 1.2 万 Star，单个应用的完成度参差但主干应用（表格/文档/演示/图库）已达日常可用水平。

---

## 应用场景

### 个人与小微企业的零成本办公套件
对预算敏感的用户和团队，可以直接用其表格、文档、演示、邮件、日历组合替代昂贵的 Microsoft 365 / Google Workspace 订阅。

### 教育与培训环境
开源、免费、可本地部署，适合学校机房和编程教学：既是现成的办公工具，也是学习 Web 全栈开发的优质源码库——每个应用都是一个完整可读的项目范例。

### AI Agent 的软件执行层
为 computer-use Agent 提供开放、可自托管的软件环境：Agent 可以在 Everything 的应用上完成表格计算、文档编辑、看板管理等操作，避免与专有软件的许可和反自动化机制冲突。

### 二次开发与垂直定制
企业可以 fork 单个应用（如 CRM、工单系统）做私有化改造，monorepo 的模块化结构让"只取所需"变得可行。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ 总 Star 数 | **17,096** |
| 🍴 总 Fork 数 | **1,660** |
| 📈 今日新增 Star | **+741（12 月 30 日）** |
| 📅 创建时间 | 2026 年 10 月 13 日 |
| 📄 开源协议 | MIT |
| 🏷️ 主要标签 | open-source, office, productivity, web-app, puter |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 28 日（再次登上 Trending，第 2 次上榜）

再次登上 GitHub Trending（连续第二天在榜），总 Star 数 12,928 → 13,627（+699，API 口径）。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 12,928 | 13,627 | +699 |
| 总 Forks | 1,378 | 1,431 | +53 |

**核心变化概要**：

1. 连续第二天登上 Trending，「重建全世界软件」monorepo 热度持续发酵，Star 突破 1.36 万
2. 近期主线在 Documents 组件：Hanword（韩文 Word）导入保真度系列修复——表格单元格内环绕图片、页面对齐对象的偏移定位均可编辑
3. 社区国际化推进：README 新增日语翻译并接入语言切换器

---

### 更新 2 — 2026 年 12 月 29 日（连续第二天在榜，第 3 次上榜）

**更新原因**：连续第二天登上 GitHub Trending，总 Star 数 13,627 → 16,355（+2,728，API 口径），Forks 1,431 → 1,624（+193）。

**最新动态**：
- 单日新增 2,728 stars，较昨日（+699）显著加速，是榜单当日增量最高的项目之一（页面快照 +2,380）
- Documents（文字处理）持续攻坚 Hanword（.hwp）导入保真度：表格单元格内环绕图片、页内/页外对齐对象的编辑支持与可编辑副本修复（#261）
- README 新增日语翻译，社区国际化继续扩展

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 13,627 | 16,355 | +2,728 |
| 总 Forks | 1,431 | 1,624 | +193 |

**核心变化概要**：

1. Stars 13,627 → 16,355（+2,728），单日增速较昨日翻近四倍
2. Hanword 导入保真度多项修复（#261）
3. Forks 1,431 → 1,624（+193）




---

### 更新 3 — 2026 年 12 月 30 日（连续第三天在榜，第 4 次上榜）

**更新原因**：连续第三天登上 GitHub Trending，总 Star 数 16,355 → 17,096（+741，API 口径），Forks 1,624 → 1,660（+36）。

**最新动态**：昨日 +2,728 的爆发式增长后，今日增速回落至 +741，属高位自然回落而非退热。项目近两周代码更新集中在办公文档兼容性上：12 月 6 日合并了一批 Hanword（韩文 Word）文档导入修复（#261 系列：表格单元格图片换行、页内外对象按偏移定位、对齐对象编辑等），12 月 18 日新增日语 README 翻译。monorepo 内应用矩阵本身保持稳定，热度主要由「一个仓库重建全世界软件」的社区传播持续驱动。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 16,355 | 17,096 | +741 |
| 总 Forks | 1,624 | 1,660 | +36 |

**核心变化概要**：
1. Stars 16,355 → 17,096（+741），增速较昨日 +2,728 明显回落，仍稳居 Trending
2. 连续第三天在榜、第 4 次上榜，累计 Star 突破 1.7 万
3. Forks 1,624 → 1,660（+36）；近期更新以 Hanword 文档导入修复（#261）与日语 README 翻译为主


## 总结

Everything 是 Puter 团队发起的"重建全世界软件"开源计划，用一个 monorepo 承载 50+ 个替代 Office/Adobe/AutoCAD 等商业软件的 Web 应用，三个月即获 1.7 万 Star——它既是零成本办公套件，也是 AI Agent 时代最受关注的开放软件执行层候选。

---

*数据来源：GitHub 仓库 (HeyPuter/everything)，2026 年 12 月访问*

*首次分析：2026 年 12 月 27 日 | 最近更新：2026 年 12 月 30 日*
