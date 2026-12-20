# PS5 14.00-14.23 Jailbreak Research 项目分析

## 项目名称
**PS5 Firmware 14.00–14.23 Jailbreak Research** — 开源、证据分级（evidence-graded）的 PS5 越狱研究仓库：已在零售版 14.00 固件上实证内核读写
- **GitHub**: [ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research)
- **许可证**: NOASSERTION（自定义许可，主要为研究文档与exploit代码）
- **语言**: JavaScript（WebKit exploit）/ Assembly（payload）

---

## 项目概述

这是一个面向 PlayStation 5 固件 14.00–14.23 的越狱（jailbreak）研究仓库，2026 年 10 月创建，最近因 **14.00 内核读写（Kernel R/W）里程碑 100% 完成**而爆红：2026-12-18 的证据报告显示，完整的 `probe730` 利用链已在零售版 14.00 主机上达成 GPU 物理写入与标志位回读验证（`P730G2 match=1`）、编译 ELF 代码执行（`P730JX CODEEXEC=1`），即「tethered jailbreak（开机需重新引导的半持久越狱）」路径上最难的一步已被真机证明。

仓库的最大特色是**证据分级方法论**：所有结论被严格标注为 [PROVEN]（真机演示）、[ANALYSIS]（设计/反编译但未上机）、[REPORTED]（仅笔记或外部声称）、[CLOSED]（已测试并排除），并配套可复现的「探测—证据」工作流与进度审计文档。这与社区里大量「声称越狱但拿不出证据」的项目形成鲜明对比。

技术上，它走的是经典 WebKit 用户态路径：FontFace UAF 漏洞 foothold（192 字节 ArrayBuffer 稳定回收已释放的 `CSSFontFace`，真机 10 次重启 100% 回收率）→ CSS 样式读取 oracle 实现进程内任意读 → 伪造 vtable 实现 RIP 控制 → ROP 链执行真实系统调用（`shm_open`、`mmap(RWX)`、socket + UDP 数据外带证实）→ 内核 exploit + ELF 加载器。整条链以可运行代码随仓库发布（`arw.js`、`call.js`、`rop.js`、`arena.js`、`boot.js`、`payload.pro…`）。此外还实证了 Fat PS5（CFI-1000 初代机型）支持（两处校准修复，重启后约 3 次尝试内触发）和 14.10 固件的只读内核侦察（KRECON，直接从内核内存读出版本构建串）。

---

## 核心功能

| 模块 | 说明 |
|------|------|
| `exploit/` + `document/en/ps5/` | 完整 WebKit→用户态利用链可运行代码：FontFace UAF 任意读写（arw.js）、原生调用分发（call.js）、ROP 构建器（rop.js）、staging 分配器（arena.js）、侦察与探测（boot.js）、内核 exploit + ELF 加载器（payload） |
| `findings/` | 证据分级研究结论：14.00 内核 R/W 真机报告、14.10 KRECON 结果、状态追踪（STATE/STATUS） |
| `POCs/` | 各阶段 PoC 技术 writeup，保留原始证据等级 |
| Fat PS5 支持 | CFI-1000 初代机型适配：`winner_anchor=43`（堆布局差异）+ `fdAlign` 补偿 |
| 进度审计 | PROGRESS_AUDIT 里程碑追踪，当前 14.00 内核 R/W 100% |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| 用户态入口 | WebKit（PS5 浏览器/userland）漏洞利用，JavaScript |
| 漏洞 | CSSFontFace UAF（192B ArrayBuffer 回收，+0x58/+0x68 活堆指针读回） |
| 任意读 | CSS style-read oracle（读取 `.data.rel.ro` vtable 活函数指针） |
| 控制流 | 伪造 vtable RIP 控制（`CSSFontFaceSet` client vtable slot 植入，存活率 8%→50%） |
| 代码执行 | ROP 链（mmap RWX、socket/sendto UDP 外带、nanosleep）+ Worker 线程劫持（postMessage 重定向返回地址） |
| 内核层 | probe730 集成利用链（GPU 物理写 + flag 回读 + ELF 执行），内核读写实证于零售 14.00 |
| 固件覆盖 | 14.00（内核 R/W 100%）、14.10（只读 KRECON）、目标 14.00–14.23 |

---

## 项目亮点

### 真机实证的内核读写
不是模拟器或理论分析：`P730F hit=1024`、GPU 物理写 `match=1`、`CODEEXEC=1`、`VERDICT 79` 全部在零售 14.00 主机上完成，并附带 2026-12-18 的本地证据报告——这是 PS5 越狱社区近期的标志性进展。

### 证据分级的研究方法论
[PROVEN]/[ANALYSIS]/[REPORTED]/[CLOSED] 四级标注 + 可复现探测工作流 + 进度审计，把硬件安全研究做成了可审计的开放科学，任何后来者都能按证据链复现或推进，这种严谨度在越狱社区罕见。

### 完整利用链随仓库发布
从 UAF foothold 到内核 ELF 加载器的每一环都有可运行代码与技术文档，WebKit 堆整形（确定性 ~4KB 回收）、ROP 系统调用外带等细节对安全研究者是完整的学习路径。

---

## 应用场景

### 主机安全研究
研究现代游戏主机（FreeBSD 内核 + WebKit 用户态）攻击面的完整参考：从浏览器 UAF 到内核 R/W 的全链路真机证据与代码。

### 浏览器漏洞利用学习
WebKit 堆风水、UAF 回收稳定性工程（100% 回收率）、vtable 伪造、ROP 实战等技术在任意 Chromium/WebKit 研究中可直接借鉴。

### 逆向与硬件攻防教学
证据分级 + PoC writeup 的组织方式本身即是优秀的攻防研究范本，适合作为安全课程的高阶案例。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| 总 Stars | 846 |
| 总 Forks | 171 |
| 今日新增 | 42 stars |
| 创建时间 | 2026-10-16 |

---

## 总结

这是 PS5 越狱研究的分水岭式仓库——14.00 固件内核读写已在零售真机 100% 实证，且整条利用链以可运行代码和四级证据标注完整开源，把主机黑客圈惯常的「口头声称」升级成了可审计的开放研究。

---

*数据来源：GitHub 仓库 (ZigZagBoi1/V14.00-v14.23-Research)，2026 年 12 月访问*
