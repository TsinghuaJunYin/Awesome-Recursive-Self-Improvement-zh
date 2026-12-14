# 共同演化的监督、课程与程序记忆

[目录](../README.md) · [数据和协议](dataset-protocols.md) · [方法比较](mechanism-comparison.md)

## 持久状态怎样改变下一轮监督

自博弈、课程调整和程序记忆分别改变对手、训练样本分布与可复用经验。比较时先固定基座和初始资源，再指出上一轮保留什么、谁生成反馈、哪一步实际改变下一轮输入。固定奖励规则、检索器或优化算法可以驱动持续学习；改进器自身发生变化时，还要单独测试其提案和筛选能力。

[SPIRAL](https://arxiv.org/abs/2506.24119)与[MARSHAL](https://arxiv.org/abs/2510.15414)让共享策略控制多个游戏角色，参数更新同时改变下一轮对手或搭档。[AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html)与[SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html)将这种反馈放入安全攻防。[CoMAS](https://arxiv.org/abs/2510.08529)在讨论中更新提出、批评和评分行为；共享或内生评分的相关偏差需要独立任务判定器检查。游戏胜率、归一化分数、攻击成功率和域外推理准确率分别报告。

## 把反馈驱动课程与时间表分开比较

[VideoCuRL](https://aclanthology.org/2026.acl-long.953/)保留难度桶的奖励EMA、能力状态和活动波前，用当前表现扩展训练桶并回访旧桶。[AdaC-GRPO](https://aclanthology.org/2026.findings-emnlp.2255/)以精确网格正确率选择ZPD组，在缺少候选时继续上一组、全部掌握后终止。两者可与相同样本池、相同总rollout预算的固定分布和预定课程对照；难度打分、动态测试及样本选择费用分别记入成本。AdaC的8.3%动态测试开销与四A800约30小时训练具有不同统计口径。

[GeoX](https://arxiv.org/abs/2605.20006)进一步更新提案/求解共享策略及三个问题库：执行验证和求解成功率回流到新问题生成。分割器、空间原语和验证器保持固定，生成真值也继承它们的误差。三组可见与三组留出IO对、训练生成费用和测试32票聚合分别控制。

## 交叉冻结经验库与学习策略

[ReMe](https://aclanthology.org/2026.findings-acl.829/)按后续任务调用更新经验频次与效用；[TVP](https://arxiv.org/abs/2512.20934)从成功程序抽象工具，再用工具重写并验证例子。ReMe的Avg@4与Pass@4分别衡量四次尝试平均成功及至少一次成功；TVP在501个Omni3D问题上执行三轮库更新，SpatialScore-Hard迁移则使用冻结库。持续在线学习、重复访问同题与冻结库迁移形成三个不同的实验设置。

[PMD](https://arxiv.org/abs/2607.01480v1)、[Skill-SD](https://arxiv.org/abs/2604.10674)和[SGSD](https://arxiv.org/abs/2605.28791)把程序经验放进教师条件，再训练持续更新的学生。可采用动态/冻结经验库×更新/冻结策略的交叉实验，并分别记录教师同步、抽取器、检索和维护费用。PMD的全局行为抽象器固定；SGSD的在线库更新机制明确，主表是否启用该机制的配置保持未知。

## 让后续数据与前缀匹配当前策略

[CoPD](https://arxiv.org/abs/2604.27083v1)让持续进行RLVR的领域分支互相提供同策略前缀上的监督；[OPD-Evolver](https://aclanthology.org/2026.findings-emnlp.832/)把任务反馈写入轨迹、提示、技能、工具四层记忆，并训练其管理行为。[SGCD](https://aclanthology.org/2026.findings-emnlp.1566/)从当前策略失败状态生成成功续跑，用屏蔽前缀动作的NLL训练后重新采样。比较分别固定访问前缀、筛选器和总生成预算，检验新策略是否改变下一轮失败分布、可恢复任务与训练数据。SGCD的1432训练任务与142失败任务续跑子集分别计数，实际训练为SFT。

[CE-GAD](https://aclanthology.org/2026.findings-emnlp.843/)使用缓存外部教师文本，但判别器由当前学生样本持续更新；滚动准确率、KL和长度状态调节后续训练。其212.9→26.1秒/步的比较针对特定退化基线，完整教师缓存与全程训练费用另计。

## 方法与协议逐篇比较

## Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

[Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)

作者：Zouying Cao; Jiaji Deng; Li Yu; Weikang Zhou; Zhaoyang Liu; Bolin Ding; Hai Zhao

出处：Findings of ACL 2026

所读版本：ACL 2026 Findings official PDF, 2026.findings-acl.829, 20 pages

updated_date: 2026-04-15T07:24:43Z; conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.829.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.829/)

**方法重点**：从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

**机制**：从成功、失败及成败对照中提炼关键经验，以适用情景索引并重排、改写；在线选择性加入经验，并按至少5次调用后的成功效用比例维护记忆。

**任务、设置与指标**：BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

**重点结果**：BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

**训练与搜索预算**：BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

**持续改进对象**：经验池、使用场景索引、检索频次和成功效用跨任务保留。

**内环**：过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

**跨轮反馈与外层边界**：总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

**反馈与评价器**：过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

**评价权限**：过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

**验收规则**：过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

**独立重复单位**：3独立运行，报告均值和标准差

**总成本口径**：BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

**比较条件与限制**：BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。 总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

**版本说明**：所读版本为ACL 2026 Findings official PDF, 2026.findings-acl.829, 20 pages；正式论文集身份与该版本分列。

**章节与结果表**：Sections 3.2–3.4 and 4; Tables 1–6; Appendix B

总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

## Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)

作者：Shengguang Wu; Xiaohan Wang; Yuhui Zhang; Hao Zhu; Serena Yeung

出处：ICLR 2026

所读版本：arXiv 2512.20934v1

first_arxiv_date: 2025-12-24; updated_date: 2025-12-24; first_public_date: 2025-12-24; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2512.20934v1)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html)

**方法重点**：把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

**机制**：把高质量视觉程序积累到Example Library，再聚类其中的计算模式并抽象为参数化工具；重写原例并验证后更新Tool Library，合并相近工具以维护复用接口。

**任务、设置与指标**：Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

**重点结果**：Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

**训练与搜索预算**：图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

**消融与控制**：表1分别比较TVP、VADAR及仅Example Library；整体分数33.3、29.9和31.7按各自预算解释。

**持续改进对象**：Example Library E与Tool Library T跨问题/多轮数据集遍历共同增长。

**内环**：当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

**跨轮反馈与外层边界**：基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

**反馈与评价器**：当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

**评价权限**：当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

**验收规则**：当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

**总成本口径**：图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

**比较条件与限制**：Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。 基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

**实现入口范围**： 作者代码入口已由正文或作者关联记录建立；未取得已核固定版本源码。

**署名与版本**：正式元数据、原来源元数据与所读正文的姓名形式分别保留；第5位：Serena Yeung / Serena Yeung-Levy

**版本说明**：所读版本为arXiv 2512.20934v1；正式论文集身份与该版本分列。

**章节与结果表**：Sections2–3,Table1,Figures5–8;AppendixA.1–A.3 setup and validation;arXiv2512.20934v1,24pages

基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

## SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.24119) · [Code](https://github.com/spiral-rl/spiral)

作者：Bo Liu; Simon Yu; Zichen Liu; Leon Guertler; Penghui Qi; Daniel Balcells; Mickel Liu; Cheston Tan; Weiyan Shi; Min Lin; Wee Sun Lee; Natasha Jaques

出处：ICLR 2026

所读版本：arXiv 2506.24119v3

first_arxiv_date: 2025-06-30; first_public_date: 2025-06-30; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2506.24119v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html)

**方法重点**：以同一模型扮演零和语言游戏两方，按游戏和角色维护回报基线，观察推理迁移及思考坍缩。

**机制**：全参数在线多轮自博弈；每游戏每位置的EMA基线进入REINFORCE，模型持续面对自己的更新版本。

**任务、设置与指标**：三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

**重点结果**：Qwen3-4B八基准均值34.0→44.5；强蒸馏模型60.4→61.8增益仅1.4点；Llama的MATH500仍低于SFT。

**训练与搜索预算**：三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

**消融与控制**：去除RAE的条件在200步后出现thinking collapse；主训练采用400更新。该消融和跨任务推理迁移分别解释。

**持续改进对象**：共享policy权重跨game episode更新，并同步给两个角色的actor。

**内环**：当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

**跨轮反馈与外层边界**：游戏规则和RAE/优化器固定；改变的是下一轮对手与状态/轨迹分布。固定外层不排除该闭环。

**反馈与评价器**：当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

**评价权限**：当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

**验收规则**：当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

**总成本口径**：三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

**比较条件与限制**：共享参数的双角色博弈不同于合作MARL；模式频率由LLM分类，是相关性证据，不是推理迁移的因果证明。

**实现入口范围**： 作者代码入口已由正文或作者关联记录建立；未取得已核固定版本源码。

**版本说明**：所读版本为arXiv 2506.24119v3；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7

游戏规则和RAE/优化器固定；改变的是下一轮对手与状态/轨迹分布。固定外层不排除该闭环。

## MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.15414) · [Code](https://github.com/thu-nics/MARSHAL)

作者：Huining Yuan; Zelai Xu; Zheyue Tan; Xiangmin Yi; Mo Guang; Kaiwen Long; Haojia Hui; BOXUN LI; Xinlei Chen; Bo Zhao; Xiao-Ping Zhang; Chao Yu; Yu Wang

出处：ICLR 2026

所读版本：arXiv 2510.15414v3

first_arxiv_date: 2025-10-17; first_public_date: 2025-10-17; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2510.15414v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html)

**方法重点**：以角色内的turn-level reward-to-go替代整局统一优势，比较竞争与合作游戏训练的迁移。

**机制**：共享模型自博弈；先累加当前及后续回合奖励再按player角色在batch内中心化；每轮所有token共用该优势，避免不同先后手共享奖励基线。

**任务、设置与指标**：Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

**重点结果**：MAD平均72.45→75.96，AutoGen79.14→82.15；但单模型Generalist的GPQA34.85低于基础39.39，迁移收益依赖协作接口。

**训练与搜索预算**：Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

**持续改进对象**：同一可训练模型控制不同player role，并跨多局保留参数。

**内环**：同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

**跨轮反馈与外层边界**：战略游戏、回合优势估计规则固定；对手/合作方不是冻结外部专家。

**反馈与评价器**：同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

**评价权限**：同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

**验收规则**：同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

**总成本口径**：Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

**比较条件与限制**：合作Hanabi主指标是自博弈分数，不直接证明未见伙伴能力；角色中心化不是逐动作因果贡献，混合训练的计算成本及下游多代理推理预算须分开。

**实现入口范围**： 作者代码入口已由正文或作者关联记录建立；未取得已核固定版本源码。

**署名与版本**：正式元数据、原来源元数据与所读正文的姓名形式分别保留；第8位：BOXUN LI / Boxun Li

**版本说明**：所读版本为arXiv 2510.15414v3；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7

战略游戏、回合优势估计规则固定；对手/合作方不是冻结外部专家。

## AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)

作者：Zhenyu Pan; Yiting Zhang; Zhuo Liu; Yolo Y. Tang; Zeliang Zhang; Haozheng Luo; Chenwei Xu; Yuwei Han; Jianshu Zhang; Dennis Wu; Hong-Yu Chen; Haoran Lu; Haoyang Fang; Manling Li; Chenliang Xu; Philip S. Yu; Han Liu

出处：ICML 2026

所读版本：ICML 2026 PMLR306 official PDF, pan26p

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf)

[Venue](https://proceedings.mlr.press/v306/pan26p.html)

**方法重点**：联合训练不同骨干的攻击者与任务防守者，把最终输出安全和中间传播分开评估。

**机制**：约4000攻击改写样本先SFT warm-up；随后按角色组平均return构造public baseline，REINFORCE++裁剪/KL更新；防守者奖励兼顾局部响应、最终系统安全、任务和格式，训练中途调整安全/任务权重。

**任务、设置与指标**：三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

**重点结果**：完全图7B在UserHijack/GPQA ASR11.16%、CR28.64%；链NetSafe7B ASR.99%，RLbreaker .92%更低。完全图AutoInject/AIME CR45.23%，不能照抄正文所有CR低于35%的说法。

**训练与搜索预算**：三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

**消融与控制**：链、树和完全图拓扑分别评估；最终ASR、ever-unsafe成员比例CR及任务Acc/Pass@1分别保留。

**持续改进对象**：攻击/防御组中不同backbone参数跨episode同步优化。

**内环**：交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

**跨轮反馈与外层边界**：初始约1000 harmful behaviors→约4000 warmup样本提供先验；之后双方在线共同更新，不是固定攻击集上的单边防御训练。

**反馈与评价器**：交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

**评价权限**：交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

**验收规则**：交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

**独立重复单位**：5独立运行，95%CI

**总成本口径**：三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

**比较条件与限制**：无形式安全或均衡收敛保证；组内baseline依赖同轨迹行为，不能自动宣称无偏。数学训练写从MATH-500取4000题，去重/重复采样口径未清，保留来源限制；小型指定拓扑和裁判下收益不代表一般部署安全。

**署名与版本**：正式元数据、原来源元数据与所读正文的姓名形式分别保留；第4位：Yolo Y. Tang / Yolo Yunlong Tang

**版本说明**：所读版本为ICML 2026 PMLR306 official PDF, pan26p；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7

初始约1000 harmful behaviors→约4000 warmup样本提供先验；之后双方在线共同更新，不是固定攻击集上的单边防御训练。

## Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models

[Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)

作者：Mickel Liu; Liwei Jiang; Yancheng Liang; Simon Shaolei Du; Yejin Choi; Tim Althoff; Natasha Jaques

出处：ICML 2026

所读版本：ICML 2026 PMLR306 official PDF, liu26bn

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26bn.html)

**方法重点**：共享语言模型在线轮换攻防角色，同时控制不当回答与良性请求过拒。

**机制**：私有推理仅公开答案；有害/良性种子各半，分类器给零和结果奖励，另加格式与改写忠实度奖励；角色内归一Re++，可混自蒸馏SFT。

**任务、设置与指标**：26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

**重点结果**：Qwen14B HarmBench ASR .217→.106、AlpacaEval36.91→38.09；Llama8B AlpacaEval24.74→21.41，安全改善并非零能力成本。

**训练与搜索预算**：26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

**消融与控制**：辅助自蒸馏SFT作为独立训练条件；部分能力得到保持，同时部分安全指标改变，训练曲线的三运行95%CI与单次指标分开。

**持续改进对象**：共享policy在攻击/防御角色的在线full-parameter训练中持续更新。

**内环**：当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

**跨轮反馈与外层边界**：reward judge和零和规则固定；共享policy的两角色互为不断变化的训练分布。

**反馈与评价器**：当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

**评价权限**：当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

**验收规则**：当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

**独立重复单位**：训练曲线3次运行与95%CI

**总成本口径**：26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

**比较条件与限制**：理论安全依赖精确均衡、任意提示可偏离和拒绝得零的特定奖励模型，至多是模型奖励期望结论；实际加入额外塑形且共享参数，不等独立策略最小最大求解，不能宣称每次生成绝对安全。分类器可能错判，SFT保能力也会削弱部分安全指标。

**版本说明**：所读版本为ICML 2026 PMLR306 official PDF, liu26bn；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7

reward judge和零和规则固定；共享policy的两角色互为不断变化的训练分布。

## CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)

作者：Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; LEI BAI

出处：ICLR 2026

所读版本：arXiv 2510.08529v2

first_arxiv_date: 2025-10-09; first_public_date: 2025-10-09

[Body](https://arxiv.org/pdf/2510.08529v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html)

**方法重点**：将求解、批评和评分作为可轮换的交互角色，以互补奖励分别强化各主体策略。

**机制**：主体随机轮换求解、评价和评分角色；解析1–3分得到求解与评价的互补奖励，评分格式失败另罚；按主体收集经验，用REINFORCE++及KL正则更新各策略。

**任务、设置与指标**：Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

**重点结果**：表1 AutoGen的GSM8K由52.60升至72.40；Vanilla GPQA为27.46，对照MAPoRL28.12；不同编排与任务的增益分布不同。

**训练与搜索预算**：Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

**消融与控制**：主设置4主体、消融2主体；角色与奖励消融及不同推理编排分开比较。

**持续改进对象**：多个policy参数跨讨论训练迭代保留，可同构或异构。

**内环**：当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

**跨轮反馈与外层边界**：交互规则和奖励变换固定；被训练的讨论/评价角色改变后续数据与监督，因此不只同query投票。

**反馈与评价器**：当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

**评价权限**：当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

**验收规则**：当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

**总成本口径**：Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

**比较条件与限制**：无需外部奖励仍使用训练题库和模型评分。MAPoRL对照改用验证器，TTRL在代码/科学任务使用dummy奖励；基准均值、任务覆盖与训练/推理成本需结合这些设置解释。

**署名与版本**：正式元数据、原来源元数据与所读正文的姓名形式分别保留；第10位：LEI BAI / Lei Bai

**版本说明**：所读版本为arXiv 2510.08529v2；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7, 8

交互规则和奖励变换固定；被训练的讨论/评价角色改变后续数据与监督，因此不只同query投票。

## Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)

作者：Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Li; Kun Wan; Wentian Zhao

出处：ICLR 2026

所读版本：arXiv 2509.25541v2

first_arxiv_date: 2025-09-29; first_public_date: 2025-09-29

[Body](https://arxiv.org/pdf/2509.25541v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html)

**方法重点**：在看图平民与空白图间谍的信息不对称游戏中交替训练线索生成和身份识别策略。

**机制**：平民观察图像、间谍观察空白图，依次生成可见线索并私下投票；线索阶段按被怀疑程度构造角色奖励，决策阶段按间谍身份给可验证奖励，Iterative-SPO依据识别准确率与弃答率切换阶段。

**任务、设置与指标**：每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

**重点结果**：表1 Qwen2.5-VL-7B六项推理均分41.1，CLEVR训练44.3、真实图像训练44.5；图6胜率按100局评价，含50平民与50间谍角色。

**训练与搜索预算**：每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

**持续改进对象**：VLM权重在clue self-play和decision RLVR阶段间持续传递。

**内环**：四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

**跨轮反馈与外层边界**：输入图像/游戏规则与阶段切换算法固定；角色能力和生成互动分布共同变化。

**反馈与评价器**：四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

**评价权限**：四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

**验收规则**：四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

**总成本口径**：每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

**比较条件与限制**：自博弈数据不需要人工答案标签，仍依赖输入图像、已知角色及游戏奖励；不同图像域和训练阶段分别比较，胜率与下游推理准确率对应不同能力。

**实现入口范围**： 作者代码入口已由正文或作者关联记录建立；未取得已核固定版本源码。

**署名与版本**：正式元数据、原来源元数据与所读正文的姓名形式分别保留；第7位：Hai Li / Hai Helen Li

**版本说明**：所读版本为arXiv 2509.25541v2；正式论文集身份与该版本分列。

**章节与结果表**：PDF选段页码：3, 4, 5, 6, 7

输入图像/游戏规则与阶段切换算法固定；角色能力和生成互动分布共同变化。

## Multi-Agent Evolve: LLM Self-Improve through Co-evolution

[Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)

作者：Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

出处：EMNLP 2026

所读版本：EMNLP 2026 official proceedings PDF,31 pages

first_arxiv_date: 2025-10-27; first_public_date: 2025-10-27; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.1734.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.1734/)

**方法重点**：Proposer按裁判质量、Solver难度和输出格式获得奖励，Solver接收裁判分数与格式奖励，Judge的显式奖励只覆盖格式。三个角色共享参数并同步累积梯度，按角色奖励统计归一化；裁判评分能力通过共享骨干间接变化。合格问题与问答对分别写入训练池。

**机制**：Proposer按裁判质量、Solver难度和输出格式获得奖励，Solver接收裁判分数与格式奖励，Judge的显式奖励只覆盖格式。三个角色共享参数并同步累积梯度，按角色奖励统计归一化；裁判评分能力通过共享骨干间接变化。合格问题与问答对分别写入训练池。

**任务、设置与指标**：Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。 代码用EvalPlus执行通过率；其他任务由Nemotron-70B将答案与真值比较后作TRUE/FALSE判断。报告逐任务、领域、ID/OOD和总体准确率，另观察问题池、出题熵和角色梯度。主表未给出独立训练种子区间。

**重点结果**：正式表中总体基线55.33，zero 58.67、no-reference 60.19、half-reference 59.87、with-reference 57.11、SFT 57.92。half-reference消融移除题目质量筛选后为56.15，移除格式奖励后为59.44。正式no-reference增益4.86点与早期half-reference的4.54点按版本分开。

**训练与搜索预算**：Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。

**消融与控制**：正式half-reference移除质量筛选为56.15，移除格式奖励为59.44；与正式half-reference59.87同条件比较。角色共享参数的消融同时影响共同骨干。

**持续改进对象**：Proposer/Solver/Judge共享的θ跨训练step保留。

**内环**：Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。

**跨轮反馈与外层边界**：角色system prompts和奖励组合固定；共享参数使课程生成者、解题者和评价者都学习，需同时保留梯度干扰限制。

**反馈与评价器**：Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。

**评价权限**：300steps/batch64/lr1e-6；难度5次回答。zero16自生成seed与967 unlabeled pool分开；22benchmark与14seed来源分开。正式版本署名与早稿分开核验。

**验收规则**：Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。

**独立重复单位**：主表独立训练seed与区间未报告

**比较条件与限制**：内部裁判显式格式奖励与独立评分正确性是不同学习目标；测试使用外部真值比较。共享参数角色消融会同时改变共同骨干的更新。长期训练出现出题熵降低，当前主要为单轮任务；局部代理优化分析采用固定批次等条件，未作为非平稳全流程收敛保证。

**章节与结果表**：正式PDF §4–5、表1及消融，附录A/B；所读方法与实验页4–7、9、14–15、21–22、26。

Proposer/Solver/Judge共享的θ跨训练step保留。 Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。 角色system prompts和奖励组合固定；共享参数使课程生成者、解题者和评价者都学习，需同时保留梯度干扰限制。 300steps/batch64/lr1e-6；难度5次回答。zero16自生成seed与967 unlabeled pool分开；22benchmark与14seed来源分开。

## GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards

[Paper](https://nips.cc/virtual/2026/poster/154006) · [PDF](https://arxiv.org/pdf/2605.20006)

作者：Kyeongjin Ahn; Seungeon Lee; Krishna P. Gummadi; Meeyoung Cha

出处：NeurIPS 2026（已录用）

所读版本：arXiv2605.20006v1; 2026-05-19

first_arxiv_date: 2026-05-19; first_public_date: 2026-05-19; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.20006)

[Venue](https://nips.cc/virtual/2026/poster/154006)

**方法重点**：程序/参数/输出组成题目，遮去不同部分形成溯因、演绎、归纳；归纳用3个可见/3个保留I/O检查。执行器为SegEarth-OV3＋确定性空间原语；中间mask与执行数值不回传给策略。实际优化器为Task-Relative REINFORCE++，非GRPO。

**机制**：程序/参数/输出组成题目，遮去不同部分形成溯因、演绎、归纳；归纳用3个可见/3个保留I/O检查。执行器为SegEarth-OV3＋确定性空间原语；中间mask与执行数值不回传给策略。实际优化器为Task-Relative REINFORCE++，非GRPO。

**任务、设置与指标**：Qwen2.5VL7B/LLaVA1.5-7B；SAMRS-FAST64147图＋Globe230K232819图不读QA标注。每库100种子、每模式B32、参考K6、solver R8；可选约1K/3K格式SFT。6角色/模式等采样，lr5e-7、150步、4H200约60h。评测32响应多数投票。 RSVQA-HR、EarthVQA、GEOBench-VLM的17空间子任务；HRRSD/RSOD计数作为扩展。 离散答案EM/开放答案裁判Acc，32票聚合；多任务总平均与单次解码不混比。

**重点结果**：三基准平均提升LLaVA约5.5/Qwen约1.9点；Qwen RSVQA43.8→47.1、EarthVQA50.0→51.2、GeoBench42.1→43.3；EarthVQA reasoning judging73.0→68.6、GeoBench event45.3→42.4退化。

**训练与搜索预算**：Qwen2.5VL7B/LLaVA1.5-7B；SAMRS-FAST64147图＋Globe230K232819图不读QA标注。每库100种子、每模式B32、参考K6、solver R8；可选约1K/3K格式SFT。6角色/模式等采样，lr5e-7、150步、4H200约60h。评测32响应多数投票。

**消融与控制**：按三基准与具体子任务分别看结果；Qwen EarthVQA reasoning judging73.0→68.6及GeoBench event45.3→42.4退化。式10在正成功率中偏好最小值，不能据此说0.5处最大。

**持续改进对象**：共享proposer/solver policy与三类problem banks跨step更新。

**内环**：policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。

**跨轮反馈与外层边界**：分割器、空间primitives与验证规则固定；更新policy与bank改变下一轮生成问题/难度。

**反馈与评价器**：policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。

**评价权限**：Task-Relative REINFORCE++不是GRPO；3可见/3held-out IO pairs；100seeds/library、R8、K6。150steps/4H200约60h，test32vote。分割执行真值有感知误差；proposal reward偏最低正成功率，不是0.5峰。

**验收规则**：policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。

**独立重复单位**：独立训练seed与置信区间未知

**比较条件与限制**：执行一致性真值继承segmenter错误，不等真实地理正确性；图片和人工种子/原语仍提供先验。依式10 rprop = I{rbar>0} × (1−rbar)实际偏好最小正成功率，正文“在.5取峰”不成立；按公式描述，不复述该保证。没有道路/机器人控制实验。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：arXiv2605.20006v1 §2—3、式1—11、表1—2；PDF3—7页；附录B/D PDF13—16页。

共享proposer/solver policy与三类problem banks跨step更新。 policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。 分割器、空间primitives与验证规则固定；更新policy与bank改变下一轮生成问题/难度。 Task-Relative REINFORCE++不是GRPO；3可见/3held-out IO pairs；100seeds/library、R8、K6。150steps/4H200约60h，test32vote。分割执行真值有感知误差；proposal reward偏最低正成功率，不是0.5峰。

## VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition

[Paper](https://aclanthology.org/2026.acl-long.953/) · [PDF](https://aclanthology.org/2026.acl-long.953.pdf)

作者：Hongbo Jin; Kuanwei Lin; Wenhao Zhang; Yichen Jin; Ge Li

出处：ACL 2026

所读版本：ACL2026 official proceedings PDF,14 pages

formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://aclanthology.org/2026.acl-long.953.pdf)

[Venue](https://aclanthology.org/2026.acl-long.953/)

**方法重点**：光流强度与帧差熵经分位归一构成视觉轴；文本轴用NLL(A|Q)−NLL(A)，实际为负点互信息。桶奖励EMA决定扩展；零方差组撤KL，结构化回访两类轴向桶。

**机制**：光流强度与帧差熵经分位归一构成视觉轴；文本轴用NLL(A|Q)−NLL(A)，实际为负点互信息。桶奖励EMA决定扩展；零方差组撤KL，结构化回访两类轴向桶。

**任务、设置与指标**：Qwen2.5VL7B，Video-R1-260K；16/32/64帧分开与同帧Video-R1比较；视觉预处理和盲文本评分构成额外离线成本。 4×4课程网格、KL .04；Farneback光流与帧差熵在CPU离线计算，盲语言评分模型与完整训练硬件／步数未充分指明。 VSI-Bench、VideoMMMU、MMVU、MVBench、TempCompass、Video-MME。 各视频任务准确率、帧预算、课程评分及训练成本。

**重点结果**：16帧Video-R1→完整：VSI34.6→37.3，Video-MME57.4→60.3；64帧VSI37.1→39.6。16帧Video-MME60.3略低于generation-based课程60.4。

**训练与搜索预算**：Qwen2.5VL7B，Video-R1-260K；16/32/64帧分开与同帧Video-R1比较；视觉预处理和盲文本评分构成额外离线成本。 4×4课程网格、KL .04；Farneback光流与帧差熵在CPU离线计算，盲语言评分模型与完整训练硬件／步数未充分指明。

**消融与控制**：16帧同帧对照VSI34.6→37.3/Video-MME57.4→60.3；64帧VSI37.1→39.6。16帧generation-based课程Video-MME60.4略高于完整60.3。课程扩展、zero-variance去KL和回访分开解释。

**持续改进对象**：policy、各bucket reward EMA/LCS与active wavefront A_t跨更新保留。

**内环**：当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。

**跨轮反馈与外层边界**：难度代理/量化分桶与扩展规则固定；线上成功反馈实际改变下一轮采样分布，不是按时间预定课程。

**反馈与评价器**：当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。

**评价权限**：4×4grid、Video-R1-260K、16/32/64frames匹配比较；光流/文本评分离线成本分开。quantile不证明轴正交；NLL(A|Q)−NLL(A)为负PMI。zero-variance去KL后task advantage仍为0。

**验收规则**：当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。

**独立重复单位**：完整硬件/更新步数及独立训练运行未知

**比较条件与限制**：两轴是任务代理，分位归一不证明统计正交；校准surprisal不等逻辑深度真值。零方差组撤KL仅消除参考回拉，任务优势仍为零，不会凭空产生探索梯度。课程、KL及回访模块贡献须分阶段看。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：正式ACL PDF §3—4、式1—13、表1—3；PDF3—7、12—13页。

policy、各bucket reward EMA/LCS与active wavefront A_t跨更新保留。 当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。 难度代理/量化分桶与扩展规则固定；线上成功反馈实际改变下一轮采样分布，不是按时间预定课程。 4×4grid、Video-R1-260K、16/32/64frames匹配比较；光流/文本评分离线成本分开。quantile不证明轴正交；NLL(A|Q)−NLL(A)为负PMI。zero-variance去KL后task advantage仍为0。

## AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning

[Paper](https://aclanthology.org/2026.findings-emnlp.2255/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2255.pdf) · [Code](https://github.com/DuHeng0128/AdaC-GRPO)

作者：Sida Li; Yuanxin Liu; Linli Yao; Shicheng Li; Xu Sun; Haoli Bai; Xiao-Hui Li

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP2026 official proceedings PDF,20 pages

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.2255.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.2255/)

**方法重点**：四分位难度×4/6/9阶；在[.3,.8] ZPD内选正确率最高组，未入窗则回退巩固。精确整盘正确＋格式奖励；课程只用答案准确率，不把格式分当能力。

**机制**：四分位难度×4/6/9阶；在[.3,.8] ZPD内选正确率最高组，未入窗则回退巩固。精确整盘正确＋格式奖励；课程只用答案准确率，不把格式分当能力。

**任务、设置与指标**：3072训练/768测试；300条Gemini2.5Pro轨迹SFT后，Qwen2.5VL7B/4A800约30h，G8、3epoch/lr1e-6/KL.04/max768；每次抽1/4子集作课程测试。 FG-Sudoku：4×4、6×6、9×9各四难度档；档内数量不均，按实际题数加权。 精确整盘Pass@1、按样本数加权的组／总体正确率、有效组比例、课程测试耗时；主表非三seed均值。

**重点结果**：同暖启动／预算：GRPO总体.4271、DAPO.5404、AdaC.5860；9阶.0391/.0859/.2189。仅按尺寸课程9阶.0117，partial奖励为0；最难C4仍仅.017。

**训练与搜索预算**：3072训练/768测试；300条Gemini2.5Pro轨迹SFT后，Qwen2.5VL7B/4A800约30h，G8、3epoch/lr1e-6/KL.04/max768；每次抽1/4子集作课程测试。

**消融与控制**：同暖启动/预算GRPO.4271、DAPO.5404、AdaC.5860；9阶.0391/.0859/.2189。尺寸课程9阶.0117、partial奖励0；最难C4=.017。主表取.5859/.5794/.5807的最高总体seed。

**持续改进对象**：policy能力估计、前次选定group与训练参数跨curriculum epoch保存。

**内环**：online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。

**跨轮反馈与外层边界**：solver只离线构造固定group/答案，不在训练调用；固定ZPD规则读取持续更新policy结果，因此训练分布内生改变。

**反馈与评价器**：online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。

**评价权限**：3072train/768test；300Gemini2.5Pro SFT traces，4A800约30h，G8、3epochs。ZPD[.3,.8]，curriculum仅用correctness不用format。主表最佳seed选择、C4=.017和8.3%动态测试成本保留。

**验收规则**：online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。

**独立重复单位**：3个seed的最高总体结果用于主表，不是均值

**比较条件与限制**：三seed主表选用最高总体seed（.5859/.5794/.5807），不是均值；档均值与总体加权分母应分开。求解器成本和ZPD依赖该任务；动态测试约占课程迭代8.3%，不属于免费调度。

**实现入口范围**： 作者代码入口已由正文或作者关联记录建立；未取得已核固定版本源码。

**章节与结果表**：正式Findings EMNLP PDF §3—5、表1—2；PDF4—8页；附录A/B/E PDF12—15页（表4—9及分母）。

policy能力估计、前次选定group与训练参数跨curriculum epoch保存。 online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。 solver只离线构造固定group/答案，不在训练调用；固定ZPD规则读取持续更新policy结果，因此训练分布内生改变。 3072train/768test；300Gemini2.5Pro SFT traces，4A800约30h，G8、3epochs。ZPD[.3,.8]，curriculum仅用correctness不用format。主表最佳seed选择、C4=.017和8.3%动态测试成本保留。

## Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1)

作者：Hao Wang; Guozhi Wang; Han Xiao; Yufeng Zhou; Yue Pan; Jichao Wang; Ke Xu; Yafei Wen; Xiaohu Ruan; Xiaoxin Chen; Honggang Qi

出处：NeurIPS 2026

所读版本：arXiv 2604.10674v1

first_arxiv_date: 2026-04-12; updated_date: 2026-04-12; first_public_date: 2026-04-12; conference_month: 2026-12

[Body](https://arxiv.org/html/2604.10674v1)

[Venue](https://neurips.cc/virtual/2026/poster/151567)

**方法重点**：从已完成轨迹提取成功/错误/工作流技能，仅给教师并按任务UCB取1条；学生普通提示采样，GRPO配重要性加权k3式RKL辅助，教师随迭代同步。

**机制**：从已完成轨迹提取成功/错误/工作流技能，仅给教师并按任务UCB取1条；学生普通提示采样，GRPO配重要性加权k3式RKL辅助，教师随迭代同步。

**任务、设置与指标**：Qwen3-4B-Instruct-2507；AppWorld公开90训练/57dev、9应用457API，Sokoban6×6/2箱96训练/64测试，最多40轮。completion部分进度作训练奖励，pass@1与completion分报；动态教师与冻结/teacher-owned采样另消融，token均值聚合。 表5：8×L40S、batch16×4、每batch优化1epoch、lr1e-6、SDL λ0.001、prompt8192/response20480、训练T1/评测greedy；总迭代及辅助LLM全成本未闭合。

**重点结果**：v1表1 AppWorld准确率GRPO50.9→64.9（+14.0pp），completion76.3→84.9；Sokoban51.6→62.5（+10.9pp），68.8→71.1。表2冻结教师AppWorld49.1，off-policy采样配方中途坍塌且报崩前检查点，不能视为完整终值。

**训练与搜索预算**：Qwen3-4B-Instruct-2507；AppWorld公开90训练/57dev、9应用457API，Sokoban6×6/2箱96训练/64测试，最多40轮。completion部分进度作训练奖励，pass@1与completion分报；动态教师与冻结/teacher-owned采样另消融，token均值聚合。 表5：8×L40S、batch16×4、每batch优化1epoch、lr1e-6、SDL λ0.001、prompt8192/response20480、训练T1/评测greedy；总迭代及辅助LLM全成本未闭合。

**消融与控制**：冻结教师AppWorld49.1与动态教师64.9分别报告；off-policy变体中途坍塌而报崩前checkpoint。AppWorld completion76.3→84.9与pass@1 50.9→64.9不同。

**持续改进对象**：skill buffer与每task的UCB统计跨训练iteration保存，teacher同步最新student checkpoint。

**内环**：本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。

**跨轮反馈与外层边界**：summarizer和GRPO/SDL固定；被更新的是skills、选择统计与teacher/student参数，改变未来训练监督。任务局部buffer不等于单episode短暂修复。

**反馈与评价器**：本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。

**评价权限**：AppWorld90train/57dev、9apps/457APIs；Sokoban96/64、6×6/2boxes/40turns。8L40S；frozen-teacher和崩溃前checkpoint单列。per-token校正不保证整轨迹状态无偏。

**验收规则**：本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。

**独立重复单位**：独立训练运行次数与总迭代未知

**比较条件与限制**：辅助分析LLM与技能检索有训练代价，推理不读技能不等于免外部模型。ρ修正给定前缀的采样token梯度，不自动给出整轨迹状态分布的无偏保证。评测AppWorld用dev而非隐藏test，密集完成率和成功率不同。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：§3–4，式1–13，表1/2，附录D/E

skill buffer与每task的UCB统计跨训练iteration保存，teacher同步最新student checkpoint。 本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。 summarizer和GRPO/SDL固定；被更新的是skills、选择统计与teacher/student参数，改变未来训练监督。任务局部buffer不等于单episode短暂修复。 AppWorld90train/57dev、9apps/457APIs；Sokoban96/64、6×6/2boxes/40turns。8L40S；frozen-teacher和崩溃前checkpoint单列。per-token校正不保证整轨迹状态无偏。

## Skill-Conditioned Gated Self-Distillation for LLM Reasoning

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Code](https://github.com/walawalagoose/SGSD)

作者：Jiazhen Huang; Xiao Chen; Xiao Luo; Yong Dai; Senkang Hu; Yuzhi Zhao

出处：EMNLP 2026 Findings

所读版本：arXiv 2605.28791v4

first_arxiv_date: 2026-05-27; updated_date: 2026-09-03; first_public_date: 2026-05-27; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://arxiv.org/html/2605.28791v4)

[Venue](https://aclanthology.org/2026.findings-emnlp.1268/)

**方法重点**：技能与常见错误配对形成多特权自教师，验证器成败判定每教师支持方向，饱和门控只保留中等概率差的token信用。

**机制**：技能与常见错误配对形成多特权自教师，验证器成败判定每教师支持方向，饱和门控只保留中等概率差的token信用。

**任务、设置与指标**：Qwen3-1.7/4/8B，DAPO英文17K，256题冷启动技能库、Qwen3Embedding.6检索8pair；student无技能/thinkingoff，live selfteacher thinkingon。clipgap±3求支持、阈.05确定极性，门控log2−softplus(−gap²/(2τ))，τ1，全词表归一化的sampledtoken。8A800/LoRA64/128/lr5e-6/200步，每25步选最高三基准avg12；T1/p.95/38912。

**重点结果**：v4表3宏Avg12 GRPO/OPSD/SGSD：1.7B37.5/42.0/43.7、4B62.7/63.5/64.3、8B65.0/66.8/65.5。8B仍低于answer-OPSD1.3pp，非超过所有基线。Base+Skill1.7B37.4→35.9，技能插入不必然有益；去mask/clip/threshold后step100AIME24 48.1低于base51.1。

**训练与搜索预算**：sampled loggap、mask/±3/.05极性、log2−softplus gate和按example聚合可核；local_support_top_k>0另走局部teacher支持分支，不能冒充论文全词表归一化默认。

**消融与控制**：8B Avg@12 SGSD65.5低于OPSD66.8；Base+Skill1.7B37.4→35.9。去mask/clip/threshold后step100 AIME24为48.1低于base51.1。动态库F25/γ.8/N5/C30仅在启用更新时成立，主表dynamic-enable未知。

**持续改进对象**：skill/mistake bank的dynamic部分与当前policy持续更新；static cold-start entries保留。

**内环**：近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。

**跨轮反馈与外层边界**：verifier、门控、抽取/merge规则固定；可更新的是teacher当前参数与skill bank，不是固定外部答案teacher。

**反馈与评价器**：近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。

**评价权限**：online配置F25/γ.8/N5/C30仅在启用动态更新时成立。训练17K/256cold-start、8A800/LoRA64/200steps；test-benchmark-max选checkpoint；8B65.5低于OPSD66.8。主表dynamic-enable未知。

**验收规则**：近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。

**独立重复单位**：缺多训练seed；按AIME24/25/HMMT25测试bench最高Avg@12选checkpoint

**比较条件与限制**：弱PI仍需要答案验证器/冷启动归纳、检索和8teacher评分，不等完全无标注或免费。GRPO8rollout16000与SGSD1rollout1024、OPSD固定teacher与SGSD同步teacher不同；checkpoint按测试bench最高选取，缺多训练seed。门控导数有界不保证任意参数梯度有界；局部二阶KL近似不等全序列最优。

**实现入口范围**：sampled loggap、mask/±3/.05极性、log2−softplus gate和按example聚合可核；local_support_top_k>0另走局部teacher支持分支，不能冒充论文全词表归一化默认。

**章节与结果表**：§2–4，表3–4/11–12，附录D/E/F

skill/mistake bank的dynamic部分与当前policy持续更新；static cold-start entries保留。 近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。 verifier、门控、抽取/merge规则固定；可更新的是teacher当前参数与skill bank，不是固定外部答案teacher。 online配置F25/γ.8/N5/C30仅在启用动态更新时成立。训练17K/256cold-start、8A800/LoRA64/200steps；test-benchmark-max选checkpoint；8B65.5低于OPSD66.8。主表dynamic-enable未知。 动态更新配置F25/γ.8/N5/C30只在启用时解释；主表dynamic-enable未知。

## Co-Evolving Policy Distillation

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1)

作者：Naibin Gu; Chenxu Yang; Qingyi Si; Chuanyu Qin; Dingyu Yao; Peng Fu; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

出处：NeurIPS 2026

所读版本：arXiv 2604.27083v1

first_arxiv_date: 2026-04-29; updated_date: 2026-04-29; first_public_date: 2026-04-29; conference_month: 2026-12

[Body](https://arxiv.org/html/2604.27083)

[Venue](https://neurips.cc/virtual/2026/poster/152206)

**方法重点**：CoPD在专家分支仍在学习时交替执行能力特定RLVR和相互on-policy蒸馏，而非等待专家训练结束后再蒸馏。各分支轮流作为演化教师与学生，参数合并得到统一模型。

**机制**：每个分支自行生成跨领域rollout，另一分支在相同前缀上提供逐token的log p_teacher减log p_student差值，缩放后作为优势。相互OPD期间继续原生GRPO；三分支以文本为中心连接图像/视频分支，而不是全部两两蒸馏。

**任务、设置与指标**：Qwen3-VL-4B-Instruct分支使用Polaris-53K文本、MMFineReason-123K图像及可选的过滤后40K视频数据。七个图像、五个文本、四个视频基准报告准确率；batch为256，每提示八条rollout，温度1.0，输入/输出上限各16,384 token，但未给绝对步数、硬件及墙钟预算。

**重点结果**：表1图像/文本/总体均分为56.97/58.76/57.71，Mixed RLVR为55.69/55.48/55.60；表3去掉图像到文本OPD后文本由58.76降至57.41。表2三分支总体均分58.12，但视频均分59.21低于MOPD的59.62，逐任务也并非全部提高。

**训练与搜索预算**：论文将EasyVideoR1、verl和EasyR1列为实现基础，但没有建立CoPD专属作者Code入口。相同步数本身不能建立相同GPU小时、教师查询次数或总计算量。

**消融与控制**：去掉image→text OPD时文本58.76→57.41。三分支overall58.12与video59.21分开，video低于MOPD59.62。r=.89为top10重叠pilot相关性。

**持续改进对象**：各领域branch参数跨多轮RLVR/mutual OPD循环保留。

**内环**：每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。

**跨轮反馈与外层边界**：数据域与GRPO/交替节拍固定；不同branch持续训练，后续监督者/生成policy改变。与离线训练固定expert后一次蒸馏不同。

**反馈与评价器**：每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。

**评价权限**：正文为已验arXiv2604.27083v1 HTML，不声称PDF。7image/5text/4video benchmark；batch256/G8/16384limits。r=.89是pilot相关性；预算口径冲突、hardware/绝对steps未知。HTML显示CC BY4.0仅限该正文资产。

**验收规则**：每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。

**独立重复单位**：绝对训练步数、独立seed、硬件与墙钟未知

**比较条件与限制**：top-10重叠率试验在采样区间与吸收效率相关r = 0.89，不能验证普遍因果规律或接近完全相同策略时的规律。预算表述尚不一致：第4.1节把Mixed RLVR/CoPD步数等同专家训练之和，表1说明又把CoPD等同含额外阶段的静态OPD；独立验证、污染控制及完整教师/rollout成本未报告。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：HTML署名栏43–52行；第2.3节；第3.2节式8与算法1；第4.1节；表1–3；第4.3节及图4。

各领域branch参数跨多轮RLVR/mutual OPD循环保留。 每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。 数据域与GRPO/交替节拍固定；不同branch持续训练，后续监督者/生成policy改变。与离线训练固定expert后一次蒸馏不同。 7image/5text/4video benchmark；batch256/G8/16384limits。r=.89是pilot相关性；预算口径冲突、hardware/绝对steps未知。HTML显示CC BY4.0仅限该正文资产。

## OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Code](https://github.com/bingreeky/opd-evolver)

作者：Guibin Zhang; Xun Xu; Yanwei Yue; Zikun Su; Wangchunshu Zhou; Xiaobin Hu; Shuicheng Yan

出处：EMNLP 2026 Findings

所读版本：EMNLP 2026 proceedings 2026.findings-emnlp.832

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.832.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.832/)

**方法重点**：把记忆选择、执行、写入、维护四种决策统一为学生轨迹上的特权后见自蒸馏；快速循环只更新经验库，慢循环把结果校准的记忆反馈写入模型参数。

**机制**：经验按trajectory/tip/skill/tool四层存储。先以任务组内被选与候选未选记忆的结果差及置信因子评分；教师额外看到记忆价值或成功轨迹，学生仅看部署输入并自行采样，每个学生prefix以全词表KL从stop-gradient教师分布蒸馏。stop-gradient不建立教师在全部训练中固定不变，刷新日程未说明。

**任务、设置与指标**：7000训练任务来自AWM3000/Nemotron2000/EnvScaler2000，与主评估域分离；训练型MiniHack比较另加相同域训练。4B/9B骨干，主表十子集；评估经验库从空开始，仅累积当轮成功/失败反馈，无gold解答。三次打乱任务顺序是stream稳健性，非三次训练seed。

**重点结果**：9B的OS65.00对最强记忆基线61.00，AMA-SA52.92对48.00，主表InterCode CTF57.00对53.00。训练型表的Maze27.45/KeyRoom9.80对GRPO23.53/3.92，但Room98.04低100.00。4B去记忆归因的InterCode平均38.67→32.13；主表与训练型表Bash/SQL列值分别保留。

**训练与搜索预算**：8A80080GB、prompt8192、通常40episode步；检索50取20、最低.01、写入top30%、Q30。实际OPD优化器/lr/steps/teacher刷新/GPUh未建立，不借用GRPO基线配置。

**消融与控制**：4B移除记忆归因InterCode平均38.67→32.13；9B主表OS65.00对61.00，AMA-SA52.92对48.00。训练型MiniHack Room98.04低于100.00，不能只引用Maze/KeyRoom优势。

**持续改进对象**：四层trajectory/tip/skill/tool记忆Mt跨任务保留；慢循环还训练选择/执行/写入/维护的统一policy。

**内环**：当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。

**跨轮反馈与外层边界**：检索器、蒸馏目标固定不排除；fast loop即使θ冻结仍持续改写供后续任务使用的repository，slow loop训练其更新行为。

**反馈与评价器**：当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。

**评价权限**：7000train=3000AWM+2000Nemotron+2000EnvScaler；evaluation空库启动累积成功/失败，不用gold。MiniHack另有matched in-domain训练。teacher stop-gradient不说明全程冻结，refresh时间未知。

**验收规则**：当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。

**独立重复单位**：3次任务顺序打乱是stream顺序稳健性，不是3次模型训练

**比较条件与限制**：结果校准归因仍含策略选择的观察偏差，候选控制不等随机因果效应。表1与表2的Bash/SQL数值标签相反，比较限于各表，不能混合。PDF摘要Skill0约5.8%与网页摘要ComplementaryRL约6.45的基线/数值不同，不转用。完整OPD优化器、学习率/步数、教师刷新、训练seed与GPUh未建立。

**实现入口范围**：8A80080GB、prompt8192、通常40episode步；检索50取20、最低.01、写入top30%、Q30。实际OPD优化器/lr/steps/teacher刷新/GPUh未建立，不借用GRPO基线配置。

**章节与结果表**：§3.2–4/Eqs11–16,Algorithm1,Tables1–3;AppendicesC–D/E.1–E.4,Tables4–7

四层trajectory/tip/skill/tool记忆Mt跨任务保留；慢循环还训练选择/执行/写入/维护的统一policy。 当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。 检索器、蒸馏目标固定不排除；fast loop即使θ冻结仍持续改写供后续任务使用的repository，slow loop训练其更新行为。 7000train=3000AWM+2000Nemotron+2000EnvScaler；evaluation空库启动累积成功/失败，不用gold。MiniHack另有matched in-domain训练。teacher stop-gradient不说明全程冻结，refresh时间未知。

## CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf)

作者：Wenhui Zhu; Hejian Sang; Xiwen Chen; Zhipeng Wang; Shayan Mohajer Hamidi; Han Yu; Jingjing Wang; Yuanda Xu; Xuanzhao Dong; Zhengze Zhou; Ran He; Jelena Markovic-Voronov; Kayhan Behdin; Sayan Ghosh; Alborz Geramifard

出处：EMNLP 2026 Findings

所读版本：EMNLP 2026 proceedings 2026.findings-emnlp.843

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.843.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.843/)

**方法重点**：对黑盒教师的on-policy对抗蒸馏分配动态计算：轻量判别器、按状态跳过更新和学生稳定性控制共同使用。

**机制**：GPT-5-Chat缓存回答与当前学生采样组成在线Bradley–Terry判别器训练对，学生以其奖励作GRPO。Qwen2.5-1.5B critic按准确率调更新间隔；actor gate要求判别准确率≥.35、KL与长度在阈值内。奖励乘1−准确率，并混合原始与标准化advantage，token按绝对advantage分位筛选。

**任务、设置与指标**：Qwen2.5的3B/7B/14B和Llama3.2-3B；LMSYS-Chat-1M-Clean子集训练，实际子集条数未知。Dolly/Self-Instruct/Vicuna/LMSYS由GPT-4o评判；验证batch600不等每个测试集题数。

**重点结果**：Qwen7B平均.4959对GAD.4816/base.4665，即约+1.43/+2.94pp；摘要约3%实际对应相对GAD增益。Llama平均.4682略低GAD.4684，16个单集单元赢12个。7B每步212.9→26.1秒，判别更新频率1→.19，平均长度1536→324。

**训练与搜索预算**：verl/GRPO、8H200、vLLM TP2、2epoch、batch256/validation600/minibatch256、4rollout/prompt、prompt2048/response1536/T.8；actor lr1e-6/初始KL.03，critic lr5e-6/warmup80、初始actor:critic更新比3。每50步评估。作者源码入口未建立。

**消融与控制**：7B .4959对GAD.4816/base.4665；Llama.4682低于GAD.4684，16格赢12格。212.9→26.1秒/step同时伴随长度1536→324、判别更新频率1→.19，完整独立消融未建立。

**持续改进对象**：student θ、online discriminator φ及rolling accuracy/KL/length状态跨step保留。

**内环**：cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。

**跨轮反馈与外层边界**：外部teacher答案固定，但监督改进器Dφ不是固定；联合更新与状态驱动调度超过一次性外部专家离线蒸馏。

**反馈与评价器**：cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。

**评价权限**：Qwen2.5-1.5B critic；600验证样本不是测试集规模。7B .4959对GAD .4816；Llama .4682低于.4684。212.9→26.1s/step约8×针对退化baseline，非总成本保证；完整gate阈值未知。

**验收规则**：cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。

**独立重复单位**：独立训练seed、judge顺序与置信区间未知

**比较条件与限制**：8倍每步收益对应基线已发生最大长度退化，不能移用于健康管线或总训练成本。token损失mask本身不建立稀疏反向加速。统一常数平移保持batch方差；实际乘法阻尼/标准化另作解释。独立消融、judge顺序/CI、子集划分及完整门阈值未建立。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：Sections2–5.3/Eqs1–7,Tables1–2;Limitations

student θ、online discriminator φ及rolling accuracy/KL/length状态跨step保留。 cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。 外部teacher答案固定，但监督改进器Dφ不是固定；联合更新与状态驱动调度超过一次性外部专家离线蒸馏。 Qwen2.5-1.5B critic；600验证样本不是测试集规模。7B .4959对GAD .4816；Llama .4682低于.4684。212.9→26.1s/step约8×针对退化baseline，非总成本保证；完整gate阈值未知。

## Skill-Guided Continuation Distillation for GUI Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf)

作者：Zhimin Fan; Hongwei Yu; Yeqing Shen; Haolong Yan; Guozhen Peng; Tianhao Peng; Yudong Zhang; Xiaowen Zhang; Kaijun Tan; Zheng Ge; Xiangyu Zhang; Daxin Jiang

出处：EMNLP 2026 Findings

所读版本：Formal EMNLP2026 Findings PDF;publication October2026;19pages

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1566.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1566/)

**方法重点**：SGCD从当前学生真实到达的偏轨GUI状态收集技能条件成功续段，混合普通成功与专家轨迹作跨轮SFT；更新策略改变下一轮失败状态、技能和训练数据。

**机制**：普通当前策略先执行k步，k1–20，在原环境状态交接给同策略加技能上下文；保留普通失败而技能成功的可恢复样本。Gemini3Pro从成功和失败轨迹构造Continuation Plans、Critical Targets、Failure Traps与Success Criteria。最终状态verifier和LLM质量judge过滤后，保留学生prefix作上下文、mask交接前动作，只对成功技能后续作teacher-forced NLL。混合专家Dexp、普通成功D+和Dcont，再更新策略与采集分布。

**任务、设置与指标**：1432个生成训练任务涉及OS、Office、日常、专业与工作流。OSWorld Verified完整任务成功率与142个失败任务上的continuation成功率单独报告。8B/30B使用Qwen骨干，10B使用STEP骨干；v0→v1数据混合消融与多轮后的最终主结果分开。Table9为9个应用加multi-app，附录F用10 desktop applications表述，两种单位分别保留。

**重点结果**：最终30B完整任务成功率58.4对Instruct31.9；8B为55.1对Instruct32.7/Thinking36.0；10B为53.2对24.1。142任务子集的8B continuation为39.2对18.9、30B为50.3对18.8。v0→v1主结果38.2/18.9，经完整混合升至45.7/29.8，分别是完整SR与continuation SR。8B Professional18低于Thinking21及EvoCUA25。

**训练与搜索预算**：64 H100、8节点，冻结ViT/aligner，仅语言模块AdamW bf16训练。Qwen8B/30B采用SWIFT/Megatron SFT：TP2/SP、micro2/global512、seq10240、lr1e-5/min1e-6、warm.05、2epochs、packing和last-turn mask。STEP10B采用STEPTRON：TP8/PP1/SP、seq131072、micro1/global32、3873iterations约2epochs、lr1e-4/min1e-5、warm200、wd0、β.9/.95、eps1e-8、clip1。作者源码入口未知，正文任务示例仓库单独视作任务资源。

**消融与控制**：v0→v1完整混合的完整SR/continuation SR为45.7/29.8，对38.2/18.9；与多轮最终30B58.4、8B55.1、10B53.2分开。8B Professional18低于Thinking21/EvoCUA25。

**持续改进对象**：更新后的plain policy与按其失败分布刷新skills/continuations跨训练轮保留。

**内环**：policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。

**跨轮反馈与外层边界**：Gemini技能抽取和SFT规则固定；当前policy改变下一轮实际失败状态、可恢复任务集和训练数据。不是仅一次离线固定expert蒸馏。

**反馈与评价器**：policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。

**评价权限**：k1–20；1432training tasks与142failed-task continuation子集分开。64H100；总iterations/trajectories/GPUh/独立seeds未知。NLL只训成功续写、prefix action mask；不声称token-KL/在线RL。

**验收规则**：policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。

**独立重复单位**：模型级总采集轮数、总轨迹、独立训练seed/CI未知；3873仅STEP训练配置

**比较条件与限制**：该方法优化固定成功后续的NLL，未建立在新学生继续执行prefix上的token KL或在线RL反馈；verifier与质量judge依赖执行可判定性和判断可靠性。声明与OSWorld Verified分离，独立语义去重尚未核实。完整benchmark题数、每轮采样M、总轮数、轨迹总数、教师交互量、GPUh及独立seed/CI未明确。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：Continuation collection and masked SFT objective;Section4.5;main/142-task continuation andv0→v1mixture tables;Appendix training configuration,Table9

更新后的plain policy与按其失败分布刷新skills/continuations跨训练轮保留。 policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。 Gemini技能抽取和SFT规则固定；当前policy改变下一轮实际失败状态、可恢复任务集和训练数据。不是仅一次离线固定expert蒸馏。 k1–20；1432training tasks与142failed-task continuation子集分开。64H100；总iterations/trajectories/GPUh/独立seeds未知。NLL只训成功续写、prefix action mask；不声称token-KL/在线RL。

## Procedural Memory Distillation: Online Reflection for Self-Improving Language Models

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1)

作者：Ye Liu; Srijan Bansal; Bo Pang; Yang Li; Zeyu Leo Liu; Yifei Ming; Zixuan Ke; Shafiq Joty; Semih Yavuz

出处：NeurIPS 2026 Main

所读版本：arXiv2607.01480v1,24pages;2026-07-01

first_arxiv_date: 2026-07-01; updated_date: 2026-07-01; first_public_date: 2026-07-01; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2607.01480v1)

[Venue](https://neurips.cc/virtual/2026/poster/148323)

**方法重点**：PMD把学生跨训练批次积累的成功、失败和反馈组织为经验、洞见与行为记忆，用于训练时的条件自教师。当前学生重新采样轨迹，教师在同一学生prefix上提供reverse-KL监督，最终主评估使用无外部记忆的学生。

**机制**：每prompt采8条当前策略轨迹，更新逐题经验与策略/教训洞见；全局行为从语义聚类中抽象并按相关性检索。Eq7把学生prefix分布与同参数策略加记忆/当前反馈的stop-gradient教师作reverse KL。逐题经验最多5成功+3失败，全局行为最多500、默认top3检索，编码器Qwen3-Embedding 0.6B。正文Eq3采用epoch级行为更新，Algorithm1与附录提供batch内或每step上限的调度，实际同步规则需源码。

**任务、设置与指标**：Qwen3-8B与OLMo3-Instruct-7B均关闭thinking。SciKnowEval四学科以答案字母规则打分，报告avg@16；LiveCodeBench v6报告score@4。表10给科学train3901/test434题、代码train924/test131题；正文C.2又写半量unit tests训练/完整v6 tests评估，表10写per-unit-test pass rate，而主文写all-tests-pass稀疏奖励。题目划分与测试用例划分、平均得分与pass-any分别保留，独立语义/时间去重未知。

**重点结果**：科学均值Qwen从SDPO74.4升至77.2、OLMo从69.5至73.3；代码从47.9至51.7及45.0至51.1，对应科学相对3.8%/5.5%、代码相对7.9%/13.6%，与百分点变化区分。Qwen transient记忆科学75.7/代码48.1，完整PMD77.2/51.7；固定记忆65.0/47.5，固定policy54.0/35.9，评价时的记忆可见条件分别解释。16-rollout覆盖分析仍有2–4%问题仅SDPO可解；PMD扩大覆盖与严格集合包含分开。

**训练与搜索预算**：单节点8 H200143GB，FSDP、SGLang0.4，另在GPU7共置同骨干memory extractor；全局行为evolver为GPT-5.4。两域20epochs/batch32/8rollouts/prompt2048/response8192/model18944，每5步验证；科学lr1e-5/warm10/mini32/α.5/top100，代码lr1e-6/warm0/mini1/α1/top20/EMA.01，含per-token IS。全词表Eq7和配置top-k近似分别记录，尾部/归一化约定未知。作者Code未核实；所读v1与2026-12-03的v2及正式论文集版本分别管理。

**消融与控制**：Table3 Qwen science/code：PMD77.2/51.7，Transient75.7/48.1，持久性增1.5/3.6pp；固定记忆65.0/47.5、固定策略54.0/35.9。冻结策略组的提示记忆可见条件与主结果无记忆推理分开。

**持续改进对象**：跨训练批次保留的题级experience/insight、全局behavior库及学生参数。

**内环**：当前学生轨迹与验证反馈更新经验/洞见，记忆条件同策略教师在相同student-prefix上给reverse-KL目标，学生更新后继续采样。

**跨轮反馈与外层边界**：反思/行为抽象、检索提示与优化规则固定；全局行为由GPT-5.4抽象，stop-gradient只固定当次目标。学生extractor权重同步时点未知。

**反馈与评价器**：当前学生轨迹与验证反馈更新经验/洞见，记忆条件同策略教师在相同student-prefix上给reverse-KL目标，学生更新后继续采样。

**评价权限**：Qwen3-8B与OLMo3-Instruct-7B均关闭thinking。SciKnowEval四学科以答案字母规则打分，报告avg@16；LiveCodeBench v6报告score@4。表10给科学train3901/test434题、代码train924/test131题；正文C.2又写半量unit tests训练/完整v6 tests评估，表10写per-unit-test pass rate，而主文写all-tests-pass稀疏奖励。题目划分与测试用例划分、平均得分与pass-any分别保留，独立语义/时间去重未知。

**验收规则**：当前学生轨迹与验证反馈更新经验/洞见，记忆条件同策略教师在相同student-prefix上给reverse-KL目标，学生更新后继续采样。

**独立重复单位**：独立训练seed、CI、总GPUh与完整外部调用预算未知。

**比较条件与限制**：实验以固定题目分布反复训练为主；逐题记忆、全局行为迁移和异质长程工具环境的泛化需分开测试。反捷径规则把biology模式扫描污染约39%降至3%，只代表该过滤器定义。关键词/单例话语分析支持风格变化，不能单独证明因果知识内化；近似160→440token来自手工标注对照片段。8 H200配置的median step37.0→53.6秒为1.45倍、peak54.6→54.9GB，等epoch不等GPU预算。独立训练seed、CI、总GPUh与完整外部行为抽象调用成本未报告。

**实现入口范围**：作者代码入口未知。

**章节与结果表**：v1 §3–4/Eqs1–8、Tables2–3/7/10–11、Figures3–4；AppB/C记忆更新与协议。

PMD在固定训练题分布上反复采样，跨优化步保留题级经验与洞见以及跨题行为库，并将这些状态条件化的同策略教师信号蒸馏到持续更新的学生参数；后续学生尝试再写回记忆，形成训练期程序记忆与策略共同演化的闭环。行为抽象器、检索/提示框架和优化规则保持外部固定，主评估使用无外部记忆的最终学生。

