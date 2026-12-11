---
tags:
  - benchmark
---

# CryoAnalysisBench

Ligo Biosciences 与 OpenAI 于 **2026-12-10** 发布 CryoAnalysisBench，评估 GPT‑6.2 Astra 和 Sol 能否自主完成冷冻电镜（cryo-EM）数据分析。作者把已有的实验数据交给代理，再用专家存档的密度图或原子模型评分。论文报告的成功案例涉及两种不同的交付物：从显微镜影片得到三维密度图，以及从给定的密度图得到原子坐标。[论文 PDF](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=1) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

> For each task, the agent is given an instruction with the required deliverables and starting data.
>
> 每道任务都向代理提供一份指令，说明所需交付物，并给出起始数据。

## 任务设计

| 任务 | 数量 | 输入与交付物 |
| --- | ---: | --- |
| [密度图重建](2026-12-11-cryoanalysisbench-map-reconstruction.md) | 50 | 根据显微镜原始影片重建三维密度图 |
| [原子模型构建](2026-12-11-cryoanalysisbench-atomic-model-building.md) | 30 | 根据给定密度图和序列构建原子坐标模型 |
| [端到端分析](2026-12-11-cryoanalysisbench-end-to-end-analysis.md) | 10 | 从原始影片开始，交付密度图和原子模型 |
| [局部分辨率改善](2026-12-11-cryoanalysisbench-local-resolution-improvement.md) | 10 | 针对指定区域交付改善后的密度图 |

代理运行在标准 Codex 环境的隔离容器中，仅能通过模型 API 联网。每题预设计算资源、可用软件及科学背景或提示。对照实验改变了 RELION 或 Coot 等专用软件的可用性，代理仍可使用通用科学计算库并运行自己编写的代码。样本覆盖不同质量、对称性和组成的复合物，专家存档分辨率介于 **1.54–10.5 Å**。论文指出，明显存在组成或构象异质性的复合物尚未纳入评估。[论文 §3、图 2、§5、附录 A.1–A.2](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=3) · [四类任务的数量](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

## 评分

评分器在运行结束后把提交物与专家参照对齐，按任务汇总为 **0–1 的综合分（reward）**。密度图评分涵盖整体、局部和方向分辨率，以及全局和局部结构与参照的一致性，权重随任务而变。原子模型评分涵盖重原子定位、主链一致性、密度拟合和化学几何，部分分项会给缺失原子零分。端到端题要求交付图和模型，局部改善题关注指定区域。论文附录提供了两套评分细则，主文没有逐题列出这两组的汇总权重。[论文附录 A.2–A.4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19)

## 四类任务的结果

- **从原始影片重建密度图。** Astra 的平均综合分为 **0.47**，Sol 为 **0.40**。在 30 题 RELION 对照中，Astra 无 RELION 时平均用时 **4.4 小时**，可用 RELION 时为 **8.8 小时**。论文仍报告超过六成任务的 Astra 输出与存档图几乎或完全不相似。详见 [[2026-12-11-cryoanalysisbench-map-reconstruction]]。[论文 §3.1、图 3](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=5)
- **从给定密度图构建原子模型。** 30 题上，Astra 与 Sol 的平均综合分分别为 **0.76**、**0.44**。Astra 的主链定位和密度拟合较强，化学几何更不稳定。提供 Coot 及配套工具后，几何质量有所改善。详见 [[2026-12-11-cryoanalysisbench-atomic-model-building]]。[论文 §3.2、图 4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=7)

- **端到端分析。** 10 题要求在同一次运行中从原始影片做到原子模型。论文讨论部分称部分端到端流程已在代理能力范围内，主文未单列这 10 题的总体成功率。详见 [[2026-12-11-cryoanalysisbench-end-to-end-analysis]]。[论文 §5](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=14) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
- **局部分辨率改善。** 10 题把目标限定在指定区域。附录说明了局部分辨率和局部结构一致性的评估方法，主文未单列这 10 题的改善幅度或总体成功率。详见 [[2026-12-11-cryoanalysisbench-local-resolution-improvement]]。[论文附录 A.3.3–A.3.4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=21) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
