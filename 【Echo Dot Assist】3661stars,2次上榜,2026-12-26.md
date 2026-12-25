# Echo Dot Assist 项目分析

## 项目名称
**Echo Dot Assist** — 把旧款 Amazon Echo 改造成 Home Assistant 语音卫星，彻底摆脱 Alexa 云
- **GitHub**: [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)
- **许可证**: MIT

---

## 项目概述
Echo Dot Assist 解决一个具体痛点：家里积压的旧款 Echo 音箱硬件素质不错（亚马逊的麦克风阵列与唤醒词引擎至今领先），但大脑被锁死在 Alexa 云端。项目的做法是「只赶走 Alexa」——保留 Echo 原本的音频前端与远场拾音能力，在其上运行 `hassmic` 小型守护进程，让音箱以 ESPHome 设备的身份接入 Home Assistant，无需 YAML、无需加载项。

刷入方式基于 R0rt1z2 的 MediaTek 芯片漏洞链（amonet/kamakiri/kaeru bootloader payload），解锁与 root 按作者要求必须手动执行（脚本只引导到 XDA 教程并验证设备状态），项目提供 per-model 的固件匹配表与引导式安装。

作者坦诚标注项目「Vibecoded, unaudited」——代码由 AI（Claude）与作者对话写成，仅在每种型号各一台真机上验证过，风险自担。这种诚实在硬件改造项目里少见，也与其爆发式传播（单日 +308）形成有趣对照。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| Alexa 全替换 | hassmic 守护进程以 ESPHome 设备接入 Home Assistant Assist，语音助手本地化 |
| 保留远场拾音 | 亚马逊麦克风处理与唤醒词引擎原样保留，跨房间/跨音乐唤醒能力不变 |
| 自定义唤醒词 | 支持任意 microWakeWord/openWakeWord 模型 |
| 最近设备应答 | 多音箱场景由本地网络裁决（原为云端裁决） |
| Drop In 本地化 | Echo 间通话走家庭网络而非亚马逊云 |
| 蓝牙增强 | 手机免提交话（蓝牙）、HiFi 编解码（AAC/aptX/aptX HD）、HA 蓝牙代理 |
| 音乐多房间 | 经 Music Assistant（Sendspin）实现，替代亚马逊音箱组 |
| HA 实体化 | 按键/灯环/勿扰/EQ 全部变成 Home Assistant 实体与自动化事件，灯环动画可自绘 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| 设备端 | per-model 定制固件（如 donut 仅 Fire OS 6574.1），bootloader 解锁 + boot root |
| 解锁链 | R0rt1z2 的 amonet/kamakiri/saiyaku 漏洞 + kaeru payload + TWRP 移植 |
| 守护进程 | hassmic（ESPHome 协议接入 Home Assistant） |
| 唤醒词 | microWakeWord / openWakeWord |
| 音乐 | Music Assistant（Sendspin 协议） |
| 支持型号 | Echo Dot 2/3、Echo 2、Echo Show 5/8 一二代、Echo Input 共 8 型 ✅，Dot 4/5、Echo 4 共 3 型 🚧 手动 |

---

## 项目亮点
### 保留亚马逊最强的部分
大多数「去亚马逊化」项目连音频前端一起换掉，远场拾音质量骤降；本项目精准切分——只换大脑不换耳朵，改造后体验不降级。

### 极度诚实的工程文档
每个型号标注「仅在一台真机验证过」、变砖风险、防火墙误配置风险，AI 生成代码也如实披露。README 的风险声明本身就是一份很好的硬件改造安全清单。

### 完整的可撤销路径
提供 Undo 章节，说明如何恢复原厂状态——改造类项目极少认真处理「反悔」场景。

---

## 应用场景
### 旧 Echo 的本地智能家居复活
家里吃灰的 Echo Dot 2/3、初代 Show 改造成 Home Assistant 语音入口，数据不出家门。

### 隐私敏感家庭的语音助手
唤醒词、应答裁决、Drop In 全部本地化，可配合防火墙规则把亚马逊云彻底挡在外面。

### HA 发烧友的蓝牙/音频扩展
旧音箱变成 HA 蓝牙代理、aptX HD 手机音箱、Music Assistant 多房间成员，榨干硬件残值。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 3,661 |
| 总 Forks | 335 |
| 今日新增 Stars | 293 |
| Open Issues | 136 |
| 语言 | Shell/Python |
| 创建时间 | 2025 |

## 📋 更新记录

### 更新 1 — 2026 年 12 月 26 日（再次登上 Trending，第 2 次上榜）

**更新原因**：连续第二日登上 GitHub Trending，Stars 3,501 → 3,661（+160），Zigbee 与固件修复高频合入。

- Zigbee 网络密钥帧格式对齐其他 coordinator 实现（#427，12/25），未加密 rejoin 亦可应答
- 卡死入网与 link key 修复（#426/#389，12/24）、Dot 5 LED 管理器重启兜底（#424）
- Show 8 光照传感器读数平滑去抖，社区反馈快速落地

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 3,501 | 3,661 | +160 |
| 总 Forks | 324 | 335 | +11 |

**核心变化概要**：

1. Zigbee 栈密集修复：网络密钥帧、卡死入网、key-load key 下的 link key 三连补丁
2. 硬件覆盖扩展：Dot 5 LED 管理器异常自恢复，Show 8 传感器读数平滑
3. beta 版高频发布（12/23–12/25 每日一版），本地优先智能家居替代方案热度不减

---

## 总结
「留耳朵、换大脑」的精准改造思路 + 全 Home Assistant 实体化 + 少见的诚实风险文档，让堆积的旧 Echo 硬件在本地智能家居里重获新生，是自托管社区近期最实用的硬件项目之一。

---

*数据来源：GitHub 仓库 (Gamer92000/echo-dot-assist)，2026 年 12 月访问*
*首次分析：2026 年 12 月 | 最近更新：2026 年 12 月 26 日*
