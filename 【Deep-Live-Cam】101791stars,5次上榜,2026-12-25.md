# Deep-Live-Cam 项目分析

> **仅需一张照片即可实现实时换脸和一键视频深度伪造** — 最流行的开源实时人脸替换工具，三步操作即可开启摄像头直播换脸。

- **GitHub**: [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)
- **官网**: [deeplivecam.net](https://deeplivecam.net/)
- **语言**: Python
- **Stars**: 101,791 | **Forks**: 14,834
- **许可证**: AGPL-3.0（GNU Affero General Public License v3.0）
- **作者**: hacksider（基于 s0md3v 的原始代码）

---

## 项目定位

Deep-Live-Cam 是目前**最流行的开源实时人脸替换（deepfake）工具**，100k+ Stars。它将复杂的深度学习换脸技术简化为图形界面操作，用户只需一张源人脸照片，即可在实时摄像头画面或视频中完成人脸替换，整个过程仅需三步点击。

---

## 解决什么问题

传统的深度伪造（deepfake）技术门槛极高，需要：
- 收集大量训练数据
- 训练定制化模型（数小时甚至数天）
- 配置复杂的推理管线
- 处理视频帧同步、音频对齐等细节

Deep-Live-Cam 将这一切简化为：
1. 选择一张人脸照片
2. 选择摄像头
3. 点击 "Live" 按钮

即可实现实时换脸，无需训练、无需编程知识。

---

## 核心功能

| 功能 | 说明 |
|------|------|
| **实时换脸** | 通过摄像头实时将源人脸替换到目标人脸上，延迟极低 |
| **图片/视频换脸** | 对静态图片或视频文件进行人脸替换，输出保存为新文件 |
| **嘴巴遮罩（Mouth Mask）** | 保留原始嘴部动作，确保面部表情准确还原 |
| **多人脸映射（Face Mapping）** | 在同一画面中对多个目标分别映射不同的人脸 |
| **多人脸模式（Many Faces）** | 将同一张人脸应用到画面中的所有检测到的人脸上 |
| **电影实时换脸** | 在实时播放的电影/视频中替换任意角色的脸 |
| **直播表演** | 支持 OBS 等工具捕获，用于直播秀场和在线表演 |
| **表情包制作** | 快速生成病毒式传播的搞笑表情包和短视频 |
| **视频编码器选择** | 支持 libx264、libx265、libvpx-vp9 等编码器 |
| **画质调节** | 可调节输出视频质量（0-51 级） |
| **多 GPU 加速** | 支持 NVIDIA CUDA、AMD DirectML、Apple CoreML、Intel OpenVINO |
| **内容安全检查** | 内置检查机制，自动拒绝处理裸露、暴力等不当内容 |

---

## 技术栈

| 组件 | 技术 |
|------|------|
| **核心语言** | Python（99.96%） |
| **人脸检测与识别** | InsightFace（deepinsight 开源库） |
| **人脸交换模型** | inswapper_128_fp16.onnx |
| **人脸增强模型** | GFPGANv1.4（TencentARC） |
| **推理框架** | ONNX Runtime（支持 CPU / CUDA / DirectML / CoreML / OpenVINO） |
| **深度学习框架** | PyTorch（torch / torchvision / torchaudio） |
| **视频处理** | FFmpeg |
| **图像处理** | OpenCV |
| **GUI** | tkinter（Python 内置图形界面） |
| **模型托管** | Hugging Face |

---

## 安装与使用

### 快速安装

```bash
# 克隆仓库
git clone https://github.com/hacksider/Deep-Live-Cam.git
cd Deep-Live-Cam

# 创建虚拟环境并安装依赖
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Linux/macOS
pip install -r requirements.txt

# 下载模型文件（GFPGANv1.4 和 inswapper_128_fp16.onnx）放入 models 目录

# 运行（CPU 模式）
python run.py
```

### GPU 加速

```bash
# NVIDIA CUDA
pip install onnxruntime-gpu==1.21.0
python run.py --execution-provider cuda

# Windows DirectML（AMD/Intel）
pip install onnxruntime-directml==1.21.0
python run.py --execution-provider directml

# Apple Silicon CoreML
pip install onnxruntime-silicon==1.13.1
python3.10 run.py --execution-provider coreml

# Intel OpenVINO
pip install onnxruntime-openvino==1.21.0
python run.py --execution-provider openvino
```

### 命令行参数

```bash
python run.py \
  -s source.jpg \              # 源人脸图片
  -t target.mp4 \              # 目标视频/图片
  -o output/ \                 # 输出路径
  --many-faces \               # 处理所有人脸
  --mouth-mask \               # 启用嘴巴遮罩
  --keep-fps \                 # 保持原始帧率
  --keep-audio \               # 保留原始音频
  --execution-provider cuda    # 指定执行提供者
```

---

## 使用场景

| 场景 | 说明 |
|------|------|
| **影视创作** | 艺术家为自定义角色制作动画，快速原型化角色设计 |
| **服装设计** | 使用虚拟模特展示服装效果，降低拍摄成本 |
| **直播娱乐** | 在 Omegle、Twitch 等平台进行趣味互动（如 IShowSpeed 的直播效果） |
| **内容创作** | 制作搞笑表情包、短视频，用于社交媒体传播 |
| **电影体验** | 用自己喜欢的面孔实时替换电影角色，创造个性化观影体验 |
| **直播演出** | 在线表演和节目中实时切换人脸，增加戏剧效果 |
| **教育与演示** | 演示 AI 深度伪造技术的原理和影响，提高公众安全意识 |

---

## 媒体报道

该项目因其极低的使用门槛和出色的效果引发了广泛关注：

- **Ars Technica** — "Deep-Live-Cam goes viral, allowing anyone to become a digital doppelganger"
- **Yahoo!** — "OK, this viral AI live stream software is truly terrifying"
- **CNN Brasil** — "AI can clone faces on webcam; understand how it works"
- **PetaPixel** — "Deepfake AI Tool Lets You Become Anyone in a Video Call With Single Photo"
- **TechLinked (Linus Tech Tips)** — "They do a pretty good job matching poses, expression and even the lighting"
- **TrendMicro** — "AI vs AI: DeepFakes and eKYC"

---

## 伦理与安全

项目内置了多项安全机制：

- **内容审查**：自动检测并拒绝处理裸露、暴力、战争等敏感内容
- **使用声明**：要求用户在使用真实人物面孔时获得本人同意
- **标注要求**：分享 deepfake 内容时必须明确标注
- **法律合规**：保留在法律要求时关闭项目或添加水印的权利
- **AGPL-3.0 许可证**：确保所有衍生作品保持开源

---

## 项目亮点

- 100k+ Stars，GitHub 上最热门的 deepfake 开源项目
- 无需训练，单张照片即可实时换脸
- 支持多种硬件加速方案（NVIDIA / AMD / Apple Silicon / Intel）
- 内置安全检查机制，防止滥用
- 提供 Windows / macOS / Linux 全平台预编译版本
- 活跃的社区贡献（400+ watchers，众多贡献者）

--

## 📋 更新记录

---

### 更新 1 — 2026 年 12 月 22 日（时隔 256 天再次登上 Trending，第 2 次上榜）

时隔逾八个月重返 Trending，Star 总量在本周期内突破 10 万大关。

- **Star 突破 10 万**：75,468 → 100,291（+24,823），仍是 AI 换脸/deepfake 方向 Star 数最高的开源项目之一
- Forks 从 10,980 增至 14,724（+3,744），社区活跃度持续高位
- 本次在榜单日新增 +412，热度稳定

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 75,468 | 100,291 | +24,823 |
| 总 Forks | 10,980 | 14,724 | +3,744 |

**核心变化概要**：

1. Star 总量从 7.5 万量级跨越至 10 万量级（+24,823），跻身 GitHub 十万 Star 项目行列
2. Forks 同步增长 +3,744，二次创作与本地部署需求旺盛
3. 自 2023 年 9 月开源以来持续霸榜换脸赛道，本次回归印证长尾热度

-
---

### 更新 2 — 2026 年 12 月 23 日（连续第二天在榜）

连续第二天登上 GitHub Trending，Star 总量在 10 万量级继续攀升，仍是 AI 换脸/deepfake 方向 Star 数最高的开源项目之一。

- **Star 持续增长**：100,291 → 100,809（+518）
- Forks 从 14,724 增至 14,750（+26），本地部署与二次创作需求稳定
- 近期更新：README 版本号升至 2.9，新增额头融合（forehead blending）与紧凑 Simple 视图，NVIDIA 运行时对齐 Ultimate Style CUDA 13.2
- 本次在榜单日新增 +417

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 100,291 | 100,809 | +518 |
| 总 Forks | 14,724 | 14,750 | +26 |


## 一句话总结

> Deep-Live-Cam 是**最流行的开源实时人脸替换工具**，100k+ Stars，用 Python 编写，仅需一张照片即可实现实时摄像头换脸和视频深度伪造，支持 NVIDIA / AMD / Apple Silicon 多种 GPU 加速，内置内容安全检查，是 AI 换脸领域入门和创作的事实标准工具。


### 更新 3 — 2026 年 12 月 24 日（连续第三天在榜）

连续第三天登上 GitHub Trending（第 4 次上榜），Star 总量在 10 万量级继续攀升，仍是 AI 换脸/deepfake 方向 Star 数最高的开源项目之一。

- **Star 持续增长**：100,809 → 101,384（+575）
- Forks 从 14,750 增至 14,806（+56），本地部署与二次创作需求稳定
- 2.9 Ultimate（12 月 14 日发布）热度延续：额头融合、紧凑 Simple 视图与 NVIDIA 运行时 CUDA 13.2 对齐；代码库近十日无新增提交，本轮增长由既有版本传播驱动
- 本次在榜单日新增 +858（trending 快照口径），API 口径净增 +575

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 100,809 | 101,384 | +575 |
| 总 Forks | 14,750 | 14,806 | +56 |

---

### 更新 4 — 2026 年 12 月 25 日（连续第四天在榜）

- 连续第四天在榜，Stars 站稳 101,000 上方继续上行；本轮增长主要由 2.9 Ultimate（12 月 14 日发布，新增 AlphaFace 256、异步换脸、DLSS 帧生成等）的传播惯性驱动，代码库近十日无新增提交
- 榜单快照口径今日新增 +447，API 口径净增 +407
- deepfake 伦理争议与媒体曝光持续带来自然流量，检测与溯源议题讨论度未减

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 101,384 | 101,791 | +407 |
| 总 Forks | 14,806 | 14,834 | +28 |

---

*数据来源：GitHub 仓库 (hacksider/Deep-Live-Cam)，2026 年 12 月访问*
*首次分析：2026 年 4 月 10 日 | 最近更新：2026 年 12 月 25 日*
