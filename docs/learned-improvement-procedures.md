# 学习改进程序：参数、经验与验证边界

[目录](../README.md) · [数据与协议](dataset-protocols.md) · [方法比较](mechanism-comparison.md)

## 改进程序本身留下什么

[MoH](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html)更新后续调用的meta-optimizer，[SISL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html)在改进策略、在线数据和skill重训之间保留跨阶段反馈，[Agentic Proposing](https://proceedings.mlr.press/v306/jiao26f.html)用技能熟练度状态改变后续提案课程。实验可以分别重置改进器、技能库和课程状态，固定目标模型、任务和总评价预算，检验哪一层积累带来收益。Agentic Proposing的prober固定，更新的是proposer与外部mastery状态，最终QA对另训downstream solver；各角色的训练权限分别记录。

## 学习记忆维护函数与保留事实的不同层次

[Memory-R2](https://neurips.cc/virtual/2026/poster/152449)以QA反馈训练共享extractor/manager参数，global trajectory内跨session保留M，局部rerollout从anchor之前的M重启。[Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html)让冻结agent团队使用由controller学习的准入规则，每个输入重新建bank，跨独立输入保留的是controller参数。比较时分别冻结学习后的维护函数、清空bank和替换旧经验，区分参数学习、当前上下文和持久经验的贡献。Memory-R2的8/16/32 session日程是预定课程；L2S的33个dev训练任务与181个heldout test任务、165个GAIA validation任务分别统计。

## 图状态、技能优化与可执行规格

[MAGE](https://neurips.cc/virtual/2026/poster/150998)把图状态与任务/技能bandit的反馈联结，使冻结backbone使用不断改写的检索经验。[PACE](https://neurips.cc/virtual/2026/poster/149670)协调prompt改进和control-logic更新，[SkillOpt](https://neurips.cc/virtual/2026/poster/151264)另保留optimizer-side meta-skill，[SpecForge](https://neurips.cc/virtual/2026/poster/148372)用执行失败改善可复用代码规格。按更新对象比较这些程序时，固定采样和验证预算，记录回滚、保留与筛选准则。MAGE的1.91%/2.12%调用率、PACE验证池与seed叙述、SkillOpt的4:1:5/2:1:7划分冲突保持各自来源；SpecForge构造规格前可见完整代码，包括后续target实现，迁移解释须保留这一暴露条件。

## 把参考置信权重作为明确的优化对照

[OWPO](https://proceedings.mlr.press/v306/yang26ay.html)用reference概率和advantage符号改变token权重，pi_old仍用于importance ratio。每stage按AIME24选择的checkpoint成为后续reference，这会重新划分需要放大或缩小的token区域。它提供有用的策略优化对照；比较中分别控制reference更新、checkpoint选择权限和完整阶段预算，单独测量经验库、技能程序或改进器状态的变化。

## 逐篇机制、实验协议与资源

## Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory

[Paper](https://proceedings.mlr.press/v306/li26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf) · [Code](https://github.com/LISijia-dev/H-EPM)

作者：Sijia Li; Yuchen Huang; Zifan Liu; Zijian Li; Jingjing Fu; Lei Song; Jiang Bian; Jun Zhang; Rui Wang

出处：ICML 2026

所读版本：pmlr-v306-li26bn

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf)

[Venue](https://proceedings.mlr.press/v306/li26bn.html)

**方法重点**：H-EPM 将成功轨迹中的工具转移写入有向图；边保存工具间的程序权重与可选的情境摘要。同一转移可累积多个状态摘要，避免只检索整条轨迹。

**机制**：智能体自主调用摘要工具时，以当前摘要相似度推荐 top-2 后继工具；未调用时按边权推荐。RL rollout 以 skip rate 随机跳过程序建议，并把新成功轨迹在线写回图。持久图与策略共同随反馈演进。

**任务、设置与指标**：τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

**重点结果**：Qwen3-4B 的 τ²-Bench 推理准确率0.158→0.232；RL 的标准GRPO0.178，H-EPM pskip=1.0 为0.223。τ-Bench GRPO0.510，pskip=0.9 为0.558；ToolSandbox GRPO0.503，pskip=0.8 为0.522。表4 top-k=1/2/3 对比支持 k=2；去掉状态或权重均下降。

**训练与搜索预算**：τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

**消融与控制**：Qwen3-4B 的 τ²-Bench 推理准确率0.158→0.232；RL 的标准GRPO0.178，H-EPM pskip=1.0 为0.223。τ-Bench GRPO0.510，pskip=0.9 为0.558；ToolSandbox GRPO0.503，pskip=0.8 为0.522。表4 top-k=1/2/3 对比支持 k=2；去掉状态或权重均下降。

**持续改进对象**：工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

**内环**：智能体自主调用摘要工具时，以当前摘要相似度推荐 top-2 后继工具；未调用时按边权推荐。RL rollout 以 skip rate 随机跳过程序建议，并把新成功轨迹在线写回图。持久图与策略共同随反馈演进。

**跨轮反馈与外层边界**：工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

**反馈与评价器**：工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

**评价权限**：τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

**验收规则**：智能体自主调用摘要工具时，以当前摘要相似度推荐 top-2 后继工具；未调用时按边权推荐。RL rollout 以 skip rate 随机跳过程序建议，并把新成功轨迹在线写回图。持久图与策略共同随反馈演进。

**总成本口径**：τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

**比较条件与限制**：在线 ACEBench 与离线建图测试的学习条件不同；不能把测试期在线收益写成全冻结零样本迁移。表2标题称五个基准但实际显示三个列；保留实际列。ToolNet 为作者重实现。公开代码入口可确认存在于首面，源码完整性与运行环境未知。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-li26bn；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8

工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

## Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents

[Paper](https://proceedings.mlr.press/v306/mi26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf) · [Code](https://github.com/Miracle1207/Skill-Pro)

作者：Qirui Mi; Zhijian Ma; Mengyue Yang; Haoxuan Li; Yisen Wang; Haifeng Zhang; Jun Wang

出处：ICML 2026

所读版本：pmlr-v306-mi26d

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf)

[Venue](https://proceedings.mlr.press/v306/mi26d.html)

**方法重点**：Skill-Pro 学习持久自然语言技能池，每项技能由激活条件、执行程序与终止条件构成；LLM 参数与技能选择器固定。

**机制**：当前技能策略产生新轨迹，逐轨迹归因生成三个组件的语义梯度，批量聚合后修订候选。以旧轨迹动作在新/旧技能条件下的似然比和 return-to-go 优势计算 PPO-style clipped gate，best-of-N 候选须分数>0 才接纳。

**任务、设置与指标**：ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

**重点结果**：表1 技能池816 tokens、平均102 tokens/技能、每步额外273±5 tokens、检索比例0.591±0.016；表2 ALFWorld Train0.900±0.105/OOD0.909±0.287。Mastermind return0.606，去 NP-PPO 为0.482、去 gate0.453、FIFO0.439。表3 FIFO online score=-0.0064。

**训练与搜索预算**：ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

**消融与控制**：表1 技能池816 tokens、平均102 tokens/技能、每步额外273±5 tokens、检索比例0.591±0.016；表2 ALFWorld Train0.900±0.105/OOD0.909±0.287。Mastermind return0.606，去 NP-PPO 为0.482、去 gate0.453、FIFO0.439。表3 FIFO online score=-0.0064。

**持续改进对象**：跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

**内环**：当前技能策略产生新轨迹，逐轨迹归因生成三个组件的语义梯度，批量聚合后修订候选。以旧轨迹动作在新/旧技能条件下的似然比和 return-to-go 优势计算 PPO-style clipped gate，best-of-N 候选须分数>0 才接纳。

**跨轮反馈与外层边界**：跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

**反馈与评价器**：跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

**评价权限**：ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

**验收规则**：当前技能策略产生新轨迹，逐轨迹归因生成三个组件的语义梯度，批量聚合后修订候选。以旧轨迹动作在新/旧技能条件下的似然比和 return-to-go 优势计算 PPO-style clipped gate，best-of-N 候选须分数>0 才接纳。

**总成本口径**：ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

**比较条件与限制**：PPO-style gate 是旧样本上的替代评价，正分并不自动保证真实新分布单调改善；语义更新与检索的固定设计边界须保留。正文 FIFO 叙述-0.0018 与表3 -0.0064 不一致，两值按出处保留。Extreme return0.333 低于 G-Memory0.356，不能称每列最优。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-mi26d；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8

跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

## Anchored Self-Play for Code Repair

[Paper](https://proceedings.mlr.press/v306/choi26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf) · [Code](https://github.com/cchoi1/anchored_self_play)

作者：Caroline Choi; Zeyneb Kaya; Shirley Wu; Tengyu Ma; Tatsunori Hashimoto; Ludwig Schmidt

出处：ICML 2026

所读版本：pmlr-v306-choi26f

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf)

[Venue](https://proceedings.mlr.press/v306/choi26f.html)

**方法重点**：Anchored Self-Play 用共享参数的 generator/fixer 联合学习代码错误生成与修复，当前 fixer 的通过率驱动后续错误难度，锚定机制约束合成错误分布。

**机制**：每题G=4个错误，每错误K=4个修复，以单元测试验证；generator 奖励适中难度的可运行错误，fixer 奖励全测试通过。参考错误混入 fixer，混入时不更新 generator；diff 的 voyage-code-3 kNN 相似度经运行基线中心化后加入 generator 奖励。

**任务、设置与指标**：BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

**重点结果**：§6 报 ASP 较 self-play 整体+7.0pp/+24%相对，较fixer-only+8.2pp/+29%；Qwen-7B错误+12.6pp/+145%，GPT-OSS-20B错误+8.7pp/+69%；human-edited+5.5pp/+17.5%，human+1.3pp/+2.0%。

**训练与搜索预算**：BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

**消融与控制**：§6 报 ASP 较 self-play 整体+7.0pp/+24%相对，较fixer-only+8.2pp/+29%；Qwen-7B错误+12.6pp/+145%，GPT-OSS-20B错误+8.7pp/+69%；human-edited+5.5pp/+17.5%，human+1.3pp/+2.0%。

**持续改进对象**：共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

**内环**：每题G=4个错误，每错误K=4个修复，以单元测试验证；generator 奖励适中难度的可运行错误，fixer 奖励全测试通过。参考错误混入 fixer，混入时不更新 generator；diff 的 voyage-code-3 kNN 相似度经运行基线中心化后加入 generator 奖励。

**跨轮反馈与外层边界**：共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

**反馈与评价器**：共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

**评价权限**：BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

**验收规则**：每题G=4个错误，每错误K=4个修复，以单元测试验证；generator 奖励适中难度的可运行错误，fixer 奖励全测试通过。参考错误混入 fixer，混入时不更新 generator；diff 的 voyage-code-3 kNN 相似度经运行基线中心化后加入 generator 奖励。

**总成本口径**：BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

**比较条件与限制**：摘要称平均+7.2pp/+25%，正文§6为+7.0pp/+24%，按出处分别保留；不能合并数值。参考错误需要人工/LM数据，测试反馈可见。参考池与任务拆分防泄漏的设置保留，独立复现状态未知。PDF署名 Zeyneb Kaya 与正式缓存 Zeyneb N. Kaya 分字段保存。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-choi26f；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6

共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

## OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards

[Paper](https://proceedings.mlr.press/v306/lee26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)

作者：Seungyoo Lee; Giung Nam; Hyungi Lee; Juho Lee

出处：ICML 2026

所读版本：pmlr-v306-lee26ay

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)

[Venue](https://proceedings.mlr.press/v306/lee26ay.html)

**方法重点**：OCNR 以求解器表征中的 Seen Detector 原型记录跨轮已训练支持，给出题器奖励1-SEEN，防止重复问题导致迭代退化。

**机制**：SEEN=exp(-||h(q)-ws||²/τ)，采用局部距离而非半空间 sigmoid。首轮先无 OCNR warm-start；后续筛选候选等分 seen/unseen，仅seen更新solver；更新后的solver表征训练原型BCE并跨轮EMA，再以base reward+λnov OCNR更新questioner。

**任务、设置与指标**：主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

**重点结果**：R-Zero表1平均第3轮峰值49.07后第5轮45.27；OCNR第1/2轮44.43/46.32 低于基线46.50/48.10，之后49.63→50.90→52.22。第5轮AIME25为14.48、AIME24为15.42。

**训练与搜索预算**：主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

**消融与控制**：R-Zero表1平均第3轮峰值49.07后第5轮45.27；OCNR第1/2轮44.43/46.32 低于基线46.50/48.10，之后49.63→50.90→52.22。第5轮AIME25为14.48、AIME24为15.42。

**持续改进对象**：求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

**内环**：SEEN=exp(-||h(q)-ws||²/τ)，采用局部距离而非半空间 sigmoid。首轮先无 OCNR warm-start；后续筛选候选等分 seen/unseen，仅seen更新solver；更新后的solver表征训练原型BCE并跨轮EMA，再以base reward+λnov OCNR更新questioner。

**跨轮反馈与外层边界**：求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

**反馈与评价器**：求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

**评价权限**：主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

**验收规则**：SEEN=exp(-||h(q)-ws||²/τ)，采用局部距离而非半空间 sigmoid。首轮先无 OCNR warm-start；后续筛选候选等分 seen/unseen，仅seen更新solver；更新后的solver表征训练原型BCE并跨轮EMA，再以base reward+λnov OCNR更新questioner。

**总成本口径**：主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

**比较条件与限制**：嵌入距离的新颖性为已用训练支持的代理，不能等同语义真新问题或正确标签。早期收益较低及伪标签噪声边界保留；完整附录超参数和运行环境未知。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读版本 pmlr-v306-lee26ay；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6

求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

## Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents

[Paper](https://proceedings.mlr.press/v306/li26bo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf) · [Code](https://github.com/superlj666/TSGD)

作者：Jian Li; Hua Huang

出处：ICML 2026

所读版本：pmlr-v306-li26bo

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf)

[Venue](https://proceedings.mlr.press/v306/li26bo.html)

**方法重点**：TSGD 将容量受限的条件—策略经验库Φ作为冻结LLM的外部学习变量；失败触发ADD/EDIT/DELETE文本梯度，后续问题检索修订后的规则。

**机制**：本地验证须修正当前失败，全局验证在语义相关验证子集约5–10题上要求Score(Φ′)-Score(Φ)>-ε；每约50样本聚类、合并、全局剪枝，使|Φ|≤B。读写锁保护异步库更新。

**任务、设置与指标**：2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

**重点结果**：Grok-4.1 MATH Level5总准确率49.30→68.0，即+18.70pp；AIME24 41.46→55.0、AIME25 31.77→45.0。表2全系统容量27条、Pass@1=58.33/Pass@8=97.22，初始化容量533、Pass@1=55.67；仅verification容量204、Pass@8=98.08，后者在Pass@8更高。McNemar n=1018,p<10^-4。

**训练与搜索预算**：2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

**消融与控制**：Grok-4.1 MATH Level5总准确率49.30→68.0，即+18.70pp；AIME24 41.46→55.0、AIME25 31.77→45.0。表2全系统容量27条、Pass@1=58.33/Pass@8=97.22，初始化容量533、Pass@1=55.67；仅verification容量204、Pass@8=98.08，后者在Pass@8更高。McNemar n=1018,p<10^-4。

**持续改进对象**：跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

**内环**：本地验证须修正当前失败，全局验证在语义相关验证子集约5–10题上要求Score(Φ′)-Score(Φ)>-ε；每约50样本聚类、合并、全局剪枝，使|Φ|≤B。读写锁保护异步库更新。

**跨轮反馈与外层边界**：跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

**反馈与评价器**：跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

**评价权限**：2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

**验收规则**：本地验证须修正当前失败，全局验证在语义相关验证子集约5–10题上要求Score(Φ′)-Score(Φ)>-ε；每约50样本聚类、合并、全局剪枝，使|Φ|≤B。读写锁保护异步库更新。

**总成本口径**：2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

**比较条件与限制**：验证容忍ε允许轻微局部回退，5–10题子集不能保证全分布无损。理论单调要求每个接受更新期望增益≥γ>0，非门控实测保证；B log|V*|界需有限有效字符串空间，未规定长度时界不能直接数值化；O(K logK)仅理想原子技能假设。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-li26bo；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7

跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

## Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks

[Paper](https://proceedings.mlr.press/v306/shao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf) · [Code](https://sh-jj.github.io/NSI)

作者：Jie-Jing Shao; Haiyan Yin; Yueming Lyu; Xingrui Yu; Lan-Zhe Guo; Ivor W. Tsang; James T. Kwok; Yu-Feng Li

出处：ICML 2026

所读版本：pmlr-v306-shao26i

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf)

[Venue](https://proceedings.mlr.press/v306/shao26i.html)

**方法重点**：NSI 将轨迹升格为持久神经符号技能图：LLM将观察落到谓词，符号解释器通过变量绑定、条件分支、循环及动作节点执行；技能库可在线修补。

**机制**：离线先做逐轨迹一致性修订，再贪心跨轨迹合并，候选须扩大经验可行区域且保持已有一致性。在线失败节点返回逻辑诊断，反思planner执行恢复轨迹；恢复成功则将新分支暂接原图，后续重复成功才永久固化；恢复失败则缩小docstring可行条件。

**任务、设置与指标**：GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

**重点结果**：全NSI ALFWorld98.0±1.2%，WebShop score76.5±1.2%/success44.5±1.5%，TextCraft95.2±0.8%；无online honing为93.5±1.9、58.8±1.8/30.5±1.5、78.5±2.5。每技能约7.4原子步，是高层规划压缩而非全任务步数变少的保证。

**训练与搜索预算**：GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

**消融与控制**：全NSI ALFWorld98.0±1.2%，WebShop score76.5±1.2%/success44.5±1.5%，TextCraft95.2±0.8%；无online honing为93.5±1.9、58.8±1.8/30.5±1.5、78.5±2.5。每技能约7.4原子步，是高层规划压缩而非全任务步数变少的保证。

**持续改进对象**：持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

**内环**：离线先做逐轨迹一致性修订，再贪心跨轨迹合并，候选须扩大经验可行区域且保持已有一致性。在线失败节点返回逻辑诊断，反思planner执行恢复轨迹；恢复成功则将新分支暂接原图，后续重复成功才永久固化；恢复失败则缩小docstring可行条件。

**跨轮反馈与外层边界**：持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

**反馈与评价器**：持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

**评价权限**：GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

**验收规则**：离线先做逐轨迹一致性修订，再贪心跨轨迹合并，候选须扩大经验可行区域且保持已有一致性。在线失败节点返回逻辑诊断，反思planner执行恢复轨迹；恢复成功则将新分支暂接原图，后续重复成功才永久固化；恢复失败则缩小docstring可行条件。

**独立重复单位**：技能方法3次运行mean±std。

**总成本口径**：GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

**比较条件与限制**：历史轨迹一致不等于未见状态形式验证；暂定分支固化次数未知。手工谓词接口瓶颈及感知误差保留。实际首面 Ivor W. Tsang/James T. Kwok，与缓存省略中间名版本分字段。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-shao26i；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8,9

持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

## Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates

[Paper](https://proceedings.mlr.press/v306/li26cv.html) · [PDF](https://arxiv.org/pdf/2601.18510v4) · [Code](https://github.com/liushiliushi/JitRL)

作者：Yibo Li; Zijie Lin; Ailin Deng; Xuan Zhang; Yufei He; Shuo Ji; Tri Cao; Bryan Hooi

出处：ICML 2026

所读版本：2601.18510v4

first_arxiv_date: 2026-01-26T14:16:51Z; updated_date: 2026-09-27; first_public_date: 2026-01-26T14:16:51Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2601.18510v4)

[Venue](https://proceedings.mlr.press/v306/li26cv.html)

**方法重点**：JitRL把已完成轨迹写成抽象状态/动作/折扣回报三元组，近邻估计动作价值和优势，并以z′=z+βÂ调整冻结模型候选logit。

**机制**：每episode结束LLM evaluator产生逐步奖励并计算折扣return，经验写回持久库；新候选与历史动作共同供后续决策。索引token log-prob与语言化置信两接口分开。

**任务、设置与指标**：WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。 WebArena每题5次，Avg46.98/第5次Final51.35；Jericho三游戏50episode、原始分数；同骨干离线WebArenaLite165题；同Qwen32B Jericho控制；候选3/k10；同任务再尝试、跨任务库及离线heldout三协议分开

**重点结果**：WebArena Avg46.98/Final51.35；同Llama离线无测试适应40.88 < WebRL46.06。理论精确最优解仅固定候选集/已估优势的KL目标。

**训练与搜索预算**：WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

**消融与控制**：WebArena Avg46.98/Final51.35；同Llama离线无测试适应40.88 < WebRL46.06。理论精确最优解仅固定候选集/已估优势的KL目标。

**持续改进对象**：跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

**内环**：每episode结束LLM evaluator产生逐步奖励并计算折扣return，经验写回持久库；新候选与历史动作共同供后续决策。索引token log-prob与语言化置信两接口分开。

**跨轮反馈与外层边界**：跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

**反馈与评价器**：跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

**评价权限**：WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

**验收规则**：每episode结束LLM evaluator产生逐步奖励并计算折扣return，经验写回持久库；新候选与历史动作共同供后续决策。索引token log-prob与语言化置信两接口分开。

**总成本口径**：WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

**比较条件与限制**：一致性要求覆盖、零均噪声、k增长且k/N→0及慢策略漂移；固定k10和LLM奖励不自动满足。GPU训练估算与API成本分开。 精确解只针对固定候选/估计优势的KL目标；一致性要求零均噪声、k增长且k/N趋零、各动作覆盖和慢策略漂移，固定k10与LLM奖励不自动满足。主Gemini对WebRL70B跨骨干；同Llama离线无测试适应40.88低于WebRL46.06，已有控制须保留。成本GPU训练估计与API量分列。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。

**版本说明**：所读版本 2601.18510v4；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5

跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

## GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation

[Paper](https://neurips.cc/virtual/2026/poster/155907) · [PDF](https://arxiv.org/pdf/2605.21605v2) · [Code](https://github.com/MeiGen-AI/GenEvolve)

作者：Sixiang Chen; Zhaohu Xing; Tian Ye; Xinyu Geng; Yunlong Lin; Jianyu Lai; Xuanhua He; Fuxiang Zhai; Jialin Gao; Lei Zhu

出处：NeurIPS 2026

所读版本：2605.21605v2

first_arxiv_date: 2026-05-20; updated_date: 2026-05-22; first_public_date: 2026-05-20; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.21605v2)

[Venue](https://neurips.cc/virtual/2026/poster/155907)

**方法重点**：GenEvolve以工具轨迹生成有序参考图与生成指令程序；图像/文本奖励和诊断将best/worst轨迹差异转成五槽经验，供训练中privileged teacher指导当前student。

**机制**：经验库按源prompt embedding检索完整五槽bundle，匹配search/knowledge/reference/prompt/failure经验；dynamic经验只训练使用，部署保留静态技能工具。teacher不新生成轨迹，而在带经验上下文重打分同一student token，stop-gradient后与GRPO联合蒸馏。

**任务、设置与指标**：Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

**重点结果**：Qwen-Image-Edit-2511上的KScore0.3493→0.3663，visual0.1050→0.1338；NanoBananaPro迁移0.5481→0.5739。文本维度SFT0.4934→全方法0.4907存在回退；不能全指标提升。 WISE为0.82；无经验GRPO为0.3548。

**训练与搜索预算**：Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

**消融与控制**：Qwen-Image-Edit-2511上的KScore0.3493→0.3663，visual0.1050→0.1338；NanoBananaPro迁移0.5481→0.5739。文本维度SFT0.4934→全方法0.4907存在回退；不能全指标提升。

**持续改进对象**：跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

**内环**：经验库按源prompt embedding检索完整五槽bundle，匹配search/knowledge/reference/prompt/failure经验；dynamic经验只训练使用，部署保留静态技能工具。teacher不新生成轨迹，而在带经验上下文重打分同一student token，stop-gradient后与GRPO联合蒸馏。

**跨轮反馈与外层边界**：跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

**反馈与评价器**：跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

**评价权限**：Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

**验收规则**：经验库按源prompt embedding检索完整五槽bundle，匹配search/knowledge/reference/prompt/failure经验；dynamic经验只训练使用，部署保留静态技能工具。teacher不新生成轨迹，而在带经验上下文重打分同一student token，stop-gradient后与GRPO联合蒸馏。

**总成本口径**：Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

**比较条件与限制**：生成GT过滤与source-prompt近邻可能引入judge/模板相似偏差；top10%采样非全token精确KL。所读稿为2605.21605v2，正式NeurIPS录用与稿件修订日期分开。

**实现入口范围**：已核固定版本仅提供推断/运行时选中文件；SDL/GRPO训练实现未归档核实。

**版本说明**：所读版本 2605.21605v2；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,6,7,8

跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

## ExpWeaver: LLM Agents Learn from Experience via Latent RAG

[Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Code](https://github.com/ulab-uiuc/ExpWeaver)

作者：Tao Feng; Tianyang Luo; Jingjun Xu; Zhigang Hua; Yan Xie; Shuang Yang; Ge Liu; Jiaxuan You

出处：ICML 2026

所读版本：pmlr-v306-feng26i

first_public_date: 2026-05-31T06:11:07Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)

[Venue](https://proceedings.mlr.press/v306/feng26i.html)

**方法重点**：ExpWeaver 将成功/失败经验摘要编码为同一LLM末token隐向量；每生成步检索Top-K经验、门控融合隐状态，GRPO共同学习策略及经验模块。 ExpWeaver将经验摘要编码为LLM末层向量，逐解码步检索并经集合聚合与门控残差融合，使经验检索通过隐藏状态进入生成和候选排序。

**机制**：算法1从空库开始，当前G个输出得到reward后生成摘要并入库，后续iteration使用已有库；同参数经验嵌入随训练自然偏向近期版本。式9以固定可学习query u聚合已选集合，当前state影响TopK和gate，不是集合内再次state-query attention。 同一LLM编码训练中的成功/失败摘要，FAISS按归一化末层向量内积取K3；当前隐藏状态选候选集。打印式9用固定可学query u聚合已选集合，再匹配经验向量与当前状态范数，按保留门/输入门融合。状态通过TopK、缩放与门起作用，集合固定时u不直接依当前状态变化。Qwen2.5-3B、LoRA rank32/alpha64，GRPO G4/KL .005，最大prompt/completion各1024，4×A6000；新模块与LoRA共同更新，每套Generic/Sci/Rec独立训练模型。

**任务、设置与指标**：Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。 13任务为10通用QA/数学/代码、1化学、2推荐。表25七通用数据750/300/450划分，GPQA99/39/60、HumanEval+65/26/39、MBPP+132/52/80；推荐各329/131/197。表2平均78.25对HRPO74.04，但HumanEval+72.00低74.36。化学69.58对Search-R1 63.78；零迁移58.67对50.44，相差8.23百分点、相对16.32%；few-shot62.44对54.20，相差8.24点、相对15.20%。推荐NDCG/MRR与QA命中分开。QA图2 token412对Search-R1 1210，未等同全链墙钟。 作者重划13任务：Generic七集各450测试+GPQA60/HumanEval+39/MBPP+80；Chem450；Movie/Music各197，20历史预测第21项，NDCG10/MRR。3B LoRA32/G4/4A6000；零样本Chem58.67 vs50.44=8.23pp/16.32%相对，fewshot含目标参数微调62.44 vs54.20；非跨模型技能转移 Movie/Music推荐用20条历史交互预测第21项；6.8%相对增益以SearchR1为比较基线，HRPO另列。

**重点结果**：既有核表 weightedavg78.25 vsHRPO74.04，但HumanEval+72<74.36；零迁移58.67 vs50.44=8.23pp，fewshot62.44 vs54.20=8.24pp；token412 vsSearchR1 1210不等于wall-clock。

**训练与搜索预算**：Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

**消融与控制**：既有核表 weightedavg78.25 vsHRPO74.04，但HumanEval+72<74.36；零迁移58.67 vs50.44=8.23pp，fewshot62.44 vs54.20=8.24pp；token412 vsSearchR1 1210不等于wall-clock。

**持续改进对象**：持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

**内环**：算法1从空库开始，当前G个输出得到reward后生成摘要并入库，后续iteration使用已有库；同参数经验嵌入随训练自然偏向近期版本。式9以固定可学习query u聚合已选集合，当前state影响TopK和gate，不是集合内再次state-query attention。

**跨轮反馈与外层边界**：持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

**反馈与评价器**：持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

**评价权限**：Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

**验收规则**：算法1从空库开始，当前G个输出得到reward后生成摘要并入库，后续iteration使用已有库；同参数经验嵌入随训练自然偏向近期版本。式9以固定可学习query u聚合已选集合，当前state影响TopK和gate，不是集合内再次state-query attention。

**总成本口径**：Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

**比较条件与限制**：式12缩放不保证整体范数精确保持；库容量/Mmin实际值、重复样本隔离、seed、测试冻结未知，不能从算法图推断。Sci正文Chem-TDC与表26PharmaBench命名差异保留；150K化合物标签不是QA样本量。 算法1写每组全部G条入库，实施段写随机1条；容量/Mmin、历史key重编码、测试是否冻结写入、种子和重复题隔离未完整明确，需据配置核对。正文1500每数据集的概述以表25—27的小任务数为准；表26称PharmaBench而主文Chem-TDC，数据来源需分别确认，约15万化合物属性标注不作实验QA数。打印式12门控混合一般不精确保范数，例如一维h=e=1、输入门.5、a=.99时范数1.06053368；实际先匹配向量尺度，保留经验检索/门控机制而不沿用精确不变量表述。TopK离散选择与全部历史表示可微另需证据。token节省未覆盖逐步检索、摘要、编码和训练费用；few-shot有域内微调，原始任务预训练泄漏及长期更新另验。 训练仍要文本总结/参考答案，FIFO不是按可信度退役；参数演化下旧向量重编码及测试库冻结/标签路径未充分交代。算法每组写全G，实验实现说明却随机写1条，代码未取得无法核对。图2只计查询token未报显存/总延迟；Generic78.25按样本量加权、非十集宏均值73.91；6.8%相对SearchR1而非更高的HRPO。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 pmlr-v306-feng26i；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5

持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

## Structurally Aligned Subtask-Level Memory for Software Engineering Agents

[Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

作者：Kangning Shen; Jingyuan Zhang; Chenxi Sun; Wencong Zeng; Yang Yue

出处：ICML 2026

所读版本：pmlr-v306-shen26ad

first_public_date: 2026-02-25T06:13:25Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

[Venue](https://proceedings.mlr.press/v306/shen26ad.html)

**方法重点**：子任务记忆以功能类别与当前局部意图索引可迁移经验，类别过滤后Top1检索，避免全局问题相似但阶段不匹配。

**机制**：每子任务结束，同骨干extractor评判执行并抽取成功模式/失败规避，追加(z,d,e)到持久库；后续任务复用。ANALYZE/REPRODUCE/EDIT/VERIFY是修bug实例化类别，可按新任务调整。

**任务、设置与指标**：SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。 SWE-bench Verified500题，空库在线流、3打乱顺序、temp0；四基座平均提升4.7pp；Claude3.7完整56.1/结构提示53.2/无类别53.8/原轨迹53.4；FEA-Bench Lite183/200可跑、3次平均28→34；仓库不交296构库/204固定库测试110→118；抽样200静态/187检索质量 静态质量审查抽样200条记忆，类别对齐、可迁移性与可执行性均超过95%；动态审查187条检索记忆，63.6%直接相关、19.8%部分相关、16.6%无关，4.8%被判可能误导。记忆条目与基准issue、完整评估流分别计量。

**重点结果**：GeminiFlash36.3±0.76→41.9±1.17；GeminiPro53.5±1.21→60.3±1.29；Claude3.7 52.2±0.72→56.1±1.33；Claude4 63.5±0.81→65.8±0.92。Claude3.7结构only53.2/无category53.8/raw53.4低于full56.1。

**训练与搜索预算**：SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

**消融与控制**：GeminiFlash36.3±0.76→41.9±1.17；GeminiPro53.5±1.21→60.3±1.29；Claude3.7 52.2±0.72→56.1±1.33；Claude4 63.5±0.81→65.8±0.92。Claude3.7结构only53.2/无category53.8/raw53.4低于full56.1。

**持续改进对象**：跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

**内环**：每子任务结束，同骨干extractor评判执行并抽取成功模式/失败规避，追加(z,d,e)到持久库；后续任务复用。ANALYZE/REPRODUCE/EDIT/VERIFY是修bug实例化类别，可按新任务调整。

**跨轮反馈与外层边界**：跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

**反馈与评价器**：跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

**评价权限**：SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

**验收规则**：每子任务结束，同骨干extractor评判执行并抽取成功模式/失败规避，追加(z,d,e)到持久库；后续任务复用。ANALYZE/REPRODUCE/EDIT/VERIFY是修bug实例化类别，可按新任务调整。

**独立重复单位**：三个完整流独立运行，seed改变任务顺序。

**总成本口径**：SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

**比较条件与限制**：实际各骨干平均绝对提升(5.6+6.8+3.9+2.3)/4=4.65pp，文中约4.7pp；步骤预算不等token/API成本。自判抽取与append-only不提供污染退役保证。另有repository-heldout固定库迁移与feature任务评估。 Best@3是三条完整流的最佳Pass1，不是逐题三试通过率。类别是动态功能模式而非固定四步通用本体；已有三/五类与非规范流程检查。步数含提炼不等总token/费用相等；LLM自判与append-only不能替代长期可信度/退休验证。代表性运行的后段收益和按基线步数分层不证明普适长期因果趋势。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读版本 pmlr-v306-shen26ad；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6; PDF p. 9 memory-quality paragraph

跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

## Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Paper](https://neurips.cc/virtual/2026/poster/152449) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

作者：Sikuan Yan; Ahmed Bahloul; Ercong Nie; Susanna Schwarzmann; Riccardo Trivisonno; Volker Tresp; Yunpu Ma

出处：NeurIPS 2026

所读版本：2605.21768v1

first_arxiv_date: 2026-05-20T22:02:00Z; updated_date: 2026-05-20; first_public_date: 2026-05-20T22:02:00Z; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.21768v1)

[Venue](https://neurips.cc/virtual/2026/poster/152449)

**方法重点**：Memory-R2 学习共享参数的fact extractor/manager，逐chunk执行INSERT/UPDATE/DELETE；事实库跨session持久，QA质量与压缩惩罚训练真正改变的记忆更新策略。

**机制**：LoGo-GRPO全局终端bank奖励按证据session分配，local在共享前驱bank重新rollout当前session，只比较同起始状态；invocation级长度归一，8→16→32预定session课程，各阶段用验证最佳checkpoint初始化。 共享参数抽取器/管理器交替分块构建记忆，以终局全局回报加同一中间记忆起点的局部会话重采样训练；按调用长度归一化，并用8→16→32会话课程稳定优化。

**任务、设置与指标**：LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。 LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

**重点结果**：三次报告运行平均主表全7B F1/B1/J=50.60/44.01/80.99，120Banswerer变体49.67/43.77/87.10；Memory-R1=43.14/36.44/61.51。指标 F1/BLEU1/LLMjudge 分开；M-Fail只统计所需source location ID缺失。

**训练与搜索预算**：LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

**消融与控制**：三次报告运行平均主表全7B F1/B1/J=50.60/44.01/80.99，120Banswerer变体49.67/43.77/87.10；Memory-R1=43.14/36.44/61.51。指标 F1/BLEU1/LLMjudge 分开；M-Fail只统计所需source location ID缺失。

**持续改进对象**：学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

**内环**：LoGo-GRPO全局终端bank奖励按证据session分配，local在共享前驱bank重新rollout当前session，只比较同起始状态；invocation级长度归一，8→16→32预定session课程，各阶段用验证最佳checkpoint初始化。

**跨轮反馈与外层边界**：学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

**反馈与评价器**：学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

**评价权限**：LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

**验收规则**：LoGo-GRPO全局终端bank奖励按证据session分配，local在共享前驱bank重新rollout当前session，只比较同起始状态；invocation级长度归一，8→16→32预定session课程，各阶段用验证最佳checkpoint初始化。

**独立重复单位**：三次报告运行；独立训练seed未知。

**总成本口径**：LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

**比较条件与限制**：局部rerollout对比候选操作轨迹，不是逐条现存记忆删除因果效应。固定训练数据和预定课程不等无约束自我修改学习程序；部分†基线来源Memory-R1，使用不同拆分。实际读2605.21768v1，形式录用另记。 式16为按step importance ratio的dual-clipped surrogate，负advantage附加c>1截断；式17对global/local有效调用均分，再减token entropy、加token KL。local终止bank用Qt在t的压缩预算，global终端MT用Qt在T的预算，不同于全局全QA平均后同奖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。

**版本说明**：所读版本 2605.21768v1；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,14

学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

## MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs

[Paper](https://neurips.cc/virtual/2026/poster/150998) · [PDF](https://arxiv.org/pdf/2605.10064) · [Code](https://github.com/RuiyiYang01/mage-alg)

作者：Ruiyi Yang; Zechen Li; Hao Xue; Imran Razzak; Flora D. Salim

出处：NeurIPS 2026

所读版本：2605.10064v4

updated_date: 2026-12-03; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.10064)

[Venue](https://neurips.cc/virtual/2026/poster/150998)

**方法重点**：冻结执行模型，把跨轮学习写入能力/任务/经验/环境四子图。经验双索引分别保存强指导模型写出的失败纠正与学习者自身已答对的完整推理轨迹；前一轮正确轨迹成为下一轮的示范。六角色智能体通过同一正确性奖励流更新图、任务搜索 bandit 与技能路由 bandit。

**机制**：冻结执行模型，把跨轮学习写入能力/任务/经验/环境四子图。经验双索引分别保存强指导模型写出的失败纠正与学习者自身已答对的完整推理轨迹；前一轮正确轨迹成为下一轮的示范。六角色智能体通过同一正确性奖励流更新图、任务搜索 bandit 与技能路由 bandit。 受保护的原则、失败记忆、成功记忆只追加不删除；mastery、prompt、strategy 等可变槽与两个 bandit 持续更新。单轮性能下降超过 δ 时回滚可变槽，仍保留新追加的受保护记忆。检索使用 task-type 过滤及 embedding top-K。 Critic 对 evolution pool 执行结果评分，成功轨迹追加、错误引发指导层纠正与原则/工具写入；Navigator 根据能力前沿和任务失败/最近访问决定下一轮经验获取。更新后的经验改变后续独立问题输入，属于持久反馈闭环。 LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。

**任务、设置与指标**：问题/任务类型/上下文及图检索经验→答案或顺序环境动作。九基准：GSM8K、RealMath、HotpotQA、WebQA、STBench（27任务类型）、FinQA、MedQA-USMLE、Crafter、WebShop。FinQA/MedQA 仅标准推理测评。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。 Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。

**重点结果**：主表语义judge为Sonnet4.6，同方法统一；FinQA数值EM、MedQA字母EM。主推理Sonnet五项88.2/88.5/59.6/54.8/85.1，均5 seeds并有SD；成功记忆消融对应增益7.8/4.2/4.8/6.6/11.5个百分点。WebShop分任务score与严格success；Crafter报告跨轮peak achievement-unlock，不能当最终固定检查点均值。 匹配A-MEM时WebQA F1对方69.4高于MAGE67.1；RealMath prerequisite traversal增加到2.52 calls/19.15秒，对照1 call/12.23秒。部署单H10080GB fp16每题5.66–28.33秒，指导层调用为0，演化成本另计。 §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

**训练与搜索预算**：Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

**消融与控制**：主表语义judge为Sonnet4.6，同方法统一；FinQA数值EM、MedQA字母EM。主推理Sonnet五项88.2/88.5/59.6/54.8/85.1，均5 seeds并有SD；成功记忆消融对应增益7.8/4.2/4.8/6.6/11.5个百分点。WebShop分任务score与严格success；Crafter报告跨轮peak achievement-unlock，不能当最终固定检查点均值。

**持续改进对象**：受保护的原则、失败记忆、成功记忆只追加不删除；mastery、prompt、strategy 等可变槽与两个 bandit 持续更新。单轮性能下降超过 δ 时回滚可变槽，仍保留新追加的受保护记忆。检索使用 task-type 过滤及 embedding top-K。

**内环**：冻结执行模型，把跨轮学习写入能力/任务/经验/环境四子图。经验双索引分别保存强指导模型写出的失败纠正与学习者自身已答对的完整推理轨迹；前一轮正确轨迹成为下一轮的示范。六角色智能体通过同一正确性奖励流更新图、任务搜索 bandit 与技能路由 bandit。

**跨轮反馈与外层边界**：Critic 对 evolution pool 执行结果评分，成功轨迹追加、错误引发指导层纠正与原则/工具写入；Navigator 根据能力前沿和任务失败/最近访问决定下一轮经验获取。更新后的经验改变后续独立问题输入，属于持久反馈闭环。 LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。

**反馈与评价器**：Critic 对 evolution pool 执行结果评分，成功轨迹追加、错误引发指导层纠正与原则/工具写入；Navigator 根据能力前沿和任务失败/最近访问决定下一轮经验获取。更新后的经验改变后续独立问题输入，属于持久反馈闭环。 LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。

**评价权限**：演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

**验收规则**：Critic 对 evolution pool 执行结果评分，成功轨迹追加、错误引发指导层纠正与原则/工具写入；Navigator 根据能力前沿和任务失败/最近访问决定下一轮经验获取。更新后的经验改变后续独立问题输入，属于持久反馈闭环。

**独立重复单位**：主推理表5 seeds及SD。

**总成本口径**：Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

**比较条件与限制**：LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。 信息单调性依赖受保护记忆只追加；覆盖界依赖固定已观测任务集合/recency规则；检索支持定理含理想oracle与εK embedding检索误差，不是任意LLM准确率单调保证。结构、教师质量和重复任务模板影响迁移； §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 2605.10064v4；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,4,5,6,7,8,9,10,17

受保护的原则、失败记忆、成功记忆只追加不删除；mastery、prompt、strategy 等可变槽与两个 bandit 持续更新。单轮性能下降超过 δ 时回滚可变槽，仍保留新追加的受保护记忆。检索使用 task-type 过滤及 embedding top-K。

## PACE: Two-Timescale Self-Evolution for Small Language Model Agents

[Paper](https://neurips.cc/virtual/2026/poster/149670) · [PDF](https://arxiv.org/pdf/2605.23019)

作者：Chen Ling; Pei Chen; Albert Guan; Jiaming Qu; Shayan Ali Akbar; Madhu Gopinathan; Erwin Cornejo

出处：NeurIPS 2026

所读版本：2605.23019v1

first_arxiv_date: 2026-05-21; updated_date: 2026-05-21; first_public_date: 2026-05-21; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.23019)

[Venue](https://neurips.cc/virtual/2026/poster/149670)

**方法重点**：冻结同一SLM同时作为执行backbone和提案controller。状态A=(P,C)：先在固定控制逻辑C下迭代prompt候选、错误反思和Pareto交叉；prompt收益饱和后，修改solver解析、验证、重试、采样或fallback逻辑；接受C后重新优化P。

**机制**：冻结同一SLM同时作为执行backbone和提案controller。状态A=(P,C)：先在固定控制逻辑C下迭代prompt候选、错误反思和Pareto交叉；prompt收益饱和后，修改solver解析、验证、重试、采样或fallback逻辑；接受C后重新优化P。 P与可执行solver C跨演化轮持久，新的C用于下一轮跨样本执行并改变后续prompt候选的评价语义；Pareto配置与错误摘要为搜索状态。目标是供后续问题复用的agent定义，不是单个问题答案修补。 默认ε=.01触发prompt→control转换，δ=.02控制实测验证门；旧新变体在同一validation子集比较，严格大于旧utility+δ才接受，然后回到prompt演化。更新器规则、工具接口和SLM权重固定；并非无限制自改写controller。

**任务、设置与指标**：MMLU问题→A/B/C/D，MGSM多语言题→数值，HotpotQA含10段上下文→短答案，IFEval指令→符合约束响应；τ-bench隐藏用户意图和policy/tool状态→多轮API动作及响应。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。 Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。

**重点结果**：Qwen3.5-9B MMLU .818→.889（+7.1个百分点），IFEval .697→.761（+6.4个百分点）。τ-bench 9B Retail pass^4 .626→.661，Airline .320→.360；4B Airline pass^4却 .120→.060，故正文all configurations最优概括有例外。估计推理token倍数MMLU3.6×/IFEval5.1×/MGSM5.2×/HotpotQA1.6×；这些是模板/输出长度估计，代码以len(response_text)字符数计cost，非实际token账单。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。

**训练与搜索预算**：Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

**消融与控制**：Qwen3.5-9B MMLU .818→.889（+7.1个百分点），IFEval .697→.761（+6.4个百分点）。τ-bench 9B Retail pass^4 .626→.661，Airline .320→.360；4B Airline pass^4却 .120→.060，故正文all configurations最优概括有例外。估计推理token倍数MMLU3.6×/IFEval5.1×/MGSM5.2×/HotpotQA1.6×；这些是模板/输出长度估计，代码以len(response_text)字符数计cost，非实际token账单。

**持续改进对象**：P与可执行solver C跨演化轮持久，新的C用于下一轮跨样本执行并改变后续prompt候选的评价语义；Pareto配置与错误摘要为搜索状态。目标是供后续问题复用的agent定义，不是单个问题答案修补。

**内环**：冻结同一SLM同时作为执行backbone和提案controller。状态A=(P,C)：先在固定控制逻辑C下迭代prompt候选、错误反思和Pareto交叉；prompt收益饱和后，修改solver解析、验证、重试、采样或fallback逻辑；接受C后重新优化P。

**跨轮反馈与外层边界**：默认ε=.01触发prompt→control转换，δ=.02控制实测验证门；旧新变体在同一validation子集比较，严格大于旧utility+δ才接受，然后回到prompt演化。更新器规则、工具接口和SLM权重固定；并非无限制自改写controller。 静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。

**反馈与评价器**：默认ε=.01触发prompt→control转换，δ=.02控制实测验证门；旧新变体在同一validation子集比较，严格大于旧utility+δ才接受，然后回到prompt演化。更新器规则、工具接口和SLM权重固定；并非无限制自改写controller。 静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。

**评价权限**：静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。

**验收规则**：默认ε=.01触发prompt→control转换，δ=.02控制实测验证门；旧新变体在同一validation子集比较，严格大于旧utility+δ才接受，然后回到prompt演化。更新器规则、工具接口和SLM权重固定；并非无限制自改写controller。

**独立重复单位**：§4.1称10独立seed，附A.1称全用seed0，未解决。

**总成本口径**：Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

**比较条件与限制**：静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。 控制逻辑修改仍受固定接口和验证样本约束；高采样/验证成本是准确率收益的一部分。τ用户模拟为Sonnet4.5，不是演化教师；每域完整4trial评估约8小时，9B在2A100，本地八replica基础设施与单次任务资源不同。数据许可、完整实现与统计细节仍有未知。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读版本 2605.23019v1；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8,11,12,13,17,18,19

P与可执行solver C跨演化轮持久，新的C用于下一轮跨样本执行并改变后续prompt候选的评价语义；Pareto配置与错误摘要为搜索状态。目标是供后续问题复用的agent定义，不是单个问题答案修补。

## SkillOpt: Executive Strategy for Self-Evolving Agent Skills

[Paper](https://neurips.cc/virtual/2026/poster/151264) · [PDF](https://arxiv.org/pdf/2605.23904) · [Code](https://aka.ms/SkillOpt)

作者：Yifan Yang; Ziyang Gong; Weiquan Huang; Qihao Yang; Ziwei Zhou; Zisu Huang; Yan Li; Xuemei Gao; Qi Dai; Bei Liu; Kai Qiu; Yuqing Yang; Dongdong Chen; Xue Yang; Chong Luo

出处：NeurIPS 2026

所读版本：2605.23904v2

updated_date: 2026-05-25; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.23904)

[Venue](https://neurips.cc/virtual/2026/poster/151264)

**方法重点**：冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。

**机制**：冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。 当前/最佳skill、hash缓存、epoch内rejected-edit buffer及跨epoch slow/meta state。slow guidance写入受保护skill区，快更新不能改；optimizer-side meta_skill记录何种edit有效/有害并进入后续reflection/merge/rank上下文，部署不携带meta。 训练样本成败改变skill以及未来改进调用的指导程序；前后epoch同20任务纵向比较促使元记忆修订。直接范围依据是可复用程序记忆与改进器meta反馈，不只最终静态best_skill.md。外部optimizer可更强但也有target-matched设置；权重、harness/evaluator和接口固定，不声称代码自改写。

**任务、设置与指标**：六主基准SearchQA、SpreadsheetBench、OfficeQA、DocVQA、LiveMath、ALFWorld；输入任务/文档/表格/图像/环境，输出答案或工具动作。七target×六direct-chat任务42cells，两个harness各五任务10cells，共52；ALFWorld未在Codex/ClaudeCode中跑。OfficeQA最多24工具调用、表格最多30turn、ALF最多50环境steps。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。

**重点结果**：52cells best/tied为报告主张；GPT5.5无skill到SkillOpt direct六项77.7→87.3/41.8→80.7/33.1→72.1/78.8→91.2/37.6→66.9/83.6→95.5。平均+23.5pp direct、+24.8pp Codex、+19.1pp ClaudeCode。对照Human/one-shot/Trace2Skill/TextGrad/GEPA，EvoSkill仅匹配harness已完成run；未测项不混入平均。 GPT5.4→mini/nano四真实cross-model transfer收益为9.4/3.0/4.5/5.6pp；GPT5.4→自身是in-domain reference。Spreadsheet Codex→ClaudeCode22.1→81.8（+59.7pp），反向27.5→71.1（+43.6pp）；OlympiadBench→Omni-MATH三个模型+3.7/1.8/1.3pp，邻近数学迁移不泛化所有领域。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

**训练与搜索预算**：默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。

**消融与控制**：去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

**持续改进对象**：当前/最佳skill、hash缓存、epoch内rejected-edit buffer及跨epoch slow/meta state。slow guidance写入受保护skill区，快更新不能改；optimizer-side meta_skill记录何种edit有效/有害并进入后续reflection/merge/rank上下文，部署不携带meta。

**内环**：冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。

**跨轮反馈与外层边界**：训练样本成败改变skill以及未来改进调用的指导程序；前后epoch同20任务纵向比较促使元记忆修订。直接范围依据是可复用程序记忆与改进器meta反馈，不只最终静态best_skill.md。外部optimizer可更强但也有target-matched设置；权重、harness/evaluator和接口固定，不声称代码自改写。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

**反馈与评价器**：训练样本成败改变skill以及未来改进调用的指导程序；前后epoch同20任务纵向比较促使元记忆修订。直接范围依据是可复用程序记忆与改进器meta反馈，不只最终静态best_skill.md。外部optimizer可更强但也有target-matched设置；权重、harness/evaluator和接口固定，不声称代码自改写。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

**评价权限**：默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

**验收规则**：冻结target，训练单个可携带skill文本。执行batch产生带分数轨迹，optimizer按失败/成功minibatch分别提出add/delete/replace，经合并/排序和文本学习率L限制形成candidate；只有selection分数严格变高才接受，平分拒绝。

**总成本口径**：默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。

**比较条件与限制**：需要可信score和反复selection，开放式主观任务及一次性任务成本较高；单skill不覆盖任意异质域。target/optimizer权重冻结、meta只在训练侧；不将强optimizer设置泛称完全无teacher。基准许可、完整环境和复现均未知/未执行。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 2605.23904v2；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,4,5,6,7,8,11,12,13,14,20,21,26,27

训练样本成败改变skill以及未来改进调用的指导程序；前后epoch同20任务纵向比较促使元记忆修订。直接范围依据是可复用程序记忆与改进器meta反馈，不只最终静态best_skill.md。外部optimizer可更强但也有target-matched设置；权重、harness/evaluator和接口固定，不声称代码自改写。

## SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications

[Paper](https://neurips.cc/virtual/2026/poster/148372) · [PDF](https://arxiv.org/pdf/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)

作者：Yutong Cheng; Haifeng Chen; Peng Gao; Wei Cheng

出处：NeurIPS 2026

所读版本：2610.15708v1

first_arxiv_date: 2026-10-11; updated_date: 2026-10-11; first_public_date: 2026-10-11; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.15708)

[Venue](https://neurips.cc/virtual/2026/poster/148372)

**方法重点**：冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。

**机制**：冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。 规格bundle、非支配archive及共享实体bandit在一个代码模块搜索轮间保留；修改一个实体后重新生成全模块并重跑测试，承认generation/dependency output coupling。知识是代码库行为语义，权重与搜索程序固定。 实际方法反馈改变后续代码生成所用规格及下一轮实体选择；输出的规格还用于不同语言重实现和同代码库feature实现。持久程序语义复用支持代码库条件下的知识迁移，不宣称改进器自改写、跨独立仓库累计学习或完全未见功能泛化。固定outer本身不作排除。

**任务、设置与指标**：DevEval+为20 Python模块/247实体/760测试，平均依赖深度4.2、最大10；10模块来自DevEval，10来自现有开源库；两作者检查参考实现和测试。solve rate是全测试通过实体比例，pass rate是测试通过比例，|S|符号在目标中是集合基数但表为百分比，不能混单位。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。 五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。

**重点结果**：solve五模型88.9/89.6/90.9/91.0/94.9%；相对最强DOCSEARCH为+3.8–7.4pp，均值+5.7pp。GPT4o去Topo/D-UCB/错误多样性/Pareto在10模块子集分别-18.6/-10.4/-9.5/-5.2pp。主文ground-truth曲线每10rollouts测量，仅用于展示，搜索选择不据GT的声称需与实际代码另行核。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。

**训练与搜索预算**：五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

**消融与控制**：solve五模型88.9/89.6/90.9/91.0/94.9%；相对最强DOCSEARCH为+3.8–7.4pp，均值+5.7pp。GPT4o去Topo/D-UCB/错误多样性/Pareto在10模块子集分别-18.6/-10.4/-9.5/-5.2pp。主文ground-truth曲线每10rollouts测量，仅用于展示，搜索选择不据GT的声称需与实际代码另行核。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。

**持续改进对象**：规格bundle、非支配archive及共享实体bandit在一个代码模块搜索轮间保留；修改一个实体后重新生成全模块并重跑测试，承认generation/dependency output coupling。知识是代码库行为语义，权重与搜索程序固定。

**内环**：冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。

**跨轮反馈与外层边界**：实际方法反馈改变后续代码生成所用规格及下一轮实体选择；输出的规格还用于不同语言重实现和同代码库feature实现。持久程序语义复用支持代码库条件下的知识迁移，不宣称改进器自改写、跨独立仓库累计学习或完全未见功能泛化。固定outer本身不作排除。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

**反馈与评价器**：实际方法反馈改变后续代码生成所用规格及下一轮实体选择；输出的规格还用于不同语言重实现和同代码库feature实现。持久程序语义复用支持代码库条件下的知识迁移，不宣称改进器自改写、跨独立仓库累计学习或完全未见功能泛化。固定outer本身不作排除。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

**评价权限**：搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

**验收规则**：冻结coding model，以持久自然语言行为规格D为外部知识。由D生成全模块代码、执行验证、定位失败并改写规格；Pareto archive保留不同实体成功集合的互补状态，共享discounted-UCB决定下次实体，依赖callee先于caller，W个不同错误子集扩展候选。

**总成本口径**：五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

**比较条件与限制**：附I明确每方法先在包含target真实实现的完整package生成规格，再删除target规格，并向后续实现器提供target签名/原docstring和stubbed源；未看instance evaluation test。故这是已知代码库语义的屏蔽后重实现/功能任务复用，不是盲见从未出现的新feature。其他实体规格是否残留target事实或严格信息隔离没有独立审计，保留风险而不直接断言泄漏。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。 专有模型API在CPU客户端，Qwen用8H10080GB；完整token/美元/seed重复未明确报告，50rollout曲线是搜索预算不是等token证明。需要reference implementation；主循环仅Python20模块，Java只是下游目标。最终测试/模块选择规模小，不能泛称全仓真实部署性能。

**实现入口范围**：作者入口及固定commit资源范围另记；运行环境与独立复现未知。 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读版本 2610.15708v1；正式元数据与正文署名分列，未推断改名。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8,9,10,22,23,26,27,33,34,35,36,37,38

实际方法反馈改变后续代码生成所用规格及下一轮实体选择；输出的规格还用于不同语言重实现和同代码库feature实现。持久程序语义复用支持代码库条件下的知识迁移，不宣称改进器自改写、跨独立仓库累计学习或完全未见功能泛化。固定outer本身不作排除。

## Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis

[Paper](https://proceedings.mlr.press/v306/jiao26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)

作者：Zhengbo Jiao; Shaobo Wang; Zifan Zhang; Xuan Ren; Wei Wang; Bing Zhao; Hu Wei; Linfeng Zhang

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-jiao26f

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)

[Venue](https://proceedings.mlr.press/v306/jiao26f.html)

**方法重点**：把问题合成建模为Draft–Check–Refine–Finalize的POMDP，组合带意图/构造方法/难度效应/工具提示的原子技能。MGPO联合终局有效性/难度与阶段过程奖励，组中心化权重经非对称sech²门控后做token归一加权似然训练；可反思并删除本题不合适的活跃技能。 MGPO持续更新proposer参数；按技能类别保存EMA熟练度m，下一轮以1/(mc+ε)采样，反馈改变合成课程。外部prober不更新参数：每500题更新mastery vector，稳定准确率低于30%时切到更强固定prober；下游solver另行训练。

**机制**：把问题合成建模为Draft–Check–Refine–Finalize的POMDP，组合带意图/构造方法/难度效应/工具提示的原子技能。MGPO联合终局有效性/难度与阶段过程奖励，组中心化权重经非对称sech²门控后做token归一加权似然训练；可反思并删除本题不合适的活跃技能。

**任务、设置与指标**：4B数学10,000条、30B混合数学/代码11,000条、4B代码/科学10,000条，都是训练样本预算而非合成/验证总调用量。数学Mean@64，LCB v5/v6 Best-of-5，科学表3 Mean@1。下游仅最终QA对进入GRPO，不含提案/验证轨迹；3 epochs、lr1e-6、group8、batch128、rollout temperature0.7、20480序列、KL0.05、clip0.2，H200140GB。

**重点结果**：4B主表四数学集Overall34.2→38.3%，AIME25 46.7→51.2%；30B AIME25 85.0→91.6%，LCBv5 68.1→73.4%、v6 66.0→71.2%，五列Overall75.6→81.5%。表3GPQA62.0→68.3%、SuperGPQA42.8→50.1%；其Avg56.1/61.4与五列算术均值60.26/65.62不一致，原值与口径差异保留。

**训练与搜索预算**：4B数学10,000条、30B混合数学/代码11,000条、4B代码/科学10,000条，都是训练样本预算而非合成/验证总调用量。数学Mean@64，LCB v5/v6 Best-of-5，科学表3 Mean@1。下游仅最终QA对进入GRPO，不含提案/验证轨迹；3 epochs、lr1e-6、group8、batch128、rollout temperature0.7、20480序列、KL0.05、clip0.2，H200140GB。

**消融与控制**：表5在固定10,000条下报告raw GPT-5.2 32.8、加skill library34.6、加agentic workflow36.4、训练4B proposer38.3；表头AIME Avg与表1Overall38.3的对应口径未闭合，作为作者报告的score比较。

**持续改进对象**：MGPO持续更新proposer参数；按技能类别保存EMA熟练度m，下一轮以1/(mc+ε)采样，反馈改变合成课程。外部prober不更新参数：每500题更新mastery vector，稳定准确率低于30%时切到更强固定prober；下游solver另行训练。

**内环**：把问题合成建模为Draft–Check–Refine–Finalize的POMDP，组合带意图/构造方法/难度效应/工具提示的原子技能。MGPO联合终局有效性/难度与阶段过程奖励，组中心化权重经非对称sech²门控后做token归一加权似然训练；可反思并删除本题不合适的活跃技能。

**跨轮反馈与外层边界**：语料抽取和SFT先建立技能先验；随后当前proposer的验证结果改变跨批课程与生成策略。固定verifier/prober模型、工具、技能表示与MGPO驱动；题内skill pruning不单独作为持久技能库自改证据。

**反馈与评价器**：验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

**评价权限**：验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

**验收规则**：验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

**总成本口径**：4B数学10,000条、30B混合数学/代码11,000条、4B代码/科学10,000条，都是训练样本预算而非合成/验证总调用量。数学Mean@64，LCB v5/v6 Best-of-5，科学表3 Mean@1。下游仅最终QA对进入GRPO，不含提案/验证轨迹；3 epochs、lr1e-6、group8、batch128、rollout temperature0.7、20480序列、KL0.05、clip0.2，H200140GB。 verifier共识、完整轨迹可见及大模型二审是外部监督资源，不保证每题逻辑真有效。相同最终QA数量不等总合成/验证/探测计算相同；数据许可、完整去污染清单和总GPU小时未知。prober的Pass@k标记与成功率称谓需按16次采样协议解释，不能混作Mean@64或Best-of-5。

**比较条件与限制**：verifier共识、完整轨迹可见及大模型二审是外部监督资源，不保证每题逻辑真有效。相同最终QA数量不等总合成/验证/探测计算相同；数据许可、完整去污染清单和总GPU小时未知。prober的Pass@k标记与成功率称谓需按16次采样协议解释，不能混作Mean@64或Best-of-5。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度日。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8,13,14

语料抽取和SFT先建立技能先验；随后当前proposer的验证结果改变跨批课程与生成策略。固定verifier/prober模型、工具、技能表示与MGPO驱动；题内skill pruning不单独作为持久技能库自改证据。

## Generalizable Heuristic Generation Through LLMs with Meta-Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf) · [Code](https://github.com/yiding-s/MoH)

作者：Yiding Shi; Jianan Zhou; Wen Song; Jieyi Bi; Yaoxin Wu; Zhiguang Cao; Jie Zhang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-c1e67cde895c3c91edb43569ad0df260

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html)

**方法重点**：外层当前meta-optimizer通过自调用生成候选heuristic-optimizers；内层每个optimizer在多任务启发式池上生成/评价改进程序。以各任务负optimality gap按问题规模加权成utility，最高utility的候选成为下一轮meta-optimizer。optimizer代码、策略描述、utility与启发式种群均持久保存。 10个体的optimizer种群与各任务10个体的heuristic种群持续更新；当前被选optimizer本身改变后续个体选择、idea生成和代码实现策略。具有同一函数签名，可将自身实现作为population输入。

**机制**：外层当前meta-optimizer通过自调用生成候选heuristic-optimizers；内层每个optimizer在多任务启发式池上生成/评价改进程序。以各任务负optimality gap按问题规模加权成utility，最高utility的候选成为下一轮meta-optimizer。optimizer代码、策略描述、utility与启发式种群均持久保存。

**任务、设置与指标**：TSP训练20/50/100/200节点，迁移500/1000；online BPP训练1000/5000 items、容量1000，测试1000/5000/10000 items、容量100–500。外层10轮、两池各10、最多1000次heuristic evaluations，测试meta-optimizer10轮；TSP每设置128实例、online BPP100实例，最终主表为3独立run中最佳heuristic的测试均值。GPT-4o-mini(2024-07-18)，RTX4090与AMD7975WX。

**重点结果**：TSP constructive平均gap11.792%，对MCTS-AHD12.568%；MoH-GLS0.453%，MoH-KGLS0.391%，不同local search设置分开。online BPP平均gap0.453%，EoH0.680%；容量100、1000items时MoH2.553%稍高于MCTS-AHD2.543%，非所有格最优。

**训练与搜索预算**：TSP训练20/50/100/200节点，迁移500/1000；online BPP训练1000/5000 items、容量1000，测试1000/5000/10000 items、容量100–500。外层10轮、两池各10、最多1000次heuristic evaluations，测试meta-optimizer10轮；TSP每设置128实例、online BPP100实例，最终主表为3独立run中最佳heuristic的测试均值。GPT-4o-mini(2024-07-18)，RTX4090与AMD7975WX。

**消融与控制**：TSP100/200训练、3run均值的表5：默认population10且有idea，在TSP1000 gap1.710%；无idea2.420%，population5为2.338%，population1为3.300%。表4 o1-mini在TSP1000为2.119%，比4o-mini1.710%差，模型规模不保证优化器质量。

**持续改进对象**：10个体的optimizer种群与各任务10个体的heuristic种群持续更新；当前被选optimizer本身改变后续个体选择、idea生成和代码实现策略。具有同一函数签名，可将自身实现作为population输入。

**内环**：外层当前meta-optimizer通过自调用生成候选heuristic-optimizers；内层每个optimizer在多任务启发式池上生成/评价改进程序。以各任务负optimality gap按问题规模加权成utility，最高utility的候选成为下一轮meta-optimizer。optimizer代码、策略描述、utility与启发式种群均持久保存。

**跨轮反馈与外层边界**：LLM、utility、函数签名及外层选择规则固定；学习对象是产生下一轮优化策略的可执行meta-optimizer，不只目标启发式。测试新规模时执行学后的meta-optimizer再设计目标启发式。

**反馈与评价器**：下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

**评价权限**：下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

**验收规则**：下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

**独立重复单位**：3独立搜索run；主结果选其中最佳heuristic

**总成本口径**：TSP训练20/50/100/200节点，迁移500/1000；online BPP训练1000/5000 items、容量1000，测试1000/5000/10000 items、容量100–500。外层10轮、两池各10、最多1000次heuristic evaluations，测试meta-optimizer10轮；TSP每设置128实例、online BPP100实例，最终主表为3独立run中最佳heuristic的测试均值。GPT-4o-mini(2024-07-18)，RTX4090与AMD7975WX。 主表的best-of-3搜索选择与消融3run均值是不同统计单位。1000次启发式评价未自动覆盖全部外层LLM/API成本；多任务外层有额外计算。online BPP下界gap不等真实最优gap；固定经典COP范围不证明任意算法自改泛化。

**比较条件与限制**：主表的best-of-3搜索选择与消融3run均值是不同统计单位。1000次启发式评价未自动覆盖全部外层LLM/API成本；多任务外层有额外计算。online BPP下界gap不等真实最优gap；固定经典COP范围不证明任意算法自改泛化。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度年。

**章节与结果表**：PDF pp. 1,4,5,6,7,8,9,10

LLM、utility、函数签名及外层选择规则固定；学习对象是产生下一轮优化策略的可执行meta-optimizer，不只目标启发式。测试新规模时执行学后的meta-optimizer再设计目标启发式。

## Learning to Share: Selective Memory for Efficient Parallel Agentic Systems

[Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf) · [Project](https://joefioresi718.github.io/LTS_webpage/)

作者：Joseph Fioresi; Parth Parag Kulkarni; Ashmal Vayani; Song Wang; Mubarak Shah

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-fioresi26a

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)

[Venue](https://proceedings.mlr.press/v306/fioresi26a.html)

**方法重点**：将并行团队中间步骤保存为(summary,raw output)键值对，orchestrator先看key、需要时才取value。可学习controller把问题/已存summary/当前input-summary-output的冻结embedding经线性投影输入Qwen3-0.6B，仅发YES/NO决定准入；任务反馈与实际使用情况共同训练该经验写入/传递函数。 跨训练任务持久更新controller θ的LoRA与projection；每epoch在当前θ下重新采样完整并行执行，学后θ用于独立test/GAIA输入。shared memory bank明确每任务临时建立，只在该输入的teams间共享；不是跨输入事实库持续增长。

**机制**：将并行团队中间步骤保存为(summary,raw output)键值对，orchestrator先看key、需要时才取value。可学习controller把问题/已存summary/当前input-summary-output的冻结embedding经线性投影输入Qwen3-0.6B，仅发YES/NO决定准入；任务反馈与实际使用情况共同训练该经验写入/传递函数。

**任务、设置与指标**：只在AssistantBench33 dev任务训练/调参，181 heldout test评价；GAIA165 validation任务(53/86/26三级)完全不训练。G5独立完整执行/题/epoch，5 epochs，每epoch轨迹复用10次；AdamW，controller温度1.2训练/argmax评价。Qwen3-0.6B LoRA r16 α16及projection可训，embedding为冻结base Qwen3-0.6B；1 H100。默认3 teams，每team最多30steps；agent为GPT-5.1或Qwen3-32B，wall-clock含tool、controller及aggregation。

**重点结果**：GPT-5.1的AssistantBench24.0→26.7%，runtime1389→882s；GAIA47.9→49.1%，表1runtime1005→781s，表2/4同LTS为792s，分留。Qwen3-32B的GAIA24.8→30.4%、1569→892s。表1打印下降百分比与秒数不能逐项重算一致，比较优先列绝对秒数。

**训练与搜索预算**：只在AssistantBench33 dev任务训练/调参，181 heldout test评价；GAIA165 validation任务(53/86/26三级)完全不训练。G5独立完整执行/题/epoch，5 epochs，每epoch轨迹复用10次；AdamW，controller温度1.2训练/argmax评价。Qwen3-0.6B LoRA r16 α16及projection可训，embedding为冻结base Qwen3-0.6B；1 H100。默认3 teams，每team最多30steps；agent为GPT-5.1或Qwen3-32B，wall-clock含tool、controller及aggregation。

**消融与控制**：GAIA表4 full49.1%/792s/存84.9%步骤；无usage shaping47.7%/925s/89.5%，无sparsity47.4%/983s/98.9%。表5固定controller不重训迁移K2/5/10并行team，K5的accuracy25.4→31.6%、runtime2034→1234s。

**持续改进对象**：跨训练任务持久更新controller θ的LoRA与projection；每epoch在当前θ下重新采样完整并行执行，学后θ用于独立test/GAIA输入。shared memory bank明确每任务临时建立，只在该输入的teams间共享；不是跨输入事实库持续增长。

**内环**：将并行团队中间步骤保存为(summary,raw output)键值对，orchestrator先看key、需要时才取value。可学习controller把问题/已存summary/当前input-summary-output的冻结embedding经线性投影输入Qwen3-0.6B，仅发YES/NO决定准入；任务反馈与实际使用情况共同训练该经验写入/传递函数。

**跨轮反馈与外层边界**：固定agent、工具、embedding、base controller权重及aggregation；只训练准入函数。训练反馈改善后续独立输入的经验选择/传递程序，而非自动改写优化器或保存全部过往事实。

**反馈与评价器**：每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

**评价权限**：每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

**验收规则**：每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

**总成本口径**：只在AssistantBench33 dev任务训练/调参，181 heldout test评价；GAIA165 validation任务(53/86/26三级)完全不训练。G5独立完整执行/题/epoch，5 epochs，每epoch轨迹复用10次；AdamW，controller温度1.2训练/argmax评价。Qwen3-0.6B LoRA r16 α16及projection可训，embedding为冻结base Qwen3-0.6B；1 H100。默认3 teams，每team最多30steps；agent为GPT-5.1或Qwen3-32B，wall-clock含tool、controller及aggregation。 跨输入可复用的是准入模型θ，临时bank不构成长程跨episode记忆。AssistantBench33 dev兼作训练/调参，独立评价重复run/置信区间及完整总训练费用未明确；表1与表2的runtime及打印百分比差异保留。usage奖励依赖选用和非零终局reward，非单记忆反事实验证。

**比较条件与限制**：跨输入可复用的是准入模型θ，临时bank不构成长程跨episode记忆。AssistantBench33 dev兼作训练/调参，独立评价重复run/置信区间及完整总训练费用未明确；表1与表2的runtime及打印百分比差异保留。usage奖励依赖选用和非零终局reward，非单记忆反事实验证。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度日。

**章节与结果表**：PDF pp. 1,3,4,5,6,7,8,12

固定agent、工具、embedding、base controller权重及aggregation；只训练准入函数。训练反馈改善后续独立输入的经验选择/传递程序，而非自动改写优化器或保存全部过往事实。

## One-Way Policy Optimization for Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/yang26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)

作者：Shuo Yang; Jinda Lu; Kexin Huang; Chiyu Ma; Shaohang Wei; Yuyang Liu; Guoyin Wang; Jingren Zhou; Li Yuan

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-yang26ay

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)

[Venue](https://proceedings.mlr.press/v306/yang26ay.html)

**方法重点**：固定verifier决定advantage At方向；reference在当前student轨迹上的逐token概率形成δt=sgn(At)log(πθ/πref)。权重wt=sg[clip(exp(-δt),εlow,εhigh)]乘PPO/DAPO surrogate：落后reference的方向放大梯度、超前方向缩小。πold仅另用于importance ratio，不与reference混同。 每stage把AIME24选出的最佳策略checkpoint冻为下一stage reference，学后行为概率改变下轮inferior/superior分类及token梯度幅度。原始算法也写每K步refresh；§5.3实测以stage最佳checkpoint做hard-swap。

**机制**：固定verifier决定advantage At方向；reference在当前student轨迹上的逐token概率形成δt=sgn(At)log(πθ/πref)。权重wt=sg[clip(exp(-δt),εlow,εhigh)]乘PPO/DAPO surrogate：落后reference的方向放大梯度、超前方向缩小。πold仅另用于importance ratio，不与reference混同。

**任务、设置与指标**：DAPO-Math-17k，Qwen2.5-Math7B上下文8k、Qwen3-8B上下文20k；AdamW lr1e-6、global batch512、vLLM。AIME24用于监控/选checkpoint，AIME25/AMC用同一个已选checkpoint；Pass@1由每题32样本Average@32估计，另报Pass@16，GPQA/MMLU-Pro作迁移。

**重点结果**：主表Qwen2.5最佳平均43.91/收敛44.12%，DAPO40.56/42.83%；Qwen3最佳51.90/收敛50.74%，DAPO45.31/46.37%。单独弱prior迭代：OWPO约4轮达AIME24约40%，MOPD约6轮达约37%，不是全部基准平均。

**训练与搜索预算**：DAPO-Math-17k，Qwen2.5-Math7B上下文8k、Qwen3-8B上下文20k；AdamW lr1e-6、global batch512、vLLM。AIME24用于监控/选checkpoint，AIME25/AMC用同一个已选checkpoint；Pass@1由每题32样本Average@32估计，另报Pass@16，GPQA/MMLU-Pro作迁移。

**消融与控制**：相同弱prior的单stage比较去方向非对称、去GainLocking、去AcceleratedAlignment，完整方法更优；该single-stage消融与multi-stage reference更新收益分开。理论局部first-order、πθ≈πold、importance ratio≈1，不是全clipped目标的全局等价。

**持续改进对象**：每stage把AIME24选出的最佳策略checkpoint冻为下一stage reference，学后行为概率改变下轮inferior/superior分类及token梯度幅度。原始算法也写每K步refresh；§5.3实测以stage最佳checkpoint做hard-swap。

**内环**：固定verifier决定advantage At方向；reference在当前student轨迹上的逐token概率形成δt=sgn(At)log(πθ/πref)。权重wt=sg[clip(exp(-δt),εlow,εhigh)]乘PPO/DAPO surrogate：落后reference的方向放大梯度、超前方向缩小。πold仅另用于importance ratio，不与reference混同。

**跨轮反馈与外层边界**：verifier、训练题集、loss与reference刷新规则固定；At符号不由reference改写，Nact从G→1是预定日程。跨stage变化是策略与概率先验对后续训练权重的作用，未建立新评价器/经验程序/反馈课程的改写。

**反馈与评价器**：数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

**评价权限**：数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

**验收规则**：数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

**总成本口径**：DAPO-Math-17k，Qwen2.5-Math7B上下文8k、Qwen3-8B上下文20k；AdamW lr1e-6、global batch512、vLLM。AIME24用于监控/选checkpoint，AIME25/AMC用同一个已选checkpoint；Pass@1由每题32样本Average@32估计，另报Pass@16，GPQA/MMLU-Pro作迁移。 reference概率确实改变训练梯度权重，但是否超出普通参考快照稳定作用须按该机制边界判断；不能单凭refresh称自主改写学习程序。AIME24是选择集，结果有选择暴露；约40%/4轮不证明相同总GPU时长或全局单调进步，完整成本与独立run数未知。

**比较条件与限制**：reference概率确实改变训练梯度权重，但是否超出普通参考快照稳定作用须按该机制边界判断；不能单凭refresh称自主改写学习程序。AIME24是选择集，结果有选择暴露；约40%/4轮不证明相同总GPU时长或全局单调进步，完整成本与独立run数未知。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度日。

**章节与结果表**：PDF pp. 1,3,4,6,7,8

verifier、训练题集、loss与reference刷新规则固定；At符号不由reference改写，Nact从G→1是预定日程。跨stage变化是策略与概率先验对后续训练权重的作用，未建立新评价器/经验程序/反馈课程的改写。

## Better, Faster: Harnessing Self-Improvement in Large Reasoning Models

[Paper](https://proceedings.mlr.press/v306/zhong26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)

作者：Qihuang Zhong; Liang Ding; Juhua Liu; Bo Du; Leszek Rutkowski; Dacheng Tao

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-zhong26c

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)

[Venue](https://proceedings.mlr.press/v306/zhong26c.html)

**方法重点**：VeriExit在最终失败的推理中匹配已出现的正确答案，截掉其后过度推理并插入退出提示，再采样答案以挽救难题；InDiv用当前模型中间层隐藏表征的谱/attention加权得分过滤重复推理。正确简洁轨迹用于下一轮SFT，正确/错误偏好用于DPO；H-GRPO另把InDiv作为reward。 Qwen2.5模型按当前Mt-1重新生成/筛选轨迹，训练出Mt并继续三轮；当前模型的隐藏表征也改变下一轮InDiv信号。其他骨干因预算只做一轮，不能对其声称多轮改进。

**机制**：VeriExit在最终失败的推理中匹配已出现的正确答案，截掉其后过度推理并插入退出提示，再采样答案以挽救难题；InDiv用当前模型中间层隐藏表征的谱/attention加权得分过滤重复推理。正确简洁轨迹用于下一轮SFT，正确/错误偏好用于DPO；H-GRPO另把InDiv作为reward。

**任务、设置与指标**：MedQA/GSM8K为主，ARC/CSQA/StrategyQA补充；Qwen2.5-1.5B/3B/7B做T3，Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B做T1。每题K10/J5、采样temperature1.0、最多2048tokens、阈值-0.5；评价贪心temperature0、最多4096tokens。比较固定数据合成预算，测试原始test集；MedQA→GPQA、GSM8K→MedQA另做OOD。

**重点结果**：表1三Qwen2.5模型×两任务平均：HSIR-DPO第三轮73.35%，初始62.45%，增加10.90pp；输出1536→885tokens，减少42.4%。HSIR-SFT第三轮71.33%/896tokens。H-GRPO另为70.71%/710tokens，对GRPO69.17%/974tokens，不与三轮DPO混读。

**训练与搜索预算**：MedQA/GSM8K为主，ARC/CSQA/StrategyQA补充；Qwen2.5-1.5B/3B/7B做T3，Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B做T1。每题K10/J5、采样temperature1.0、最多2048tokens、阈值-0.5；评价贪心temperature0、最多4096tokens。比较固定数据合成预算，测试原始test集；MedQA→GPQA、GSM8K→MedQA另做OOD。

**消融与控制**：Qwen2.5-1.5B单轮SFT：full MedQA45.33%/1064tokens、GSM8K71.72%/1181；只VeriExit44.46%/1293与70.74%/1361，只InDiv42.66%/1260与71.34%/1256。两项作用与单纯按长度过滤或答案驱动采样分开比较。

**持续改进对象**：Qwen2.5模型按当前Mt-1重新生成/筛选轨迹，训练出Mt并继续三轮；当前模型的隐藏表征也改变下一轮InDiv信号。其他骨干因预算只做一轮，不能对其声称多轮改进。

**内环**：VeriExit在最终失败的推理中匹配已出现的正确答案，截掉其后过度推理并插入退出提示，再采样答案以挽救难题；InDiv用当前模型中间层隐藏表征的谱/attention加权得分过滤重复推理。正确简洁轨迹用于下一轮SFT，正确/错误偏好用于DPO；H-GRPO另把InDiv作为reward。

**跨轮反馈与外层边界**：数据问题及ground-truth答案、VeriExit规则、InDiv计算和优化器固定；模型参数与产生后续训练数据的生成策略持续变化。DeepSeek-R1先提供种子推理，后续不等无任何外部监督。

**反馈与评价器**：ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

**评价权限**：ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

**验收规则**：ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

**总成本口径**：MedQA/GSM8K为主，ARC/CSQA/StrategyQA补充；Qwen2.5-1.5B/3B/7B做T3，Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B做T1。每题K10/J5、采样temperature1.0、最多2048tokens、阈值-0.5；评价贪心temperature0、最多4096tokens。比较固定数据合成预算，测试原始test集；MedQA→GPQA、GSM8K→MedQA另做OOD。 已知答案用于最终过滤和中间截断，不能写成无标签训练；InDiv谱/attention得分是推理重复代理，不验证推理忠实性。tokens减少不是完整wall-clock/API成本，合成预算相同不自动消除表征打分与重采样开销；未提供独立run误差就保持未知。跨任务OOD第3轮53.47低于第2轮53.57，非所有指标单调。

**比较条件与限制**：已知答案用于最终过滤和中间截断，不能写成无标签训练；InDiv谱/attention得分是推理重复代理，不验证推理忠实性。tokens减少不是完整wall-clock/API成本，合成预算相同不自动消除表征打分与重采样开销；未提供独立run误差就保持未知。跨任务OOD第3轮53.47低于第2轮53.57，非所有指标单调。

**实现入口范围**：作者代码入口未知。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度日。

**章节与结果表**：PDF pp. 1,4,5,6,7,8

数据问题及ground-truth答案、VeriExit规则、InDiv计算和优化器固定；模型参数与产生后续训练数据的生成策略持续变化。DeepSeek-R1先提供种子推理，后续不等无任何外部监督。

## Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf) · [Code](https://github.com/epsilog/SISL)

作者：Sanghyeon Lee; Sangjun Bae; Yisak Park; Seungyul Han

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-b03289925195cbdb80970003cd1c168a

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html)

**方法重点**：高层πh利用当前技能解任务，独立πimp在离线技能流形附近扰动找更好行为。高return轨迹进入持久Bon，同时指导πimp并重训skill encoder q、prior p与低层πl；每Kiter进行技能修订后重置高层πh。在线reward model为离线轨迹跨任务取最大预测return，softmax优先采样，β按在线/离线平均回报动态混合。 改进策略、奖励预测器、在线优质轨迹库与技能编码/先验/执行策略持续更新；新技能改变后续rollout，成功反馈继续清理训练分布。不是只对固定噪声数据做一次离线skill训练。

**机制**：高层πh利用当前技能解任务，独立πimp在离线技能流形附近扰动找更好行为。高return轨迹进入持久Bon，同时指导πimp并重训skill encoder q、prior p与低层πl；每Kiter进行技能修订后重置高层πh。在线reward model为离线轨迹跨任务取最大预测return，softmax优先采样，β按在线/离线平均回报动态混合。

**任务、设置与指标**：Kitchen/Office演示动作噪声σ0.1/0.2/0.3，Maze2D/AntMaze σ0.5/1.0/1.5；另expert数据。Kitchen/Office meta-train10000iterations，Maze2D/AntMaze4000，meta-test各500；Kiter为2000（Kitchen/Office/AntMaze）或1000（Maze2D）。每轮一半任务πh、一半πimp，保持总采样/更新数与SiMPL相同；5 seeds mean±std。

**重点结果**：Kitchenσ0.3最终return3.48±0.07，对SiMPL0.81±0.25；Officeσ0.3为1.68±0.15对0.11±0.04；Maze2Dσ1.5为0.99±0.02对0.68±0.06；AntMazeσ1.5为0.41±0.01对0.27±0.05。Kitchen/Office每子任务reward1，return不能当百分比成功率；maze到goal reward1，return才对应成功率。

**训练与搜索预算**：Kitchen/Office演示动作噪声σ0.1/0.2/0.3，Maze2D/AntMaze σ0.5/1.0/1.5；另expert数据。Kitchen/Office meta-train10000iterations，Maze2D/AntMaze4000，meta-test各500；Kiter为2000（Kitchen/Office/AntMaze）或1000（Maze2D）。每轮一半任务πh、一半πimp，保持总采样/更新数与SiMPL相同；5 seeds mean±std。

**消融与控制**：去Boff、去Bon、离线均匀采样、去πimp均削弱表现；温度T0.1过度集中、T2.0削弱优先级，Kitchen T1.0/Maze2D T0.5较优。技能重训后πh重置造成周期下降，不是每轮性能单调。

**持续改进对象**：改进策略、奖励预测器、在线优质轨迹库与技能编码/先验/执行策略持续更新；新技能改变后续rollout，成功反馈继续清理训练分布。不是只对固定噪声数据做一次离线skill训练。

**内环**：高层πh利用当前技能解任务，独立πimp在离线技能流形附近扰动找更好行为。高return轨迹进入持久Bon，同时指导πimp并重训skill encoder q、prior p与低层πl；每Kiter进行技能修订后重置高层πh。在线reward model为离线轨迹跨任务取最大预测return，softmax优先采样，β按在线/离线平均回报动态混合。

**跨轮反馈与外层边界**：环境奖励、技能SPiRL目标、优先级/混合规则及阶段更新驱动固定；meta-test冻结低层技能，只用少量新交互适应高层，不能称零样本或测试期继续低层自改。

**反馈与评价器**：环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

**评价权限**：环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

**验收规则**：环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

**独立重复单位**：5随机seed，mean±std

**总成本口径**：Kitchen/Office演示动作噪声σ0.1/0.2/0.3，Maze2D/AntMaze σ0.5/1.0/1.5；另expert数据。Kitchen/Office meta-train10000iterations，Maze2D/AntMaze4000，meta-test各500；Kiter为2000（Kitchen/Office/AntMaze）或1000（Maze2D）。每轮一半任务πh、一半πimp，保持总采样/更新数与SiMPL相同；5 seeds mean±std。 相同采样/更新数仍有约16%每iteration训练时间开销，主要来自skill与reward model；meta-test仍需finetune。reward尺度/相似底层子任务有利于最大return relabel，在复杂异质reward上可靠性需另验。数据许可、固定split文件、总GPU时长未知。

**比较条件与限制**：相同采样/更新数仍有约16%每iteration训练时间开销，主要来自skill与reward model；meta-test仍需finetune。reward尺度/相似底层子任务有利于最大return relabel，在复杂异质reward上可靠性需另验。数据许可、固定split文件、总GPU时长未知。

**实现入口范围**： 作者关联入口已建立，固定版本源码存档未取得。

**版本说明**：所读为正式论文集正文，修订日未标明；发表日期精度年。

**章节与结果表**：PDF pp. 1,4,5,6,7,8,9,10

环境奖励、技能SPiRL目标、优先级/混合规则及阶段更新驱动固定；meta-test冻结低层技能，只用少量新交互适应高层，不能称零样本或测试期继续低层自改。

