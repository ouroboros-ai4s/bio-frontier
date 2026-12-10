---
tags:
  - source
---

# LLMs can learn PDB files and 3D geometry

Phylo Research 于 **2026-12-08** 发布此文，作者为 Xinming Tu（Phylo）和 Xi Fu（哥伦比亚大学）。研究以纯文本结构坐标为输入，测试通用语言模型在无工具条件下能完成哪些蛋白质结构任务。[官方原文](https://phylo.bio/research/llm-protein-structure) · [官方 Markdown 与图表数据](https://phylo.bio/research/llm-protein-structure.md) · [作者公开的提示、回复、评分和代码](https://github.com/phylobio/llm-protein-structure)

> What they learned is still local: they cannot yet fold a new protein, or fit two chains together without clues, unless they have seen it or a relative.
>
> 模型学到的仍是局部几何。如果此前没见过该蛋白或其亲缘结构，它们还无法折叠一个新蛋白，也无法在没有线索时把两条链拼在一起。

作者此前用下一氨基酸预测研究 Claude 的蛋白质序列能力。这次把输入推进到原子坐标，分别测试单步局部几何、整链结构和两条链的相对位姿。三项任务给模型的信息和评分尺度不同。[此前的序列研究](https://xinmingtu.cn/blog/2026/claude-opus-5-5-protein-sequences/)

## 下一残基与局部几何

旋转和平移后的 90 个结构中，Fable 5.2 与 Opus 5.5 的 ψ 角误差中位数为 **3.8°、5.7°**，片段基线为 **9.3°**。按作者划分的 41 个训练截止后公开的实验结构上，误差分别为 **4.4°、5.9°、12.1°**。Fable 的预测在换坐标系后仍较稳定。把坐标改写成普通表格，两款模型相对基线的优势消失。推理强度提高后，Fable 在 API 返回思考 token 的案例中误差上升。[[2026-12-08-phylo-next-residue-and-local-geometry]] · [原文实验](https://phylo.bio/research/llm-protein-structure#learned-pdb)

## 整链结构续写

给定真实前 20 个残基和全序列后，Fable 在有早期亲缘模板的 13 条链上得分 **0.61**，模板复制为 **0.63**。在未检索到早期模板的 28 条链上，Fable 的 Cα-lDDT 为 **0.37**，ESMFold 为 **0.87**。附录的短程续写也显示，坐标准确度会随续写距离下降，文件格式会改变漂移出现的速度。[[2026-12-08-phylo-whole-chain-continuation]] · [原文实验](https://phylo.bio/research/llm-protein-structure#local)

## 蛋白复合物复位

无接触提示时，Fable 用刚体变换复位了 **10/20** 个知名复合物，在 **44** 个新二聚体上为 **0/44**。给定四对来自真实界面的接触后，仅用接触约束的求解器已达到约 **90%**。在该条件下，GPT-6.2 Astra 从重写 PDB 的 **45%** 提高到只输出刚体变换的 **93%**。这组分数衡量给定位置信息后的复位能力，并受回复能否解析影响。[[2026-12-08-phylo-protein-complex-repositioning]] · [原文实验](https://phylo.bio/research/llm-protein-structure#other-models)

## 证据范围

随机更换坐标系、新公开的实验结构和跨格式对照，共同约束了逐字复现原坐标的解释。作者根据模型行为推断预训练学到了 PDB 格式和局部几何。训练数据未公开，有些新结构的序列、亲缘结构或 AlphaFold 预测此前已可获得。作者在讨论里进一步推测通用模型可能借助扩展预训练提升整链预测，这是他们提出的研究判断。[原文讨论](https://phylo.bio/research/llm-protein-structure#discussion) · [原文附录](https://phylo.bio/research/llm-protein-structure#appendix)

证据笔记里的 6 张 PNG 由原文的图表组件静态渲染。交互版本和作者公开的数值见官方页面。[官方原文](https://phylo.bio/research/llm-protein-structure) · [官方 Markdown](https://phylo.bio/research/llm-protein-structure.md)
