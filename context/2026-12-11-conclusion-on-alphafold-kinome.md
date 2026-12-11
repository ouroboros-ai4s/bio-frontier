---
tags:
  - conclusion
---

# AlphaFold Kinome 对结构预测技术路线的启示

AlphaFold Kinome（AFK）展示了结构预测技术的一条发展路线。AlphaFold 3（AF3）学到的三维结构信息可以用来预测特定的生化作用，预测结果随后可以用来提出有关细胞调控的实验假设。[论文](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf>) · [DeepMind 发布文](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

## 结构模型可以成为专用生化预测的底座

这里的**专用生化预测**有明确的输入、问题和输出。给定底物蛋白上一个已知会被磷酸化的丝氨酸或苏氨酸位点，AFK 对每个候选激酶估计「它会不会把磷酸基团转移到这个位点」，再输出候选排名、校准后的激酶–位点概率和位点整体可信度。任务的专用性来自它只针对这一类反应关系训练和评分。[论文图 1–2](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=2>)

**底座**指 AF3 已训练好的网络及其内部结构表征。AFK 把激酶、底物和相关辅因子一起送入沿用自 AF3 的网络。网络内部会形成描述分子之间空间关系的数值特征，例如底物的局部环境和远端对接区域可能怎样与激酶相配。AFK 冻结 AF3 的原始权重，在网络内部加入可训练的低秩适配模块，再训练任务专用的预测头，用这些特征给指定的激酶–位点组合打分。这样复用的是模型从输入形成结构表征的能力，AFK 最终交付的是分数和概率。[论文图 2 及架构说明](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=3>)

在 **617 个人类留出位点、每个位点 372 种候选激酶**的评测里，已知激酶用 AFK 排在**中位第 12**，用短肽实验数据构建的打分矩阵排在**第 33**，用原版 AF3 的界面误差指标直接排序排在**第 131**。这些比较展示了为具体生化任务训练预测模块的价值。把这条路线推广到其他蛋白质修饰，仍需用可比的数据划分检验结构表征带来的增益。[论文图 1–2](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=2>)

论文还展示了几个案例，在这些案例中，全长底物提供的远端对接信息改善了已知激酶的名次。评估下一种任务时，可以在相同覆盖范围和数据划分下比较短序列、全长序列与结构模型，判断性能提升来自更多序列信息，还是来自结构表征提供的额外信息。[论文图 1e–f](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=2>)

## 信号网络有助于筛选实验对象和推测蛋白功能

在这项研究里，**信号**可以体现为蛋白质状态的变化。一个位点被磷酸化后，蛋白质的活性、定位或结合对象可能随之改变，进而影响下游过程。把这些作用关系连起来，就是**信号网络**。同一个激酶可以作用于多个位点，同一个位点也可能由多种激酶调控。AFK 提议的是其中一类连线，即「某激酶可能催化某个位点的磷酸化」。[论文图 1](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=2>)

网络的**价值**首先是帮助研究者决定先验证谁。测到某个位点的磷酸化变化时，可按 AFK 排名选择优先排查的激酶。其次，整组候选分数能帮助提出蛋白功能假设。论文用 **1,500 个查询位点**做回顾性比较，按完整的激酶预测谱找相似位点时，近邻位点共享某一具体生物过程的比例达到 **13.5%**，只用排名第一的激酶时为 **7.7%**。这两个比例衡量的是对已有功能注释的回收。AlphaFold 数据库已将六个物种的 **1.547 亿个激酶–位点配对预测**关联到蛋白结构和位点，供研究者查询。[论文图 4](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=9>) · [EMBL 数据库公告](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)

## 预测细胞响应需要知道网络连线的生效条件

**细胞响应**是细胞遇到刺激或扰动后实际发生的变化。它可以是某个位点的磷酸化在几分钟内减少，也可以是稍后出现的基因表达或分裂状态变化。要从 AFK 的候选连线推到这样的变化，还要知道连线的**生效条件**，即这次作用在给定情境下是否有机会发生。例如，激酶和底物需要在同一细胞、同一区室和相近时间相遇，激酶要处于活化状态。最终观测到的磷酸化水平还受去磷酸化和上下游反馈影响。AFK 的分数可以作为条件特异性模型的一项输入，帮助限定优先考虑哪些连接。[DeepMind 发布文](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) · [论文图 3](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=6>)

裂殖酵母实验给出了一个具体的细胞响应。抑制有丝分裂激酶 Ark1 后，**14 种蛋白上的 16 个位点**的磷酸化迅速下降，其中 **11 个位点**此前未被注释为 Ark1 靶位点。这支持这些位点的磷酸化在该实验条件下依赖 Ark1 活性。要逐对确认是不是 Ark1 直接催化，还需要其他证据。[论文图 3](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=6>)

## 从外部报道看这项进展

- **科学报道。** Nature 把问题落在「已经知道哪里会被修饰，仍缺少负责的酶」上，并说明结果来自预印本。这个表述把论文的具体任务与虚拟细胞的长期目标接了起来。[Nature 新闻](https://www.nature.com/articles/d41586-026-04042-7)
- **英文博客和社区。** DEV Community 的解读强调全长底物和位点可信度。Hacker News 有读者讨论了一个实践价值：用预测缩小搜索范围，再通过相对可规模化的磷酸化读数验证。前者解释模型输出，后者提出工作流假设。论文报告了排名与特定实验验证，尚未量化整套研发流程节省了多少实验时间或费用。[DEV Community 解读](https://dev.to/michael_hensel/alphafold-kinome-explained-what-it-is-and-who-its-for-3ml4) · [Hacker News 讨论](https://news.ycombinator.com/item?id=50838361)
- **中文报道。** 长桥转载把进展写成「全面跨入预测细胞内部动态通信网络」，本地提供的评论用「首次跑赢传统湿实验」作标题。前一句把潜在调控关系外推成了动态响应，后一句泛化了特定基准的比较。论文里的 **12 和 33 都是中位名次**，33 对应的是用短肽实验数据构建的打分矩阵。中文检索覆盖了媒体、科技博客和公众号索引，本地评论的公开原发链接尚未核实。[长桥转载](https://longbridge.com/zh-CN/news/308405472) · [凤凰网报道](https://tech.ifeng.com/c/8ylDuehs6Au) · [论文图 1b](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=2>)

## 后续值得验证的判断

1. **一个结构底座可以支持多个生化任务。** AFK 展示了结构表征可以经专门训练用于位点级催化预测。下一次检验应看另一个生化任务是否也能在同等数据和强基线下取得可复现的结构增益。
2. **网络预测的增量会来自细胞条件。** 给同一个候选网络加入蛋白表达量、亚细胞定位和激酶活性，再比较它对未见细胞状态或扰动的预测是否改善。这里需要验证的输出是特定条件下的响应。
3. **专用模型与通用代理可以在同一流程里分工。** AFK 为一种明确的关系打分，代理可以把这些分数与表达、定位、文献和实验记录合在一起，形成可检验的假设。论文里的肿瘤数据分析是回顾性例子。下一步的比较可以固定实验预算，衡量这种组合能否提高新增关系的验证率。[论文图 4、附录](<https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf#page=8>) · [DeepMind 发布文](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)
