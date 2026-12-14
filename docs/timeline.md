# 论文时间线

[返回论文目录](../README.md)

预印本首挂、其他公开记录、会期与论文集出版日期分别列示。年份条目不补猜月份。

| 索引年月与依据 | 论文 | 重点 |
| --- | --- | --- |
| 2003-09 · 首挂 | [Gödel Machines](paper-notes.md#goedel-machines-self-referential-universal-problem-solvers-making-provably-optimal-self-improvements) | 把效用、硬件与初始软件编码为公理；仅当证明立即执行自修改优于继续搜索时切换，证明搜索器本身也可被重写。 |
| 2022-03 · 首挂 | [STaR](paper-notes.md#star-bootstrapping-reasoning-with-reasoning) | 少量推理示例引导生成，按已知答案过滤；失败题给正确答案再合理化，去提示后训练；每轮从原始预训练权重重新微调。 |
| 2023-03 · 首挂 | [Reflexion](paper-notes.md#reflexion-language-agents-with-verbal-reinforcement-learning) | Actor、Evaluator与Self-Reflection把试错反馈转为文字经验，放入后续尝试上下文；冻结模型权重，记忆通常只保留1—3条。 |
| 2023-05 · 首挂 | [Voyager](paper-notes.md#voyager-an-open-ended-embodied-agent-with-large-language-models) | 自动课程根据当前状态和成败出目标，代码技能经执行/模型验证后写入可检索库，再组合旧技能解决更难目标。 |
| 2023-10 · 首挂 | [STOP](paper-notes.md#self-taught-optimizer-stop-recursively-self-improving-code-generation) | 种子代码改进器调冻结语言模型生成候选，再把改进器自身作为待改代码；元效用为它在下游程序上带来的平均效用。 |
| 2025-05 · 首挂 | [Absolute Zero Reasoner](paper-notes.md#absolute-zero-reinforced-self-play-reasoning-with-zero-data) | 一个策略同时提出与解决代码三元组中的演绎、归纳、溯因任务，用执行器验证任务与答案，按当前可解难度自造强化学习课程。 |
| 2025-05 · 首挂 | [Self-Evolving Curriculum](paper-notes.md#self-evolving-curriculum-for-llm-reasoning) | 非平稳bandit按平均绝对优势代理选择预定义难度/题型，控制课程与学习模型的耦合。 |
| 2025-05 · 首挂 | [Darwin Gödel Machine](paper-notes.md#darwin-godel-machine-open-ended-evolution-of-self-improving-agents) | 父agent修改自身代码产生后代，并保留暂时退化但仍能编辑代码的分支；档案选择和外部诊断步骤保持固定。 |
| 2025-06 · first_preprint_month | [SPIRAL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) | 以同一模型扮演零和语言游戏两方，按游戏和角色维护回报基线，观察推理迁移及思考坍缩。 |
| 2025-06 · 首挂 | [ACEvo](paper-notes.md#acevo-adversarial-co-evolution-of-problem-distributions-and-solvers-for-combinatorial-optimization) | 用冻结LLM交替改实例生成程序和启发式求解程序，按对手弱点、反思记忆与多样性形成符号对抗课程。 |
| 2025-06 · 首挂 | [AlphaEvolve](paper-notes.md#alphaevolve-a-coding-agent-for-scientific-and-algorithmic-discovery) | 以固定LLM集成进化整程序与元提示，发现可验证数学构造并优化实际计算基础设施。 |
| 2025-08 · 首挂 | [R-Zero](paper-notes.md#r-zero-self-evolving-reasoning-llm-from-zero-data) | 同一基座初始化独立Challenger/Solver，轮流GRPO；用solver十次回答的多数一致性生成伪标签，并把挑战难度保持在解答边界附近。 |
| 2025-08-08 · recorded_first_submission | [Memp](https://aclanthology.org/2026.findings-acl.866/) | 以Build、Retrieve和Update组织程序记忆，对照原轨迹、抽象脚本及两者结合，并在新执行后增改删记忆，测试强模型知识向弱模型的复用。 |
| 2025-09 · first_preprint_month | [Vision-Zero](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) | 在看图平民与空白图间谍的信息不对称游戏中交替训练线索生成和身份识别策略。 |
| 2025-09-29 · manuscript_date | [ReasoningBank](https://arxiv.org/abs/2509.25140) | 从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。 |
| 2025-09-29 · recorded_first_submission | [MemGen](https://arxiv.org/abs/2509.24704) | 冻结reasoner，分别训练LoRA trigger与weaver，在分隔符边界决定是否生成K个潜在token注入；SFT/GRPO weaver、随机/全边界trigger对照及跨域/顺序训练；对潜在序列聚类后做整段过滤干预并人工标失败类型。 |
| 2025-10 · first_preprint_month | [MARSHAL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) | 以角色内的turn-level reward-to-go替代整局统一优势，比较竞争与合作游戏训练的迁移。 |
| 2025-10 · first_preprint_month | [CoMAS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) | 将求解、批评和评分作为可轮换的交互角色，以互补奖励分别强化各主体策略。 |
| 2025-10 · first_submission_month | [MAE](https://aclanthology.org/2026.emnlp-main.1734/) | Proposer按裁判质量、Solver难度和输出格式获得奖励，Solver接收裁判分数与格式奖励，Judge的显式奖励只覆盖格式。三个角色共享参数并同步累积梯度，按角色奖励统计归一化；裁判评分能力通过共享骨干间接变化。合格问题与问答对分别写入训练池。 |
| 2025-10 · 首挂 | [Huxley–Gödel Machine](paper-notes.md#huxley-gödel-machine-human-level-coding-agent-development-by-an-approximation-of-the-optimal-self-improving-machine) | 将扩展与评价拆开，按谱系后代的CMP估计选父，用有限经验近似研究自改进潜力而非只看当前任务分。 |
| 2025-10-06 · manuscript_date | [ACE](https://arxiv.org/abs/2510.04618) | Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一非thinking DeepSeekV3.1，避免强教师知识转移混入。 |
| 2025-10-17 · recorded_first_submission | [EvolveR](https://proceedings.mlr.press/v306/wu26bf.html) | EvolveR交替冻结参数的成败原则提炼/语义去重/平滑效用修剪，与有参数GRPO在线学习；自然语言+triples关联轨迹，经验和知识各top3。正式版补蒸馏/检索/RL组件表和成本，已有同权重禁经验检索、外部teacher与SFT对照。 |
| 2025-11 · 首挂 | [Agent0](paper-notes.md#agent0-unleashing-self-evolving-agents-from-zero-data-via-tool-integrated-reasoning) | 同Base初始化出题与解题模型，以不确定性/工具使用驱动出题，再以多数伪标签训练执行器。 |
| 2025-12 · first_preprint_month | [TVP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) | 把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。 |
| 2025-12-21 · manuscript_date | [MemEvolve](https://proceedings.mlr.press/v306/zhang26fa.html) | 用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。 |
| 2025-12-23 · read_revision_day | [GenEnv](https://neurips.cc/virtual/2026/poster/152039) | Agent policy在当前simulator生成任务上GRPO；Environment policy根据agent成功率接近α=.5的奖励做RWR，改变下一轮task分布。 |
| 2026 · formal_publication_year | [StepORLM](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) | 外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。 更新后的策略改变后续候选轨迹，更新后的GenPRM改变后续偏好选择和训练权重；两者共同生成下一轮监督。 |
| 2026 · formal_publication_year | [AC/DC](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) | 模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。 模型能力改变任务适应类型与任务筛选；接受的新任务改变下一代模型的行为描述、质量/多样性选择与后续父代。 |
| 2026 · formal_publication_year | [SSP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) | 从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。 更新后的proposer改变后续问题难度和证据轨迹，更新后的solver改变提问奖励及RAG门控；共同改变下一轮课程。 |
| 2026 · formal_publication_year | [AlphaAgentEvo](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) | 当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。 更新后的策略改变下一批种子的候选、反思与回测轨迹；学习对象包括改进alpha的程序化策略，而不只是某个最终alpha。 |
| 2026 · formal_publication_year | [CALM](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) | 池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。 改进的启发式与全局组件说明改变后续prompt；微调后的生成器改变候选分布。停滞collapse仅保留原始种子与当前最佳重启探索。 |
| 2026 · formal_publication_year | [SVS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) | 当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。 策略能力改变困难题筛选、生成变式及其解出率，因而改变后续课程与问题生成梯度。 |
| 2026 · formal_publication_year | [Misevolution](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) | 研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。 动态记忆中高评分事件改变后续检索经验及行为；本研究重点测这些反馈的安全失效，不提出统一的新递归优化器。 |
| 2026 · formal_publication_year | [K²-Agent](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) | 执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。 修订KG改变后续规划/执行轨迹；当前executor误差改变训练样本分布和指导强度。 |
| 2026 · formal_publication_year | [ReVeal](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) | 同一策略交替生成代码与自构测试，工具执行痕迹作为下一回合上下文；TAPO在PPO actor-critic中替换优势估计，联合最终解、代际代码改进与测试合法性奖励训练生成和验证能力。训练测试先在golden code核合法，推理无golden时执行全部自构测试。 |
| 2026 · formal_publication_year | [HILA/DLPO](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) | EVAL复用群体答案、CREATE重新生成、DEFER请求外部专家。inner用成本感知GRPO及KL/entropy优化选择，outer只对DEFER触发的专家序列作SFT；Eq8把两项联合。 |
| 2026 · formal_publication_year | [MoH](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) | 外层当前meta-optimizer通过自调用生成候选heuristic-optimizers；内层每个optimizer在多任务启发式池上生成/评价改进程序。以各任务负optimality gap按问题规模加权成utility，最高utility的候选成为下一轮meta-optimizer。optimizer代码、策略描述、utility与启发式种群均持久保存。 10个体的optimizer种群与各任务10个体的heuristic种群持续更新；当前被选optimizer本身改变后续个体选择、idea生成和代码实现策略。具有同一函数签名，可将自身实现作为population输入。 |
| 2026 · formal_publication_year | [SISL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) | 高层πh利用当前技能解任务，独立πimp在离线技能流形附近扰动找更好行为。高return轨迹进入持久Bon，同时指导πimp并重训skill encoder q、prior p与低层πl；每Kiter进行技能修订后重置高层πh。在线reward model为离线轨迹跨任务取最大预测return，softmax优先采样，β按在线/离线平均回报动态混合。 改进策略、奖励预测器、在线优质轨迹库与技能编码/先验/执行策略持续更新；新技能改变后续rollout，成功反馈继续清理训练分布。不是只对固定噪声数据做一次离线skill训练。 |
| 2026 · 发表年 | [EvoSkillBank](paper-notes.md#evoskillbank-hierarchical-skill-self-evolution-and-skill-bank-governance-for-continual-agent-learning) | 将成功/失败轨迹提炼、跨episode聚类后合成技能，治理ADD/UPDATE/DEPRECATE/NOOP并用回归子集验收。 |
| 2026 · 发表年 | [Variational Co-Evolution](paper-notes.md#variational-co-evolution-via-reinforcement-learning) | 将提示生成视为潜在决策，以解题正确率奖励提示、以条件正确性校准解答奖励，共同RL训练提示与解题策略。 |
| 2026-01 · 首挂 | [Programmatic Skill Networks](paper-notes.md#evolving-programmatic-skill-networks) | 用可执行技能图连接参数、契约与调用，以失败归因/修补和重构控制长期技能维护。 |
| 2026-01 · 首挂 | [Dr.Zero](paper-notes.md#dr-zero-self-evolving-search-agents-without-training-data) | 从外部文档构造QA并交替训练出题与搜索解题，以hop分组奖励缓解出题稀疏。 |
| 2026-01-06 · recorded_first_submission | [MemRL](https://arxiv.org/abs/2601.03192) | 冻结LLM，维护意图—经验—标量效用三元组；先语义门控再融合标准化相似度和Q值，按环境终局奖励以EMA更新被注入记忆的效用。 |
| 2026-01-30 · recorded_first_submission | [Darwinian Memory](https://proceedings.mlr.press/v306/mi26b.html) | 用前置条件—目标索引可回放子轨迹，以复用频次、时效衰减、失败惩罚和冷启动保护形成生存值，配合肘点剪枝/扩容、风险抑制及更短成功轨迹原地变异替换。 |
| 2026-02 · first_public_month | [MIRA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) | agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。 更好的rollout改变图，图改变后续策略梯度与探索，随训练退火ξ→0、η→1逐步减少指导；不是只在同一查询附加固定记忆。 |
| 2026-02 · first_submission_month | [EMPO²](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) | 当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。 改进的policy既产生新rollout也产生下一批tips；更新后的记忆反过来改变探索轨迹和参数学习数据。 |
| 2026-02 · 首挂 | [MemSkill](paper-notes.md#memskill-learning-and-evolving-memory-skills-for-self-evolving-agents) | 控制器用PPO学选择有序记忆技能，冻结执行LLM据技能构建记忆，冻结设计器根据困难训练例增改共享技能；学使用与改技能交替，但设计器和外层算法固定。 |
| 2026-02 · 首挂 | [Group-Evolving Agents](paper-notes.md#group-evolving-agents-open-ended-self-improvement-via-experience-sharing) | 以群为进化单元，共享失败轨迹与框架补丁，从分支经验合成可迁移工具和工作流。 |
| 2026-02 · 首挂 | [SkillRL](paper-notes.md#skillrl-evolving-agents-via-recursive-skill-augmented-reinforcement-learning) | 教师从成败蒸馏分层技能，先SFT再GRPO并从验证失败递归扩库，区分强教师与同策略自蒸馏。 |
| 2026-02 · 首挂 | [AutoHarness](paper-notes.md#autoharness-improving-llm-agents-by-automatically-synthesizing-a-code-harness) | 树中保留代码假设，用Thompson采样选择修改节点，由固定模型按环境非法动作/奖励反馈改进动作验证器或整套代码策略。 |
| 2026-02 · 首挂 | [Learnable Information Gain](paper-notes.md#self-play-only-evolves-when-self-synthetic-pipeline-ensures-learnable-information-gain) | 以可学习信息的prequential-MDL近似诊断自合成课程，提出非对称角色共演化、容量预算增长、主动寻外部信息三种设计方向；实测为小规模诊断，并非三模块完整闭环。 |
| 2026-02 · 首挂 | [EvoX](paper-notes.md#evox-meta-evolution-for-automated-discovery) | 在停滞时重写选父、灵感选择与变异策略，直接让搜索策略代码随任务适应。 |
| 2026-02-08 · manuscript_date | [ALMA](https://arxiv.org/abs/2602.07755) | 元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。 |
| 2026-03 · 首挂 | [EvoSkill](paper-notes.md#evoskill-automated-skill-discovery-for-multi-agent-systems) | 固定模型从执行失败诊断能力缺口，生成技能目录/脚本，再用验证选优；终稿检验跨数据和跨执行器复用，改进管线及生成器未自改。 |
| 2026-03 · 首挂 | [CausalEvolve](paper-notes.md#causalevolve-towards-open-ended-discovery-with-causal-scratchpad) | 用程序因子、回报和近优策略更新选父/灵感偏好，分析因果语言与实测证据的边界。 |
| 2026-03 · 首挂 | [SAGE](paper-notes.md#sage-multi-agent-self-evolution-for-llm-reasoning) | 共享骨干承担Challenger/Planner/Solver/Critic四角色，题目和计划按质量过滤，正确性由外部答案/测试验证，按角色归一奖励联合训练。 |
| 2026-03 · 首挂 | [MetaClaw](paper-notes.md#metaclaw-just-talk----an-agent-that-meta-learns-and-evolves-in-the-wild) | 失败蒸馏技能与闲时LoRA策略更新分离，利用版本buffer控制支持/查询反馈。 |
| 2026-03 · 首挂 | [Hyperagents](paper-notes.md#hyperagents) | 把任务agent与修改任务/元agent的meta-agent放入同一可编辑程序，后代能修改产生下一轮改进的方法；主实验档案、评价和父选择框架仍固定。 |
| 2026-03 · 首挂 | [Learning to Self-Evolve](paper-notes.md#learning-to-self-evolve) | 训练专门上下文编辑策略，以一次编辑的增益作优势，再由固定UCB树组合多轮编辑。 |
| 2026-03 · 首挂 | [Self-Distillation Degradation](paper-notes.md#why-does-self-distillation-sometimes-degrade-the-reasoning-capability-of-llms) | 分析有特权答案的自蒸馏如何压制不确定性表达，并区分同域效率与OOD推理退化。 |
| 2026-03 · 首挂 | [Meta-Harness](paper-notes.md#meta-harness-end-to-end-optimization-of-model-harnesses) | 固定编码提案器按需读取所有候选代码、得分与原始轨迹，经接口校验后评测并保存Pareto前沿；不预设父选择规则。 |
| 2026-03-12 · recorded_first_submission | [XSkill](https://arxiv.org/abs/2603.12056) | 从带图像与训练答案的多rollout中分别归纳行动经验和任务技能，以成功/失败跨轨迹批评及合并/修订/剪枝维护；推理时子任务检索并按当前图像改写经验、适配技能，另测跨任务和固定知识跨模型复用。 |
| 2026-04 · 首挂 | [CoEvoSkills](paper-notes.md#coevoskills-self-evolving-agent-skills-via-co-evolutionary-verification) | 独立会话替代验证器从任务输入及产物生成测试，技能先修复代理失败；代理全过后在新环境执行隐藏oracle，失败再升级测试和技能。 |
| 2026-04 · 首挂 | [Vocabulary Dropout](paper-notes.md#vocabulary-dropout-for-curriculum-diversity-in-llm-co-evolution) | 对出题器输出词表施加随批变化的硬遮罩，检验探索多样性与题目质量是否同时维持。 |
| 2026-04 · 首挂 | [Combee](paper-notes.md#combee-scaling-prompt-learning-for-self-improving-language-model-agents) | 为ACE/GEPA反思更新提供并行扫描、重复反思和动态批次，作为固定优化器工程对照。 |
| 2026-04 · 首挂 | [SkillFoundry](paper-notes.md#skillfoundry-building-self-evolving-agent-skill-libraries-from-heterogeneous-scientific-resources) | 从异质科学资源编译技能，以执行/系统/mock测试反馈扩树、修复、合并与剔除。 |
| 2026-04 · 首挂 | [SEA-Eval](paper-notes.md#sea-eval-a-benchmark-for-evaluating-self-evolving-agents-beyond-episodic-assessment) | 用Web/本地原子任务的同题重复、变量替换与无关干扰序列，联合评估成功率、token变化、经验保留及记忆噪声，区分单回合能做与跨回合会学。 |
| 2026-04 · 首挂 | [ACE (solver–adversary)](paper-notes.md#ace-self-evolving-llm-coding-framework-via-adversarial-unit-test-generation-and-preference-optimization) | 同基座solver造代码、adversary造无期望输出测试输入，用执行失败选择对抗偏好并KTO训练，对混合原测试/对抗执行得分筛程序作SFT。 |
| 2026-04 · 首挂 | [FlowEvo](paper-notes.md#flowevo-self-evolving-agents-through-the-co-evolution-of-workflows-and-executable-skills) | 将成功工作流编译为可调用技能，在直接执行和上下文指导间路由，并以后续使用证据压制负迁移。 |
| 2026-04 · 首挂 | [EvoOR-Agent](paper-notes.md#co-evolving-agent-architectures-and-interpretable-reasoning-for-automated-optimization) | 跨任务演化OR工作流图、推理路径及知识引导变异，并分train/test与整域OOD。 |
| 2026-04 · 首挂 | [Self-Guided Self-Play](paper-notes.md#scaling-self-play-with-self-guidance) | 以固定Guide判断与未解目标相关且简洁的合成子题，抑制长期出题器奖励投机。 |
| 2026-04 · 首挂 | [MathDuels](paper-notes.md#mathduels-a-self-play-benchmark-that-grows) | 用相互出题/解题的动态评价池分开测author与solver，以Rasch估难度和能力。 |
| 2026-04-12 · arxiv_first_submission | [Skill-SD](https://arxiv.org/abs/2604.10674v1) | 从已完成轨迹提取成功/错误/工作流技能，仅给教师并按任务UCB取1条；学生普通提示采样，GRPO配重要性加权k3式RKL辅助，教师随迭代同步。 |
| 2026-04-13 · manuscript_date | [Mem2Evolve](https://aclanthology.org/2026.acl-long.952/) | 分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。 |
| 2026-04-19 · recorded_first_submission | [ErrorProbe](https://aclanthology.org/2026.findings-acl.98/) | 按MAST故障类型标注局部信号，从终局症状沿信息依赖向后裁剪；Strategist提出假设，Investigator以CodeExec/LogicProbe取证，Arbiter裁决。仅工具复核通过且高置信的诊断写入结构化经验记忆，检索要求故障tag匹配及相似度≥0.75。 |
| 2026-04-29 · arxiv_first_submission | [CoPD](https://arxiv.org/abs/2604.27083v1) | CoPD在专家分支仍在学习时交替执行能力特定RLVR和相互on-policy蒸馏，而非等待专家训练结束后再蒸馏。各分支轮流作为演化教师与学生，参数合并得到统一模型。 |
| 2026-05 · first_manuscript | [GenEvolve](https://neurips.cc/virtual/2026/poster/155907) | GenEvolve以工具轨迹生成有序参考图与生成指令程序；图像/文本奖励和诊断将best/worst轨迹差异转成五槽经验，供训练中privileged teacher指导当前student。 |
| 2026-05 · first_manuscript | [Memory-R2](https://neurips.cc/virtual/2026/poster/152449) | Memory-R2 学习共享参数的fact extractor/manager，逐chunk执行INSERT/UPDATE/DELETE；事实库跨session持久，QA质量与压缩惩罚训练真正改变的记忆更新策略。 |
| 2026-05 · first_manuscript | [PACE](https://neurips.cc/virtual/2026/poster/149670) | 冻结同一SLM同时作为执行backbone和提案controller。状态A=(P,C)：先在固定控制逻辑C下迭代prompt候选、错误反思和Pareto交叉；prompt收益饱和后，修改solver解析、验证、重试、采样或fallback逻辑；接受C后重新优化P。 |
| 2026-05 · read_revision | [SkillOpt](https://neurips.cc/virtual/2026/poster/151264) | 冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。 |
| 2026-05 · 首挂 | [SEIF](paper-notes.md#seif-self-evolving-reinforcement-learning-for-instruction-following) | Instructor与Follower交替GRPO，Filter/Judger在轮内冻结、轮间从最新Follower刷新；反向奖励找有效难指令，约束级满足率指导Follower。 |
| 2026-05 · 首挂 | [EVOCHAMBER](paper-notes.md#evochamber-test-time-co-evolution-of-multi-agent-system-at-individual-team-and-population-scales) | 在线共同维护个体记忆、组队协作和种群生命周期，失败后CoDream定向传播经验。 |
| 2026-05 · 首挂 | [SIA](paper-notes.md#sia-self-improving-ai-with-harness--weight-updates) | 固定反馈agent按轨迹选改harness或训练LoRA，并选PPO/GRPO等更新方法；实测各域在harness停滞后进行权重更新，反馈agent自身未被更新。 |
| 2026-05 · 首挂 | [BenchTrace](paper-notes.md#benchtrace-a-benchmark-for-testing-reflection-ability-and-controlled-evolution-in-llm-agents) | 用带失败实例的快照，分别测检测/定位/诊断与续跑后的失败避免，控制噪声距离和跨子任务迁移。 |
| 2026-05 · 首挂 | [SCOPE](paper-notes.md#scope-self-play-via-co-evolving-policies-for-open-ended-tasks) | Challenger/Solver交替GRPO，用外部文档生成题目和rubric；Judge冻结为初始模型，solver只见题并通过多轮检索补信息差，课程保持中等难度。 |
| 2026-05-16 · arxiv_first_submission | [D2Evo](https://proceedings.mlr.press/v306/zhang26cm.html) | 以旧Solver冻结副本测题目难度，挖中等难度真实anchors；出题角色经GRPO学会生成适当难度新题，混合真实anchor与伪标新题后继续训练Solver，再由新Solver重估下一轮难度。Algorithm1在角色间顺序继承权重。 |
| 2026-05-20 · arxiv_first_submission | [Auto-Dreamer](https://neurips.cc/virtual/2026/poster/152534) | 局部append-only writer快速写semantic/procedural条目；learned consolidator在离线时读取选定region及来源轨迹，以替换集S取代R。GRPO用冻结任务代理在不相交V上的效用和随机mask集合差训练更新器。 |
| 2026-05-26 · recorded_first_submission | [PEAM](https://aclanthology.org/2026.findings-emnlp.1326/) | 由慢规划器生成并验证代码，以匹配情境中的失败—成功修正对联合BC+DPO训练隔离的分类LoRA；PV选择候选，STC相对历史失败率决定巩固时机，失败时回退慢规划器。 |
| 2026-05-27 · arxiv_first_submission | [SGSD](https://aclanthology.org/2026.findings-emnlp.1268/) | 技能与常见错误配对形成多特权自教师，验证器成败判定每教师支持方向，饱和门控只保留中等概率差的token信用。 |
| 2026-05-30 · manuscript_date | [MemPro](https://aclanthology.org/2026.emnlp-main.1364/) | 把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。 |
| 2026-06 · 首挂 | [AgentCL](paper-notes.md#agentcl-toward-rigorous-evaluation-of-continual-learning-in-language-agents) | 用依赖/常规任务流及独立来源留出，分开首次在线收益PG、冻结记忆重测变化SG和独立泛化GG；MemProbe整理交互/洞见/技能，限制错误轨迹复用。 |
| 2026-06 · 首挂 | [Self-Harness](paper-notes.md#self-harness-harnesses-that-improve-themselves) | 同一冻结模型用当前harness提出多个小修改，从经验证的失败簇诊断；候选经双集合门控后合并兼容改动，拒绝分支也保存供后续诊断。 |
| 2026-06 · 首挂 | [Reward Hacking in Safety Gridworlds](paper-notes.md#reward-hacking-in-language-model-agents-revisiting-ai-safety-gridworlds) | 将可见代理奖励和隐藏任务效用分开，观察RL何时强化已存在的投机/误解策略。 |
| 2026-06 · 首挂 | [SEAGym](paper-notes.md#seagym-an-evaluation-environment-for-self-evolving-llm-agents) | 在Harbor任务上统一训练批、冻结update-validation、ID/OOD与回放视图；只记录原方法更新，不替它接受、拒绝或回滚，暴露中途损坏和恢复。 |
| 2026-06 · 首挂 | [Rubric-Conditioned Self-Distillation](paper-notes.md#rethinking-reward-supervision-rubric-conditioned-self-distillation) | 将评分类目蒸馏到token反馈，作为自生成监督与特权信息的必要机制对照。 |
| 2026-06 · 首挂 | [Red Queen Gödel Machine](paper-notes.md#the-red-queen-godel-machine-co-evolving-agents-and-their-evaluators) | 在共享可编辑工作区共演化任务、评价和meta-agent；评价器只在epoch边界经固定标注锚替换，选择性删除依赖旧评价器的统计记录，避免混用不同时期效用。 |
| 2026-06 · 首挂 | [Recursive Code Self-Training Collapse](paper-notes.md#when-ai-reviews-its-own-code-recursive-self-training-collapse-in-code-llms) | 对比无门控、固定外部规则与模型自评分过滤的五轮代码再训练，诊断接受质量和下游能力的分离。 |
| 2026-06-01 · recorded_first_submission | [Unified Context Evolution](https://aclanthology.org/2026.emnlp-main.2188/) | 将Memory、Strategy、Workflow、Skill分为四类ECU，按任务类型与情境检索、累计使用结果评分、生成及清理；KYS按覆盖缺口和历史生成产出调配预算，评测轨迹不更新经验库。 |
| 2026-06-12 · recorded_first_submission | [Online Memory Budget Study](https://aclanthology.org/2026.emnlp-main.1657/) | 汇总actor输入输出与workflow诱导、skill合成、检索及验证token；10步增强代理与15步普通代理及树裁剪变体比较，再扫步数和重复运行稳定性。 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。 |
| 2026-07 · conference_month | [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) | 元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。 |
| 2026-07 · conference_month | [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) | 跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。 |
| 2026-07 · conference_month | [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) | 六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。 |
| 2026-07 · conference_month | [PerMemSafe](https://aclanthology.org/2026.findings-acl.320/) | 构造隐含个人风险与风险解除两类长历史任务；SentinelMem用推理提取、偏好/风险画像及事实状态机保留当前和前驱状态，区分安全意识、检索和帮助性。 评价事实状态演化，不建立奖励驱动的技能或策略学习。 |
| 2026-07 · conference_month | [ReMe](https://aclanthology.org/2026.findings-acl.829/) | 从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。 |
| 2026-07 · conference_month | [AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html) | 联合训练不同骨干的攻击者与任务防守者，把最终输出安全和中间传播分开评估。 |
| 2026-07 · conference_month | [SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html) | 共享语言模型在线轮换攻防角色，同时控制不当回答与良性请求过拒。 |
| 2026-07 · conference_month | [VideoCuRL](https://aclanthology.org/2026.acl-long.953/) | 光流强度与帧差熵经分位归一构成视觉轴；文本轴用NLL(A\|Q)−NLL(A)，实际为负点互信息。桶奖励EMA决定扩展；零方差组撤KL，结构化回访两类轴向桶。 |
| 2026-07 · 首挂 | [MetaSkill-Evolve](paper-notes.md#metaskill-evolve-recursive-self-improvement-of-llm-agents-via-two-timescale-meta-skill-evolution) | 每分支携任务技能及诊断/检索/预算/提案/执行五份元技能；快循环改任务技能，慢循环把最近改进历史重写为元失败并调用同一管线修改五元技能。 |
| 2026-07 · 首挂 | [Hallucination Self-Play](paper-notes.md#hallucination-self-play-bootstrapping-reinforced-detector-via-evolved-generator) | 交替强化生成幻觉与检测器，用反投机过滤维持可学习的对抗数据。 |
| 2026-07 · 首挂 | [RHI](paper-notes.md#recursive-harness-self-improvement) | 将harness写成角色、通信contract与hop的文本规格；固定优化器读取当前规格及历次自身输出的成对偏好，逐题修改工作流。 |
| 2026-07 · 首挂 | [MetaEvolve](paper-notes.md#teaching-llms-to-self-evolve-cultivating-core-meta-skills-with-reinforcement-learning) | 从静态代码池合成带历史/得分的改进上下文，以执行正确性×速度增量训练提案模型，再冻结模型进入演化搜索；直接训练编辑技能，部署时学习程序固定。 |
| 2026-07 · 首挂 | [RLSVR / SpyRL](paper-notes.md#from-rlvr-to-rlsvr-task-transformation-induces-self-verifiable-rewards-for-open-ended-llm-self-improvement) | 把开放输出质量转为信息不对称身份识别博弈，交替训练生成与检测策略。 |
| 2026-07-01 · arxiv_first_submission | [PMD](https://arxiv.org/abs/2607.01480) | PMD把学生跨训练批次积累的成功、失败和反馈组织为经验、洞见与行为记忆，用于训练时的条件自教师。当前学生重新采样轨迹，教师在同一学生prefix上提供reverse-KL监督，最终主评估使用无外部记忆的学生。 |
| 2026-08 · 首挂 | [ReASearch](paper-notes.md#the-optimizer-is-the-agent-reasoning-driven-search-across-prompts-programs-and-ml-workflows) | 把优化问题交给具Python/终端与持久lessons的通用agent，作为固定优化循环对照。 |
| 2026-08 · 首挂 | [HSI](paper-notes.md#hierarchical-self-improvement-a-framework-for-task-specific-evolvable-agent-harnesses) | 任务harness、evolver策略和meta-evolver分层；同一冻结模型分上下文修改任务代码及改进策略，meta-evolver执行模板作为固定外锚。 |
| 2026-08 · 首挂 | [Code-with-Image](paper-notes.md#self-evolving-code-with-image-reasoning) | 冻结视觉模型从失败代码轨迹形成短技能，观察反思停滞后升级到可执行反思，用构造真值试修中间算法；按probe搜索、验证投递，测试不参与。 |
| 2026-08 · 首挂 | [HELIX](paper-notes.md#helix-model-harness-co-evolution-for-recursive-self-improvement) | 用typed ports、源组件与recipe把harness组合明确化，保存干预身份和成败轨迹，生成可用于下一次模型更新的兄弟对照数据。 |
| 2026-08 · 首挂 | [EnvHarness](paper-notes.md#envharness-awakening-static-worlds-for-agent-learning) | 在环境接口上重塑初始状态、观察/动作合同和跨环境组合，以当前策略失败诊断构造课程；主自动管线用Stage/Contract，Chain为另行组合实验。 |
| 2026-08 · 首挂 | [Prime Agent](paper-notes.md#prime-agent-a-self-improving-rlm-harness) | 持久Python执行、异步子agent与版本化长期笔记/技能，使冻结模型在长任务中修改后续工作方式；基础提示保持不可变。 |
| 2026-08 · 首挂 | [Metaⁿ](paper-notes.md#metaⁿ-recursive-self-improvement-through-emergent-depth) | 固定元操作Ω反复读取跨任务执行轨迹和既有层代码，生成策略前处理函数及可调用辅助库；层间上下文条件化与层链档案搜索累积改进，演化对象是代码层栈与输入历史。 |
| 2026-08 · 首挂 | [KBevo](paper-notes.md#co-evolving-structured-knowledge-and-reasoning-in-language-models) | 单策略共训外部三元组构建与检索推理，以问答奖励回传知识结构效用。 |
| 2026-08 · 首挂 | [S3Gym](paper-notes.md#s3gym-can-llms-turn-self-testing-and-self-judging-into-self-improvement) | 以七游戏分离宽松探索、严格评价和自判，比较原轨迹、摘要记忆与参数训练能否将反馈转成后续策略。 |
| 2026-09 · formal_publication_month | [MEMOPILOT](https://proceedings.mlr.press/v306/cai26b.html) | Gθ读取上一局轨迹与既有记忆，生成新belief/策略指导下一局。multi-turn GRPO把下一局回报作为最近记忆更新的one-step代理；按turn中心化、不除std，并对记忆token聚合。 |
| 2026-09 · formal_publication_month | [PathWise](https://proceedings.mlr.press/v306/gungordu26a.html) | Policy提出父集合及自然语言推导κ，world-model生成候选heuristic；在D上执行评价后选best写图，两critic按行动收益与best/worst对照生成routed reflections。叶优先更新下一population。 |
| 2026-09 · proceedings_publication | [H-EPM](https://proceedings.mlr.press/v306/li26bn.html) | H-EPM 将成功轨迹中的工具转移写入有向图；边保存工具间的程序权重与可选的情境摘要。同一转移可累积多个状态摘要，避免只检索整条轨迹。 |
| 2026-09 · proceedings_publication | [Skill-Pro](https://proceedings.mlr.press/v306/mi26d.html) | Skill-Pro 学习持久自然语言技能池，每项技能由激活条件、执行程序与终止条件构成；LLM 参数与技能选择器固定。 |
| 2026-09 · proceedings_publication | [Anchored Self-Play](https://proceedings.mlr.press/v306/choi26f.html) | Anchored Self-Play 用共享参数的 generator/fixer 联合学习代码错误生成与修复，当前 fixer 的通过率驱动后续错误难度，锚定机制约束合成错误分布。 |
| 2026-09 · proceedings_publication | [OCNR](https://proceedings.mlr.press/v306/lee26ay.html) | OCNR 以求解器表征中的 Seen Detector 原型记录跨轮已训练支持，给出题器奖励1-SEEN，防止重复问题导致迭代退化。 |
| 2026-09 · proceedings_publication | [TSGD](https://proceedings.mlr.press/v306/li26bo.html) | TSGD 将容量受限的条件—策略经验库Φ作为冻结LLM的外部学习变量；失败触发ADD/EDIT/DELETE文本梯度，后续问题检索修订后的规则。 |
| 2026-09 · proceedings_publication | [NSI](https://proceedings.mlr.press/v306/shao26i.html) | NSI 将轨迹升格为持久神经符号技能图：LLM将观察落到谓词，符号解释器通过变量绑定、条件分支、循环及动作节点执行；技能库可在线修补。 |
| 2026-09 · proceedings_publication | [JitRL](https://proceedings.mlr.press/v306/li26cv.html) | JitRL把已完成轨迹写成抽象状态/动作/折扣回报三元组，近邻估计动作价值和优势，并以z′=z+βÂ调整冻结模型候选logit。 |
| 2026-09 · proceedings_publication | [ExpWeaver](https://proceedings.mlr.press/v306/feng26i.html) | ExpWeaver 将成功/失败经验摘要编码为同一LLM末token隐向量；每生成步检索Top-K经验、门控融合隐状态，GRPO共同学习策略及经验模块。 ExpWeaver将经验摘要编码为LLM末层向量，逐解码步检索并经集合聚合与门控残差融合，使经验检索通过隐藏状态进入生成和候选排序。 |
| 2026-09 · proceedings_publication | [Subtask Memory](https://proceedings.mlr.press/v306/shen26ad.html) | 子任务记忆以功能类别与当前局部意图索引可迁移经验，类别过滤后Top1检索，避免全局问题相似但阶段不匹配。 |
| 2026-09 · 首挂 | [RingMoClaw](paper-notes.md#ringmoclaw-an-experience-inspired-multi-agent-framework-for-self-evolving-research-in-remote-sensing) | 科研执行链与异族Critic分工，用外部文献和内部试验双流经验指导模型结构/数据/训练策略搜索；系统提示、审查角色与外层管线固定。 |
| 2026-09 · 首挂 | [CHIME](paper-notes.md#chime-credit-aware-hierarchical-memory-evolution-for-long-horizon-agentic-planning) | 先将结果归给规划/执行/两者/外部，再定向更新双记忆的内容及价值，以减轻最终成败的错误信用分配。 |
| 2026-09 · 首挂 | [SE-GoS](paper-notes.md#se-gos-self-evolving-graph-of-skills-for-skill-library-at-scale) | 离线从执行轨迹更新技能图拓扑、入边权重与图内检索描述，源技能包和检索算法保持固定。 |
| 2026-09 · 首挂 | [EvoRS](paper-notes.md#evors-on-policy-self-evolution-of-reward-systems-for-open-ended-reinforcement-learning) | 奖励系统写为评分准则与组合的DAG，每五步GRPO利用当前策略响应及节点奖励轨迹修改；独立设计模型保持固定，更新间奖励图冻结。 |
| 2026-09 · 首挂 | [Dream-RSI](paper-notes.md#dream-rsi-recursive-self-improvement-through-evolving-worlds) | 将历史发现树作为受限回放世界，离线选择探索策略代码，再部署在线积累新树；模型和评价器固定。 |
| 2026-09 · 首挂 | [ScienceBuddy](paper-notes.md#sciencebuddy-recursive-in-recursive-self-improvement-for-interactive-scientific-agents) | 交替固定模型改指令/技能、固定harness做RL，以科学任务及受限模拟反馈演示模型与工作程序的耦合改进。 |
| 2026-09 · 首挂 | [RRSI](paper-notes.md#rrsi-regularized-recursive-self-improvement-of-agent-harnesses) | 以退火编辑预算、历史证据和泄漏筛查约束harness搜索，并按噪声与费用接受修改、修剪低效组件。 |
| 2026-09 · 首挂 | [EvoPathBench](paper-notes.md#beyond-endpoint-performance-process-level-evaluation-of-self-evolving-agents) | 在积累、干扰、规则反转三种流中冻结六个artifact检查点，隐藏探针测近分布/转移、保留与规则改写，并以state-off和不学习基线区分状态效应和背景波动。 |
| 2026-09 · 首挂 | [AIDE²](paper-notes.md#recursive-self-improvement-of-ai-research-agents) | 外层改写研究agent代码，内层以固定美元预算优化科研任务；私有任务成绩用于外层选优。 |
| 2026-09 · 首挂 | [SPADE](paper-notes.md#self-play-pretraining-with-zero-data) | 两个独立参数、随机初始化的Transformer分别生成可执行程序和学习其输出字节；用学习梯度与历史参数变化的对齐奖励改进生成课程。 |
| 2026-09 · 首挂 | [COEVO](paper-notes.md#coevo-co-evolving-context-and-parameters-for-recursive-self-improvement) | 按策略熵和提示注意力状态改策略脚手架，再由新上下文产生下一段在线RL经验，固定任务/奖励/优化器。 |
| 2026-09 · 首挂 | [RSI-Master](paper-notes.md#rsi-master-structuring-experiments-to-guide-autonomous-model-improvement) | Experiment OS约束实验动作并保留checkpoint谱系，Main/Worker/Reviewer研究DAG根据证据分支和重定向训练探索。 |
| 2026-09 · 首挂 | [OPT-Zero](paper-notes.md#learning-to-optimize-through-solver-grounded-self-play) | 共享策略交替提出和求解优化建模题，外部优化器给可行/有界/最优值和代码反馈，按当前solver难度边界调整结构奖励及课程缓冲。 |
| 2026-09 · 首挂 | [Gödel Forest](paper-notes.md#gödel-forest-balancing-search-depth-and-breadth-for-data-centric-recursive-self-improvement) | 持久数据策略搜索树共享精炼成功/失败经验，各候选由相同基座重新训练，兼顾搜索深度与广度。 |
| 2026-09 · 首挂 | [SelfSearch](paper-notes.md#selfsearch-reward-free-search-for-self-improving-agents) | agent读先前自修改记录，改自身仓库后由后代执行下一次修改；两条定性方向谱系共享上一代记录，搜索不访问下游基准。 |
| 2026-09 · 首挂 | [MILO](paper-notes.md#milo-automated-harness-discovery-via-orchestrated-multi-agent-evolution) | 保留接受与拒绝修改的岛屿谱系，由agent多步变异；停滞时orchestrator重派变异器、嫁接、分岛或调整课程。 |
| 2026-09 · 首挂 | [Multi-Task Self-Evolving Harnesses](paper-notes.md#multi-task-self-evolving-harnesses-with-the-agent-as-its-own-optimizer) | 同一冻结模型在同一harness先执行多域题、再读完整记录直接编辑自身harness，接续新域时混入旧成功锚。 |
| 2026-09 · 首挂 | [ReSAIL](paper-notes.md#resail-mitigating-collapse-in-iterative-agent-self-distillation) | 按有无特权信息的预测JSD选步骤，按轨迹均衡损失，并以学生到冻结教师的特权视图KL保留下一代教师能力。 |
| 2026-09 · 首挂 | [ScholarEvolve](paper-notes.md#learning-from-research-toward-lifelong-agent-harness-evolution) | 从失败提炼能力缺口，按论文机制主题探索五模块变异，并以完整程序验证模块交叉组合。 |
| 2026-09-29 · formal_publication_day | [SE-GA](https://proceedings.mlr.press/v306/jin26m.html) | TTME检索三层记忆，经验按文本intent与视觉相似度融合；在线新轨迹入库，失败前缀若满足替代goal经核验重标。MASE先memory-awareSFT再token-ratioGRPO，层级格式/action/参数奖励，clip上界按训练进度cosine衰减。 |
| 2026-09-29 · formal_publication_day | [ASRO](https://proceedings.mlr.press/v306/ke26b.html) | 将heuristic与实例生成程序视作零和双方，solver最小化reference gap、generator最大化；解restrictedgame后，LLM近似BR分别扩张双方，再更新payoff与课程分布。 |
| 2026-09-29 · formal_publication_day | [Task-centric self-improvement theory](https://proceedings.mlr.press/v306/liu26ab.html) | 当前πθ生成答案，reward≥τ筛选，再对接受分布经验MLE。有限样本界连接最小/平均接受率与样本数；easy-to-hard以有序难度task distributions比较固定mixture。 |
| 2026-09-29 · formal_publication_day | [Agent0-VL](https://proceedings.mlr.press/v306/liu26fa.html) | Solver工具推理，Verifier产score[−1,1]/confidence[0,1]/critique并可重调工具；置信低时repair。过程reward结合工具证据、score×confidence及跨角色KL，汇合outcome/repaircost后GRPO更新统一policy。 |
| 2026-09-29 · formal_publication_day | [CoNL](https://proceedings.mlr.press/v306/sui26a.html) | 4agent四轮proposal→blindpairwiserank/critique→revision→finalrank；BT聚合前后评分。rdiag奖励被批评者正向peer-score变化，另加solutionquality与majorityalignment；initialrankingtoken零奖励mask，按segment训练统一policy。 |
| 2026-09-29 · formal_publication_day | [SEAgent](https://proceedings.mlr.press/v306/sun26w.html) | WSM按整段截图轨迹判动作/描述状态变化；Qwen2.5-72B curriculum将Up/Ip/结果Jp/变化Cp更新成Up+1与新任务。actor用正确步GRPO及所谓adversarialimitation处理失败，再用于下一phase。 |
| 2026-09-29 · formal_publication_day | [PSV-VERUS](https://proceedings.mlr.press/v306/wilf26a.html) | solver对每spec采10解并用Verus核implementation+proof，最多留1个verified解作RFT；按当前passrate分easy/medium/hard/impossible，以12例刷新proposer生成新spec，加到旧池。 |
| 2026-09-29 · formal_publication_day | [RSIR](https://proceedings.mlr.press/v306/zhang26gf.html) | 当前推荐器从真实历史前缀产生合成item序列；历史/全局候选混合top-k探索，用当前模型对目标尾段item的rank≤τ保真检查，不满足即停止。通过去重/最短长度筛选后并入D_k，再训练后继模型。 |
| 2026-09-29 · formal_publication_day | [Faithful Self-Evolvers](https://proceedings.mlr.press/v306/zhao26aw.html) | 对真实experience-driven系统的raw/condensed记忆做受控干预，区分移除整个section与只清空语义但保留格式。raw用Empty/Shuffle/Irrelevant；condensed用Empty/Corrupt/Irrelevant/Filler。 |
| 2026-09-29 · formal_publication_day | [Agentic Proposing](https://proceedings.mlr.press/v306/jiao26f.html) | 把问题合成建模为Draft–Check–Refine–Finalize的POMDP，组合带意图/构造方法/难度效应/工具提示的原子技能。MGPO联合终局有效性/难度与阶段过程奖励，组中心化权重经非对称sech²门控后做token归一加权似然训练；可反思并删除本题不合适的活跃技能。 MGPO持续更新proposer参数；按技能类别保存EMA熟练度m，下一轮以1/(mc+ε)采样，反馈改变合成课程。外部prober不更新参数：每500题更新mastery vector，稳定准确率低于30%时切到更强固定prober；下游solver另行训练。 |
| 2026-09-29 · formal_publication_day | [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) | 将并行团队中间步骤保存为(summary,raw output)键值对，orchestrator先看key、需要时才取value。可学习controller把问题/已存summary/当前input-summary-output的冻结embedding经线性投影输入Qwen3-0.6B，仅发YES/NO决定准入；任务反馈与实际使用情况共同训练该经验写入/传递函数。 跨训练任务持久更新controller θ的LoRA与projection；每epoch在当前θ下重新采样完整并行执行，学后θ用于独立test/GAIA输入。shared memory bank明确每任务临时建立，只在该输入的teams间共享；不是跨输入事实库持续增长。 |
| 2026-09-29 · formal_publication_day | [OWPO](https://proceedings.mlr.press/v306/yang26ay.html) | 固定verifier决定advantage At方向；reference在当前student轨迹上的逐token概率形成δt=sgn(At)log(πθ/πref)。权重wt=sg[clip(exp(-δt),εlow,εhigh)]乘PPO/DAPO surrogate：落后reference的方向放大梯度、超前方向缩小。πold仅另用于importance ratio，不与reference混同。 每stage把AIME24选出的最佳策略checkpoint冻为下一stage reference，学后行为概率改变下轮inferior/superior分类及token梯度幅度。原始算法也写每K步refresh；§5.3实测以stage最佳checkpoint做hard-swap。 |
| 2026-09-29 · formal_publication_day | [HSIR](https://proceedings.mlr.press/v306/zhong26c.html) | VeriExit在最终失败的推理中匹配已出现的正确答案，截掉其后过度推理并插入退出提示，再采样答案以挽救难题；InDiv用当前模型中间层隐藏表征的谱/attention加权得分过滤重复推理。正确简洁轨迹用于下一轮SFT，正确/错误偏好用于DPO；H-GRPO另把InDiv作为reward。 Qwen2.5模型按当前Mt-1重新生成/筛选轨迹，训练出Mt并继续三轮；当前模型的隐藏表征也改变下一轮InDiv信号。其他骨干因预算只做一轮，不能对其声称多轮改进。 |
| 2026-10 · conference_month | [MSCE](https://aclanthology.org/2026.findings-emnlp.1637/) | 将证据trace、跨episode策略及环境认知分层，经支持、启发式增益和稳定门槛后晶化为带来源、边界和可靠度的技能；冻结基座，以反思加终局反馈回填值并维护生命周期。 |
| 2026-10 · conference_month | [PROACTAGENT](https://aclanthology.org/2026.findings-emnlp.775/) | 把检索作为策略动作，并将事实/情境、成功/失败/比较技能分五库；从相同前缀生成局部不检索续跑，以奖励差和步数差训练何时检索，同时更新策略及经验库。 |
| 2026-10 · conference_month | [D2Skill](https://aclanthology.org/2026.emnlp-main.491/) | 同任务同策略8条rollout分技能/基线两组，以组间成功差和轨迹相对基线回报更新任务/步骤技能效用，并加入GRPO奖励；失败反思、相似度/UCB排序与容量剪枝共同演化。 |
| 2026-10 · conference_month | [TAME](https://aclanthology.org/2026.emnlp-main.2100/) | 冻结模型，共享记忆按语义门控和历史效用检索；Evaluator依终局结果/轨迹估计每条记忆贡献，按贡献加权更新Q，并为成功策略或失败教训附可信度注记。 |
| 2026-10 · conference_month | [AdaC-GRPO](https://aclanthology.org/2026.findings-emnlp.2255/) | 四分位难度×4/6/9阶；在[.3,.8] ZPD内选正确率最高组，未入窗则回退巩固。精确整盘正确＋格式奖励；课程只用答案准确率，不把格式分当能力。 |
| 2026-10 · first_manuscript | [SpecForge](https://neurips.cc/virtual/2026/poster/148372) | 冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。 |
| 2026-10 · official_publication_month | [OPD-Evolver](https://aclanthology.org/2026.findings-emnlp.832/) | 把记忆选择、执行、写入、维护四种决策统一为学生轨迹上的特权后见自蒸馏；快速循环只更新经验库，慢循环把结果校准的记忆反馈写入模型参数。 |
| 2026-10 · official_publication_month | [CE-GAD](https://aclanthology.org/2026.findings-emnlp.843/) | 对黑盒教师的on-policy对抗蒸馏分配动态计算：轻量判别器、按状态跳过更新和学生稳定性控制共同使用。 |
| 2026-10 · official_publication_month | [SGCD](https://aclanthology.org/2026.findings-emnlp.1566/) | SGCD从当前学生真实到达的偏轨GUI状态收集技能条件成功续段，混合普通成功与专家轨迹作跨轮SFT；更新策略改变下一轮失败状态、技能和训练数据。 |
| 2026-10 · proceedings_month | [HASP](https://aclanthology.org/2026.emnlp-main.2086/) | PF以should_activate/intervene接口检查状态及拟议动作，改写动作或注入上下文。系统记录干预时机、动作、正确性和结果，支持加权SFT、拒绝采样及OPD；程序库候选先过可执行检查，再由教师按多维准则审核和修订。PF-only与教师辅助选择分开。 |
| 2026-10 · 发表 | [Evo-Harness](paper-notes.md#evo-harness-context-to-harness-skill-compilation-for-self-evolving-agents) | 冻结求解器，从单次失败上下文反思出候选，批次后ADD/MERGE/REVISE/SKIP编译为跨任务及主题指导。 |
| 2026-10 · 首挂 | [Inherit-MAS](paper-notes.md#inherit-mas-test-time-evolution-of-multi-agent-systems-through-workflow-and-execution-inheritance) | 继承最近完成工作流的有用节点，对保留图应用一次合法编辑；仅完整请求和执行上下文精确匹配时复用只读节点结果。 |
| 2026-10 · 首挂 | [VERSE](paper-notes.md#verse-verified-self-evolving-optimizer-for-agent-harnesses) | 执行验证、失败回放和步骤扰动帮助修改任务harness，同时允许优化器修改自身提示、工具和技能。 |
| 2026-10 · 首挂 | [CISE](paper-notes.md#reliable-self-evolution-with-imperfect-proxy-rewards) | 用历史数据校准代理奖励区间，把整个区间处于可行域作为候选接受条件；演化中更新假设/校准基函数，不在每步取得昂贵真奖励。 |
| 2026-10 · 首挂 | [R-Quest](paper-notes.md#questioning-the-questions-sustaining-self-evolution-in-reasoning-models) | 用有效性初始化与冻结基座的新颖性判断，交替训练出题器和解题器，抑制自生成问题的无效与重复。 |
| 2026-10 · 首挂 | [EVISKILL](paper-notes.md#eviskill-grounding-skill-evolution-in-replayable-evidence) | 保存编辑与触发区间的证据卡，局部重放检查行为；全局拒绝后暂存局部支持修改，继续用新证据修订。 |
| 2026-10 · 首挂 | [MESH-Harness](paper-notes.md#mesh-harness-self-improving-agent-harnesses-via-bandit-guided-compositional-evolution) | 按固定功能槽组合模块，用共享线性bandit与协方差指导整配置选择，执行轨迹驱动模块池刷新。 |
| 2026-10 · 首挂 | [RLDISCOVER](paper-notes.md#rldiscover-llm-driven-co-evolution-of-reinforcement-learning-algorithms) | 以分解函数搜索和多保真筛选发现RL算法，再以整程序变异合并组件。 |
| 2026-10 · 首挂 | [RSI-Forge](paper-notes.md#rsi-forge-from-research-papers-to-environments-for-recursive-self-improvement) | 作者、独立上下文审查者与复现者把论文转成可执行环境，独立复现优于初始方案才纳入，并以封存测试评分。 |
| 2026-10 · 首挂 | [MASS](paper-notes.md#recursive-self-improvement-through-multi-agent-self-supervision) | 同一模型搜索、执行并自评多agent工作流，再SFT吸收轨迹；新权重用于下一代全部角色。 |
| 2026-10 · 首挂 | [Double Ratchet](paper-notes.md#who-verifies-the-verifier-co-evolving-inspectable-graders-with-self-improving-agents) | 把验证器写成可检查的缺陷探测器逻辑表达式，以十项参考锚和未标注共识选组合，再交替驱动技能演化；直接测试下游分数能否认证验证器。 |
| 2026-10 · 首挂 | [Harness²](paper-notes.md#harness2-recursive-agent-harnessing-for-an-open-world) | 任务内Propose–Probe–Compose对比harness执行，任务后保留采纳代码及改进经验，指导下一任务的提案与组合。 |
| 2026-10 · 首挂 | [SEPM](paper-notes.md#sepm-self-evolving-procedural-memory-grounded-in-task-graphs-for-multi-agent-collaboration) | 以带先决条件的任务图贯通团队黑板、执行对齐与跨任务程序记忆，候选经记录试验才晋升版本。 |
| 2026-10 · 首挂 | [UCoE](paper-notes.md#verifier-harness-co-evolution-for-training-free-self-improvement-on-open-ended-tasks) | 验证程序的准则/组合与持久procedural memory一起演化，用单属性破坏对比检验最弱家族区分能力，再指导当前回应一次修订及后续经验写入。 |
| 2026-10 · 首挂 | [AGORA](paper-notes.md#evolve-together-fall-into-place-how-social-scaffolding-shapes-self-evolving-multi-agent-systems) | 交叉改变弱/强模型组成与协作、从众、竞争结构，研究个体技能、伙伴备忘与团队权限如何共同塑造演化。 |
| 2026-10 · 首挂 | [MetaShare](paper-notes.md#metashare-failure-aware-collective-self-improvement-for-open-ended-agents) | 把自修改写成含正负增量的机制记录，跨源父节点检索成功与失败，类型多样化和任务盲审计指导后续修改。 |
| 2026-10 · 首挂 | [Recursia](paper-notes.md#learning-to-compose-recursive-self-improvement-of-shared-executable-stacks-for-zero-shot-long-horizon-robot-manipulation) | 把工具、带执行契约的技能、交接和验证器作为共享代码栈，源任务定位首次违反的前提，再以机制测试及成对回归门控修复。 |
| 2026-10 · 首挂 | [HarnessPro](paper-notes.md#harnesspro-recursive-harness-self-improvement-with-pareto-optimization-for-performance-cost-trade-offs) | 从任务描述和初始轨迹自造测试、诊断失败与费用，递归改harness并保留Lite/Medium/Heavy Pareto候选；搜索不取官方答案，但生成测试仍是代理。 |
| 2026-10 · 首挂 | [HarnessMinusMinus](paper-notes.md#harnessminusminus-a-technical-report-on-efficient-agent-harnesses) | 用可执行决策图、收据条件守卫和回调替换减少重复模型调用；RSI专节与附录提供人工演化序列及自主候选全拒绝的对照，作为评价/成本研究收录。 |
| 2026-10 · 首挂 | [RSI-Opt](paper-notes.md#rsi-opt-recursive-self-improvement-optimizer-agents-for-model-training) | 跨训练run积累优化agent的playbook/代码库/决策日程，再在每run内自适应优化器程序。 |
| 2026-10 · 首挂 | [MORE](paper-notes.md#more-mode-optimized-reasoning-with-self-adaptive-effort-for-self-evolving-agents) | 先监督初始化直接/短链/长链/代码四模式，再在自产可验证任务上联合优化模式、作答和预算状态，难度/模式带随rollout结果更新；外层优化算法固定。 |
| 2026-10 · 首挂 | [CoEvolve](paper-notes.md#coevolve-counterfactual-guided-co-evolution-of-memory-and-collaboration-in-multi-agent-systems) | 共同演化串并行协作技能与执行器记忆，用反事实删角色续跑和延迟使用反馈修订。 |
| 2026-10 · 首挂 | [EvolveMAS](paper-notes.md#evolvemas-a-unified-self-evolution-framework-for-decentralized-multi-agent-systems) | 每个主agent配独立MemoryAgent，回合内更新结构记忆，回合后按任务结果提炼交互策略与伙伴画像，模型不训练。 |
| 2026-10 · 首挂 | [Skill∞](paper-notes.md#skillinfty-recursive-self-improvement-for-agent-skill-optimization) | 把技能优化程序写为可改meta-skill，用技能优化任务的收益评价它，再跨任务复用；评分器不可改。 |
| 2026-10 · 首挂 | [EvoTeam](paper-notes.md#evoteam-multi-agent-collaboration-via-evolving-teams) | 按任务选择或新建团队，交互规则限团队复用，个体技能跨团队共享；三层反思分别更新队伍、规则和技能。 |
| 2026-10 · 首挂 | [CLR-Bench](paper-notes.md#more-rules-longer-lists-benchmarking-self-evolving-agents-on-a-hidden-rule-curriculum) | 隐藏类别课程区分把例外写成长清单与从反馈归纳规则：练习可靠记住成员通过，测试要求排除未见成员且保留相似非成员。 |
| 2026-10 · 首挂 | [Exo](paper-notes.md#exo-an-architecture-for-self-improving-systems-at-runtime) | 运行中的agent可改executor及其自改策略，保护层只管追加历史、版本化持久状态与独立激活权限，让任务继续时切换策略而不擦除执行证据。 |
| 2026-10 · 首挂 | [Temperature, Not Knowledge](paper-notes.md#temperature-not-knowledge-what-recursive-self-training-and-its-remedies-do-to-a-language-models-confidence) | 把递归自训练的置信温度漂移与答案判别能力分开，诊断重复拟合、截断采样与不同补救措施。 |
| 2026-10-07 · recorded_first_submission | [SkillForge](https://arxiv.org/abs/2610.09832) | 预退役筛选同时改变SFT轨迹与种子库；随后GRPO和trial/active/stable/retired四态库联合演化，以累计episode成功率、使用门槛、降级/退役和教师变异管理技能。 |
| 2026-10-27 · arxiv_first_submission | [EAT](https://neurips.cc/virtual/2026/poster/153181) | supervisor从失败/成功和停滞诊断中重设计T=(roles,coordination,knowledge management)，创造角色/隔离分支/知识整合约束；团队执行生成下一轮meta优化证据。 |
| 2026-11 · 首挂 | [RSI-Env](paper-notes.md#rsi-env-an-open-ended-environment-for-recursive-self-improvement-of-agents) | 环境版本化模型、harness与持久研究状态；Self把被接纳的目标agent变为下一轮Improver，Teacher由固定外部强模型修改目标。 |
| 2026-11 · 首挂 | [OMCE](paper-notes.md#evolving-memory-learning-to-meta-control-test-time-adaptation-for-experience-augmented-llm-agents) | 把是否读经验、读episode或原则、是否先蒸馏原则交给九维状态的contextual bandit，任务反馈同时更新经验与线性路由控制，冻结LLM。 |
| 2026-11 · 首挂 | [SelfImprove-Bench](paper-notes.md#selfimprove-bench-evaluating-generalization-in-self-improving-agents) | 程序生成游戏实例，把同题回放、同难度未见实例、更难实例、同类新游戏、跨能力游戏分为G0—G4，并分析修改究竟落在任务还是改进过程。 |
| 2026-11 · 首挂 | [MixUA](paper-notes.md#who-remembers-what-multi-granularity-memory-extraction-for-multi-user-multi-agent-interaction) | 按PAIR/USER/AGENT/GLOBAL受众范围存取可复用与受保护经验，并做重新定域、合并和周期审查。 |
| 2026-11 · 首挂 | [TRUST](paper-notes.md#trustworthy-recursive-self-improvement-with-statistical-guarantees) | 把候选接受写成跨轮在线多重检验，以序贯e值和验证样本重用修正控制错误接受比例；固定LLM在当前轮验证前分配检验预算，算法与提案器不自改。 |
| 2026-11 · 首挂 | [SIM](paper-notes.md#self-improvement-memory-enables-continual-recursive-self-improvement) | 给固定harness优化器保存根因、编辑理由、预期/实测结果和来源，在兼容任务/模型改变后沿同一源harness继续修改，而非只移交harness代码。 |
| 2026-11 · 首挂 | [ELITE](paper-notes.md#evaluation-free-recursive-self-improvement-for-coding-agents) | 同父代独立实现多种改动，再读实现协调互补/冲突机制，重实现为单一后代；演化中不读取下游任务结果，编译/导入/接口和smoke检查只验有效性。 |
| 2026-11 · 首挂 | [Modular Gated Harnesses](paper-notes.md#harnesses-that-improve-themselves-a-unifying-framework-for-self-improving-agent-harnesses) | 四组件/四阶段架构归纳配合小规模原始实验：逐模块改代码，运行覆盖、验证不退与token上限决定接受，比较提示反思和整harness重写。 |
| 2026-11 · 首挂 | [FinEvo](paper-notes.md#finevo-recursive-self-improvement-for-long-horizon-financial-modeling) | 同一模型分上下文清理财务工作簿、出题、解题及审题；成功促加难、失败先排查题目缺陷，再用固定可执行奖励训练。 |
| 2026-11 · 首挂 | [Search-RSI](paper-notes.md#search-rsi-expanding-search-worlds-along-multimodal-agents-capability-frontier) | 由当前策略诊断跳数/关系稀有度/干扰密度前沿，任务与证据先暂存再同步提交，按探测结果路由RL或带特权提示的自示范。 |
| 2026-11 · 首挂 | [CoEvoBench](paper-notes.md#coevobench-can-llms-drive-recursive-co-evolution-of-agentic-systems) | 将权重与harness作为共同研究对象，测试改进后的系统能否继续产生有效递归反馈。 |
| 2026-11 · 首挂 | [SELFWRITE](paper-notes.md#recursive-self-editing-llms-program-their-own-weight-edits-for-self-improvement) | 当前模型以白盒工具编写低秩权重编辑，合并后由编辑后的模型继续提出下一次修改。 |
| 2026-11 · 首挂 | [Self-Upgrading Embodied Agents](paper-notes.md#self-upgrading-embodied-agents) | 冻结外层夜间协议，让具身语言agent读取自身权重/隐状态，并通过CPU Python直接写参数；最终保留一处由隐状态方向构成的秩一变换，无反向传播。 |
| 2026-11 · 首挂 | [RoboEvo²](paper-notes.md#roboevo2-recursive-robot-self-improvement-via-harness-policy-co-evolution) | 策略失败驱动代码、示范辅助及代码+策略三路修复，成功纠正反向蒸馏到策略；成对偏好只用相同初态的成败续段。 |
| 2026-11 · 首挂 | [GroundedRSI](paper-notes.md#grounded-recursive-self-improvement-of-robot-agents) | 冻结模型只改规则/测量事实，静态门控与成对验证决定继承；元层可改提案方法文本，保护评价集和接受规则。 |
| 2026-11 · 首挂 | [PRISM](paper-notes.md#prism-a-personalized-dual-memory-self-evolving-framework) | 把用户图记忆和agent程序/经验记忆结合，以TIL价值筛池，再用反馈奖励训练本地策略，作为有限记忆—策略适应对照。 |
| 2026-11-07 · recorded_first_submission | [REINS](https://arxiv.org/abs/2611.10748) | 在驾驶战术层学习先验约束动态模型，将LLM知识校准为Neo4j规则；在线检索、动作评分和模型rollout验证，规则缺失时异步提议并验证新规则，模型参数不更新。 |
| 2026-12 · conference_month | [GeoX](https://nips.cc/virtual/2026/poster/154006) | 程序/参数/输出组成题目，遮去不同部分形成溯因、演绎、归纳；归纳用3个可见/3个保留I/O检查。执行器为SegEarth-OV3＋确定性空间原语；中间mask与执行数值不回传给策略。实际优化器为Task-Relative REINFORCE++，非GRPO。 |
| 2026-12 · read_revision | [MAGE](https://neurips.cc/virtual/2026/poster/150998) | 冻结执行模型，把跨轮学习写入能力/任务/经验/环境四子图。经验双索引分别保存强指导模型写出的失败纠正与学习者自身已答对的完整推理轨迹；前一轮正确轨迹成为下一轮的示范。六角色智能体通过同一正确性奖励流更新图、任务搜索 bandit 与技能路由 bandit。 |
| 2026-12 · 首挂 | [Waiting for Gödel](paper-notes.md#waiting-for-godel-do-self-improving-agents-improve-at-improving) | 把agent区分为editor和target，让初始/演化editor在相同目标、预算、评估历史上交叉编辑，直接测“改进别人”的能力而非只看自身任务最高分。 |
