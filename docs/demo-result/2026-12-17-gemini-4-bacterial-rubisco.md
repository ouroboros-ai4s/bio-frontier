---
tags: source
time: "2026-12-17 15:48:32"
---

# 细菌 Rubisco · 快了 37% 的酶，还能分清 CO₂ 和 O₂ 吗？

Google 团队报告的最高值来自第一轮 224 个定向变体。**最快变体每个活性位点的羧化周转速率达到参照野生型的 1.37 倍**。作者还初步测量了 110 个设计的气体特异性，包括速度最快的变体。在现有测量精度下，几乎所有受测设计与野生型的特异性差异都没有达到统计显著水平。[原文图 6–7](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco) · [[2026-12-17-gemini-4-enzyme-sequence-structure-space|研究总览]]

## 为什么固定 CO₂ 的速度和气体特异性要一起看？

Rubisco 的全名是核酮糖-1,5-二磷酸羧化酶／加氧酶。名称里的两种反应共用同一种底物，核酮糖-1,5-二磷酸（RuBP）。发生**羧化**时，酶把 CO₂ 中的碳引入有机分子。发生**加氧**时，O₂ 参与竞争，植物随后需要通过光呼吸处理一部分产物，这会消耗能量，也会释放一部分已经固定的碳。

**羧化周转数**描述底物充足时，每个有效活性位点单位时间内能完成多少次羧化。**CO₂/O₂ 特异性**则描述酶在两种气体之间的相对偏好，通常表示为羧化与加氧两种催化效率的比值。即使羧化速度变快，如果加氧反应也更容易发生，植物最终能多保留多少碳仍有疑问。[图 6A](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

图 6A 将天然 Rubisco 的羧化速度和特异性画在两个坐标轴上。对某个天然酶，如果已经找不到另一个天然酶能在一项上更好、另一项上至少持平，它就处于这批观测的**帕累托前沿**。作者关心的是，天然酶中很少见到的“又快、又善于分辨 CO₂”究竟受化学机制限制，还是已有样本只覆盖了部分可能性。超过一个参照野生型，只给出了相对于该点的变化。要判断是否越过整条前沿，需要知道同一变体在两个坐标上的位置。[图 6A 与研究问题](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

## 图 7 的 701、336、110 各自数了什么？

研究对象是红螺菌 *Rhodospirillum rubrum* 的 II 型 Rubisco。它由两个相同的大亚基组成，文中把它的野生型（WT）作为统一参照，记作 1.00 倍。即使某个设计来自另一个细菌谱系，文中列出的相对周转速率也以这个参照为准。[图 6B、图 7](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

| 材料 | 统计对象 | 数字能说明什么 |
| --- | --- | --- |
| 图 7A | 701 个工程化 II 型 Rubisco 的序列变化图 | 每条序列和参照野生型相差多少，初筛时有没有活性 |
| 图 7B | 全部设计的羧化初筛 | 样品相对配对野生型的羧化信号，哪些样品入选复测 |
| 图 7C | 入选复测的 336 个设计 | 经活性位点数量校正后，每个位点的相对羧化周转速率 |
| 正文特异性初测 | 110 个设计，活性范围为野生型的 0.34–1.37 倍 | 在当前精度下，哪些设计的气体偏好与野生型有可检出的差异 |

**为什么还要复测？** 假设两份样品单位时间分别固定 100 和 120 份 CO₂，后一份的有效活性位点也刚好多 20%，那么每个位点的速度比就是 $1.20/1.20=1.00$。蛋白表达量、折叠和组装情况都可能改变样品中有效位点的数量。作者在图 7C 借助能与已活化位点按一比一关系结合的分子估计有效位点数，再比较单位位点的周转速率。因此，图 7B 上初筛信号较高的样品未必在图 7C 排名前列。[图 7B–C 图注](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

## 1.37 倍、97% 与 47% 来自三组不同的设计

**定向变体的最高速度出现在第一轮。** 第一轮 224 个设计有 89% 测到活性，最高周转速率达到 WT 的 1.37 倍。第二轮 180 个设计中有 152 个有活性，约 84.4%，最高为 WT 的 1.24 倍。后续一轮产生了许多仍能工作的变体，但两轮最高值本身既不能代表典型变体，也不能说明平均表现提高了多少。[图 6 后的两轮结果](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

**逆折叠组的 97% 是活性保留率。** 逆折叠从已知三维结构出发，考察哪些不同序列仍有可能形成与之相容的结构。研究人员主导的早期实验中，改动幅度较大的一组 80 个设计均未检出活性，另一组 9 个设计中有 6 个保留活性，均未超过野生型速度。作者报告 Gemini 在复查中发现了计算流程错误和结构兼容性问题。后续一轮同时改变了流程和候选集，因此前后差距包含多项变化。[逆折叠实验正文](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

| 后续一轮的比较 | 计数 | 读法 |
| --- | ---: | --- |
| 初筛有活性 | 90/93，约 97% | 93 个设计中有多少还能催化反应 |
| 其中由 Gemini 自主提出的一组 | 21/21 有活性 | 这组包含在前述设计中，不能额外加到 93 上 |
| 入选复测后快过 WT | 19/33，约 58% | 只描述接受复测的 33 个设计，作者举出一个达到 1.20 倍的例子 |

把 19 除以 93，得到约 20.4%。它可以表示这批设计中**已经确认快于 WT 的最低占比**。其余未复测者的相对周转速率未知，所以也不能用 19/33 推算所有 93 个设计中有多少快于 WT。[图 7B–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

**蛋白质语言模型组的 47% 指 62/131 保留活性。** 其中，训练数据只覆盖 II 型的组有 42/75 个活性设计，覆盖更广超家族的组有 20/56 个，两组合计 $42+20=62$。在复测的 37 个设计中，2 个达到或超过参照 WT，最高为 1.08 倍。作者报告这 37 个结果均在已知天然 Rubisco 的速度范围内。[图 7A–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

同一段里还出现了两个序列参照。正文中的 **82%–96% 一致性**是相对天然同源蛋白而言，图 7A 则把所有序列统一与红螺菌 WT 比对。一个设计可以接近自己所属谱系的天然近亲，同时离红螺菌很远。作者举出一个与最近天然同源蛋白相差 47 处、周转速率恰好达到红螺菌 WT **1.00 倍**的例子，这两个数字分别用到了两个参照。

## 速度与特异性的权衡，还差哪项证据？

> Nearly all designs, including our fastest variants, were statistically indistinguishable from WT within current assay precision.
>
> 在现有测量精度下，几乎所有受测设计，包括最快的变体，其特异性与野生型的差异都没有达到统计显著水平。

如果测量的不确定性足以覆盖一次小幅下降，就可能同时容纳“特异性完全保持”和“特异性略有损失”两种解释。判断某个最快变体保留了多少特异性，需要看到它的估计值及不确定范围。原文只给出了这一批设计的初步统计描述，因而尚不能据此确定它是否越过天然酶的速度与特异性前沿。[图 7 前的特异性结果](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#a-protein-grand-challenge-engineering-rubisco)

**从细菌酶到田间产量还隔着几个层次。** 细菌模型是两个大亚基组成的二聚体，植物常见的 I 型 Rubisco 则由 8 个大亚基和 8 个小亚基组成，正确组装依赖专门的伴侣蛋白。作者还指出，主要谷类作物中的质体递送仍是难题，即使在植物内形成了功能正常的酶，田间净收益还受耐热性和氮投入影响。当前的 37% 量化了一个细菌酶变体的羧化周转速率提升，文中没有作物产量测量。[图 6B 与 The challenge ahead](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#the-challenge-ahead)
