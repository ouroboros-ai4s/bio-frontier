---
tags:
  - source
---

# Dream-Folding-Bench: Protein Structure Prediction with Coding Agents

> 本文以 Dream-Folding-Bench 项目组于 **2026.11.27** 发布的 [The new era of protein folding: Fable 5.2 beats all automated approaches in the pre-AlphaFold era](https://zhengkid.github.io/dream-folding-bench/) 为主要原始证据, 结合[项目仓库](https://github.com/zhengkid/dream-folding-bench)核对评测设置和公开材料. 旨在研究 **通用编码智能体能在多大程度上根据氨基酸序列预测蛋白质结构, 以及这种能力有多依赖可检索的已知结构**.

项目做了两组比较. **CASP12** 用 2016 年的题目和历史成绩, 看通用编码智能体能否达到 AlphaFold 出现前的水平. **CASP16** 用 2024 年的题目, 比较智能体开卷和闭卷的表现, 再按模板可用性细分, 并以 AlphaFold 3 的公开成绩作参照. 两段会话回放补充了榜单看不到的信息, 即首版模型已经达到什么水平, 后续修改又改进了多少. <https://zhengkid.github.io/dream-folding-bench/>

## Benchmark Setup

> [Benchmark Approach](https://zhengkid.github.io/dream-folding-bench/#method) 原文摘录.
>
> An agent gets one protein sequence, one CPU core and three hours in a sandbox, and must leave an all-atom model.pdb.  
> 智能体在沙箱中拿到一条蛋白质序列, 可使用一颗 CPU 核心, 限时三小时, 最后要交出一个全原子结构文件 model.pdb.

**输入和输出.** 每题给出一条氨基酸序列, 要求提交对应单链的三维坐标文件 `model.pdb`. 项目在任务细则里把全原子要求具体写成序列上每个残基的全部重原子, 即氢以外的原子. 预测的是这条链在实验参考结构中呈现的三维构象. 一颗 CPU 核心限制的是本地沙箱, 智能体仍能调用远端语言模型, 所以这个设置无法给出系统的总推理算力或成本. <https://zhengkid.github.io/dream-folding-bench/#method>

**开卷和闭卷.** 两种设置都提供序列和本地计算环境, 都禁用专用折叠模型和辅助神经网络. 开卷还允许查询按目标发布日期截断的 PDB 结构库和序列数据库. 闭卷去掉这些外部数据库, 仍保留语言模型参数中已有的知识. 因此, 开闭卷的比较测量的是在这套环境中增加数据库访问带来的收益. <https://zhengkid.github.io/dream-folding-bench/#method>

**如何计分.** 交卷后, 评测方把预测与实验结构比对. 主指标 **GDT_TS** 衡量整体结构的吻合程度, 取 1、2、4 和 8 Å 四个距离阈值下可对齐的 $C\alpha$ 比例的平均值, 用 0 至 100 的分数表示. 分数越高, 预测中落在对应实验位置附近的残基比例越高. 项目同时报告 TM-score 和 lDDT, 缺交或无效提交计零. 实验结构与正式评分留在沙箱外, 智能体在会话中可以看自己的结构和辅助反馈. <https://zhengkid.github.io/dream-folding-bench/#method> <https://github.com/zhengkid/dream-folding-bench>

**53 个目标和 75 个评估单元.** 目标对应一条待预测的蛋白质链. 一条链里可以有多个由 CASP 单独评分的结构域, 所以 53 个目标对应 75 个评估单元. 项目定义的一次运行包含同一设置下的 53 场目标会话, 对 75 个评估单元取均分, 再报告多次运行的平均值. CASP16 主实验覆盖 12 个模型和 72 次运行, 合计 $72 \times 53 = 3{,}816$ 场会话. <https://zhengkid.github.io/dream-folding-bench/#method>

## CASP12: Comparison with Pre-AlphaFold Methods

> [Comparison with SoTA approaches of the pre-AlphaFold era on CASP12](https://zhengkid.github.io/dream-folding-bench/#casp12) 原文摘录.
>
> Three hours are enough to match it. In three hours the agent scores 55.9, and passes the best server after 95 minutes (Figure 1a, c).  
> 三小时已足以达到这一水平. 智能体在三小时设置下得 55.9 分, 平均分在第 95 分钟超过最佳服务器的基线 (图 1a、c).

**历史基线怎么对齐.** 项目取 CASP12 的 41 个目标、56 个评估单元, 用各队在同一批单元上第一份模型的官方 GDT_TS 作对照. Claude Fable 5.2 在开卷条件下分别进行了 3 小时和 10 小时两次独立运行, 得 55.9 和 57.4 分. Zhang-Server 是当年该比较中得分最高的自动服务器, 得 54.9 分. 当年的服务器每题有 3 天时间. 两个年代的软硬件和推理方式不同, 所以这个结果适合比较所达分数, 单凭限时无法比较系统成本. <https://zhengkid.github.io/dream-folding-bench/#casp12>

**几个子集和时间点分别说什么.** 在更难的自由建模子集上, 10 小时的 Claude 得 35.7 分, Zhang-Server 得 31.7 分. 在人类专家也参加预测的 37 个较难评估单元上, Claude 的 10 小时成绩为 48.2, BAKER 为 47.6. 图中约第 95 分钟指的是 3 小时运行在 56 个单元上的平均成绩越过 Zhang-Server 的水平. 这条曲线取各会话在相应时刻已有的模型来计分, 描述的是整批题的进度. <https://zhengkid.github.io/dream-folding-bench/#casp12>

**历史数据截断的边界.** 项目将可检索的数据库限制到当年的资料, 以重建当时可查询的环境. Claude Fable 5.2 的训练数据是另一条信息渠道. 因为项目无法核实训练中是否包含这些旧题的序列或结构, 这组结果能确立在这批历史题目上的得分, 对训练隔离后的表现仍缺少直接证据. <https://zhengkid.github.io/dream-folding-bench/#limitations>

## CASP16: Database Access and Template Availability

> [Benchmarking 12 frontier agents from OpenAI, Anthropic and Google on CASP16](https://zhengkid.github.io/dream-folding-bench/#leaderboard) 原文摘录.
>
> What an agent can look up matters most. Without databases the best score is 24.1.  
> 智能体能查到什么影响最大. 无法查询数据库时, 最好的成绩是 24.1 分.

**开卷的收益有多大.** Claude Fable 5.2 在闭卷和开卷分别得 24.1 和 56.9, 相差 32.8 个 GDT_TS 点. 开卷榜上, Gemini 4 Neon 得 55.3, GPT-6.2 Sol 得 53.3. 在这套评测中, 同一个 Claude 随数据库权限变化的分差, 比开卷榜前三名之间的差距大得多. 因为开卷同时开放结构库与序列库, 32.8 分反映两类资料合起来的贡献, 单独哪一类贡献多少还无法从这里算出. <https://zhengkid.github.io/dream-folding-bench/#c16-a>

**模板分组.** 模板是历史结构库里能和目标序列对齐、可用于推断部分或整体构象的已知结构. **覆盖率**看对齐覆盖目标序列的多少, **序列一致性**看对齐区域内相同氨基酸的比例. 项目按目标在历史 PDB 中的最佳匹配分组. 近缘模板覆盖至少 60% 且一致性至少 40%, 共 **4** 个目标. 远缘模板同样覆盖至少 60%, 一致性低于 40%, 共 **11** 个. 局部模板覆盖约 10% 至 60%, 共 **16** 个. 无模板组找不到匹配, 或最佳匹配覆盖不足 10%, 共 **22** 个. 分组图先算每个目标在其评估单元上的平均分, 再对组内目标等权平均. <https://zhengkid.github.io/dream-folding-bench/#more-template>

**什么时候接近 AlphaFold 3.** 数个智能体在近缘模板组接近 AlphaFold 3, 但这组只有 4 个目标. 无模板组差距明显扩大. 主榜列出的 Claude 56.9 和 AlphaFold 3 85.4 相差 28.5 分, 这两个均值分别覆盖 75 和 73 个评估单元. AlphaFold 3 的结果来自 CASP16 当年的提交, 所以 28.5 分描述的是榜上均值的差距, 严格的配对差值需要用共同的 73 个单元重算. <https://zhengkid.github.io/dream-folding-bench/#c16-a> <https://zhengkid.github.io/dream-folding-bench/#c16-b>

## Agent Replays and Structural Feedback

> [Demo: How a coding agent folds a protein](https://zhengkid.github.io/dream-folding-bench/#demo) 原文摘录.
>
> We provide a concrete demo of how a coding agent folds a protein: two open-book sessions of Claude Fable 5.2, replayed from their traces, one for a target without a template in the Protein Data Bank and one with a remote homologue.  
> 我们用两段 Claude Fable 5.2 的开卷会话回放, 展示编码智能体如何预测蛋白质结构. 其中一个目标在 PDB 中找不到模板, 另一个目标有远缘同源结构. 两段回放都根据实际会话记录重现.

**T1278, 有远缘模板.** Claude 先选模板并确定序列比对, 约第 45 分钟提交的首版得 84 分. 随后它修改了比对和局部结构, 一共写出 7 个版本, 最终约 85 分. 这个个案里, 模板已经给首版提供了接近最终结果的骨架, 后续工作主要改善局部结构. <https://zhengkid.github.io/dream-folding-bench/#demo>

**T1274, 无模板.** 首版约 22 分, 修改后升至约 46 分, 之后继续迭代也大致停在这一水平. AlphaFold 3 在这个目标上得 100 分. 这段回放显示 Claude 能通过迭代改进首版, 但改进后仍与实验参考有明显差距. 两段回放里的实验结构和 GDT_TS 都是事后叠加的信息, 智能体在会话中看不到. 这两个例子说明两条会话各自如何改进, 模板条件的总体差异应以 CASP16 分组结果为准. <https://zhengkid.github.io/dream-folding-bench/#demo>

**辅助反馈能否挑出更准的候选.** 项目拿同一智能体在同一条件下的两次尝试做配对, 只看实际 GDT_TS 至少相差 5 分的配对. 结构几何或力场能量信号选中较准模型的比例在 46% 至 63% 之间, 随机二选一的基线为 50%. 在有做对照的智能体上, 换用 Rosetta 能量反馈或移除评估器, 平均 GDT_TS 最多改变约 1.5 分. 这些信号有助于发现几何问题, 而它们对整体结构准确度的辨别力在此次测试里有限. 这为解释某些会话为何持续修改却停在相近分数提供了线索. <https://zhengkid.github.io/dream-folding-bench/#c16-c> <https://zhengkid.github.io/dream-folding-bench/#more-feedback>

## Conclusions

**Claude 能利用已知结构做出有竞争力的预测, 无模板折叠仍是短板.** 这个判断同时来自两组证据. 同一个模型的开闭卷对照表明数据库访问带来了明显收益, 按模板可用性分组则表明, 与 AlphaFold 3 接近主要出现在能检索到近缘结构的少量目标上. 回放进一步显示, 有模板的个案在首版就获得了较准的整体骨架, 无模板的个案虽然迭代有所改善, 仍难达到相近的准确度. 因此, 超过 CASP12 的历史自动服务器成绩, 说明通用编码智能体已能在这批题目上组织出有效的预测流程. 它离现代专用预测器还有多远, 主要要看可借用的结构信息变少时还能保住多少准确度. <https://zhengkid.github.io/dream-folding-bench/#casp12> <https://zhengkid.github.io/dream-folding-bench/#c16-b> <https://zhengkid.github.io/dream-folding-bench/#demo>

**目前可核对的证据.** 项目页提供了榜单、逐目标均分视图和两段会话回放. 截至本笔记记录时, 仓库把论文、完整评测代码和完整逐目标结果仍列在发布计划中. 项目也无法核实语言模型是否在训练中见过测试结构. 这些材料足以解释现有对照的结果, 对严格训练隔离下的无模板表现和完整复现, 仍缺少所需记录. <https://zhengkid.github.io/dream-folding-bench/#limitations> <https://github.com/zhengkid/dream-folding-bench#release-plan>
