# Future AGI 项目分析

## 项目名称
**Future AGI** — 自我改进 AI Agent 的开源基础设施（Trace · Evals · Simulation · Gateway）
- **GitHub**: [future-agi/future-agi](https://github.com/future-agi/future-agi)
- **许可证**: Apache-2.0
- **主要语言**: Python
- **创建时间**: 2026-04-23
- **官网**: https://futureagi.com

---

## 项目概述

Future AGI 是一个开源、可自托管的 AI Agent 全生命周期平台，定位是「自我改进 Agent 的基础设施」。它的核心主张直指当前 Agent 工程的最大痛点：换一个更好的模型确实能让每个 Agent 变强，但模型本身不知道上周哪些回答是错的、无法在用户看到之前验证修复、也无法判断修复是否破坏了其他场景。Future AGI 把这三件事做成了一个围绕 Agent 运转的自动化闭环。

闭环分五步：**Trace** 记录 Agent 每次运行的每一步（基于 OpenTelemetry，内置 50+ 框架的现成插桩）；**Evaluate** 用 130+ 内置评测器与「Agent as a judge」对每次运行打分并给出通过/失败原因；**Simulate** 在围绕 Agent 构建的测试世界里，让带人设的模拟用户以文本或语音回放真实失败场景；**Improve** 由 Epoch 引擎从失败运行出发搜索修复方案（可改指令、工具、配置或代码），并在从未见过的用例上证明修复有效且不破坏已通过的用例；**Protect** 则通过 Go 编写的 OpenAI 兼容网关为线上流量提供路由、回退、护栏与预算管控。

项目 2026 年 4 月才创建，八个月内 Star 突破 6,000 并登上 GitHub Trending（今日 +1,180），是 Agent 可观测性/评测赛道增长最快的新秀之一。开源版可 Docker 自托管（约 800 MB 镜像，2 vCPU/4GB 即可跑），同时提供云版本与 Python/TypeScript/Java/Go/C# 多语言 SDK。

---

## 核心功能

| 模块 | 功能 |
|------|------|
| Trace 可观测 | 每次运行的 LLM 调用、工具调用、Agent 步骤全记录（输入/输出/token/成本/延迟），会话与用户维度聚合，实时评测、告警、Error Feed 自动归因 |
| Evaluate 评测 | Agent as a judge（读完整 trace 树、可查证事实）/ LLM judge / 代码沙箱三类判定器，130+ 内置评测项，复合评测加权打分，可在 CI 中对每个 PR 运行 |
| Simulate 仿真 | 读取 Agent 代码自动搭建测试世界（模拟邮箱/Slack/日历、Postgres/Redis/MongoDB 等数据库、MCP 工具），带人设的模拟用户执行最多 1000 个场景，逐目标判定 |
| Improve 改进 | Epoch 从失败运行自动搜索修复并给出 diff，修复在留出用例上验证后由人工批准上线；另有 GEPA/ProTeGi/PromptWizard 等提示词优化算法 |
| Gateway 网关 | Go 编写的 OpenAI 兼容端点：多模型路由/回退/熔断、PII 与提示注入护栏、精确+语义缓存、按团队密钥与预算管控、影子实验、MCP/A2A 流量代理 |
| Build 构建层 | 提示词版本管理、Agent Playground 画布、知识库、Falcon AI 仪表盘内对话式运维 Agent、团队工作区与审计日志 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 平台核心 | Python（自托管 Docker Compose，约 800 MB 镜像） |
| 网关 | Go（Agent Command Center，OpenAI 兼容 API） |
| 追踪协议 | OpenTelemetry（fi-instrumentation-otel + traceAI 系列插桩包） |
| SDK | Python / TypeScript / Java / Go / C# |
| 评测模型 | 自研 Jev（TypeSafe 判定模型）、Turing 模型，或接入自有 OpenAI/Bedrock/Vertex key |
| 许可证 | Apache-2.0（部分高级功能需 Cloud 或企业授权） |

---

## 项目亮点

### 「评测→仿真→改进→防护」完整闭环，而非单点工具

多数同类产品止步于 tracing 或 evals，Future AGI 把「发现问题→验证修复→上线防护」整条链路做成了自动循环：失败 trace 一键转成仿真场景，Epoch 产出修复 diff 并在留出用例上证明「修好了坏的、没弄坏好的」，再经人工审批由网关上线。这是「自我改进 Agent」叙事下少见的完整工程实现。

### Agent as a judge：会读整个运行过程的评测器

评测器可用 `{{trace}}`、`{{span}}` 等占位符直接拿到完整对象，逐 span 走 trace 树定位出错步骤，判断过程中还能调用 Web 搜索、知识库或 MCP 工具查证事实声明——比单看输入输出的 LLM judge 更接近人工 reviewer 的工作方式。

### 测试世界级仿真：工具调用真的会改变测试态

Simulate 模块会读取 Agent 代码，自动搭建包含模拟数据库（Postgres/ClickHouse/Redis/Qdrant 等）、模拟应用（邮箱/Slack/日历）与 MCP 工具的测试世界，模拟用户带姓名、年龄、性格、口音等人设以文本或语音执行场景。Agent 说「已取消预订」而测试世界中预订仍然存在时，会被逐目标判定为失败——这是确定性回归测试在 Agent 领域的落地形态。

### 开源可自托管 + 多语言 SDK + 全模型接入

Apache-2.0 许可证，Docker 一键自托管；代码无需引入任何 tracing import，通过 `fi-instrument` 启动命令或 `FI_AUTO_INSTRUMENT=true` 即自动插桩 50+ 框架；网关原生支持 OpenAI/Anthropic/Gemini/Bedrock 及任意 OpenAI 兼容后端（含自托管 vLLM）。

---

## 应用场景

### Agent 上线前的确定性回归测试

把生产环境的失败会话、通话录音、transcript 导入为仿真场景，每次改提示词、换模型或改代码后自动重放——上周让用户失望的案例变成每次变更都要通过的测试集。

### 生产 Agent 的质量监控与归因

对线上 trace 实时打分（全量或采样），Error Feed 自动把失败 trace 聚类成 issue 并解释可能原因，Falcon AI 支持用自然语言直接问「这条 trace 为什么失败」。

### 多团队共享的模型网关与成本治理

平台团队用网关统一所有 Agent 的模型接入：按应用/团队分配密钥与预算、设置速率限制、跑 PII 与提示注入护栏，并用影子实验在真实流量上对比候选模型的成本与质量后再切换。

### CI 中的 Agent 质量门禁

评测可以在每个 PR 上运行，把「Agent 回答质量」变成和单元测试一样的合并门禁，防止提示词或模型变更悄悄劣化线上表现。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| GitHub Stars | 6,366 |
| GitHub Forks | 795 |
| 主要语言 | Python |
| 许可证 | Apache-2.0 |
| 创建时间 | 2026-04-23 |
| 今日新增 Stars | 698 |
| Open Issues | 1,133 |

## 📋 更新记录

### 更新 1 — 2026 年 12 月 27 日（再次登上 Trending，第 2 次上榜）

再次登上 GitHub Trending，总 Star 数 6,097 → 6,366（+269）。本次在榜单日新增 +698（Trending 口径）。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 6,097 | 6,366 | +269 |
| 总 Forks | 790 | 795 | +5 |

**核心变化概要**：

1. 12 月 25 日发布 v1.68.2，release-please 自动化发版流程运转正常
2. 网关修复 Gemini 并行工具调用签名 ID 路由问题（#16006），两种签名形态均可正确识别
3. 一周内多次 release，Tracing / Evals / Gateway 各模块持续打磨

---

## 总结

Future AGI 把「Agent 自我改进」从口号做成了工程闭环：trace 全量记录、judge 会读会查证、仿真世界能真改数据、Epoch 产出经过验证的修复 diff、网关为上线兜底——八个月冲上 6K Star 的速度说明它切中了 Agent 工程从「能跑」到「敢上线」的真实断层。

---

*数据来源：GitHub 仓库 (future-agi/future-agi)，2026 年 12 月访问*
*首次分析：2026 年 12 月 | 最近更新：2026 年 12 月 27 日*
