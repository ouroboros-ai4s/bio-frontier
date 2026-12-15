---
tags:
  - evidence
---

# Gamow 铁死亡筛查 · GRETA 如何缩小候选范围

总览见 [[2026-12-15-gamow-ferroptosis-closed-loop-screen]]。本篇对应 Gamow Labs 研究文章的候选来源及实验设计，重点是 **2,371 个转录组扰动怎样变成这次两块板上的名单**。[主实验报告](https://gamowlabs.com/verifiable-sim-to-real-ferroptosis-rollout#) · [GRETA 图谱原文](https://gamowlabs.com/greta-finding-new-uses-for-old-drugs)

## GRETA 提供了什么

GRETA 是 Gamow 的 Global Reporter on Transcript Abundance 转录组筛查平台。此前公司在 IMR-90 人肺成纤维细胞中测量了 **2,371 种小分子对 13,577 个基因表达的影响**。11 月 GRETA 文章称，这项筛查包括 14 块 384 孔板、5,077 份转录组，成本低于 20,000 美元。对照原始 RNA-seq 时，公司报告未处理样本相关系数为 0.81。

铁死亡自动实验复用了这份测量图谱。也就是说，候选筛选所用的细胞反应是既有实验数据。AI 辅助打分重新排序并选择后续实验对象，后续 CTG 实验才是对候选造成的细胞表型作新测量。这两个环节应分开记录。[GRETA 数据来源和成本数据](https://gamowlabs.com/greta-finding-new-uses-for-old-drugs)

## 诱导剂名单

公司称在解密化合物身份之前，按六个死亡和氧化应激维度对整个化合物库作盲选，评分轴以 RSL3 与 staurosporine 的反应为参照。最终选出 **10 个候选诱导剂**：

| 候选 | 备注 |
| --- | --- |
| YM155 | 最后保留的候选之一 |
| digoxin、ouabain | 校正后信号分别边缘、未通过所列板内检查 |
| celastrol | 发光读数可随 ATP 急升而上升，并非 Fer-1 救援 |
| auranofin、panobinostat、ganetespib、daunorubicin、AUY922、RAF265 | 其他候选诱导剂 |

每个候选走七档剂量，范围为 **9.93–0.01 μM**，并比较单药与加 Fer-1 条件。RSL3 与 erastin 作已知铁死亡诱导剂对照，另有 staurosporine 控制孔。化合物库里存在每个候选的若干剂量、加救援剂与否，以及对照孔。因此“14 个候选”表示入板的候选化合物数，不是可直接理解为仅有 14 个实验孔或模型给出的 14 个独立发现。

## 保护剂名单

保护剂板从 **59 个参考保护剂**和与 RSL3 反向的表达特征筛选中，选出 dabrafenib、macitentan、LY2874455 和 palovarotene 四个候选。在已知铁死亡诱导剂 RSL3 挑战下测试候选能否救援。报告给出的保护剂板 Z′ 为 0.729，表示这次板上阳性与阴性对照有较好的分离度；四个候选在这次条件下均未产生可重复救援。它说明实验按发布者的对照有可测动态范围，不表示每个候选都得到机制完整的阴性确认。

## “盲选”与 AI 能力的边界

发布称在揭示化合物身份之前排序候选，描述了选择时的信息次序。可访问材料没有完整公开六条特征轴的算法、阈值、全部候选排序或同预算随机与专业基线，因此“AI 命中 YM155”不能仅凭这次结果解释成 AI 已发现新的普遍铁死亡机制。

已有文献曾在其他癌症细胞背景中研究 YM155 与铁死亡相关的氧化应激或联合用药表型。该背景由 Gamow 原文引用。当前可支持的增量是，YM155 在这份既有 GRETA 转录图谱所筛出的 IMR-90 方案中进入新实验，并出现值得跟进的 Fer-1 可救援信号。[Gamow 文章所引文献与实验设计](https://gamowlabs.com/verifiable-sim-to-real-ferroptosis-rollout)

本次实验将已测转录组作为搜索底稿。报告显示 AI 提议被物理约束筛选后送进真实流程，但没有展示仅靠这批实验反馈更新系统后，在预先留出的新化合物或独立筛查中胜过未更新版本。
