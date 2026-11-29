---
tags:
  - evidence
---

# Can General Foundation Models Offer Better Inference-Time Scaling?

> [GPT memorizes blatantly but...](https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#can-general-foundation-models-offer-better-inference-time-scaling) 原文摘录:
>
> Even being formulated as diffusion models, current cofolding models often collapse to similar (wrong) poses, limiting inference-time scaling. These cofolding models could be steered, but Astra already shows a bit more diversity by searching for pockets from the first principles, and can be prompted to explore even more diverse hypotheses.  
> 即使用的是扩散模型, 目前的共折叠模型也常生成彼此类似的错误构象, 这限制了推理时扩展的收益. 这些共折叠模型的搜索过程可以被引导, 而 Astra 从基本原理出发搜索口袋时已经表现出稍高的多样性, 也可以通过提示让它探索更多不同的假设.  
>
> So what if we scale that up? I asked Astra for 100 ranked poses with a higher token budget, and as a baseline ran AF3 with 20 seeds × 5 samples, on ten randomly selected OpenBind compounds where AF3's original apo confidence top-1 failed. This is cross-docking (no receptor holo structure given).  
> 如果把采样规模扩大呢? 我从 AF3 此前在 apo 条件下按置信度选出的首选构象失败的 OpenBind 案例中, 随机选了 10 个化合物. 我给 Astra 更高的 token 预算, 让它输出 100 个排好序的构象. 作为基线, AF3 使用 20 个随机种子, 每个种子生成 5 个样本. 这是交叉对接, 不提供受体的结合态结构.  
>
> More samples do help. Across 1 → 10 → 100 poses, Astra's median oracle RMSD falls steeply from 18.80 → 4.41 → 3.70 Å; AF3 goes from 8.04 → 7.96 → 3.78 Å. At 100 poses their median RMSDs are similar, and lDDT-PLI slightly higher in Astra, but AF3 has more cases that passes success criterion: 4/10, versus 2/10 for Astra. But I think this is still quite impressive, because as far as I know cofolding shows weaker scaling than antibody-antigen structure prediction and no open models were as good as AF3 until recently.  
> 增加采样确实有帮助. 候选数从 1 增至 10 再增至 100 时, Astra 事后最优 RMSD 的中位数从 18.80 Å 降至 4.41 Å, 再降至 3.70 Å. AF3 对应的数值为 8.04 Å、7.96 Å 和 3.78 Å. 候选数为 100 时, 两者的 RMSD 中位数接近, Astra 的 lDDT-PLI 略高, 但 AF3 达到成功标准的案例更多, 为 4/10, Astra 为 2/10. 即便如此, 我仍觉得这个结果很亮眼. 据我所知, 共折叠模型增加采样的收益比抗体与抗原结构预测更小, 而且直到最近才有开放模型能达到 AF3 的表现.  
>
> Still, this is all oracle top-1 and ranking is poor for both Astra and AF3.  
> 不过, 这些数字看的都是事后选出的最优候选. Astra 和 AF3 自己给候选排序的表现都不佳.  
