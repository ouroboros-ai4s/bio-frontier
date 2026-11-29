---
tags:
  - source
---

# Design and Validation of Luciferases by Claude

> 本文以 Maha Nawaz 和 Ligo Biosciences 于 **2026.11** 发布的 [Design and Validation of Luciferases by Claude](https://research.ligo.bio/posts/autonomous-luciferases/) 为主要原始证据, 结合 [Building Artios](https://research.ligo.bio/posts/building-artios/) 理解专用模型在实验中的分工. 旨在研究 **通用模型能在多大程度上提出酶设计假设、调度专用模型, 并把计算设计推进到实验验证**.

Ligo 让 **Claude Opus 4.8** 设计能催化合成底物 diphenylterazine (DTZ) 发光的荧光素酶. 这是一轮设计与测试. Claude 提出活性位点方案、调用 Artios 生成候选、选择送检设计, 并编写和运行机器人的初筛流程. Ligo 科学家复核初筛, 随后选取一个命中设计做进一步实验. 官方正文标注的发布日期为 **2026 年 11 月**, 致谢则注明实验于 **2026 年 7 至 8 月**进行. <https://research.ligo.bio/posts/autonomous-luciferases/>

此前已有用深度学习从头设计 DTZ 荧光素酶并验证其活性的工作. Ligo 自己也曾用 Artios 在这一任务上得到有活性的设计. 因此这次选用荧光素酶, 是在一个已有成功先例的任务上考察智能体能接手多少研究工作. <https://research.ligo.bio/posts/autonomous-luciferases/#motivation>

[De novo design of luciferases using deep learning (Andy Hsien-Wei Yeh et al, 2023)](https://www.nature.com/articles/s41586-023-05696-3)

## Enzyme Design with Claude and Artios

> [How the agents coordinated the task](https://research.ligo.bio/posts/autonomous-luciferases/#protein-design) 原文摘录.
>
> We assigned Claude the task of designing luciferases for the substrate diphenylterazine (DTZ). An orchestrator agent received the prompt, then spawned and coordinated all the others according to the harness we specified. The work ran in seven steps (Fig. 1).  
> 我们给 Claude 的任务是为底物 diphenylterazine (DTZ) 设计荧光素酶. 一个调度智能体接收指令, 按照我们指定的框架启动并协调其他智能体. 整项工作分七步进行 (图 1).
>
> [Summary](https://research.ligo.bio/posts/autonomous-luciferases/#summary) 原文摘录.
>
> It then used Artios to generate over 250,000 protein candidates and filtered them to 92 designs to test.  
> 随后, 它用 Artios 生成超过 25 万个蛋白质候选, 并筛选出 92 个设计用于实验测试.

**Claude 做了哪些决定.** 调度智能体接收的是一个目标, 即设计能催化 DTZ 发光的蛋白质. Ligo 提供了多智能体框架、工具和示例. Claude 在这个框架内查阅已有研究, 提出了五种活性位点方案, 选择其中三种进入正式设计, 并参与决定筛选条件和送检名单. 负责活性位点设计的智能体可以参考十个专家编写的设计示例, 其中留出了荧光素酶示例. 这个设置描述的是本次给模型的示例, Claude 在文献检索中仍可以使用已有荧光素酶研究. <https://research.ligo.bio/posts/autonomous-luciferases/#protein-design> <https://research.ligo.bio/posts/autonomous-luciferases/#chemistry>

**七步怎么串起来.** 调度智能体贯穿计算设计全程. 五个文献检索智能体先提供证据, 活性位点智能体据此提出局部设计. 接着由不同智能体整理模型输入、做小批量计算试跑, 再确定正式筛选条件和生成规模. 最后运行完整批次, 由负责筛选的智能体确定送检名单. 这里的试跑发生在计算阶段, 当时还没有发光检测结果. <https://research.ligo.bio/posts/autonomous-luciferases/#protein-design>

**Artios 生成了什么.** 活性位点是蛋白质上负责催化反应的局部区域. Claude 提出的活性位点方案描述了局部催化基团应有的空间关系. **ArtiosBackbone** 围绕这组局部约束生成能承载它的蛋白质骨架, **ArtiosPotts** 再为骨架生成氨基酸序列. 因此, 超过 25 万个计算候选来自 Artios. Claude 的设计贡献体现在提出要检验的局部方案、使用专用模型并选择哪些候选值得送检. <https://research.ligo.bio/posts/building-artios/#motif-scaffolding> <https://research.ligo.bio/posts/building-artios/#sequence-design>

**25 万、96 和 92 分别指什么.** 超过 25 万是计算阶段生成的蛋白质候选数. 图 6 显示, 从中选出的 96 个设计有 4 个未订购 DNA, 对应的板上位置留给对照. 实际进入初筛的是其余 92 个. 所以 $14/92$ 描述的是**筛选之后、实际送检的候选**里有多少达到实验门槛. <https://research.ligo.bio/posts/autonomous-luciferases/#summary> <https://research.ligo.bio/posts/autonomous-luciferases/#hits>

## Robotic Assay and Initial Screen

> [Testing the designs using a Hamilton](https://research.ligo.bio/posts/autonomous-luciferases/#robot-assay) 原文摘录.
>
> Claude needed several attempts before its code passed in simulation, but it then ran the entire assay on the Hamilton with no human intervention.  
> Claude 修改了几次代码才通过模拟检查, 随后它在 Hamilton 机器人上完成了整套检测, 运行过程中无需人工干预.
>
> [Initial screen results](https://research.ligo.bio/posts/autonomous-luciferases/#hits) 原文摘录.
>
> An initial screen revealed that of Claude’s 92 candidate designs, 14 were functional luciferases, defined as a mean background-subtracted signal over three reads at least 50 times that of a non-catalytic negative control. Each bar in Fig. 6 is one design, read three times; the green bars are the fourteen hits.  
> 初筛显示, Claude 的 92 个候选设计中有 14 个达到了荧光素酶活性判据. 研究人员对每个设计读取三次信号, 取扣除背景后的平均值, 以达到非催化阴性对照信号的 50 倍作为门槛. 图 6 的每根柱对应一个设计, 绿色标出这 14 个命中.

**机器人负责什么.** Ligo 搭建并配置了 Hamilton Microlab STAR、控制接口和台面模拟器. Claude 编写检测脚本, 根据模拟反馈修正动作, 通过检查后才在真机运行. 原文公开演示的一次移板任务, 前三次出现碰撞或动作约束问题, 第四次通过. 真机按脚本完成了 DNA 扩增、无细胞表达准备和发光读数. 官方所称的无人干预指这次检测流程的真机运行, 用于运行的环境和验证规则由 Ligo 提供. <https://research.ligo.bio/posts/autonomous-luciferases/#robot-assay>

**初筛测出了什么.** 以扣除背景后的平均信号达到阴性对照的 50 倍为标准, 92 个送检设计中有 14 个命中, 约 15.2%. 图 6 另外报告, 有 31 个设计的三次读数均达到阴性对照信号加 3 个标准差的门槛. 原文说明误差线来自同一个设计的三次读数, 没有说明这三次读数来自独立表达批次. Ligo 科学家复核了初筛结果. <https://research.ligo.bio/posts/autonomous-luciferases/#hits>

## Design 95 and Experimental Follow-up

> [A new active site design](https://research.ligo.bio/posts/autonomous-luciferases/#histidine-free) 原文摘录.
>
> Claude’s new active site (site 3) produced a functional luciferase, design 95 (Fig. 6).  
> 采用 Claude 提出的新方案 (活性位点 3) 的 Design 95 在实验中表现出荧光素酶活性 (图 6).

**这个设计在检验什么.** Claude 提出的一种方案省掉了在先前 DTZ 荧光素酶设计中发挥作用的组氨酸, 试验其他基团是否足以提供反应所需的局部环境. Design 95 采用这一方案, 初筛中测得约 81,000 RLU 的发光信号. RLU 是仪器读出的相对发光单位. 对这个案例, 实验直接回答的是 **采用这一方案得到的蛋白质有没有活性**. <https://research.ligo.bio/posts/autonomous-luciferases/#chemistry> <https://research.ligo.bio/posts/autonomous-luciferases/#histidine-free>

**后续实验能归因到哪一步.** Ligo 科学家对 Design 95 的三个设计残基分别做了单点丙氨酸替换, 在相同蛋白质浓度下比较纯化样品. 三种替换对表观最大反应速率的影响明显不同. 其中一种使活性近乎消失, 另两种分别使速率降至原设计的约十分之一和七成. 这支持这些位置对 Design 95 的活性有不同程度的贡献. 具体接触几何来自预测的蛋白质与底物复合物, 因此对残基在反应中各自承担什么化学作用, 仍需实测结构或进一步的机理证据. 这些突变和动力学数据由科学家采集. <https://research.ligo.bio/posts/autonomous-luciferases/#histidine-free>

## Conclusions

**Claude 能在专用工具支持下, 把一个设计假设推进到首轮实验检验.** Design 95 把这一点落到了具体的研究判断上. Claude 从已有文献提出一种与既有设计不同的活性位点方案, Artios 将方案落实为候选蛋白质, 初筛检验了其中是否有活性, 后续人工实验又测试了几个设计残基的贡献. 因而这次实验可以把 **提出假设、生成蛋白质、执行检测、解释机理** 分别归到各自的执行者和证据上. Ligo 未报告在相同 Artios、计算预算和筛选条件下替换 Claude 的对照, 所以还无法估计 Claude 对命中表现的独立贡献. 公开结果覆盖一轮设计与测试, 也还无法判断 Claude 能否利用这一轮的反馈提高下一轮表现. <https://research.ligo.bio/posts/autonomous-luciferases/>
