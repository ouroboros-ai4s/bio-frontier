---
tags:
  - evidence
---

# Phylo · 整链结构续写

总览见 [[2026-12-08-llms-can-learn-pdb-files-and-3d-geometry]]。本笔记对应整链递归续写，以及附录的 30 残基续写对照。[原文](https://phylo.bio/research/llm-protein-structure#local) · [数据与附录](https://phylo.bio/research/llm-protein-structure.md)

> We gave models the first 20 residues and the full sequence of a protein released after their training, and asked for the rest of the chain, 25 residues at a time, each round continuing from the model's own output.
>
> 我们给模型提供训练截止后公开的蛋白质的前 20 个残基和完整序列，请它每轮续写 25 个残基，直至补完整条链。每轮都接着模型自己上一轮的输出往下写。

## 整链任务与亲缘模板对照

41 条链的实验结构都在作者标定的训练截止后公开。模型收到真实起始主链和完整序列，余下结构需要递归续写。评估用 **Cα-lDDT**，取值 0 至 1，比较真实结构中相距 15 Å 内的 Cα 残基对的距离被保留到什么程度。这包含序列上相隔很远、折叠后彼此接近的残基对。作者按能否检索到截止前已公开的亲缘结构分组，另给出 ESMFold 和直接复制亲缘模板的对照。[原文任务与评分](https://phylo.bio/research/llm-protein-structure#local) · [整链分组数据](https://phylo.bio/research/llm-protein-structure#chain)

| Cα-lDDT 中位数 [95% bootstrap 区间] | 有已知亲缘结构（13 条） | 未找到已知亲缘结构（28 条） |
| --- | ---: | ---: |
| ESMFold | 0.92 [0.88, 0.96] | 0.87 [0.69, 0.93] |
| 复制亲缘结构 | 0.63 [0.61, 0.76] | — |
| Fable 5.2 | 0.61 [0.50, 0.69] | 0.37 [0.35, 0.47] |
| Opus 5.5 | 0.38 [0.34, 0.44] | 0.28 [0.22, 0.36] |
| Gemini 4 Carbon | 0.36 [0.31, 0.37] | 0.32 [0.26, 0.34] |
| GPT-6.2 Sol | 0.34 [0.25, 0.36] | 0.28 [0.26, 0.32] |
| GPT-6.2 Astra | 0.33 [0.27, 0.37] | 0.29 [0.25, 0.32] |

![有无已知亲缘模板两组的整链 Cα-lDDT](images/2026-12-08-phylo-whole-chain-lddt.png)

有亲缘模板组里，Fable 的中位数与复制模板接近，两个区间重叠。这组结构的结果与利用已知折叠相容。无已知亲缘模板组里，Fable 与 ESMFold 相差 **0.50**，原文给出的理想单螺旋参考值为 **0.23**。同组示例 9TVB 中，Fable 为 **0.37**，ESMFold 为 **0.89**。分组来自作者的检索流程，实际训练语料里的亲缘结构与计算预测仍不明。[整链结果](https://phylo.bio/research/llm-protein-structure#chain) · [附录的限制说明](https://phylo.bio/research/llm-protein-structure#appendix)

## 从一个残基到三十个残基

附录另外给出前 20 个真实残基，请模型续写接下来的 30 个残基。指标是从切点起，连续多少个预测残基的 Cα 能留在各自真实位置的 2 Å 内。该试验含 51 个蛋白，其中知名蛋白 9 个、较早公开的冷门蛋白 20 个、新蛋白 22 个。这里报的是**连续残基数的均值**。[附录续写图](https://phylo.bio/research/llm-protein-structure#app_continue)

| 格式 | Fable 5.2 | Opus 5.5 |
| --- | ---: | ---: |
| PDB | 4.9 | 5.4 |
| mmCIF | 9.5 | 5.5 |
| 坐标表 | 1.9 | 1.6 |

Fable 在 mmCIF 中续写最远，全部蛋白均值为 **9.5**，95% 区间为 **7.2–11.8**，新蛋白组均值为 **6.9**。下一残基实验里，Fable 的 PDB 角度误差低于 mmCIF。前者按单步二面角评分，后者按连续坐标距离评分。整链任务又将上一轮预测作为输入，因而把单轮误差和跨轮传播一起计入最终分数。[[2026-12-08-phylo-next-residue-and-local-geometry]] · [附录续写图](https://phylo.bio/research/llm-protein-structure#app_continue)
