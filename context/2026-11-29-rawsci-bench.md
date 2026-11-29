---
tags:
  - source
---

# RawSci-Bench: General-Purpose Models on Raw Scientific Records

> 本文以 Hanna Liu 等人于 **2026.11** 发布的 [A benchmark of general language models on raw scientific records](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf) 为主要原始证据, 结合 Kejun Albert Ying 于 **2026.11.26** 发布的 [LLMs reason directly on raw scientific data, matching domain expert models](https://kejunying.com/blog/general-models-raw-scientific-data/) 和 [RawSci-Bench 项目页](https://albert-ying.github.io/RawSci-Bench/) 核对结果. 旨在研究 **通用模型在没有外部工具和任务微调的条件下, 能从科学记录中直接做出哪些预测, 以及在哪些任务上能达到专用模型的水平**.

RawSci-Bench 是一套跨领域预测基准. 它把本来用来评估专用模型的科学记录和问题交给通用模型, 再用各任务原有的评分规则评估答案. 阅读时要区分两种比较. 榜单给出通用模型在各领域的大致位置, 同样本配对比较则检验某个通用模型在同一批题上是否优于某个专用模型. *pp. 3-5, 20, 25, 28*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf>

## Benchmark Setup

> [Converted benchmarks retain their scorers](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=4) 原文摘录. *p. 4*.
>
> The official test split, answer key and scorer of each benchmark are retained, so that all answers are evaluated with the metric that is used to rank the specialists in that field.  
> 每项基准保留官方测试切分、标准答案和评分器, 因此所有答案都用该领域为专用模型排名时采用的指标评估.


**一题怎样出和判.** 项目从各基准的官方测试切分随机抽取测试单元, 通常每项 40 个, 两个较小的切分分别取 32 个和 20 个. 一个测试单元可以是一份分子的核磁共振峰表、一份细胞的基因表达记录, 或一段心电图. 每次单独给模型一个单元的记录和对应问题, 由模型在一次调用中返回答案. 运行从空目录开始, 禁止工具、代码执行和网页检索, 不提供示例, 也没有针对任务微调. 各基准对输出的要求和原生评分指标各不相同. *pp. 3-4*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=3>

**这里的 raw 指什么.** 模型看到的是被评测任务采用的记录本身. 以核磁共振为例, 题目给的是整理后的氢谱、碳谱峰表. 单细胞分类给的是按表达量排序的基因列表. 心电图则以多导联波形数据输入. 前两类记录的信息已经经过提取或筛选, 所以这一评测检验的是模型能否用给定表示完成任务. 它对模型如何处理峰提取前的原始谱图或完整表达矩阵提供不了直接证据. *pp. 3-6*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=3>

**54 项、7 个模型和 24,020 份答案.** 54 项是主基准数, 包括序列、分子与材料、信号与图像、地球与空间及物理系统、细胞与组学、健康记录与社会六类. 测试包括 Claude Fable 5.2、Claude Opus 5.5、GPT-6.2 Astra、GPT-6.2 Sol、Gemini 4 Neon、Gemini 4 Hydrogen 和 Gemini 3.8 Flash. Claude 和 GPT 的四个模型覆盖全部 54 项. 三个 Gemini 模型通过仅接收文本的客户端运行, 覆盖其中 45 项. 论文报告, 主测试中包含记录的提示得到 13,844 份答案. 项目仓库另给出全研究累计 **24,020 份计分答案**, 其中包含额外测试与对照. 因此不能把累计数解释成主榜样本量. *pp. 3-4*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=3> <https://github.com/albert-ying/RawSci-Bench>

## Comparison with Published Specialists

> [Models rank among published specialists](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=5) 原文摘录. *p. 5*.
>
> Among single models, Claude Fable 5.2 reached the highest counts (12 and 19 of 48), followed by Gemini 4 Neon and Claude Opus 5.5 (Fig. 2d,e).  
> 在单个模型中, Claude Fable 5.2 的两项计数最高, 分别是 48 项中的 12 项和 19 项, 之后是 Gemini 4 Neon 和 Claude Opus 5.5 (图 2d、e).


**专用模型的成绩从哪里来.** 作者按同一测试切分、指标和输入记录的要求收集已发表成绩. 六项基准的专用模型采用了不同协议, 因此只展示通用模型成绩, 不参与排名. 剩下 48 项共收录 **1,667 条成绩**. 同一种方法的不同配置可以贡献多条成绩, 而不同基准收录的条目数差别很大. 因此跨任务合计的胜过条目数容易受到收录量大的榜单影响. *pp. 4-5, 20*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=4>

**14/48 和 12/48.** 逐项取七个通用模型中的最好成绩, 有 **14 项**达到或超过所列专用成绩的最高分, 有 **20 项**达到或超过至少一半的条目. 固定只看 Claude Fable 5.2, 对应计数为 **12 项和 19 项**. 逐项择优可以在不同任务选不同模型, 所以 14 项描述的是这七个模型在已测任务上的表现上界. 最高分组包含在前半区组中, 两组计数不能相加. *pp. 4-5, 10*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=5>

**同一切分和同一样本.** 在 48 项主排名中, 有 **43 项**用通用模型的抽样成绩对照专用模型在完整官方测试切分上的成绩. 同一切分保证样本来自同一测试集合, 但两边计分的样本及其难度可能不同. 研究另找出 **16 项**有专用模型逐样本公开预测的基准, 可以在所抽的同一批单元上重新给双方计分, 并用配对 bootstrap 区间估计分差. 这些公开预测对应的专用模型有时并非该项的榜首. 读同样本结果时仍要看实际选的是哪个对照. *pp. 10, 20, 25, 28*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=20>

## NMR and Single-Cell Case Studies

> [Answers follow individual records](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=5) 原文摘录. *p. 5*.
>
> Claude Fable 5.2 determined 34 of the 40 structures; the seven models determined between 11 and 34.  
> Claude Fable 5.2 正确识别了 40 个结构中的 34 个, 七个模型各自答对的数量介于 11 和 34 之间.


**NMR 结构识别.** NMRArena 给模型同一个分子的氢谱和碳谱峰表, 要求确定分子结构, 用是否与标准结构一致来计分. Claude Fable 5.2 在同一批 40 个分子上得到 **34/40 (85.0%)**, 专用模型 NMRPeak 得到 **20/40 (50.0%)**. 两者相差 **35.0 个百分点**, 配对区间支持这批样本上的优势. NMRPeak 在完整测试切分上的 **54.3%** 是另一项统计值. 这组证据能直接回答两个指定模型在同样本上的相对表现, 适用范围是这里的峰表任务和抽样分子. *pp. 5-6, 28*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=5> <https://kejunying.com/blog/general-models-raw-scientific-data/>

**胰腺细胞类型识别.** 每题输入一个细胞表达量最高的 100 个基因, 要求判断细胞类型. 在抽到的 40 个胰腺细胞上, 七个模型中六个全部答对. 作者另从输入删除四个经典胰岛激素标记 `INS`、`GCG`、`PPY` 和 `SST`. 论文正文报告 Claude Opus 5.5 的准确率从 95% 降到 85%, GPT-6.2 Sol 从 100% 降到约 88%. 这说明经典标记提供了有用信息, 剩余基因列表也能支持不少正确分类. 这项对照只针对已抽中的胰腺细胞, 未测试迁移到复杂组织或独立表达数据时还能保留多少准确率. *pp. 6-7, Fig. 4e*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=6>

## Input Dependence and Memorization

> [Scores depend on the record](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=6) 原文摘录. *p. 6*.
>
> Without the record, the share of correct answers on the 29 benchmarks scored as correct or incorrect per unit fell to 27% for each model, from 55% to 62% with the record (Fig. 4c).  
> 在按每个单元答对或答错来计分的 29 项基准中, 有记录时三个受测模型的正确率为 55% 至 62%. 去掉记录后, 每个模型的正确率都降到 27% (图 4c).


**拿掉记录, 其他条件保留.** 作者让 Claude Opus 5.5、GPT-6.2 Sol 和 Gemini 4 Neon 重答同一批单元, 保留题目和上下文, 只删除测量记录. 143 组可计算配对区间的模型与基准组合中, 95 组去掉记录后分数下降且区间排除零, 提升且区间排除零的有 0 组. 这个对照能定位输入的贡献, 但只凭这一结果还无法区分模型是从记录推导答案, 还是用记录识别它在训练中见过的对象. *p. 6, Fig. 4a-c*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=6>

**改变一部分输入, 定位模型在用什么.** 对反应物 SMILES 改变原子书写顺序, 保留分子图, 三个受测模型的准确率变化区间都包含零. 在另一项酶分类任务中, 去掉 $C\alpha$ 坐标但保留残基身份, 准确率只变动 0 至 2.5 个百分点. 这说明这项分类所需的信号大部分已经能从序列得到, 坐标的额外价值在该设置下较小. 另有两个模型各认出了 40 条酶序列中的 7 条 UniProtKB 编号. 同时, Claude Opus 5.5 从序列正确分类的 33 条中, 有 27 条未能报出正确编号. 对公开题目, 识别记录和从记录提取分类信号可以并存. 报不出编号也无法排除模型见过相关序列. *pp. 6-7, Fig. 4d-f*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=6>

**用更新的记录降低直接复述答案的可能.** 追加测试用了开发者所报训练截止时间之后的水温观测, 以及 2026 年 7 至 11 月间首次公开结构的 40 条蛋白质链. 水温任务在新旧时间窗口中没有测到显著差异. 蛋白质任务中, 三个模型所提交的长程接触预测对有约 26% 至 39% 正确, 打乱序列后降到约 1.8% 至 2.7%. 这里的分数是提交预测中的精确率, 可以用来衡量序列排列带来的信号, 对已知真实接触覆盖了多少、能否恢复完整三维结构还需用别的指标判断. 这两项结果削弱了直接背诵实验答案可以解释所有表现的说法, 仍允许模型利用在训练中学到的相关知识. *§Prediction holds after training cutoffs, pp. 7-8*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=7>

## Sparse Records and Dense Signals

> [Specialists lead on dense records](https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=8) 原文摘录. *p. 8*.
>
> All 14 benchmarks on which the best model ranked at the top of the list have sparse or symbolic records.  
> 表现最好的通用模型在 14 项基准上达到专用榜单的最高成绩, 这 14 项的输入都是稀疏记录或符号记录.


**输入形式与表现的关系.** 在 48 项可排名基准中, 36 项使用稀疏或符号记录, 12 项使用密集记录. 前者包括序列、化学字符串、峰表和表格, 后者包括高密度波形和图像. 逐项取表现最好的通用模型, 在两组中进入专用成绩前半区的计数分别是 **20/36 和 0/12**. 例如在十二导联心电图任务上, 原报道所列的最佳通用模型宏平均 AUROC 为 0.865, 专用模型成绩的下端为 0.896. 宏平均 AUROC 先算各类别的区分能力, 再对类别等权平均. *pp. 5, 8-9, Fig. 5*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=8> <https://albert-ying.github.io/RawSci-Bench/>

**模态编码器仍是假说.** 论文观察到, 即便同为图像任务, 不同基准的相对表现也很不同. 因此记录类别和成绩的关联还不能归因于输入编码. 各组的任务、数据和专用模型也不同, 评测也未把同一份密集记录分别交给带编码器和不带编码器的同一模型. 作者博客提出将波形、光谱或几何结构交给模态专用编码器, 再让通用模型使用其输出. 论文把这种做法能否缩小差距留作待检验问题. *pp. 8-10*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=9> <https://kejunying.com/blog/general-models-raw-scientific-data/>

**代际进步的范围.** 作者在预先选择的 14 项基准上测试 Claude Opus 和 GPT Sol 的较早版本, 比较同一系列共有任务上的中位 skill. Skill 是把各任务自己的分数换算到以朴素基线为 0、以评分上限为 1 的标尺. 这两条系列在这组任务上的中位数随代际上升. 这里比较的是选定任务, 此趋势还无法用来推断密集波形和图像上的差距会以同样速度缩小. *pp. 8-9, Fig. 5g*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf#page=8>

## Conclusions

**通用模型能在部分科学记录任务上与专用模型竞争, 表现随任务和输入形式明显分化.** NMR 的同样本结果表明, 至少在一种使用已整理记录的任务上, 通用模型可以比具体的专用模型更准确. 移除记录和训练截止后的测试说明, 这些模型确实能从输入提取对预测有用的信号. 但目前观察到的竞争力集中在部分稀疏或符号输入任务, 波形和图像组的相对表现仍普遍偏低. 因此评估某个专用工具能否被替代, 应看通用模型在该任务的统一样本和评分条件下表现如何. 这项研究还没有给出跨任务的替代比例, 也没有验证加入编码器能否弥补密集信号上的差距. *pp. 5-10, 20, 28*. <https://albert-ying.github.io/RawSci-Bench/RawSci-Bench_paper.pdf>
