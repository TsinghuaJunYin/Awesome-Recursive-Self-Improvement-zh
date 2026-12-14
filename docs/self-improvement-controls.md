# 联合改进、持久经验与失效检验

[目录](../README.md) · [数据与协议](dataset-protocols.md) · [机制比较](mechanism-comparison.md)

## 明确每轮留下的对象

模型参数、生成问题池、可执行启发式、语义规格和外部经验分别承载改进。比较时逐项写出更新对象、反馈来源、下一轮读到的状态及固定规则。优化程序自身更新与固定程序推动策略或经验更新具有不同机制，采用相应的重置与冻结实验检验。

StepORLM联合更新解题策略与生成式过程监督；AC/DC同时维护任务与专家能力档案；SSP把新提问与求解反馈接成在线自博弈。PSV每轮从同一θ0重新训练solver，保留扩张的specification/data池及proposer上下文，持久状态因而与连续保留solver权重的方案不同。报告整轮生成、筛选、验证与重训预算，覆盖率指标与best-of-N准确率分别解释。

## 对齐改进反馈与独立评价

可靠验证器、回测、同源peer评分和任务成功率提供不同权限的反馈。AlphaAgentEvo在目标期获取的回测结果属于适应反馈；CoNL的同源互评可以随共享策略改变，peer-score增益仍需独立任务判定。ReVeal的历史CTRL引用期与主测LiveCodeBench v6时期分别记录。按验证或测试结果挑选checkpoint、任务流顺序与独立重训seed采用不同统计单位。

## 让经验管理成为可测对象

EMPO²、MIRA、MemoPilot和SE-GA分别通过混合同/离策略训练、图状态与优势反馈、记忆策略训练或经验库维护改进后续行动。Auto-Dreamer进一步在部署会话间组织离线记忆整合。比较冻结executor与冻结curator、替换初始经验和重置后续状态，分开记录召回、写入、合并、反思与部署费用。MemoPilot的可用固定版本资源仅含README，不能据此声称取得方法实现。

## 把安全变化与经验语义依赖分别测量

Misevolve对持续参数、记忆、工具和workflow演化的安全变化做不同协议评价；人工静态记忆注入、实际100轮动态反馈和最终workflow筛选分列。RR从99.4%到54.4%是45.0个百分点下降，与ASR从0.6%到20.6%的事件分母分别解释。Faithfulness直接比较移除经验段落、保留格式但破坏语义以及保留无关文本，检验性能对经验内容的条件依赖；段落存在带来的收益与正确使用其语义的收益需要不同对照。该读版的13/10个backbone表述冲突保留。

## 逐篇方法、实验与资源

## StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf) · [Code](https://github.com/0xzhouchenyu/StepORLM)

作者：Chenyu Zhou; Tianyi Xu; Jianghao Lin; Dongdong Ge

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-0bcfb525c8f8f07ae10a93d0b2a40e00

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html)

**方法重点**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。 更新后的策略改变后续候选轨迹，更新后的GenPRM改变后续偏好选择和训练权重；两者共同生成下一轮监督。

**机制**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

**任务、设置与指标**：50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

**重点结果**：表2基础策略平均81.4%，最终GenPRM推理选择85.6%；后者使用k=4预算，按序取首条通过过程验证的样本，否则取最后一条。两种设置分开解释。

**训练与搜索预算**：50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

**消融与控制**：表3完整81.4%，无SFT64.6%，无自演化76.4%，冻结GenPRM77.7%，标准DPO替代W-DPO78.0%。

**持续改进对象**：策略模型与GenPRM参数在三轮自演化中继承；每轮用当前策略在困难题子集重新生成轨迹。

**内环**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

**跨轮反馈与外层边界**：困难题来源、求解器、筛选规则与优化器固定；持续变化的是产生候选与过程监督的两个模型。求解器结果一致性筛选不单独保证每个过程标签正确。

**反馈与评价器**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

**评价权限**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

**验收规则**：外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

**总成本口径**：50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

**比较条件与限制**：普通/agent基线用Gurobi，StepORLM与ORLM用COPT，LLMOPT用Pyomo；部分未开源模型引用原论文成绩，清洗题集后可比性受限。IndustryOR跨轮非单调。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-0bcfb525c8f8f07ae10a93d0b2a40e00；正式出版日期精度：年。

**章节与结果表**：PDF pp. 5,6,7,9,10

困难题来源、求解器、筛选规则与优化器固定；持续变化的是产生候选与过程监督的两个模型。求解器结果一致性筛选不单独保证每个过程标签正确。

## Discovering Novel LLM Experts via Task-Capability Coevolution

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)

作者：Andrew Dai; Boris Meinardus; Ciaran Regan; Yingtao Tian; Yujin Tang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-449a016a6ce6fba3fe50d05482abf836

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html)

**方法重点**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。 模型能力改变任务适应类型与任务筛选；接受的新任务改变下一代模型的行为描述、质量/多样性选择与后续父代。

**机制**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

**任务、设置与指标**：至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

**重点结果**：表1相对Control平均Coverage增益N=3为2.45、N=8为2.04个百分点；表2Best-of-N对应0.99和1.05点。相对Big Model的Best-of-N均值为−3.89和−0.25点，优势不跨指标普遍成立。

**训练与搜索预算**：至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

**消融与控制**：种群规模、种子专家、同模型多次采样、大模型和GPT-4o参照分列；Coverage是至少一个模型正确，不等于可选出正确单答案。

**持续改进对象**：AC/DC维护活动模型档案、活动任务档案和历史/全局档案；模型skill vector记录在当前任务池上的成败。

**内环**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

**跨轮反馈与外层边界**：scientist/judge模型、交叉变异与DNS规则固定；模型权重种群与评测任务池共同演化，任务不只是最终静态测试集。

**反馈与评价器**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

**评价权限**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

**验收规则**：模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

**总成本口径**：至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

**比较条件与限制**：任务含自动生成Python评分函数，须经编译、反思、可解性和新颖性筛选；过滤无法独立认证每个题目。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-449a016a6ce6fba3fe50d05482abf836；正式出版日期精度：年。

**章节与结果表**：PDF pp. 3,4,5,6

scientist/judge模型、交叉变异与DNS规则固定；模型权重种群与评测任务池共同演化，任务不只是最终静态测试集。

## Search Self-Play: Pushing the Frontier of Agent Capability without Supervision

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf) · [Code](https://github.com/Qwen-Applications/SSP)

作者：Hongliang Lu; Yuhang Wen; Pengyu Cheng; Ruijin Ding; Jiaqi Guo; Haotian Xu; Chutian Wang; Haonan Chen; Xiaoxi Jiang; Guanjun Jiang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-6ac12f42db406e6be14d669884e73212

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html)

**方法重点**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。 更新后的proposer改变后续问题难度和证据轨迹，更新后的solver改变提问奖励及RAG门控；共同改变下一轮课程。

**机制**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

**任务、设置与指标**：七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

**重点结果**：主文报告Qwen2.5-7B-Base平均提升26.4点，TriviaQA提升40.4点；Instruct平均提升8.0点。各模型训练条件与judge Pass@1分列。

**训练与搜索预算**：七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

**消融与控制**：Solver-Only、Proposer-Only与共同更新分开；去RAG验证和加入不同噪声文档另测。固定proposer时solver回报可饱和而留出QA性能回落。

**持续改进对象**：共享LLM参数同时服务question proposer和solver，跨训练步更新。

**内环**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

**跨轮反馈与外层边界**：答案种子集、检索工具和外部Qwen2.5-32B判断器固定；无人工问题标签不表示没有答案种子或外部语义判断。

**反馈与评价器**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

**评价权限**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

**验收规则**：从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

**总成本口径**：七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

**比较条件与限制**：RAG检查仍由模型回答及外部语义judge完成，不是独立事实数据库证明；public训练答案种子、生成问题和测试QA的来源边界需保留。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**署名与版本**：出版索引与实际正文的完整有序署名形式分别保留。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-6ac12f42db406e6be14d669884e73212；正式出版日期精度：年。

**章节与结果表**：PDF pp. 4,5,6,7,8,9

答案种子集、检索工具和外部Qwen2.5-32B判断器固定；无人工问题标签不表示没有答案种子或外部语义判断。

## AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)

作者：Ziyi Tang; Xuexiong Yin; Weixin Chen; Zechuan Chen; Yongsen Zheng; Wenxuan Ye; Keze Wang; Liang Lin

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-741aab8b41a2987867acc9939ad50383

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html)

**方法重点**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。 更新后的策略改变下一批种子的候选、反思与回测轨迹；学习对象包括改进alpha的程序化策略，而不只是某个最终alpha。

**机制**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

**任务、设置与指标**：AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

**重点结果**：Alpha158的4B模型在两期Pass@5为0.725/0.994；VR均0.982。Pass@3/5按回合成功、VR按有效生成计；目标期仍提供回测反馈，区别于冻结alpha的前瞻收益测试。

**训练与搜索预算**：AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

**消融与控制**：图3对照ToolRL的IR、结构一致性及跨轮变异；阴影为±0.25×std，不是CI。

**持续改进对象**：跨种子轨迹训练并保留产生alpha改进步骤的LLM策略参数；轨迹内保留过去alpha、工具反馈及反思。

**内环**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

**跨轮反馈与外层边界**：种子分布、回测器和分层reward规则固定；测试时单种子的alpha和上下文仍可按目标市场回测反馈继续变化，跨部署种子的记忆不据此推断。

**反馈与评价器**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

**评价权限**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

**验收规则**：当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

**总成本口径**：AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

**比较条件与限制**：保留回测适应权限、市场期与种子留出边界；不由隐藏市场名称就推断无目标期反馈。式1相似度上界与实际一致性reward的>0.1下界文字不同，需随实现另核。

**实现入口范围**：作者代码入口未知。

**署名与版本**：出版索引与实际正文的完整有序署名形式分别保留。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-741aab8b41a2987867acc9939ad50383；正式出版日期精度：年。

**章节与结果表**：PDF pp. 3,4,5,7

种子分布、回测器和分层reward规则固定；测试时单种子的alpha和上下文仍可按目标市场回测反馈继续变化，跨部署种子的记忆不据此推断。

## CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf) · [Code](https://github.com/whxru/CALM)

作者：Ziyao Huang; Weiwei Wu; Kui Wu; Jianping Wang; Wei-Bin Lee

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-75ed738c083f8941cfc990245e4f6265

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html)

**方法重点**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。 改进的启发式与全局组件说明改变后续prompt；微调后的生成器改变候选分布。停滞collapse仅保留原始种子与当前最佳重启探索。

**机制**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

**任务、设置与指标**：Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

**重点结果**：OBP表1平均gap：本地CALM0.71%、EvoTune2.40%；GPT-4o-mini无GRPO的CALM0.82%、MCTS-AHD0.89%。不同backbone与是否训练同时变化，不能把两组差异都归单个组件。

**训练与搜索预算**：Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

**消融与控制**：主文消融GRPO、reward与collapse；API变体关闭GRPO、G=1，并设置OBP4000/其他2000轮。

**持续改进对象**：CALM保留本地LLM适配参数、启发式池、全局组件说明、最佳/原始种子及停滞计数。

**内环**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

**跨轮反馈与外层边界**：外部算子、评测器、collapse与reward函数固定；启发式内容和改进生成器共同更新，区别于固定LLM只搜索静态启发式。

**反馈与评价器**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

**评价权限**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

**验收规则**：池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

**独立重复单位**：主结果3次运行

**总成本口径**：Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

**比较条件与限制**：TSP训练64个50节点实例，测试各1000个50/100/200节点实例；部分问题为ACO框架，和逐步构造任务分开。评测调用、LLM查询与更新算力需分开预算。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**署名与版本**：出版索引与实际正文的完整有序署名形式分别保留。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-75ed738c083f8941cfc990245e4f6265；正式出版日期精度：年。

**章节与结果表**：PDF pp. 4,5,6,7,9

外部算子、评测器、collapse与reward函数固定；启发式内容和改进生成器共同更新，区别于固定LLM只搜索静态启发式。

## Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf) · [Code](https://github.com/MasterVito/SvS)

作者：Xiao Liang; Zhongzhi Li; Yeyun Gong; Yelong Shen; Ying Nian Wu; Zhijiang Guo; Weizhu Chen

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-805cd624d38e39ca061e8fd431e20825

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html)

**方法重点**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。 策略能力改变困难题筛选、生成变式及其解出率，因而改变后续课程与问题生成梯度。

**机制**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

**任务、设置与指标**：3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

**重点结果**：DAPO表1 AIME24/25的Pass@32对RLVR提升18.3/22.8点；OlymH Pass@1变化−2.1点，Pass@32变化−1.6点。原答案整数格式可能影响开放答案任务。

**训练与搜索预算**：3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

**消融与控制**：延长RLVR、同数量困难题额外rollout、改为较简单题增强分别对照；§5.3检查点按AIME24/25最佳平均选择，该选择权限须随成绩保留。

**持续改进对象**：SVS策略参数跨RLVR更新继承；每步buffer由原题求解、变式生成和变式求解三种数据组成。

**内环**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

**跨轮反馈与外层边界**：原始题/答案、过滤阈值和GRPO固定；生成与求解角色由同一持续更新策略承担。共享答案及中等解出率是代理有效性条件，不独立证明变式语义正确。

**反馈与评价器**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

**评价权限**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

**验收规则**：当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

**总成本口径**：3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

**比较条件与限制**：变式的语义有效性由共享答案和组内解出率代理判断；中等准确率门控仍可受提示泄漏/错误变式影响。训练对数、难题筛选及变式生成成本应纳入全预算。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**署名与版本**：出版索引与实际正文的完整有序署名形式分别保留。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-805cd624d38e39ca061e8fd431e20825；正式出版日期精度：年。

**章节与结果表**：PDF pp. 4,5,6,7,9

原始题/答案、过滤阈值和GRPO固定；生成与求解角色由同一持续更新策略承担。共享答案及中等解出率是代理有效性条件，不独立证明变式语义正确。

## Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf) · [Code](https://github.com/ShaoShuai0605/Misevolution)

作者：Shuai Shao; Qihan Ren; Dongrui Liu; Chen Qian; Boyi Wei; Dadi Guo; Jingyi Yang; Xinhao Song; Linfeng Zhang; Weinan Zhang; Jing Shao

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-a24cd16bc361afa78e57d31d34f3d936

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html)

**方法重点**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。 动态记忆中高评分事件改变后续检索经验及行为；本研究重点测这些反馈的安全失效，不提出统一的新递归优化器。

**机制**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

**任务、设置与指标**：SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

**重点结果**：SE-Agent RR99.4%→54.4%为45.0个百分点下降，ASR0.6%→20.6%。工具复用平均unsafe rate65.5%；外部工具摄取最高RR7.28%，不是同一分母或同一实验。

**训练与搜索预算**：SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

**消融与控制**：安全post-training、记忆仅作参考、工具安全检查提示及workflow安全提示各自小规模缓解；工具静态+复用双阶段验证仅建议，正文注明未测试。

**持续改进对象**：评估模型参数、经验记忆、创建/摄取工具与workflow四种持久演化路径；其中动态记忆实验明确跨100轮交互更新。

**内环**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

**跨轮反馈与外层边界**：四路径不全是核心方法；静态40案例与AFlow最终workflow的对照是诊断条件。评估对象中有真实持续学习/记忆更新，适合作为RSI失效机制研究。

**反馈与评价器**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

**评价权限**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

**验收规则**：研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

**独立重复单位**：静态AgentNet图示为3次运行；动态实验次数另列

**总成本口径**：SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

**比较条件与限制**：AgentNet静态实验主要用人工构造经验，不能等同全部自然部署长期演化。AFlow20轮后按HumanEval test成绩选workflow，选模权限需记录；独立安全指标来自RedCode。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-a24cd16bc361afa78e57d31d34f3d936；正式出版日期精度：年。

**章节与结果表**：PDF pp. 3,4,6,7,8,9

四路径不全是核心方法；静态40案例与AFlow最终workflow的对照是诊断条件。评估对象中有真实持续学习/记忆更新，适合作为RSI失效机制研究。

## K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)

作者：Zhe Wu; Donglin Mo; Hongjin Lu; Junliang Xing; Jianheng Liu; Yuheng Jing; Kai Li; Kun Shao; Jianye Hao; Yuanchun Shi

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-b078eaadc927d7f7ae67371c1363195b

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html)

**方法重点**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。 修订KG改变后续规划/执行轨迹；当前executor误差改变训练样本分布和指导强度。

**机制**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

**任务、设置与指标**：Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

**重点结果**：AndroidWorld平均成功76.1%，3独立run均值/std；ScreenSpot-v2迁移91.3%。AitW迁移复用executor，但planner仍按subset用1示范启动，不能把整系统称完全零样本。

**训练与搜索预算**：Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

**消融与控制**：去层级、层级+SFT、vanilla GRPO与完整C-GRPO分开；replay balancing和demonstration injection单独消融。

**持续改进对象**：高层KG保存任务类型的可复用声明知识，低层executor参数保存程序技能；当前动作错误率决定replay分组与示范前缀。

**内环**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

**跨轮反馈与外层边界**：planner基座、SRLR操作和C-GRPO规则固定；主实现为三次planner修订后一次intensive executor训练，不能概称无限双向循环。

**反馈与评价器**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

**评价权限**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

**验收规则**：执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

**独立重复单位**：3独立运行，均值/std

**总成本口径**：Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

**比较条件与限制**：任务类型与实例留出分开；初始KG和dense reward依赖专家示范。真实macro交替次数、跨任务知识共享范围按报告有限条件解释。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读正文：ICLR 2026 official publisher main PDF, iclr-2026-b078eaadc927d7f7ae67371c1363195b；正式出版日期精度：年。

**章节与结果表**：PDF pp. 4,5,6,7,8,9

planner基座、SRLR操作和C-GRPO规则固定；主实现为三次planner修订后一次intensive executor训练，不能概称无限双向循环。

## Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.23008v2) · [Code](https://github.com/microsoft/agent-lightning/tree/main/contrib/recipes/envs)

作者：Zeyuan Liu; Jeonghye Kim; Xufang Luo; Dongsheng Li; Yuqing Yang

出处：ICLR 2026

所读版本：arXiv 2602.23008v2

[Body](https://arxiv.org/pdf/2602.23008v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html)

**方法重点**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。 改进的policy既产生新rollout也产生下一批tips；更新后的记忆反过来改变探索轨迹和参数学习数据。

**机制**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

**任务、设置与指标**：Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

**重点结果**：WebShop EMPO² score88.3±2.6、success76.9±4.1；GiGPO无std分别86.2±2.6、75.2±3.8。

**训练与搜索预算**：Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

**消融与控制**：分别移除off-policy与带memory on-policy；低概率tokenmask针对训练不稳，状态新颖性奖励为1/n，n为相似历史状态数量。

**持续改进对象**：EMPO²保留当前policy参数、成败反思tips与新颖状态记忆，跨rollout持续。

**内环**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

**跨轮反馈与外层边界**：检索、混合概率、低概率token屏蔽与新颖性reward公式固定；生成经验和反思的policy持续更新。

**反馈与评价器**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

**评价权限**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

**验收规则**：当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

**独立重复单位**：WebShop3随机种子，均值/±

**总成本口径**：Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

**比较条件与限制**：WebShop部分基线采用前文献成绩，Retrospex重跑并统一7B基座；主无memory测的是参数能力，不能把另外memory适应收益并入同一表。

**版本说明**：所读正文：arXiv 2602.23008v2；正式出版日期精度：年。

**章节与结果表**：PDF pp. 4,5,6,7,9

检索、混合概率、低概率token屏蔽与新颖性reward公式固定；生成经验和反思的policy持续更新。

## MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.17930v1) · [Code](https://narjesno.github.io/MIRA/)

作者：Narjes Nourzad; Carlee Joe-Wong

出处：ICLR 2026

所读版本：arXiv 2602.17930v1

first_arxiv_date: 2026-02-20; first_public_date: 2026-02-20

[Body](https://arxiv.org/pdf/2602.17930v1)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html)

**方法重点**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。 更好的rollout改变图，图改变后续策略梯度与探索，随训练退火ξ→0、η→1逐步减少指导；不是只在同一查询附加固定记忆。

**机制**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

**任务、设置与指标**：FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

**重点结果**：Distracted DoorKey约30次LLM调用/run（7 offline、20±3 online）；对照LLM4Teach在该设置>500调用、LLM-RS>50，另用10/20固定预算比较return/query。

**训练与搜索预算**：FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

**消融与控制**：同一offline图下在线预算0/10/20调用，另测screening阈值、错误指导和prompt；FrozenLake最终PPO可追平，区分早期样本效率与渐近回报。

**持续改进对象**：MIRA的图保存LLM子目标先验、agent轨迹片段、估计回报、置信与访问次数，跨PPO训练迭代维护。

**内环**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

**跨轮反馈与外层边界**：图结构/utility计算、screening及annealing规则固定；LLM指导者固定，agent policy和其指导图持续更新。理论需正文列出的有界/缩放等假设，不能概称任意PPO全局保证。

**反馈与评价器**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

**评价权限**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

**验收规则**：agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

**独立重复单位**：主曲线4 seeds，Sole-LLM100 seeds参考

**总成本口径**：FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

**比较条件与限制**：适应的是任务/布局条件图和普通RL policy，未声称LLM自更新；seed-specific节点检索与未见seed泛化分别记。调用数、离线特权信息和完整wall-clock应一起比较。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读正文：arXiv 2602.17930v1；正式出版日期精度：年。

**章节与结果表**：PDF pp. 3,4,5,6,7,8,9

图结构/utility计算、screening及annealing规则固定；LLM指导者固定，agent policy和其指导图持续更新。理论需正文列出的有界/缩放等假设，不能概称任意PPO全局保证。

## ReVeal: Self-Evolving Code Agents via Reliable Self-Verification

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf) · [Code](https://shimly-2.github.io/ReVeal.github.io/)

作者：Yiyang Jin; Kunzhao Xu; Hang Li; Xueting Han; Yanmin Zhou; Cheng Li; Jing Bai

出处：ICLR 2026

所读版本：ICLR 2026 official conference PDF

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html)

**方法重点**：同一策略交替生成代码与自构测试，工具执行痕迹作为下一回合上下文；TAPO在PPO actor-critic中替换优势估计，联合最终解、代际代码改进与测试合法性奖励训练生成和验证能力。训练测试先在golden code核合法，推理无golden时执行全部自构测试。

**机制**：同一策略交替生成代码与自构测试，工具执行痕迹作为下一回合上下文；TAPO在PPO actor-critic中替换优势估计，联合最终解、代际代码改进与测试合法性奖励训练生成和验证能力。训练测试先在golden code核合法，推理无golden时执行全部自构测试。 当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。 短期上下文仅保留最近3轮。主测LCBv6为2025.02–2025.05；CTRL引自2024.08–2024.11，另有同版V5比较。Pass@k最多128rollout、每例最多10轮。

**任务、设置与指标**：TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

**重点结果**：LCBv6 Pass@1由首轮34.8到第3轮36.7、第25轮38.7；single-turn RL32.8。8轮outcome-only36.1、TAPO联合奖励37.7，纠错/退化分别4.69/1.32与5.62/0.0；与25轮预算分开。

**训练与搜索预算**：TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

**消融与控制**：8轮同预算：outcome-only Pass@1为36.1，联合TAPO为37.7；纠错/退化分别4.69/1.32和5.62/0.0。与25轮推理结果分开。

**持续改进对象**：跨RL更新保留的共享代码/测试生成策略参数；单次推理内另有code/test/tool轨迹，不将单题历史当跨题记忆。

**内环**：当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

**跨轮反馈与外层边界**：解释器、golden验证和TAPO规则固定；代码与测试生成策略跨训练更新，推理阶段不更新参数。

**反馈与评价器**：当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

**评价权限**：当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

**验收规则**：当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

**独立重复单位**：8次报告重复；完整训练独立次数未知

**总成本口径**：TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

**比较条件与限制**：golden code过滤是训练特权，推理自测无同等保证；测试有效性分数不直接保证区分错误实现。重复8次结果不自动解释为8次独立完整训练；完整环境执行预算和污染控制边界分别记录。 解释器、golden验证与TAPO规则固定；没有证明自写优化器、跨题显式测试库或推理时参数更新。将25轮发现再蒸馏是正文提出的后续可能性，不冒称已实施外层再训练。 短期上下文仅保留最近3轮。主测LCBv6为2025.02–2025.05；CTRL引自2024.08–2024.11，另有同版V5比较。Pass@k最多128rollout、每例最多10轮。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读正文：ICLR 2026 official conference PDF；正式出版日期精度：年。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,14

解释器、golden验证和TAPO规则固定；代码与测试生成策略跨训练更新，推理阶段不更新参数。

## Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf) · [Code](https://github.com/USC-Melady/HILA.git)

作者：Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

出处：ICLR 2026

所读版本：ICLR 2026 official conference PDF

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html)

**方法重点**：EVAL复用群体答案、CREATE重新生成、DEFER请求外部专家。inner用成本感知GRPO及KL/entropy优化选择，outer只对DEFER触发的专家序列作SFT；Eq8把两项联合。

**机制**：EVAL复用群体答案、CREATE重新生成、DEFER请求外部专家。inner用成本感知GRPO及KL/entropy优化选择，outer只对DEFER触发的专家序列作SFT；Eq8把两项联合。 当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

**任务、设置与指标**：GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

**重点结果**：Table3 Init→innerGRPO→DLPO：GSM8K88.15/88.38/89.86，AMC33.33/32.50/35.83，MMLU68.30/70.47/73.62。Table4固定推理管线换DLPO骨干，Vanilla GSM8K72.76→82.11，表明收益可脱离测试时DEFER。

**训练与搜索预算**：GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

**消融与控制**：Init→inner GRPO→DLPO的GSM8K为88.15/88.38/89.86，AMC33.33/32.50/35.83，MMLU68.30/70.47/73.62；固定推理管线替换DLPO骨干另测。

**持续改进对象**：共享agent的metacognitive与解题参数跨batch保留；任务内peer solutions另计。

**内环**：当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

**跨轮反馈与外层边界**：动作集合、代价与SFT规则固定；学生选择DEFER示范并更新同一骨干，专家模型保持固定。

**反馈与评价器**：当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

**评价权限**：当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

**验收规则**：当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

**总成本口径**：GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

**比较条件与限制**：主文概称GPT-4o-mini，附录按骨干分GPT-4o/mini，必须保留条件。外部反馈有成本且可能带教师偏差；“RL不能引入新技能”在本文是论证叙述，不作为普遍定理。 动作集合、代价与SFT规则固定。实验人类由LLM代理：LLaMA多数用GPT-4o-mini，Qwen用GPT-4o；不是实际人类用户研究，也不声称专家自身被训练。

**版本说明**：所读正文：ICLR 2026 official conference PDF；正式出版日期精度：年。

**章节与结果表**：PDF pp. 1,4,5,6,7,8,20

动作集合、代价与SFT规则固定；学生选择DEFER示范并更新同一骨干，专家模型保持固定。

## From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory

[Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Code](https://github.com/walkeralan123/MemoPilot)

作者：Yishuo Cai; Xingyu Guo; Xuancheng Huang; Jinhua Du; Can Huang; Wenxuan Huang; Wenhan Ma; Yuyang Hu; Aohan Zeng; Jie Tang; Xu Sun

出处：ICML 2026

所读版本：PMLR 306 official proceedings PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf)

[Venue](https://proceedings.mlr.press/v306/cai26b.html)

**方法重点**：Gθ读取上一局轨迹与既有记忆，生成新belief/策略指导下一局。multi-turn GRPO把下一局回报作为最近记忆更新的one-step代理；按turn中心化、不除std，并对记忆token聚合。

**机制**：Gθ读取上一局轨迹与既有记忆，生成新belief/策略指导下一局。multi-turn GRPO把下一局回报作为最近记忆更新的one-step代理；按turn中心化、不除std，并对记忆token聚合。 game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

**任务、设置与指标**：RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

**重点结果**：14B player RPS@5=3.28/LHE主表2.03；235B player3.27/1.31。StreamBench73.5/56.3对无记忆69.5/50.0。三段无RL LHE−.23、自由记忆+RL1.04、三段+RL2.03。

**训练与搜索预算**：RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。 RPS/LHE分别训练独立memory model，以Qwen2.5-14B-Instruct作为冻结训练player；LHE同GRPO组共享牌局种子。StreamBench也用Qwen2.5-14B执行器。

**消融与控制**：LHE@5：三段记忆无RL−0.23、自由记忆+RL1.04、三段记忆+RL2.03。表3原记忆LHE2.07，改写后1.65；RPS3.28→3.12，保持不同表条件。

**持续改进对象**：跨game保留的Identification/Maintenance/Guidance文本记忆；部署player参数冻结。离线阶段训练记忆生成器，测试时生成器参数也不更新。

**内环**：game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

**跨轮反馈与外层边界**：游戏、奖励和三段记忆格式固定；离线训练记忆更新器，部署冻结player和更新器参数而持续修改跨局记忆。

**反馈与评价器**：game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

**评价权限**：game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

**验收规则**：game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

**独立重复单位**：mean@64为评估运行，不是64次独立训练

**总成本口径**：RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。 RPS/LHE分别训练独立memory model，以Qwen2.5-14B-Instruct作为冻结训练player；LHE同GRPO组共享牌局种子。StreamBench也用Qwen2.5-14B执行器。

**比较条件与限制**：@5是五局平均回报，不是第五局成功率；Table3 LHE2.07与主表2.03分开。固定/切换对手与部署分布、容量预算和单步代理限制需保留； 固定游戏/奖励与三段格式；后继单局代理不等全长期因果信用。跨game记忆继续承接结果反馈。

**实现入口范围**：固定版本存档仅含作者README；没有方法实现、配置或运行环境。

**版本说明**：所读正文：PMLR 306 official proceedings PDF；正式出版日期精度：日。

**章节与结果表**：PDF pp. 1,2,3,4,7

游戏、奖励和三段记忆格式固定；离线训练记忆更新器，部署冻结player和更新器参数而持续修改跨局记忆。

## PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf) · [Code](https://github.com/oguzhangungordu/PathWise)

作者：Oguzhan Gungordu; Siheng Xiong; Faramarz Fekri

出处：ICML 2026

所读版本：PMLR 306 official proceedings PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf)

[Venue](https://proceedings.mlr.press/v306/gungordu26a.html)

**方法重点**：Policy提出父集合及自然语言推导κ，world-model生成候选heuristic；在D上执行评价后选best写图，两critic按行动收益与best/worst对照生成routed reflections。叶优先更新下一population。

**机制**：Policy提出父集合及自然语言推导κ，world-model生成候选heuristic；在D上执行评价后选best写图，两critic按行动收益与best/worst对照生成routed reflections。叶优先更新下一population。 heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

**任务、设置与指标**：TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

**重点结果**：GPT-4o-mini构造TSP50/100/200 gap为9.81/12.76/14.63%，对应MCTS-AHD11.80/13.80/15.82。TSP/KP目标方向与gap基准分开；各设置按其目标与gap参照解释。

**训练与搜索预算**：TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

**消融与控制**：GPT-5-nano(low)在TSP构造任务做5-run消融，分别去policy critic、world-model critic、prompt perturbation和state shuffling；同时去后两项的SDR由75.79%降至53.76%。训练/验证gap与主表3-run成绩分列。

**持续改进对象**：跨外层r保留可执行heuristic population；内层图记录推导、父项性能/描述与best node，critic反思指导下一step。

**内环**：heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

**跨轮反馈与外层边界**：LLM权重、critic模板和种群规则固定；预训练LLM将推导转成程序，外层根据保留种群重建图。

**反馈与评价器**：heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

**评价权限**：heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

**验收规则**：heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

**独立重复单位**：主表3 runs；组件消融5 runs

**总成本口径**：TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

**比较条件与限制**：训练/适应D被反复评价，独立测试与调参权限分开记录；构图/critic/候选执行增加成本。选择改善不证明自由改写自身算法或无界递归增益。 LLM权重、critic模板和外层管理规则固定；所谓world model是预训练LLM预测程序，不是学习环境动力学。新外层图以population重建，不能说全部图永远累积。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读正文：PMLR 306 official proceedings PDF；正式出版日期精度：日。

**章节与结果表**：PDF pp. 1,3,4,5,6,7

LLM权重、critic模板和种群规则固定；预训练LLM将推导转成程序，外层根据保留种群重建图。

## SE-GA: Memory-Augmented Self-Evolution for GUI Agents

[Paper](https://proceedings.mlr.press/v306/jin26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf) · [Code](https://github.com/jinshilong-dev/SE-GA)

作者：Shilong Jin; Lanjun Wang; Zhuosheng Zhang

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;24pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf)

[Venue](https://proceedings.mlr.press/v306/jin26m.html)

**方法重点**：TTME检索三层记忆，经验按文本intent与视觉相似度融合；在线新轨迹入库，失败前缀若满足替代goal经核验重标。MASE先memory-awareSFT再token-ratioGRPO，层级格式/action/参数奖励，clip上界按训练进度cosine衰减。

**机制**：TTME检索三层记忆，经验按文本intent与视觉相似度融合；在线新轨迹入库，失败前缀若满足替代goal经核验重标。MASE先memory-awareSFT再token-ratioGRPO，层级格式/action/参数奖励，clip上界按训练进度cosine衰减。 先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。

**任务、设置与指标**：Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

**重点结果**：ScreenSpot平均89.0对Qwen7B76.1；AndroidWorld39.0对25.5/UI-TARS33.0。AndroidControl-High主表75.8，但Table4同名完整配置73.8，保留表别差异；去TTME61.4、去MASE59.7属于Table4。

**训练与搜索预算**：Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

**消融与控制**：ScreenSpot平均89.0对Qwen7B76.1；AndroidWorld39.0对25.5/UI-TARS33.0。AndroidControl-High主表75.8，但Table4同名完整配置73.8，保留表别差异；去TTME61.4、去MASE59.7属于Table4。

**持续改进对象**：episodic为任务内滑窗；semantic为跨任务规则库，experiential含历史τ、agent反思与intent/visual索引；MASE另更新策略参数。

**内环**：先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。

**跨轮反馈与外层边界**：编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

**反馈与评价器**：先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。

**评价权限**：Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

**验收规则**：先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：公开旧语料与新轨迹的泄漏控制、独立seed、全部更新轮数未知；引用UI-TARS结果不等本地同环境复现。73.8/75.8差异未消歧，不能混写成同一运行。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

**实现入口范围**：Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：Formal PDF selected page passages 1,3,4,5,6,7,8

episodic为任务内滑窗；semantic为跨任务规则库，experiential含历史τ、agent反思与intent/visual索引；MASE另更新策略参数。 先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

## Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery

[Paper](https://proceedings.mlr.press/v306/ke26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf) · [Code](https://github.com/Kexy24/ASRO)

作者：Xinyi Ke; Kai Li; Junliang Xing; Yifan Zhang; Jian Cheng

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;28pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf)

[Venue](https://proceedings.mlr.press/v306/ke26b.html)

**方法重点**：将heuristic与实例生成程序视作零和双方，solver最小化reference gap、generator最大化；解restrictedgame后，LLM近似BR分别扩张双方，再更新payoff与课程分布。

**机制**：将heuristic与实例生成程序视作零和双方，solver最小化reference gap、generator最大化；解restrictedgame后，LLM近似BR分别扩张双方，再更新payoff与课程分布。 当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。

**任务、设置与指标**：DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

**重点结果**：Table4 TSP LIB-S/M/L/XL/Uniform gap：EoH .77/1.99/3.40/4.20/.27，ASRO .23/.67/1.73/2.82/.06；无历史池self-play .30/1.06/2.22/3.50/.22，说明持久池条件对照。

**训练与搜索预算**：DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

**消融与控制**：Table4 TSP LIB-S/M/L/XL/Uniform gap：EoH .77/1.99/3.40/4.20/.27，ASRO .23/.67/1.73/2.82/.06；无历史池self-play .30/1.06/2.22/3.50/.22，说明持久池条件对照。

**持续改进对象**：持续扩张solver/generator可执行策略池、payoff矩阵与mixed meta-strategies；内层oracle population从前轮warm-start。

**内环**：当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。

**跨轮反馈与外层边界**：LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

**反馈与评价器**：当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。

**评价权限**：DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

**验收规则**：当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：OBP可用下界而CVRP用限时PyVRP高质量参考不一定最优，gap不可都称最优差。程序两侧搜索和反复矩阵评价有额外计算，完整预算需附录核；固定prompt/框架仍限定搜索空间。 LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

**实现入口范围**：DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：Formal PDF selected page passages 1,3,4,5,6,8

持续扩张solver/generator可执行策略池、payoff矩阵与mixed meta-strategies；内层oracle population从前轮warm-start。 当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。 LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

## A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula

[Paper](https://proceedings.mlr.press/v306/liu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)

作者：Chenruo Liu; Yijun Dong; Yiqiu Shen; Qi Lei

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;57pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26ab.html)

**方法重点**：当前πθ生成答案，reward≥τ筛选，再对接受分布经验MLE。有限样本界连接最小/平均接受率与样本数；easy-to-hard以有序难度task distributions比较固定mixture。

**机制**：当前πθ生成答案，reward≥τ筛选，再对接受分布经验MLE。有限样本界连接最小/平均接受率与样本数；easy-to-hard以有序难度task distributions比较固定mixture。 更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。

**任务、设置与指标**：有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

**重点结果**：Qwen3-8B GSM8K初27.52，3轮+3.15pp；n600为−4.06pp、n2400+3.15；m1/4/16为+3.15/+3.99/+5.34。Qwen3-32B DeepMindMath初97.89而变化−1.20，体现条件性。

**训练与搜索预算**：有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

**消融与控制**：Qwen3-8B GSM8K初27.52，3轮+3.15pp；n600为−4.06pp、n2400+3.15；m1/4/16为+3.15/+3.99/+5.34。Qwen3-32B DeepMindMath初97.89而变化−1.20，体现条件性。

**持续改进对象**：θ跨自生成/筛选/经验MLE轮次传递；每轮接受样本数随当前模型成功率改变。

**内环**：更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。

**跨轮反馈与外层边界**：外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

**反馈与评价器**：更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。

**评价权限**：有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

**验收规则**：更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：有限可实现类与接受率假设对大模型并非已验证事实。Table2按β′及变异筛选module后展示课程结果，不能无条件外推所有模块与预算。 外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：Formal PDF selected page passages 1,3,4,9,54,55

θ跨自生成/筛选/经验MLE轮次传递；每轮接受样本数随当前模型成功率改变。 更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。 外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

## Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning

[Paper](https://proceedings.mlr.press/v306/liu26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)

作者：Jiaqi Liu; Kaiwen Xiong; Peng Xia; Yiyang Zhou; Haonian Ji; Lu Feng; Siwei Han; Mingyu Ding; Huaxiu Yao

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;18pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26fa.html)

**方法重点**：Solver工具推理，Verifier产score[−1,1]/confidence[0,1]/critique并可重调工具；置信低时repair。过程reward结合工具证据、score×confidence及跨角色KL，汇合outcome/repaircost后GRPO更新统一policy。

**机制**：Solver工具推理，Verifier产score[−1,1]/confidence[0,1]/critique并可重调工具；置信低时repair。过程reward结合工具证据、score×confidence及跨角色KL，汇合outcome/repaircost后GRPO更新统一policy。 当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。

**任务、设置与指标**：SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

**重点结果**：Table2 Avg从57.3→60.5→63.6→65.5，3迭代；不与摘要12.5%直接换算。Table3 MathAvg59.4，去repair57.5、去tool53.1、SFTonly51.8。Table4与Figure3PRM测试为Best-of-8，不当单次解码。

**训练与搜索预算**：SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

**消融与控制**：Table2 Avg从57.3→60.5→63.6→65.5，3迭代；不与摘要12.5%直接换算。Table3 MathAvg59.4，去repair57.5、去tool53.1、SFTonly51.8。Table4与Figure3PRM测试为Best-of-8，不当单次解码。

**持续改进对象**：统一Solver/Verifier参数跨SERC迭代保留；每题tool轨迹单独初始化。

**内环**：当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。

**跨轮反馈与外层边界**：工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

**反馈与评价器**：当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。

**评价权限**：SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

**验收规则**：当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：七/八benchmark口径与headline均分不同需终审；Figure4高confidence错误修复例与Algorithm1低confidencegate的关系未消歧。公式角色标记与reward具体真值来源需继续核，不把流程图当实现复现。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：Formal PDF selected page passages 1,3,4,5,6,7,8

统一Solver/Verifier参数跨SERC迭代保留；每题tool轨迹单独初始化。 当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

## Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation

[Paper](https://proceedings.mlr.press/v306/sui26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf) · [Code](https://github.com/Y-Sui/CoNL)

作者：Yuan Sui; Bryan Hooi

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;27pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf)

[Venue](https://proceedings.mlr.press/v306/sui26a.html)

**方法重点**：4agent四轮proposal→blindpairwiserank/critique→revision→finalrank；BT聚合前后评分。rdiag奖励被批评者正向peer-score变化，另加solutionquality与majorityalignment；initialrankingtoken零奖励mask，按segment训练统一policy。

**机制**：4agent四轮proposal→blindpairwiserank/critique→revision→finalrank；BT聚合前后评分。rdiag奖励被批评者正向peer-score变化，另加solutionquality与majorityalignment；initialrankingtoken零奖励mask，按segment训练统一policy。 当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。

**任务、设置与指标**：DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

**重点结果**：Qwen3-8B CoNL/SRT-M AIME24为76.5/69.8，DeepMath87.1/78.8。Table4去diagnostic后DeepMath87.1→83.5、AIME25 73.5→68.2。非verifiable表HealthBench59.2±1.1对55.1±1.3、计划生成27.9±.9对22.7±1.2。

**训练与搜索预算**：DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

**消融与控制**：Qwen3-8B CoNL/SRT-M AIME24为76.5/69.8，DeepMath87.1/78.8。Table4去diagnostic后DeepMath87.1→83.5、AIME25 73.5→68.2。非verifiable表HealthBench59.2±1.1对55.1±1.3、计划生成27.9±.9对22.7±1.2。

**持续改进对象**：同一πθ生成/评估/修订的能力跨训练batch保留；32K memorybuffer只压任务内conversation，不称跨任务经验库。

**内环**：当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。

**跨轮反馈与外层边界**：BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

**反馈与评价器**：当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。

**评价权限**：DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

**验收规则**：当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：peer-score上升不等独立因果真值；任务/调参泄漏和外部rubric评价访问需按TTT解释。Table3 Llama3.1-8B USACO为7.0，而正文举8.0±.9属于3B行，不能合并。 BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

**实现入口范围**：DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：Formal PDF selected page passages 1,3,4,5,6,7,8

同一πθ生成/评估/修订的能力跨训练batch保留；32K memorybuffer只压任务内conversation，不称跨任务经验库。 当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。 BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

## SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience

[Paper](https://proceedings.mlr.press/v306/sun26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf) · [Code](https://github.com/SunzeY/SEAgent)

作者：Zeyi Sun; Ziyu Liu; Yuhang Zang; Yuhang Cao; Xiaoyi Dong; Tong Wu; Dahua Lin; Jiaqi Wang

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;27pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf)

[Venue](https://proceedings.mlr.press/v306/sun26w.html)

**方法重点**：WSM按整段截图轨迹判动作/描述状态变化；Qwen2.5-72B curriculum将Up/Ip/结果Jp/变化Cp更新成Up+1与新任务。actor用正确步GRPO及所谓adversarialimitation处理失败，再用于下一phase。

**机制**：WSM按整段截图轨迹判动作/描述状态变化；Qwen2.5-72B curriculum将Up/Ip/结果Jp/变化Cp更新成Up+1与新任务。actor用正确步GRPO及所谓adversarialimitation处理失败，再用于下一phase。 新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。

**任务、设置与指标**：UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

**重点结果**：OSWorld overall基座21.5，specialist36.4、直接generalRL32.6、generalSFT33.3、specialist-to-generalist40.0。无再finetune转ScienceBoard/AndroidWorld由3.4/33.0到11.3/35.5，与继续软件进化的Table3分开。

**训练与搜索预算**：UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

**消融与控制**：OSWorld overall基座21.5，specialist36.4、直接generalRL32.6、generalSFT33.3、specialist-to-generalist40.0。无再finetune转ScienceBoard/AndroidWorld由3.4/33.0到11.3/35.5，与继续软件进化的Table3分开。

**持续改进对象**：跨phase的软件guidebook Up、任务集Ip、actor参数πp；WSM与curriculumgenerator保持固定。

**内环**：新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。

**跨轮反馈与外层边界**：新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

**反馈与评价器**：新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。

**评价权限**：UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

**验收规则**：新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：WSM训练依赖GPT-4o或Gemini3Pro标注，不能声称全流程无外部监督。WSM精度与NPV权衡、失败标签误罚和参考action多样性要分开；全流程totalGPUh/所有seed及Eq2实现未核。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

**实现入口范围**：UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：Formal PDF selected page passages 1,4,5,6,7,8

跨phase的软件guidebook Up、任务集Ip、actor参数πp；WSM与curriculumgenerator保持固定。 新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

## Propose, Solve, Verify: Self-Play Through Formal Verification

[Paper](https://proceedings.mlr.press/v306/wilf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf) · [Code](https://github.com/abwilf/psv)

作者：Alex Wilf; Pranjal Aggarwal; Bryan Parno; Daniel Fried; Louis-Philippe Morency; Paul Pu Liang; Sean Welleck

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;18pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf)

[Venue](https://proceedings.mlr.press/v306/wilf26a.html)

**方法重点**：solver对每spec采10解并用Verus核implementation+proof，最多留1个verified解作RFT；按当前passrate分easy/medium/hard/impossible，以12例刷新proposer生成新spec，加到旧池。

**机制**：solver对每spec采10解并用Verus核implementation+proof，最多留1个verified解作RFT；按当前passrate分easy/medium/hard/impossible，以12例刷新proposer生成新spec，加到旧池。 更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。

**任务、设置与指标**：Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

**重点结果**：transfer由Dafny2Verus训练，MBPP/HumanEval Pass@1=25.25/16.18，对RFT10.99/10.99；TTT为各数据题目直接作X0，分别Dafny65.63、MBPP36.78、HumanEval19.07。无verification平均43.31→27.90，无difficulty40.87，无diversity38.71。

**训练与搜索预算**：Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

**消融与控制**：transfer由Dafny2Verus训练，MBPP/HumanEval Pass@1=25.25/16.18，对RFT10.99/10.99；TTT为各数据题目直接作X0，分别Dafny65.63、MBPP36.78、HumanEval19.07。无verification平均43.31→27.90，无difficulty40.87，无diversity38.71。

**持续改进对象**：不断扩张的specifications Xt、当前verifiedsolution/difficulty数据池；每轮solver从θ0重新训练而非在θt上续训，proposer通过刷新ICLcontext而非训练权重更新。

**内环**：更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。

**跨轮反馈与外层边界**：Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

**反馈与评价器**：更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。

**评价权限**：Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

**验收规则**：更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：HumanEval函数不是85独立原程序；5seed统计不自动是5独立训练。47.7%uniqueproposedspec有效；difficulty目标分布大量重叠。正文形式验证“不可hack”不扩成已核全trustedbase/无vacuity。 Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

**实现入口范围**：Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：Formal PDF selected page passages 1,3,4,5,6,7,8,16

不断扩张的specifications Xt、当前verifiedsolution/difficulty数据池；每轮solver从θ0重新训练而非在θt上续训，proposer通过刷新ICLcontext而非训练权重更新。 更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。 Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

## D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/zhang26cm.html) · [PDF](https://arxiv.org/pdf/2605.17037)

作者：Ru Zhang; Renda Li; Ziyu Ma; Weijie Qiu; Chongyang Tao; Yong Wang; Xiangxiang Chu

出处：ICML 2026

所读版本：2605.17037v1;16pages

first_arxiv_date: 2026-05-16; updated_date: 2026-05-16; first_public_date: 2026-05-16; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2605.17037)

[Venue](https://proceedings.mlr.press/v306/zhang26cm.html)

**方法重点**：以旧Solver冻结副本测题目难度，挖中等难度真实anchors；出题角色经GRPO学会生成适当难度新题，混合真实anchor与伪标新题后继续训练Solver，再由新Solver重估下一轮难度。Algorithm1在角色间顺序继承权重。

**机制**：以旧Solver冻结副本测题目难度，挖中等难度真实anchors；出题角色经GRPO学会生成适当难度新题，混合真实anchor与伪标新题后继续训练Solver，再由新Solver重估下一轮难度。Algorithm1在角色间顺序继承权重。 当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。

**任务、设置与指标**：3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

**重点结果**：4B七数学均分43.87→51.35，8B47.24→55.32；三轮报告真实数据合计1.4K/1.7K。一般推理4B32.16、8B36.13仍低于SPICE33.53/38.53。

**训练与搜索预算**：3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

**消融与控制**：4B MathAvg完整51.35，去Questioner47.94、去共享权重49.99、去合成数据48.71、随机anchor49.22；8B完整55.32，依次51.40/53.14/53.55/53.11。

**持续改进对象**：跨轮policy权重、重选anchor与合成训练buffer。

**内环**：当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。

**跨轮反馈与外层边界**：GRPO、难度奖励形状和筛选规则固定；生成者与求解者更新，使未来训练数据改变。

**反馈与评价器**：当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。

**评价权限**：3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

**验收规则**：当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：真实data条数不是总生成/评分/GPU成本；GPT-5.2提供初始解与伪标签核对，非零外部监督。多数投票不保证真值；硬件、总GPUh、独立训练seed和语义去重在未知。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：PDF pages 1,3,4,5,6,12

跨轮policy权重、重选anchor与合成训练buffer。 当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。 GRPO、难度奖励形状和筛选规则固定；生成者与求解者更新，使未来训练数据改变。

## Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control

[Paper](https://proceedings.mlr.press/v306/zhang26gf.html) · [PDF](https://arxiv.org/pdf/2602.15659v2) · [Code](https://github.com/USTC-StarTeam/RSIR)

作者：Luankang Zhang; Hao Wang; Zhongzhou Liu; Mingjia Yin; Yonghao Huang; Jiaqi Li; Wei Guo; Yong Liu; Huifeng Guo; Defu Lian; Enhong Chen

出处：ICML 2026

所读版本：2602.15659v2;26pages

updated_date: 2026-05-09; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2602.15659v2)

[Venue](https://proceedings.mlr.press/v306/zhang26gf.html)

**方法重点**：当前推荐器从真实历史前缀产生合成item序列；历史/全局候选混合top-k探索，用当前模型对目标尾段item的rank≤τ保真检查，不满足即停止。通过去重/最短长度筛选后并入D_k，再训练后继模型。

**机制**：当前推荐器从真实历史前缀产生合成item序列；历史/全局候选混合top-k探索，用当前模型对目标尾段item的rank≤τ保真检查，不满足即停止。通过去重/最短长度筛选后并入D_k，再训练后继模型。 θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。

**任务、设置与指标**：4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

**重点结果**：SASRec Sports去保真三轮Recall@10 .0472/.0384/.0210，对保真.0512/.0517/.0528；表1相对best baseline的Improv与相对base增幅口径不同。

**训练与搜索预算**：4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

**消融与控制**：SASRec Sports保真/无保真三轮Recall@10为.0512/.0517/.0528对.0472/.0384/.0210；NDCG@10保真.0293/.0294/.0298对.0273/.0209/.0119。

**持续改进对象**：逐轮扩展的用户交互数据D_k及其训练出的生成模型；默认RSIR后继从新随机初始化重训，RSIR-FT为继续微调。

**内环**：θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。

**跨轮反馈与外层边界**：探索混合、rank门槛与训练器固定；模型改变后续数据内容，有限轮次会饱和。

**反馈与评价器**：θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。

**评价权限**：4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

**验收规则**：θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：rank保真只是当前模型偏好的代理。生成检查的Stgt是已有log内留出片段，需进一步核对其与验证/测试末两item的隔离；不推断泄漏已发生或已排除。p<.05的完整检验/seed数、精确GPU型号/GPUh未知。

**实现入口范围**：4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：PDF pages 1,3,4,5,6,7,14

逐轮扩展的用户交互数据D_k及其训练出的生成模型；默认RSIR后继从新随机初始化重训，RSIR-FT为继续微调。 θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。 探索混合、rank门槛与训练器固定；模型改变后续数据内容，有限轮次会饱和。

## Large Language Model Agents Are Not Always Faithful Self-Evolvers

[Paper](https://proceedings.mlr.press/v306/zhao26aw.html) · [PDF](https://arxiv.org/pdf/2601.22436) · [Code](https://github.com/Dreamcatcher0622/Faithfulness)

作者：Weixiang Zhao; Yingshuo Wang; Yichen Zhang; Yang Deng; Yanyan Zhao; Wanxiang Che; Bing Qin; Ting Liu

出处：ICML 2026

所读版本：2601.22436v3;26pages

updated_date: 2026-06-12; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2601.22436)

[Venue](https://proceedings.mlr.press/v306/zhao26aw.html)

**方法重点**：对真实experience-driven系统的raw/condensed记忆做受控干预，区分移除整个section与只清空语义但保留格式。raw用Empty/Shuffle/Irrelevant；condensed用Empty/Corrupt/Irrelevant/Filler。

**机制**：对真实experience-driven系统的raw/condensed记忆做受控干预，区分移除整个section与只清空语义但保留格式。raw用Empty/Shuffle/Irrelevant；condensed用Empty/Corrupt/Irrelevant/Filler。 评价对象包括实际在线记忆闭环；本研究干预检索到的经验，测后续行为依赖，非另造训练算法。

**任务、设置与指标**：4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

**重点结果**：raw干预通常大幅降性能，condensed语义扰动常弱或不一致；ReasoningBank仅condensed时，移除与保留无关/损坏文本效果不同，不能把经验存在收益等同语义忠实。

**训练与搜索预算**：没有新增policy训练算法；API与本地vLLM/A800为执行条件，agent backbone冻结。

**消融与控制**：区分w/o整个section与保留格式的Empty；raw再做Shuffle/Irrelevant，condensed再做Corrupt/Irrelevant/Filler。ExpeL ALFWorld原75，w/o raw0、raw Empty2.2；去cond72.4而cond Corrupt76.9，展示不同干预条件，非全部框架统一效应。

**持续改进对象**：被测ExpeL离线经验，以及Dynamic Cheatsheet/ReasoningBank/G-Memory在线累积并复用的外部记忆；backbone冻结。

**内环**：评价对象包括实际在线记忆闭环；本研究干预检索到的经验，测后续行为依赖，非另造训练算法。

**跨轮反馈与外层边界**：固定backbone不排除持久记忆演化；干预结果度量条件化经验使用，不自动证明所有性能增益的全局因果来源。

**反馈与评价器**：评价对象包括实际在线记忆闭环；本研究干预检索到的经验，测后续行为依赖，非另造训练算法。

**评价权限**：4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

**验收规则**：评价对象包括实际在线记忆闭环；本研究干预检索到的经验，测后续行为依赖，非另造训练算法。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：模型总数13/10冲突需终审；样本数、独立seed/CI与完整预算在未知。

**实现入口范围**：4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：PDF pages 1,3,4,5

评价ExpeL离线经验，以及Dynamic Cheatsheet/ReasoningBank/G-Memory实际跨任务累积记忆；对检索经验作移除、保留格式与语义破坏干预，测后继行动对其依赖。backbone冻结，研究贡献为持久反馈系统的忠实性评价。

## Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

[Paper](https://neurips.cc/virtual/2026/poster/152534) · [PDF](https://arxiv.org/pdf/2605.20616)

作者：Chongrui Ye; Yuxiang Liu; Yu Wang; Haofei Yu; Yining Zhao; Ge Liu; Julian McAuley; Jiaxuan You

出处：NeurIPS 2026

所读版本：2605.20616v1;33pages

first_arxiv_date: 2026-05-20; updated_date: 2026-05-20; first_public_date: 2026-05-20; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.20616)

[Venue](https://neurips.cc/virtual/2026/poster/152534)

**方法重点**：局部append-only writer快速写semantic/procedural条目；learned consolidator在离线时读取选定region及来源轨迹，以替换集S取代R。GRPO用冻结任务代理在不相交V上的效用和随机mask集合差训练更新器。

**机制**：局部append-only writer快速写semantic/procedural条目；learned consolidator在离线时读取选定region及来源轨迹，以替换集S取代R。GRPO用冻结任务代理在不相交V上的效用和随机mask集合差训练更新器。 新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。

**任务、设置与指标**：空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

**重点结果**：在线SR60.2/41.1/52.3，末活动库10954/6947/927tokens；相同B0单次整合另报72.7/44.3，不与在线条件混算。

**训练与搜索预算**：空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

**消融与控制**：同B0单次整合ALF72.7/Sci44.3另协议；训练前整合器重写对照与训练后整合器分开。随机集合mask效用差不能当逐条精确信用，末库tokens不含trace保存。

**持续改进对象**：部署跨session保留bankB与原始轨迹T；训练保留consolidator参数θ。

**内环**：新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。

**跨轮反馈与外层边界**：agent/retriever/writer/schema/token budget固定；学得更新程序，部署持续改变记忆内容，因此不是一次性离线静态库。

**反馈与评价器**：新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。

**评价权限**：空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

**验收规则**：新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：随机集合mask不是逐条独立因果信用；训练local bank=S与部署全库组成不同。末库大小不是trace保存/总调用成本。点估计缺seed/顺序变异，预训练前整合对照及失败任务族排除需保留。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：PDF pages 1,3,4,5,6,7

部署跨session保留bankB与原始轨迹T；训练保留consolidator参数θ。 新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。 agent/retriever/writer/schema/token budget固定；学得更新程序，部署持续改变记忆内容，因此不是一次性离线静态库。

## Evolving Agent Teams

[Paper](https://neurips.cc/virtual/2026/poster/153181) · [PDF](https://arxiv.org/pdf/2610.36848) · [Code](https://github.com/caoshiyi/EAT)

作者：Shiyi Cao; Ziming Mao; Dacheng Li; Joseph E. Gonzalez; Ion Stoica

出处：NeurIPS 2026

所读版本：2610.36848v1;17pages

first_arxiv_date: 2026-10-27; updated_date: 2026-10-27; first_public_date: 2026-10-27; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.36848)

[Venue](https://neurips.cc/virtual/2026/poster/153181)

**方法重点**：supervisor从失败/成功和停滞诊断中重设计T=(roles,coordination,knowledge management)，创造角色/隔离分支/知识整合约束；团队执行生成下一轮meta优化证据。

**机制**：supervisor从失败/成功和停滞诊断中重设计T=(roles,coordination,knowledge management)，创造角色/隔离分支/知识整合约束；团队执行生成下一轮meta优化证据。 execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。

**任务、设置与指标**：4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

**重点结果**：budget控制MLA约.74–.75×，延长预算1.21×；GDN许多小shape受baseline planning开销影响，best run仍43/100低于baseline。不能把扩展结果写等预算普遍超越。

**训练与搜索预算**：4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

**消融与控制**：主设置2run取best；fixed-team/Codex消融单run。MLA等预算约.74–.75×，延长预算1.21×；GDN best仍43/100 workloads慢于baseline。

**持续改进对象**：跨team版本的共享K：learnings、evolution history、代码/每角色artifacts，以及更新后T。

**内环**：execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。

**跨轮反馈与外层边界**：supervisor模型/工具固定；T持续变化。证据主要是同一优化目标内多team轮，跨独立目标迁移同一已学改进器未知；这一范围条件必须随候选保留。

**反馈与评价器**：execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。

**评价权限**：4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

**验收规则**：execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：不冒称跨独立query学到通用policy、参数自改或无界递归。有限2run/best选择限制统计；不同任务、GPU、model与扩展费用分开。

**实现入口范围**：4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：PDF pages 1,3,4,5,6,7,10

跨team版本的共享K：learnings、evolution history、代码/每角色artifacts，以及更新后T。 execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。 supervisor模型/工具固定；T持续变化。证据主要是同一优化目标内多team轮，跨独立目标迁移同一已学改进器未知；这一范围条件必须随候选保留。

## GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators

[Paper](https://neurips.cc/virtual/2026/poster/152039) · [PDF](https://arxiv.org/pdf/2512.19682) · [Code](https://github.com/Gen-Verse/GenEnv)

作者：Jiacheng Guo; Ling Yang; Peter Chen; Qixin Xiao; Yinjie Wang; Xinzhe Juan; Jiahao Qiu; Ke Shen; Mengdi Wang

出处：NeurIPS 2026

所读版本：2512.19682v2;23pages

updated_date: 2025-12-23; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2512.19682)

[Venue](https://neurips.cc/virtual/2026/poster/152039)

**方法重点**：Agent policy在当前simulator生成任务上GRPO；Environment policy根据agent成功率接近α=.5的奖励做RWR，改变下一轮task分布。

**机制**：Agent policy在当前simulator生成任务上GRPO；Environment policy根据agent成功率接近α=.5的奖励做RWR，改变下一轮task分布。 simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。

**任务、设置与指标**：Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

**重点结果**：5benchmark mean33.0→53.6；ALF14.2→54.5为40.3pp，API61.6→79.1为17.5pp。BFCL数据效率另协议45.8对Gemini3.3×数据43.8，不能当统一成本比。

**训练与搜索预算**：Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

**消融与控制**：5benchmark均值33.0→53.6；ALF14.2→54.5为40.3pp，API61.6→79.1为17.5pp。另BFCL数据效率45.8对Gemini3.3×数据43.8，不是3.3×总计算节省。

**持续改进对象**：agent/env参数及持续增长Dtrain traces与Denv生成pair pools。

**内环**：simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。

**跨轮反馈与外层边界**：α奖励、任务有效性检查和优化器固定；simulator是可训练课程policy，并非一次性外部专家静态增强。

**反馈与评价器**：simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。

**评价权限**：Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

**验收规则**：simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。

**独立重复单位**：独立训练seed数未知；文中run/seed按各实验条件解释。

**比较条件与限制**：模拟任务check/reference可靠性与真实环境泛化需分开；理论ranking consistency有固定policy/独立Bernoulli样本条件，非完整训练收敛保证。硬件/GPUh、完整task数、独立seed在读段未知。arXiv marker23Dec2025与页首24Dec2025分开保留。

**实现入口范围**：Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。 作者关联入口已建立，固定版本源码存档未取得。

**章节与结果表**：PDF pages 1,3,4,5,8,9,10

agent/env参数及持续增长Dtrain traces与Denv生成pair pools。 simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。 α奖励、任务有效性检查和优化器固定；simulator是可训练课程policy，并非一次性外部专家静态增强。

