# Horizon (horizon-rust) 项目分析

## 项目名称
**Horizon** — 用 Rust 从零重写的 Minecraft：可在已有存档与服务器上直接游玩的独立实现
- **GitHub**: [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
- **官网**: [playhorizon.dev](https://playhorizon.dev)
- **许可证**: LGPL-3.0-or-later（历史 MIT 代码保持原许可）
- **注意**: 与 Thysrael/Horizon（AI 新闻雷达）同名不同仓库，本项目是 Minecraft 的 Rust 重实现

---

## 项目概述

Horizon 是一个雄心勃勃的逆向工程项目：把 Minecraft Java Edition 26.3 从零用 Rust 重写一遍，目标不是做「类 Minecraft」的模仿品，而是一个可以直接打开玩家现有存档、连上现有原版服务器的**完全兼容实现**。玩家用自己的正版 Java Edition 账号与游戏文件，Horizon 从中构建运行时，不分发任何 Mojang 资源，规避了法律灰色地带。

性能是它最锋利的卖点。官方基准（对线 Java 版 + Sodium + Lithium + FerriteCore + ImmediatelyFast 的满配优化栈，Ryzen 7 9800X3D + RTX 5080）显示：启动速度快 3.5 倍，帧率高出 38%。这在被 Java 垃圾回收和 mod 加载链拖累多年的 Minecraft 社区里是极具冲击力的数字。

项目 2026 年 10 月创建，两个月内斩获 12,500+ Stars 并登上 GitHub Trending，团队 7 人核心开发者在 Discord 与 Open Collective 上公开运营，所有收支透明。它同时承诺「Beyond vanilla」：更远视野（1,024 区块）、HDR、手柄支持、动态光源等原版没有的能力，走的是「兼容存量 + 超越原版」的双轨路线。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| 完整原版玩法 | 生存/创造/极限模式全维度支持，地形、生物、村民、红石行为与原版一致，现有存档直接打开 |
| 多人游戏 | 可进原版与 Horizon 服务器、局域网联机，邀请码分享世界，亦可自建服务端 |
| 自有 Mod 系统 | 独立 mod API 与 shader 包，官方目录提供缩放、小地图等 mod，支持开发者移植 |
| Beyond Vanilla | 视野最远 1,024 区块、HDR、手柄支持、画质预设、动态光源 |
| 专用服务端 | 高性能低内存、近即时启动的独立服务端软件 |
| 跨平台 | Windows（x64/ARM64）、macOS 12+、Linux x86-64 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 核心语言 | Rust |
| 图形渲染 | wgpu / Vulkan |
| 游戏类型 | 体素沙盒（voxel）游戏引擎 |
| 目标版本 | Minecraft Java Edition 26.3 |
| 分发方式 | 官方启动器（playhorizon.dev）+ GitHub Releases |
| CI/赞助 | Blacksmith CI、CodeRabbit 代码审查、Open Collective |

---

## 项目亮点

### 与存量生态完全兼容
重实现项目最常见的死穴是「自嗨式兼容」——存档打不开、服务器连不上。Horizon 直接以「play on existing worlds and servers」为第一承诺，存档原样打开、原版服务器直接进，把迁移成本降为零，这是它能快速获得社区信任的关键。

### 对优化版 Java 的硬性能优势
基准对比对象不是原版 Java，而是 Sodium 系满配优化栈——在最强的对手身上仍拿到 3.5 倍启动速度与 38% 帧率优势。Rust 无 GC、wgpu/Vulkan 直通现代图形 API 的架构红利被充分兑现。

### 克守法律边界的工程纪律
不分发任何 Minecraft 文件，要求用户自备正版 Java Edition 并启动一次，由 Horizon 本地构建游戏资源；官方下载渠道唯一且明确警告第三方来源。这种「干净逆向」姿态是长期生存的基础。

### 超越原版的产品野心
不只是追赶原版：1,024 区块视野、HDR、动态光源、独立 mod 生态与 shader 支持，把 Rust 实现的性能余量直接转化为原版做不到的体验，形成「兼容 + 增值」的差异化定位。

---

## 应用场景

### 性能受限设备流畅游玩
低端笔记本、核显设备上以远超 Java+Sodium 的帧率运行完整原版玩法，启动快 3.5 倍对「开一局就要等半天」的痛点是直接解药。

### 大视野创造与服务器运营
1,024 区块视野与低内存专用服务端，适合大型建筑展示、地图制作与追求高并发低延迟的服务器主。

### Rust 游戏引擎学习样本
体素引擎、wgpu 渲染、协议兼容实现——对一个 12K+ Stars 的活跃开源 Minecraft 重实现做源码级学习，是 Rust 游戏开发领域少见的完整参考实现。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| 总 Stars | 12,520 |
| 总 Forks | 2,445 |
| 今日新增 | +131 |
| Open Issues | 1,607 |
| 主要语言 | Rust |
| 创建时间 | 2026-10-03 |
| 许可证 | LGPL-3.0-or-later |

---

## 总结

Horizon 用 Rust 把 Minecraft 26.3 从零重写成完全兼容的独立实现，以对优化版 Java 仍快 3.5 倍启动、高 38% 帧率的硬性能和「存档服务器直接可用」的兼容承诺，两个月即成 Minecraft 社区最受关注的替代运行时。

---

*数据来源：GitHub 仓库 (horizon-rust/horizon)，2026 年 12 月访问*
