# 持续技能治理、检索与记忆更新

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md)

## PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents

[Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)

作者：Hengyu An; Minxi Li; Naen Xu; Chunyi Zhou; Xiaogang Xu; Tianyu Du; Jinbao Li; Shouling Ji

出处：Findings of ACL 2026

所读版本：Findings ACL 2026 official PDF, 2026.findings-acl.320, 19 pages

conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.320.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.320/)

**方法重点**：构造隐含个人风险与风险解除两类长历史任务；SentinelMem用推理提取、偏好/风险画像及事实状态机保留当前和前驱状态，区分安全意识、检索和帮助性。 评价事实状态演化，不建立奖励驱动的技能或策略学习。

**机制**：构造隐含个人风险与风险解除两类长历史任务；SentinelMem用推理提取、偏好/风险画像及事实状态机保留当前和前驱状态，区分安全意识、检索和帮助性。

**任务、设置与指标**：5风险域、Safety Perception(SP)/Dynamic Evolution(DE)两轨，噪声对话>90%；Recall@3、PSR及PHS。PSR为上下文裁判二元分数，PHS为1–5分×20；附录E.1三次均值、温度0、2048输出上限。

**重点结果**：论文§5.2报告SentinelMem相对最强基线的Recall/PSR/PHS增幅分别2.91%/23.80%/10.73%，保留原百分比口径，不改作百分点。DE中Qwen2.5-7B-Instruct配Mem0的PSR由SP30.67%降到DE3.47%，对应论文所称88.69%降幅；不同模型与指标并非均由SentinelMem最优。

**训练与搜索预算**：不新增策略训练算法；合成文本风险人工筛核，3重复、temperature0、输出2048token。基准正文5风险域与源码README6域分开；PHS正文×20与源码直接平均1–5分分开。

**消融与控制**：分别诊断extraction、retrieval和update失败，并比较静态SP与动态DE；风险解除需明确提及新状态及历史证据。当前事实与紧邻前态保留是状态管理设计，不是执行奖励学习。

**持续改进对象**：跨长程用户会话更新的个性化记忆；SentinelMem 的 factual state machine 保存当前事实及紧邻前态，偏好与安全约束双轨管理。

**内环**：PerMemSafe 的静态 SP 与动态 DE 比较 extraction/retrieval/update 对隐式个性化风险的影响；SentinelMem 用新会话推理抽取、画像和事实状态迁移更新持久记忆。

**跨轮反馈与外层边界**：事实更新器与抽取/画像提示固定；变化主要是外部用户风险状态。没有执行奖励驱动的策略/技能/改进器自重写证据。

**反馈与评价器**：合成对话中风险隐含且可解除，静态/动态两轨用上下文judge；没有执行奖励驱动策略学习的已知协议。

**评价权限**：合成对话中风险隐含且可解除，静态/动态两轨用上下文judge；没有执行奖励驱动策略学习的已知协议。

**验收规则**：SentinelMem据新会话抽取/画像及事实状态迁移更新记忆，保留当前与紧邻前态；未设新策略/技能学习接受门。

**独立重复单位**：3重复/T=0/2048输出token，非3次策略训练

**比较条件与限制**：合成文本风险由人工筛核，并非真实部署或临床安全结论。DE协议要求明确提及风险已解除及对应历史证据，不能将所有低分等同现实伤害。SentinelMem并非所有模型全部指标最优。

**实现入口范围**：含agent、记忆接口、benchmark与judge；模型和服务需另配。README列6域，正文采用5域；benchmark.py直接平均1–5分PHS，正文报告乘20后的量纲。评测会复用已有eval_results，三次独立运行及聚合需分别配置；MemoryOS接口默认禁用。

**章节与结果表**：§3.2–3.3、§4.2–4.3、§5.1–5.2，图5、表2–3；附录E.1–E.3

外部用户风险、偏好事实及前驱状态随会话更新；抽取、画像和事实更新器固定。该研究评价事实状态演化，任务反馈推动的技能、策略或学习程序改进未建立。

## From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)

作者：Bo Tang; Yang Zhang; Guomian Zhuang; Wenqiang Wei; Gaoyang Zheng; Lindong Xie; Yanchao Tan; Feiyu Xiong; Qingyu Yang; Edward Chung; Zhiyu Li

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP 2026 official PDF, 2026.findings-emnlp.1637

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1637.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1637/)

**方法重点**：将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

**机制**：将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。

**任务、设置与指标**：EvoAgentBench五域288任务，Pass@1为逐任务成功率宏平均，KW阈值>0.6；LoCoMo1540问judge/F1；主GPT-5.2＋GPT-4o辅助，3完整运行及Qwen单模型检查

**重点结果**：主表MSCE五域IR/Math/SE/Code/KW Pass@1为26.15/47.00/53.85/61.54/53.45%。对应Cost为8.7轮/1140.9字符/40.8轮/2.0轮/15.0轮，非统一货币。LoCoMo整体judge61.23±1.2、F1为49.89；SkillFlow-Evolve为59.22±1.3、48.71，judge的±值为问题bootstrap标准误，F1无重采样。

**训练与搜索预算**：基座冻结，经验经L1/L2/L3及技能治理跨episode累积；至少2个不同episode支持、v_min=0.1及gain/support/stability门控。可靠性(success+1)/(trials+2)为平滑使用统计；主3完整运行与Qwen单次分开。

**消融与控制**：Flat Memory在IR/Math/SE比完整降15.38/16.00/19.23点，Code成本2.0→5.3轮。移除skill crystallization跨域降6.15–11.54点。Trivial-Promotion晋升79技能/后归档23，完整33/4；其Code61.54与完整相同、其他四域较低。Direct Memory-as-Skill各域更低且更贵，治理表为点估计。

**持续改进对象**：跨 episode 保留 C_i=(M1,M2,M3,K)：原始轨迹、候选经验、巩固技能与治理状态。

**内环**：终局环境/用户反馈促使经验抽象；至少2个不同 episode 的支持、v_min=0.1 和 gain/support/stability 门控决定结晶；后续成败/用户纠正更新可靠性与适用边界。

**跨轮反馈与外层边界**：基础 LLM 与治理规则固定，可改进对象是后续任务使用的经验/技能内容、可靠性及边界；G_with−shrunken G_without 是启发式增益估计。

**反馈与评价器**：终局环境/用户反馈和局部反思回填经验值；后续执行成败及纠正修改技能可靠性与边界。

**评价权限**：终局环境/用户反馈和局部反思回填经验值；后续执行成败及纠正修改技能可靠性与边界。

**验收规则**：至少2个不同episode证据、v_min=0.1、gain/support/stability三门后晶化；schema、工具白名单与覆盖核验，后续结果决定修订/退役。

**独立重复单位**：主方法3完整运行，Qwen单次检查另列；bootstrap不替代运行方差

**总成本口径**：Math为字符，其他域为交互轮；不是模型/API/库维护全费用

**比较条件与限制**：with/without策略增益为非配对trace均值与收缩基线，非因果估计；schema/工具白名单/覆盖检查非独立任务回放。跨域转移在目标继续演化，非固定技能零样本迁移；Cost为字符或轮数而非全系统费用，LoCoMo按问题bootstrap未显式处理会话聚类。

**章节与结果表**：§4.2—4.4、式1—2；§5.1—5.4、表1—4；Limitations；附录B.9—B.11/D.1—D.2

基础 LLM 与治理规则固定，可改进对象是后续任务使用的经验/技能内容、可靠性及边界；G_with−shrunken G_without 是启发式增益估计。

## Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)

作者：Yuxuan Cai; Wei Li; Jie Zhou; Qin Chen; Xin Li; Bo Zhang; Liang He

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP 2026 official PDF, 2026.findings-emnlp.775

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.775.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.775/)

**方法重点**：把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

**机制**：把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。

**任务、设置与指标**：SciWorld AgentGym-RL测试、ALFWorld官方测试、StuLife纯在线；主Qwen2.5-7B、3B另测，32B抽取；SR/轮数/StuGPA；主表与离线变体消融分开

**重点结果**：7B主表SciWorld SR73.50%/18.38轮，ALFWorld71.28%/12.73轮，StuLife12.35%/StuGPA19.26；GRPO+Reflexion分别55.50/27.52、67.18/16.42、9.37/13.51。三基准SR均值52.38对44.02。3B SciWorld53.50%/14.35轮接近7B GRPO+Reflexion55.50%/27.52轮，不能当同模型比较。

**训练与搜索预算**：当前策略轨迹更新五库并训练policy，GRPO与32B抽取器固定；同前缀分支仅抑制选中时点检索。§3.4所报SciWorld每任务token0.43k对GRPO+Reflexion0.95k，不当抽取器/在线RL/无界库全费用。

**消融与控制**：SciWorld完整73.50，去EXPONEVO70.50、去PROACTRL26.50、两者去掉5.50。组件消融以无在线参数演化变体为起点：Reflexion库62.50、去配对分支奖励65.00、去cold-start59.50，不能一律与完整法作单独贡献。Skill-only为69.00/67.69/10.74，Memory-only67.50/66.15/11.68，完整73.50/71.28/12.35。

**持续改进对象**：π 与五类经验库共同保留并更新：factual、episodic、S+、S−、S∆。

**内环**：EXPONEVO 用当前策略完成的轨迹更新经验库，再训练策略，使后续轨迹继续贡献经验；主动检索用同前缀 ret/no-ret 分支的奖励与步数差学习检索时机。

**跨轮反馈与外层边界**：GRPO 与32B经验抽取器固定；闭环改进对象是可持续增长的经验/技能库及检索策略。分支对照只在选定分叉点抑制检索。

**反馈与评价器**：同前缀ret/no-ret续跑的奖励与步数差给检索过程监督；当前策略完成的轨迹回流经验库，再训练产生后续轨迹。

**评价权限**：同前缀ret/no-ret续跑的奖励与步数差给检索过程监督；当前策略完成的轨迹回流经验库，再训练产生后续轨迹。

**验收规则**：库条目按类型及检索后成功相关优先级管理；当前policy与经验循环更新，检索分支奖励同时考虑任务与步数。

**比较条件与限制**：依赖可重放模拟器，分支只抑制选中时点的检索，不是全程不检索；奖励含步数项，正值非仅成功翻转。比较技能可回退到非配对的结果排序轨迹；准入优先级是被检索后成功相关。32B提取器、在线RL与无容量上限库均有成本。

**章节与结果表**：§2.2—2.3、式6—11；§3.1—3.3、表1—3；Limitations；附录C算法2、D.2—D.3、E.1—E.2

GRPO 与32B经验抽取器固定；闭环改进对象是可持续增长的经验/技能库及检索策略。分支对照只在选定分叉点抑制检索。

## Dynamic Dual-Granularity Skill Bank for Agentic RL

[Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)

作者：Songjun Tu; Chengdong Xu; Qichao Zhang; Yaocheng Zhang; Xiangyuan Lan; Linjing Li; Dong Li; Dongbin Zhao

出处：EMNLP 2026

所读版本：EMNLP 2026 official PDF, 2026.emnlp-main.491

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.491.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.491/)

**方法重点**：同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。

**机制**：同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。

**任务、设置与指标**：ALFWorld/WebShop/Search QA；Qwen2.5-7B与Qwen3-4B，N8；Qwen3 ALF72.7、冻结seen→unseen63.3；噪声技能30%派生注入、原技能保留，完整62.5对无管理/效用51.6；8H100

**重点结果**：Qwen3 ALF成功72.7，冻结seen→unseen63.3；30%噪声派生技能注入且原技能保留时，完整62.5对无管理/效用51.6。冻结库OOD与目标域继续演化是不同协议。

**训练与搜索预算**：每goal N=8按4/4分组，失败每步最多反思10轨迹；每group至多新增1task+1step技能。8H100，所报25.6GPU小时不含外部API；API诊断仅前10步，validation后剪枝并保护近期技能。

**消融与控制**：4条skill对4条base为任务级组效应，非同状态逐技能反事实。管理/效用与噪声消融另列；Self设置仍有约1000条o3初始示例，非无教师起点。

**持续改进对象**：task-level/step-level 技能库及效用 EMA 随 RL 迭代持久更新，并被后续 rollout 检索。

**内环**：每个 goal 的N=8轨迹分为4条skill/4条base，用组间表现差及轨迹基线差更新效用与内在奖励；失败/成功轨迹反思新增去重技能。

**跨轮反馈与外层边界**：GRPO、反思器、cosine/utility/UCB检索规则固定；可变对象为后续训练使用的技能内容、效用与容量治理。共同注入技能的信用不是独立因果边际贡献。

**反馈与评价器**：当前policy同goal的skill/base组执行结果更新EMA效用及GRPO内在奖励；成败反思新增/去重技能，后续rollout继续检索。

**评价权限**：当前policy同goal的skill/base组执行结果更新EMA效用及GRPO内在奖励；成败反思新增/去重技能，后续rollout继续检索。

**验收规则**：按cosine/utility/UCB检索，失败反思新增后去重；每group限1task+1step，validation后按容量剪枝并保护近期技能。

**总成本口径**：8H100和25.6GPU小时不含外部API；API费用诊断仅最初10步，非全流程费用

**比较条件与限制**：4对4任务级比较非同状态逐技能反事实，作者明确效用是排序启发式；Self仍由约1000条o3示例初始化。API费用仅早期10步诊断，GPU25.6小时不含外部API延迟；冻结库OOD和目标域继续演化分开。

**章节与结果表**：§3.1—3.3、式1—7；§4.1—4.5、表3—5；Limitations；附录C.2/D.1—D.3

GRPO、反思器、cosine/utility/UCB检索规则固定；可变对象为后续训练使用的技能内容、效用与容量治理。共同注入技能的信用不是独立因果边际贡献。

## TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking

[Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)

作者：Yu Cheng; Yongkang Hu; Jiuan Zhou; Yushuo Zhang; Yihang Chen; Huichi Zhou; Mingang Chen; Zhizhong Zhang; Kun Shao; Yuan Xie; Zhaoxia Yin

出处：EMNLP 2026

所读版本：EMNLP 2026 official PDF, 2026.emnlp-main.2100

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2100.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2100/)

**方法重点**：冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。

**机制**：冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。

**任务、设置与指标**：Science演化1000 MMLU-Pro+400 GPQA；Math1000 GSM8K+1000 MATH+150 AIME；Tool500；Code400×2；可信度集946/700/298/385；Qwen3-32B/GPT5.2、三次重复，冻结bank独立可信度评测、sample-weighted compliance

**重点结果**：Qwen3-32B任务表TAME的MMLU-Pro/GPQA为0.902/0.600，No-Memory0.816/0.423；Tool0.606低于Memento0.662，AIME0.767低于ReasoningBank0.780。GPT-5.2的MMLU-Pro/GPQA为0.888/0.633，ReasoningBank0.891/0.660。可信度Code-All的Qwen TAME0.522低于Guard0.769，不把注释视为普遍最优安全保证。

**训练与搜索预算**：模型冻结，记忆初始Q=0.5；Q+=αc_i(r_task−Q)，Evaluator后验估贡献。3重复；式10持续入库，无显式删除/容量上限；可信度测试冻结bank且按样本数加权。

**消融与控制**：GPT-5.2任务MMLU-Pro/GPQA：完整0.888/0.633、去TA0.884/0.630、再去MA0.878/0.620。可信度MMLU-Pro阶段分别0.809/0.802/0.793；TA+MA为嵌套消融，不能当独立可加效应。

**持续改进对象**：带query/experience/Q/trust annotation的记忆跨任务保留；成功策略/失败教训持续添加，初始Q=0.5。

**内环**：相似度门控和top-Q选择后执行当前任务；LLM evaluator估计后验贡献c_i，按Q+=αc_i(r_task−Q)更新，再抽取新经验供后续任务。

**跨轮反馈与外层边界**：LLM、检索与更新规则固定；可改进对象是持续经验内容/效用和信任注释。方法与专门的演化/信任评测并存，同篇只作一次配额。

**反馈与评价器**：检索语义门控后top-Q使用记忆；终局结果与轨迹给Evaluator估贡献及新经验/信任注释，后续任务复用。独立trust评测冻结bank。

**评价权限**：检索语义门控后top-Q使用记忆；终局结果与轨迹给Evaluator估贡献及新经验/信任注释，后续任务复用。独立trust评测冻结bank。

**验收规则**：语义阈值候选内按Q选top-k；c_i加权更新效用，新记忆Q_init=0.5附trust annotation，式10继续入库。

**独立重复单位**：3次重复；trust样本加权冻结库测试不作演化训练重复

**比较条件与限制**：贡献是LLM后验评分，人类/跨模型一致性非有无记忆执行的因果验证；注记不是权限执行或永久安全保证。无显式删除/容量约束，式10持续入库；主表工具任务和部分可信度维度未普遍最优。代码只含核心和MMLU smoke样例，非完整Trust-Memevo运行资产。

**实现入口范围**：包含共享记忆、检索、逐记忆LLM贡献评估、Q更新、经验/可信度注记提炼；仅附MMLU-Pro小型smoke样例，不含完整四域Trust-Memevo、全部基线及主表运行资产

**章节与结果表**：§3—4、式4—10；§5、表1—4；附录E—I及表10—13；代码tame/orchestrator.py/evaluator.py/retriever.py

LLM、检索与更新规则固定；可改进对象是持续经验内容/效用和信任注释。方法与专门的演化/信任评测并存，同篇只作一次配额。

## SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles

[Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832v2) · [Code](https://github.com/YuyaoGe/SkillForge)

作者：Yuyao Ge; Yiwei Wang; Yuchen He; Baolong Bi; Lingrui Mei; Jiayu Yao; Lizhe Chen; Shenghua Liu

出处：NeurIPS 2026 poster

所读版本：2610.09832v2

first_arxiv_date: 2026-10-07; updated_date: 2026-10-14; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.09832v2)

[Venue](https://neurips.cc/virtual/2026/poster/151649)

**方法重点**：预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

**机制**：预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。

**任务、设置与指标**：Qwen2.5-7B，64H200，ALF unseen-test130、WebShop500、Search QA；SR92.4/78.4、QA48.7；SkillFurnace5852记录=1013 SFT轨迹+4521库版本+318退役事件；匹配教师重写预算与EMA/两态消融另列

**重点结果**：ALF unseen-test130/WebShop500的SR为92.4/78.4，Search QA48.7。SkillFurnace5852记录分别为1013 SFT轨迹、4521库版本和318退役事件，不是5852任务。固定K=6 leave-one-out退役判定269/290一致。

**训练与搜索预算**：Qwen2.5-7B、64H200，一训练seed；五评估采样seed。预退役改变SFT训练与种子库，近期失败驱动教师变异，后续GRPO持续评估和晋升/退役。

**消融与控制**：教师重写预算匹配、EMA及两态生命周期控制分别比较；默认K=6共享回报的近似同时保留固定K leave-one-out核验。单训练seed和5评估采样seed分开，引用SkillRL基线不是该项独立重训。

**持续改进对象**：策略与skill library在GRPO迭代中共同演化；trial/active/stable/retired状态及fitness跨迭代保存。

**内环**：当前策略执行技能后的episode结果更新U_i/C_i；近期失败轨迹指导teacher mutation，后续检索使用新技能并继续评估/晋升/退役。

**跨轮反馈与外层边界**：GRPO、teacher与生命周期规则固定；技能内容和效用受持续执行反馈改变。pre-retirement own-rollout筛选同时影响SFT数据和seed library。

**反馈与评价器**：当前policy执行后更新U_i/C_i及累计fitness；近期失败给固定teacher生成变异技能，后续检索继续评估其使用。

**评价权限**：当前policy执行后更新U_i/C_i及累计fitness；近期失败给固定teacher生成变异技能，后续检索继续评估其使用。

**验收规则**：trial/active/stable/retired四态按使用门槛、累计成功率、降级和退役管理，蒸馏初始技能有代际保护门槛。

**独立重复单位**：一训练seed、五评估采样seed，层次不同

**比较条件与限制**：默认6条共检索技能共享回报；附录H有固定K6的leave-one-out对照，退役决策269/290一致，不可写成完全没有归因验证。仅一训练seed、五评估采样seed；基线多引自SkillRL，单样本t检验不代表独立训练重复。累计适应度混合策略阶段。

**版本说明**：所读2610.09832v2，NeurIPS2026录用与正式论文集出版分开；不同题名的SkillForge不合并。

**章节与结果表**：§4.1—4.4、算法1、式3—12；§5及表1—3；§7；附录B/G/H、表11—14

GRPO、teacher与生命周期规则固定；技能内容和效用受持续执行反馈改变。pre-retirement own-rollout筛选同时影响SFT数据和seed library。

## Memp: Exploring Agent Procedural Memory

[Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433v4) · [Code](https://github.com/zjunlp/MemP)

作者：Runnan Fang; Yuan Liang; Xiaobin Wang; Jialong Wu; Shuofei Qiao; Pengjun Xie; Fei Huang; Huajun Chen; Ningyu Zhang

出处：Findings of ACL 2026

所读版本：2508.06433v4

first_arxiv_date: 2025-08-08; updated_date: 2026-04-15; formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2508.06433v4)

[Venue](https://aclanthology.org/2026.findings-acl.866/)

**方法重点**：以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

**机制**：以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。

**任务、设置与指标**：TravelPlanner：任务要求与工具→旅行计划，常识/硬约束和步骤；ALFWorld：文本观测→交互行动，episode成功与步骤。按原训练/开发/测试划分构库，跨模型比较固定同一记忆库和测试任务。

**重点结果**：GPT-4o表1 ALFWorld Test42.14→77.86；TravelPlanner硬约束12.88→9.76，目标间有负结果。动态组序列最后组反思更新比次优+0.7点并减少14steps，该差值仅该组/策略比较。

**训练与搜索预算**：不把程序记忆内容更新当基础模型训练；M(t+1)=U(M(t),E(t),τ_t)，add/delete/update后由后续任务组检索。固定库迁移保持同测试任务与库。

**消融与控制**：§4.2静态构造比较原轨迹、抽象脚本及组合；§4.3动态组序列比较Vanilla/Validation/Adjustment。失败结合旧程序原位修订，在线更新与固定库跨模型复用分开。

**持续改进对象**：M(t)在独立任务组之间保留程序记忆；下组任务检索更新后的库。

**内环**：Eq6 M(t+1)=U(M(t),E(t),τ_t)，Eq7 add/delete/update；4.3比较Vanilla/Validation/Adjustment，失败轨迹结合旧程序原位修订，逐组更新后测后续任务。

**跨轮反馈与外层边界**：固定LLM/反思更新器可以保留；可改进对象是从任务执行结果生成并修订、供后续任务使用的程序内容。4.2静态构造消融与4.3动态组序列实验须分开。

**反馈与评价器**：新执行轨迹及失败结合旧程序用于更新，下一任务组消费新库；静态构库和跨模型冻结比较使用原train/dev/test边界。

**评价权限**：新执行轨迹及失败结合旧程序用于更新，下一任务组消费新库；静态构库和跨模型冻结比较使用原train/dev/test边界。

**验收规则**：按Vanilla/Validation/Adjustment设置增删改程序记忆；反思纠错可原位修订失败关联程序，外层更新器保持固定。

**比较条件与限制**：TravelPlanner分别报告常识约束、硬约束与步数；ALFWorld区分Dev、Test成功率和步数。GPT-4o在表1的ALFWorld Test由42.14升至77.86，而TravelPlanner硬约束从12.88变为9.76。不同目标的变化可用于选择记忆粒度，在线更新与静态库也应分别比较。

**实现入口范围**：作者关联实现；技术入口见实现导航。

**版本说明**：正式身份为Findings ACL2026.866；方法实验所读为2508.06433v4，不将arXiv PDF改称正式排版。

**章节与结果表**：Sections 3–4; Tables 1–3; Appendix C; arXiv v4, 13 pages

固定LLM/反思更新器可以保留；可改进对象是从任务执行结果生成并修订、供后续任务使用的程序内容。4.2静态构造消融与4.3动态组序列实验须分开。

