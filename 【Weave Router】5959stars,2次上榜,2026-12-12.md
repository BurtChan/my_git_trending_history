# Weave Router 项目分析

## 项目名称
**Weave Router** — 按 API 请求自动选择最优模型的智能代理路由器
- **GitHub**: [weave-os/router](https://github.com/weave-os/router)
- **许可证**: Apache-2.0

---

## 项目概述
Weave Router 是一个「按请求选模型」的 AI API 代理：它兼容 Anthropic、OpenAI、Gemini 三大 API 协议，因此 Claude Code、Codex CLI、Copilot、OpenCode 等编程工具或你自己的应用无需改动代码，把端点指向 Weave 即可。路由决策由 HMM（隐马尔可夫）分类器策略完成——根据每个请求的特征从已启用的模型池中动态选择最合适的一个，同时完整支持流式输出、工具调用与视觉输入。

部署方式灵活：可以用官方托管路由（Weave Max 订阅，每月 10 美元畅用开源模型，首月免费），也可以 `npx @weave-os/router` 一条命令自托管并填入自己的 Provider Key。安装器会自动改写所选工具的配置——比如为 Claude Code 配置代理、把 Weave Router 加进 Copilot 的模型选择器（`copilot --model weave/auto`），并支持 `on/off/--uninstall` 一键切换回原有 Provider。

在「模型太多、选型困难」的当下，Weave Router 把模型选择从人工决策变成了基础设施层的自动化问题，单日 +65 Star 登上 Trending，反映了开发者对「一个订阅/一个端点用所有模型」的强烈需求。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| 智能模型路由 | HMM 分类器策略按每个 API 请求的特征自动从启用模型池中选型 |
| 多协议兼容 | 同时兼容 Anthropic / OpenAI / Gemini API，编程工具零改动接入 |
| 一键工具接入 | `npx @weave-os/router --claude/--codex/--copilot/--opencode/--pi` 自动配置对应工具 |
| 可逆切换 | `on/off/--uninstall --codex` 随时切回原 Provider 或彻底移除配置 |
| 完整能力支持 | 流式输出、工具调用（tool calls）、视觉（vision）全支持 |
| 双部署模式 | 官方托管路由（Weave Max，$10/月）或自托管（自带 Provider Key） |
| FreeHand 模式 | 通过 WEAVE_ROUTER_API_KEY 路由密钥自带 harness 接入 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 核心语言 | Go |
| 路由策略 | HMM（隐马尔可夫模型）分类器 |
| 分发 | npm 包 @weave-os/router（npx 安装器） |
| 运行环境 | Node 18+ |
| 托管服务 | router.weaveos.com 管理部署 + Weave dashboard 密钥管理 |

---

## 项目亮点
### 把模型选型变成基础设施
与其纠结「这个任务该用哪个模型」，不如让路由器按请求特征自动决定。HMM 分类器策略基于历史请求模式做概率推断，对简单任务路由到轻量模型、复杂任务路由到旗舰模型，在成本与质量间自动寻找平衡点。

### 零侵入的工具集成体验
一条 npx 命令即可让 Claude Code/Codex/Copilot 走上 Weave 路由，且切换完全可逆（off/uninstall 随时还原）；对 Copilot 直接注入 `weave/auto` 模型选项，对其他工具改写 API 端点——集成深度远超一般的环境变量方案。

### $10/月的开源模型订阅模式
Weave Max 把「按 token 付费」换成固定月费的托管路由（首月免费），配合 HMM 路由最大化开源模型性价比，对重度 CLI 编程工具用户是显著的成本优化；同时保留自托管选项，不锁定。

---

## 应用场景
### 多工具 AI 编程工作流
同时使用 Claude Code、Codex、Copilot 的开发者把所有工具统一指向 Weave Router，一个端点、一份密钥管理所有模型访问，任务路由交给分类器。

### 成本敏感的团队用量优化
团队订阅 Weave Max 或自托管路由，让简单代码补全走小模型、重构/审查走旗舰模型，在保证质量的前提下压缩 token 开支。

### 模型评测与灰度切换
新模型发布后无需逐个改配置，把新模型加入启用池即可按请求灰度接收流量，用真实工作负载对比新旧模型表现。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 5,959 |
| 总 Forks | 303 |
| 今日新增 | +93 stars |
| Open Issues | 521 |
| 许可证 | Apache-2.0 |


## 📋 更新记录

### 更新 1 — 2026 年 12 月 12 日（连续第二日在榜）

- **更新原因**: 首次更新记录：连续第二日登上 GitHub Trending，Star 5,839 → 5,959（+120），今日 +93

**最新动态**：12 月 11 日合入多项修复与优化：仪表盘修复无效时间戳下的下钻视图可见性；翻译模块将请求体扫描优化为每次 override 处理只扫一次；代理侧修正 assistant 工具调用计数以完善压缩追踪；HMM 路由修复 fallback 继承策略带宽未清理的问题；CI 侧锁定 npm 安装并按 SHA-256 校验工具下载。Open Issues 528 → 521，问题消化速度略快于新增。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 5,839 | 5,959 | +120 |
| 总 Forks | 296 | 303 | +7 |
| 今日新增 | +65 stars | +93 stars | — |
| Open Issues | 528 | 521 | -7 |

**核心变化概要**：
- Star 5,839 → 5,959（+120），连续第二日在榜，接近 6 千 Star 量级
- 12 月 11 日密集修复：仪表盘、翻译性能、压缩追踪、HMM 路由策略带宽
- CI 供应链加固（npm 锁定 + SHA-256 校验），工程质量管控在收紧

---

## 总结
Weave Router 用 HMM 分类器把「每个请求该用哪个模型」变成自动化的基础设施决策，三大 API 协议兼容与一键可逆的工具集成让它成为 AI 编程工具用户的模型聚合层优选。

---

*数据来源：GitHub 仓库 (weave-os/router)，2026 年 12 月访问*
