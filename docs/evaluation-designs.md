[返回论文目录](../README.md)

# 研究问题与评价设计

[专题主页](../README.md) · [递归机制](mechanism-comparison.md) · [评价可靠性](verification-comparison.md)

以下对应论文中实际报告的比较与尚未建立的结论。评价设计本身不是独立复现结果。

| 研究问题 | 已报告的评价设计 | 证据边界 |
| --- | --- | --- |
| 改进器本身是否变强？ | [SelfSearch](https://arxiv.org/abs/2609.37968)与[Search-RSI](https://arxiv.org/abs/2611.27780)含冻结初始改进器对照 | Search-RSI外部固定教师与自身接近，冻结初始模型的差距不能单独证明无界递归 |
| 世界增长还是额外训练信号？ | Search-RSI分别匹配算力、SFT数据、采样预算及最终调用上限 | 多种对照有助排除额外信号解释，但主要运行仍基于同一个来源图 |
| 一次自举是否延续多代？ | [FinEvo](https://arxiv.org/abs/2611.28239)测一次生成—学习周期，区分同源开发与外部297题 | 后代重新生成数据并继续多周期学习尚未验证；外部迁移不等多代持续性 |
| 纠正代码是否被策略内化？ | [RoboEvo²](https://arxiv.org/abs/2611.34675)比较固定harness、固定策略及双向演化，分别报告独立/混合执行 | 独立策略收益支持学习变化；额外PPO与混合救援不应计入同一独立策略结果 |
| 谁获得团队决策权？ | [AGORA](https://arxiv.org/abs/2610.19799)交叉团队构成、演化机制及社会结构，追踪主席、活跃角色和调用 | 每条件仅一次演化；三次最终执行SD不能估计团队演化的方差，服务负载也是混杂因素 |
| 经验复用范围如何影响效用？ | [EvoTeam](https://arxiv.org/abs/2610.39813)去除团队规则/组织；[MixUA](https://arxiv.org/abs/2611.10439)删除受众scope并测留出与泄漏 | 团队分域和用户/agent受众分域不同；各自消融不能合并为统一经验共享效果 |
| 失败记忆是否提供信息？ | [MetaShare](https://arxiv.org/abs/2610.21887)含等长打乱失败、去审计、同k无池比较 | 等长对照支持失败内容有用；容量100且溢出先删最负记录，长期失败保留仍有限 |
| 净收益会否掩盖旧能力损失？ | [Recursia](https://arxiv.org/abs/2610.24464)包含逐任务成对回归与selection gate对照 | 可执行契约不等形式安全保证；物理实验仅三目标各10试，模拟两种报告不得混并 |
| 更少代数是否更省成本？ | MetaShare分别计代数和总token；[Harness²](https://arxiv.org/abs/2610.14224)报告提交前token及执行步数 | MetaShare部分域总token更高；并行提案宽度不等递归深度，执行步数不等全流程费用 |
| 搜索收益能否公平归因？ | [DGM](https://arxiv.org/abs/2505.22954)固定改进agent/去档案对照；[Meta-Harness](https://arxiv.org/abs/2603.28052)固定候选评价次数 | 相同轮次或评价次数不等总费用；DGM约2.2万对基线约1万美元，Meta-Harness Terminal没有独立任务留出 |
| 多候选并集能否部署？ | [HELIX](https://arxiv.org/abs/2608.13951)分别报单候选、成功slot、事后oracle并集及选中成员重复评价 | 79/100并集不是单一可部署harness；多尝试覆盖与单次准确率不能混比，未训练模型不能声称完成共演化 |
| 元层收益应在哪一层统计？ | [GroundedRSI](https://arxiv.org/abs/2611.39595)补充三run/方法的置换检验，分开任务bootstrap和运行方差 | pooled episode差异不能替代独立run证据；旧H0记录复用加强了汇总偏差，安全检查不通过也不能宣称L5 |
| 元组件能否跨域独立迁移？ | [Hyperagents](https://arxiv.org/abs/2603.19461)转移后重置task/meta两组件，冻结meta再生成50后代，五次运行 | 源元agent按谱系增长选中，最大后代提升非平均单题成功；有限域转移不等无限自加速 |
| 验证集是否参与自适应选择？ | [Self-Harness](https://arxiv.org/abs/2606.09498)以held-in/held-out均不退且一方提升决定接纳 | 反复传入得分也形成反馈，未见独立第三终评；“留出”名称不足以保证终评隔离 |
| 代理区间是否等于全真阳性？ | [CISE](https://arxiv.org/abs/2610.02975)v2给事后实验/DFT表，区间组件消融对比TP/FP | GB1有18FP，材料有7/6/4FP；固定独立校准定理不自动覆盖自适应复用历史 |
| 多数共识能否支持长期课程？ | [R-Zero](https://arxiv.org/abs/2508.05004)跟踪多轮与小模型，分别删挑战器/重复惩罚/过滤 | 多数伪标签非真值，多轮坍缩仍在；摘要与正文表格结果分口径保留 |
| 行动随机性是否等于发现稳定性？ | [Self-Upgrading](https://arxiv.org/abs/2611.31117)固定留出任务×48配对种子，任务bootstrap/置换 | 一次保留的编辑反复执行可估执行差异，不能估48次独立发现编辑的分布 |
| 自主候选被拒后还应如何解释分数？ | [HarnessMinusMinus](https://arxiv.org/abs/2610.32813)受保护验证拒绝工业候选后，重新测试相同种子 | 差异区间含0；人工八轮序列不可冒充自主优化收益。应保留拒绝事实和离线费用 |
| 相同目标上编辑者是否更会改进？ | [Waiting for Gödel](https://arxiv.org/abs/2612.06167)初始/演化editor在三档相同target各三次编辑；另五运行复核Hyperagents提示 | 编辑重复不等独立演化run；多数优势未稳定区分0，提示/日志可见性也是机制归因条件 |
| 下游得分能否认证自演化验证器？ | [Double Ratchet](https://arxiv.org/abs/2610.11464)移除锚守卫后几乎全放行，再测验证一致性和技能分数 | 全放行验证器的技能仍提高；锁定集用于技能回滚，报告修复/知情外审还含事后调整 |
| 统计保证究竟限制哪种错误？ | [TRUST](https://arxiv.org/abs/2611.10787)有条件控制FERε，另测包含平局的经验FER0和回撤 | 容忍损失ε、重复验证偏差β和期望比例保证分开；不是每轮不退、也不是所有设置无条件覆盖 |
| 名义留出是否被拿来训练？ | [SIA](https://arxiv.org/abs/2605.27276)正文将LawBench test split的脚本成绩用于RL奖励 | 该分数是优化反馈，无独立第三集合；harness最佳再加权重训练也非同预算双旋钮消融 |
| 自改能否付回前期费用？ | [Exo](https://arxiv.org/abs/2611.00463)分列AppWorld全学习/反思账与留出执行费，并报告quest负例 | App总账省费不能外借为SRE或所有任务净省费；复用不足时专门化更贵 |
| 相同元更新次数是否匹配计算？ | [MetaSkill-Evolve](https://arxiv.org/abs/2607.05297)H扫固定三元更新、快迭代为6/12/24 | 元更新、候选宽度、任务次数和token账应分别读；单层同时去宽度/共享不能独立归因元技能 |
| 评价目标改变后，历史分数还可比吗？ | [RQGM v3](https://arxiv.org/abs/2606.26294v3)切epoch清旧效用统计并重评；锚/无锚角色分开 | epoch内保证不外推全程；同一产物保留不等旧posterior可沿用 |
| 零数据是否仍依赖外部答案？ | [MORE v2](https://arxiv.org/abs/2610.33684v2)分两阶段；[ACE v2](https://arxiv.org/abs/2605.16299v2)保留原题期望输出测试 | 无新增策划数据、无GT程序和无标签是不同条件；无崩溃不等语义正确 |
| 收益来自记忆内容还是路由？ | [SIM v2](https://arxiv.org/abs/2611.18856v2)同harness换记忆；[OMCE v1](https://arxiv.org/abs/2611.01747v1)同记忆换控制器 | 十次独立源运行不与五rollout混计；当前动作奖励不等长期因果价值 |
| 平均提升是否掩盖过程退化？ | [EvoPathBench v1](https://arxiv.org/abs/2609.24663v1)冻结六检查点和尾部损失；[SEAGym v1](https://arxiv.org/abs/2606.17546v1)逐题回放 | 最终均值、最差中途状态、规则反转和选择损失并列；固定checkpoint多seed非多次搜索 |
| 首次、重测与迁移能否互换？ | [AgentCL v3](https://arxiv.org/abs/2606.02461v3)PG/SG/GG；[OMCE v1](https://arxiv.org/abs/2611.01747v1)OSR/CSR | 同题写入、之前任务重试和独立留出的访问权限不同，不能合成一个持续改进分数 |
| 更强技能作者是否总更可迁移？ | [Code-with-Image v1](https://arxiv.org/abs/2608.11292v1)27B/Luna技能转9B；EvoSkill终稿跨执行器测试 | 更强模型非单调更佳；兼容性、验证选择和独立搜索重复数限制归因 |
| 过滤通过和真实能力是否脱钩？ | [代码递归训练v2](https://arxiv.org/abs/2606.28438v2)编译有效率与五轮能力分开；[Temperature v1](https://arxiv.org/abs/2611.01059v1)温度/排序拆分 | 可编译、低ECE、自判高分均不等新增知识；生成预算与训练重复数分开 |
| 自生成是否依赖正确答案？ | [VCE终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html)反思模板含correct_answer；固定base换提示测提示能力 | 有标签提示—解题联合训练，不冒充零标签；16推理生成不是16训练seed |
| 共同更新的两个旋钮如何归因？ | [ScienceBuddy v1](https://arxiv.org/abs/2609.17523v1)三cycle与两独立固定案例；[COEVO v1](https://arxiv.org/abs/2609.33398v1)共享推理提示 | 单旋钮案例不是同全费消融；候选提示用最新训练批，非独立最终验收 |
| 治理决策正确是否保证未来无害？ | [EvoSkillBank终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html)回归阻46/54坏更新；[SEPM v1](https://arxiv.org/abs/2610.14515v1)最低一trial | 人机同意非安全接受率，容忍退化与长期饱和保留；局部证据不能认证未见分布 |
| 错误定位、错误避免与成功能否互代？ | [BenchTrace v1](https://arxiv.org/abs/2605.29225v1)oracle子题/端到端漏斗/FAR；[S3Gym v1](https://arxiv.org/abs/2608.31100v1)局部自判与下一评价 | 快照续跑是受控诊断，FAR非完整成功；AUC+忽略负面积，自判一致受零奖励影响 |
| 回放与压缩是否必然保旧能力并省钱？ | [多任务自改harness v3](https://arxiv.org/abs/2609.38372v3)GAIA缺类别锚、缓存与费用逐run | 未覆盖类别仍退化；同token可三倍费用，测试费用也入研究成本 |
| 改写优化器与更强固定agent如何区分？ | [EvoX](https://arxiv.org/abs/2602.23413)策略代码与100总调用；[ReASearch](https://arxiv.org/abs/2608.06714)持久记忆工具agent | 冻结元生成/触发器仍有递归边界；条件化非逐题有益，固定harness可能已足够 |
| 算法搜索的最终seed是否已参与选优？ | [RLDISCOVER](https://arxiv.org/abs/2610.09218v1)L2选冠军/报告同seed；[EvoOR](https://arxiv.org/abs/2604.17708v2)轮数test折中 | 搜索重复与训练重复分开；外层另封存评价，跨任务SD不是run方差 |
| 首次强提升能否延续为递归增益？ | [CoEvoBench](https://arxiv.org/abs/2611.27116v1)三开发run、首步占优与权重/harness分解 | 违规重置规则单列，教师额度不等研究总账；耦合效应非简单相加 |
| 去人工题是否等于不需外部真值？ | [Agent0](https://arxiv.org/abs/2511.16043)多数伪标签；[Dr.Zero](https://arxiv.org/abs/2601.07055)外部Wiki；[SkillRL](https://arxiv.org/abs/2602.08234v2)强教师 | 预训练、文档、judge、教师分开；无标注不等无外部信息，第三轮可退化 |
| 反事实与因果语言对应什么干预？ | [CoEvolve](https://arxiv.org/abs/2610.33539v1)删角色续跑；[CausalEvolve](https://arxiv.org/abs/2603.14575v2)观察因子ATE | 系统干预影响整个后缀；文本/观察因子未认证个人真因；反事实计算需入账 |
| 维护稳定与开放泛化的分母在哪里？ | [PSN](https://arxiv.org/abs/2601.03509)旧任务SRR和局部回滚；[EVOCHAMBER](https://arxiv.org/abs/2605.11136v1)586代码分母 | 技能图诊断不等优化目标；流顺序非独立run、混合F1非统一成功率 |
| 编辑自身权重是否提高未来编辑能力？ | [SELFWRITE](https://arxiv.org/abs/2611.29513v1)四次接受/五代、500题test；[AlphaEvolve](https://arxiv.org/abs/2506.13131v1)目标程序/元提示 | 继任和更强编辑器分别验证；八候选非八完整run，正增益门非显著性认证 |
| 元操作固定与可修改调度如何比较？ | [Metaⁿ](https://arxiv.org/abs/2608.24735v2)保持Ω固定并增加层输入；[Waiting for Gödel](https://arxiv.org/abs/2612.06167)交叉固定/演化editor | 层深、archive-best与单链分开；在相同目标、历史和预算下检验改进别人的能力 |
| 跨run继承是否优于独立搜索？ | [RSI-Opt](https://arxiv.org/abs/2610.32026v1)新seed/新任务/早峰；[GEA](https://arxiv.org/abs/2602.04837)群体trace共享 | 作者未隔离继承；共享trace数量及模型切换不可忽略，bug重复非主搜索seed |
| 课程多样性能否代替答案正确？ | [Vocabulary Dropout](https://arxiv.org/abs/2604.03472)规模/正确子集控制；[SGS](https://arxiv.org/abs/2604.20209)Guide与固定目标 | 多样性/校准/真值三个旋钮；固定池累计解题非未知域、Guide也有外部暖启 |
| 自生成监督的外部信息在哪里？ | [SpyRL](https://arxiv.org/abs/2607.23802)latent身份；[HSP](https://arxiv.org/abs/2607.07993)金答案/NER；[RCSD](https://arxiv.org/abs/2606.19327)rubric | 身份可验不等开放质量可验；无rationale不等无人工标签/特权参考 |
| 动态评价和内部全通过证明什么？ | [MathDuels](https://arxiv.org/abs/2604.21916)author/solver分开；[SkillFoundry](https://arxiv.org/abs/2604.03964v1)mock/专家；[Gridworld](https://arxiv.org/abs/2606.15385)R/R* | 题池增长非模型学习，筛后通过率与候选分母分开；执行/数值/完整工作流分别验收 |
比较时保留失败、拒绝候选和超时的分母；重复执行与独立演化run分别计数；用于选择checkpoint的验证集与最终隐藏测试集分别报告。形式证明、程序检查和模型judge具有不同前提，不应合并为同一级验证通过。
