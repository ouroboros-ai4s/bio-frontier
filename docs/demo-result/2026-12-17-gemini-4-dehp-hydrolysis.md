---
tags: source
time: "2026-12-17 15:48:32"
---

# DEHP 水解 · 哪项性能提高了约六倍？

Google 团队报告的三个数字来自同一项研究。**56/61** 个设计保留了水解活性，一些变体的可溶蛋白产量最高达野生型的 **2.6 倍**，重复测量的相对波动则缩小到原来的**约六分之一**。三者分别描述有多少设计仍能工作、能获得多少蛋白、同一个样品反复测量能得到多接近的数值。作者对最高水解活性的描述是“与野生型相当”。[原文图 5A–B](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation) · [[2026-12-17-gemini-4-enzyme-sequence-structure-space|研究总览]]

## 为什么从模型底物换到 DEHP，问题变了？

DEHP 是邻苯二甲酸二（2-乙基己）酯，常用作增塑剂，能污染土壤和水体。酯酶催化其中酯键的水解，水参与反应，使酯键断开。本文测的是这种反应的活性。环境中的 DEHP 能否被完全分解、反应产物是否安全，还需要关于后续产物和实际环境的证据。[Extending to plasticizer degradation](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

前一组模型酯酶有 1,500 多条历史测量记录可供参考，也有容易读出的反应信号。到了 DEHP，已有数据少得多，底物又难溶于水。因此研究人员需要同时弄清两件事。样品之间的读数差别有多少来自酶本身？同一样品重复测量，差别又会有多大？[模型酯酶的历史数据与活性比较](2026-12-17-gemini-4-model-esterase.md)

## 保留已有功能和获得新功能，分别测出了什么？

第一组的起点是两种已经能水解 DEHP 的天然酯酶，文中简称 **QHH** 和 **Q7SIG1**。各自未经改动的天然版本就是野生型（wild type，WT）。第二组从 19 种此前报道未检出 DEHP 水解活性的天然酯酶出发。酶能水解别的酯类，并不保证它对 DEHP 也有可测活性。[原文图 5A 及前后两组实验](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

| 研究问题 | 分母是什么 | 观察到的结果 |
| --- | --- | --- |
| 已有的水解能力能否保留？ | 两个已有活性亲本衍生的 61 个设计 | 56 个保留活性，约 91.8%。表现最好的变体与对应野生型相当 |
| 原来测不到的水解能力能否出现？ | 来自 19 种天然酯酶的 38 个设计 | 3 个测到痕量活性，约占受测设计的 7.9%。作者没有把它们描述为高活性酶 |

第一组里，Gemini 参与提出解释和审查候选，团队还使用了专用模型。第二组更强调 Gemini 的生化推理，结构预测工具 AlphaFold 3 和逆折叠模型 LigandMPNN 只参与候选评分。这两组的亲本、起点和成功标准同时变化。把 91.8% 和 7.9% 直接相减，得不到任何一种工具的独立贡献。[图 5A 与正文](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

**“3 个”指设计数。** 一个天然亲本可以对应多个设计。文章没有在这段中给出三个痕量信号分别属于哪些亲本，因此无法把结果写成“19 个亲本中有 3 个获得了新功能”。“此前未检出”同样取决于当时测量的灵敏度。极弱的既有反应和真正新出现的反应，需要有可比的亲本读数才能区分。

## 可溶蛋白多了，为什么水解速度未必更快？

**可溶产量**描述从一批样品中能得到多少处于可溶状态的蛋白。**单位酶量的催化表现**描述给定量的酶在相同条件下能完成多少反应。产量较高的样品可能含有更多能工作的酶分子，即使每个分子的工作速度完全相同，整份样品也可能产生更多产物。

文中的 2.6 倍是部分变体的最高可溶产量倍数。作者分别报告了产量和活性，也没有说明产量最高与水解最快的是同一个变体。把两项最佳值合在一个设计名下，会把跨样品的结果误写成同一个样品的表现。[图 5A 与正文](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

## 65% 到 11% 怎样改变了对微弱信号的判断？

团队最初发现，同一样品反复测量，读数差别很大。作者推测，DEHP 在水中形成难以均匀分散的液滴，可能让不同样品中实际接触到酶的底物量产生差异。团队把测量记录和实验笔记提供给 Gemini，随后调整了测量流程。图 5B 报告了整套调整前后的重复性，液滴分布是作者提出的解释。[图 5B](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

变异系数（coefficient of variation，CV）是重复读数的标准差除以均值。举例来说，假设两组读数均值恰好都是 100，第一组的标准差为 65，第二组为 11，那么它们的 CV 分别是 65% 和 11%。这个例子只说明比例的含义。文章中作者先对各组重复测量计算 CV，再报告这些 CV 的中位数。

| 重复测量的统计量 | 调整前 | 调整后 |
| --- | ---: | ---: |
| CV 中位数 | 65% | 11% |

按公开的舍入值计算，$65/11≈5.9$。相对波动越大，微弱信号越容易被重复读数的起伏掩盖。CV 降低表明读数更集中，至于测量值与真实值相差多少，还要看系统性偏差。原文没有给出由这两个 CV 换算出的检出限，因此“约六倍”只能用于描述重复测量的相对波动。[图 5B 及其后的测量结果](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)
