---
tags: source
time: "2026-12-17 15:48:32"
---

# 模型酯酶 · 有活性、反应快、催化效率高，三者能否同时成立？

Google 团队用同一种容易测量的水解反应做了三项实验。第一项把已有酶改动后与亲本比较，第二项考察序列与天然蛋白相差很远时还能否保留功能，第三项考查 Gemini 4 能否从一批全新结构中辨认出更可能有活性的酶。**30/30、4/5 和 37.5%** 分别属于这三项实验，各自的起点和成功标准都不同。[原文图 1–2](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#biochemical-reasoning-enables-productive-sequence-edits) · [[2026-12-17-gemini-4-enzyme-sequence-structure-space|研究总览]]

## 第一项实验中，30 个变体为什么都算成功，又有些明显变慢？

**酯酶（esterase）**能催化酯键的水解。本文的模型底物 4MU-Ac 是乙酸 4-甲基伞形酮酯。水解后释放的 4-甲基伞形酮具有荧光，因此可以通过产物积累的速度观察反应。这里的“模型反应”指便于比较酶表现的实验体系。

起点 GDM_SE_2937 本身就是一款活性很高、由计算设计得到的酯酶。作者给 Gemini 看了以前 **1,524 个从头设计的酶**的资料，其中 113 个达到较高活性标准。因为亲本在序列上离天然蛋白较远，天然近亲之间通常保留哪些氨基酸，对这个问题能提供的提示有限。作者让 Gemini 解释结构变化可能怎样影响反应，再由实验测量这些预测。[图 2 前的研究背景](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#biochemical-reasoning-enables-productive-sequence-edits)

30 个变体都获得了可溶蛋白，也都测到了反应。图 2B 把亲本的初筛读数画成虚线。**测到反应**和**超过虚线**是两道不同的判断。图 2C 对其中几组变体做了更详细的动力学比较。[图 2A–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#biochemical-reasoning-enables-productive-sequence-edits)

| 图 2C 中的例子 | 周转速率相对亲本 | 催化效率相对亲本 | 两项读数合起来说明什么 |
| --- | ---: | ---: | --- |
| 三个表现较好的变体 | 约 1.30–1.40 倍 | 约 1.4–1.6 倍 | 底物充足和稀少时均有改善，最快者每秒约完成 11 次周转 |
| 一例底物结合受损的变体 | 0.73 倍 | 0.23 倍 | 最高速度保留了七成多，低底物条件下的效率只剩约四分之一 |
| 另一例速度与结合均受损的变体 | 0.65 倍 | 0.43 倍 | 即使仍能测到活性，效率也已低于亲本一半 |

**为什么 0.73 倍会变成 0.23 倍？** 一个活性位点先要遇到并结合底物，才能完成化学转化。米氏动力学用两个量描述速度怎样随底物浓度变化。周转数 $k_{cat}$ 是底物充足时每个活性位点每秒完成的反应次数。米氏常数 $K_m$ 是反应达到最大速度一半时所需的底物浓度。$K_m$ 受多个反应步骤影响，不能普遍等同于结合解离常数。

底物稀少时，单位活性位点的反应速度近似与底物浓度成正比，比例系数就是 **催化效率 $k_{cat}/K_m$**。据表中四舍五入后的相对值反推，第二行的 $K_m$ 约为亲本的 $0.73/0.23≈3.2$ 倍。也就是说，它要在约三倍的底物浓度下才能达到自身最高速度的一半，而且它的最高速度也降低了。这就解释了为什么低浓度下损失尤其大。[原文图 2C 及动力学结果](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#biochemical-reasoning-enables-productive-sequence-edits)

## 第二项实验中，序列相差很远的蛋白还能做同一件事吗？

**同源蛋白**是有共同演化来源的蛋白。作者用与最近天然同源蛋白的序列一致性来描述设计走出了多远。62% 一致指比对位置中约 62% 的氨基酸相同。这个百分数和“保留了多少活性”需要分别测量。[原文图 3A–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context)

| Gemini 可利用的信息 | 实际观察 |
| --- | --- |
| 可分析天然同源序列，限制使用专门的蛋白质语言模型、扩散模型和逆折叠模型 | 6 个紧凑型设计中有 1 个得到可溶且有活性的酶，与最近天然同源蛋白相差 87 处，一致性 62%，水解速度与天然近亲相当 |
| 同样限制下的较大、多结构域蛋白 | 24 个设计全部未获得可溶蛋白，因而缺少可供比较的催化读数 |
| 可使用蛋白质语言模型的第一批紧凑型设计 | 5 个中有 4 个获得了较丰富、可纯化且有活性的蛋白，与天然序列相差 68–107 处。余下 1 个一致性为 49%，表达较差，未观察到活性 |

蛋白质语言模型（pLM）从大量氨基酸序列中学习哪些位置的取值经常一起出现。这里的比较有两个限制。第一，两批紧凑型候选各自只有几个，样本也不同，1/6 与 4/5 无法单独确定模型带来的增益。第二，作者观察到，图 3 中大多数未检出活性的设计在获得蛋白这一步就遇到了困难。把这些样品一概解释成“有蛋白却不会催化”，会把两个环节混为一谈。[图 3 及图注](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context)

作者随后比较了两个细菌酯酶家族。两个家族中表现最好的 pLM 设计都快过了**本次受测的天然成员**。第一家族的最佳设计约为第一轮命中的 4 倍，第二家族的最快设计与最近天然序列约有 61% 一致，速度还要更快。这里“4 倍”的参照是第一轮命中，天然家族的全部成员并未穷尽。[图 3B–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context)

图 3B 比较固定底物浓度下的读数。作者进一步测量了完整的动力学曲线，发现第二家族的最快设计在底物充足时，周转数甚至超过了第一项实验中的快速变体。但它对底物的结合较弱，催化效率比第一项实验的亲本 GDM_SE_2937 低约一个数量级。**同一个设计，周转数领先，低底物浓度下的效率却落后约十倍。**[图 3 后的动力学比较](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#big-leaps-in-sequence-space-benefit-from-context)

## 第三项实验中，把活性酶排到前面有多难？

前两项实验都有可参照的已有蛋白。第三项使用 AlphaProtein Novo（AP Novo）生成的全新结构。能否在实验前判断哪些候选真的有活性，决定了计算排名对研究人员有多大帮助。作者有九轮历史实验的序列、预测结构和活性记录，留出 310 个已知结果的候选评估预测器，再用第十轮 180 个新设计观察实际表现。[图 4A–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes)

**历史排名。** 研究人员原有的比较基线包括结构预测模型对配体位置的置信度，以及多份结构预测中符合既有要求的频次。前者反映模型对自己预测的把握，后者反映多次预测的一致程度。Gemini 的评分还考虑了活性位点的空间关系。作者提到，后几轮历史样本已经经过更严格的筛选，直接比较不同轮次容易把既有筛选造成的差异算成新预测器的能力。[图 4A 与正文](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes)

**平均精确率（AP）**看的是活性候选集中在排名的什么位置。举个简化例子，四个候选里有两个真命中。它们排在第一、二名时，两次读到真命中时的累计精确率都是 100%。如果排在第二、四名，两次都只有 50%。两份名单最终都命中 2/4，但前一份排名能让研究人员更早看到真命中。原文报告，在留出的 310 个候选中，Gemini 最佳预测器的 AP 为人工基线的 **1.8 倍**。[图 4A](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes)

**新一轮实测。** 图 4B–C 以实测表观速率 $k_{obs}$ 超过每秒 0.02 为命中标准。这是该项实验在特定测量条件下的读数，和图 2 中底物饱和时的 $k_{cat}$ 含义不同。

| 被统计的设计 | 达到同一活性标准的比例 |
| --- | ---: |
| 历史轮次中符合基线要求的设计 | 13% |
| 第十轮全部 180 个设计 | 16% |
| 第十轮预测得分最高的约 13% | 37.5% |

把整批新设计和历史基线相比，差距是 **3 个百分点**。把第十轮高分子集和同轮全体相比，命中率约为 $37.5/16≈2.34$ 倍。子集已包含在全体里，后一个比值描述高分组中活性候选的集中程度。原文还报告了计算环节通过率的提高，那项统计在实验测量之前就能得到，因此不能算作新增的实验命中。[图 4B–C](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes)

**最后还有一个结构上的区别。** 第十轮实测表现最好的 GDM_SE_3281，周转数为每秒 0.65 次，催化效率为 $4.0×10^4$ M⁻¹s⁻¹。它与最近的天然蛋白结构相比，TM-score 为 0.39，作者将其归入整体折叠与已知天然结构缺少明显相似性的设计。第一项实验里更快的 GDM_SE_2937 虽然序列离天然蛋白很远，整体结构却与天然酯酶相似。原文对两者使用了不同范围的“最快”表述，区别就在于是否把天然结构的近邻也算进来。[图 4D–F](https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/#learning-from-past-data-to-score-de-novo-enzymes)
