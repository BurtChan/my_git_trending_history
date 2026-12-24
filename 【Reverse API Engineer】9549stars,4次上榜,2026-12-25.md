# Reverse API Engineer 项目分析

## 项目名称
**Reverse API Engineer (RAE)** — 把任意网站反向工程成带类型的 API 客户端：浏览一次，得到可直接使用的代码
- **GitHub**: [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **许可证**: MIT
- **语言**: Python | **创建**: 2025-12-23 | **PyPI**: reverse-api-engineer

---

## 项目概述
前端工程师对接一个没有公开 API 的网站时，标准流程是打开 DevTools、逐个复制 cURL、再手工拼装客户端——RAE 把这条流水线完全自动化了。它的工作机制分四步：给出网站与目标（如「抓取所有 Apple 职位」）→ 浏览器访问站点（你手动开或让 AI Agent 开）→ 网络流量被捕获为 HAR 文件 → 配置的 LLM 阅读流量，直接产出可运行的 API 客户端代码。

生成目标覆盖 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 十种语言，且产出的客户端是「带类型的」（typed），不是松散的请求脚本。RAE Desktop 版本演示了把 Airbnb 搜索页变成返回 18 条纽约房源（含价格与评分）的 Python 客户端，全程无需人工介入。

项目深谙当前 AI 编码工作流的分发之道：一条 `npx skills add kalil0321/reverse-api-engineer` 即可让 Claude Code、Codex、Cursor、OpenCode 学会驱动 RAE CLI，Agent 自主完成「网站→客户端」的闭环。今日 +341 stars、累计 6.9K，是这个「AI + 爬虫工程」交叉细分里上升最快的工具。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| HAR 流量捕获 | 浏览器访问期间的完整网络流量存为 HAR |
| LLM 生成客户端 | 模型读取 HAR 后生成 10 种语言的带类型客户端 |
| Agent 模式（默认） | 经 Playwright/CDP 的 browser MCP 或 agent-browser CLI 捕获，无需额外 Python 依赖 |
| 手动模式 | 本地 Playwright 驱动浏览器（`[manual]` extra），人来操作 |
| 编码 Agent 集成 | 官方 skill 可装进 Claude Code / Codex / Cursor / OpenCode |
| RAE Desktop | 桌面版：搜索页一键变客户端并直接运行验证 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 核心 | Python 3.11+（uv tool / pip 安装） |
| 浏览器驱动 | Node.js browser MCP（Playwright / Chrome DevTools）或 Playwright |
| 代码生成 | 可配置 LLM 阅读 HAR 生成 typed client |
| 分发 | PyPI + npm skills 生态（npx skills add） |

---

## 项目亮点
### 1. 「网站即 API」的范式转换
不逆向私有协议、不伪造请求头，而是从站点真实使用的端点出发生成客户端——所得代码与站点行为天然一致，维护成本低。

### 2. 语言覆盖罕见地宽
十种目标语言在同类工具中几乎绝无仅有，后端老系统（Java/C#/PHP）团队同样受益。

### 3. 为 Agent 时代而设计
skill 分发 + Agent 模式让它成为「AI 编码代理的工具箱成员」，而非孤立 CLI——这正是 2026 年工具类项目起量的标准路径。

---

## 应用场景
### 1. 无公开 API 的数据集成
内部系统、招聘页、电商搜索页等快速变成可编程接口。
### 2. 竞品/市场数据采集
合法范围内的公开页面数据结构化抓取，替代脆弱的自写爬虫。
### 3. 联调前的 Mock 数据管道
下游团队在上游 API 就绪前，用对方网站行为生成真实感数据客户端。
### 4. Agent 自主研究任务
让编码 Agent 自行「上网取数」，RAE 提供客户端生成能力。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 9,549 |
| 总 Forks | 903 |
| 今日新增 | +1,069 |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 23 日

**更新原因**：项目次日继续登上 GitHub Trending（第 2 次上榜），总 Stars 从 6,891 增至 7,474（+583，API 口径），Forks 从 725 增至 762（+37）。

**最新动态**：

- v0.18.0（12 月 21 日）上线 OpenCode 2 兼容（实测 2.6.6）、更快运行速度与失败原因透明化。
- 12 月 22 日新增本地模型隔离的 engineer 运行（#253），并修复错误 JSON 类型配置回退默认值（#230）。
- 同日修复不完整共享 venv 的重建（#238）与 MCP 非 object JSON-RPC 参数容错（#239），运行稳定性明显增强。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 6,891 | 7,474 | +583 |
| 总 Forks | 725 | 762 | +37 |

**核心变化概要**：

- Star 6,891 → 7,474（+583），上榜次日增势延续
- OpenCode 2 生态兼容是本轮最大卖点
- 四项修复聚焦配置容错与运行环境稳定性


### 更新 2 — 2026 年 12 月 24 日（连续第二天在榜，第 3 次上榜）

**更新原因**：项目连续第二天登上 GitHub Trending（第 3 次上榜），总 Stars 从 7,474 增至 8,480（+1,006，API 口径），Forks 从 762 增至 844（+82）。

**最新动态**：

- v0.19.0（12 月 23 日）发布：新增隔离运行（isolated runs）、通过 agy 或 Gemini API key 接入 Antigravity，并可为每个站点生成专属 CLI 与 MCP server。
- 12 月 23 日新增 Antigravity SDK 后端支持 Gemini API 密钥（#259），agent 运行集成 rae 浏览器服务（#270）。
- 同日升级 HTML 解析依赖链（parse5 8.1.1 → hast-util-from-html 2.1.0，#272）。v0.18.0 之后两日内连续发布两个功能版本，迭代节奏明显加快。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 7,474 | 8,480 | +1,006 |
| 总 Forks | 762 | 844 | +82 |

**核心变化概要**：

- Star 7,474 → 8,480（+1,006），连续第二天在榜且单日增量破千
- v0.19.0 把「隔离运行 + 每站点 CLI/MCP server」做成了开箱能力
- Antigravity/Gemini 双后端接入进一步扩大编码智能体生态覆盖

### 更新 3 — 2026 年 12 月 25 日（连续第 3 天在榜，第 4 次上榜）

**更新原因**：项目连续第 3 天登上 GitHub Trending（第 4 次上榜），总 Stars 从 8,480 增至 9,549（+1,069，API 口径），Forks 从 844 增至 903（+59）。

**最新动态**：

- v0.19.0（12 月 23 日）落地隔离运行：isolated 模式下捕获先还原为结构，凭证与个人值全部替换后再交给 agent，敏感站点的逆向工程可以本机安全进行。
- 新增 `--sandbox`：agent 的命令与文件被沙箱持有（#285）；HAR queryString 中的凭证扫描修复（#275），安全边界继续收紧。
- 工程重构：模块按包分组、单文件不超 500 行（#282/#283），为多后端（Antigravity 经 `agy`、Gemini、OpenCode 2）扩张铺路。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 8,480 | 9,549 | +1,069 |
| 总 Forks | 844 | 903 | +59 |

**核心变化概要**：

- Star 8,480 → 9,549（+1,069），连续第 3 天在榜且单日增量维持四位数
- v0.19.0 隔离运行 + --sandbox 沙箱，敏感捕获安全模型成型
- 模块打包重构 + HAR 凭证扫描修复，工程与安全双线并进

---

## 总结
RAE 用「HAR 捕获 + LLM 生成」把最烦人的网站对接工作压缩成一句话指令，十语言 typed client 输出加上编码 Agent skill 生态的原生集成，使它成为 AI 时代数据采集与集成工具的标杆样本。

---

*数据来源：GitHub 仓库 (kalil0321/reverse-api-engineer)，2026 年 12 月访问*
*首次分析：见文件头部 | 最近更新：2026 年 12 月 25 日*
