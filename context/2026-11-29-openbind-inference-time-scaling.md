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

**Inference-Time Scaling (推理时扩展)** 在这项实验里指增加每例可供评估的候选构象数. Minji Lee 从 [[2026-11-29-openbind-tests-generalization]] 的 50 个案例中, 先找出 AF3 在原 apo 评估中首选失败的案例, 再从中随机抽 10 个. 这 10 例代表的是 **AF3 原首选失败的子集**. 扩展实验里, GPT-6 Astra 同时提高了 token 预算, 两种方法的候选数都达到 100. <https://haewonc.github.io/blog/2026/what-gpt-remembers-when-it-docks/#can-general-foundation-models-offer-better-inference-time-scaling>

> - **Oracle RMSD (事后最小 RMSD)** 先按公开曲线的候选累计顺序, 在每个化合物的前 $k$ 个候选中取最小 RMSD, 再对 10 个化合物取中位数. 随着候选集合扩大, 这个最小值只会下降或持平.
> - **Oracle lDDT-PLI (事后最高局部相互作用相似度)** 衡量配体与受体之间的局部距离关系保留得怎样, 越高越接近实验结构. 每例取最高 lDDT-PLI, 再对 10 例取中位数. 同一例的最小 RMSD 和最高 lDDT-PLI 可以来自两个候选.
> - **联合成功** 要求同一个候选满足 $\mathrm{RMSD} \leq 2 \text{Å}$ 并通过 **PoseBusters 复合物有效性检查**. 每例只要有一个合格候选就计为命中.

逐例累计评分 <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/its100_curves.csv>.

> | 累计候选数 | GPT-6 Astra 最小 RMSD 中位数 | AF3 最小 RMSD 中位数 | GPT-6 Astra 联合命中 | AF3 联合命中 |
> | --- | --- | --- | --- | --- |
> | 1 | 18.80 Å | 8.04 Å | $1/10$ | $0/10$ |
> | 10 | 4.41 Å | 7.96 Å | $1/10$ | $3/10$ |
> | 100 | 3.70 Å | 3.78 Å | $2/10$ | $4/10$ |

从 1 个累积到 10 个候选时, GPT-6 Astra 的最小 RMSD 中位数从 18.80 Å 降至 4.41 Å, 联合命中仍是 $1/10$. 到 100 个候选时, 两种方法的中位数接近, AF3 有更多案例达到联合成功标准. **中位数描述这 10 例的典型偏差, 联合命中数统计有多少例达到实验判据**. <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/its100_summary.csv>

**候选累计顺序和置信度排序是两个口径**. 曲线中 $k=1$ 统计每例最先纳入曲线的候选. 用候选评分表里的 `rank = 1` 统计百候选实验的置信度首选, GPT-6 Astra 和 AF3 的联合命中都是 $0/10$. 这说明即使候选集中已经有合格姿态, 两种方法在这批案例里也没有把它排到首位. <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/its100_curves.csv> · <https://huggingface.co/datasets/haewonc/gpt6-docking-study/blob/main/metrics/its100.csv>

**这里能比较的是候选数增加后的事后收益**. 相同候选数下, 两种方法的计算成本没有对齐, 且数据卡注明 3 例中 AF3 接收两份蛋白拷贝, GPT-6 Astra 接收一份. 这 10 例的曲线说明扩大候选集能在该子集中找到更接近实验结构的姿态. 单位成本的收益和跨靶标的扩展表现仍待验证. <https://huggingface.co/datasets/haewonc/gpt6-docking-study>
