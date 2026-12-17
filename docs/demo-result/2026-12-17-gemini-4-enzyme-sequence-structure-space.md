---
tags: source
time: "2026-12-17 15:48:32"
---

# Exploring enzyme sequence-structure space with Gemini 4

面对一批从头设计的酯酶，Gemini 4 更善于把有活性的候选排到前面。面对难溶的增塑剂 DEHP，研究团队获得了波动更小的测量结果。到了参与光合作用的 Rubisco，团队同时测量了羧化速度和气体特异性，考察酶在更快固定二氧化碳的同时，能否保持对二氧化碳和氧气的分辨能力。

**2026 年 12 月 15 日**，Luca Schulz、Ryan Krueger 等人在 Google Antigravity 博客报告了这三组研究。作者与 Gemini 4 合作，在实验室测试了 **800 多个设计**。三个研究对象的分子量从约 25、34 到 103 千道尔顿（kDa），最后一个由两个相同的蛋白亚基组成。作者用它们逐步考察了简单模型反应、难以稳定测量的污染物水解，以及受多项性能共同约束的固碳反应。[Google 原文与图 1](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/)

## 为什么要同时看序列、结构和功能

酶是一类能加快化学反应的催化剂。对文中的蛋白质酶来说，**序列**是氨基酸的排列次序，**结构**是这条链折叠后各部分在空间里的相对位置，**功能**则要看它实际催化了什么反应、催化得多快。序列上相距很远的氨基酸，折叠后可能聚在一起，形成与反应物接触的活性位点。作者指出，参与催化的原子即使只偏离不到一埃，也可能让反应失效。一埃等于 0.1 纳米。[原文导言](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/)

这也解释了标题里的 *sequence–structure space*。两条序列可以相差几十个氨基酸，却折成相似的三维形状，完成同一种反应。反过来，一个变体即使保持了整体形状，也可能在结合反应物或完成化学转化时损失效率。文章用两个尺度描述一个设计离已知蛋白有多远，再用实测活性判断这种差异的后果。

| 作者比较的对象 | 读数的含义 | 文中的例子 |
| --- | --- | --- |
| 氨基酸序列 | 序列一致性是比对后相同位置所占的比例，数值依赖选来比较的参照 | 一个模型酯酶与最近的天然同源蛋白只有 62% 的序列一致性，仍能以相近速度水解底物 |
| 三维折叠 | TM-score 衡量整体结构相似度，数值越接近 1，两者整体形状越相似 | 一种有活性的从头设计酯酶与最近天然结构的 TM-score 为 0.39，作者据此认为两者缺少明显的整体结构相似性 |
| 反应表现 | 可溶蛋白产量、能否测到反应、单位活性位点的反应速度分别回答不同问题 | 一些 DEHP 酯酶的可溶产量最高达野生型的 2.6 倍，水解活性最好的变体与野生型相当 |

[图 3 · 序列与功能](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context) · [图 4 · 结构与功能](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes) · [图 5 · 产量与活性](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#extending-to-plasticizer-degradation)

## Gemini 4 在三组研究里分别做了什么

**模型酯酶给出了最清楚的能力对照。** 在限制使用蛋白质语言模型、扩散模型和逆折叠模型的实验中，Gemini 仍可利用天然同源序列。6 个紧凑型设计中有 1 个测到与天然近亲相当的活性，另有 24 个较大设计未能获得可溶蛋白。允许使用蛋白质语言模型后，首批 5 个紧凑型设计有 4 个得到活性蛋白。另一次实验考查 Gemini 能否读懂历史数据，给新设计的活性排序。第十轮整批 180 个设计的命中率为 16%，得分最高的约 13% 中有 37.5% 命中。[模型酯酶 · 三个实验的起点、对照与分母](2026-12-17-gemini-4-model-esterase.md)

**DEHP 暴露了测量本身的困难。** 已经能水解 DEHP 的两种酶经过改动后，61 个设计中有 56 个保留活性。换成以前测不到这项功能的酶，38 个设计中仅 3 个测到痕量活性。团队还请 Gemini 排查重复测量不一致的原因。测量的相对波动从 65% 降到 11%，使研究人员更容易辨识微弱的反应信号。[DEHP · 活性、产量和测量精度](2026-12-17-gemini-4-dehp-hydrolysis.md)

**Rubisco 的结果把“能工作”和“工作得更快”分开了。** 第一轮定向变体中，最快者的羧化周转速率为野生型的 1.37 倍。另一组逆折叠设计有 90/93 保留活性，其中入选复测的 33 个设计有 19 个超过野生型。作者还初测了 110 个设计区分 CO₂ 与 O₂ 的能力，在当前精度下，几乎所有受测设计均未检出与野生型的显著差异。这个结果来自细菌酶，文章把作物增产列为长期目标。[细菌 Rubisco · 从初筛到特异性测量](2026-12-17-gemini-4-bacterial-rubisco.md)

## 哪些结果可以归给通用模型

读这篇研究时，最容易混在一起的是 **Gemini 本身能做什么** 和 **由 Gemini 参与的研究能做到什么**。在限制专用模型的实验中，Gemini 可以分析已有序列和生化资料。在开放工具的实验中，蛋白质语言模型提供序列信息，结构预测模型估计三维构象，Gemini 还承担解释失败、评估既有预测指标和排查测量问题等工作。研究团队用实验结果判断这些推测是否成立。不同实验同时改变了候选集合、数据条件和工具权限，无法从几组成功比例中算出一个通用的“Gemini 独立贡献率”。[图 3](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context) · [图 4](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes) · [图 7](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

作者把剩下的难题概括为两项。一项是在缺少专用蛋白质模型时仍能可靠地得到有功能的酶，另一项是让多项性能同时提高。前者在较大的多结构域蛋白上遇到了可溶表达问题，后者在酯酶的速度与效率、Rubisco 的速度与特异性上各有一个具体例子。[The challenge ahead](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#the-challenge-ahead)
