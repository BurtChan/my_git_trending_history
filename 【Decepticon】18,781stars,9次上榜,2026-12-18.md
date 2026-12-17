# Decepticon 项目分析

## 项目名称
**Decepticon** — 自主红队攻击 Agent（Autonomous Red Team Agent）
- **GitHub**: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **许可证**: Apache-2.0
- **官网**: https://decepticon.red

---

## 项目概述

Decepticon 是一个面向专业渗透测试场景的自主红队 Agent 平台，由 BitterSecurity 团队开发。与市面上大量「跑一遍 nmap 然后生成报告」的 AI 安全演示工具不同，Decepticon 的定位是执行真实攻击链（kill chain）：从侦察、漏洞利用、权限提升、横向移动到 C2 持久化，模拟真实攻击者的决策路径而非扫描器的清单式检查。

项目最引人注目的是其基准测试成绩：在 XBOW validation-benchmarks 上以 102/104（98.08%）的通过率完成全部三档难度挑战，Easy 档 45/45 全对、Hard 档 7/8。这个数字背后是一套完整的多 Agent 工程架构，而非单次提示词调用。

项目采用「进攻服务防御」（Offense serves Defense）的理念，计划中的 Offensive Vaccine 循环将把攻击发现转化为防御改进，形成 attack → defend → verify 闭环。商业模式上采取开源 CLI + 托管云（Decepticon Cloud）的双轨策略，可直接在 app.decepticon.red 浏览器中使用而无需本地 Docker 部署。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| 16 个专家 Agent | 按 kill chain 阶段组织（编排/侦察/利用/后渗透/漏洞研究/领域专家），每个目标使用全新上下文窗口，避免噪声累积 |
| 真实交互式 Shell | 所有命令运行在持久 tmux 会话中，自动检测提示符——msfconsole、sliver-client、evil-winrm 等交互式工具可被 Agent 无缝驱动 |
| 双网络沙箱隔离 | 管理平面（LiteLLM/PostgreSQL/Skillogy/LangGraph）与 Kali Linux 沙箱平面（sandbox-net）物理隔离，LangGraph 通过 Docker socket 驱动沙箱 |
| Neo4j 知识图谱 | 双宿主网络设计，Agent 从沙箱内部持续将发现写入图谱，构建攻击链知识库 |
| 动态容器编排 | BloodHound CE、Sliver C2、REA/Ghidra 等专业工作负载按需由编排器 `ops_start()` 拉起，不用时关闭 |
| Plan 模式 | 可选的规划阶段，含七份规划文档与只读 RoE（交战规则），执行编排器持有 OPPLAN |
| MCP 集成 | 可注册为 Claude Code / Codex 的 MCP server，把红队能力带入编码 Agent |
| Blue Cell 防御监控 | 本地防御侧传感器（Caddy + Fluent Bit 日志采集），支持红蓝对抗演练 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| Agent 编排 | LangGraph + Deep Agents（LangChain） |
| 模型网关 | LiteLLM（多 Provider 路由与 fallback 链） |
| 持久化 | PostgreSQL + Neo4j（知识图谱） |
| 沙箱 | Kali Linux Docker 容器 + 独立 sandbox-net 网络 |
| C2 / 渗透工具 | Sliver C2、BloodHound CE、REA/Ghidra（按需拉起） |
| 浏览器自动化 | Playwright |
| CLI 界面 | Ink / Bubble Tea / Huh（交互式终端渲染） |
| 语言 | Python（pip 安装 SDK：`pip install decepticon`） |

---

## 项目亮点

### 真实攻击链而非检查清单
Decepticon 读取 OPPLAN 后按目标推进，路径自适应——随时切换（pivot）、调整、串联技术。执行时每个目标分配全新上下文窗口，由 16 个专家 Agent 在编排器调度下接力完成，模拟真实红队的分工协作。

### 分层模型配置（eco/max/test）
基于凭证感知的 fallback 链：eco 档按 Agent 角色分级配置模型（编排/利用/分析用 HIGH，侦察用 LOW），max 档全 HIGH 用于高价值目标，test 档全 LOW 用于开发。支持 Anthropic、OpenAI、Gemini、DeepSeek、Ollama 本地等 10 个 Provider，还支持 Claude Max、ChatGPT Plus 等订阅 OAuth 登录。

### 98.08% XBOW 基准通过率
在 XBOW 官方验证基准上 102/104，且公开了逐题索引、攻击类型矩阵与 LangSmith 追踪记录，并与 Strix、PentestGPT、MAPTA、Cyber-AutoAgent 等竞品做了详细对比。基准可复现、结果可审计，这在 AI 安全工具领域相当少见。

### 完整的工程化外围
一键安装脚本（`curl -fsSL https://decepticon.red/install | bash`）、交互式 onboard 向导、slash 命令 CLI、会话保存与恢复、MCP server 模式、PyPI SDK——从 demo 到可日常运维的产品完成度很高。

---

## 应用场景

### 授权渗透测试
对自有或客户授权资产执行真实攻击链验证：从外部侦察到域内横向移动的完整模拟，替代部分人工红队工作量，输出可在 Neo4j 图谱中回溯的攻击路径。

### 红蓝对抗演练
Blue Cell 提供本地防御侧监控，配合 Offensive Vaccine 循环（attack → defend → verify），检验检测与响应能力，把每次攻击发现转化为防御规则改进。

### 安全研究与大模型能力评估
研究 AI Agent 在长程多阶段攻击任务中的规划与自主决策能力；XBOW 基准 + LangSmith 追踪为 Agent 能力评估提供了可复现的测试床。

### 编码 Agent 安全能力扩展
通过 MCP 把红队工具注册进 Claude Code/Codex，让开发者在开发流程中直接对自家服务发起授权安全测试。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ Stars | 18,781 |
| 🍴 Forks | 3,203 |
| 📅 创建时间 | 2025-06-06 |
| 🌐 主要语言 | Python |
| 📝 许可证 | Apache-2.0 |
| 🏆 Trending | 2026-12-05、2026-12-07 至 2026-12-10、2026-12-15 至 2026-12-18 多次在榜（12-18 当日 +1,432 stars，连续第四日在榜） |

---

## 总结

Decepticon 是「AI 红队」赛道里少见的产品级开源项目：16 专家 Agent + LangGraph 编排 + Kali 沙箱双网络隔离的架构支撑了 98.08% 的 XBOW 基准通过率，交互式 tmux Shell 解决了以往 AI 渗透工具「只能跑非交互命令」的根本短板。它瞄准的不再是安全爱好者 demo 市场，而是真实渗透测试与红蓝对抗的专业工作流——开源 CLI 与托管云双轨并行，Offensive Vaccine 理念则指明了「进攻数据反哺防御」的长期方向。对安全从业者值得关注，对 Agent 工程开发者而言其多 Agent 编排与沙箱隔离设计同样是优秀的参考实现。
## 📋 更新记录

### 更新 1 — 2026年12月7日

**更新原因**：时隔两天再次登上 GitHub Trending（第 2 次上榜），Stars 较上次记录 +549（7,188 → 7,737），Forks +110（1,449 → 1,559）。

**最新动态**：项目进入高频迭代期，最近两日（12-06）连续合并 8+ 个 commit，核心进展集中在 Rust 运行时的产品化：

- **Rust「Quantum Harness」运行时开源发布**：runtime 升级到公开发布的 0.0.2 版本（crates 从 0.0.1 → 0.0.2），agent 执行事件开始落盘 events.jsonl，为可观测性与回放分析打基础。
- **角色模型体系迁移至 Rust runtime**：role model profiles 已移植到 Quantum runtime，并恢复了 role-purpose API 供 Rust CLI/TUI 流程使用。
- **sandbox-web 增强**：学习到的路由现在可在 Rust CLI 中持久化，沙箱内探索状态跨会话保留。
- **版本线**：最新正式 release 为 v2.2.2（2026-10-28），2.x 系列自 10 月底 v2.0.0 以来保持密集小版本迭代。

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 7,188 | 7,737 | +549 |
| 🍴 Forks | 1,449 | 1,559 | +110 |

**核心变化概要**：

1. Rust Quantum Harness 0.0.2 公开发布，执行事件落盘 events.jsonl
2. role model profiles 移植 Rust runtime，恢复 role-purpose API（CLI/TUI）
3. sandbox-web 学习路由在 Rust CLI 持久化
4. 两日 8+ commits 高频迭代，最新 release v2.2.2


### 更新 2 — 2026年12月8日

**更新原因**：连续第二日登上 Trending（第 3 次上榜），API 精确数据总 Stars 从 7,737 增至 8,924（+1,187），Forks 从 1,559 增至 1,801（+242）。

**最新动态**：Quantum Rust runtime 持续高速演进，12 月 7 日单日合并 5+ 项核心提交：搜索会话 checkpoint 核心移植（#1310）、Quantum compaction 事件持久化（#1307）、Quantum stream 状态恢复与 fallback（#1306）、模型输出上限移植到 Quantum runtime（#1304）。最近 release 仍为 v2.2.2（10 月 28 日），新能力以主干高速迭代形式交付，运行时稳定性与会话恢复能力明显增强。

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| ⭐ Stars | 7,737 | 8,924 | +1,187 |
| 🍴 Forks | 1,559 | 1,801 | +242 |

**核心变化概要**：

1. Stars 单日 +1,187（+15.3%），红队 Agent 赛道热度延续；
2. Quantum runtime 补齐搜索会话 checkpoint 与 compaction 事件持久化；
3. 模型输出上限（output caps）移植完成，stream 异常时 fallback 路径恢复。



### 更新 3 — 2026年12月9日

**更新原因**：连续第三日登上 GitHub Trending（第 4 次上榜），API 精确数据总 Stars 从 8,924 增至 9,020（+96），Forks 从 1,801 增至 1,815（+14）。

**最新动态**：仓库最新提交仍停留在 12 月 7 日（Quantum runtime 搜索会话 checkpoint、compaction 事件持久化等系列），本轮无新发布——最近 release 仍为 v2.2.2（10 月 28 日）。单日增量从昨日 +1,187 显著回落至 +96，红队 Agent 赛道热度进入榜单长尾阶段，存量社区的自动传播（trendshift 等聚合渠道）仍是上榜主因。XBOW 基准 102/104（98.08%）的差异化卖点继续支撑其在安全垂直社区的口碑扩散。

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 8,924 | 9,020 | +96 |
| 🍴 Forks | 1,801 | 1,815 | +14 |

**核心变化概要**：
1. Stars 单日 +96（昨日 +1,187），增量显著回落，进入长尾阶段；
2. 仓库无新提交与新 release，上榜由存量热度延续驱动；
3. 总 Stars 突破 9,000，红队 Agent 赛道热度仍在延续。


---

### 更新 4 — 2026年12月10日（连续第四日在榜，第 5 次上榜）

**更新原因**：连续第四日登上 GitHub Trending（第 5 次上榜），API 精确数据总 Stars 从 9,020 增至 9,645（+625），Forks 从 1,815 增至 1,869（+54）。增速显著回升（昨日 API 口径 +96，parser 快照口径今日 +602）。

**最新动态**：主干方面，12 月 7 日两项 runtime feat 落地——search session checkpoint core 移植（搜索会话检查点）与 Quantum compaction 事件持久化；12 月 8 日文档预览自托管 Web workspace；12 月 9 日建立 PR 作者提供前后回归证据的流程规范。v2.2.2（10 月 28 日）之后暂无新 release，本轮上榜由 runtime 能力推进与红队 Agent 赛道存量热度共同驱动。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 9,020 | 9,645 | +625 |
| 🍴 Forks | 1,815 | 1,869 | +54 |

**核心变化概要**：

1. Stars 9,020 → 9,645（+625），增速显著回升，逼近万星关口
2. search session checkpoint core 与 Quantum compaction 持久化两项 runtime feat 落地
3. 自托管 Web workspace 文档预览，PR 回归证据流程建立

### 更新 5 — 2026年12月15日（再次登上 Trending，第 6 次上榜）

**更新原因**：再次登上 GitHub Trending 并居当日榜首（第 6 次上榜），API 精确数据总 Stars 从 9,645 增至 14,530（+4,885），Forks 从 1,869 增至 2,636（+767）。时隔 5 天回归榜单即爆发，parser 快照口径单日 +1,689 stars。

**最新动态**：主干方面，12 月 15 日单日合入 8 项以上修复与改进：MCP findings graph 修复（graph.json 未写入、改用 model_validate_json 加载、剔除过期 ROE_CONFIG_MISSING，#1362/#1363）；engagement workspace 解析统一收敛到 run-state（#1360）；runtime 升级前文件备份与校验（#1346）；CLI 双向容错——保存的 Blue 会话无法重开时禁止回退 Red（#1347）、/mode blue 在 autobot graph 未注册时快速失败（#1339）；middleware 递归限制改为按 graph superstep 结构推导（#1348）。v2.2.2（10 月 28 日）之后仍无新 release，增长由红队 Agent 赛道热度与高频迭代共同驱动。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 9,645 | 14,530 | +4,885 |
| 🍴 Forks | 1,869 | 2,636 | +767 |

**核心变化概要**：

1. Stars 9,645 → 14,530（+4,885），5 天跨越 1 万关口冲上 1.45 万，重回 Trending 当日榜首
2. MCP findings graph 与 engagement workspace 解析两项核心链路修复落地
3. runtime 升级前备份校验 + CLI 双向容错，工程可靠性持续加固

### 更新 6 — 2026年12月16日（连续第二日在榜，第 7 次上榜）

**更新原因**：连续第二日登上 GitHub Trending（第 7 次上榜），API 精确数据总 Stars 从 14,530 增至 15,208（+678），Forks 从 2,636 增至 2,744（+108）。

**最新动态**：Decepticon 次日续居榜单，工程聚焦 findings 产物与交战状态链路：MCP 侧改为汇总规范化 findings/*.md 产物并修复 graph.json 从未落盘的问题（#1363）；findings 图谱改经 model_validate_json 加载并清除过期的 ROE_CONFIG_MISSING 状态（#1362）；engagement 工作区解析统一收敛到 run-state（#1360）；CLI 侧阻止已保存 Blue 会话无法重开时静默回退到 Red（#1347）；changelog 改为自动追加 Unreleased 条目（#1357）。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| ⭐ Stars | 14,530 | 15,208 | +678 |
| 🍴 Forks | 2,636 | 2,744 | +108 |

**核心变化概要**：

1. Stars 14,530 → 15,208（+678），连续第二日在榜，红队 Agent 赛道热度延续
2. findings 产物汇总与 graph.json 落盘修复，MCP 集成链路补全
3. Blue/Red 会话容错与 engagement run-state 收敛，工程可靠性持续加固
### 更新 7 — 2026年12月17日（连续第三日在榜，第 8 次上榜）

**更新原因**：连续第三日登上 GitHub Trending（累计第 8 次上榜），Stars 15,208 → 17,414（+2,206），Forks 2,744 → 3,083（+339）。

**最新动态**：
- work 服务功能扩展：新增本地私有聊天 work service（#1480），并将 home 级本地 server 收敛为单实例（#1481）
- quantum-local 修复：接受增量式（additive）协议能力协商（#1484）
- changelog 同步机制优化（按标题跳过机械同步 PR）与 Windows work path 文档更新，高频工程节奏延续

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|---|---|---|---|
| ⭐ Stars | 15,208 | 17,414 | +2,206 |
| 🍴 Forks | 2,744 | 3,083 | +339 |
| 今日新增 | 678 | 2,206 | — |

**核心变化概要**：

- Star 单日 +2,206，连续第三日在榜且增速较前两日（+678）明显放大，热度仍在爬升
- work 服务连发新功能：本地私有聊天与 home 级 server 收敛，产品化速度加快
- 协议层兼容性修复（additive capabilities），多环境部署的健壮性持续加固


### 更新 8 — 2026年12月18日（连续第四日在榜，第 9 次上榜）

**更新原因**：连续第四日登上 GitHub Trending（累计第 9 次上榜），Stars 17,414 → 18,781（+1,367），Forks 3,083 → 3,203（+120）。

**最新动态**：
- litellm 运行时加固：仅暴露已配置的运行时模型路由（#1614），并拒绝占位符 provider 配置跨运行时生效（#1494）
- step-budget 修复：图递归达到上限前保留最终答案（#1516），避免长链任务答案丢失
- MCP 测试增强：断言前要求结构化状态内容（#1612），changelog 同步机制持续自动化（#1611/#1613）

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|---|---|---|---|
| ⭐ Stars | 17,414 | 18,781 | +1,367 |
| 🍴 Forks | 3,083 | 3,203 | +120 |
| 今日新增 | 2,206 | 1,432 | — |

**核心变化概要**：

- 连续第四日在榜，单日 +1,367，热度维持高位平台期
- provider 配置与模型路由的健壮性修复密集落地，运行时边界持续收紧
- step-budget 与 MCP 断言补强，长任务可靠性工程化推进


---

*数据来源：GitHub 仓库 (BitterSecurity/Decepticon)，2026 年 12 月 18 日访问*
*首次分析：2026 年 12 月 5 日 | 最近更新：2026 年 12 月 18 日*
