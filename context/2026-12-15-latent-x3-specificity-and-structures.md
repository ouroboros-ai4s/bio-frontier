---
tags:
  - evidence
---

# Latent-X3 · 同源蛋白选择性与实验结构

总览见 [[2026-12-15-latent-x3-zero-shot-antibody-design]]。本篇对应技术报告 §2.4–2.5、图 4–5、补充方法 §S3、§S9 和结构统计。[技术报告第 10–11 页](https://www.latentlabs.com/wp-content/uploads/2026/12/Latent-X3-Technical-Report.pdf#page=10)

## 七组同源蛋白面板

作者对七个治疗相关靶标设计抗体，并将意图靶标和指定的人类同源蛋白一起用 SPR 测量。48 个设计/格式组合针对每个靶标进行评估，格式包括 VHH 和 IgG。

| 目标 | 对应同源物或比较范围 | 无确认同源物结合 / on-target binder |
| --- | --- | ---: |
| IL-17A | 同源细胞因子 | 33 / 34 |
| PD-L1 | PD-L2 | 6 / 6 |
| TGF-β1 | TGF-β2、TGF-β3 | 64 / 69 |
| CEACAM6 | CEACAM5 | 5 / 5 |
| EGFR | HER2、HER3 | 3 / 3 |
| EphA2 | EphA3、EphA4、EphA5、EphA7 | 5 / 5 |
| CEACAM5 | CEACAM6 | 1 / 1 |
| 合计 | 七组面板 | **117 / 123** |

95% 的分母是已经通过 on-target 结合判据的 **123 个 binder**。其中六个在至少一种所测同源物上有确认结合。结果不是 95% 的全部设计无交叉反应，也不是对全人类蛋白组的检测。

各面板的 on-target binder 数量各异。作者报告 IL-17A 的 34 个里 33 个达到面板选择性，TGF-β1 的 69 个里 64 个达到，其他五个面板全部达到。TGF-β1 与 TGF-β2/TGF-β3 在设计热点周围有些位点仅差两个残基，仍有 64/69 项没有确认对同源物结合。这些结果说明该面板上的精细识别能够跨过若干近缘序列差异，不能外推为未经测量同源物的普遍安全保证。

报告对目标分子结合的 hit 判据也不是单纯看“出现传感信号”。补充方法 §S3.4 要求阳性结合判断、拟合 $K_D < 1\,\mu\mathrm{M}$，并规定 Carterra 响应阈值、拟合残差和理论 $R_{\max}$ 最低观测响应等条件。未确认结合不是亲和力为零，而是未达到该实验的确认判据。某些 apparent affinity 也可能受多价效应影响。

## 三个结构验证案例

| 复合物 | 方法与分辨率 | 设计与实验 Cα RMSD | 结合亲和力 |
| --- | --- | ---: | ---: |
| LL_struc_Q7–14-3-3β | X-ray，2.8 Å | 1.3 Å | 7 nM |
| LL_struc_M4–TIGIT | Cryo-EM，2.8 Å | 0.9 Å | 2.3 nM |
| LL_struc_H9–SOMA | Cryo-EM，3.3 Å | 1.1 Å | 0.4 nM |

RMSD 是对匹配抗原和抗体可变区原子作一次刚体拟合后计算的 Cα 均方根偏差，不能脱离原子匹配方式、分辨率和复合物数量读作所有候选平均误差。三个复合物各自都观察到目标抗体占据预定表位和方向。报告给出的 DockQ 是 0.80、0.88、0.81，并在补充信息中提供 X-ray 和 cryo-EM 的数据收集、精修和验证统计。两个 cryo-EM Fab 的变量区原由设计序列构建，复合物另含抗 κ 轻链纳米抗体。

三例结构把序列设计模型连接到实验分子结构，是对结合姿态和界面预测的直接核验。它们不意味着 123 个选择性 binder 或 24 个基准靶点的所有候选都已解决结构。

## 证据范围

选择性与结构的实验问题互补。SPR 面板问“命中的抗体会不会结合选定近缘蛋白”，三种复合物问“代表性 binder 是否落在设计表位及方向上”。前者含有多分子和近缘目标的范围，后者含有高分辨率结构却只有三个个案。结合两者能检查设计精确性，但不提供全组的结构确证或体内脱靶谱。[补充结合判据，第 29 页](https://www.latentlabs.com/wp-content/uploads/2026/12/Latent-X3-Technical-Report.pdf#page=29) · [图 4 与结构描述，第 10 页](https://www.latentlabs.com/wp-content/uploads/2026/12/Latent-X3-Technical-Report.pdf#page=10) · [结构统计，第 35–37 页](https://www.latentlabs.com/wp-content/uploads/2026/12/Latent-X3-Technical-Report.pdf#page=35)
