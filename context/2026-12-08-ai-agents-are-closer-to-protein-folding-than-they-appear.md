---
tags:
  - source
---

# AI Agents Are Closer to Protein Folding Than They Appear

> Ligo Biosciences, *Opinion Paper*, **2026 年 12 月**: [AI Agents Are Closer to Protein Folding Than They Appear](https://papers.ligo.bio/protein-folding/paper.pdf).  
> 原文共 6 页, 含 3 张图、5 条参考文献. 以下按原文顺序逐段摘录, 英文原文与中文译文并置; 段落末尾标注原文页码.

## 引言 (p. 1)

> Protein folding is widely viewed as the canonical example of bespoke, domain-specific deep learning—a problem requiring specialized geometric architectures and tens of thousands of GPU-hours of training on the Protein Data Bank. Mechanistic analyses of AlphaFold, however, show that folding is far more modular than its end-to-end training suggests: structure prediction splits into pulling intra-chain geometric constraints out of an MSA, folding a 3D all-atom structure from those constraints, and assembling inter-molecular interfaces via shape and chemical complementarity rather than cross-chain coevolution (Senior et al., 2020; Jumper et al., 2021; Li, Mu & Yan, 2026). Viewed this way, each step is a well-defined model-building problem. Evaluating frontier coding agents across these subproblems shows that much of the pipeline is already tractable and improving rapidly from model to model. We hypothesize that AI agents will reach AlphaFold 2/3-level structure modeling far sooner than the field expects, potentially in the next few months.  
> 蛋白质折叠长期被视为定制化、领域专用深度学习的典范——一个需要专门几何架构、并在蛋白质数据库 (Protein Data Bank) 上耗费数万 GPU 小时训练的问题. 但针对 AlphaFold 的机制分析显示, 折叠远不像其端到端训练所暗示的那样浑然一体: 结构预测可以拆成三步——从多序列比对 (MSA) 中提取链内几何约束, 依这些约束折出三维全原子结构, 再靠形状与化学互补 (而非跨链共进化) 拼装分子间界面 (Senior 等, 2020; Jumper 等, 2021; Li, Mu & Yan, 2026). 按这种看法, 每一步都是一个定义明确的建模问题. 在这些子问题上评测前沿编码智能体 (coding agent) 可以看到, 这条管线的大部分环节已经可解, 并且随模型换代迅速改善. 我们假设: AI 智能体达到 AlphaFold 2/3 级结构建模的时间会远早于领域预期, 可能就在未来几个月内.
>
> ![AnfinsenBench 六个类别的预测与实验结构叠合](images/ligo-anfinsenbench-figure1.png)
>
> **Figure 1.** Selected agent predictions (color: blue protein, green partner chain, magenta DNA, orange ligand) superposed on experimental structures (gray) across six AnfinsenBench categories, built from either an MSA (a, b) or within-chain contacts alone (c–f).  
> **图 1.** 六个 AnfinsenBench 类别中, 智能体预测结构 (彩色: 蓝色为蛋白质, 绿色为配对链, 品红为 DNA, 橙色为配体) 与实验结构 (灰色) 的叠合; (a, b) 由多序列比对构建, (c–f) 仅由链内接触构建.  
> (图源: Ligo Biosciences, *Opinion Paper*, 2026 年 12 月, Figure 1, p. 1)

## AnfinsenBench (p. 2)

> End-to-end folding scores alone cannot tell us which stage of structure prediction currently limits agent performance. We built AnfinsenBench to identify these bottlenecks by evaluating agents on three tasks: inferring within-chain contacts from a multiple sequence alignment, reconstructing an all-atom structure from known within-chain contacts, and predicting the full structure directly from the alignment.  
> 仅看端到端的折叠分数, 无法判断当前限制智能体表现的是结构预测的哪个阶段. 我们构建 AnfinsenBench 来定位这些瓶颈, 用三类任务评测智能体: 从多序列比对推断链内接触, 依据已知的链内接触重建全原子结构, 以及直接从比对预测完整结构.
>
> The benchmark covers 340 biomolecular systems across seven categories: 50 post-cutoff 2026 monomers (Fig. 1a), 50 low-homology 2026 monomers (at least 200 residues, released since June 2026, with under 30% sequence identity to any prior PDB entry, Fig. 1b), 50 2026 protein–protein complexes (Fig. 1c), 50 antibody–antigen complexes (following the AlphaFold 3 evaluation rules, Fig. 1f), 50 PoseBusters protein–ligand complexes (Fig. 1d), 50 2026 protein–DNA complexes (Fig. 1e), and 40 2026 protein–RNA complexes. Systems are evaluated across up to three input levels: MSA → contacts (the 100 monomers), contacts → all-atom (290 systems, every category except low-homology monomers), and end-to-end MSA → all-atom (all 340 systems), for 730 tasks in total.  
> 该基准覆盖七个类别、共 340 个生物分子体系: 50 个知识截止日之后发布的 2026 年单体 (图 1a); 50 个低同源 2026 年单体 (至少 200 个残基, 2026 年 6 月之后发布, 与任何已有 PDB 条目的序列一致性低于 30%, 图 1b); 50 个 2026 年蛋白质–蛋白质复合物 (图 1c); 50 个抗体–抗原复合物 (沿用 AlphaFold 3 的评测规则, 图 1f); 50 个 PoseBusters 蛋白质–配体复合物 (图 1d); 50 个 2026 年蛋白质–DNA 复合物 (图 1e); 以及 40 个 2026 年蛋白质–RNA 复合物. 各体系最多在三种输入层级上评测: MSA → 接触 (100 个单体), 接触 → 全原子 (290 个体系, 除低同源单体外的全部类别), 以及端到端的 MSA → 全原子 (全部 340 个体系), 合计 730 道题.
>
> We evaluated three frontier coding agents at xhigh reasoning effort—Claude Fable 5.2, Gemini 4 Neon, and GPT 6.2 Astra—inside an isolated Python sandbox with standard scientific libraries, no internet access, and no pretrained structure-prediction weights. Crucially, whenever contacts are provided for a multi-molecular complex, only within-chain contacts are given (within each protein or RNA chain). Agents receive zero inter-chain, protein–ligand, or DNA restraints and must infer every interface from geometry and sequence alone.  
> 我们在隔离的 Python 沙盒中评测了三个前沿编码智能体, 均设在 xhigh 推理强度: Claude Fable 5.2、Gemini 4 Neon 与 GPT 6.2 Astra. 沙盒内只有标准科学计算库, 无网络访问, 也无预训练的结构预测权重. 关键设定是: 为多分子复合物提供接触时, 只给链内接触 (每条蛋白质或 RNA 链内部); 智能体得不到任何链间、蛋白质–配体或 DNA 约束, 必须完全从几何与序列推断每一个界面.

## Results (pp. 2-3)

> Across the 730 tasks, mean reward reached 0.44 for Astra, 0.34 for Fable, and 0.33 for Neon. All three agents folded monomers more accurately when given the true within-chain contacts. On the 50 monomers released in 2026, mean TM-scores with known contacts were 0.98 for Astra, 0.96 for Neon, and 0.93 for Fable. From sequence alignments alone, mean TM-scores fell to 0.62 for Astra (36 of 50 folds recovered, TM-score ≥ 0.50), 0.47 for Neon (18 of 50), and 0.41 for Fable (15 of 50). This gap suggests that extracting structural information from an alignment is a larger obstacle for current agents than building coordinates once the contacts are known (Fig. 2b,c).  
> 在 730 道题上, 平均 reward 为 Astra 0.44、Fable 0.34、Neon 0.33. 给出真实链内接触时, 三个智能体折单体都更准: 在 50 个 2026 年发布的单体上, 已知接触条件下的平均 TM-score 为 Astra 0.98、Neon 0.96、Fable 0.93. 仅凭序列比对时, 平均 TM-score 降至 Astra 0.62 (50 个中折对 36 个, 判据为 TM-score ≥ 0.50)、Neon 0.47 (50 个中 18 个)、Fable 0.41 (50 个中 15 个). 这道落差说明, 对当前的智能体而言, 从比对中提取结构信息, 比在已有接触的前提下搭建坐标更难逾越 (图 2b,c).
>
> Folding monomers from sequence alignments depended strongly on alignment depth (Fig. 2a). Across the two monomer sets, none of the three agents recovered any of the 30 targets with fewer than 500 aligned sequences. With at least 2,000 sequences, by contrast, Astra recovered 42 of 49 folds, Neon 22, and Fable 17. Shallow alignments provide too little signal for the coevolution methods current agents write.  
> 从序列比对折叠单体高度依赖比对深度 (图 2a). 在两个单体集合中, 比对序列少于 500 条的 30 个靶点, 三个智能体一个都没折对. 相反, 比对序列不少于 2,000 条时, Astra 折对 49 个中的 42 个, Neon 22 个, Fable 17 个. 浅比对给当前智能体编写的共进化方法留下的信号太少.
>
> Agents also folded proteins with little sequence similarity to previously deposited structures. Among the 50 monomers with less than 30% sequence identity to any pre-June 2026 PDB entry, Astra recovered 19 correct folds, compared with six for Neon and two for Fable.  
> 智能体也能折出与既往已存结构序列相似度很低的蛋白质. 在与 2026 年 6 月前任何 PDB 条目序列一致性低于 30% 的 50 个单体中, Astra 折对 19 个, Neon 为 6 个, Fable 为 2 个.
>
> Given contacts within each chain, agents docked general protein–protein complexes more successfully than antibody–antigen complexes (Fig. 2d,e). On the 50 protein–protein complexes, acceptable or better interfaces were recovered on 17 targets by Astra (eight of medium or better quality, DockQ ≥ 0.49), eight by Neon, and four by Fable. On antibody–antigen complexes, all three struggled even with known within-chain contacts—recovering four of 50 interfaces for Astra, four for Fable, and three for Neon—and none recovered an acceptable interface from alignments alone.  
> 在给出各链内部接触的条件下, 智能体对接一般蛋白质–蛋白质复合物比抗体–抗原复合物更成功 (图 2d,e). 在 50 个蛋白质–蛋白质复合物中, Astra 在 17 个靶点上得到可接受及以上的界面 (其中 8 个达到中等及以上质量, DockQ ≥ 0.49), Neon 为 8 个, Fable 为 4 个. 抗体–抗原复合物则三个智能体都吃力, 即便已知链内接触也只能分别拼出 4 个 (Astra)、4 个 (Fable) 与 3 个 (Neon) 可接受界面; 仅凭比对出发时, 三个智能体无一得到可接受界面.
>
> Small-molecule docking followed a similar pattern (Fig. 2f): given within-chain protein contacts, Astra placed 15 of 50 PoseBusters ligands within 2 Å RMSD, compared with six for Fable and two for Neon. For the strongest agent, median ligand RMSD was similar for targets below 30% and above 90% sequence identity to PDBbind entries (2.89 and 3.04 Å, respectively).  
> 小分子对接呈现相似的格局 (图 2f): 给出蛋白质链内接触时, Astra 把 50 个 PoseBusters 配体中的 15 个放在 2 Å RMSD 以内, Fable 为 6 个, Neon 为 2 个. 对最强的智能体而言, 与 PDBbind 条目序列一致性低于 30% 和高于 90% 的靶点, 配体 RMSD 中位数相近 (分别为 2.89 Å 与 3.04 Å).
>
> Protein–nucleic acid interfaces remained difficult across all three agents (Fig. 2g,h), with mean interface lDDT ranging from 0.12 to 0.22 on protein–DNA complexes and 0.07 to 0.13 on protein–RNA complexes.  
> 蛋白质–核酸界面在三个智能体上普遍困难 (图 2g,h): 蛋白质–DNA 复合物的平均界面 lDDT 在 0.12 至 0.22 之间, 蛋白质–RNA 复合物在 0.07 至 0.13 之间.
>
> The agents often improved on the first structure they produced. Over the 30-minute trial, Astra improved its score between its first saved structure and its final submission on 93.4% of tasks, with mean reward rising from 0.22 to 0.45. Fable improved on 57.0% of tasks, with mean reward rising from 0.26 to 0.34. The sequence of saved structures lets us examine how an agent arrived at its final prediction (Fig. 3).  
> 智能体常常改进自己产出的第一版结构. 在 30 分钟的试验中, Astra 在 93.4% 的题目上让最终提交优于首次保存的结构, 平均 reward 从 0.22 升到 0.45. Fable 在 57.0% 的题目上有改进, 平均 reward 从 0.26 升到 0.34. 保存结构的时间序列让我们可以考察智能体如何抵达最终预测 (图 3).
>
> ![AnfinsenBench 各分类与各输入条件的结果](images/ligo-anfinsenbench-figure2.png)
>
> **Figure 2.** **a**, TM-score on individual monomers for the agent with the highest mean reward, plotted against the number of sequences in the alignment. Blue markers show predictions from the alignment alone and gray markers predictions given the true within-chain contacts. The dashed line marks the threshold for a correct fold (TM-score ≥ 0.50). **b**, Precision of the top-*L* long-range contacts each agent predicted from the alignment, with black bars at the means. **c–h**, Results for every category and input. Numbers above the bars count successes out of 50 targets (40 for protein–RNA) in **c–f** and give the mean interface lDDT in **g,h**. Dashed lines show AlphaFold 3's published results (Abramson et al., 2024). These come from its own test sets, with alignments and templates, so they set the scale rather than serve as a direct comparison; its antibody result keeps the best of 1,000 seeds per target.  
> **图 2.** **a**, 平均 reward 最高的智能体在单个单体上的 TM-score, 横轴为比对中的序列条数. 蓝色点表示仅凭比对作出的预测, 灰色点表示给出真实链内接触后的预测; 虚线为正确折叠的阈值 (TM-score ≥ 0.50). **b**, 各智能体从比对预测的前 *L* 个长程接触的精度, 黑色横线为均值. **c–h**, 各分类与各输入条件下的结果. **c–f** 中柱上方的数字为 50 个靶点中的成功数 (蛋白质–RNA 为 40 个); **g,h** 中给出平均界面 lDDT. 虚线为 AlphaFold 3 已发表的结果 (Abramson 等, 2024), 来自其自有测试集并使用了比对与模板, 因此只用于标定尺度, 不构成直接对照; 其抗体结果取每个靶点 1,000 个种子中的最优.  
> (图源: Ligo Biosciences, *Opinion Paper*, 2026 年 12 月, Figure 2, p. 3)
>
> ![Astra 在 9HLO 上的一次试验轨迹](images/ligo-astra-9hlo-trial-figure3a.png)
>
> **Figure 3.** One Astra trial on 9HLO (protein–protein, from within-chain contacts): **a**, its saved structures, TM-score and programs over time; **b**, the account of its method that it saved with the structure, unedited.  
> **图 3.** Astra 在 9HLO (蛋白质–蛋白质, 由链内接触出发) 上的一次试验: **a**, 其保存的结构、TM-score 与随时间写下的程序; **b**, 它随结构一同保存的方法自述, 未经编辑.  
> (图源: Ligo Biosciences, *Opinion Paper*, 2026 年 12 月, Figure 3, p. 4)
>
> **b The agent's account of its method**  
> I embedded each chain from shortest-path distances in its contact graph and identified helical segments from recurring contacts three and four residues apart. I fitted right-handed helices and peptide fragments, then refined the backbone against the listed contacts and known noncontacts using virtual C-beta atoms, including at glycine. I added the side-chain heavy atoms from standard residue geometries and selected rotamers by packing them against their neighbors. I sampled rigid-body rotations and translations of the two chains and compared candidate interfaces by steric fit, hydrophobic burial, hydrogen bonding, and charge complementarity. I repacked the selected interface and refined the full complex with restraints on covalent geometry and stereochemistry. After writing and rereading the .pdb, I verified all 1,316 listed contacts and all 52,130 scored noncontacts. The relative orientation remains a docking hypothesis because the supplied map contains no interchain distances.  
> **b 智能体对其方法的自述**  
> 我用接触图中的最短路径距离嵌入每条链, 并依据相隔三个和四个残基的重复接触识别螺旋片段. 我拟合右手螺旋与肽段, 然后用虚拟 C-beta 原子 (包括甘氨酸处的) 对照所列接触与已知非接触来精修骨架. 我按标准残基几何补上侧链重原子, 并通过与邻居堆叠来挑选 rotamer. 我对两条链的刚体旋转与平移采样, 用空间契合、疏水埋藏、氢键与电荷互补比较候选界面. 我重新堆叠选定的界面, 并在共价几何与立体化学约束下精修整个复合物. 在写出并重新读取 .pdb 之后, 我核验了全部 1,316 条所列接触与全部 52,130 条计分非接触. 由于所给图谱不含链间距离, 相对取向仍是一个对接假设.  
> (p. 4)

## Discussion (p. 5)

### Open Questions and Limitations

> A natural concern with language-model agents is whether strong scores reflect memorized PDB structures rather than genuine modeling. Looking closely at the trajectories, we find little evidence of fold recall: agents legitimately parse the alignment, write coevolutionary and optimization code, and refine coordinates from scratch. The empirical controls point the same way—Astra folds 19 of 50 large low-homology 2026 monomers (<30% identity to pre-June-2026 PDB entries), yet solves 0 of 30 monomers when the MSA has fewer than 500 sequences, the opposite of what you'd expect from memorization. Still, on older complex sets such as PoseBusters and the 2022–2023 antibody set, separating general biochemical knowledge from target familiarity remains an open challenge.  
> 对语言模型智能体的一项自然担忧是: 高分是否来自对 PDB 结构的记忆, 而非真正的建模. 细看轨迹, 我们几乎没有发现复述已知折叠的证据: 智能体确实在解析比对、编写共进化与优化代码, 并从零精修坐标. 经验对照也指向同一结论——Astra 折对了 50 个大体积、低同源的 2026 年单体中的 19 个 (与 2026 年 6 月前 PDB 条目一致性低于 30%), 但在比对序列少于 500 条的 30 个单体上解出 0 个; 这与靠记忆答题所预期的结果正好相反. 不过, 在 PoseBusters 与 2022–2023 年抗体集这类较早的复合物测试集上, 如何把通用生化知识与靶点熟悉度分开, 仍是未解的问题.
>
> At up to 30 minutes and several dollars per target, today's agents are not competitive with AlphaFold 3's throughput for proteome-scale screening. As accuracy improves, that extra cost may be worthwhile for high-value targets, particularly when experimental constraints guide the prediction.  
> 每个靶点最多 30 分钟、数美元的花费, 使当前的智能体在蛋白质组规模筛选上无法与 AlphaFold 3 的吞吐量竞争. 随着准确度提高, 这份额外成本对高价值靶点可能是值得的, 尤其是在有实验约束引导预测的时候.

### New Superpowers

> Even with these limitations, agentic folding introduces capabilities that current deep-learning predictors lack. First, agents are interpretable: they leave behind a full trajectory showing the methodology and exact code behind a prediction (Fig. 3). When asked follow-up questions—such as why a substrate sits in one pocket rather than another—they explain their reasoning in natural language. If an agent attributes that preference to a hydrogen bond with a side chain, a researcher can inspect the contact and test whether mutating it weakens binding.  
> 即便有这些局限, 智能体式折叠 (agentic folding) 仍带来了当前深度学习预测器所不具备的能力. 第一, 智能体是可解释的: 它们留下完整轨迹, 展示一次预测背后的方法与确切代码 (图 3). 被追问诸如「底物为何落在这一口袋而不是另一个」时, 它们用自然语言解释自己的推理. 若智能体把这种偏好归因于与某个侧链的氢键, 研究者可以检查该接触, 并测试突变它是否会削弱结合.
>
> Agents are also directly steerable. With specialized neural networks, it is difficult to incorporate extra experimental context or prior knowledge beyond explicit distance restraints. Agents natively accept PDFs, published papers, raw lab data, or soft constraints like a suspected antibody epitope directly in the prompt without retraining or custom conditioning.  
> 智能体还可以被直接引导. 对专门的神经网络而言, 除显式距离约束之外, 很难把额外的实验背景或先验知识纳入进来. 智能体则天然接受 PDF、已发表论文、原始实验数据, 或诸如「疑似抗体表位」这类软约束, 直接放进 prompt, 无需重训或定制条件化.
>
> Finally, agentic folding enables genuine test-time scaling. Structure prediction currently has no natural way to trade inference compute for deeper problem solving: scaling AlphaFold 3 across many random seeds remains a parallel fan-out search where every seed starts from scratch, whereas agents can think longer and iteratively refine one structure (Fig. 3a).  
> 最后, 智能体式折叠实现了真正的测试时扩展 (test-time scaling). 结构预测目前没有自然的方式用推理算力换取更深入的问题求解: 把 AlphaFold 3 扩展到大量随机种子上, 仍是每条种子各自从零开始的并行撒网式搜索; 而智能体可以思考更久, 围绕同一个结构迭代精修 (图 3a).

### Implications

> Computational structural biology has split between physics-based methods (force fields, sampling, molecular dynamics) and learned predictors. Within a single trajectory, an agent can write a bespoke differentiable physics or statistical pipeline tailored to one target, combine it with ML models or tools, and switch between the two as it iterates. Rather than choosing between hand-crafted physics and frozen neural weights, this opens a third paradigm: test-time algorithmic synthesis.  
> 计算结构生物学长期分成两派: 基于物理的方法 (力场、采样、分子动力学) 与学习型预测器. 在单条轨迹之内, 智能体可以针对某个靶点现写一套定制的可微物理或统计管线, 与机器学习模型或工具结合, 并在迭代中往返切换. 这不必在手工物理与冻结的神经网络权重之间二选一, 而是打开了第三种范式: 测试时算法合成 (test-time algorithmic synthesis).
>
> If agentic structure prediction follows anything close to the trajectory of software engineering, progress over the next few months will be much faster than the field expects. In coding, Opus 4.5 crossed the threshold into strong human-assisted programming; within a few months, a majority of software engineers stopped reading much of the code their agents produced.  
> 如果智能体式结构预测的走势哪怕接近软件工程的轨迹, 未来几个月的进展也会远快于领域预期. 在编程领域, Opus 4.5 跨过了强人机协作编程的门槛; 几个月之内, 多数软件工程师就不再细读智能体产出的大部分代码.
>
> Most of computational biology still treats general-purpose agents as workflow glue—useful for writing scripts or searching literature, while specialized deep-learning models do the real biophysics. Our results point toward a different division of labor: we hypothesize that general-purpose agents will soon reason well enough to take on core scientific modeling directly, instead of orchestrating existing tools. If that holds for a problem as demanding as protein folding, the same capability could reshape adjacent domains such as medicinal chemistry, structure-based drug design, and protein engineering—fields where progress depends on reasoning iteratively across physics, assay data, and chemical intuition.  
> 计算生物学的大部分工作仍把通用智能体当作流程粘合剂——用来写脚本或检索文献, 真正的生物物理则交给专门的深度学习模型. 我们的结果指向另一种分工: 我们假设通用智能体很快就能推理得足够好, 直接承担核心科学建模, 而不是去编排现有工具. 若这一点在蛋白质折叠这样严苛的问题上成立, 同样的能力可能重塑药物化学、基于结构的药物设计与蛋白质工程等相邻领域——这些领域的进展依赖于在物理、实验数据与化学直觉之间反复推理.

## References (p. 6)

> Senior, A. W. et al. Improved protein structure prediction using potentials from deep learning. *Nature* 577, 706–710 (2020).  
> Jumper, J. et al. Highly accurate protein structure prediction with AlphaFold. *Nature* 596, 583–589 (2021).  
> Abramson, J. et al. Accurate structure prediction of biomolecular interactions with AlphaFold 3. *Nature* 630, 493–500 (2024).  
> Buttenschoen, M., Morris, G. M. & Deane, C. M. PoseBusters: AI-based docking methods fail to generate physically valid poses or generalise to novel sequences. *Chem. Sci.* 15, 3130–3139 (2024).  
> Li, S., Mu, Z. & Yan, C. Dissecting the black box of AlphaFold in protein–protein complex assembly. *bioRxiv* doi:10.64898/2026.04.03.716280 (2026).
