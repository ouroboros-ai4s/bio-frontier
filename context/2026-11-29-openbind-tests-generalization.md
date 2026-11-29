---
tags:
  - evidence
---

# OpenBind Tests Generalization

> [GPT memorizes blatantly but...](https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#openbind-tests-generalization) 原文摘录:
>
> Now I wanted to test more low homology, post training cutoff complexes. PoseBusters was not particularly filtered for low homology; 40 of 40 are deposited in PDB before GPT 6 Astra's training cutoff, and 11 of 40 before ESMFold2's training cutoff too.  
> 接下来, 我想多测一些同源性较低、在训练截止日期之后公开的复合物. PoseBusters 并未专门按低同源性筛选. 这 40 个案例都在 GPT-6 Astra 的训练截止日期前录入 PDB, 其中 11 个也早于 ESMFold2 的训练截止日期.  
>
> So I turned to [OpenBind](https://openbind.uk/news/blog-openbinds-first-release-a-structure-affinity-dataset-for-structure-based-ai/), which contains 925 crystallographic binding events to CVA16 2A protease across 699 compounds. OpenBind released this dataset in May 2026, after Astra's cutoff, although many underlying structures were already public in the PDB in 2024-2025. However OpenBind reports low pocket similarity to public structures predating the usual training cutoff of cofolding models.  
> 于是我转向 [OpenBind](https://openbind.uk/news/blog-openbinds-first-release-a-structure-affinity-dataset-for-structure-based-ai/). 这批数据包含 699 个化合物与 CVA16 2A 蛋白酶之间的 925 个晶体学结合事件. OpenBind 在 2026 年 5 月发布这批数据, 晚于 Astra 的训练截止日期, 不过其中许多结构已于 2024 至 2025 年在 PDB 公开. OpenBind 报告称, 这些口袋与共折叠模型通常采用的训练截止日期之前公开的结构中的口袋相似度较低.  
>
> I chose 50 compounds to cover the most diverse ligand placements and binding regions in the available set.  
> 我从可用数据里选了 50 个化合物, 尽量覆盖不同的配体位置和结合区域.  
>
> Here I also wanted to check two things too:  
> 我还想检验两件事:  
>
> 1. Compare **redocking** - holo receptor provided, or a holo template for AF3 - with **cross-docking** - apo receptor provided, or a no template for AF3 and ESMFold2.  
>    比较**重对接 (redocking)** 和**交叉对接 (cross-docking)**. 重对接提供结合态 (holo) 受体结构, AF3 则使用结合态模板. 交叉对接提供未结合态 (apo) 受体结构, AF3 和 ESMFold2 则不使用模板.  
> 2. Ask Astra to **propose 10 poses with confidence**, and compare **oracle top-1 and confidence top-1**. GNINA, AF3, DiffDock, and ESMFold2 also predict 10 structures.  
>    让 Astra **提出 10 个构象并给出置信度**, 比较**事后最优候选和模型按置信度排出的首选候选**. GNINA、AF3、DiffDock 和 ESMFold2 也各预测 10 个结构.  
>
> Astra performs surprisingly well compared with what I expected, but it is still below baselines, especially for apo docking.  
> Astra 的表现比我预想的好, 但仍低于基线, 尤其是在 apo 对接中.  
>
> In 1 of 50 redocking reports, Astra recognized a 2A-protease-like family and explicitly used that association to guide additional sampling near the catalytic site. But this ligand binds somewhere else, so Astra doesn't get it right though.  
> 在 50 份重对接报告中, 有 1 份显示 Astra 识别到受体类似 2A 蛋白酶家族, 并明确用这个判断引导它在催化位点附近做更多采样. 但该配体实际结合在别处, 所以 Astra 没有预测对.  
>
> In many other reports, it instead explicitly says that it used **no specific protein or binding-site association**. Its report describes searching cavities, checking solvent access, and reranking with polar-contact geometry. This kinda made me think if LLM is route to *ab initio* prediction of biomolecular tasks...  
> 在其他许多报告中, Astra 明确表示**没有借助对特定蛋白质或结合位点的联想**. 报告描述了它如何搜索空腔、检查溶剂可及性, 再根据极性接触的几何关系重新排序. 这让我开始想, 大语言模型能否成为从头 (*ab initio*) 预测生物分子的途径.  
>
> But the thing that caught my attention was **oracle ≫ confidence top-1 for Astra**. For redocking, success goes from 6/50 for its first choice to 16/50 for the best of ten. For apo, it goes from 1/50 to 6/50.  
> 但更引起我注意的是, **对 Astra 而言, 事后最优候选的成功率远高于按置信度选出的首选候选**. 重对接中, 首选成功 6/50, 从 10 个候选中事后选最优时为 16/50. apo 对接中, 两者分别为 1/50 和 6/50.  
>
> I looked at the structures, and Astra's predictions were much more spread out than DiffDock and ESMFold2.  
> 我查看了这些结构. Astra 的预测比 DiffDock 和 ESMFold2 的预测分布得更散.  
>
> More spread is not automatically useful. But in x0473a, Astra's first choice is 31.83 Å away, while its fifth choice reaches 1.55 Å and passes the success criterion above. There is a useful alternative in the set, but its ranking just misses it (just like oracle-ranking gap in many other cofolding models!).  
> 分布更散本身不一定有帮助. 不过在 x0473a 这个案例中, Astra 首选构象的 RMSD 为 31.83 Å, 排在第 5 的构象却达到了 1.55 Å, 并满足上述成功标准. 候选集中已经有一个可用构象, 但模型的排序没有把它选出来. (许多其他共折叠模型的事后最优与首选之间, 也有这样的差距.)  

**OpenBind**: 这里指 OpenBind 联盟发布的第一批 **structure-affinity dataset (结构与亲和力数据集)**. 699 是不同化合物的数量, 925 是晶体学观察到的结合事件数. 同一个化合物可以对应多个结合事件. Minji Lee 从中选了 50 个化合物, 尽量覆盖不同的配体位置和结合区域. 这 50 例都围绕同一种受体, 因此这里考察的是**同一受体上不同化合物和结合区域的泛化表现**. <https://openbind.uk/news/blog-openbinds-first-release-a-structure-affinity-dataset-for-structure-based-ai/> · <https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#openbind-tests-generalization>

**Holo Receptor (结合态受体)**: 指从配体已结合的实验结构中取出的受体构象. 在 **redocking (重对接)** 中, GPT-6 Astra 拿到这个受体构象, 要预测的是配体的姿态. AF3 在这一组使用 holo 模板.

**Apo Receptor (未结合态受体)**: 指没有配体结合时测得的受体构象. 在原文称为 **cross-docking (交叉对接)** 的那组里, GPT-6 Astra 拿到 apo 受体, AF3 和 ESMFold2 则在无模板条件下预测. 这个对比衡量了少了结合态结构参考之后的表现. 各模型拿到的输入形式不同, 读横向排名时要带上这些条件. <https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#openbind-tests-generalization>

> - **成功判据**: 同一个配体姿态须同时满足 $\mathrm{RMSD} \leq 2 \text{Å}$ 和通过 **PoseBusters 复合物有效性检查**. OpenBind 的配体 RMSD 在结合位点对齐后计算. [[2026-11-29-posebusters-docking-and-memorization]] 中对应的 PoseBusters 图用的是配体自身的有效性检查.
> - **Confidence Top-1 (按置信度排序的首选)**: 只评估模型自己排第 1 的姿态. 这个指标回答「模型实际交出的首选有多少能用」.
> - **Oracle Top-1 (事后最优)**: 对这项成功判据, 只要排名前 10 的候选里有**至少一个**姿态同时满足两个条件, 该化合物就计为成功. 这个指标用实验结构事后判分, 回答「模型产生的候选里有没有合格姿态」.

公开评分说明 <https://huggingface.co/datasets/haewonc/gpt6-docking-study>.

> | GPT-6 Astra 的输入条件 | 首选成功 | 前 10 个候选中至少有一个成功 | 首选失败但候选中有成功 |
> | --- | --- | --- | --- |
> | Holo 重对接 | $6/50$ | $16/50$ | $10/50$ |
> | Apo 对接 | $1/50$ | $6/50$ | $5/50$ |

最后一列是按化合物统计的前 10 名命中数减去首选命中数. 比如 apo 条件下, 50 例里有 6 例生成了合格姿态, 其中只有 1 例把它排在首位. 同一组的首选结果中, AF3 命中 $10/50$, ESMFold2 命中 $8/50$, GPT-6 Astra 命中 $1/50$. <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/openbind_holo.csv> · <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/openbind_apo.csv>

**「训练截止后发布」指整批数据集的发布日期**. 其中许多底层结构已经在 2024 至 2025 年公开. OpenBind 的低相似度分析比较的是**配体与口袋的组合**, 参照库是 2021 年 9 月 30 日前公开的结构. 该日期对应 AF3 的结构训练截止时间. 要判断 GPT-6 Astra 是否见过这批结构或相似案例, 还需要核对它实际接触过的训练数据. <https://openbind.uk/news/blog-openbinds-first-release-a-structure-affinity-dataset-for-structure-based-ai/>

**「没借用特定蛋白或位点的联想」是模型在报告中的自述**. 原文也记录了一个模型明确援引蛋白质家族知识、最终仍预测失败的案例. 这些记录能说明模型在报告里援引了哪些线索. 记忆和推理分别对成绩贡献了多少, 这组实验还无法区分. <https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#openbind-tests-generalization>
