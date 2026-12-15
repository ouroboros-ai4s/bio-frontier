---
tags:
  - source
---

# Gamow Labs · 从 GRETA 候选到机器人铁死亡筛查

Gamow Labs 于 **2026-12-07** 发布 *Autonomous Sim-to-Real Ferroptosis Screening in Human Fibroblasts*，作者 Ben Reilly、Bryan McCarty、Jeff Hsu 和 Dave Simpson。材料是公司研究文章，展示 AI 辅助选药、MuJoCo 工作站仿真、安全编译、机器人执行以及原始孔板数据审计。公司没有把它作为独立同行评审论文或预印本发布。[Gamow Labs 原文](https://gamowlabs.com/verifiable-sim-to-real-ferroptosis-rollout) · [GRETA 图谱背景](https://gamowlabs.com/greta-finding-new-uses-for-old-drugs)

## 一次实验包含的四个环节

| 环节 | 发布中记录的工作 | 证据页 |
| --- | --- | --- |
| 从既有图谱选候选 | 在已测得的 IMR-90 药物转录响应中评分，从 2,371 种化合物选出 10 个候选诱导剂和 4 个候选保护剂，并设置铁死亡对照。 | [[2026-12-15-gamow-ferroptosis-candidate-selection]] |
| 从仿真编译到实机 | 在 MuJoCo 数字孪生中模拟工作站动作，用安全编译检查板位、碰撞、仪器交接和揭盖预算，再让机器人执行实验。 | [[2026-12-15-gamow-ferroptosis-sim-to-real]] |
| 分析发光读数 | 在 16 小时细胞活性筛查里检查 Fer-1 救援，发现诱导剂板的行列空间偏差，校正后保留 RSL3 和 YM155。 | [[2026-12-15-gamow-ferroptosis-plate-audit]] |

实验使用 IMR-90 人肺成纤维细胞、CellTiter-Glo（CTG）ATP 发光读数及 ferrostatin-1（Fer-1）药理救援。CTG 亮度作为存活细胞活性的代理。Fer-1 能救援符合铁死亡假说的响应，但单独依赖 Fer-1 救援和细胞活性读数不足以确定死亡机制。

## 这次实验实际支持的发现

在诱导剂板的板位校正和公司列出的板内检查后，阳性对照 RSL3 与候选 YM155 留下剂量依赖的细胞活性下降和 Fer-1 救援。YM155 的拟合 EC50 为 **0.78 μM**，$R^2=0.96$。这是一次真实细胞实验里值得跟进的公司报告结果。作者同时提醒，单次活性实验不足以确认 YM155 在该体系中通过铁死亡作用，需要直接检测铁依赖脂质过氧化等机制证据。[实验结果和附录审计表](https://gamowlabs.com/verifiable-sim-to-real-ferroptosis-rollout)

候选筛选借助 GRETA 的既有转录组，但筛选名单不是新的 AI 生成实验数据；将名单交给机器人跑完，也不等于系统已经从反馈中自我改进。发布中没有前后两轮学习对照，无法据此判断模型是否因这次实验而提升了后续选药能力。

## 可复核材料与边界

公司页面公开了实验目的、候选名单、剂量反应图、部分孔板图、自动化流程图和诱导剂的校正审计表。报告还说声波移液器的传输日志与板位偏差不一致，故作者把偏差归于细胞铺板或其他批次处理异质性。公开网页并没有提供可下载的完整孔级原始数据、全部机器人日志或完整安全编译规则，外部读者难以独立重算所有结论。

公众账号还结合仪器目录、BMS 与 Medra 合作等资料讨论行业闭环能力。这些属于生态背景，与本实验的原始证据和评估协议不同，详见公众号来源 [[2026-12-15-gamow-labs-company-profile]]。

整篇结果适合解读为一条具体实验流程和一项经过同板空间校正的 YM155 候选信号。把“自动完成一次候选筛选与读数审计”推进为“可自我进化的实验系统”，还需要明确的反馈更新机制，以及更新前后在独立实验上的可比较收益。
