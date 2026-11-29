---
tags:
  - inference
---

# Inference on General Intelligence in Protein Biology

1. **部分研究者看好「general intelligence 补足 specialist tools 的能力缺口」.** General models 或许能利用更广泛的知识和推理能力, 处理 specialist models 训练较少覆盖的任务. 现有结果支持继续探索这个方向, 但在明确训练数据隔离、使用可比基线的条件下, 替代专用工具仍是预期. [[2026-11-28-watch-out-alphafold-claude-and-chatgpt-s-new-biology-skills-wow-scientists]]

2. **现有证据无法判断 general intelligence 的 protein 能力「有多少来自记忆, 有多少来自泛化」.** Claude 在多个家族的真实序列上优于打乱序列, 在作者估计晚于训练截止日期公开的样本上也有优势. GPT-6.2 则能为未公开的骨架设计与原序列明显不同的新序列. 这些结果削弱了模型只是背诵原序列的解释. 但两家的训练数据都无法独立核查, 模型是否见过测试序列本身或相似的序列、结构, 以及这些已有信息对结果贡献了多少, 仍然不清楚.
[[2026-11-28-claude-opus-5-5-protein-sequence-prediction]] · [[2026-11-28-conclusions-on-openai-gpt6-protein-design]]

3. **当前主流做法依然是「general intelligence 与 specialist tools 协作」.** 通用模型可以综合证据、提出可检验的研究假设, 并决定哪些方案值得推进. 专用模型和实验系统则把这些方案落实为候选和可测的结果. 这种分工让通用模型参与研究决策, 也让专用工具继续承担需要领域能力的计算和验证. [[2026-11-28-conclusions-on-openai-gpt6-protein-design]] · [[2026-11-29-design-and-validation-of-luciferases-by-claude]]

4. **潜在范式转变可能是把工作从 GPU 计算的「compute intensive」转为 API 调用的「token intensive」.** 如果通用模型能在设计质量和吞吐量相当的条件下接手算力密集的步骤, 团队就能减少 GPU 采购和维护、专用模型部署和更新的开销. 是否真的更省, 要按每个合格候选的总成本算, 把批量生成、重试和实验验证都计入. 如果项目主要卡在验证环节, 计算成本下降也未必能明显缩短研发周期. [[2026-11-28-inference-on-openai-gpt6-protein-design]]

5. **通用模型可能「已经能生成正确候选, 却还不会把它排在首位」.** 这个对于 protein ML 来说是比较反常的: 就搜索空间而言, 生成任务通常更难; 对于可靠地选出首位, 排序也可能是瓶颈. 生成可以靠搜索覆盖多种假设, 其中有一个成立就可能得到合格候选. 排序则要在没有实验答案时, 给这些候选打分, 并区分正确答案和看似合理的替代方案. 「通用模型可能已经能搜到正确候选, 但可靠排序仍会限制首选输出的质量」. [[2026-11-29-what-gpt-remembers-when-it-docks]]

6. **可用的领域先验, 可能决定通用模型在专业任务上能做到什么程度.** 先验可以来自与目标直接相关的已知结构、实验结果或领域约束, 帮助模型缩小需要探索的范围. 在 Dream-Folding-Bench 中, 已知同源结构为预测提供了空间参照. 有近缘模板时, 部分通用智能体能接近 AlphaFold 3, 缺少可用模板时差距明显扩大. [[2026-11-29-dream-folding-bench]]

7. **general intelligence 与 specialist tools 的能力分布, 可以通过逐任务对照来刻画.** 在每项任务里用同一批样本、相同的输入信息和评分规则比较两类模型, 再按任务和输入形式观察它们的相对表现. RawSci-Bench 中, 通用模型已能在部分稀疏或符号记录任务上与专用模型竞争, 在密集波形和图像任务上的相对表现普遍偏低. 这样的对照能把「通用模型能否替代专用模型」落到具体任务和输入条件上. [[2026-11-29-rawsci-bench]]
