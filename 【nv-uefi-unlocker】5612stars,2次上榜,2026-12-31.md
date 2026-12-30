# nv-uefi-unlocker 项目分析

## 项目名称
**nv-uefi-unlocker（老黄刀法回退器）** — UEFI 预驱动层 NVIDIA GPU 性能解锁工具
- **GitHub**: [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
- **许可证**: GPL-2.0
- **主要语言**: Rust

---

## 项目概述

nv-uefi-unlocker 是一个从 UEFI 预驱动阶段解开 NVIDIA GeForce 显卡 Tensor 计算性能限制的工具。NVIDIA 对消费级显卡的 Tensor Core 做了刀法阉割（SS 状态屏蔽、ReBAR 限制、TPC 裁切等），导致同一颗芯片在 AI 推理负载下只能发挥部分算力。该工具的思路是不刷写 VBIOS，而是在固件引导链的更底层（SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → falcgen-payload）注入解锁载荷，从 U 盘启动完成解锁后自动引导进入 Windows、Linux、Hackintosh 或任意 EFI 可引导系统。

实测效果显著：FP16/BF16/TF32 张量吞吐最高提升约 2.6 倍，FP8 最高约 1.9 倍，图像/视频生成提升 14-75%，DirectML 推理算子最高 +94%，LLM 推理 prefill 最高 +19%。由于不修改 VBIOS，断电即恢复原状，风险与回退成本远低于传统刷写方案。

项目于 2026 年 10 月 26 日创建，两个月内即获得 5,000+ Star，兼容 GTX 16 / RTX 20 / RTX 30 / RTX 40 全系（含 CMP 30HX 矿卡），Pascal 及更早、GA100、RTX 50 不支持。项目还提供了覆盖 GTX 9 到 RTX 50 全量卡型的理论解锁上限天梯图（FP32/TF32/FP16/BF16/FP8 五精度页签），以及社区实测反馈矩阵，生态完成度在同类「开核」工具中非常突出。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| UEFI 预驱动解锁 | 在驱动加载前的固件引导链注入载荷，无需刷写 VBIOS，断电自动复原 |
| SS 状态解锁 | 解除功耗/电压状态限制，恢复 Tensor Core 完整规格 |
| ReBAR 解锁 | 在支持的 20 系及以上开启 Resizable BAR |
| TPC 解锁 | 恢复被刀法裁切的 TPC（纹理处理集群） |
| 全系统引导 | 解锁后自动链式引导 Windows / Linux / Hackintosh / 任意 EFI 系统 |
| 兼容性矩阵 | 逐卡实测数据文档，社区成功反馈按硬件型号分组索引 |
| 理论上限天梯图 | 交互式网页工具，查询各卡型五精度解锁理论上限 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 核心载荷语言 | Rust |
| 固件层级 | UEFI DXE / SEC2 / FWSEC / WPR2 / 签名 Booter 链 |
| 攻击面 | 任意 PLM 攻击 falcgen-payload |
| 支持平台 | Windows / Linux / Hackintosh / 全 EFI 可引导系统 |
| 配套工具 | 在线 TFLOPS 天梯图（GitHub Pages）、兼容性矩阵文档 |

---

## 项目亮点

### 不刷 VBIOS 的底层解锁路线
传统开核需要刷写修改版 VBIOS，有变砖风险且不可逆。本项目把解锁点前移到 UEFI 预驱动阶段，以易失方式修改 fuse-shadow 与功耗状态，断电即恢复原状，把风险降到「重启失效」级别。

### 四代显卡全兼容
GTX 16（Turing）到 RTX 40（Ada）全系支持，覆盖笔记本与台式形态，含 CMP 30HX 矿卡解锁路径（下游 cmp30hx-unlocker 实测）。社区按硬件型号分组的成功反馈矩阵大幅降低了普通用户的尝试门槛。

### 量化可信的性能数据
README 明确区分实测口径与理论口径：FP16/BF16/TF32 最高 2.6 倍为实测，LLM prefill +19%（decode +5%）为双卡 MoE 实测而非微基准外推，并提示增益受功耗墙与精度路径制约——这在同类型项目中少见的信息诚实度。

### 中文社区驱动的爆发增长
项目以中文 README 为主、配套 B 站宣传片与视频实操走录，2026 年 12 月底发起「开核大赛」活动，两个月 5,000+ Star 的增长主要来自中文 AI 发烧友社区。

---

## 应用场景

### 老卡 AI 算力榨取
RTX 20/30 系用户在本地跑 Stable Diffusion、LLM 推理时，通过解锁 Tensor 限制获得接近上代刀法前规格的吞吐，图像生成提速 14-75%。

### 矿卡改造
CMP 30HX 矿卡经四门 64KB 金标 + Row-0/1 re-sense 解锁后恢复 Tensor 能力，是低成本 AI 入门卡的可行路径。

### 混合笔记本 GPU
MUXless 架构游戏本（如 RTX 3050 Laptop）实测 FP16 +82%，但 S3/S5 睡眠会清除解锁状态，适合按次引导的批处理推理场景。

### AI 性能基线研究
理论天梯图 + 实测矩阵为硬件选购提供「真实 AI 算力」参照系，避免被刀法后的规格表误导。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| ⭐ Stars | 5,612 |
| 🍴 Forks | 440 |
| 📈 今日新增 | 562 stars today |
| 👀 Open Issues | 94 |
| 项目创建 | 2026-10-26 |
| 开源许可 | GPL-2.0 |
| 开发语言 | Rust |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 31 日（连续第二日在榜，第 2 次上榜）

**更新原因**：项目连续第二日登上 GitHub Trending（第 2 次上榜），Stars 5,050 → 5,612（+562，API 精确数据），Forks 408 → 440（+32）。

**最新动态**：12 月 30 日发布 v2.3.0-rc7 预发布版，实现 Turing 全系 GPC 两遍式 PCIe FLR 解锁（PR #415）；合并 PR #411，修复 ReBAR 多根节点与 PresBR 兄弟节点断连问题；README 新增 16/20/30/40 系显卡中英文解锁兼容对照表；证据库同日批量归档 #449、#453 等 10 余份社区实测反馈报告，实测数据沉淀明显加速。Open Issues 78 → 94（+16），社区反馈活跃。

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 5,050 | 5,612 | +562 |
| 总 Forks | 408 | 440 | +32 |
| 今日新增 | 541 | 562 | — |
| Open Issues | 78 | 94 | +16 |

**核心变化概要**：

1. Stars 5,050 → 5,612（+562），连续第二日在榜
2. v2.3.0-rc7 预发布：Turing 全系 GPC 两遍式 PCIe FLR 解锁（PR #415）
3. PR #411 修复 ReBAR 多根节点与 PresBR 断连；README 新增中英文解锁兼容对照表
4. Forks 408 → 440（+32）；Open Issues 78 → 94（+16），社区实测反馈活跃

## 总结

nv-uefi-unlocker 把 NVIDIA 刀法的「解铃」工作从 VBIOS 刷写前移到了 UEFI 固件引导链，以可逆、跨系统的方式恢复了 GTX 16 到 RTX 40 全系显卡的 Tensor 算力，实测吞吐最高提升 2.6 倍——对于本地 AI 推理用户和矿卡改造玩家，这是两个月内速获 5,600+ Star 的现象级「回退老黄刀法」工具。

---

*数据来源：GitHub 仓库 (physicsdolphin/nv-uefi-unlocker)，2026 年 12 月访问*
*首次分析：2026 年 12 月 | 最近更新：2026 年 12 月 31 日*
