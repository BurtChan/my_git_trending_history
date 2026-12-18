# PhysicsNeMo 项目分析

## 项目名称
**PhysicsNeMo** — NVIDIA 开源的物理 AI / 科学机器学习 PyTorch 框架
- **GitHub**: [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)
- **许可证**: Apache-2.0

---

## 项目概述
PhysicsNeMo（前身为 Modulus/Modulus-core）是 NVIDIA 开源的物理机器学习（Physics-ML）与科学机器学习（SciML）框架：基于 PyTorch，提供从可复用模型组件、数据管道到端到端训练 recipe 的完整栈，用于研究、实现、训练与部署最先进的物理 AI 模型。

框架覆盖 CFD（外部空气动力学、数据中心散热）、气象（GraphCast/Pangu/StormCast 等全球与区域预报）、结构力学（碰撞仿真代理模型）、地球物理（全波形反演）、医疗（心血管血流、脑异常检测）、增材制造等十余个物理领域，每个领域都有官方可运行 recipe。2026 年的 v2.0 大版本引入了 `ShardTensor` 域并行——把单个高分辨率物理样本切分到多 GPU，与 DDP/FSDP2 正交组合——并配套 GPU 原生 Mesh 库与迁移指南。

作为 NVIDIA Earth-2 气象 AI 战略与 CAE 代理模型布局的核心开源组件，累计 3,700+ Stars，1,290+ commits，近期因 v2.0 与系列论文发布登上 Trending。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| 模型目录 | FNO/AFNO、MeshGraphNet/VFGN、Transolver/GeoTransolver、DoMINO、FIGConvNet、GraphCast、Pangu-Weather、FengWu、DLWP、扩散 U-Net/DiT、TopoDiff 等，全部是普通 torch.nn.Module |
| ShardTensor 域并行 | 单样本跨 GPU 切分，可与 DDP/FSDP2 组合，解决「单样本大到单卡放不下」的 SciML 特有扩展问题 |
| GPU 原生 Mesh | DomainMesh 提供 GPU 拓扑、空间查询、重网格化与可微变形 |
| 数据管道 | datapipes 提供读取器、变换、GPU 预处理与多数据集采样 |
| 扩散工具箱 | 调度器、采样器、guidance、multi-diffusion，支撑生成式与逆问题物理 |
| 活动学习循环 | physicsnemo.active_learning 可重启的活动学习工作流 |
| Agent Skills | 仓库内置两个 NVIDIA 官方 skill，供 Codex/Claude Code 等编码智能体使用 |
| 生态分层 | Curator（科学数据 ETL）、CFD（工程推理评估）、Earth2Studio（气象工作流）、ALCHEMI Toolkit（原子模拟） |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 核心框架 | Python + PyTorch（torch.nn.Module 全兼容） |
| GPU 内核 | NVIDIA Warp（可微物理仿真）、分布式 FFT |
| 部署 | PyPI（nvidia-physicsnemo[cu13]）、Docker |
| 工程质量 | import-linter 分层契约、Codecov、asv 基准、SonarQube、uv 锁定 |
| 文档 | docs.nvidia.com/physicsnemo + 博客 + CITATION.cff |

---

## 项目亮点
### 1. 「按数据表示选模型」的清晰目录
官方把模型按数据形态组织：规则网格（FNO/DPOT）、非结构网格图（MeshGraphNet）、点集（Transolver）、几何感知（GeoTransolver）、点云+SDF（DoMINO）——研究者可直接按自己的物理数据形态选起点，而非按论文热度。

### 2. SciML 特有的扩展性方案
传统并行（DDP/FSDP）切 batch，但物理 AI 常是「单样本巨大」。ShardTensor 域并行把一个样本切到多卡，配合可论文引用的 ShardTensor 工作，是框架层最独特的技术贡献。

### 3. 从研究到工程的完整配方
每个应用领域（空气动力学、气象、碰撞、FWI、血流、烧结……）都有可直接运行的 recipe 与论文对应，示例即文档；配套 active learning 循环形成「仿真→选点→再训练」闭环。

### 4. NVIDIA 级开源工程实践
分层 import 契约（应用→构件→基础三层依赖方向强制）、实验模块独立 incubate 并明确 API 稳定级、v2.0 提供完整迁移指南——大型科研框架少见的工程纪律。

---

## 应用场景
### 工程仿真代理模型
用神经网络替代昂贵的 CFD/FEA 仿真（车辆外气动、碰撞、封装下填充），设计空间探索从小时/天级降到秒级。

### AI 气象与气候
GraphCast/Pangu/StormCast 等 recipe 直接可用，配合 Earth2Studio 部署业务化气象预报与洪水预测。

### 地球物理与能源
扩散式全波形反演（FWI）、油藏代理模型，服务油气勘探与地下建模。

### 科研复现与教学
SciML 研究者用统一框架复现论文模型（含引用清单），教学场景展示物理+深度学习交叉方法。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 3,763 |
| 总 Forks | 890 |
| 今日新增 Stars | 37 |
| Open Issues | 152 |
| 语言 | Python |
| 创建时间 | 2023-01-26 |


## 📋 更新记录

### 更新 1 — 2026年12月19日（第 2 次上榜）

**更新原因**：再次登上 GitHub Trending（第 2 次上榜），Star 数从 3,630 增长至 3,763（+133）；Forks 从 885 增长至 890（+5）。

**最新动态**：
- physicsnemo.mesh 启动独立化：锁定迁移至 NVIDIA/physicsnemo-mesh（#2468），mesh knn/sdf/fps 算子迁移到 physicsnemo-ops（pno-ops，#2463）
- 以 physicsnemo-ops kNN 替代 cuML kNN 并移除 cuML 依赖（#2460），GPU 内核栈进一步自洽
- 最新稳定版本仍为 v2.3.0（11 月 21 日发布，含统一外部空气动力学 recipe 与实验性 SMART 配置）

**Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 3,630 | 3,763 | +133 |
| 总 Forks | 885 | 890 | +5 |
| 今日新增 | — | 37 | — |

**核心变化概要**：

- Star 3,630 → 3,763（+133），连续两日在榜，Physics-AI 框架关注度随 v2.3 生态动作回升
- mesh 子库独立化 + cuML 依赖移除，框架模块边界与依赖栈持续收紧
- NVIDIA 官方维护节奏稳定，SciML 工业化路径（Earth-2/CAE 代理）长期看多

---

## 总结
PhysicsNeMo 是当前开源 Physics-AI 领域覆盖面与工程完成度最高的 PyTorch 框架：模型目录按物理数据形态组织、ShardTensor 解决单样本超分辨率的跨卡扩展，是 SciML 研究与工业代理仿真的首选底座之一。

---

*数据来源：GitHub 仓库 (NVIDIA/physicsnemo)，2026 年 12 月访问*
*首次分析：2026 年 12 月 18 日 | 最近更新：2026 年 12 月 19 日*
