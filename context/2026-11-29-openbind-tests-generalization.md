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
