---
tags:
  - evidence
---

# Phylo · 蛋白复合物复位

总览见 [[2026-12-08-llms-can-learn-pdb-files-and-3d-geometry]]。本笔记对应双链复位、接触提示、输出格式和推理强度对照。[原文](https://phylo.bio/research/llm-protein-structure#other-models) · [数据与附录](https://phylo.bio/research/llm-protein-structure.md)

> Four contact pairs change that: they fix where the moved chain must go, and a solver that sees only the pairs puts it back 90% of the time.
>
> 四对接触改变了任务条件。它们约束了移动链应该回到的位置，只看到这些接触对的求解器也能在 90% 的案例中将它放回去。

## 无接触提示的复位

作者从已知复合物取出两条折好的链，固定链 A，把链 B 旋转和平移后交给模型。三组样本为 **20 个知名旧复合物、20 个冷门旧复合物和 44 个新公开的二聚体**。评分用只基于 Cα 的 DockQ，结合恢复的天然接触比例、界面误差和链 B 整体位姿误差，以 **≥ 0.23** 为可接受。原文沿用了全原子 DockQ 的阈值，此处测的是主链条件下的复位。[原文方法](https://phylo.bio/research/llm-protein-structure#appendix) · [无接触提示结果](https://phylo.bio/research/llm-protein-structure#dock_blind)

当输出为刚体变换时，Fable 在知名组复位 **10/20**，在冷门旧组与新组分别为 **0/20、0/44**。GPT-6.2 Astra 在知名组与新组为 **5/20、1/44**。同样无提示，Fable 若重写 PDB，知名组为 **6/20**。作者给出的血红蛋白示例里，Fable 在回复中识别出了 α、β 链。表现随体系熟悉度变化，与模型利用已有结构知识的解释相容。[无接触提示结果](https://phylo.bio/research/llm-protein-structure#dock_blind) · [PDB 输出对照](https://phylo.bio/research/llm-protein-structure#memory)

![无接触提示时，知名复合物与新复合物的复位比例](images/2026-12-08-phylo-docking-no-contacts.png)

## 给四对接触后，输出形式影响得分

作者从真实界面提供四对跨链接触残基，原文把 Cα 距离在 8 Å 内的残基对定义为接触。只利用这些接触的求解器已能在新二聚体上达到约 **90%**。下表是同一组 44 个新二聚体的可接受复位比例，场景输出只给链 B 在层级坐标表示中的位姿。[原文主图](https://phylo.bio/research/llm-protein-structure#docking-fig) · [附录输出格式](https://phylo.bio/research/llm-protein-structure#app_formats)

| 模型 | 重写 PDB | 只输出刚体变换 R、t | 层级场景，完整主链 |
| --- | ---: | ---: | ---: |
| Fable 5.2 | 89% | 89% | 82% |
| GPT-6.2 Astra | 45% | 93% | 89% |
| GPT-6.2 Sol | 30% | 84% | 82% |
| Muse Spark 1.3 | 55% | 77% | 36% |
| Opus 5.5 | 45% | 25% | 39% |

![给四对接触时，不同输出格式的复位结果和求解器基线](images/2026-12-08-phylo-docking-output-formats.png)

重写 PDB 时，Astra 和 Sol 在四接触条件下分别有 **43%**、**57%** 的回复缺少可解析的链 B。作者记录到有些回复拒绝逐行改写，或返回代码而非所需坐标。不可解析的回复计失败。因此百分比同时包含几何复位与完成指定输出格式的能力。Opus 5.5 在刚体变换格式下反而下降，原因尚未明确。[原文主图](https://phylo.bio/research/llm-protein-structure#docking-fig) · [不可解析回复](https://phylo.bio/research/llm-protein-structure#app_unread)

## 推理强度与样本范围

作者报告，提高推理强度后，Fable、Opus 5.5 与 GPT-6.2 Sol 在接触提示条件下复位成功数增加。最低强度时，Sol 的典型回复已有约 700 个思考 token，Fable 约 1,700 个，Opus 5.5 在这项任务的最低设置不输出思考。另一项对照中，对 20 个知名复合物给一个接触并提高强度，Fable 在中、高强度分别为 **11/20**、**13/20**。这个子集每多一个成功案例就变动 5 个百分点。[附录推理强度](https://phylo.bio/research/llm-protein-structure#effort_onecontact)

44 个新二聚体中有 40 个是同源二聚体，其中 30 个具有天然二重对称性。附录另外报告了利用该对称性假设的求解器。四对已知接触来自目标位姿，约束越充分，任务越接近带线索的几何复位。原文的无接触结果与有接触结果应各自对应其信息条件。[附录按样本、接触数与强度分组](https://phylo.bio/research/llm-protein-structure#dock_main)
