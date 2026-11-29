---
tags:
  - source
---

# What GPT Remembers When it Docks

> 本文以 Minji Lee 于 **2026.11.27** 发布的 [GPT memorizes blatantly but...](https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/) 为主要原始证据, 对照专用工具分析 **GPT-6 Astra** 在蛋白质与小分子对接中的表现. 旨在研究 **通用模型在多大程度上依赖已记住的知识, 能否泛化到更陌生的结合口袋, 以及增加推理时采样能否让模型找到更好的构象, 并把它排在首位**.

1. **PoseBusters 基准对比**: 把 Astra 的首选构象与实验结构对照, 比较它和专用工具的命中率. 同时审查 Astra 的报告和工具记录, 看它在解题时引用了哪些已有知识.
2. **OpenBind 泛化测试**: 分别在有结合态结构参考和缺少这类参考的条件下测试对接, 比较首选构象的成功率, 以及前 10 个候选中至少有一个成功的比例.
3. **推理时扩展 (inference-time scaling)**: 在一组 AF3 首选预测失败的案例上, 将候选数扩到 100 个, 比较 Astra 和 AF3 各自最好的候选随采样增加改善了多少. 这里用实验结构事后判定哪个候选最好, 所以衡量的是模型能否搜到好构象. 模型能否自己选中它, 由首选结果衡量.
