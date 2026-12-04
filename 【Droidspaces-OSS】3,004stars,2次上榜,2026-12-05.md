# Droidspaces 项目分析

## 项目名称

**Droidspaces** — 面向 Android 和 Linux 的轻量级类 LXC 容器运行时

- **GitHub**: [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)
- **官网**: [droidspaces.org](https://www.droidspaces.org)
- **许可证**: GPL-3.0
- **主要语言**: Kotlin（App）+ C（核心运行时）
- **创建时间**: 2026-02-18
- **最新版本**: v7.2.0（2026-11-07 发布）

---

## 项目概述

Droidspaces 是一个可以在 **root 过的 Android 手机**或 **Linux PC** 上运行完整 Linux 发行版的容器运行时。它走的是与 LXC 相同的技术路线：每个容器在宿主机内核上引导自己的 init 系统（systemd、OpenRC 等均可）作为 PID 1，支持 Ubuntu、Debian、Fedora、Arch、Alpine、NixOS、OpenWrt 等主流发行版。

与常见方案的定位区别是 README 中最醒目的一句话：**"不是 chroot，不是 PRoot，不是虚拟机"**——没有模拟层和虚拟化开销，程序以原生速度运行。整个后端是一个约 450 KB 的静态二进制，Android App 驱动该二进制，用户全程不需要碰终端就能上手。

项目由斯里兰卡开发者 ravindu644 主导开发，2026 年 2 月创建，约 10 个月内累积 3,000+ Stars，已形成 App + CLI + 文档站 + Telegram 社区的完整形态，是 Android "真 Linux" 赛道中工程化程度最高的项目之一。

---

## 核心功能

1. **真正的 init 系统启动**：容器内 systemd/OpenRC 作为 PID 1 运行，服务、定时器、容器内 `reboot` 全部可用，是完整的 Linux 系统而非环境模拟。

2. **开箱即用的网络**：NAT 模式为每个容器分配独立地址并直连互联网；网关模式可将流量经 OpenWrt 等路由容器转发；macvlan 模式让容器直接接入有线局域网。

3. **手机上的桌面**：Anland 或 Termux:X11 负责显示，VirGL 或高通 Turnip 提供 GPU 加速，PulseAudio 处理声音——显示、GPU、声音服务随容器自动启动，可在手机上跑 KDE Plasma 等 Wayland 桌面。

4. **容器套容器**：容器内可运行 Docker 和 Podman；"Allow Sandboxing" 开关进一步允许 rootless Docker/Podman、Flatpak 和 bwrap 构建自己的沙箱。

5. **硬件直通**：一键开关让容器获得真实 `/dev`（GPU、USB、块设备）；同一二进制覆盖 x86_64、aarch64、armhf、x86、riscv64 五种架构。

6. **开机自启常驻**：Android 上容器可在手机解锁前随开机启动，且无论 App 打开、关闭甚至卸载都持续运行——适合把旧手机改造成家庭服务器（配合 Tailscale 等）。

7. **App 化体验**：Kotlin 编写的 Android App 内置容器仓库浏览、下载、安装和图形化面板（终端），发行版安装像"选一个 → 下载 → 安装 → 启动"一样简单。

---

## 技术栈

| 技术 | 说明 |
|------|------|
| **Kotlin**（约 109 万字符） | Android App 与 UI 层 |
| **C**（约 99 万字符） | 核心运行时：namespace/cgroup 管理、守护进程、监控、网络 |
| **Shell / Python / Nix** | 构建脚本、工具与测试 |
| **Linux Namespaces & Cgroups** | 隔离与资源控制（与 LXC 同源机制） |
| **BusyBox** | App 使用的静态提取/配置二进制（定制构建） |
| **Jetpack/Android + GitHub Actions** | App 构建 CI，release 由 bot 自动发布并附 SHA256SUMS |

代码量：Kotlin 与 C 几乎对半，说明这是"App 是壳、C 运行时是核"的架构。v7.2.0 的 changelog 显示核心 C 代码刚经历大规模模块化重构（main.c 拆分为 cli/、container.c 拆分为 container/、daemon.c 拆分为 daemon/ 等），工程成熟度在持续提升。

---

## 项目亮点

1. **差异化定位精准**：Android 上跑 Linux 的方案很多（Termux、PRoot 发行版、AVD/QEMU 虚拟机），但大多是"假环境"或"重虚拟化"。Droidspaces 补上了"真容器"这个空位——原生速度 + 真 init + 常驻运行，是 Android 容器化的 LXC 级答案。

2. **约 450 KB 单二进制**：核心运行时极度精简，静态链接、零依赖，一次构建覆盖五架构（release 提供 amd64/arm64/armhf/i386/riscv64 的 .deb），部署成本几乎为零。

3. **安全模型的诚实**：README 直接警告这是特权容器运行时——容器内的恶意 root 进程可以触达宿主机，并给出"日常用普通用户 + sudo"的使用建议。v7.2.0 还修复了守护进程 umask 0 和"不读 guest 写入内容、像 LXC 一样询问其 monitor"等安全问题，安全意识远超同类玩具项目。

4. **文档与社区完整度罕见**：14+ 篇文档覆盖安装、内核配置、网络原理（"从零开始讲网络"）、CLI 参考、故障排除，另有文档站、中文 README、Weblate 翻译平台、64 位贡献者、Telegram 讨论组和社区支持机型列表（含现成内核源）。

5. **内核门槛的正面应对**：Android 容器的最大障碍是 stock 内核缺少必要的 kernel config，项目没有回避，而是提供详细的内核配置指南 + 社区机型现成内核清单，把"最难的一步"变成了有据可查的工程问题。

---

## 应用场景

1. **旧手机变家庭服务器**：容器开机自启、App 卸载仍运行，配合 Tailscale 可将闲置 Android 手机改造为低功耗的轻量级家用服务器。

2. **移动开发与实验环境**：在手机上运行完整 Ubuntu/Debian 开发环境，容器内再跑 Docker/Podman 做嵌套实验，随身携带的"口袋 Linux 工作站"。

3. **Android 桌面化探索**：通过 Anland + VirGL/Turnip GPU 加速在手机上跑 KDE Plasma 等 Wayland 桌面，探索 Android 设备的桌面化可能。

4. **网络实验台**：网关模式 + OpenWrt 容器 + macvlan 让手机成为一个可编程路由实验平台，适合学习网络原理。

5. **Linux PC 上的轻量容器**：同一工具链可直接在 Linux 上使用（`sudo droidspaces check` 自检），作为 LXC 的轻量替代或补充。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| **总 Stars** | 3,004 |
| **总 Forks** | 327 |
| **Open Issues** | 5 |
| **Watchers/订阅者** | 15 |
| **贡献者** | 64（核心作者 ravindu644 贡献 1,390 commits） |
| **最新版 APK 下载** | 6,200+（v7.2.0 universal APK） |
| **创建时间** | 2026-02-18 |
| **许可证** | GPL-3.0 |
| **主要语言** | Kotlin / C |
| **Topics** | android, containerization, docker, kernelsu, lxc, namespaces, rooting |

增长节奏：2026 年 2 月创建，10 个月到 3,000+ Stars，平均月增约 300；12 月 4 日首次登上 GitHub Trending。对一个依赖"root + 自编内核"高门槛的极客项目而言，这个增速反映出 Android 真 Linux 需求的真实体量。

---

## 使用门槛与风险

1. **必须 root**：推荐 KernelSU，Magisk/APatch 亦可——决定了受众限于愿意解锁设备的玩家。
2. **内核配置是最大门槛**：多数 stock 内核缺少所需的内核选项，可能需要自编内核或选择社区支持机型。
3. **特权容器非安全沙箱**：官方明确警告不可在容器中运行不受信任的代码，硬件直通和特权模式会进一步削弱隔离。
4. **内核版本要求**：最低 3.10，跑新版 systemd 的发行版需要更高的内核版本。

---

## 总结

Droidspaces 是 Android "真 Linux" 方向目前完成度最高的开源实现：以约 450 KB 的 C 静态二进制实现类 LXC 容器运行时，用 Kotlin App 把复杂的容器操作封装成点按式体验，再以详尽的内核配置文档和社区机型清单正面化解了 Android 容器化最大的生态障碍。它的差异化清晰——原生速度、真 init、可常驻、可嵌套 Docker——避开了 Termux（非完整系统）和 QEMU 虚拟机（性能损耗）两端的局限。3,004 Stars、64 位贡献者、完善的文档站与翻译体系，说明它已从小型个人项目成长为有真实社区的基础设施类工具。对想把 Android 设备当作真正 Linux 机器使用的用户，这是当前最值得关注的项目；GPL-3.0 + 开放内核指南的组合，也为整个 Android 容器生态提供了可复用的参考实现。

## 📋 更新记录

### 更新 1 — 2026年12月5日

**更新原因**：时隔一天再次登上 Trending（第 2 次上榜），单日 +104 Stars，运行时安全修复密集合并。

**最新动态**：
- 安全修复：SELinux 在切换过状态后才回切 enforcing 模式，避免过早强制带来的启动问题；
- 修复 argv[0] 被截断进 64 字节 prog_name 的问题，进程名完整性提升；
- 网关桥接默认值与 list 模式帮助文本修正、-E 环境文件跨启动保留、机型清单文档重组为可搜索列表。

**最新 Star 数据**：

| 指标 | 上次记录 | 最新数据 | 变化 |
|------|----------|----------|------|
| 总 Stars | 2,901 | 3,004 | +103 |
| 总 Forks | 312 | 327 | +15 |
| Open Issues | 5 | 5 | +0 |

**核心变化概要**：
1. Stars 2,901 → 3,004（+103），突破 3,000 里程碑，连续第二日登上 Trending；
2. SELinux enforcing 回切时机修复，容器运行时安全性增强；
3. 机型清单文档重组为可搜索列表，降低「root + 自编内核」高门槛的入门成本。

---

*数据来源：GitHub 仓库 (ravindu644/Droidspaces-OSS) 及 README，分析日期 2026年12月4日 | 最近更新：2026年12月5日*
