---
tags:
  - evidence
---

# CryoAnalysisBench · 从原始影片重建三维密度图

总览见 [[2026-12-11-cryoanalysisbench]]。本笔记对应论文 §3.1、图 3、§4.1–4.2 及附录 A.3。[论文结果](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=5)

## 任务、输入与输出

50 道题从冷冻电镜采集后的原始影片出发。每段影片记录同一视野的多帧二维图像，分子颗粒以不同朝向出现。Codex 收到任务指令、影片、文件与交付位置，以及题目提供的采集参数或提示。交付物是三维密度图、用于验证的两份半图，以及附录所列的掩膜。三维密度图描述样品各个位置的重建信号。[论文 §1、图 2、附录 A](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=19) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

## Codex 如何工作

![原始影片经整理、颗粒分析和迭代重建，输出三维密度图](images/2026-12-11-cryoanalysisbench-map-reconstruction-workflow.svg)

1. **整理影片。** 代理检查采集说明和输入，处理拍摄期间的样本漂移，为后续颗粒分析准备图像。
2. **从图像提取颗粒。** 代理识别可能的颗粒并按外观分组，查看分类结果，决定哪些图像值得用于重建。
3. **迭代获得三维图。** 代理从不同朝向的二维信号恢复三维结构，结合中间结果判断粒子筛选和对称性假设是否合适，并比较候选图。
4. **交付和复核。** 代理在临时目录里保留中间结果，在指定目录更新当前最好的密度图和验证文件。论文记录了 Astra 在有无 RELION 两种条件下采用不同计算路线。[论文 §4、附录 A.2](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=8)

## 评分

**半图 FSC** 衡量同一数据集的两个独立半图在各空间频率上的一致性，作者用曲线与 **0.143** 阈值的交点报告分辨率。**与参照图对齐后的 FSC** 另外检查重建结果与专家图是否相符。综合分还考虑局部结构、局部分辨率和方向分辨率，因此一张图的整体 Å 数只是评分的一部分。[论文图 2、附录 A.3](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=20)

## 代表样本

下列分辨率统一取自论文图 3d 的图注面板，单位为 Å。团队在官网还列出使用校正半图口径的示例。[论文图 3](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=6) · [OpenAI 发布文](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

| 样本 | Astra | 专家 | Astra 综合分 |
| --- | ---: | ---: | ---: |
| 脱铁铁蛋白 | 1.56 | 1.54 | 0.99 |
| β-半乳糖苷酶 | 1.80 | 1.80 | 0.96 |
| 20S 蛋白酶体 | 2.03 | 2.10 | 0.93 |
| 70S 核糖体 | 2.68 | 2.90 | 0.94 |

20S 蛋白酶体的重建用时约 **3.5 小时**。图 2 的三种比较把评分差别说明得很清楚：Astra 的半图 FSC 分辨率为 **2.03 Å**，专家半图为 **2.10 Å**，Astra 图与专家图对齐后相互比较为 **2.16 Å**。前两项反映各自重建的内部一致性，第三项反映两张结果图之间的一致性。[论文图 2、§4.1](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=4)

## 软件对照与失败

论文图 3 的无 RELION 主结果中，Astra 与 Sol 的平均综合分分别是 **0.47** 和 **0.40**，耗时中位数分别为 **5.9 小时**和 **2.1 小时**。官网单独展示了 **30 道题**的 RELION 对照。在这组题上，Astra 无 RELION 时平均用时 **4.4 小时**，可用 RELION 时为 **8.8 小时**。无 RELION 条件下综合分 **>0.8** 的结果数约为有 RELION 条件的两倍。这一对照比较的是两种代理工具配置。[论文 §3.1、图 3](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=5) · [OpenAI 对照图说明](https://openai.com/index/reconstructing-molecular-structures-with-ai/)

六个四面体、八面体或二十面体对称样本的 Astra 综合分中位数为 **0.92**，不对称（C1）样本为 **0.37**。低于 **100 kDa** 的样本全部低于 **0.5**。作者还报告，超过 **60%** 的任务中，Astra 提交的图与存档图几乎或完全不相似。TRPV2 案例说明了原因之一：代理能提高输出半图之间的一致性，同时仍得到无法解释的结构。评价这类重建时，半图分辨率和参照图一致性需要一起看。[论文 §3.1、§4.2](https://cdn.openai.com/pdf/cryoanalysisbench.pdf#page=5)
