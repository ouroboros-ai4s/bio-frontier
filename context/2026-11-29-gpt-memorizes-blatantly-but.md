---
tags:
  - source
---

# What GPT Remembers When it Docks

> 本文以 Minji Lee 于 **2026.11.27** 发布的 [GPT memorizes blatantly but...](https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/) 为主要原始证据, 对照专用工具分析 **GPT-6 Astra** 在蛋白质与小分子对接中的表现. 旨在研究 **通用模型在多大程度上依赖已记住的知识, 能否泛化到更陌生的结合口袋, 以及增加推理时采样能否让模型找到更好的构象, 并把它排在首位**.

- [What GPT Remembers When it Docks](#what-gpt-remembers-when-it-docks)
  - [PoseBusters Docking and Memorization](#posebusters-docking-and-memorization)
  - [OpenBind Tests Generalization](#openbind-tests-generalization)
  - [OpenBind Inference-Time Scaling](#openbind-inference-time-scaling)

1. **PoseBusters 基准对比**: 把 Astra 的首选构象与实验结构对照, 比较它和专用工具的命中率. 同时审查 Astra 的报告和工具记录, 看它在解题时引用了哪些已有知识.
2. **OpenBind 泛化测试**: 分别在有结合态结构参考和缺少这类参考的条件下测试对接, 比较首选构象的成功率, 以及前 10 个候选中至少有一个成功的比例.
3. **推理时扩展 (inference-time scaling)**: 在一组 AF3 首选预测失败的案例上, 将候选数扩到 100 个, 比较 Astra 和 AF3 各自最好的候选随采样增加改善了多少. 这里用实验结构事后判定哪个候选最好, 所以衡量的是模型能否搜到好构象. 模型能否自己选中它, 由首选结果衡量.

## PoseBusters Docking and Memorization

[[2026-11-29-posebusters-docking-and-memorization]] 笔记梳理了 Minji Lee 的 **PoseBusters 盲对接与记忆审计实验**. 她给 GPT-6 Astra 提供蛋白质结构和小分子配体信息, 让它在未指定结合口袋的情况下提交首选配体姿态, 再用配体 RMSD 和 PoseBusters 有效性检查评估结果, 并与 DiffDock-L、ESMFold2 和 GNINA 比较. 她还用 **GPT-6 Luna** 逐例审查 GPT-6 Astra 的决策报告和工具调用记录, 统计模型在哪些案例中识别了蛋白质家族、援引了记忆中的结合位点残基或相互作用. 三类标记在 12 个案例中同时出现, 但这项审计无法量化记忆对对接成绩的贡献.

## OpenBind Tests Generalization

[[2026-11-29-openbind-tests-generalization]] 笔记梳理了 Minji Lee 的 **OpenBind 对接泛化实验**. 她从同一受体的数据中选出 50 个化合物, 覆盖不同的结合区域, 分别给 GPT-6 Astra 提供 **holo (结合态)** 和 **apo (未结合态)** 受体结构. 她比较了**模型按置信度排出的首选是否合格**, 以及**前 10 个候选中是否至少有一个合格姿态**. 两种条件下, GPT-6 Astra 都有生成了合格姿态却没把它排在首位的案例, apo 条件下连找到合格姿态的案例也更少. OpenBind 整批数据在训练截止后发布, 但其中许多结构此前已在 PDB 公开, 因此实际训练数据的隔离程度仍无法确认.

## OpenBind Inference-Time Scaling

[[2026-11-29-openbind-inference-time-scaling]] 笔记梳理了 Minji Lee 的 **OpenBind 推理时扩展实验**. 她从 AF3 在 apo 条件下首选失败的案例中随机抽出 10 个化合物, 让 GPT-6 Astra 和 AF3 各生成 100 个候选构象, 再用实验结构评估候选数从 1 增至 10、100 时, 每例能找到的最好姿态改善了多少. 扩大候选集后, 两种方法的事后最小 RMSD 中位数接近, AF3 达到联合成功判据的案例更多. 两种方法按置信度排出的首选都没有命中, 因此这组实验观察到的改善主要体现在候选集里能找到更好的姿态.
