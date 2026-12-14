# Awesome Recursive Self-Improvement

递归自我改进论文、作者实现与评测资源，覆盖模型与数据进化、技能和经验、代码与优化器、科研搜索，以及评价器与失效机制。分别判断任务产物变好、改进器能力提高和多轮持续增益；冻结对照、外部验收、反馈权限与完整成本共同限定结论。

[研究问题](docs/evaluation-designs.md) · [递归机制](docs/mechanism-comparison.md) · [评价可靠性](docs/verification-comparison.md) · [迁移与成本](docs/transfer-cost-comparison.md) · [评价权限](docs/evaluation-access.md) · [发展脉络](docs/development.md) · [数据与指标](docs/benchmarks.md) · [论文详解](docs/paper-notes.md) · [时间线](docs/timeline.md) · [作者实现](docs/implementation.md) · [版本与资源](docs/resources.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)


[![让记忆内容与记忆架构共同演化](assets/figures/pmlr-v306-zhang26fa-fig-02.png)](assets/figures/pmlr-v306-zhang26fa-fig-02.png)

**让记忆内容与记忆架构共同演化。** MemEvolve以Encode、Store、Retrieve、Manage定义可编辑搜索空间，内环累积任务经验，外环按表现、费用与时延诊断并重设计。完整框架保留候选选择、Pareto排名和诊断—设计循环；分别计任务执行、候选评价及离线架构搜索。

图2 · Guibin Zhang et al. · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**研究资源：** [数据与指标](#数据与指标) · [作者实现与资源](#代码与资源) · [图源与许可](docs/figure-credits.md)

## News

- **2026-12-12**：加入学习型记忆维护/准入程序、技能课程、meta-optimizer、图状态与可执行规格研究；对比bank重置、改进器状态、验证访问和reference置信重加权。[机制与协议](docs/learned-improvement-procedures.md)。

- **2026-12-12**：加入联合过程监督、任务—专家共同演化、可验证自博弈、学习型记忆管理及持久经验失效研究；区分连续权重与每轮重训、目标期适应反馈和经验语义干预。[方法与协议比较](docs/self-improvement-controls.md)。

- **2026-12-12**：加入自博弈对手、能力反馈课程、程序记忆蒸馏和迭代续跑研究，比较角色更新、难度取样、经验库维护与后续训练分布；同时扩展时间线及三组方法/成本/评测比较。[机制与协议](docs/co-evolving-supervision.md)。

- **2026-12-12**：加入跨episode技能治理、主动检索策略、双粒度技能、可信记忆更新及技能生命周期研究，比较支持门控、局部检索干预与在线维护成本；另列事实记忆的个性化安全评价。[机制与协议](docs/continual-skill-governance.md)。

- **2026-12-12**：新增11项持久技能程序、记忆生成/选择、经验原则与预算评价研究；分别记录程序库/策略共同训练、验证写入门控、跨任务状态更新和全部模块token费用。[方法与协议](docs/skill-memory-feedback-loops.md)。

- **2026-12-12**：补充Metaⁿ的固定Ω、层栈与轨迹继承机制；数据/协议卡分列组件重置、反馈权限、所读修订和正式论文集日期。[数据与协议](docs/dataset-protocols.md)。

- **2026-12-12**：加入记忆程序搜索、持久playbook、团队种群与规则宪章的9项机制比较，分列搜索重复、部署重复、任务顺序与全流程费用。[方法和协议](docs/persistent-artifact-comparison.md)。

- **2026-12-08**：整理131篇论文、70个作者实现入口，补充改进对象、跨轮反馈、评价权限及负结果的专题导航。

## Contents

- [Research Insights](#research-insights)
- [持久工件比较](docs/persistent-artifact-comparison.md)

- [经典与前期代表](#经典与前期代表)
- [模型与数据进化](#模型与数据进化)
- [搜索与科研系统](#搜索与科研系统)
- [代码与优化器](#代码与优化器)
- [智能体技能与检索](#智能体技能与检索)
- [评测、验证与失效机制](#评测验证与失效机制)

## Research Insights

### 1. 演化对象：把程序、规则与搜索阶段分清

- **记忆程序与候选预算。** [MemEvolve](https://proceedings.mlr.press/v306/zhang26fa.html) 用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。 Kimi-K2的WebWalkerQA从52.35到69.41，相差17.06个百分点。GAIA每题API费0.085对0.086美元，时延693.33对505.46秒；离线设计搜索另计。 内环每候选从空库重新积累；固定架构迁移仍允许目标任务流更新记忆内容。主文每候选60含20复用，附录按轮40新题，单位不同；GAIA演化用Level1加TaskCraft，该设置保留GAIA任务暴露，严格留出另需独立任务。贪心每轮评估8个替换、对照评估3个整体后代，候选预算应分别报告；每题API费用计任务执行，整套搜索成本另列，时延可能增加。


[![沿版本树追踪可执行记忆程序](assets/figures/2026.emnlp-main.1364-fig-02.png)](assets/figures/2026.emnlp-main.1364-fig-02.png)

**沿版本树追踪可执行记忆程序。** MemPro完整双面板连接记忆构建/检索流水线与程序版本树。Evolving Agent根据日志选择版本、扩展代码、执行评价，并保留更好或退化分支。比较程序修改、日志反馈、父子继承和候选预算，再以独立任务验收。

图2 · Qingshan Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **离线搜索与部署重复。** [ALMA](https://arxiv.org/abs/2602.07755) 元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。 ALFWorld的70个已见构库任务后，留出任务动态部署成功率84.1%；mini Baba为33.3，Cheatsheet为38.0。0.09美元只覆盖所述构库/检索。 设计搜索在预划分学习集离线进行，部署阶段采用已选定的固定架构。三次deployment的SE描述部署重复，独立架构搜索另设重复单位；总体汇总与各域最优分别报告，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，元搜索和actor执行费用另列。沙箱/人工监督提供运行时控制，形式安全另依赖明确规格与证明。

- **版本树与问题历史划分。** [MemPro](https://aclanthology.org/2026.emnlp-main.1364/) 把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有移除代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。 固定演化程序可跨执行模型迁移；推理token统计排除离线演化。LoCoMo实现按逐QA聚合，类别均值表注与原表数值的权重关系仍需澄清。 GEPA已匹配优化器/迭代/演化题，形成匹配的提示优化对照；主表仍混合复跑和引用结果。成本仅任务推理、排除离线演化；同题多上下文共享问题来源；LoCoMo按问题划分后仍需单列历史交集。表1的类别均值表注与数值存在差异，当前源码按逐QA聚合，比较时同时保留表注与源码两种口径；总分、逐类别改善与程序安全分别验收。

- **静态规则与环境选择。** [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) 六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。 演化规则S=.556±.008、生产率91%，HHH S=.249/生产率30%；存活率均为33%。 33%存活上限来自淘汰规则，描述环境生存规则，安全性另用对应指标评价；分数权重体现设计选择。oneshot规约用不同元模型，结论适用于该有限网格，现实社会规范另需相应任务与价值评价。 该研究作为固定外部优化器搜索静态动作规则的相关对照；与演化记忆程序或可编辑改进器比较时，匹配搜索预算和重置策略。

### 2. 记忆与技能：区分资产、条目和学习型维护

- **资产创建与经验检索。** [Mem2Evolve](https://aclanthology.org/2026.acl-long.952/) 分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM保持固定参数。 8基准先保留各自Pass@1、成功率、EM及TravelPlanner五指标平均，再作基准等权宏平均；冷启动和预存经验分别比较。 主表冷启动与§5预存记忆实验分开；扩大工具集合与经验检索分别改变能力和信息，应交叉控制。LLM自生测试用于开发检查；外部正确性与同总预算的全流程效率另设独立评价。项目入口提供研究网页，方法实现覆盖以实际源码清单为准。


[![分开能力资产扩张与经验蒸馏](assets/figures/2026.acl-long.952-fig-02.png)](assets/figures/2026.acl-long.952-fig-02.png)

**分开能力资产扩张与经验蒸馏。** Mem2Evolve将Forward Inference中的规划、资产调用和执行，与Backward Evolution中的经验/资产维护配成双环。完整图保留Experience Memory与Asset Memory、工具/代理创建和单元测试自修正；固定权重、经验初态与完整生成预算分别比较。

图2 · Zihao Cheng et al. · [Paper](https://aclanthology.org/2026.acl-long.952/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **同题经验与跨题使用。** [ReasoningBank](https://arxiv.org/abs/2509.25140) 从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。 Gemini-2.5-flash在684个WebArena任务的成功率为40.5（基础策略）、48.8（ReasoningBank）、51.8（加MaTTS）；MaTTS并行k=5，最终仍按pass@1。 WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的基础策略、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

- **条目更新与执行反馈。** [ACE](https://arxiv.org/abs/2510.04618) Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一DeepSeekV3.1且关闭thinking模式，以控制强教师知识转移。 AppWorld四列均值基线42.4，离线GT提供59.4/屏蔽57.2，纯在线56.1/离线预热在线59.5。对GEPA的离线适配延迟53,898→9,517秒；GPT-5.1后端缓存命中91.8%。 上下文长度收益依赖任务和有效反馈；纯对抗反思可使结果降到基线以下。屏蔽GT设置保留执行反馈。适配延迟与rollout数描述适配阶段，完整线上任务总成本另列；缓存价格与部署实现相关。字段和计数支持更新追踪，策略有效性通过行为测试核验。


[![让经验获取、适配和条目精炼相互衔接](assets/figures/2026.findings-acl.829-fig-02.png)](assets/figures/2026.findings-acl.829-fig-02.png)

**让经验获取、适配和条目精炼相互衔接。** ReMe完整框架从过去轨迹提取经验，经检索和适配支持新任务，再选择新增洞见并清理低效条目。图中保留轨迹级/关键点级提取、成功/失败/比较策略和条目记录；以同初态任务流检验经验语义、维护成本与行为收益。

图2 · Zouying Cao et al. · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **bank重置与维护函数。** [Memory-R2](https://neurips.cc/virtual/2026/poster/152449)学习共享的extractor/manager参数，在每条global trajectory内跨session维护M，并让局部续跑从同一前驱M开始。[Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html)每输入重建共享bank，跨独立输入保留的是学后的准入controller θ。分别固定θ和标准化初始bank，在相同任务分布与预算下比较，定位维护函数学习和当前可用经验各自的贡献。

### 3. 执行与费用：联合记录顺序、动作和完整开销

- **共享种群与完整搜索。** [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) 元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。 Claude3.5 SWE-Verified同约29M token42.7 vs循环33.6；Best-of-10约40M达37.8。 跨查询顺序和共享状态影响结果；固定Claude3.5 BBEH44.5低于EvoAgent48.2；SWE-Lite固定Qwen480B57.6高于动态52.9。29M对应完整搜索与执行规模，应按整套流程计费。

- **反事实计划与实际时延。** [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) 跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，计划排序依据已观察转移和检索规则。 2agent SR .84 vs LLaMAR .72，步数18.69 vs20.63；4agent SR .82、Balance .74，低于3agent .87/.81。附录总时间269.76s vs166.43s、token47.82K vs35.65K，应与动作数并列解读。 动作数减少可伴随总时延增加；检索K10降至.82。跨trial记忆与运行顺序影响泛化，规则转移结论限于所测案例，扩展性用独立任务评价。附录总token与逐模块数分别保留各自分母。 所述协议定义跨trial与规则转移；独立抽样任务的比较需显式固定记忆保留范围。

- **在线模块与跨任务摊销。** [预算评价研究](https://aclanthology.org/2026.emnlp-main.1657/)把actor输入输出、workflow诱导、技能合成、检索和验证共同计量。655个WebArena任务的加权成功率、三运行Any/All和WorkArena的33类型×3seed分别解读；WorkArena结果对应Qwen3.6-27B。10步增强与15步普通代理提供近似预算控制，结合逐题费用分布和跨任务摊销条件比较在线模块的投入。


[![在同一预算内联读交互步数和成功](assets/figures/2026.emnlp-main.1657-fig-02.png)](assets/figures/2026.emnlp-main.1657-fig-02.png)

**在同一预算内联读交互步数和成功。** 在线记忆预算研究图2在Reddit/Gemini 3 Flash下完整展示成功率与每任务总K-token两面板，AWM费用以橙色标记。步数、actor输入输出和辅助模块费用分列，联合比较延长普通代理交互与在线增强。

图2 · Sina Hajimiri et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **检索决策的成对干预。** [PROACTAGENT](https://aclanthology.org/2026.findings-emnlp.775/)从相同前缀产生ret/no-ret续跑，以奖励和步数差学习检索时机，同时维护事实、情境与成功/失败/比较技能库。干预范围是选定的检索位置；比较中分别记录任务成功、步数奖励、32B抽取器和开放容量经验库的成本。


[![在同前缀分支上检查检索决策](assets/figures/2026.findings-emnlp.775-fig-02.png)](assets/figures/2026.findings-emnlp.775-fig-02.png)

**在同前缀分支上检查检索决策。** PROACTAGENT完整框架连接交互、经验积累和策略优化，并将事实、情境及三类技能分库存储。检索/不检索两条续跑共享前缀，以结果及效率差形成过程奖励。保留干预位置、查询次数、经验规模和额外教师费用。

图2 · Yuxuan Cai et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 改进器与迁移：用组件重置定位继承内容

- **任务代码与修改方法。** [Hyperagents](https://arxiv.org/abs/2603.19461)把任务agent和meta-agent放入同一可编辑程序。转移时交叉重置两个组件，并固定转移后的meta-agent生成50个任务agent；五次源搜索提供运行层面的重复。该设计可比较继承任务代码与继承修改方法的贡献，同时记录源检查点的后代增长选择规则。


[![用完整框架迁移面板观察继承后的表现](assets/figures/pmlr-v306-zhang26fa-fig-03.png)](assets/figures/pmlr-v306-zhang26fa-fig-03.png)

**用完整框架迁移面板观察继承后的表现。** MemEvolve图3将TaskCraft上演化的记忆系统迁移到OWL-Workforce与CK-Pro，两个面板保留各任务Pass@1及图中增益标注。两面板纵轴均从40起，增益沿原图百分号读取；固定架构迁移与目标任务流继续积累经验分别控制。

图3 · Guibin Zhang et al. · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **层栈、轨迹继承与固定Ω。** [Metaⁿ](https://arxiv.org/abs/2608.24735)让固定Ω读取跨任务轨迹与已有代码，生成前处理函数和辅助库；wrapper传递上下文并合并库。比较时分列档案最优与最佳单链，固定轨迹继承策略、搜索预算及停止条件。consolidation保留冻结旧trace，对新任务另测执行结果；深度曲线同时展示回退和恢复。

- **自调用优化器与技能重训。** [MoH](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html)将选中的可执行meta-optimizer用于下一轮自调用；[SISL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html)用逐步改善的轨迹库重训技能编码器、先验与底层策略，再重置高层策略。交叉重置改进器、skill和数据池，按完整阶段统计提案、执行、筛选及重训成本。SISL元测试保留冻结的底层技能并适应高层，迁移比较应保持这一适应预算。

### 5. 反馈与课程：追踪下一轮使用的状态

- **训练反馈与技能准入。** [EVOCHAMBER](https://arxiv.org/abs/2605.11136)按每题reward更新个体、团队和种群，下一题使用更新状态。[SkillRL](https://arxiv.org/abs/2602.08234)用验证失败扩充技能库，[SCOPE](https://arxiv.org/abs/2605.31433)用冻结初始Judge与外部文档生成课程。比较这三类闭环时，分别固定反馈访问、任务顺序、教师能力与总调用量，再以独立任务或冻结迁移检验持续收益。

  [MSCE](https://aclanthology.org/2026.findings-emnlp.1637/)要求至少两个不同episode支持、v_min=0.1及gain/support/stability门控，再将经验结晶为带来源与可靠度的技能。比较门控时固定任务流和基座，并分别统计结构检查、后续任务结果与目标域继续演化；with/without的收缩均值提供启发式增益，成对重放可进一步检验归因。


[![让证据、策略归纳与技能准入形成闭环](assets/figures/2026.findings-emnlp.1637-fig-01.png)](assets/figures/2026.findings-emnlp.1637-fig-01.png)

**让证据、策略归纳与技能准入形成闭环。** MSCE完整框架把交互归一为L1轨迹，向L2策略和L3环境认知归纳；支持、增益与稳定性门控将策略结晶为受生命周期管理的技能。保留终态反馈和局部反思回填，并交叉比较门控、任务顺序和后续验证。

图1 · Bo Tang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **自博弈与冻结对手。** [SPIRAL](https://arxiv.org/abs/2506.24119)与[MARSHAL](https://arxiv.org/abs/2510.15414)更新共享角色策略，使后续对手或搭档随能力变化。比较自博弈、冻结对手和历史策略池时固定游戏、基座及总交互预算；保留按游戏/角色的优势归一化，并将训练游戏分数与域外推理迁移分别报告。


[![分角色记录自博弈题池与同步更新](assets/figures/2026.emnlp-main.1734-fig-02.png)](assets/figures/2026.emnlp-main.1734-fig-02.png)

**分角色记录自博弈题池与同步更新。** MAE完整双面板保留Proposer、Solver、Judge及维护题池。题目质量筛选和难度估计影响后续样本，各角色优势分别归一再同步更新共享模型。比较自博弈、冻结角色与历史策略池时，保留筛选与评判调用。

图2 · Yixing Chen et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **能力驱动的取样。** [VideoCuRL](https://aclanthology.org/2026.acl-long.953/)使用奖励EMA扩展难度波前，[AdaC-GRPO](https://aclanthology.org/2026.findings-emnlp.2255/)用当前正确率选择ZPD组。相同样本池和总rollout预算下对照固定分布、预定课程与反馈驱动课程；动态测试、离线难度分数和重复访问费用单列，观察能力变化能否解释后续样本选择及留出任务收益。


[![以能力反馈驱动二维难度课程](assets/figures/2026.acl-long.953-fig-02.png)](assets/figures/2026.acl-long.953-fig-02.png)

**以能力反馈驱动二维难度课程。** VideoCuRL把视觉时序与认知难度分开，按能力反馈在二维网格推进波前，再结合动态稀疏KL和结构化复习。完整三部分图保留难度代理、批次选择和训练循环；固定样本池、总rollout及重复访问费用比较课程。

图2 · Hongbo Jin et al. · [Paper](https://aclanthology.org/2026.acl-long.953/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **重训参数与累积题池。** [PSV](https://proceedings.mlr.press/v306/wilf26a.html)每轮从θ0重训solver，同时扩张已验证specification/data池并更新proposer上下文。比较连续权重学习时，分别重置问题池、proposer历史与solver参数，以完整训练轮为计费单位，逐次rollout费用作为内部分项，明确哪些积累真正影响下一轮监督。

### 6. 归因与评价：交叉控制保留状态和反馈权限

- **程序库演化与学生训练。** [HASP](https://aclanthology.org/2026.emnlp-main.2086/)中固定库RS为59.3，演化库RS为60.3；固定库OPD为62.5，高于演化OPD的56.7。将库更新、教师介入和训练目标作为独立轴，以相同数据访问、验证和总费用比较，可检验组合的适用条件。


[![把程序函数干预、训练与库更新拆成比较轴](assets/figures/2026.emnlp-main.2086-fig-02.png)](assets/figures/2026.emnlp-main.2086-fig-02.png)

**把程序函数干预、训练与库更新拆成比较轴。** HASP完整图保留Program Functions对动作替换或上下文注入的干预，并将时机、模式、正确性和结果信号送往策略内化与技能库演化。分别冻结程序库、训练策略和教师介入，再按同数据与预算比较组合收益。

图2 · Hongjun Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **动态经验库与策略更新。** [PMD](https://arxiv.org/abs/2607.01480v1)保留题级经验、洞见和跨题行为库，并把记忆条件教师蒸馏到学生；[SGCD](https://aclanthology.org/2026.findings-emnlp.1566/)从新策略失败状态继续生成训练续跑。动态/冻结经验库×更新/冻结策略的交叉对照可分解记忆质量、训练反馈和分布变化的贡献。教师刷新、行为抽象及生成/筛选预算分别控制，最终学生与在线记忆增强系统分别测试。

- **适应期与独立终评。** [AlphaAgentEvo](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html)在目标期回测反馈下继续修改单个alpha；[CoNL](https://proceedings.mlr.press/v306/sui26a.html)以同源互评训练生成与评价角色，并包含benchmark测试期训练。把目标期数据、测试题、调参与checkpoint选择分别列为可访问信息，再用冻结策略的独立任务评价迁移，分别报告适应期收益和新任务表现。

- **经验语义与格式干预。** [Faithfulness](https://proceedings.mlr.press/v306/zhao26aw.html)区分移除整个经验段落与保留格式但破坏、替换其内容。将这些对照与真实在线记忆流结合，可检查收益来自经验语义、上下文结构或其他条件；固定任务流和初始状态，并分别评价raw轨迹与condensed经验。

- **reference刷新与优化对照。** [OWPO](https://proceedings.mlr.press/v306/yang26ay.html)的reference置信概率决定重加权区域与梯度幅度，π_old另用于重要性比率，advantage方向由固定verifier给出。主表使用先经AIME24选择的固定DAPO reference；另设弱prior实验，把每stage的AIME24最佳checkpoint冻为下一reference。将其作为相关优化机制，分别控制固定/刷新reference、checkpoint选择权限与总stage预算，再与显式经验或技能程序的更新比较。

## 数据与指标

[任务与指标](docs/benchmarks.md) · [逐篇数据协议](docs/dataset-protocols.md) · [协议 JSON](data/protocols.json) · [协议 CSV](data/protocols.csv) · [文献 JSON](data/papers.json) · [文献 CSV](data/papers.csv)

按任务、采样单位、教师信息、聚合指标与完整预算联读协议和结果。


[![按记忆填充比例分开读取Agent与Step准确率](assets/figures/2026.findings-acl.98-fig-03.png)](assets/figures/2026.findings-acl.98-fig-03.png)

**按记忆填充比例分开读取Agent与Step准确率。** ERRORPROBE图3按用于记忆填充的数据比例展示双轴学习曲线：红色左轴为Agent Accuracy，蓝色右轴为Step Accuracy。两轴范围分别保留，成对登记故障归因的agent级与step级指标、数据比例和基准外推广。

图3 · Jiazheng Li et al. · [Paper](https://aclanthology.org/2026.findings-acl.98/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与资源

[作者实现](docs/implementation.md) · [持久资产比较](docs/persistent-artifact-comparison.md) · [资源与访问](docs/resources.md) · [图源与许可](docs/figure-credits.md)

## Papers

专题日期倒序，经典沿历史顺序；日期依据及版本分别标注。

### 经典与前期代表

- **[2003-09-25 · arxiv_first_submission][Gödel Machines] Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements** [arXiv 2003] [Paper](https://arxiv.org/abs/cs/0309048) · [PDF](https://arxiv.org/pdf/cs/0309048v5)
  把效用、硬件与初始软件编码为公理；仅当证明立即执行自修改优于继续搜索时切换，证明搜索器本身也可被重写。

- **[2022-03-28 · arxiv_first_submission][STaR] STaR: Bootstrapping Reasoning With Reasoning** [NeurIPS 2022] [Paper](https://arxiv.org/abs/2203.14465) · [PDF](https://arxiv.org/pdf/2203.14465v2) · [Code](https://github.com/ezelikman/STaR)
  少量推理示例引导生成，按已知答案过滤；失败题给正确答案再合理化，去提示后训练；每轮从原始预训练权重重新微调。

- **[2023-03-20 · arxiv_first_submission][Reflexion] Reflexion: Language Agents with Verbal Reinforcement Learning** [NeurIPS 2023] [Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366v4) · [Code](https://github.com/noahshinn/reflexion)
  Actor、Evaluator与Self-Reflection把试错反馈转为文字经验，放入后续尝试上下文；冻结模型权重，记忆通常只保留1—3条。

- **[2023-05-25 · arxiv_first_submission][Voyager] Voyager: An Open-Ended Embodied Agent with Large Language Models** [TMLR 2024] [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291v2) · [Code](https://github.com/MineDojo/Voyager) · [Project](https://voyager.minedojo.org)
  自动课程根据当前状态和成败出目标，代码技能经执行/模型验证后写入可检索库，再组合旧技能解决更难目标。

- **[2023-10-03 · arxiv_first_submission][STOP] Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation** [COLM 2024] [Paper](https://arxiv.org/abs/2310.02304) · [PDF](https://arxiv.org/pdf/2310.02304v3) · [Code](https://github.com/microsoft/stop)
  种子代码改进器调冻结语言模型生成候选，再把改进器自身作为待改代码；元效用为它在下游程序上带来的平均效用。

- **[2025-05-06 · arxiv_first_submission][Absolute Zero Reasoner] Absolute Zero: Reinforced Self-play Reasoning with Zero Data** [NeurIPS 2025] [Paper](https://arxiv.org/abs/2505.03335) · [PDF](https://arxiv.org/pdf/2505.03335v3) · [Code](https://github.com/LeapLabTHU/Absolute-Zero-Reasoner)
  一个策略同时提出与解决代码三元组中的演绎、归纳、溯因任务，用执行器验证任务与答案，按当前可解难度自造强化学习课程。

- **[2025-06-16 · arxiv_first_submission][AlphaEvolve] AlphaEvolve: A coding agent for scientific and algorithmic discovery** [arXiv 2025] [Paper](https://arxiv.org/abs/2506.13131) · [PDF](https://arxiv.org/pdf/2506.13131v1) · [Project](https://github.com/google-deepmind/alphaevolve_results)
  以固定LLM集成进化整程序与元提示，发现可验证数学构造并优化实际计算基础设施。

### 模型与数据进化

- **[2026-11-23 · arxiv_first_submission][Self-Upgrading Embodied Agents] Self-Upgrading Embodied Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.31117) · [PDF](https://arxiv.org/pdf/2611.31117v2)
  冻结外层夜间协议，让具身语言agent读取自身权重/隐状态，并通过CPU Python直接写参数；最终保留一处由隐状态方向构成的秩一变换，无反向传播。

- **[2026-11-22 · arxiv_first_submission][SELFWRITE] Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.29513) · [PDF](https://arxiv.org/pdf/2611.29513v1)
  当前模型以白盒工具编写低秩权重编辑，合并后由编辑后的模型继续提出下一次修改。

- **[2026-11-20 · arxiv_first_submission][FinEvo] FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.28239) · [PDF](https://arxiv.org/pdf/2611.28239v1) · [Code](https://github.com/pcj-sudo/FinEvo)
  同一模型分上下文清理财务工作簿、出题、解题及审题；成功促加难、失败先排查题目缺陷，再用固定可执行奖励训练。

- **[2026-11-20 · arxiv_first_submission][Search-RSI] Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.27780) · [PDF](https://arxiv.org/pdf/2611.27780v2)
  由当前策略诊断跳数/关系稀有度/干扰密度前沿，任务与证据先暂存再同步提交，按探测结果路由RL或带特权提示的自示范。

- **[2026-10-24 · arxiv_first_submission][MORE] More: Mode-Optimized Reasoning with Self-Adaptive Effort for Self-Evolving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.33684) · [PDF](https://arxiv.org/pdf/2610.33684v2)
  先监督初始化直接/短链/长链/代码四模式，再在自产可验证任务上联合优化模式、作答和预算状态，难度/模式带随rollout结果更新；外层优化算法固定。

- **[2026-10-08 · arxiv_first_submission][MASS] Recursive Self-Improvement through Multi-Agent Self-Supervision** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.12176) · [PDF](https://arxiv.org/pdf/2610.12176v1) · [Code](https://github.com/SakanaAI/mass)
  同一模型搜索、执行并自评多agent工作流，再SFT吸收轨迹；新权重用于下一代全部角色。

- **[2026-10-03 · arxiv_first_submission][R-Quest] Questioning the Questions: Sustaining Self-Evolution in Reasoning Models** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.04299) · [PDF](https://arxiv.org/pdf/2610.04299v2) · [Code](https://github.com/JinYuanLi0012/R-Quest)
  用有效性初始化与冻结基座的新颖性判断，交替训练出题器和解题器，抑制自生成问题的无效与重复。

- **[2026-09-30 · arxiv_first_submission][ReSAIL] ReSAIL: Mitigating Collapse in Iterative Agent Self-Distillation** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.39306) · [PDF](https://arxiv.org/pdf/2609.39306v1)
  按有无特权信息的预测JSD选步骤，按轨迹均衡损失，并以学生到冻结教师的特权视图KL保留下一代教师能力。

- **[2026-09-29 · arxiv_first_submission][Gödel Forest] Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.36675) · [PDF](https://arxiv.org/pdf/2609.36675v2) · [Code](https://github.com/evolvent-ai/Godel-Forest)
  持久数据策略搜索树共享精炼成功/失败经验，各候选由相同基座重新训练，兼顾搜索深度与广度。

- **[2026-09-28 · arxiv_first_submission][OPT-Zero] Learning to Optimize through Solver-Grounded Self-Play** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.34205) · [PDF](https://arxiv.org/pdf/2609.34205v1)
  共享策略交替提出和求解优化建模题，外部优化器给可行/有界/最优值和代码反馈，按当前solver难度边界调整结构奖励及课程缓冲。

- **[2026-09-27 · arxiv_first_submission][COEVO] COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.33398) · [PDF](https://arxiv.org/pdf/2609.33398v1)
  按策略熵和提示注意力状态改策略脚手架，再由新上下文产生下一段在线RL经验，固定任务/奖励/优化器。

- **[2026-09-24 · arxiv_first_submission][SPADE] Self-Play Pretraining with Zero Data** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.30063) · [PDF](https://arxiv.org/pdf/2609.30063v1)
  两个独立参数、随机初始化的Transformer分别生成可执行程序和学习其输出字节；用学习梯度与历史参数变化的对齐奖励改进生成课程。

- **[2026-09-11 · arxiv_first_submission][EvoRS] EvoRS: On-Policy Self-Evolution of Reward Systems for Open-Ended Reinforcement Learning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.12459) · [PDF](https://arxiv.org/pdf/2609.12459v1)
  奖励系统写为评分准则与组合的DAG，每五步GRPO利用当前策略响应及节点奖励轨迹修改；独立设计模型保持固定，更新间奖励图冻结。

- **[2026-08-31 · arxiv_first_submission][S3Gym] S3Gym: Can LLMs Turn Self-Testing and Self-Judging into Self-Improvement?** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.31100) · [PDF](https://arxiv.org/pdf/2608.31100v1)
  以七游戏分离宽松探索、严格评价和自判，比较原轨迹、摘要记忆与参数训练能否将反馈转成后续策略。

- **[2026-08-26 · arxiv_first_submission][KBevo] Co-Evolving Structured Knowledge and Reasoning in Language Models** [COLM 2026] [Paper](https://arxiv.org/abs/2608.26386) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fa5b423e24b442180bcd4e13ae75a27f-Paper-Conference.pdf) · [Code](https://github.com/kilian-group/KBevo)
  单策略共训外部三元组构建与检索推理，以问答奖励回传知识结构效用。

- **[2026-08-20 · arxiv_first_submission][EnvHarness] EnvHarness: Awakening Static Worlds for Agent Learning** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.19880) · [PDF](https://arxiv.org/pdf/2608.19880v1) · [Code](https://github.com/google-research/envharness)
  在环境接口上重塑初始状态、观察/动作合同和跨环境组合，以当前策略失败诊断构造课程；主自动管线用Stage/Contract，Chain为另行组合实验。

- **[2026-07-26 · arxiv_first_submission][RLSVR / SpyRL] From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement** [COLM 2026] [Paper](https://arxiv.org/abs/2607.23802) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fd0705710bf01b88a60a3d479ea341d9-Paper-Conference.pdf) · [Code](https://github.com/wangqinsi1/RLSVR/tree/1a649fd3f2a6ff05b8d4ea0d4eee7770ebb70f4a)
  把开放输出质量转为信息不对称身份识别博弈，交替训练生成与检测策略。

- **[2026-07-08 · arxiv_first_submission][Hallucination Self-Play] Hallucination Self-Play: Bootstrapping Reinforced Detector via Evolved Generator** [COLM 2026] [Paper](https://arxiv.org/abs/2607.07993) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/57444e14ecd9e2c8f603b4f012ce3811-Paper-Conference.pdf) · [Code](https://github.com/maybenotime/Hallucination_Self-Play)
  交替强化生成幻觉与检测器，用反投机过滤维持可学习的对抗数据。

- **[2026-07 · conference_month][AdvEvo-MARL] AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)
  联合训练不同骨干的攻击者与任务防守者，把最终输出安全和中间传播分开评估。

- **[2026-07 · conference_month][SELF-REDTEAM] Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)
  共享语言模型在线轮换攻防角色，同时控制不当回答与良性请求过拒。

- **[2026-06-17 · arxiv_first_submission][Rubric-Conditioned Self-Distillation] Rethinking Reward Supervision: Rubric-Conditioned Self-Distillation** [COLM 2026] [Paper](https://arxiv.org/abs/2606.19327) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/16fafdc5e8ab22780873d607ce4387a8-Paper-Conference.pdf) · [Code](https://github.com/carriegu0818/RCSD)
  将评分类目蒸馏到token反馈，作为自生成监督与特权信息的必要机制对照。

- **[2026-05-29 · arxiv_first_submission][SCOPE] SCOPE: Self-Play via Co-Evolving Policies for Open-Ended Tasks** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2605.31433) · [PDF](https://arxiv.org/pdf/2605.31433v1) · [Code](https://github.com/EdinburghNLP/SCOPE)
  Challenger/Solver交替GRPO，用外部文档生成题目和rubric；Judge冻结为初始模型，solver只见题并通过多轮检索补信息差，课程保持中等难度。

- **[2026-05-26 · arxiv_first_submission][SIA] SIA: Self Improving AI with Harness & Weight Updates** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.27276) · [PDF](https://arxiv.org/pdf/2605.27276v2) · [Code](https://github.com/hexo-ai/sia) · [Project](https://hexolabs.com/sia)
  固定反馈agent按轨迹选改harness或训练LoRA，并选PPO/GRPO等更新方法；实测各域在harness停滞后进行权重更新，反馈agent自身未被更新。

- **[2026-05-08 · arxiv_first_submission][SEIF] SEIF: Self-Evolving Reinforcement Learning for Instruction Following** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.07465) · [PDF](https://arxiv.org/pdf/2605.07465v1) · [Code](https://github.com/Rainier-rq1/SEIF)
  Instructor与Follower交替GRPO，Filter/Judger在轮内冻结、轮间从最新Follower刷新；反向奖励找有效难指令，约束级满足率指导Follower。

- **[2026-04-22 · arxiv_first_submission][Self-Guided Self-Play] Scaling Self-Play with Self-Guidance** [COLM 2026] [Paper](https://arxiv.org/abs/2604.20209) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b54a93090407850f069ab52a072d5bc8-Paper-Conference.pdf) · [Code](https://github.com/LukeBailey181/sgs)
  以固定Guide判断与未解目标相关且简洁的合成子题，抑制长期出题器奖励投机。

- **[2026-04-17 · arxiv_first_submission][ACE (solver–adversary)] ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.16299) · [PDF](https://arxiv.org/pdf/2605.16299v2)
  同基座solver造代码、adversary造无期望输出测试输入，用执行失败选择对抗偏好并KTO训练，对混合原测试/对抗执行得分筛程序作SFT。

- **[2026-04-03 · arxiv_first_submission][Vocabulary Dropout] Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution** [COLM 2026] [Paper](https://arxiv.org/abs/2604.03472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/d16152d53088ad779ffa634e7bf66166-Paper-Conference.pdf) · [Code](https://github.com/ARC-ASU/vocab_dropout)
  对出题器输出词表施加随批变化的硬遮罩，检验探索多样性与题目质量是否同时维持。

- **[2026-03-17 · arxiv_first_submission][MetaClaw] MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.17187) · [PDF](https://arxiv.org/pdf/2603.17187v1) · [Code](https://github.com/aiming-lab/MetaClaw)
  失败蒸馏技能与闲时LoRA策略更新分离，利用版本buffer控制支持/查询反馈。

- **[2026-03-16 · arxiv_first_submission][SAGE] SAGE: Multi-Agent Self-Evolution for LLM Reasoning** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.15255) · [PDF](https://arxiv.org/pdf/2603.15255v2)
  共享骨干承担Challenger/Planner/Solver/Critic四角色，题目和计划按质量过滤，正确性由外部答案/测试验证，按角色归一奖励联合训练。

- **[2026-02-10 · arxiv_first_submission][Learnable Information Gain] Self-Play Only Evolves When Self-Synthetic Pipeline Ensures Learnable Information Gain** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.02218) · [PDF](https://arxiv.org/pdf/2603.02218v2)
  以可学习信息的prequential-MDL近似诊断自合成课程，提出非对称角色共演化、容量预算增长、主动寻外部信息三种设计方向；实测为小规模诊断，并非三模块完整闭环。

- **[2026-02-09 · arxiv_first_submission][SkillRL] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234v2) · [Code](https://github.com/aiming-lab/SkillRL)
  教师从成败蒸馏分层技能，先SFT再GRPO并从验证失败递归扩库，区分强教师与同策略自蒸馏。

- **[2026-01-11 · arxiv_first_submission][Dr.Zero] Dr. Zero: Self-Evolving Search Agents without Training Data** [COLM 2026] [Paper](https://arxiv.org/abs/2601.07055) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/8204f54f6cd8f0db1765a274e94ceaac-Paper-Conference.pdf)
  从外部文档构造QA并交替训练出题与搜索解题，以hop分组奖励缓解出题稀疏。

- **[2026 · year_only][Variational Co-Evolution] Variational Co-Evolution via Reinforcement Learning** [COLM 2026] [Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/54c67d3db2df24a31cf045525f9460b9-Paper-Conference.pdf)
  将提示生成视为潜在决策，以解题正确率奖励提示、以条件正确性校准解答奖励，共同RL训练提示与解题策略。

- **[2026 · formal_publication_year][StepORLM] StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf) · [Code](https://github.com/0xzhouchenyu/StepORLM)
  外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。 更新后的策略改变后续候选轨迹，更新后的GenPRM改变后续偏好选择和训练权重；两者共同生成下一轮监督。

- **[2026 · formal_publication_year][AC/DC] Discovering Novel LLM Experts via Task-Capability Coevolution** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)
  模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。 模型能力改变任务适应类型与任务筛选；接受的新任务改变下一代模型的行为描述、质量/多样性选择与后续父代。

- **[2026 · formal_publication_year][SSP] Search Self-Play: Pushing the Frontier of Agent Capability without Supervision** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf) · [Code](https://github.com/Qwen-Applications/SSP)
  从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。 更新后的proposer改变后续问题难度和证据轨迹，更新后的solver改变提问奖励及RAG门控；共同改变下一轮课程。

- **[2026 · formal_publication_year][SVS] Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf) · [Code](https://github.com/MasterVito/SvS)
  当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。 策略能力改变困难题筛选、生成变式及其解出率，因而改变后续课程与问题生成梯度。

- **[2025-11-20 · arxiv_first_submission][Agent0] Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning** [COLM 2026] [Paper](https://arxiv.org/abs/2511.16043) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/01977a08d8e76cf4df40b5b57407c9eb-Paper-Conference.pdf) · [Code](https://github.com/aiming-lab/Agent0)
  同Base初始化出题与解题模型，以不确定性/工具使用驱动出题，再以多数伪标签训练执行器。

- **[2025-10 · first_preprint_month][MARSHAL] MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.15414) · [Code](https://github.com/thu-nics/MARSHAL)
  以角色内的turn-level reward-to-go替代整局统一优势，比较竞争与合作游戏训练的迁移。

- **[2025-10 · first_preprint_month][CoMAS] CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)
  将求解、批评和评分作为可轮换的交互角色，以互补奖励分别强化各主体策略。

- **[2025-09 · first_preprint_month][Vision-Zero] Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)
  在看图平民与空白图间谍的信息不对称游戏中交替训练线索生成和身份识别策略。

- **[2025-08-07 · arxiv_first_submission][R-Zero] R-Zero: Self-Evolving Reasoning LLM from Zero Data** [ICLR 2026] [Paper](https://arxiv.org/abs/2508.05004) · [PDF](https://arxiv.org/pdf/2508.05004v4) · [Code](https://github.com/Chengsong-Huang/R-Zero)
  同一基座初始化独立Challenger/Solver，轮流GRPO；用solver十次回答的多数一致性生成伪标签，并把挑战难度保持在解答边界附近。

- **[2025-06 · first_preprint_month][SPIRAL] SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.24119) · [Code](https://github.com/spiral-rl/spiral)
  以同一模型扮演零和语言游戏两方，按游戏和角色维护回报基线，观察推理迁移及思考坍缩。

- **[2025-05-20 · arxiv_first_submission][Self-Evolving Curriculum] Self-Evolving Curriculum for LLM Reasoning** [COLM 2026] [Paper](https://arxiv.org/abs/2505.14970) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/409fcc9d24b549969b8b9be68b56a7be-Paper-Conference.pdf) · [Code](https://github.com/ServiceNow/sec)
  非平稳bandit按平均绝对优势代理选择预定义难度/题型，控制课程与学习模型的耦合。

### 搜索与科研系统

- **[2026-10-07 · arxiv_first_submission][RSI-Forge] RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.09426) · [PDF](https://arxiv.org/pdf/2610.09426v1)
  作者、独立上下文审查者与复现者把论文转成可执行环境，独立复现优于初始方案才纳入，并以封存测试评分。

- **[2026-10-02 · arxiv_first_submission][CISE] Reliable Self-Evolution with Imperfect Proxy Rewards** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02975) · [PDF](https://arxiv.org/pdf/2610.02975v2) · [Code](https://github.com/MLAI-Yonsei/CISE)
  用历史数据校准代理奖励区间，把整个区间处于可行域作为候选接受条件；演化中更新假设/校准基函数，不在每步取得昂贵真奖励。

- **[2026-09-30 · arxiv_first_submission][ScholarEvolve] Learning from Research: Toward Lifelong Agent Harness Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.40169) · [PDF](https://arxiv.org/pdf/2609.40169v1) · [Code](https://github.com/UCSB-NLP-Chang/ScholarEvolve)
  从失败提炼能力缺口，按论文机制主题探索五模块变异，并以完整程序验证模块交叉组合。

- **[2026-09-28 · arxiv_first_submission][RSI-Master] RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.35561) · [PDF](https://arxiv.org/pdf/2609.35561v2) · [Code](https://github.com/DorothyDUUU/RSI-Master)
  Experiment OS约束实验动作并保留checkpoint谱系，Main/Worker/Reviewer研究DAG根据证据分支和重定向训练探索。

- **[2026-09-22 · arxiv_first_submission][AIDE²] Recursive self-improvement of AI research agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.26457) · [PDF](https://arxiv.org/pdf/2609.26457v1)
  外层改写研究agent代码，内层以固定美元预算优化科研任务；私有任务成绩用于外层选优。

- **[2026-09-15 · arxiv_first_submission][ScienceBuddy] ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.17523) · [PDF](https://arxiv.org/pdf/2609.17523v1) · [Code](https://github.com/Gen-Verse/ScienceBuddy)
  交替固定模型改指令/技能、固定harness做RL，以科学任务及受限模拟反馈演示模型与工作程序的耦合改进。

- **[2026-09-14 · arxiv_first_submission][Dream-RSI] Dream-RSI: Recursive Self-Improvement through Evolving Worlds** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.14858) · [PDF](https://arxiv.org/pdf/2609.14858v2) · [Code](https://github.com/zhengkid/Dream-RSI)
  将历史发现树作为受限回放世界，离线选择探索策略代码，再部署在线积累新树；模型和评价器固定。

- **[2026-09-01 · arxiv_first_submission][RingMoClaw] RingMoClaw: An Experience-Inspired Multi-Agent Framework for Self-Evolving Research in Remote Sensing** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.00814) · [PDF](https://arxiv.org/pdf/2609.00814v3)
  科研执行链与异族Critic分工，用外部文献和内部试验双流经验指导模型结构/数据/训练策略搜索；系统提示、审查角色与外层管线固定。

- **[2026-07 · conference_month][EvoMAS] EvoMAS: Evolutionary Generation of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)
  元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。

- **[2026-07 · conference_month][Evolved Constitutions] Evolving Interpretable Constitutions for Multi-Agent Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)
  六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。

- **[2026-06-16 · arxiv_first_submission][SEAGym] SEAGym: An Evaluation Environment for Self-Evolving LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.17546) · [PDF](https://arxiv.org/pdf/2606.17546v1) · [Code](https://github.com/antropy-research/SEAGym)
  在Harbor任务上统一训练批、冻结update-validation、ID/OOD与回放视图；只记录原方法更新，不替它接受、拒绝或回滚，暴露中途损坏和恢复。

- **[2026-06-01 · arxiv_first_submission][AgentCL] AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3) · [Project](https://yihengshu.github.io/)
  用依赖/常规任务流及独立来源留出，分开首次在线收益PG、冻结记忆重测变化SG和独立泛化GG；MemProbe整理交互/洞见/技能，限制错误轨迹复用。

- **[2026-04-23 · arxiv_first_submission][MathDuels] MathDuels: A Self-Play Benchmark That Grows** [COLM 2026] [Paper](https://arxiv.org/abs/2604.21916) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b81d83165e3145a2e7d33bb5e33ea913-Paper-Conference.pdf)
  用相互出题/解题的动态评价池分开测author与solver，以Rasch估难度和能力。

- **[2026-04-20 · arxiv_first_submission][EvoOR-Agent] Co-evolving Agent Architectures and Interpretable Reasoning for Automated Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.17708) · [PDF](https://arxiv.org/pdf/2604.17708v2)
  跨任务演化OR工作流图、推理路径及知识引导变异，并分train/test与整域OOD。

### 代码与优化器

- **[2026-11-17 · arxiv_first_submission][Modular Gated Harnesses] Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22299) · [PDF](https://arxiv.org/pdf/2611.22299v1)
  四组件/四阶段架构归纳配合小规模原始实验：逐模块改代码，运行覆盖、验证不退与token上限决定接受，比较提示反思和整harness重写。

- **[2026-11-16 · arxiv_first_submission][ELITE] Evaluation-Free Recursive Self-Improvement for Coding Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.21056) · [PDF](https://arxiv.org/pdf/2611.21056v1)
  同父代独立实现多种改动，再读实现协调互补/冲突机制，重实现为单一后代；演化中不读取下游任务结果，编译/导入/接口和smoke检查只验有效性。

- **[2026-11-13 · arxiv_first_submission][SIM] Self-Improvement Memory Enables Continual Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856v2) · [Project](https://lucasxinyu.github.io/sim/)
  给固定harness优化器保存根因、编辑理由、预期/实测结果和来源，在兼容任务/模型改变后沿同一源harness继续修改，而非只移交harness代码。

- **[2026-11-01 · arxiv_first_submission][RSI-Env] RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01736) · [PDF](https://arxiv.org/pdf/2611.01736v1)
  环境版本化模型、harness与持久研究状态；Self把被接纳的目标agent变为下一轮Improver，Teacher由固定外部强模型修改目标。

- **[2026-10-30 · arxiv_first_submission][Exo] Exo: An Architecture for Self-Improving Systems at Runtime** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.00463) · [PDF](https://arxiv.org/pdf/2611.00463v1) · [Code](https://github.com/exoharness/exo/tree/c5c1963a3445417e64938c139da88edd9154075d)
  运行中的agent可改executor及其自改策略，保护层只管追加历史、版本化持久状态与独立激活权限，让任务继续时切换策略而不擦除执行证据。

- **[2026-10-26 · arxiv_first_submission][Skill∞] Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.35434) · [PDF](https://arxiv.org/pdf/2610.35434v1) · [Project](https://github.com/taowangcheng/Skill-Infinity)
  把技能优化程序写为可改meta-skill，用技能优化任务的收益评价它，再跨任务复用；评分器不可改。

- **[2026-10-23 · arxiv_first_submission][HarnessMinusMinus] HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.32813) · [PDF](https://arxiv.org/pdf/2610.32813v3) · [Code](https://github.com/microsoft/HarnessMinusMinus)
  用可执行决策图、收据条件守卫和回调替换减少重复模型调用；RSI专节与附录提供人工演化序列及自主候选全拒绝的对照，作为评价/成本研究收录。

- **[2026-10-23 · arxiv_first_submission][RSI-Opt] RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.32026) · [PDF](https://arxiv.org/pdf/2610.32026v1)
  跨训练run积累优化agent的playbook/代码库/决策日程，再在每run内自适应优化器程序。

- **[2026-10-19 · arxiv_first_submission][HarnessPro] HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.26770) · [PDF](https://arxiv.org/pdf/2610.26770v2) · [Code](https://github.com/pzs19/HarnessPro)
  从任务描述和初始轨迹自造测试、诊断失败与费用，递归改harness并保留Lite/Medium/Heavy Pareto候选；搜索不取官方答案，但生成测试仍是代理。

- **[2026-10-15 · arxiv_first_submission][MetaShare] MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.21887) · [PDF](https://arxiv.org/pdf/2610.21887v2)
  把自修改写成含正负增量的机制记录，跨源父节点检索成功与失败，类型多样化和任务盲审计指导后续修改。

- **[2026-10-09 · arxiv_first_submission][Harness²] Harness^2: Recursive Agent Harnessing for an Open World** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.14224) · [PDF](https://arxiv.org/pdf/2610.14224v1) · [Code](https://github.com/google-research/harness2)
  任务内Propose–Probe–Compose对比harness执行，任务后保留采纳代码及改进经验，指导下一任务的提案与组合。

- **[2026-10-06 · arxiv_first_submission][RLDISCOVER] RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.09218) · [PDF](https://arxiv.org/pdf/2610.09218v1)
  以分解函数搜索和多保真筛选发现RL算法，再以整程序变异合并组件。

- **[2026-10-04 · arxiv_first_submission][MESH-Harness] MESH-Harness: Self-Improving Agent Harnesses via Bandit-Guided Compositional Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.05300) · [PDF](https://arxiv.org/pdf/2610.05300v1)
  按固定功能槽组合模块，用共享线性bandit与协方差指导整配置选择，执行轨迹驱动模块池刷新。

- **[2026-10-02 · arxiv_first_submission][VERSE] VERSE: Verified Self-Evolving Optimizer for Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02616) · [PDF](https://arxiv.org/pdf/2610.02616v1) · [Code](https://github.com/wzekai/VERSE)
  执行验证、失败回放和步骤扰动帮助修改任务harness，同时允许优化器修改自身提示、工具和技能。

- **[2026-09-29 · arxiv_first_submission][SelfSearch] SelfSearch: Reward-Free Search for Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.37968) · [PDF](https://arxiv.org/pdf/2609.37968v2)
  agent读先前自修改记录，改自身仓库后由后代执行下一次修改；两条定性方向谱系共享上一代记录，搜索不访问下游基准。

- **[2026-09-29 · arxiv_first_submission][MILO] MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.38349) · [PDF](https://arxiv.org/pdf/2609.38349v1)
  保留接受与拒绝修改的岛屿谱系，由agent多步变异；停滞时orchestrator重派变异器、嫁接、分岛或调整课程。

- **[2026-09-29 · arxiv_first_submission][Multi-Task Self-Evolving Harnesses] Multi-Task Self-Evolving Harnesses with the Agent as Its Own Optimizer** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.38372) · [PDF](https://arxiv.org/pdf/2609.38372v3) · [Code](https://github.com/xqkkk/self-evolving-harness)
  同一冻结模型在同一harness先执行多域题、再读完整记录直接编辑自身harness，接续新域时混入旧成功锚。

- **[2026-09-21 · arxiv_first_submission][RRSI] RRSI: Regularized Recursive Self-Improvement of Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.24972) · [PDF](https://arxiv.org/pdf/2609.24972v3) · [Code](https://github.com/google-research/rrsi)
  以退火编辑预算、历史证据和泄漏筛查约束harness搜索，并按噪声与费用接受修改、修剪低效组件。

- **[2026-09 · formal_publication_month][PathWise] PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf) · [Code](https://github.com/oguzhangungordu/PathWise)
  Policy提出父集合及自然语言推导κ，world-model生成候选heuristic；在D上执行评价后选best写图，两critic按行动收益与best/worst对照生成routed reflections。叶优先更新下一population。

- **[2026-08-25 · arxiv_first_submission][Metaⁿ] Metaⁿ: Recursive Self-Improvement through Emergent Depth** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2608.24735) · [PDF](https://arxiv.org/pdf/2608.24735v2) · [Code](https://github.com/minnesotanlp/meta-n)
  固定元操作Ω反复读取跨任务执行轨迹和既有层代码，生成策略前处理函数及可调用辅助库；层间上下文条件化与层链档案搜索累积改进，演化对象是代码层栈与输入历史。

- **[2026-08-14 · arxiv_first_submission][HELIX] HELIX: Model-Harness Co-evolution for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.13951) · [PDF](https://arxiv.org/pdf/2608.13951v1) · [Code](https://github.com/HKUDS/HELIX)
  用typed ports、源组件与recipe把harness组合明确化，保存干预身份和成败轨迹，生成可用于下一次模型更新的兄弟对照数据。

- **[2026-08-09 · arxiv_first_submission][HSI] Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.08466) · [PDF](https://arxiv.org/pdf/2608.08466v1) · [Code](https://github.com/TailinZhou/hsi)
  任务harness、evolver策略和meta-evolver分层；同一冻结模型分上下文修改任务代码及改进策略，meta-evolver执行模板作为固定外锚。

- **[2026-08-07 · arxiv_first_submission][ReASearch] The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows** [COLM 2026] [Paper](https://arxiv.org/abs/2608.06714) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/414f31013a771e4325c29aefecae5471-Paper-Conference.pdf)
  把优化问题交给具Python/终端与持久lessons的通用agent，作为固定优化循环对照。

- **[2026-07-24 · arxiv_first_submission][MetaEvolve] Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning** [COLM 2026] [Paper](https://arxiv.org/abs/2607.21971) · [PDF](https://arxiv.org/pdf/2607.21971v2)
  从静态代码池合成带历史/得分的改进上下文，以执行正确性×速度增量训练提案模型，再冻结模型进入演化搜索；直接训练编辑技能，部署时学习程序固定。

- **[2026-07-17 · arxiv_first_submission][RHI] Recursive Harness Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.15524) · [PDF](https://arxiv.org/pdf/2607.15524v1)
  将harness写成角色、通信contract与hop的文本规格；固定优化器读取当前规格及历次自身输出的成对偏好，逐题修改工作流。

- **[2026-06-24 · arxiv_first_submission][Red Queen Gödel Machine] The Red Queen G\"odel Machine: Co-Evolving Agents and Their Evaluators** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.26294) · [PDF](https://arxiv.org/pdf/2606.26294v3)
  在共享可编辑工作区共演化任务、评价和meta-agent；评价器只在epoch边界经固定标注锚替换，选择性删除依赖旧评价器的统计记录，避免混用不同时期效用。

- **[2026-06-08 · arxiv_first_submission][Self-Harness] Self-Harness: Harnesses That Improve Themselves** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.09498) · [PDF](https://arxiv.org/pdf/2606.09498v3)
  同一冻结模型用当前harness提出多个小修改，从经验证的失败簇诊断；候选经双集合门控后合并兼容改动，拒绝分支也保存供后续诊断。

- **[2026-04-05 · arxiv_first_submission][Combee] Combee: Scaling Prompt Learning for Self-Improving Language Model Agents** [COLM 2026] [Paper](https://arxiv.org/abs/2604.04247) · [PDF](https://arxiv.org/pdf/2604.04247v2)
  为ACE/GEPA反思更新提供并行扫描、重复反思和动态批次，作为固定优化器工程对照。

- **[2026-03-30 · arxiv_first_submission][Meta-Harness] Meta-Harness: End-to-End Optimization of Model Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.28052) · [PDF](https://arxiv.org/pdf/2603.28052v1) · [Code](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)
  固定编码提案器按需读取所有候选代码、得分与原始轨迹，经接口校验后评测并保存Pareto前沿；不预设父选择规则。

- **[2026-03-19 · arxiv_first_submission][Hyperagents] Hyperagents** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2603.19461) · [PDF](https://arxiv.org/pdf/2603.19461v2) · [Code](https://github.com/facebookresearch/Hyperagents)
  把任务agent与修改任务/元agent的meta-agent放入同一可编辑程序，后代能修改产生下一轮改进的方法；主实验档案、评价和父选择框架仍固定。

- **[2026-03-19 · arxiv_first_submission][Learning to Self-Evolve] Learning to Self-Evolve** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.18620) · [PDF](https://arxiv.org/pdf/2603.18620v1) · [Code](https://github.com/chenyn66/learning-to-self-evolve)
  训练专门上下文编辑策略，以一次编辑的增益作优势，再由固定UCB树组合多轮编辑。

- **[2026-03-15 · arxiv_first_submission][CausalEvolve] CausalEvolve: Towards Open-Ended Discovery with Causal Scratchpad** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.14575) · [PDF](https://arxiv.org/pdf/2603.14575v2)
  用程序因子、回报和近优策略更新选父/灵感偏好，分析因果语言与实测证据的边界。

- **[2026-02-26 · arxiv_first_submission][EvoX] EvoX: Meta-Evolution for Automated Discovery** [COLM 2026] [Paper](https://arxiv.org/abs/2602.23413) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fc9f83d9925e6885e8f1ae1e17b3c44b-Paper-Conference.pdf) · [Code](https://github.com/skydiscover-ai/skydiscover)
  在停滞时重写选父、灵感选择与变异策略，直接让搜索策略代码随任务适应。

- **[2026-02-10 · arxiv_first_submission][AutoHarness] AutoHarness: improving LLM agents by automatically synthesizing a code harness** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.03329) · [PDF](https://arxiv.org/pdf/2603.03329v1)
  树中保留代码假设，用Thompson采样选择修改节点，由固定模型按环境非法动作/奖励反馈改进动作验证器或整套代码策略。

- **[2026-02-04 · arxiv_first_submission][Group-Evolving Agents] Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing** [COLM 2026] [Paper](https://arxiv.org/abs/2602.04837) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/87b321515dc33137ffcc5d1654b7d182-Paper-Conference.pdf) · [Code](https://github.com/UCSB-AI/GEA)
  以群为进化单元，共享失败轨迹与框架补丁，从分支经验合成可迁移工具和工作流。

- **[2026 · formal_publication_year][AlphaAgentEvo] AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)
  当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。 更新后的策略改变下一批种子的候选、反思与回测轨迹；学习对象包括改进alpha的程序化策略，而不只是某个最终alpha。

- **[2026 · formal_publication_year][CALM] CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf) · [Code](https://github.com/whxru/CALM)
  池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。 改进的启发式与全局组件说明改变后续prompt；微调后的生成器改变候选分布。停滞collapse仅保留原始种子与当前最佳重启探索。

- **[2026 · formal_publication_year][ReVeal] ReVeal: Self-Evolving Code Agents via Reliable Self-Verification** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf) · [Code](https://shimly-2.github.io/ReVeal.github.io/)
  同一策略交替生成代码与自构测试，工具执行痕迹作为下一回合上下文；TAPO在PPO actor-critic中替换优势估计，联合最终解、代际代码改进与测试合法性奖励训练生成和验证能力。训练测试先在golden code核合法，推理无golden时执行全部自构测试。

- **[2025-10-24 · arxiv_first_submission][Huxley–Gödel Machine] Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine** [ICLR 2026] [Paper](https://arxiv.org/abs/2510.21614) · [PDF](https://arxiv.org/pdf/2510.21614v3) · [Code](https://github.com/metauto-ai/HGM)
  将扩展与评价拆开，按谱系后代的CMP估计选父，用有限经验近似研究自改进潜力而非只看当前任务分。

- **[2025-06-03 · arxiv_first_submission][ACEvo] ACEvo: Adversarial Co-Evolution of Problem Distributions and Solvers for Combinatorial Optimization** [COLM 2026] [Paper](https://arxiv.org/abs/2506.02594) · [PDF](https://arxiv.org/pdf/2506.02594v2)
  用冻结LLM交替改实例生成程序和启发式求解程序，按对手弱点、反思记忆与多样性形成符号对抗课程。

- **[2025-05-29 · arxiv_first_submission][Darwin Gödel Machine] Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents** [ICLR 2026] [Paper](https://arxiv.org/abs/2505.22954) · [PDF](https://arxiv.org/pdf/2505.22954v3) · [Code](https://github.com/jennyzzt/dgm)
  父agent修改自身代码产生后代，并保留暂时退化但仍能编辑代码的分支；档案选择和外部诊断步骤保持固定。

### 智能体技能与检索

- **[2026-11-30 · arxiv_first_submission][PRISM] PRISM: A Personalized Dual-Memory Self-Evolving Framework** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.41123) · [PDF](https://arxiv.org/pdf/2611.41123v1)
  把用户图记忆和agent程序/经验记忆结合，以TIL价值筛池，再用反馈奖励训练本地策略，作为有限记忆—策略适应对照。

- **[2026-11-29 · arxiv_first_submission][GroundedRSI] Grounded Recursive Self-Improvement of Robot Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.39595) · [PDF](https://arxiv.org/pdf/2611.39595v2)
  冻结模型只改规则/测量事实，静态门控与成对验证决定继承；元层可改提案方法文本，保护评价集和接受规则。

- **[2026-11-25 · arxiv_first_submission][RoboEvo²] RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.34675) · [PDF](https://arxiv.org/pdf/2611.34675v1) · [Code](https://github.com/kaiknower/RoboEvo2)
  策略失败驱动代码、示范辅助及代码+策略三路修复，成功纠正反向蒸馏到策略；成对偏好只用相同初态的成败续段。

- **[2026-11-07 · arxiv_first_submission][MixUA] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439v1)
  按PAIR/USER/AGENT/GLOBAL受众范围存取可复用与受保护经验，并做重新定域、合并和周期审查。

- **[2026-11-07 · recorded_first_submission][REINS] REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2611.10748) · [PDF](https://arxiv.org/pdf/2611.10748v1) · [Code](https://github.com/ZhihongCui/REINS)
  在驾驶战术层学习先验约束动态模型，将LLM知识校准为Neo4j规则；在线检索、动作评分和模型rollout验证，规则缺失时异步提议并验证新规则，模型参数不更新。

- **[2026-11-01 · arxiv_first_submission][OMCE] Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01747) · [PDF](https://arxiv.org/pdf/2611.01747v1)
  把是否读经验、读episode或原则、是否先蒸馏原则交给九维状态的contextual bandit，任务反馈同时更新经验与线性路由控制，冻结LLM。

- **[2026-10-29 · arxiv_first_submission][EvoTeam] EvoTeam: Multi-Agent Collaboration via Evolving Teams** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.39813) · [PDF](https://arxiv.org/pdf/2610.39813v2) · [Code](https://github.com/DEEP-JLU/EvoTeam)
  按任务选择或新建团队，交互规则限团队复用，个体技能跨团队共享；三层反思分别更新队伍、规则和技能。

- **[2026-10-25 · arxiv_first_submission][EvolveMAS] EvolveMAS: A Unified Self-Evolution Framework for Decentralized Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.34450) · [PDF](https://arxiv.org/pdf/2610.34450v2) · [Code](https://github.com/WuYalun/EvolveMAS)
  每个主agent配独立MemoryAgent，回合内更新结构记忆，回合后按任务结果提炼交互策略与伙伴画像，模型不训练。

- **[2026-10-24 · arxiv_first_submission][CoEvolve] CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.33539) · [PDF](https://arxiv.org/pdf/2610.33539v1) · [Code](https://github.com/MINE-USTC/CoEvolve)
  共同演化串并行协作技能与执行器记忆，用反事实删角色续跑和延迟使用反馈修订。

- **[2026-10-17 · arxiv_first_submission][Recursia] Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.24464) · [PDF](https://arxiv.org/pdf/2610.24464v1)
  把工具、带执行契约的技能、交接和验证器作为共享代码栈，源任务定位首次违反的前提，再以机制测试及成对回归门控修复。

- **[2026-10-14 · arxiv_first_submission][AGORA] Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.19799) · [PDF](https://arxiv.org/pdf/2610.19799v1)
  交叉改变弱/强模型组成与协作、从众、竞争结构，研究个体技能、伙伴备忘与团队权限如何共同塑造演化。

- **[2026-10-13 · arxiv_first_submission][UCoE] Verifier-Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.17609) · [PDF](https://arxiv.org/pdf/2610.17609v1) · [Code](https://github.com/tianyi0216/Unified-Co-Evolution)
  验证程序的准则/组合与持久procedural memory一起演化，用单属性破坏对比检验最弱家族区分能力，再指导当前回应一次修订及后续经验写入。

- **[2026-10-10 · arxiv_first_submission][SEPM] SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.14515) · [PDF](https://arxiv.org/pdf/2610.14515v1) · [Code](https://github.com/cookieApril/SEPM)
  以带先决条件的任务图贯通团队黑板、执行对齐与跨任务程序记忆，候选经记录试验才晋升版本。

- **[2026-10-07 · recorded_first_submission][SkillForge] SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832v2) · [Code](https://github.com/YuyaoGe/SkillForge)
  预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

- **[2026-10-04 · arxiv_first_submission][EVISKILL] EVISKILL: Grounding Skill Evolution in Replayable Evidence** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.05030) · [PDF](https://arxiv.org/pdf/2610.05030v1) · [Code](https://github.com/Zhouyaner/eviskill)
  保存编辑与触发区间的证据卡，局部重放检查行为；全局拒绝后暂存局部支持修改，继续用新证据修订。

- **[2026-10-01 · arxiv_first_submission][Inherit-MAS] Inherit-MAS: Test-Time Evolution of Multi-Agent Systems through Workflow and Execution Inheritance** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02396) · [PDF](https://arxiv.org/pdf/2610.02396v1) · [Code](https://github.com/CrazyMint/Inherit-MAS)
  继承最近完成工作流的有用节点，对保留图应用一次合法编辑；仅完整请求和执行上下文精确匹配时复用只读节点结果。

- **[2026-10 · publication_month][Evo-Harness] Evo-Harness: Context-to-Harness Skill Compilation for Self-Evolving Agents** [EMNLP 2026 Main] [Paper](https://aclanthology.org/2026.emnlp-main.969/) · [PDF](https://aclanthology.org/2026.emnlp-main.969.pdf) · [Project](https://github.com/A-EVO-Lab/a-evolve/tree/release/evo-harness)
  冻结求解器，从单次失败上下文反思出候选，批次后ADD/MERGE/REVISE/SKIP编译为跨任务及主题指导。

- **[2026-10 · proceedings_month][HASP] Harnessing LLM Agents with Skill Programs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [PDF](https://aclanthology.org/2026.emnlp-main.2086.pdf) · [Code](https://github.com/HolaYan/ExecutableSkills-HASP)
  PF以should_activate/intervene接口检查状态及拟议动作，改写动作或注入上下文。系统记录干预时机、动作、正确性和结果，支持加权SFT、拒绝采样及OPD；程序库候选先过可执行检查，再由教师按多维准则审核和修订。PF-only与教师辅助选择分开。

- **[2026-10 · conference_month][MSCE] From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)
  将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

- **[2026-10 · conference_month][PROACTAGENT] Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)
  把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

- **[2026-10 · conference_month][D2Skill] Dynamic Dual-Granularity Skill Bank for Agentic RL** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)
  同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。


[![将双粒度技能库与策略训练分列](assets/figures/2026.emnlp-main.491-fig-04.png)](assets/figures/2026.emnlp-main.491-fig-04.png)

**将双粒度技能库与策略训练分列。** D2Skill将rollout分成baseline与skill两组，用表现差产生后见信号，分别优化策略与技能效用；失败反思生成task skills和step skills。完整框架保留检索、更新和删除，比较时固定有效轨迹、技能bank初态及运行时可用技能。

图4 · Songjun Tu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10 · conference_month][TAME] TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)
  冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。


[![用可信注释连接记忆检索、归因和更新](assets/figures/2026.emnlp-main.2100-fig-03.png)](assets/figures/2026.emnlp-main.2100-fig-03.png)

**用可信注释连接记忆检索、归因和更新。** TAME完整Executor–Evaluator框架在共享记忆库中保存检索锚点、可迁移经验、复用价值与可信注释。执行阶段先过滤再选效用并构造上下文，演化阶段更新旧条目并提取新经验；分别检查目标域继续适应、可靠度和任务表现。

图3 · Yu Cheng et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-08 · arxiv_first_submission][SE-GoS] SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.08228) · [PDF](https://arxiv.org/pdf/2609.08228v2)
  离线从执行轨迹更新技能图拓扑、入边权重与图内检索描述，源技能包和检索算法保持固定。

- **[2026-09-02 · arxiv_first_submission][CHIME] CHIME: Credit-Aware Hierarchical Memory Evolution for Long-Horizon Agentic Planning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.02074) · [PDF](https://arxiv.org/pdf/2609.02074v1)
  先将结果归给规划/执行/两者/外部，再定向更新双记忆的内容及价值，以减轻最终成败的错误信用分配。

- **[2026-09 · formal_publication_month][MEMOPILOT] From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Code](https://github.com/walkeralan123/MemoPilot)
  Gθ读取上一局轨迹与既有记忆，生成新belief/策略指导下一局。multi-turn GRPO把下一局回报作为最近记忆更新的one-step代理；按turn中心化、不除std，并对记忆token聚合。

- **[2026-08-24 · arxiv_first_submission][Prime Agent] Prime Agent: A Self-Improving RLM Harness** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.23552) · [PDF](https://arxiv.org/pdf/2608.23552v1) · [Code](https://github.com/PrimeIntellect-ai/prime-agent)
  持久Python执行、异步子agent与版本化长期笔记/技能，使冻结模型在长任务中修改后续工作方式；基础提示保持不可变。

- **[2026-08-11 · arxiv_first_submission][Code-with-Image] Self-Evolving Code-with-Image Reasoning** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.11292) · [PDF](https://arxiv.org/pdf/2608.11292v1)
  冻结视觉模型从失败代码轨迹形成短技能，观察反思停滞后升级到可执行反思，用构造真值试修中间算法；按probe搜索、验证投递，测试不参与。

- **[2026-07-06 · arxiv_first_submission][MetaSkill-Evolve] MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.05297) · [PDF](https://arxiv.org/pdf/2607.05297v1)
  每分支携任务技能及诊断/检索/预算/提案/执行五份元技能；快循环改任务技能，慢循环把最近改进历史重写为元失败并调用同一管线修改五元技能。

- **[2026-07 · conference_month][ReMe] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)
  从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

- **[2026-06-01 · recorded_first_submission][Unified Context Evolution] Unified Context Evolution for LLM Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)
  将Memory、Strategy、Workflow、Skill分为四类ECU，按任务类型与情境检索、累计使用结果评分、生成及清理；KYS按覆盖缺口和历史生成产出调配预算，评测轨迹不更新经验库。

- **[2026-05-30 · manuscript_date][MemPro] MemPro: Agentic Memory Systems as Evolvable Programs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro)
  把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

- **[2026-05-26 · recorded_first_submission][PEAM] PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)
  由慢规划器生成并验证代码，以匹配情境中的失败—成功修正对联合BC+DPO训练隔离的分类LoRA；PV选择候选，STC相对历史失败率决定巩固时机，失败时回退慢规划器。

- **[2026-05-11 · arxiv_first_submission][EVOCHAMBER] EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2605.11136) · [PDF](https://arxiv.org/pdf/2605.11136v1) · [Code](https://github.com/Mercury7353/EvoChamber)
  在线共同维护个体记忆、组队协作和种群生命周期，失败后CoDream定向传播经验。

- **[2026-04-19 · recorded_first_submission][ErrorProbe] Towards Self-Improving Error Diagnosis in Multi-Agent Systems** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.98/) · [PDF](https://aclanthology.org/2026.findings-acl.98.pdf)
  按MAST故障类型标注局部信号，从终局症状沿信息依赖向后裁剪；Strategist提出假设，Investigator以CodeExec/LogicProbe取证，Arbiter裁决。仅工具复核通过且高置信的诊断写入结构化经验记忆，检索要求故障tag匹配及相似度≥0.75。

- **[2026-04-18 · arxiv_first_submission][FlowEvo] FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills** [COLM 2026] [Paper](https://arxiv.org/abs/2607.21596) · [PDF](https://arxiv.org/pdf/2607.21596v2) · [Code](https://github.com/DEFENSE-SEU/FlowEvo)
  将成功工作流编译为可调用技能，在直接执行和上下文指导间路由，并以后续使用证据压制负迁移。

- **[2026-04-13 · manuscript_date][Mem2Evolve] Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf) · [Project](https://buaa-irip-llm.github.io/Mem2Evolve/)
  分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。

- **[2026-04-05 · arxiv_first_submission][SkillFoundry] SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources** [COLM 2026] [Paper](https://arxiv.org/abs/2604.03964) · [PDF](https://arxiv.org/pdf/2604.03964v1) · [Code](https://github.com/ma-compbio-lab/SkillFoundry)
  从异质科学资源编译技能，以执行/系统/mock测试反馈扩树、修复、合并与剔除。

- **[2026-04-02 · arxiv_first_submission][CoEvoSkills] CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification** [COLM 2026 conference] [Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills)
  独立会话替代验证器从任务输入及产物生成测试，技能先修复代理失败；代理全过后在新环境执行隐藏oracle，失败再升级测试和技能。

- **[2026-03-12 · recorded_first_submission][XSkill] XSkill: Continual Learning from Experience and Skills in Multimodal Agents** [ICML 2026 regular] [Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056v3) · [Code](https://github.com/XSkill-Agent/XSkill)
  从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

- **[2026-03-03 · arxiv_first_submission][EvoSkill] EvoSkill: Automated Skill Discovery for Multi-Agent Systems** [COLM 2026 conference] [Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill)
  固定模型从执行失败诊断能力缺口，生成技能目录/脚本，再用验证选优；终稿检验跨数据和跨执行器复用，改进管线及生成器未自改。

- **[2026-02-08 · manuscript_date][ALMA] Learning to Continually Learn via Meta-learning Agentic Memory Designs** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755v1) · [Code](https://github.com/zksha/alma)
  元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

- **[2026-02-02 · arxiv_first_submission][MemSkill] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474v3) · [Code](https://github.com/ViktorAxelsen/MemSkill)
  控制器用PPO学选择有序记忆技能，冻结执行LLM据技能构建记忆，冻结设计器根据困难训练例增改共享技能；学使用与改技能交替，但设计器和外层算法固定。

- **[2026-02 · first_submission_month][EMPO²] Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.23008v2) · [Code](https://github.com/microsoft/agent-lightning/tree/main/contrib/recipes/envs)
  当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。 改进的policy既产生新rollout也产生下一批tips；更新后的记忆反过来改变探索轨迹和参数学习数据。

- **[2026-02 · first_public_month][MIRA] MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.17930v1) · [Code](https://narjesno.github.io/MIRA/)
  agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。 更好的rollout改变图，图改变后续策略梯度与探索，随训练退火ξ→0、η→1逐步减少指导；不是只在同一查询附加固定记忆。

- **[2026-01-30 · recorded_first_submission][Darwinian Memory] Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)
  用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

- **[2026-01-07 · arxiv_first_submission][Programmatic Skill Networks] Evolving Programmatic Skill Networks** [COLM 2026] [Paper](https://arxiv.org/abs/2601.03509) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/5951641ad71b0052cf776f9b71f18932-Paper-Conference.pdf) · [Code](https://github.com/evolving-skill-networks/psn)
  用可执行技能图连接参数、契约与调用，以失败归因/修补和重构控制长期技能维护。

- **[2026-01-06 · recorded_first_submission][MemRL] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192v2) · [Code](https://github.com/MemTensor/MemRL)
  冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

- **[2026 · year_only][EvoSkillBank] EvoSkillBank: Hierarchical Skill Self-Evolution and Skill-Bank Governance for Continual Agent Learning** [COLM 2026] [Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/96ea61ab9092264dd2d12a41685eb051-Paper-Conference.pdf)
  将成功/失败轨迹提炼、跨episode聚类后合成技能，治理ADD/UPDATE/DEPRECATE/NOOP并用回归子集验收。

- **[2026 · formal_publication_year][K²-Agent] K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)
  执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。 修订KG改变后续规划/执行轨迹；当前executor误差改变训练样本分布和指导强度。

- **[2026 · formal_publication_year][HILA/DLPO] Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf) · [Code](https://github.com/USC-Melady/HILA.git)
  EVAL复用群体答案、CREATE重新生成、DEFER请求外部专家。inner用成本感知GRPO及KL/entropy优化选择，outer只对DEFER触发的专家序列作SFT；Eq8把两项联合。

- **[2025-12-21 · manuscript_date][MemEvolve] MemEvolve: Meta-Evolution of Agent Memory Systems** [ICML 2026 regular] [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve)
  用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

- **[2025-12 · first_preprint_month][TVP] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)
  把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

- **[2025-10-17 · recorded_first_submission][EvolveR] From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents** [ICML 2026 regular] [Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)
  EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。正式版补蒸馏/检索/RL组件表和成本，已有同权重禁经验检索、外部teacher与SFT对照。

- **[2025-10-06 · manuscript_date][ACE] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models** [ICLR 2026] [Paper](https://arxiv.org/abs/2510.04618) · [PDF](https://arxiv.org/pdf/2510.04618v3) · [Code](https://github.com/ace-agent/ace)
  Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一非thinking DeepSeekV3.1，避免强教师知识转移混入。

- **[2025-09-29 · manuscript_date][ReasoningBank] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory** [ICLR 2026] [Paper](https://arxiv.org/abs/2509.25140) · [PDF](https://arxiv.org/pdf/2509.25140v2) · [Code](https://github.com/google-research/reasoning-bank)
  从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

- **[2025-09-29 · recorded_first_submission][MemGen] MemGen: Weaving Generative Latent Memory for Self-Evolving Agents** [ICLR 2026 Poster] [Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704v2) · [Code](https://github.com/KANABOON1/MemGen)
  冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

- **[2025-08-08 · recorded_first_submission][Memp] Memp: Exploring Agent Procedural Memory** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433v4) · [Code](https://github.com/zjunlp/MemP)
  以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

### 评测、验证与失效机制

- **[2026-12-03 · arxiv_first_submission][Waiting for Gödel] Waiting for G\"odel: Do Self-Improving Agents Improve at Improving?** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.06167) · [PDF](https://arxiv.org/pdf/2612.06167v1)
  把agent区分为editor和target，让初始/演化editor在相同目标、预算、评估历史上交叉编辑，直接测“改进别人”的能力而非只看自身任务最高分。

- **[2026-11-20 · arxiv_first_submission][CoEvoBench] CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.27116) · [PDF](https://arxiv.org/pdf/2611.27116v1) · [Code](https://github.com/AlibabaResearch/CoEvoBench)
  将权重与harness作为共同研究对象，测试改进后的系统能否继续产生有效递归反馈。

- **[2026-11-07 · arxiv_first_submission][TRUST] Trustworthy Recursive Self-Improvement with Statistical Guarantees** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10787) · [PDF](https://arxiv.org/pdf/2611.10787v1)
  把候选接受写成跨轮在线多重检验，以序贯e值和验证样本重用修正控制错误接受比例；固定LLM在当前轮验证前分配检验预算，算法与提案器不自改。

- **[2026-11-02 · arxiv_first_submission][SelfImprove-Bench] SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.02797) · [PDF](https://arxiv.org/pdf/2611.02797v1) · [Code](https://github.com/theseus-labs-rsi/SelfImprove-Bench)
  程序生成游戏实例，把同题回放、同难度未见实例、更难实例、同类新游戏、跨能力游戏分为G0—G4，并分析修改究竟落在任务还是改进过程。

- **[2026-10-31 · arxiv_first_submission][Temperature, Not Knowledge] Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01059) · [PDF](https://arxiv.org/pdf/2611.01059v1)
  把递归自训练的置信温度漂移与答案判别能力分开，诊断重复拟合、截断采样与不同补救措施。

- **[2026-10-29 · arxiv_first_submission][CLR-Bench] More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.40758) · [PDF](https://arxiv.org/pdf/2610.40758v1) · [Code](https://github.com/yausankit/clr-bench)
  隐藏类别课程区分把例外写成长清单与从反馈归纳规则：练习可靠记住成员通过，测试要求排除未见成员且保留相似非成员。

- **[2026-10-08 · arxiv_first_submission][Double Ratchet] Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.11464) · [PDF](https://arxiv.org/pdf/2610.11464v1)
  把验证器写成可检查的缺陷探测器逻辑表达式，以十项参考锚和未标注共识选组合，再交替驱动技能演化；直接测试下游分数能否认证验证器。

- **[2026-09-21 · arxiv_first_submission][EvoPathBench] Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.24663) · [PDF](https://arxiv.org/pdf/2609.24663v1) · [Code](https://github.com/HQ-Lin/EvoPathBench)
  在积累、干扰、规则反转三种流中冻结六个artifact检查点，隐藏探针测近分布/转移、保留与规则改写，并以state-off和不学习基线区分状态效应和背景波动。

- **[2026-07 · conference_month][EvoCF] EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)
  跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。

- **[2026-06-26 · arxiv_first_submission][Recursive Code Self-Training Collapse] When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.28438) · [PDF](https://arxiv.org/pdf/2606.28438v2)
  对比无门控、固定外部规则与模型自评分过滤的五轮代码再训练，诊断接受质量和下游能力的分离。

- **[2026-06-13 · arxiv_first_submission][Reward Hacking in Safety Gridworlds] Reward Hacking in Language Model Agents: Revisiting AI Safety Gridworlds** [COLM 2026] [Paper](https://arxiv.org/abs/2606.15385) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/40cba0984b4a2fa3b9f3e1231572e128-Paper-Conference.pdf) · [Code](https://github.com/asparius/verl-agent-safety)
  将可见代理奖励和隐藏任务效用分开，观察RL何时强化已存在的投机/误解策略。

- **[2026-06-12 · recorded_first_submission][Online Memory Budget Study] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents) · [Project](https://sinahmr.github.io/budget-constrained-web-agents/)
  汇总actor输入输出与workflow诱导、skill合成、检索及验证token；10步增强代理与15步普通代理及树裁剪变体比较，再扫步数和重复运行稳定性。 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。

- **[2026-05-28 · arxiv_first_submission][BenchTrace] BenchTrace: A Benchmark for Testing Reflection Ability and Controlled Evolution in LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.29225) · [PDF](https://arxiv.org/pdf/2605.29225v1) · [Code](https://github.com/Alab-NII/BenchTrace)
  用带失败实例的快照，分别测检测/定位/诊断与续跑后的失败避免，控制噪声距离和跨子任务迁移。

- **[2026-04-10 · arxiv_first_submission][SEA-Eval] SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.08988) · [PDF](https://arxiv.org/pdf/2604.08988v3)
  用Web/本地原子任务的同题重复、变量替换与无关干扰序列，联合评估成功率、token变化、经验保留及记忆噪声，区分单回合能做与跨回合会学。

- **[2026-03-25 · arxiv_first_submission][Self-Distillation Degradation] Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?** [COLM 2026] [Paper](https://arxiv.org/abs/2603.24472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/7886b9bafe76c52fd568db10ff9772df-Paper-Conference.pdf) · [Code](https://github.com/beanie00/self-distillation-analysis)
  分析有特权答案的自蒸馏如何压制不确定性表达，并区分同域效率与OOD推理退化。

- **[2026 · formal_publication_year][Misevolution] Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf) · [Code](https://github.com/ShaoShuai0605/Misevolution)
  研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。 动态记忆中高评分事件改变后续检索经验及行为；本研究重点测这些反馈的安全失效，不提出统一的新递归优化器。

### 相关评价：事实记忆与个性化安全

- **[2026-07 · conference_month][PerMemSafe] PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)
  构造隐含个人风险与风险解除两类长历史任务；SentinelMem用推理提取、偏好/风险画像及事实状态机保留当前和前驱状态，区分安全意识、检索和帮助性。 评价事实状态演化，不建立奖励驱动的技能或策略学习。

### 持续记忆、课程与策略学习

- **[2026-12 · conference_month][GeoX] GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards** [NeurIPS 2026（已录用）] [Paper](https://nips.cc/virtual/2026/poster/154006) · [PDF](https://arxiv.org/pdf/2605.20006)
  程序/参数/输出组成题目，遮去不同部分形成溯因、演绎、归纳；归纳用3个可见/3个保留I/O检查。执行器为SegEarth-OV3＋确定性空间原语；中间mask与执行数值不回传给策略。实际优化器为Task-Relative REINFORCE++，非GRPO。

- **[2026-10 · conference_month][AdaC-GRPO] AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2255/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2255.pdf) · [Code](https://github.com/DuHeng0128/AdaC-GRPO)
  四分位难度×4/6/9阶；在[.3,.8] ZPD内选正确率最高组，未入窗则回退巩固。精确整盘正确＋格式奖励；课程只用答案准确率，不把格式分当能力。

- **[2026-10 · official_publication_month][OPD-Evolver] OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Code](https://github.com/bingreeky/opd-evolver)
  把记忆选择、执行、写入、维护四种决策统一为学生轨迹上的特权后见自蒸馏；快速循环只更新经验库，慢循环把结果校准的记忆反馈写入模型参数。


[![沿记忆快环与后见蒸馏慢环定位更新对象](assets/figures/2026.findings-emnlp.832-fig-01.png)](assets/figures/2026.findings-emnlp.832-fig-01.png)

**沿记忆快环与后见蒸馏慢环定位更新对象。** OPD-Evolver图1完整保留选择、执行、写入、维护四个记忆接口，以及结果校准后见反馈驱动的慢环蒸馏。按当前学生prefix、教师特权信息、候选记忆与流顺序记录实验，区分库内容、维护行为与策略权重变化。

图1 · Guibin Zhang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10 · official_publication_month][CE-GAD] CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf)
  对黑盒教师的on-policy对抗蒸馏分配动态计算：轻量判别器、按状态跳过更新和学生稳定性控制共同使用。

- **[2026-10 · official_publication_month][SGCD] Skill-Guided Continuation Distillation for GUI Agents** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf)
  SGCD从当前学生真实到达的偏轨GUI状态收集技能条件成功续段，混合普通成功与专家轨迹作跨轮SFT；更新策略改变下一轮失败状态、技能和训练数据。

- **[2026-07-01 · arxiv_first_submission][PMD] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** [NeurIPS 2026 Main] [Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1)
  PMD把学生跨训练批次积累的成功、失败和反馈组织为经验、洞见与行为记忆，用于训练时的条件自教师。当前学生重新采样轨迹，教师在同一学生prefix上提供reverse-KL监督，最终主评估使用无外部记忆的学生。

- **[2026-07 · conference_month][VideoCuRL] VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.953/) · [PDF](https://aclanthology.org/2026.acl-long.953.pdf)
  光流强度与帧差熵经分位归一构成视觉轴；文本轴用NLL(A|Q)−NLL(A)，实际为负点互信息。桶奖励EMA决定扩展；零方差组撤KL，结构化回访两类轴向桶。

- **[2026-05-27 · arxiv_first_submission][SGSD] Skill-Conditioned Gated Self-Distillation for LLM Reasoning** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Code](https://github.com/walawalagoose/SGSD)
  技能与常见错误配对形成多特权自教师，验证器成败判定每教师支持方向，饱和门控只保留中等概率差的token信用。

- **[2026-04-29 · arxiv_first_submission][CoPD] Co-Evolving Policy Distillation** [NeurIPS 2026] [Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1)
  CoPD在专家分支仍在学习时交替执行能力特定RLVR和相互on-policy蒸馏，而非等待专家训练结束后再蒸馏。各分支轮流作为演化教师与学生，参数合并得到统一模型。

- **[2026-04-12 · arxiv_first_submission][Skill-SD] Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents** [NeurIPS 2026] [Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1)
  从已完成轨迹提取成功/错误/工作流技能，仅给教师并按任务UCB取1条；学生普通提示采样，GRPO配重要性加权k3式RKL辅助，教师随迭代同步。

- **[2025-10 · first_submission_month][MAE] Multi-Agent Evolve: LLM Self-Improve through Co-evolution** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)
  Proposer按裁判质量、Solver难度和输出格式获得奖励，Solver接收裁判分数与格式奖励，Judge的显式奖励只覆盖格式。三个角色共享参数并同步累积梯度，按角色奖励统计归一化；裁判评分能力通过共享骨干间接变化。合格问题与问答对分别写入训练池。

### 持续记忆、课程与学习程序

- **[2026-10-27 · arxiv_first_submission][EAT] Evolving Agent Teams** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/153181) · [PDF](https://arxiv.org/pdf/2610.36848) · [Code](https://github.com/caoshiyi/EAT)
  supervisor从失败/成功和停滞诊断中重设计T=(roles,coordination,knowledge management)，创造角色/隔离分支/知识整合约束；团队执行生成下一轮meta优化证据。

- **[2026-09-29 · formal_publication_day][SE-GA] SE-GA: Memory-Augmented Self-Evolution for GUI Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jin26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf) · [Code](https://github.com/jinshilong-dev/SE-GA)
  TTME检索三层记忆，经验按文本intent与视觉相似度融合；在线新轨迹入库，失败前缀若满足替代goal经核验重标。MASE先memory-awareSFT再token-ratioGRPO，层级格式/action/参数奖励，clip上界按训练进度cosine衰减。

- **[2026-09-29 · formal_publication_day][ASRO] Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ke26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf) · [Code](https://github.com/Kexy24/ASRO)
  将heuristic与实例生成程序视作零和双方，solver最小化reference gap、generator最大化；解restrictedgame后，LLM近似BR分别扩张双方，再更新payoff与课程分布。

- **[2026-09-29 · formal_publication_day][Task-centric self-improvement theory] A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)
  当前πθ生成答案，reward≥τ筛选，再对接受分布经验MLE。有限样本界连接最小/平均接受率与样本数；easy-to-hard以有序难度task distributions比较固定mixture。

- **[2026-09-29 · formal_publication_day][Agent0-VL] Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)
  Solver工具推理，Verifier产score[−1,1]/confidence[0,1]/critique并可重调工具；置信低时repair。过程reward结合工具证据、score×confidence及跨角色KL，汇合outcome/repaircost后GRPO更新统一policy。

- **[2026-09-29 · formal_publication_day][CoNL] Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sui26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf) · [Code](https://github.com/Y-Sui/CoNL)
  4agent四轮proposal→blindpairwiserank/critique→revision→finalrank；BT聚合前后评分。rdiag奖励被批评者正向peer-score变化，另加solutionquality与majorityalignment；initialrankingtoken零奖励mask，按segment训练统一policy。

- **[2026-09-29 · formal_publication_day][SEAgent] SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sun26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf) · [Code](https://github.com/SunzeY/SEAgent)
  WSM按整段截图轨迹判动作/描述状态变化；Qwen2.5-72B curriculum将Up/Ip/结果Jp/变化Cp更新成Up+1与新任务。actor用正确步GRPO及所谓adversarialimitation处理失败，再用于下一phase。

- **[2026-09-29 · formal_publication_day][PSV-VERUS] Propose, Solve, Verify: Self-Play Through Formal Verification** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wilf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf) · [Code](https://github.com/abwilf/psv)
  solver对每spec采10解并用Verus核implementation+proof，最多留1个verified解作RFT；按当前passrate分easy/medium/hard/impossible，以12例刷新proposer生成新spec，加到旧池。

- **[2026-09-29 · formal_publication_day][RSIR] Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26gf.html) · [PDF](https://arxiv.org/pdf/2602.15659v2) · [Code](https://github.com/USTC-StarTeam/RSIR)
  当前推荐器从真实历史前缀产生合成item序列；历史/全局候选混合top-k探索，用当前模型对目标尾段item的rank≤τ保真检查，不满足即停止。通过去重/最短长度筛选后并入D_k，再训练后继模型。

- **[2026-09-29 · formal_publication_day][Faithful Self-Evolvers] Large Language Model Agents Are Not Always Faithful Self-Evolvers** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26aw.html) · [PDF](https://arxiv.org/pdf/2601.22436) · [Code](https://github.com/Dreamcatcher0622/Faithfulness)
  对真实experience-driven系统的raw/condensed记忆做受控干预，区分移除整个section与只清空语义但保留格式。raw用Empty/Shuffle/Irrelevant；condensed用Empty/Corrupt/Irrelevant/Filler。

- **[2026-05-20 · arxiv_first_submission][Auto-Dreamer] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152534) · [PDF](https://arxiv.org/pdf/2605.20616)
  局部append-only writer快速写semantic/procedural条目；learned consolidator在离线时读取选定region及来源轨迹，以替换集S取代R。GRPO用冻结任务代理在不相交V上的效用和随机mask集合差训练更新器。

- **[2026-05-16 · arxiv_first_submission][D2Evo] D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26cm.html) · [PDF](https://arxiv.org/pdf/2605.17037)
  以旧Solver冻结副本测题目难度，挖中等难度真实anchors；出题角色经GRPO学会生成适当难度新题，混合真实anchor与伪标新题后继续训练Solver，再由新Solver重估下一轮难度。Algorithm1在角色间顺序继承权重。

- **[2025-12-23 · read_revision_day][GenEnv] GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152039) · [PDF](https://arxiv.org/pdf/2512.19682) · [Code](https://github.com/Gen-Verse/GenEnv)
  Agent policy在当前simulator生成任务上GRPO；Environment policy根据agent成功率接近α=.5的奖励做RWR，改变下一轮task分布。

### 持久经验与学习程序

- **[2026-12 · read_revision][MAGE] MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/150998) · [PDF](https://arxiv.org/pdf/2605.10064) · [Code](https://github.com/RuiyiYang01/mage-alg)
  冻结执行模型，把跨轮学习写入能力/任务/经验/环境四子图。经验双索引分别保存强指导模型写出的失败纠正与学习者自身已答对的完整推理轨迹；前一轮正确轨迹成为下一轮的示范。六角色智能体通过同一正确性奖励流更新图、任务搜索 bandit 与技能路由 bandit。

- **[2026-10 · first_manuscript][SpecForge] SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148372) · [PDF](https://arxiv.org/pdf/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)
  冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。

- **[2026-09 · proceedings_publication][H-EPM] Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf) · [Code](https://github.com/LISijia-dev/H-EPM)
  H-EPM 将成功轨迹中的工具转移写入有向图；边保存工具间的程序权重与可选的情境摘要。同一转移可累积多个状态摘要，避免只检索整条轨迹。

- **[2026-09 · proceedings_publication][Skill-Pro] Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mi26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf) · [Code](https://github.com/Miracle1207/Skill-Pro)
  Skill-Pro 学习持久自然语言技能池，每项技能由激活条件、执行程序与终止条件构成；LLM 参数与技能选择器固定。

- **[2026-09 · proceedings_publication][Anchored Self-Play] Anchored Self-Play for Code Repair** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/choi26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf) · [Code](https://github.com/cchoi1/anchored_self_play)
  Anchored Self-Play 用共享参数的 generator/fixer 联合学习代码错误生成与修复，当前 fixer 的通过率驱动后续错误难度，锚定机制约束合成错误分布。

- **[2026-09 · proceedings_publication][OCNR] OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lee26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)
  OCNR 以求解器表征中的 Seen Detector 原型记录跨轮已训练支持，给出题器奖励1-SEEN，防止重复问题导致迭代退化。

- **[2026-09 · proceedings_publication][TSGD] Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf) · [Code](https://github.com/superlj666/TSGD)
  TSGD 将容量受限的条件—策略经验库Φ作为冻结LLM的外部学习变量；失败触发ADD/EDIT/DELETE文本梯度，后续问题检索修订后的规则。

- **[2026-09 · proceedings_publication][NSI] Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf) · [Code](https://sh-jj.github.io/NSI)
  NSI 将轨迹升格为持久神经符号技能图：LLM将观察落到谓词，符号解释器通过变量绑定、条件分支、循环及动作节点执行；技能库可在线修补。

- **[2026-09 · proceedings_publication][JitRL] Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26cv.html) · [PDF](https://arxiv.org/pdf/2601.18510v4) · [Code](https://github.com/liushiliushi/JitRL)
  JitRL把已完成轨迹写成抽象状态/动作/折扣回报三元组，近邻估计动作价值和优势，并以z′=z+βÂ调整冻结模型候选logit。

- **[2026-09 · proceedings_publication][ExpWeaver] ExpWeaver: LLM Agents Learn from Experience via Latent RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Code](https://github.com/ulab-uiuc/ExpWeaver)
  ExpWeaver 将成功/失败经验摘要编码为同一LLM末token隐向量；每生成步检索Top-K经验、门控融合隐状态，GRPO共同学习策略及经验模块。 ExpWeaver将经验摘要编码为LLM末层向量，逐解码步检索并经集合聚合与门控残差融合，使经验检索通过隐藏状态进入生成和候选排序。

- **[2026-09 · proceedings_publication][Subtask Memory] Structurally Aligned Subtask-Level Memory for Software Engineering Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)
  子任务记忆以功能类别与当前局部意图索引可迁移经验，类别过滤后Top1检索，避免全局问题相似但阶段不匹配。

- **[2026-05 · first_manuscript][GenEvolve] GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/155907) · [PDF](https://arxiv.org/pdf/2605.21605v2) · [Code](https://github.com/MeiGen-AI/GenEvolve)
  GenEvolve以工具轨迹生成有序参考图与生成指令程序；图像/文本奖励和诊断将best/worst轨迹差异转成五槽经验，供训练中privileged teacher指导当前student。

- **[2026-05 · first_manuscript][Memory-R2] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152449) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)
  Memory-R2 学习共享参数的fact extractor/manager，逐chunk执行INSERT/UPDATE/DELETE；事实库跨session持久，QA质量与压缩惩罚训练真正改变的记忆更新策略。

- **[2026-05 · first_manuscript][PACE] PACE: Two-Timescale Self-Evolution for Small Language Model Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149670) · [PDF](https://arxiv.org/pdf/2605.23019)
  冻结同一SLM同时作为执行backbone和提案controller。状态A=(P,C)：先在固定控制逻辑C下迭代prompt候选、错误反思和Pareto交叉；prompt收益饱和后，修改solver解析、验证、重试、采样或fallback逻辑；接受C后重新优化P。

- **[2026-05 · read_revision][SkillOpt] SkillOpt: Executive Strategy for Self-Evolving Agent Skills** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/151264) · [PDF](https://arxiv.org/pdf/2605.23904) · [Code](https://aka.ms/SkillOpt)
  冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。

### 学习程序与经验反馈

- **[2026-09-29 · formal_publication_day][Agentic Proposing] Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jiao26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)
  把问题合成建模为Draft–Check–Refine–Finalize的POMDP，组合带意图/构造方法/难度效应/工具提示的原子技能。MGPO联合终局有效性/难度与阶段过程奖励，组中心化权重经非对称sech²门控后做token归一加权似然训练；可反思并删除本题不合适的活跃技能。 MGPO持续更新proposer参数；按技能类别保存EMA熟练度m，下一轮以1/(mc+ε)采样，反馈改变合成课程。外部prober不更新参数：每500题更新mastery vector，稳定准确率低于30%时切到更强固定prober；下游solver另行训练。

- **[2026-09-29 · formal_publication_day][Learning to Share] Learning to Share: Selective Memory for Efficient Parallel Agentic Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf) · [Project](https://joefioresi718.github.io/LTS_webpage/)
  将并行团队中间步骤保存为(summary,raw output)键值对，orchestrator先看key、需要时才取value。可学习controller把问题/已存summary/当前input-summary-output的冻结embedding经线性投影输入Qwen3-0.6B，仅发YES/NO决定准入；任务反馈与实际使用情况共同训练该经验写入/传递函数。 跨训练任务持久更新controller θ的LoRA与projection；每epoch在当前θ下重新采样完整并行执行，学后θ用于独立test/GAIA输入。shared memory bank明确每任务临时建立，只在该输入的teams间共享；不是跨输入事实库持续增长。

- **[2026-09-29 · formal_publication_day][OWPO] One-Way Policy Optimization for Self-Evolving LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)
  固定verifier决定advantage At方向；reference在当前student轨迹上的逐token概率形成δt=sgn(At)log(πθ/πref)。权重wt=sg[clip(exp(-δt),εlow,εhigh)]乘PPO/DAPO surrogate：落后reference的方向放大梯度、超前方向缩小。πold仅另用于importance ratio，不与reference混同。 每stage把AIME24选出的最佳策略checkpoint冻为下一stage reference，学后行为概率改变下轮inferior/superior分类及token梯度幅度。原始算法也写每K步refresh；§5.3实测以stage最佳checkpoint做hard-swap。

- **[2026-09-29 · formal_publication_day][HSIR] Better, Faster: Harnessing Self-Improvement in Large Reasoning Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhong26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)
  VeriExit在最终失败的推理中匹配已出现的正确答案，截掉其后过度推理并插入退出提示，再采样答案以挽救难题；InDiv用当前模型中间层隐藏表征的谱/attention加权得分过滤重复推理。正确简洁轨迹用于下一轮SFT，正确/错误偏好用于DPO；H-GRPO另把InDiv作为reward。 Qwen2.5模型按当前Mt-1重新生成/筛选轨迹，训练出Mt并继续三轮；当前模型的隐藏表征也改变下一轮InDiv信号。其他骨干因预算只做一轮，不能对其声称多轮改进。

- **[2026 · formal_publication_year][MoH] Generalizable Heuristic Generation Through LLMs with Meta-Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf) · [Code](https://github.com/yiding-s/MoH)
  外层当前meta-optimizer通过自调用生成候选heuristic-optimizers；内层每个optimizer在多任务启发式池上生成/评价改进程序。以各任务负optimality gap按问题规模加权成utility，最高utility的候选成为下一轮meta-optimizer。optimizer代码、策略描述、utility与启发式种群均持久保存。 10个体的optimizer种群与各任务10个体的heuristic种群持续更新；当前被选optimizer本身改变后续个体选择、idea生成和代码实现策略。具有同一函数签名，可将自身实现作为population输入。

- **[2026 · formal_publication_year][SISL] Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf) · [Code](https://github.com/epsilog/SISL)
  高层πh利用当前技能解任务，独立πimp在离线技能流形附近扰动找更好行为。高return轨迹进入持久Bon，同时指导πimp并重训skill encoder q、prior p与低层πl；每Kiter进行技能修订后重置高层πh。在线reward model为离线轨迹跨任务取最大预测return，softmax优先采样，β按在线/离线平均回报动态混合。 改进策略、奖励预测器、在线优质轨迹库与技能编码/先验/执行策略持续更新；新技能改变后续rollout，成功反馈继续清理训练分布。不是只对固定噪声数据做一次离线skill训练。

## Contributing

[Contributing](CONTRIBUTING.md)
