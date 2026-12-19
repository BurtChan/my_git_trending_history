# OpenHaystack 项目分析

## 项目名称
**OpenHaystack** — 自建「AirTag」：借助 Apple Find My 网络追踪个人蓝牙设备
- **GitHub**: [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack)
- **许可证**: AGPL-3.0

---

## 项目概述

OpenHaystack 是德国达姆施塔特工业大学（TU Darmstadt）安全移动网络实验室（SEEMOO）开源的框架，让你能打造自己的「AirTag」：只需要一台 Mac 和一块 BBC micro:bit（或其他支持蓝牙低功耗的设备），就能把钥匙扣、背包等物品接入 Apple 庞大的 Find My 查找网络，在全球范围内追踪——无需蜂窝网络覆盖。

这个项目源于对 Apple「离线查找」系统（offline finding）的逆向工程与安全分析。研究团队自 2019 年起系统分析该机制——它是蓝牙广播、公钥密码学和加密位置报告中心数据库的精巧组合——发现了两个漏洞（最严重的位置数据泄露漏洞 CVE-2020-9986 已被 Apple 修复），并发表了完整规格说明与学术论文（PoPETs 2021）。

工作原理：配件设备在 BLE 广播中持续发送椭圆曲线公钥（P-224），附近任何 iPhone 都无法将其与正品 Apple 设备区分；iPhone 获取自身 GPS 位置后用该公钥加密并上传至 Apple 服务器。OpenHaystack 用私钥（存于 Mac 钥匙串）从 Apple 服务器下载并解密位置报告，在地图上显示物品最近位置。位置报告端到端加密，Apple 也无法关联报告与用户身份。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| macOS 追踪应用 | 生成密钥对、管理配件、在地图上显示各物品最近上报位置 |
| 配件固件 | 支持 Nordic nRF51（micro:bit v1）、ESP32、Linux HCI（树莓派 4）等平台 |
| 密钥部署 | 应用内一键 Deploy 烧录固件，或手动复制广播公钥 |
| Find My 网络接入 | 通过 Apple Mail 插件借用特权 API 下载加密位置报告 |
| OpenHaystack Mobile | Flutter 重实现的手机端 App（Android/iOS），需自建 Mac 代理服务器中转 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| macOS 应用 | Swift（要求 macOS 11 Big Sur+） |
| 密码学 | 椭圆曲线 P-224 公私钥对，位置报告端到端加密 |
| 固件 | nRF51 / ESP32 嵌入式固件 + Linux HCI 通用脚本 |
| 移动端 | Flutter（Android/iOS），经 Mac 代理访问 Find My 网络 |
| 特权接入 | Apple Mail 插件（继承 Mail entitlements 调用私有 API） |

---

## 项目亮点

### 逆向工程驱动的学术级实现
OpenHaystack 不是黑盒工具，而是伴随完整规格说明与同行评审论文的研究成果，披露了 Apple 离线查找的工作机制与安全弱点，是隐私/追踪技术研究的重要参照。

### 利用 Find My 网络的「免费全球基础设施」
数以亿计的 iPhone 构成了现成的全球定位众包网络——任何 OpenHaystack 配件广播的公钥都会被附近 iPhone 当作合法 AirTag 中继位置，项目把这一基础设施开放给了自造硬件。

### 硬件成本极低
一块几美元的 ESP32 或 micro:bit 即可成为追踪标签，固件开源可移植到任意 BLE 设备（笔记本、自行车等），自定义空间远超商品化 AirTag。

---

## 应用场景

### 自制物品追踪器
钥匙、背包、行李箱等个人物品的低成本追踪；相对 AirTag 可自由定制形态、供电与广播参数。

### 隐私与安全研究
作为 Find My 网络机制的开放实现，支撑追踪检测、反追踪研究和密码协议分析（项目本身即发现了 CVE-2020-9986）。

### 设备集成定位
将广播固件集成到笔记本、工具箱等自带 BLE 的设备中，实现「用 Apple 网络找我自己的设备」而不依赖 Apple 生态硬件。

---

## Star 数据

| 指标 | 数值 |
|------|------|
| **总 Stars** | 14,716 |
| **总 Forks** | 743 |
| **今日新增 Stars** | +245 |
| **许可证** | AGPL-3.0 |
| **主要语言** | Swift / C（固件） |
| **GitHub Trending** | 首次上榜（2026-12-19，+245/日） |

---

## 总结

OpenHaystack 是 TU Darmstadt 实验室逆向工程 Apple Find My 网络后的开源成果：让几美元的蓝牙设备伪装成 AirTag 接入全球数亿 iPhone 组成的查找网络，配套 macOS 追踪应用、多平台固件与学术论文。它既是极客们自制追踪器的最短路径，也是追踪/隐私安全研究领域的经典参考实现；注意其固件广播固定公钥、自身可被追踪等实验性限制。

---

*数据来源：GitHub 仓库 (seemoo-lab/openhaystack)，2026 年 12 月访问*
*首次分析：见文件头部 | 最近更新：2026 年 12 月 19 日*
