# 持久技能、记忆程序与经验反馈

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md)

## Harnessing LLM Agents with Skill Programs

[Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [PDF](https://aclanthology.org/2026.emnlp-main.2086.pdf) · [Code](https://github.com/HolaYan/ExecutableSkills-HASP)

作者：Hongjun Liu; Yifei Ming; Shafiq Joty; Chen Zhao

出处：EMNLP 2026

所读版本：Official proceedings PDF

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2086.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2086/)

**方法重点**：PF以should_activate/intervene接口检查状态及拟议动作，改写动作或注入上下文。系统记录干预时机、动作、正确性和结果，支持加权SFT、拒绝采样及OPD；程序库候选先过可执行检查，再由教师按多维准则审核和修订。PF-only与教师辅助选择分开。

**机制**：PF以should_activate/intervene接口检查状态及拟议动作，改写动作或注入上下文。系统记录干预时机、动作、正确性和结果，支持加权SFT、拒绝采样及OPD；程序库候选先过可执行检查，再由教师按多维准则审核和修订。PF-only与教师辅助选择分开。

**任务、设置与指标**：Qwen2.5-7B-Instruct与LoRA；HotpotQA/2WikiMultiHopQA/MuSiQue；AIME24/AMC23/Game24；HumanEval/MBPP及其增强测试、BigCodeBench full/hard；问答准确率、数学正确率与代码通过率。

**重点结果**：网页任务平均ReAct多轮31.2→PF-only51.0（+19.8pp）→教师辅助56.2（+25pp）。Evolve+RS为60.3，固定库RS59.3；固定库OPD62.5高于演化OPD56.7。数学AgentFlow51.5高于HASP45.4。

**训练与搜索预算**：Qwen2.5-7B-Instruct使用LoRA；记录干预时机、动作、正确性和结果形成加权SFT、RS及OPD训练资料。PF-only、教师辅助与教师参考蒸馏有不同监督投入。

**消融与控制**：程序库筛选消融：不筛36.3、仅可执行48.8、仅教师47.2、双重筛选60.3；固定库/演化库及RS/OPD分列，不能把教师辅助25pp归于PF-only。

**持续改进对象**：跨训练间隔保留程序函数库M，并更新学生策略；新失败类别或已有类别的修订经过双重门控后进入下一轮库。

**内环**：当前checkpoint的剩余失败→失败/修复模式→候选PF→解析/接口/mock运行→教师五维审核与修订→M(r+1)，PF干预轨迹又供RS/SFT/OPD训练。

**跨轮反馈与外层边界**：教师、PF接口、门控权重/阈值和外层训练方案固定；这是持久程序库/策略共同适应，不是教师或优化算法自主升级。

**反馈与评价器**：训练/评估包含可验证QA、数学与编程结果；程序库可执行检查和教师五维审查均参与演化，RS不使用教师轨迹也可能使用教师审核的库。

**评价权限**：训练/评估包含可验证QA、数学与编程结果；程序库可执行检查和教师五维审查均参与演化，RS不使用教师轨迹也可能使用教师审核的库。

**验收规则**：解析/接口/mock执行检查后，经教师五维审核及修订的候选才进入下一程序库。

**比较条件与限制**：可执行检查不等于语义安全。RS不使用教师轨迹仍可能依赖教师审核程序库；OPD另用教师参考。主要结果仍为PF引导管线，不能称完全去除运行时技能依赖。数学AgentFlow51.5高于HASP45.4；环境可验证、任务类型有限。

**实现入口范围**：包含技能程序、筛选/演化、训练及验证器目录；模型权重、外部数据及集群训练依赖需单独准备。

**章节与结果表**：§3—4程序干预、训练与演化；表1—3及局限；PDF第3—7、9页

## Towards Self-Improving Error Diagnosis in Multi-Agent Systems

[Paper](https://aclanthology.org/2026.findings-acl.98/) · [PDF](https://aclanthology.org/2026.findings-acl.98.pdf)

作者：Jiazheng Li; Emine Yilmaz; Bei Chen; Dieu-Thu Le

出处：Findings of ACL 2026

所读版本：ACL Anthology official PDF

formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.98.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.98/)

**方法重点**：按MAST故障类型标注局部信号，从终局症状沿信息依赖向后裁剪；Strategist提出假设，Investigator以CodeExec/LogicProbe取证，Arbiter裁决。仅工具复核通过且高置信的诊断写入结构化经验记忆，检索要求故障tag匹配及相似度≥0.75。

**机制**：按MAST故障类型标注局部信号，从终局症状沿信息依赖向后裁剪；Strategist提出假设，Investigator以CodeExec/LogicProbe取证，Arbiter裁决。仅工具复核通过且高置信的诊断写入结构化经验记忆，检索要求故障tag匹配及相似度≥0.75。

**任务、设置与指标**：TracerTraj代码子集、Who&When算法/手工，Claude3.7 Sonnet、GPT-OSS-120B、Qwen3-32B；Agent/Step top-1，三数据集宏平均。记忆以流式更新，另有KodCode/MBPP/GSM8K/MATH域内与跨域分析。

**重点结果**：Claude步骤宏均值为单judge21.27→工具judge24.73→ErrorProbe41.90→记忆42.73%；带记忆Who&When手工29.30%。GPT-OSS步骤均值25.83→31.10%；Claude无记忆Agent均值56.33低于单judge57.03%。

**训练与搜索预算**：Claude3.7 Sonnet、GPT-OSS-120B、Qwen3-32B作诊断模型；每条新trace先预测后写记忆，多agent工具核验增加延迟。

**消融与控制**：单judge、带工具judge、ErrorProbe与加记忆分别比较；Agent与Step top-1分开。Qwen单judge因上下文截断省略，不能用于全量同预算排名。

**持续改进对象**：跨失败trace保留结构化错误模式、验证配方与recency/frequency/impact/delta统计。

**内环**：新trace预测先检索旧记忆，Investigator用CodeExec/LogicProbe取证，Arbiter高置信且Verify通过才写入下一记忆M_t；冷启动退回首原理诊断。

**跨轮反馈与外层边界**：固定三agent职责、MAST、工具和写入规则；持久变化在诊断经验，不代表评价模型或工具本身变强。

**反馈与评价器**：Strategist提出假设，Investigator用CodeExec/LogicProbe，Arbiter裁决；工具Verify及高置信控制写入。训练/跨域分析与在线记忆顺序保持各自协议。

**评价权限**：Strategist提出假设，Investigator用CodeExec/LogicProbe，Arbiter裁决；工具Verify及高置信控制写入。训练/跨域分析与在线记忆顺序保持各自协议。

**验收规则**：仅高置信且工具Verify通过的诊断入库；检索要求故障tag相符并且相似度≥0.75。

**比较条件与限制**：主指标测责任代理和步骤，不测自动修复成功；工具能复现局部异常仍不保证唯一因果责任。依赖显式症状，对静默语义错误薄弱；多代理验证增加延迟。Qwen单judge因上下文截断省略，不能作全量同预算排名。流式记忆收益不能当独立同分布逐例评测。

**署名与版本**：正式元数据写Thu Le，正式PDF署名Dieu-Thu Le；两种显示形式分别保留，未推断改名或署名顺序变化。

**章节与结果表**：§3—4及算法1；§5表1、§6表2；Limitations；PDF第3—9页

## REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning

[Paper](https://arxiv.org/abs/2611.10748) · [PDF](https://arxiv.org/pdf/2611.10748v1) · [Code](https://github.com/ZhihongCui/REINS)

作者：Zhihong Cui; Hengyu Liu; Haoran Tang; Shijun Liu; Amir Taherkordi; Tor Skeie

出处：NeurIPS 2026 poster

所读版本：arXiv 2611.10748v1  [cs.RO]  7 Nov 2026

first_arxiv_date: 2026-11-07; updated_date: 2026-11-07; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2611.10748v1)

[Venue](https://neurips.cc/virtual/2026/poster/153736)

**方法重点**：在驾驶战术层学习先验约束动态模型，将LLM知识校准为Neo4j规则；在线检索、动作评分和模型rollout验证，规则缺失时异步提议并验证新规则，模型参数不更新。

**机制**：在驾驶战术层学习先验约束动态模型，将LLM知识校准为Neo4j规则；在线检索、动作评分和模型rollout验证，规则缺失时异步提议并验证新规则，模型参数不更新。

**任务、设置与指标**：highway-env四场景及highD/rounD回放，干净结构化观测、5元动作、每episode100步/5Hz、15车，5seed。周车在真实数据主回放中按记录运动，并非真实道路闭环部署。

**重点结果**：Highway碰撞episode率5.67%，Plan-R1为12.83%；1000个在线episode后规则88→145，LLM调用率70.0→12.81%。同步规划2.4998ms不含异步获取；完整miss周期约1.59秒。

**训练与搜索预算**：highway-env四场景及highD/rounD回放；每episode100步、5Hz、15车，5seed。规则获取和数据校准异步进行，不能只用同步2.4998ms计端到端费用。

**消融与控制**：以Plan-R1碰撞率、规则生命周期/调用率及同步/异步时延为不同比较维度。highD/rounD周车按记录运动，不把真实数据回放当真实道路闭环验证。

**持续改进对象**：规则图记忆跨驾驶scene/episode保存并扩充，已熟悉场景从库检索而不再调用LLM。

**内环**：检索miss→LLM提规则→数据校准谓词/动态模型rollout验证→成功规则入库→后续scene检索；部署经验因此改变未来调用路径。

**跨轮反馈与外层边界**：LLM、动态模型学习流程、规则模板、校准/验证/获取程序固定；持久改进是规则积累和调用率变化，非自主改写安全证明。

**反馈与评价器**：干净结构化交通观察输入五元动作规划；动态模型rollout及校准谓词验证新规则，实际获取还含新颖度门。

**评价权限**：干净结构化交通观察输入五元动作规划；动态模型rollout及校准谓词验证新规则，实际获取还含新颖度门。

**验收规则**：检索缺失时异步生成规则，经谓词校准、动态rollout验证及获取门控后写入规则图。

**独立重复单位**：五模拟seed，非五次独立规则学习算法发现

**比较条件与限制**：验证依赖相关而非因果识别的动态模型；规则自有合规率和真实安全分开。规则数量单调不能单独推出含置信阈值与重排的miss率必单调，下降率按经验结果解释。公开获取模块还含新颖度门，完整论文协议未独立复现。

**实现入口范围**：已定位动态模型/评分训练、规划/检索、规则提议/校准/存储模块；实际miss还含新颖度门，与正文空检索/置信定义不同。

**章节与结果表**：§4–6；Tables1–3；AppendixA.4.4；PDF pp5–10,18；acquirer.py。

## Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents

[Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents) · [Project](https://sinahmr.github.io/budget-constrained-web-agents/)

作者：Sina Hajimiri; Masih Aminbeidokhti; Jose Dolz; Ismail Ben Ayed; Issam H. Laradji; Spandana Gella; Nicolas Gontier

出处：EMNLP 2026

所读版本：EMNLP2026 proceedings PDF

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.1657.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.1657/)

**方法重点**：汇总actor输入输出与workflow诱导、skill合成、检索及验证token；10步增强代理与15步普通代理及树裁剪变体比较，再扫步数和重复运行稳定性。 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。

**机制**：汇总actor输入输出与workflow诱导、skill合成、检索及验证token；10步增强代理与15步普通代理及树裁剪变体比较，再扫步数和重复运行稳定性。 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。

**任务、设置与指标**：WebArena四域187/106/182/180共655任务、不含Map，任务加权成功及总token；WorkArena-L1 33类型×3seed仅Qwen3.6-27B；三次Any/All区别于单次成功率。

**重点结果**：Gemini普通agent均值44.78%成功/73.6k token，AWM39.34%/99.3k。Reddit步数扫描可在AWM token预算内超过其成功率。GPT-mini普通90.2k、AWM88.5k说明步数仅近似配预算。

**训练与搜索预算**：三骨干、三重复运行；WebArena四域655任务，WorkArena-L1为33类型×3seed且仅Qwen3.6-27B。评测在线模块开销，不估离线技能长期摊销。

**消融与控制**：10步增强方法对15步普通及树裁剪变体，另扫步数、相同裁剪和三运行Any/All稳定性。汇总actor与诱导/合成/检索/验证token，不把辅助模块费用排除。

**持续改进对象**：被测AWM/ASI/ReasoningBank在顺序任务流中从前轨迹提取并保存工作流/技能/策略供后题使用；研究本身不提出新的递归优化器。

**内环**：在线模块创建/检索/验证的全部模型token与actor输入输出共同计量，比较顺序学习模块和延长交互的vanilla，在三运行下测成败/费用与Any/All。

**跨轮反馈与外层边界**：这是持久在线学习的预算/稳定性评价研究，权重与方法原更新规则固定；10步与15步是近似预算控制而非逐题硬token等价。

**反馈与评价器**：顺序任务流中AWM/ASI/ReasoningBank沿用原创建/检索/验证规则；全部模块LLM调用计入，总token未逐任务硬匹配。

**评价权限**：顺序任务流中AWM/ASI/ReasoningBank沿用原创建/检索/验证规则；全部模块LLM调用计入，总token未逐任务硬匹配。

**验收规则**：评价研究不新增接受算法；被测方法沿用原记忆/技能更新规则。

**独立重复单位**：三重复运行、三骨干；Any/All为跨运行任务结果，不是新优化器训练重复

**总成本口径**：actor与诱导/合成/检索/验证LLM token均计，10步/15步为近似配预算；不计离线技能长期摊销

**比较条件与限制**：未逐任务硬匹配token；结论限自包含在线Web，不外推离线技能摊销和强跨会话依赖。源码仅vanilla/AWM/ASI，ReasoningBank/WorkArena完整入口未定位。

**章节与结果表**：EMNLP proceedings Sections3.1–3.3/4–5,Tables1–5;Sections6/8 andAppendicesC–F Tables6–8

## MemGen: Weaving Generative Latent Memory for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704v2) · [Code](https://github.com/KANABOON1/MemGen)

作者：Guibin Zhang; Muxin Fu; Shuicheng YAN

出处：ICLR 2026 Poster

所读版本：2509.24704v2

first_arxiv_date: 2025-09-29; updated_date: 2025-10-12; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2509.24704v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/26407588dfb08e48c459c074ab6adb7d-Abstract-Conference.html)

**方法重点**：冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

**机制**：冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。

**任务、设置与指标**：九集五域：TriviaQA/PopQA、ALFWorld、AQuA/GSM8K/MATH、GPQA、KodCode/BigCodeBench；另ScienceWorld/FEVER迁移。Qwen1.5B/Smol3B/Qwen3-8B；K2/4/8，敏感性2→32；TriviaQA人工8失败单标签，4均值簇，top10含词表/中心时整段过滤；Qwen3-8B ALF SFT19.76s/83.59 vs MemGen20.08s/85.82

**重点结果**：Qwen3-8B在ALFWorld上MemGen-SFT为20.08秒/85.82，普通SFT19.76秒/83.59，vanilla55.42秒。比vanilla快并不等于比SFT快，训练与评判全费用另计。

**训练与搜索预算**：分别训练LoRA weaver与trigger，reasoner冻结；trigger训练固定weaver并按高奖励轨迹激活率加稀疏惩罚。K=2/4/8与2→32敏感性指每次注入长度，不是训练样本数。

**消融与控制**：SFT/GRPO weaver、随机/全边界trigger、跨域/顺序训练及四簇整段移除干预。TriviaQA八类人工单标签排除类外轨迹；无等token随机整段移除对照，不能把聚类名当独立技能因果证据。

**持续改进对象**：经验经SFT/GRPO写入weaver LoRA；trigger LoRA按由当前记忆辅助生成的轨迹奖励学习调用时机，reasoner权重冻结。

**内环**：已有任务/轨迹→weaver生成latent memory→冻结reasoner执行→终局任务奖励更新记忆模块；trigger训练固定weaver并加入按高奖励轨迹激活率计算的稀疏惩罚。

**跨轮反馈与外层边界**：持久更新的是记忆参数与调用策略，不是单题latent token本身跨题保存；训练算法/模块定义固定，不能从人类式簇名称推出改进器自主升级。

**反馈与评价器**：任务轨迹和终局奖励训练记忆模块；TriviaQA错误分析使用人工八类单标签，部署reasoner不更新参数。

**评价权限**：任务轨迹和终局奖励训练记忆模块；TriviaQA错误分析使用人工八类单标签，部署reasoner不更新参数。

**验收规则**：训练以SFT/GRPO和trigger稀疏目标更新模块；未给出独立逐次无退化接受门。

**比较条件与限制**：不是完全无参数更新，经验主要写入weaver。已有簇移除干预，不能只说tSNE案例；但单标签人工错误分析排除类别外轨迹，过滤整段且无等token随机移除对照，非独立技能因果归因。表7比vanilla更快而比SFT更慢，未含训练/评判全成本。

**实现入口范围**：作者实现含weaver/trigger训练和评测，包含ChatML/提示格式修正及TriviaQA多轮GRPO训练入口。

**版本说明**：所读v2侧栏修订日2025-10-12；首页另显示Date October14，分别保留。

**章节与结果表**：arXiv v2 §4.1—4.3式4—10；§5.1—5.3表1/图3—6；附录D.3.1—D.3.3表5—7、G.1—G.3式20—22；固定commit README FAQ/覆盖表

## From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents

[Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)

作者：Rong Wu; Xiaoman Wang; Jianbiao Mei; Pinlong Cai; Daocheng Fu; Cheng Yang; Licheng Wen; Xuemeng Yang; Yufan Shen; Yuxin Wang; Botian Shi

出处：ICML 2026 regular

所读版本：PMLR306 wu26bf official PDF

first_arxiv_date: 2025-10-17; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf)

[Venue](https://proceedings.mlr.press/v306/wu26bf.html)

**方法重点**：EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。正式版补蒸馏/检索/RL组件表和成本，已有同权重禁经验检索、外部teacher与SFT对照。

**机制**：EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。正式版补蒸馏/检索/RL组件表和成本，已有同权重禁经验检索、外部teacher与SFT对照。

**任务、设置与指标**：NQ/Hotpot训练来源，Trivia/Pop/2Wiki/MuSiQue/Bamboogle OOD，7集EM宏均值：3B.382/7B.417；3B同权重禁检索.340，RL-only.325，无GRPO经验变体.357；8A10080G39.4h，约14K原则top3检索.06s，BGE-M3 sim.85/prune.3

**重点结果**：七集EM宏均值3B为0.382、7B为0.417；3B同权重禁经验检索0.340，无经验RL0.325，无GRPO经验变体0.357。3B自蒸馏0.382对teacher0.370，0.5B/1.5B却更依赖teacher。

**训练与搜索预算**：冻结policy蒸馏成败原则后在线GRPO；8张A100-80GB训练39.4小时。约14K原则，经验与知识各top3；BGE-M3相似阈值0.85、修剪0.3；0.06秒是所报检索时延。

**消融与控制**：同训练权重禁检索、无经验RL、无GRPO经验、外部teacher及SFT分开。表4 prose将0.340称RL-only，但其实际是经验训练后禁检索；真正无经验RL为0.325。

**持续改进对象**：经验原则库与policy权重跨阶段/轮次保留，成败轨迹生成新原则并更新其历史使用效用。

**内环**：冻结policy自蒸馏自身轨迹→语义去重/整合原则→在线检索原则与外部知识→新经验轨迹及GRPO更新policy→下一离线反思与库维护。

**跨轮反馈与外层边界**：GRPO、检索/匹配阈值、整理提示和历史效用公式固定；当前代理数据及库共同演化，不等学习算法改写或逐原则因果信用。

**反馈与评价器**：NQ/Hotpot训练来源与五OOD集分开；在线检索经验及外部知识，成败轨迹反向生成原则并训练policy。

**评价权限**：NQ/Hotpot训练来源与五OOD集分开；在线检索经验及外部知识，成败轨迹反向生成原则并训练policy。

**验收规则**：原则语义去重及整合，历史效用(success+1)/(use+2)配合0.3修剪；匹配相似度0.85。

**总成本口径**：8A100-80GB、39.4小时为所报训练；检索约0.06秒单列，经验蒸馏/rollout/训练总账不能由检索时延代替

**比较条件与限制**：(success+1)/(use+2)为历史观察效用非单条因果信用或漂移置信度。3B自蒸馏.382仅高teacher.370，0.5B/1.5B反更依赖teacher，不能普适证明认知对齐。表4 prose误称.340为RL-only，实为同经验训练后禁检索；真正无经验RL为.325。SFT与RL训练反馈/超参不同，非纯损失函数隔离。

**实现入口范围**：固定作者实现含经验向量库、训练与检索服务配置/入口；README提供NQ/Hotpot数据、3B权重与Wikipedia索引外链，外部大文件需另取。正式版标题与arXiv旧题名为同一EvolveR

**版本说明**：方法/实验对应PMLR306 wu26bf正式版；旧arXiv题名EvolveR: Self-Evolving LLM Agents through an Experience-Driven Lifecycle作为版本别名。

**章节与结果表**：ICML正式版§3.1—3.3式1—5；§4/§5.1—5.2.3表1—5；附录A.1—A.2表6—7；作者固定README

## MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

[Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192v2) · [Code](https://github.com/MemTensor/MemRL)

作者：Shengtao Zhang; Jiaqian Wang; Ruiwen Zhou; Junwei Liao; Yuchen Feng; Zhuo Li; Yujie Zheng; Weinan Zhang; Ying Wen; Zhiyu Li; Feiyu Xiong; Yutao Qi; Bo Tang; Muning Wen

出处：NeurIPS 2026 poster

所读版本：2601.03192v2

first_arxiv_date: 2026-01-06; updated_date: 2026-02-12; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2601.03192v2)

[Venue](https://neurips.cc/virtual/2026/poster/154245)

**方法重点**：冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

**机制**：冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。

**任务、设置与指标**：HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

**重点结果**：所报Mean CSR0.798、末轮SR0.772、FR0.041。CSR为十轮中曾成功比例，末轮SR测当前表现；FR以当前失败数为分母，三者不可互换。

**训练与搜索预算**：LLM参数冻结，终局奖励以EMA/MC方式更新多条已注入记忆的Q；HLE十轮2500题，ALF3553经验到140 valid_seen。

**消融与控制**：分开语义召回/Q重排、运行时更新及冻结库留出转移；HLE跨模型复用同一工作负载的库，不等新题迁移。表2取最佳验证结果。

**持续改进对象**：意图—经验—Q值三元组库跨任务/运行时轮次保存，新经验进入后续检索，使用后的Q值由终局奖励更新。

**内环**：语义召回→相似度/Q值重排→冻结LLM执行→环境奖励→Q的EMA/MC更新及新记忆→后续任务；另冻结库测留出迁移。

**跨轮反馈与外层边界**：冻结LLM与两阶段检索/效用更新算法固定；多条被注入记忆共享奖励，历史Q非独立条目因果效用。

**反馈与评价器**：当前任务环境奖励更新检索到的记忆并加入新经验；另冻结库测留出。HLE同工作负载跨模型复用与新题泛化分开。

**评价权限**：当前任务环境奖励更新检索到的记忆并加入新经验；另冻结库测留出。HLE同工作负载跨模型复用与新题泛化分开。

**验收规则**：先语义门控，再按标准化相似度与Q重排；终局奖励EMA更新被注入条目，多条记忆共享回报。

**比较条件与限制**：同轮多条记忆共享奖励，信用分配不独立。CSR是十轮曾成功比例，非末轮准确率；FR分母为当前失败数，非曾成功题数。跨模型HLE复用同一工作负载的记忆不同于新题泛化；表2选最佳验证结果。理论的固定分布/反复访问/冻结评估条件不等于漂移下永久保留。

**章节与结果表**：arXiv v2 §3式1—4；§4.1—4.4式5—7；§5.1—5.4、表1—3、图4—5；附录A.1/B.1/C.1/E.3、表9

## Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution

[Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)

作者：Hongze Mi; Yibo Feng; Wenjie Lu; Song Cao; Jinyuan Li; Yanming Li; Xuelin Zhang; Haotian Luo; Songyang Peng; He Cui; Tengfei Tian; Jun Fang; Hua Chai; Naiqiang Tan

出处：ICML 2026

所读版本：pmlr-v306-mi26b official PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)

[Venue](https://proceedings.mlr.press/v306/mi26b.html)

**方法重点**：用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

**机制**：用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。

**任务、设置与指标**：AndroidWorld116任务、20应用，多轮重复；Qwen2.5VL72B等4基座；同PA-Lite41.0→DMS66.4为25.4pp；SR/SRR/MRR/成功条件下归一化时间；1000计划存储动态，消融66.4对无自调节39.2

**重点结果**：同PA-Lite41.0到DMS66.4，绝对增25.4pp；无自调节39.2对完整66.4。主表baseline用多轮峰值，DMS用末轮；时间只在成功试验中比较。

**训练与搜索预算**：不更新模型权重；AndroidWorld116任务/20应用、多轮、四骨干。1000计划动态存储；ε概率从头探索，累计三次失败可移除条目。

**消融与控制**：自调节移除、动态存储、复用/失败/时效维护与重复轮保留分别解释；SRR为上轮成功后下一轮仍成功条件率，MRR为回放原子动作比例。

**持续改进对象**：跨GUI任务和重复轮保留带前置条件/目标的可回放子轨迹，并更新复用/时间/失败统计及风险。

**内环**：检索并回放经验，ε概率从头探索；若新成功轨迹更短则原地替换，失败惩罚/时效衰减与剪枝又改变后续库和检索。

**跨轮反馈与外层边界**：Planner/Actor、验证器、变异概率与生命周期公式固定；生成计划不因被称ground-truth summary就免幻觉，History-First验证可能相关误判。

**反馈与评价器**：GUI前置条件与目标检索子轨迹；History-First验证用截图强矛盾否决，任务失败可共同惩罚多个活跃记忆。

**评价权限**：GUI前置条件与目标检索子轨迹；History-First验证用截图强矛盾否决，任务失败可共同惩罚多个活跃记忆。

**验收规则**：更短成功轨迹可原地替换；生存值、肘点剪枝/扩容、风险抑制和累计三失败控制生命周期。

**比较条件与限制**：计划来自生成器，不因称ground-truth summary就无幻觉。验证器History-First默认成功、截图仅强矛盾否决；累计K3失败罢免不证明独立检查的PFN^K。主表baseline取多轮峰值、DMS取末轮，非都首试；SRR是成功后下一轮仍成功条件率，时间比较排除失败。

**章节与结果表**：§3.2.1—3.2.4；§4—5、表1—2；附录B/C/D算法1/E.1—E.3

## XSkill: Continual Learning from Experience and Skills in Multimodal Agents

[Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056v3) · [Code](https://github.com/XSkill-Agent/XSkill)

作者：Guanyu Jiang; Zhaochen Su; Xiaoye Qu; Yi R. Fung

出处：ICML 2026 regular

所读版本：2603.12056v3

first_arxiv_date: 2026-03-12; updated_date: 2026-07-01; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2603.12056v3)

[Venue](https://proceedings.mlr.press/v306/jiang26aq.html)

**方法重点**：从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

**机制**：从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。

**任务、设置与指标**：VisualToolBench100/214、筛选后TIR-Bench100/200、MMSearch-Plus100/211、AgentVista100/109训练/测试；MMBrowseComp130仅OOD；seed42；Average@4与Pass@4；经验120条、每条64词，技能1000词阈值；同GeminiPro单组件消融

**重点结果**：VisualToolBench中Qwen235B/32B迁移的Average@4均低于工具基线，Pass@4却提高；典型尝试表现与四次覆盖不可合并成普遍迁移增益。

**训练与搜索预算**：训练答案及每题四rollout支持经验/技能积累；seed42；经验120条、每条64词，技能1000词阈值。推理时图像适配和知识管理调用也须计费。

**消融与控制**：相同Gemini Pro做单组件消融，另测跨任务与固定知识跨模型复用；基线同数据/骨干却保留各自检索数及内容长度，不是严格等token。

**持续改进对象**：Markdown技能库及JSON经验库跨训练任务积累，merge/modify/delete持久改变内容；测试时按图像适配消费已有库。

**内环**：训练答案+多rollout→视觉summary/成败批评→技能和经验更新/巩固；实际使用的K_adapted/E_ret历史又回到下一accumulation，支持后续批评和修订。

**跨轮反馈与外层边界**：MLLMexec/MLLMkb角色、提示、检索/长度阈值固定；可用更强外部知识管理模型，训练答案和四rollout是监督/预算条件，跨轨迹批评不是受控因果归因。

**反馈与评价器**：训练答案和带图像的多rollout用于成败批评及库更新；测试按当前图像适配消费已有库。

**评价权限**：训练答案和带图像的多rollout用于成败批评及库更新；测试按当前图像适配消费已有库。

**验收规则**：经验/技能经成败批评后merge/modify/delete，实际使用历史回流积累；检索及长度阈值固定。

**比较条件与限制**：跨轨迹批评不是受控因果归因。Qwen235B/32B在VisualToolBench的Average@4均低于工具基线而Pass@4提高，不能写成迁移普遍增益。基线同数据/骨干但保留各自默认检索数与内容长度，非严格等token；训练答案、四rollout及适配成本需计入。

**实现入口范围**：包含经验批评/检索/管理、技能构建、视觉分析、积累与推理入口及提示/工具实现；作者实现含示例任务，不代表五基准完整切分与已积累知识库。依赖外部模型/搜索服务

**署名与版本**：正式记录为Yi R. Fung；所读arXiv v3首面为Yi R. (May) Fung，保留为名形差异。

**章节与结果表**：§2.2—2.3；§3.1—3.4、表2—4；附录A.1表5、B.1—B.3表6—8

## PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft

[Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)

作者：Yuchen Guo; Junli Gong; Weicheng Wang; Hongmin Cai; Yiu-ming Cheung; Weifeng Su

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP2026 official1326 (14p)

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1326.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1326/)

**方法重点**：由慢规划器生成并验证代码，以匹配情境中的失败—成功修正对联合BC+DPO训练隔离的分类LoRA；PV选择候选，STC相对历史失败率决定巩固时机，失败时回退慢规划器。

**机制**：由慢规划器生成并验证代码，以匹配情境中的失败—成功修正对联合BC+DPO训练隔离的分类LoRA；PV选择候选，STC相对历史失败率决定巩固时机，失败时回退慢规划器。

**任务、设置与指标**：Minecraft1.19，11个任务×3seed=33；成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]；推理3.2s/调用、4.6K token/任务；DPO-only格式0/12 vsBC+DPO12/12。巩固成本与推理节省分别计。

**重点结果**：11任务×3seed为33试验，成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]。推理3.2秒/调用、4.6K token/任务。DPO-only格式0/12，对BC+DPO12/12；类别内BWT−2.5pp。

**训练与搜索预算**：慢层生成/验证纠正代码，按匹配情境形成失败—成功对，BC+DPO更新对应LoRA；每次更新前快策略作下一DPO参考。巩固与推理费用分开。

**消融与控制**：DPO-only与BC+DPO格式比较；PV网格权重和STC固定统计超参；craft/gather/combat三类别隔离不消除类别内遗忘，navigation无可用纠正对。

**持续改进对象**：分类隔离LoRA及已内化技能P跨任务/巩固周期保留，每次更新前快策略成为下次DPO参考。

**内环**：快层执行失败→慢层回退生成成功修正→episode写E→同情境失败/修正对→PV+STC挑选→BC+DPO更新对应adapter→后续任务先走快层。

**跨轮反馈与外层边界**：慢层模型、路由类别/阈值、PV权重、STC统计与BC/DPO算法固定；外部慢规划器提供纠正，但学生执行失败会回流并触发新内化，区别于固定离线专家蒸馏。

**反馈与评价器**：快层失败回退慢层并将成功纠正写episode；匹配失败/成功对经PV+STC进入训练。

**评价权限**：快层失败回退慢层并将成功纠正写episode；匹配失败/成功对经PV+STC进入训练。

**验收规则**：PV筛候选，STC按相对历史失败率触发巩固；只更新对应类别adapter，失败继续慢层回退。

**独立重复单位**：11任务×3seed=33试验，不当33次独立完整巩固训练

**比较条件与限制**：仅craft/gather/combat三类，导航无可用修正对；跨类别隔离不等于类别内无遗忘（BWT−2.5pp）。STC仍有固定统计超参数，PV权重经网格搜索；分布稳定性主要为轨迹重切片。33次试验的小样本及单/8张A100服务描述差异，限制泛化与效率结论。

**章节与结果表**：§3.1—3.4/式1—4与算法1；§4.1—4.5/表1—2；附录B—E/表4—5；局限

## Unified Context Evolution for LLM Agents

[Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)

作者：Zixuan Zhu; Yitong Hu; Yong Dai; Junfeng Fang; Chunyang Jiang; Senkang Hu; Yuzhi Zhao

出处：EMNLP 2026

所读版本：EMNLP2026 official2188 (29p)

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2188.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2188/)

**方法重点**：将Memory、Strategy、Workflow、Skill分为四类ECU，按任务类型与情境检索、累计使用结果评分、生成及清理；KYS按覆盖缺口和历史生成产出调配预算，评测轨迹不更新经验库。

**机制**：将Memory、Strategy、Workflow、Skill分为四类ECU，按任务类型与情境检索、累计使用结果评分、生成及清理；KYS按覆盖缺口和历史生成产出调配预算，评测轨迹不更新经验库。

**任务、设置与指标**：ALFWorld134、WebShop100，k=2分层交叉collection/eval；5/11cycles，主方法每任务每cycle一次。ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%；Reflexion为pass@3，不能等预算比较。gpt-5.2生成器，完整运行约数万actor调用。

**重点结果**：峰值ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%。单Workflow ALF97.0高于四类96.3；KYS与均匀分配比较同为97.8。

**训练与搜索预算**：k=2分层collection/evaluation，5/11cycles，主法每任务每cycle一次；gpt-5.2生成器，完整运行约数万actor调用，生成/collection/评价均有投入。

**消融与控制**：四类与单类ECU、KYS与均匀预算分开；替代actor为gpt-4.1-mini推理提示变体，各自演化库，不是固定库跨模型迁移。

**持续改进对象**：四类ECU及全局/类型条件使用统计跨cycle保存，collection结果改变fitness、下一轮生成预算和清理。

**内环**：Evaluate冻结库→Collect产生反馈与使用统计→KYS根据覆盖/质量和历史产出分预算→Generate新ECU→去重/清理→下一cycle；evaluation轨迹不更新库。

**跨轮反馈与外层边界**：actor、生成器、四类定义、KYS融合/EMA和fitness公式固定；累计使用关联非逐ECU因果信用，提示变体各演化库不等固定库跨模型迁移。

**反馈与评价器**：Evaluate冻结经验库，Collect轨迹才更新统计；KYS据覆盖/质量和历史产出分预算，生成后去重/清理。

**评价权限**：Evaluate冻结经验库，Collect轨迹才更新统计；KYS据覆盖/质量和历史产出分预算，生成后去重/清理。

**验收规则**：累计使用fitness指导生成、去重与清理；四类定义、EMA/KYS融合及外层日程固定。

**比较条件与限制**：评分是被调用后的任务结局累计，不是逐ECU因果贡献或近期漂移检测；替代actor是同一gpt-4.1-mini的推理提示变体，各自演化库，不等于固定技能跨模型迁移。报告peak而非独立最终泛化；ALF单Workflow97.0高于四类96.3，KYS与均匀分配同为97.8。

**章节与结果表**：§3.1—3.5/式1—9；§4.1—4.4/表1—4；附录A/B/E/表5—11

