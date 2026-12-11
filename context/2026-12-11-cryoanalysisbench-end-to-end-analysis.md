---
tags:
  - evidence
---

# CryoAnalysisBench · 端到端分析

总览见 [[2026-12-11-cryoanalysisbench]]。 OpenAI 将 100 道题中的 **10 道**归为端到端任务，起点是原始显微镜影片，终点是原子模型。论文附录也把同时交付密度图与原子模型列为一种任务形式。[OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/) · [论文附录 A](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19)

## 任务、输入与输出

| 项目 | 内容 |
| --- | --- |
| 起始输入 | 原始显微镜影片、任务指令，以及题目提供的采集信息、序列或其他背景。论文未逐题列出这组输入的完整文件清单。 |
| 中间结果 | 从这批影片重建的三维密度图。对模型构建而言，这张图同时是下一阶段的输入。 |
| 最终交付 | 三维密度图和与其对应的原子坐标模型。论文将半图和掩膜列入密度图类任务的通用交付项。 |

这类题把分析的两个阶段连在同一次运行里。代理先从大量二维图像恢复三维信号，再根据自己恢复的信号定位主链和侧链。上游图中的模糊、漏失或结构错误会传到下游模型。给定专家密度图的单独建模实验固定了上游输入，两者因此测量不同的能力。[论文 §1、图 2、附录 A](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19)

## Codex 工作流程示意

![原始影片重建为密度图，密度图用于构建原子模型，两项共同交付](images/2026-12-11-cryoanalysisbench-end-to-end-analysis-workflow.svg)

1. **读取题目与交付要求。** Codex 在隔离容器中检查影片、提供的背景与可用工具，在临时目录里处理数据。
2. **从影片重建密度图。** 代理整理图像、分析颗粒并迭代三维重建。密度图的内部一致性、解释性和局部清晰度决定它能支持哪些建模判断。[[2026-12-11-cryoanalysisbench-map-reconstruction]]
3. **用重建图构建原子模型。** 代理在密度图中定位链和残基，构建原子坐标并检查密度拟合、覆盖和几何。判断某段链能否可靠定位时，代理依赖的是这次运行所重建的图。[[2026-12-11-cryoanalysisbench-atomic-model-building]]
4. **交付图与模型。** 两份产物对应同一题。附录规定代理在输出位置维护当前最好的成果，评测结束后才按参照评分。[论文 §1、附录 A.2](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19)

以上是根据题目起终点与两个子流程画出的示意。论文公开的 20S 蛋白酶体轨迹展示了影片到密度图，huntingtin–HAP40 轨迹则从给定密度图开始，两例各自展示了其中一段。[论文 §4.1、§4.3](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=9)

## 评分与结果

密度图可用附录 A.3 的指标检查信号与参照结构，原子模型可用附录 A.4 的指标检查坐标、密度拟合和几何。我未找到这 10 题单独的评分权重、逐题双产物结果或总体成功率。论文讨论部分的判断是部分端到端流程已在现有代理能力范围内。[论文 §5、附录 A.3–A.4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=14)
