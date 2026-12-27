# Gemini DemoLab 项目分析

## 项目名称
**Gemini DemoLab** — Google Gemini 团队官方出品的创意与前端 Agent Skills 库
- **GitHub**: [google-gemini/demolab](https://github.com/google-gemini/demolab)
- **许可证**: Apache-2.0

---

## 项目概述
Gemini DemoLab 是 Gemini 团队维护的官方 Skills 仓库，收录为设计和构建出色应用、Web 界面与交互式演示而打磨的 Agent Skills。Skills 是一种轻量开放的技术：在任务需要时向编码代理注入可复用的工艺知识、设计方向与工作流指导，而不必把所有内容塞进每一条 prompt。

与 Anthropic 的 skills 生态遥相呼应，这是 Google 系对「Agent 技艺库」这一范式的正式回应——仓库创建于 2026 年 10 月，两个多月即积累 11,100+ Stars（今日 +578），反映出 Skills 正成为 AI 编码工具链的标准组件。所有 Skill 均经过团队实测并附盲评数据，这是它与社区拼凑型 skill 集合最大的差异。

---

## 核心功能
| 功能 | 说明 |
|------|------|
| deep-research | 多智能体深度研究：并行派生子代理独立搜索、核验一手来源、综合成带引用的报告 |
| gemini-frontend-design | 前端设计 Skill：针对 Gemini 4 模型的设计癖好调校，覆盖布局、配色、字体、动效 |
| nano-banana-parallax | 滚动驱动的 4K 多平面 2.5D 视差叙事网站，利用 Nano Banana 3 原生透明通道 + sharp RGBA 管线 + Playwright 像素对比 QA |
| research-visuals | deep-research 伴侣 Skill：把已核验的证据转成减法风格图表、剖视图、科学插画（HTML/SVG + Nano Banana 3） |
| 一键安装 | 支持 Vercel skills CLI（`npx skills add`）与多种 AI 编码助手，可装单个 skill 或整套 DemoLab 插件 |

---

## 技术栈
| 组件 | 技术 |
|------|------|
| Skill 载体 | Markdown + Agent Skills 开放规范（agentskills.io） |
| 视觉生成 | Gemini Nano Banana 3（原生图像透明通道） |
| 图像处理 | Node.js + sharp（RGBA 多平面合成） |
| 质量保障 | Playwright 自动化像素对比 QA、WCAG 对比度校验 |
| 可视化 | HTML/SVG 渲染，表格保持原生格式 |

---

## 项目亮点
### 有盲评数据背书的官方 Skill
deep-research 在数百次盲评中，评委超过 90% 偏好其输出；gemini-frontend-design 生成的界面 67% 场景优于无 Skill 版本、75% 优于流行第三方前端 Skill——不是营销话术，而是可复核的评估结论。

### research-visuals 的 97.5% 胜率
40 主题盲评中，deep-research + research-visuals 组合以 78/80 击败单独 deep-research + Mermaid 图（97.5% 胜率），同时 DeepSearchQA 子集准确率保持 5/5、纯文本 prompt 下零多余可视化输出——精确定位「该出图时出图」。

### 2.5D 视差叙事站点的完整管线
nano-banana-parallax 是首个利用 Nano Banana 3 原生透明度的 Skill：前景主体透明抠像 → sharp 多平面合成 → Playwright 自动 QA 检查遮挡与对比度，把原本需要设计师手艺的效果工程化。

---

## 应用场景
### 深度调研报告生成
让编码代理 spawned 并行子代理做主题研究，产出带引用、带配图的长文报告，适合投研、技术选型、行业分析等场景。

### 高质量前端原型
借助 gemini-frontend-design 快速生成符合设计规范的落地页与 Web 应用原型，减少「AI 味」界面的反复返工。

### 产品营销与叙事页面
用视差滚动 + AI 生成的透明层素材构建产品发布页、故事化营销站点，QA 自动化保证质量下限。

---

## Star 数据
| 指标 | 数值 |
|------|------|
| 总 Stars | 11,196 |
| 总 Forks | 690 |
| 今日新增 Stars | 578 |
| Open Issues | 13 |
| 语言 | JavaScript |
| 创建时间 | 2026-10-20 |

---

## 📋 更新记录

### 更新 1 — 2026 年 12 月 25 日（再次登上 Trending，第 2 次上榜）

- 时隔一天再次登上 Trending（第 2 次上榜）：deep-research 技能修复多语言匹配并合并社区 PR（12 月 24 日合入），research-visuals 可视化技能（12 月 18 日）持续吸引关注
- Google 官方 Skill 生态卡位效应显现，与 anthropics/skills、google/skills 共同构成「Agent 技艺库」第一梯队，盲评数据背书成为差异化卖点

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 8,896 | 9,240 | +344 |
| 总 Forks | 565 | 584 | +19 |
| Open Issues | 9 | 7 | −2 |

---

### 更新 2 — 2026 年 12 月 26 日（连续第 3 天在榜，第 3 次上榜）

- 连续第 3 天在榜（第 3 次上榜）：deep-research 多语言匹配修复 PR 已合并主线（12 月 24 日），社区贡献持续进入官方仓库
- research-visuals 可视化技能热度延续，「盲评数据背书」的差异化定位继续吸引 Agent Skills 生态关注

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 9,240 | 9,946 | +706 |
| 总 Forks | 584 | 625 | +41 |
| Open Issues | 7 | 10 | +3 |

### 更新 3 — 2026 年 12 月 27 日（连续第 4 天在榜，第 4 次上榜）

- 连续第 4 天在榜（第 4 次上榜）：仓库自 12 月 24 日后无新提交，本轮增长由 Skills 生态关注自然驱动
- deep-research 多语言匹配与 research-visuals 可视化仍是两大明星 Skill，官方「盲评数据」背书定位继续吸量

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 9,946 | 10,618 | +672 |
| 总 Forks | 625 | 657 | +32 |
| Open Issues | 10 | 12 | +2 |

### 更新 4 — 2026 年 12 月 28 日（连续第 5 天在榜，第 5 次上榜）

- 连续第 5 天在榜（第 5 次上榜）：deep-research 用户语言匹配修复 PR（#12）已于 12 月 24 日合入主线，社区贡献持续进入官方仓库
- research-visuals 可视化技能热度延续，官方「盲评数据」背书定位继续吸引 Agent Skills 生态关注

| 指标 | 上次记录 | 最新数据 | 变化 |
| --- | --- | --- | --- |
| 总 Stars | 10,618 | 11,196 | +578 |
| 总 Forks | 657 | 690 | +33 |
| Open Issues | 12 | 13 | +1 |


---

## 总结
Gemini 团队官方出品的 Skills 生态卡位之作：把「教代理做事」的工艺知识产品化，并以罕见的盲评数据证明 Skill 对模型输出的实质增益，是观察 Agent Skills 标准化趋势的风向标。

---

*数据来源：GitHub 仓库 (google-gemini/demolab)，2026 年 12 月访问*
*首次分析：2026 年 12 月 24 日 | 最近更新：2026 年 12 月 28 日*
