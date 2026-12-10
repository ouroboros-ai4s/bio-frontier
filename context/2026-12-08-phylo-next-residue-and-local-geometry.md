---
tags:
  - evidence
---

# Phylo · 下一残基预测与局部几何

总览见 [[2026-12-08-llms-can-learn-pdb-files-and-3d-geometry]]。本笔记对应下一残基预测、旋转对照及该任务的推理强度实验。[原文](https://phylo.bio/research/llm-protein-structure#learned-pdb) · [数据与附录](https://phylo.bio/research/llm-protein-structure.md)

> We give a model the start of a protein backbone as a PDB file and ask it to write the next residue's coordinates.
>
> 我们把一段蛋白质主链的开头以 PDB 文件交给模型，请它写出下一残基的坐标。

## 任务与评分

给模型一段已知主链的文本坐标，让它续写下一残基。评估的是切点残基的 **ψ 主链二面角**，即描述下一残基氮原子相对当前主链朝向的角度。作者省去切点的氧原子，因为它所在的平面会直接泄露所测角度。片段基线从相似的已知结构短片段借用下一步的 ψ 角。主实验给坐标做了随机旋转和平移，同一结构的真实 ψ 角在变换前后相同。[原文任务与评分](https://phylo.bio/research/llm-protein-structure#appendix)

共 90 个蛋白，每个 3 个切点，即 270 次预测。作者把 **2026-08-01 之后公开实验结构**的 41 个蛋白列为新结构组，共 123 个切点。ψ 角误差取中位数，95% 区间按蛋白做 bootstrap，同一蛋白的三个切点由此保留在同一个重采样单位内。无法解析的回复计为 180°。[原文主图](https://phylo.bio/research/llm-protein-structure#psi_pdb) · [评分细则](https://phylo.bio/research/llm-protein-structure#appendix)

| ψ 绝对误差中位数 [95% 区间] | 90 个蛋白 | 41 个新结构 |
| --- | ---: | ---: |
| Fable 5.2 | 3.8° [3.3°, 4.6°] | 4.4° [3.3°, 5.9°] |
| Opus 5.5 | 5.7° [4.6°, 6.8°] | 5.9° [4.6°, 7.5°] |
| 片段匹配基线 | 9.3° [7.6°, 12.5°] | 12.1° [7.8°, 17.5°] |

![90 个蛋白及 41 个新结构的下一残基 ψ 角误差](images/2026-12-08-phylo-next-residue.png)

优势主要出现在螺旋之外。原文报告这些局部结构上的片段基线误差约为 15°–19°，Fable 约为 5°–6°。开放权重模型里，DeepSeek V4.1 Flash 和 Qwen 3.8 在带指令条件下误差约为 16°，改用纯文本续写后约为 12°，对应子集的基线为 9.4°。主图的全样本和纯续写的 71 个蛋白子集应分别读。[主图](https://phylo.bio/research/llm-protein-structure#psi_pdb) · [开放权重模型对照](https://phylo.bio/research/llm-protein-structure#app_openweight)

## 同一结构换一种文本格式

以下对照使用匹配的 71 个蛋白，同组片段基线为 **9.4°**。PDB 与 mmCIF 都逐原子标记，普通表格以残基为行，省略原子和残基标签，将坐标写到小数点后两位。补回氧原子后，Opus 的误差从 71.8° 降到 20.0°。格式改动同时涉及标签、布局和精度，实验未做逐项消融。附录另测了用主链角度表而非笛卡尔坐标预测下一角度，多款模型达到约 6°–9°。[格式对照](https://phylo.bio/research/llm-protein-structure#formats_small) · [角度表对照](https://phylo.bio/research/llm-protein-structure#app_angles)

| 输入格式 | Fable 5.2 | Opus 5.5 |
| --- | ---: | ---: |
| PDB | 3.8° | 6.1° |
| mmCIF | 5.2° | 6.2° |
| 坐标表 | 12.2° | 71.8° |
| 坐标表，补回氧原子 | 11.1° | 20.0° |

![匹配的 71 个蛋白在四种输入格式下的 ψ 角误差](images/2026-12-08-phylo-input-formats.png)

## 坐标变换与重复测量

在 49 个较早公开的蛋白上，Fable 对原坐标与随机旋转后坐标的误差分别为 **3.7°、3.6°**。作者另在 71 个蛋白上固定每个蛋白的第一个切点，每种条件重复 8 次，比较同一蛋白的预测角度两两绝对差的中位数。相对重复输入原文件，旋转使 Fable 的离散度增加约 **0.3°**，95% 区间约为 **−0.2° 至 +0.7°**。仅改原子序号与 B-factor 增加约 **0.6°**。DeepSeek 和 Qwen 在重复原文件时相当稳定，随机旋转却分别多产生约 **13°**、**17°** 的离散度。[旋转实验](https://phylo.bio/research/llm-protein-structure#geometry) · [附录各模型结果](https://phylo.bio/research/llm-protein-structure#app_equiv_all)

![Fable 5.2 在原坐标和随机旋转条件下的重复预测离散度](images/2026-12-08-phylo-rotation-variability.png)

角度本身在刚体变换下保持不变。作者结合旋转示例里的输出坐标，以及重复测量中的角度稳定性，将 Fable 的行为描述为**近似 SE(3) 等变**。重复测量的汇总统计量是预测 ψ 角的离散度。新结构也可能有先前公开的序列、亲缘结构或预测坐标。[变换示例](https://phylo.bio/research/llm-protein-structure#rotation-fig) · [附录的限制说明](https://phylo.bio/research/llm-protein-structure#appendix)

## 推理强度

在新结构组的 123 个切点上，Fable 在中等强度时有 57 个回复含思考 token。对这 57 个相同切点，低强度的误差中位数为 **3.9°**，中等强度升到 **23.0°**。在其余 66 个切点上，中位数从 **5.3°** 变为 **4.8°**。高强度时，Fable 在 **112/123** 个切点上误差增大。Opus 5.5 随强度提高从 **5.9°** 升到 **13.4°**，GPT-6.2 Sol 则从 **21.1°** 降到 **11.1°**，接近同组片段基线。57 个切点按中等强度回复的元数据事后分组，作者只观察到 token 数和答案。[原文推理强度实验](https://phylo.bio/research/llm-protein-structure#thinking) · [配对数据](https://phylo.bio/research/llm-protein-structure#think_scatter)
