---
tags:
  - evidence
---

# CryoAnalysisBench · 从给定密度图构建原子模型

总览见 [[2026-12-11-cryoanalysisbench]]。本笔记对应论文 §3.2、图 4、§4.3–4.4 及附录 A.4。[论文结果](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=7)

## 任务、输入与输出

30 道题给定已经重建的三维密度图和蛋白质序列。密度图提供空间信号，序列规定每条蛋白质链的残基顺序。Codex 要交付原子坐标模型，确定各条链在哪里、哪些信号对应哪些残基，以及主链和侧链的原子位置。评分用的专家原子模型留在容器外，运行时只能使用题目提供的输入和预设工具。[论文图 2、§3.2、附录 A.2](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

## Codex 如何工作

![密度图和序列经主链定位、序列对应和几何检查，输出原子模型](images/2026-12-11-cryoanalysisbench-atomic-model-building-workflow.svg)

1. **定位主链。** Astra 检查密度中可辨认的结构，为蛋白质主链提出候选路径。论文的 huntingtin–HAP40 案例展示了无 Coot 时的做法，Astra 编写程序寻找可能的 Cα 位置。
2. **对应序列。** 代理判断密度中的各段主链对应序列的哪一段，再处理尚未定位的残基和链间关系。初始主链能够对上形状，序列仍可能错位。
3. **补建并精修。** 代理为已定位的残基补建侧链，反复比较密度拟合和几何质量，保留当前较好的模型。huntingtin–HAP40 的运行记录展示了利用两份半图检查部分修订。
4. **交付坐标。** 代理把最终候选写入输出位置。可用 Coot 的条件还包含配套精修与结构验证工具。论文观察到这些工具改善了几何评分。[论文 §4、图 7–8](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=8)

## 评分

评分同时检查主链、侧链、密度拟合和化学几何。**Cα lDDT** 比较模型和专家存档之间局部的 Cα 原子距离关系，基准的主链分项也计入缺失位置。**Q-score** 衡量密度图在已放置原子周围对该位置的支持。**MolProbity** 类指标检查原子碰撞、主链构象及侧链旋转异构体异常等问题。[论文图 4、附录 A.4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=22)

## 30 道题的结果

| 指标 | 结果 |
| --- | --- |
| 无专用软件时的平均综合分 | Astra **0.76**，Sol **0.44** |
| 建模耗时中位数（§3.2） | Astra **2.5 小时**，Sol **58 分钟** |
| 匹配原子的平均 Q-score 与专家模型之差 | **26/30** 题差值至多 **0.02**，全部 **30** 题差值至多 **0.05** |
| Cα lDDT ≥ 0.85 | OpenAI 报告超过 **80%**，对应这组给定密度图的建模任务 |

Astra 的综合分在 30 题上逐题高于 Sol。「超过 80%」是主链一致性的阈值结果。Q-score 也只统计能与专家模型匹配的原子，模型是否建全还需看覆盖率。[论文 §3.2、图 4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=7) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

## 主链准确度与化学几何

- **Huntingtin–HAP40。** 在无 Coot 的条件下，Astra 的 **Cα lDDT 为 0.95**，clashscore 为 **13.5**，专家为 **15.4**。MolProbity 综合分为 **1.95 对 2.12**，但侧链旋转异构体异常率为 **2.04% 对 0.56%**。同一成品在不同几何指标上可以各有优劣。[论文 §4.3、§5、附录 C](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=12)
- **KSR–MEK–CNK–HYP。** Astra 的 **Cα lDDT 为 0.77**，MolProbity 综合分为 **3.36 对 1.64**，clashscore 约为 **45 对 6.9**。作者追踪中间结果，发现局部密度拟合改善时，原子碰撞反而增加，代理自己的检查未识别这些问题。[论文 §4.4、图 8](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=13)

无 Coot 时，作者报告 Astra 在 **27/30** 题中的化学几何落后于专家存档，常见差距涉及碰撞、主链和侧链构象。提供 Coot 及配套工具后，几何评分改善。工具对照与两个案例共同说明，评估能否交付可用模型时，有必要同时检查局部主链一致性、覆盖率和整原子几何。[论文 §3.2、图 4g、§4](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=7)
