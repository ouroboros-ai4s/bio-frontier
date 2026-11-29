---
tags:
  - evidence
---

<!-- markdownlint-disable MD033 -->
# PoseBusters Reproduced, and What LLM Memorization Looks Like

> [GPT memorizes blatantly but...](https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#posebusters-reproduced-and-what-llm-memorization-looks-like) 原文摘录:
>
> I first reproduced the blind docking result on a PoseBusters subset of 40 cases.  
> 我先在包含 40 个案例的 PoseBusters 子集上复现了盲对接的结果.  
>
> Here GPT is provided RDKit, NumPy and SciPy but no internet access. Using RDKit, agent can generate conformers and calculate contacts/energies.  
> 这里给 GPT 提供了 RDKit、NumPy 和 SciPy, 运行时无法联网. Agent 可以用 RDKit 生成构象, 并计算接触情况和能量.  
>
> GPT 6 Astra **did outperform** DiffDock-L on this subset, and to my surprise, it performed similarly to ESMFold2 and GNINA. At ligand RMSD ≤2 Å, the success counts were 26/40 for Astra, 20/40 for DiffDock-L, 24/40 for ESMFold2 (**cofolding**, not docking), and 28/40 for GNINA.  
> 在这个子集上, GPT-6 Astra **确实超过了** DiffDock-L. 让我意外的是, 它的表现与 ESMFold2 和 GNINA 接近. 以配体 RMSD ≤ 2 Å 为成功标准, Astra 命中 26/40, DiffDock-L 命中 20/40, ESMFold2 命中 24/40 (用的是**共折叠**, 而非对接), GNINA 命中 28/40.  
>
> Still, Astra is probably not the financially smart choice here: about **$3.64** per case at standard rates. ESMFold2 and GNINA are much cheaper; GNINA's literally a CNN.  
> 不过, 从成本来看, Astra 在这里可能算不上划算. 按标准费率, 每个案例约 **3.64 美元**. ESMFold2 和 GNINA 都便宜得多. GNINA 用的就是一个卷积神经网络 (CNN).  
>
> ## GPT Blatantly Memorizes the Protein and the Interactions
>
> We all know cofolding models can memorize what's in their training data ([Runs N' Poses](https://www.nature.com/articles/s41594-026-01797-5)), but the relationship is not clear-cut. There are still successes in dissimilar pockets and failures in familiar ones. Models can also [put allosteric ligands in the orthosteric site](https://www.sciencedirect.com/science/article/pii/S2667318525000121) even for in-distribution proteins. And states absolutely seen during training are often poorly sampled, even for protein families that are everywhere in the PDB, like GPCRs and kinases ([ConforNets](https://arxiv.org/abs/2604.18559)).  
> 我们都知道, 共折叠模型可能记住训练数据里的内容 ([Runs N' Poses](https://www.nature.com/articles/s41594-026-01797-5)), 但熟悉程度和预测成败之间的关系并不简单. 模型有时能在不相似的口袋上预测成功, 也会在熟悉的口袋上失败. 即便蛋白质属于训练分布, 模型也可能[把变构配体放进正构位点](https://www.sciencedirect.com/science/article/pii/S2667318525000121). 即使某些构象确实在训练中出现过, 模型往往也很难采样到它们. 这种情况甚至出现在 GPCR 和激酶这类 PDB 里随处可见的蛋白质家族中 ([ConforNets](https://arxiv.org/abs/2604.18559)).  
>
> When using LLM, memorization can be quite explicit. (And I think it's nice.) I made GPT 6 write a detailed report about its decisions, then asked Luna to audit the saved reports and tool records. The audit flagged **protein family recognition in 80%, remembered binding site residues in 45%, and remembered interactions in 50% of cases**.  
> 用大语言模型时, 它对已有知识的调用可以表现得很直接. (我觉得这挺好.) 我让 GPT-6 详细说明它是怎么做决定的, 再请 Luna 审查保存下来的报告和工具调用记录. 审查发现, **80% 的案例中模型识别出了蛋白质家族, 45% 的案例中它引用了记忆中的结合位点残基, 50% 的案例中它引用了记忆中的相互作用**.  

**PoseBusters**: [PoseBusters: AI-based docking methods fail to generate physically valid poses or generalise to novel sequences (Martin Buttenschoen et al, 2024)](https://pubs.rsc.org/en/content/articlehtml/2024/sc/d3sc04185a) 是一套评估蛋白质与小分子对接结果的工具, 也指原论文为这项评估整理的基准数据集. [Zenodo 收录了从 PDB 整理的 428 个 PoseBusters 案例](https://zenodo.org/records/8278563). [PoseBusters 是一个 Python 包和命令行工具](https://github.com/maabuu/posebusters), 检查预测构象的立体化学、键长、芳香环平面性, 以及配体和蛋白质之间是否有严重的原子碰撞. Blog 中的 $26/40$ 统计的是 GPT-6 Astra 首选姿态达到配体 $\mathrm{RMSD} \leq 2 \text{Å}$ 的案例.  
**Blind Docking (盲对接)**: 指给定 **protein structure (蛋白质结构)** 和 **small-molecule ligand (小分子配体)**, 但事先不告诉模型配体会结合在哪个 pocket. 模型要同时预测结合在哪里、配体以什么姿态结合. 这组 PoseBusters 实验的正式预测产物是一个 **三维结构文件 `prediction.sdf`**. GPT-6 Astra 还另写了一份 `decision_summary.json`, 用于记录它为什么选这个姿态. 实验用 SDF 里的坐标评分.  

> - **输入**: GPT-6 Astra 收到 **receptor.pdb 给出 receptor (受体) 3D structure**, 和 **ligand.smi 用 SMILES 指定要对接的 small-molecule**. Prompt 要求 GPT-6 Astra 在给定受体的坐标系里提交一个它认为最好的配体姿态.
> - **输出**: GPT-6 Astra 可以写并运行代码, 来**产生候选的 ligand pose (配体结合姿态)**, 也就是「ligand 放在哪里、朝哪个方向、弯成什么形状」; 自己挑出一个写入 `prediction.sdf`. 如果文件里有 N 个配体原子, 坐标就是 $(N, 3)$ 的数据, SDF 还保存原子类型和键连接.
> - **评分**: 作者把 **预测坐标变换回原始 receptor 坐标系, 再与实验 ligand 坐标计算 RMSD**.

**RDKit**: <https://www.rdkit.org/>, 开源化学信息学工具库, 可以用 Python 读取 SMILES、检查分子的键连接和立体化学、生成小分子的三维构象, 以及读写 SDF 文件. GPT-6 Astra 写 script 调用 RDKit.

> `... calculate contacts/energies.`:
>
> - **Contact (原子接触)**: 从预测姿态的三维坐标出发, 计算配体重原子和受体重原子之间的欧氏距离. 受体输入没有显式的供体氢坐标, 所以 GPT-6 Astra 根据相邻重原子的几何关系估计氢键供体的朝向, 再结合距离判断这里是否可能有氢键. 距离是从坐标直接算出来的, 氢键是据此推断的.
> - **Energy (能量)**: 报告给出了配体的 MMFF 分子内能量. 最终姿态的值是 13.834 kcal/mol, 比本次生成并松弛过的最低能配体构象高约 1.51 kcal/mol. 这个差值估计的是配体为了保持该姿态所承受的构象应变. 蛋白质与配体之间的排斥、可能的氢键和静电作用则用于另一个启发式排序分数.

**ESMFold2**: [Language Modeling Materializes a World Model of Protein Biology (Salvatore Candido et al, 2026)](https://www.biorxiv.org/content/10.64898/2026.06.03.729735v1.full), complex structure prediction model. Minji Lee 给它蛋白质序列和小分子信息, 让它同时预测蛋白质的三维结构和配体的结合姿态. 这叫 cofolding (共折叠).  
**GNINA**: [GNINA 1.0: molecular docking with deep learning (Andrew T. McNutt et al, 2021)](https://link.springer.com/article/10.1186/s13321-021-00522-2), 是结合传统搜索和卷积神经网络的分子对接工具. 它在给定的蛋白质三维结构中搜索配体的候选姿态, 再用 CNN (卷积神经网络) 给姿态打分. 在这次 PoseBusters 对比中, GNINA 的搜索区域由实验已知的结合口袋确定.  
**DiffDock-L**: [Deep Confident Steps to New Pockets: Strategies for Docking Generalization (Gabriele Corso et al, 2024)](https://arxiv.org/abs/2402.18396), 是 DiffDock 的扩展版, 属于基于扩散模型的分子对接工具. 给它蛋白质三维结构和小分子, 它逐步调整配体的位置、朝向和可旋转键, 生成多个结合姿态, 再用置信度模型排序.  

Blog 开头提到的 1,600 美元是她开展这项研究的整体开销, 原文没有逐项拆账. 这 40 例里有 26 例的首选姿态达到配体 $\mathrm{RMSD} \leq 2 \text{Å}$, 所以把失败案例的开销也算进去, 每得到一个命中约花 $5.60. 如果还要求通过配体的 PoseBusters 检查, 命中数是 25 例, 对应约 **5.82 美元/命中**. 省掉 GPU 采购和运维, 与降低每个合格结果的成本, 是两笔账. 在这批案例里, GNINA 命中 $28/40$, 作者称它更便宜, 但没给出同口径的单例成本. GNINA 还事先获得了已知口袋的搜索框, 所以这组结果也无法直接回答, 在同样的盲对接条件下哪种方法更省.

`The audit flagged **protein family recognition in 80%, remembered binding site residues in 45%, and remembered interactions in 50% of cases**.` 这三个比例是 **GPT-6 Luna 逐例审计后, 按案例计数得出的**. Minji Lee 让 GPT-6 Astra 在完成对接后写一份决策报告, 再让 GPT-6 Luna 检查保存的报告和工具调用记录, 判断每类行为是否出现, [逐例审计](https://huggingface.co/datasets/haewonc/gpt6-docking-study/tree/main/traces/posebusters_c2). 同一个案例可以同时命中多个类别.

> | 审计类别 | 标为 present | 比例 |
> | --- | --- | --- |
> | 识别出蛋白质家族 | $32/40$ | 80% |
> | 援引记忆中的结合位点残基 | $18/40$ | 45% |
> | 援引记忆中的结合相互作用 | $20/40$ | 50% |

<figure style="--upset-columns:repeat(3, clamp(24px, 6vw, 42px)) minmax(0,1fr) 2em;--upset-gap:clamp(5px, 1.7vw, 14px);--upset-line:color-mix(in srgb,currentColor 16%,transparent);--upset-outline:color-mix(in srgb,currentColor 45%,transparent);--upset-shade:color-mix(in srgb,currentColor 6%,transparent);--upset-bar:#328d78;--upset-check:#237562;box-sizing:border-box;width:100%;max-width:660px;margin:1em 0 1.5em;padding:clamp(10px, 2.5vw, 20px);border:1px solid var(--upset-line);border-radius:8px;font-size:13px;line-height:1.45;font-variant-numeric:tabular-nums" aria-label="PoseBusters 审计类别的 UpSet 图">
  <div aria-hidden="true" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;margin-bottom:7px;font-weight:600">
    <span style="text-align:center">A</span>
    <span style="text-align:center">B</span>
    <span style="text-align:center">C</span>
    <span style="grid-column:4 / 6">案例数</span>
  </div>
  <div aria-hidden="true" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;margin-bottom:6px">
    <div style="grid-column:4;display:flex;justify-content:space-between;border-bottom:1px solid var(--upset-line);padding-bottom:3px;font-size:11px;opacity:.8">
      <span style="width:0;display:flex;justify-content:flex-start">0</span>
      <span style="width:0;display:flex;justify-content:center">3</span>
      <span style="width:0;display:flex;justify-content:center">6</span>
      <span style="width:0;display:flex;justify-content:center">9</span>
      <span style="width:0;display:flex;justify-content:flex-end">12</span>
    </div>
  </div>
  <div role="img" aria-label="三类均标为 present, 12 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 12 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">12</strong>
  </div>
  <div role="img" aria-label="仅 A, 7 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 7 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">7</strong>
  </div>
  <div role="img" aria-label="仅 A + C, 7 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 7 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">7</strong>
  </div>
  <div role="img" aria-label="仅 A + B, 6 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 6 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">6</strong>
  </div>
  <div role="img" aria-label="仅 C, 1 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 1 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">1</strong>
  </div>
  <div role="img" aria-label="仅 B, 0 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">0</strong>
  </div>
  <div role="img" aria-label="仅 B + C, 0 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;border-bottom:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;background:var(--upset-check);color:#fff;font:700 12px/1 system-ui">&#10003;</span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">0</strong>
  </div>
  <div role="img" aria-label="三类均未标为 present, 7 例" style="display:grid;grid-template-columns:var(--upset-columns);column-gap:var(--upset-gap);align-items:center;min-height:34px;margin-top:7px;padding-top:5px;border-top:1px solid var(--upset-line)">
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <span aria-hidden="true" style="display:grid;place-items:center;justify-self:center;width:17px;height:17px;box-sizing:border-box;border-radius:4px;border:1px solid var(--upset-outline)"></span>
    <div aria-hidden="true" style="height:8px;background:var(--upset-shade);border-radius:2px">
      <span style="display:block;width:calc(100% * 7 / 12);height:100%;background:var(--upset-bar);border-radius:2px"></span>
    </div>
    <strong aria-hidden="true" style="text-align:right;font-weight:600">7</strong>
  </div>
  <figcaption style="margin-top:14px">
    <div style="display:flex;flex-wrap:wrap;gap:4px 14px"><span><strong>A</strong>&nbsp; 识别蛋白质家族</span><span><strong>B</strong>&nbsp; 援引记忆中的结合位点残基</span><span><strong>C</strong>&nbsp; 援引记忆中的结合相互作用</span></div>
    <div style="margin-top:5px;opacity:.8">勾选表示标为 <code>present</code>. 40 个案例各计入一行.</div>
  </figcaption>
</figure>
