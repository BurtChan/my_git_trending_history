# Awesome DESIGN.md 项目分析

## 项目名称
**Awesome DESIGN.md** — 收集 73 个知名网站 DESIGN.md 设计系统文档的精选合集，复制到项目根目录即可让 AI 编码智能体生成风格一致的 UI
- **GitHub**: https://github.com/VoltAgent/awesome-design-md
- **许可证**: MIT

---

## 项目概述

Awesome DESIGN.md 是由 VoltAgent（AI Agent 工程平台）维护的一个开源合集项目，将 73 个知名品牌网站的设计系统提取为标准化的 DESIGN.md 文件。每个 DESIGN.md 遵循 Google Stitch 定义的格式规范，用纯文本描述网站的视觉语言——颜色体系、字体层级、组件样式、间距规则、阴影层级、响应式断点等——让任何 AI 编码智能体（Cursor、GitHub Copilot、Claude Code、Google Stitch 等）都能直接读取并据此生成风格一致的 UI 代码。

项目的核心价值在于**将设计系统从 Figma 等视觉工具中解放出来，变成 AI 可以直接消费的文本格式**。开发者只需将某个网站的 DESIGN.md 复制到项目根目录，告诉 AI 智能体"按照这个风格生成页面"，就能得到高质量、视觉一致的 UI 输出，大幅降低了从设计到实现的转化成本。

每个网站配套三个文件：
- **DESIGN.md** — 设计系统文档（AI 智能体读取）
- **preview.html** — 视觉目录（色彩样本、字体层级、按钮、卡片等）
- **preview-dark.html** — 暗色模式视觉目录

## 核心功能

| 功能模块 | 说明 |
|---------|------|
| **73 个品牌 DESIGN.md** | 涵盖 AI、开发工具、SaaS、金融科技、电商、媒体、汽车、复古网站等 9 大类 |
| **9 章节标准格式** | Visual Theme、Color Palette、Typography、Component Stylings、Layout、Depth、Do's and Don'ts、Responsive Behavior、Agent Prompt Guide |
| **HTML 预览文件** | 每个网站提供亮/暗两版预览 HTML，可视化展示设计令牌效果 |
| **一键使用** | 复制 DESIGN.md 到项目根目录，AI 智能体即可理解设计规范 |
| **自定义请求** | 用户可通过 getdesign.md/request 申请定制任意网站的 DESIGN.md（支持私有请求） |
| **社区贡献** | 开放 issue + PR 流程，持续扩充和修正设计文件质量 |

## 收录网站分类（73 个）

| 分类 | 数量 | 代表网站 |
|------|------|---------|
| AI & LLM 平台 | 12 | Claude、Cohere、ElevenLabs、Mistral、Ollama、xAI |
| 开发工具 & IDE | 7 | Cursor、Expo、Raycast、Vercel、Warp |
| 后端、数据库 & DevOps | 8 | ClickHouse、MongoDB、PostHog、Sentry、Supabase |
| 生产力 & SaaS | 7 | Cal.com、Intercom、Linear、Notion、Zapier |
| 设计 & 创意工具 | 6 | Airtable、Clay、Figma、Framer、Webflow |
| 金融科技 & 加密货币 | 7 | Binance、Coinbase、Stripe、Mastercard |
| 电商 & 零售 | 5 | Airbnb、Meta、Nike、Shopify |
| 媒体 & 消费科技 | 12 | Apple、IBM、NVIDIA、Pinterest、SpaceX、Tesla |
| 汽车行业 | 7 | BMW、Bugatti、Ferrari、Lamborghini、Renault |
| 复古怀旧网站 | 2 | Dell (1996)、Nintendo.com (2001) |

## 技术栈

| 组件 | 技术 |
|------|------|
| 设计文件格式 | DESIGN.md（Google Stitch 规范） |
| 预览文件 | HTML + CSS |
| 格式规范基础 | YAML Front Matter + Markdown |
| 许可证 | MIT |
| 维护团队 | VoltAgent |

## 项目亮点

1. **"设计即代码"理念的实践者**：将 73 个真实网站的设计系统提炼为纯文本文件，让 AI 智能体可以像读代码一样读设计规范。这意味着任何开发者，无论设计水平如何，都能借助 AI 生成专业级的 UI 界面。

2. **覆盖面极广的品牌样本库**：从苹果到法拉利，从 Stripe 到 SpaceX，横跨 AI、开发工具、金融、电商、汽车等多个行业，几乎涵盖了主流互联网产品的设计语言。开发者可以自由组合不同品牌的设计元素，快速原型化。

3. **配套亮/暗双版预览 HTML**：不只是冷冰冰的令牌列表，每个网站都有可视化的组件预览文件，开发者可以先看效果再决定是否采用，降低了选择成本。

4. **复古怀旧彩蛋**：特别收录了 Dell (1996) 和 Nintendo.com (2001) 两个经典旧版网站的设计系统，为怀旧风格和趣味项目提供了独特的灵感来源。

5. **与 Google DESIGN.md 规范深度绑定**：严格遵循 google-labs-code/design.md 定义的格式标准，确保生态兼容性，也为 Google Stitch 等原生 DESIGN.md 工具提供了丰富的开箱即用素材。

6. **超高社区热度**：103K Star 的数据表明，"AI + 设计系统"这一交叉领域正在爆发式增长，Vibe Coding（氛围编程）浪潮下 DESIGN.md 正在成为新的开发者基础设施。

## 应用场景

1. **Vibe Coding（氛围编程）**：开发者告诉 AI "帮我做一个像 Linear 那样的项目管理页面"，AI 读取 Linear 的 DESIGN.md 后生成风格一致的 UI，实现"说一句话做一个网站"。

2. **快速原型与 MVP 开发**：创业团队无需设计师介入，直接选用合适的 DESIGN.md 作为设计基础，AI 自动生成高质量界面，大幅缩短从 0 到 1 的产品构建周期。

3. **设计系统学习与参考**：前端开发者可以研究 73 个知名网站的设计令牌、色彩搭配、字体层级和组件规范，作为自身设计工作的参考素材库。

4. **多品牌设计一致性**：在管理多个品牌项目时，可以建立统一的 DESIGN.md 模板库，确保各项目的视觉语言符合各自品牌规范。

5. **AI 设计智能体训练素材**：为 AI 设计工具和编码智能体提供大量高质量的设计系统样本，助力模型理解真实世界的设计模式。

## 与 DESIGN.md（Google 原版）的关系

| 对比维度 | google-labs-code/design.md | VoltAgent/awesome-design-md |
|---------|---------------------------|---------------------------|
| 定位 | 格式规范 + CLI 工具链 | 设计系统样本合集 |
| 提供方 | Google Labs | VoltAgent |
| 核心产出 | 规范文档 + `@google/design.md` npm 包 | 73 个品牌的 DESIGN.md 文件 |
| 使用方式 | 定义标准，指导如何编写 DESIGN.md | 直接复制现成文件使用 |
| 关系 | 标准制定者 | 标准的应用者和推广者 |

二者是**标准与生态**的关系：Google 定义了 DESIGN.md 的格式规范（相当于"CSS 规范"），VoltAgent 则提供了大量现成的设计文件（相当于"Tailwind CSS 预设主题"）。开发者可以先用 awesome-design-md 中的现成文件快速启动，再根据 Google 的规范自定义修改。

## Star 数据

| 指标 | 数值 |
|------|------|
| 总 Star 数 | ⭐ 134,516 |
| 总 Fork 数 | 🍴 14,763 |
| 总 Commits | 📝 60 |
| 许可证 | MIT |

---

## 📋 更新记录

### 更新 1 — 2026 年 9 月 1 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单

**最新动态**：项目时隔一个多月再次登上 GitHub Trending 榜单。Star 数从 103,000 增长至 112,213（+9,213），Fork 数从 11,900 增长至 12,744（+844）。「让 AI 看懂设计」的需求在 Vibe Coding 浪潮中持续放大，DESIGN.md 作为 AI 编码智能体的设计系统输入格式正在成为开发者基础设施，VoltAgent 团队持续扩充品牌设计系统收录，项目稳居十万星级俱乐部并保持增长动能。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 103,000 | 112,213 | +9,213 |
| 总 Forks | 11,900 | 12,744 | +844 |

**核心变化概要**：
1. 累计突破 112K Star，Vibe Coding 设计系统需求持续爆发
2. Fork 数增至 12,744，AI 前端工作流采用面扩大
3. DESIGN.md 格式正在成为 AI 编码智能体的标准设计输入

> 更新依据：GitHub Trending 2026-09-01 数据，Star 数由 GitHub API 实时获取

### 更新 2 — 2026 年 9 月 2 日（再次登上 Trending）
**更新原因**：项目再次登上 GitHub Trending 榜单

**最新动态**：连续第二天登上 Trending，Star 数从 112,213 增长至 112,756（+543），Forks 增至 12,772。作为收录 73 个世界级品牌网站 DESIGN.md 设计系统的 awesome 列表，项目热度随 Vibe Coding 工作流普及持续攀升，今日单日新增 323 星。DESIGN.md 作为 AI 编码智能体设计输入的标准化格式地位进一步巩固，社区新增提交持续扩充收录范围。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 112,213 | 112,756 | +543 |
| 总 Forks | 12,744 | 12,772 | +28 |

**核心变化概要**：
1. Star 数增至 112,756，连续两日在榜累计增长超 543 星
2. Fork 数增至 12,772，AI 前端工作流采用面持续扩大
3. DESIGN.md 格式作为 AI 编码智能体标准设计输入的地位继续巩固

> 更新依据：GitHub Trending 2026-09-02 数据，Star 数由 GitHub API 实时获取

---

### 更新 3 — 2026 年 12 月 5 日（时隔 3 个月再次登上 Trending）

**更新原因**：项目再次登上 GitHub Trending（第 4 次上榜），API 精确数据总 Stars 从 112,756 增至 133,958（+21,202），Forks 从 12,772 增至 14,679（+1,907），Open Issues 303。

**最新动态**：收录规模大幅扩张：12 月 2 日一笔合并新增 50 份 DESIGN.md 文件（#482），第三方统计口径收录总数已突破 80 份、8 个月累计 Stars 超 13 万（12 月 2 日 131,150）。Google DESIGN.md 规范生态同步爆发：官方规范包月下载达 180 万次，社区 OpenDesignMD 目录已收录 1,186 份 DESIGN.md。项目继续以「复制一份 DESIGN.md + 告诉 Agent 按此风格生成页面」的最简工作流，巩固 AI 编码智能体设计输入的标准化格式地位。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 112,756 | 133,958 | +21,202 |
| 总 Forks | 12,772 | 14,679 | +1,907 |

**核心变化概要**：
1. 总 Stars 112,756 → 133,958（+21,202），突破 13 万
2. 12 月 2 日新增 50 份 DESIGN.md（#482），第三方口径收录已超 80 份
3. Forks 12,772 → 14,679（+1,907）；DESIGN.md 生态（官方规范 + OpenDesignMD）全面爆发


---

### 更新 4 — 2026 年 12 月 6 日（连续第二天在榜）

**更新原因**：连续第二天登上 Trending（第 5 次上榜），API 精确数据总 Stars 从 133,958 增至 134,516（+558），Forks 从 14,679 增至 14,763（+84）。

**最新动态**：
- 12 月 2 日新增 50 份 DESIGN.md（#482）后热度持续释放，第三方口径收录数量继续扩大；
- 仓库保持轻维护节奏（收录驱动型增长），README 无结构性改动；
- 增长主要由 Vibe Coding 生态自然扩散带动，DESIGN.md 生态（官方规范 + OpenDesignMD）持续发酵。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 133,958 | 134,516 | +558 |
| 总 Forks | 14,679 | 14,763 | +84 |

**核心变化概要**：
1. 总 Stars 133,958 → 134,516（+558），连续第二天在榜，向 135K 迈进；
2. Forks 14,679 → 14,763（+84），社区提交 DESIGN.md 的参与度保持高位；
3. 无新版本发布，本轮增长为 12 月 2 日批量新增 50 份 DESIGN.md 的长尾效应。


## 总结

Awesome DESIGN.md 是 Vibe Coding 浪潮下的标杆性项目，它站在 Google DESIGN.md 规范的肩膀上，将 73 个世界级品牌网站的设计系统提取为 AI 可直接消费的纯文本文件。134K+ Star 的超高热度证明了"让 AI 看懂设计"这一需求的爆发力。对于开发者而言，这个项目相当于一个免费的设计师团队——无论你想做哪种风格的界面，这里都有一个现成的设计系统可以直接"喂"给 AI 编码智能体。它是 AI 辅助前端开发生态中不可或缺的实用工具库。

---

*数据来源：GitHub 仓库 (VoltAgent/awesome-design-md)，2026 年 12 月访问*
*首次分析：2026 年 7 月 | 最近更新：2026 年 12 月 6 日*
