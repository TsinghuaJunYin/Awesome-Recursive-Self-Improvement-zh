# 数据集、指标与实验协议

[Catalogue](../README.md) · [JSON](../data/protocols.json) · [CSV](../data/protocols.csv)

## Questioning the Questions: Sustaining Self-Evolution in Reasoning Models

### 任务与输入输出

- description: 自生成推理课程与数学/通用推理/代码求解

- inputs: 候选问题、初始化问题/标注及当前求解策略

- outputs: 筛选后的问题/伪标签、求解响应与更新后的出题/解题权重

- updated object: 出题器/解题器权重与训练数据

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 7数学基准，AMC/AIME用mean@32，其余贪心；另3通用推理、2代码pass@1；两个基座。

- typed quantities: name: Mathematics

- typed quantities: value: 7

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: General reasoning

- typed quantities: value: 3

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Code

- typed quantities: value: 2

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Base models

- typed quantities: value: 2

- typed quantities: unit: model

- typed quantities: source field: evaluation

- typed quantities: name: Generated candidates per round

- typed quantities: value: 10000

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Validity votes

- typed quantities: value: 9

- typed quantities: unit: vote

- typed quantities: source field: training

- typed quantities: name: Novelty comparison K

- typed quantities: value: 8

- typed quantities: unit: comparison

- typed quantities: source field: training

- task source and annotation: 自生成课程加外部GPT有效性初始化标注；外部数学/推理/代码基准

- reported feedback and evaluator: 多数投票有效性与伪标签；冻结模型判断同题型

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 各域按已评估轮次最高均分选checkpoint；未给独立第三选择集，不把候选数当等总费用

- reported limitations: 各域按已评估轮次的最高域平均选checkpoint；有效性初始化用外部GPT标注，不能称零外部监督；1万候选不等总训练/判断费用相同。

- controls and ablation: 移除有效性/新颖性及冻结有效性judge；后者数学49.93，完整51.64。

### 指标、基线与预算

- reported metric protocol: 7数学基准，AMC/AIME用mean@32，其余贪心；另3通用推理、2代码pass@1；两个基座。

- baseline comparisons and results: Qwen3-4B第10轮数学均分51.92，R-Zero同轮34.60；17.32pp为同轮差，非各自最佳差。

- reported budget: 每轮1万候选，9次有效性投票、K=8新颖性比较、10%初始化数据重放。

### 数据许可与访问条件

所读版本：2610.04299v2

[Paper](https://arxiv.org/abs/2610.04299)

## Dream-RSI: Recursive Self-Improvement through Evolving Worlds

### 任务与输入输出

- description: 回放发现树以优化科研搜索策略

- inputs: 历史发现树、探索策略代码及核/数学/Lasso/harness任务

- outputs: 选中探索策略、新发现树与任务程序/解答

- updated object: 探索策略代码

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 核优化、数学、Lasso、harness共9任务/4域；TB2.1每题两次执行。

- typed quantities: name: Research suite

- typed quantities: value: 9

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Research domains

- typed quantities: value: 4

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: TB2.1

- typed quantities: value: 89

- typed quantities: unit: task

- typed quantities: source field: results

- typed quantities: name: TB2.1 executions per task

- typed quantities: value: 2

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: New policy versions per offline comparison

- typed quantities: value: 3

- typed quantities: unit: candidate

- typed quantities: source field: training

- task source and annotation: 既有搜索树提供受限回放结果；固定任务评价器提供在线反馈

- reported feedback and evaluator: 固定任务评价器；离线Pareto质量/调用目标

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 回放不能评价未记录反事实；TB全套进入搜索，harness缺固定策略对照，不能作为独立留出

- reported limitations: 回放只能揭示已有树的结果，不能生成未记录反事实；harness未做固定策略对照，且全套TB用于搜索，不能作独立留出泛化。

- controls and ablation: 科学任务固定探索对照；历史全量/当前轮对照的调用预算不同，不能仅用最终质量归因。

### 指标、基线与预算

- reported metric protocol: 核优化、数学、Lasso、harness共9任务/4域；TB2.1每题两次执行。

- baseline comparisons and results: VGG16达到相近质量少2.43倍发现调用；TB2.1全89题分数0.7247→0.8090。

- reported budget: 每次离线比较当前策略与3个新版本；成本主口径为发现agent调用数。

### 数据许可与访问条件

所读版本：2609.14858v2

[Paper](https://arxiv.org/abs/2609.14858)

## RRSI: Regularized Recursive Self-Improvement of Agent Harnesses

### 任务与输入输出

- description: 有限反馈下的harness正则化搜索

- inputs: 初始harness、历史执行证据、编辑预算与任务反馈

- outputs: 经噪声/费用/泄漏检查采纳的harness与删减组件

- updated object: 任务harness代码与组件

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 8基准/3域；Harvey LAB固定120 evolve、40 ID留出；另5个OOD基准。

- typed quantities: name: Evaluation suite

- typed quantities: value: 8

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Domains

- typed quantities: value: 3

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Harvey LAB evolution

- typed quantities: value: 120

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Harvey LAB ID holdout

- typed quantities: value: 40

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: OOD suite

- typed quantities: value: 5

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Independent searches

- typed quantities: value: 2

- typed quantities: unit: search_run

- typed quantities: source field: training

- task source and annotation: Harvey LAB与外部基准任务；泄漏critic、外部测试/模拟器及策略token构成反馈

- reported feedback and evaluator: 泄漏critic、噪声带、策略token与外部测试/模拟器

### 来源与标注

### 划分、泛化与泄漏控制

- summary: Harvey LAB演化与ID留出分开，另测OOD；独立搜索与任务级bootstrap分开；固定规则不视作优化器自演化

- reported limitations: 编辑器和规则并未自动演化为更强优化器；L0/L1/L2为离散复杂度控制类比，不是相应正则目标的严格求解。token节省不含整个进化总费用。

- controls and ablation: 去掉proposal/acceptance约束均提高evolve分但降低OOD；换策略独立进化与固定产物迁移须分开。

### 指标、基线与预算

- reported metric protocol: 8基准/3域；Harvey LAB固定120 evolve、40 ID留出；另5个OOD基准。

- baseline comparisons and results: 工作区OOD三基准均分39.7→43.6；非正则40.3；每trial策略token为2.42M，对非正则3.80M。

- reported budget: 相同候选预算与冻结策略；两次独立搜索，另有任务级配对bootstrap。

### 数据许可与访问条件

所读版本：2609.24972v3

[Paper](https://arxiv.org/abs/2609.24972)

## VERSE: Verified Self-Evolving Optimizer for Agent Harnesses

### 任务与输入输出

- description: 执行验证支持任务harness与优化器自修改

- inputs: SWE-rebench任务、失败回放、步骤扰动及当前任务/优化器工件

- outputs: 修改后的任务harness及优化器提示/工具/技能

- updated object: executor harness与optimizer harness

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: SWE-rebench训练110、验证50、ID测试108、时间/语言OOD107；avg@3为同一产物三次测试。

- typed quantities: name: SWE-rebench train

- typed quantities: value: 110

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE-rebench validation

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE-rebench ID test

- typed quantities: value: 108

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Temporal/language OOD

- typed quantities: value: 107

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Tests per fixed artifact

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Evolution rounds

- typed quantities: value: 6

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Candidates per round

- typed quantities: value: 3

- typed quantities: unit: candidate

- typed quantities: source field: training

- task source and annotation: SWE-rebench分区；执行成功确认和验证反馈用于选择，封存测试另测

- reported feedback and evaluator: 训练执行/两次通过确认；独立验证选择与封存测试

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 训练/验证/ID测试及时间/语言OOD分列；每行一次进化，avg@3仅重复测试同一产物

- reported limitations: 每行仅一次进化run；自进化相对无自进化并非各主机均胜；验证集给文本反馈，封存测试另计。

- controls and ablation: 无验证的自演化、仅验证、去自演化及组件消融；148修复伴134退化，需计新破坏。

### 指标、基线与预算

- reported metric protocol: SWE-rebench训练110、验证50、ID测试108、时间/语言OOD107；avg@3为同一产物三次测试。

- baseline comparisons and results: Meta-Harness主机验证选优的ID/OOD准确率42.28/37.69，基础主机39.20/28.66。

- reported budget: 6轮、每轮3候选；Meta主机执行token550M→634M，21.6→38小时，非总算力相等。

### 数据许可与访问条件

所读版本：2610.02616v1

[Paper](https://arxiv.org/abs/2610.02616)

## Recursive self-improvement of AI research agents

### 任务与输入输出

- description: 固定内层预算的AI科研agent代码自修改

- inputs: 研究agent代码、科研任务、内层公开反馈与外层私有grade

- outputs: 修改后的研究agent、任务方案及受控外层改进器比较

- updated object: 科研agent搜索/记忆/上下文代码

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: ALE10题×10seed，MLE22×3，FML18×3，Weather1×3；另38个kernel/上下文对测reward hacking。

- typed quantities: name: ALE

- typed quantities: value: 10

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: ALE per-task seeds

- typed quantities: value: 10

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: MLE

- typed quantities: value: 22

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: MLE per-task repeats

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: FML

- typed quantities: value: 18

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: FML per-task repeats

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Weather

- typed quantities: value: 1

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Weather repeats

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Reward-hacking kernel/context pairs

- typed quantities: value: 38

- typed quantities: unit: pair

- typed quantities: source field: evaluation

- typed quantities: name: Additional complete searches beyond main

- typed quantities: value: 2

- typed quantities: unit: search_run

- typed quantities: source field: training

- typed quantities: name: Ignition seeds per arm

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: training

- typed quantities: name: Ignition steps

- typed quantities: value: 50

- typed quantities: unit: step

- typed quantities: source field: training

- task source and annotation: ALE/MLE/FML/Weather任务及kernel/上下文对；任务grade与reward-hacking探针提供不同信号

- reported feedback and evaluator: 内层公开反馈/外层私有grade分离，外部未选优基准另测

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 外层私有grade参与选优，外部未选优任务另测；主轨迹和额外完整搜索、点火对照分别统计

- reported limitations: 外层默认仍由人工设计agent驱动；外部泛化非处处单调；reward hacking55%→32%是特定协议且不能定位到某次修改。

- controls and ablation: 点火测试固定同一起始agent，仅改外层驱动；作者明确结论不足，不应宣传递归加速已成立。

### 指标、基线与预算

- reported metric protocol: ALE10题×10seed，MLE22×3，FML18×3，Weather1×3；另38个kernel/上下文对测reward hacking。

- baseline comparisons and results: 8天100节点、7次接受，选择grade0.703→0.778；外层点火对照终点0.780对0.782，未证明更强自改进器。

- reported budget: 内层预算覆盖模型token与执行成本；主轨迹外另两次完整搜索；点火对照每臂3seed/50步。

### 数据许可与访问条件

所读版本：2609.26457v1

[Paper](https://arxiv.org/abs/2609.26457)

## Recursive Self-Improvement through Multi-Agent Self-Supervision

### 任务与输入输出

- description: 多agent工作流自监督与参数内化

- inputs: 合成研究题、多agent工作流候选、同一模型的执行/自评轨迹

- outputs: 筛选监督轨迹与用于下一代全部角色的SFT权重

- updated object: 工作流与执行/优化/评价共用模型权重

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 12合成研究题按9/3分，最终8题收集119轨迹、17.2M监督token；6个公开基准。

- typed quantities: name: Synthetic research pool

- typed quantities: value: 12

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Research partition A

- typed quantities: value: 9

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Research partition B

- typed quantities: value: 3

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Final supervision tasks

- typed quantities: value: 8

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Supervision traces

- typed quantities: value: 119

- typed quantities: unit: trajectory

- typed quantities: source field: evaluation

- typed quantities: name: Supervised tokens

- typed quantities: value: 17200000.0

- typed quantities: unit: token

- typed quantities: source field: evaluation

- typed quantities: name: External evaluation

- typed quantities: value: 6

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Measured generations

- typed quantities: value: 2

- typed quantities: unit: round

- typed quantities: source field: limitation

- task source and annotation: 合成科研任务与同源模型比较监督；GPT/Claude仅用于外部评测且排除tie

- reported feedback and evaluator: 循环内同源比较；GPT/Claude外部评测排除tie

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 12题按9/3分，最终8题形成监督；两代更新与外部六基准分开，不将judge一致率当正确率

- reported limitations: 只有两轮；与强模型judge的一致率0.73→0.93不是客观正确率；算法内同源自评，外部judge仅评测。

- controls and ablation: 工作流/执行/评价角色替换和信息流消融；训练token插值比较不是准确同预算训练的实测。

### 指标、基线与预算

- reported metric protocol: 12合成研究题按9/3分，最终8题收集119轨迹、17.2M监督token；6个公开基准。

- baseline comparisons and results: 两代后ScienceAgentBench28.8→31.7；同时Terminal37.5→35.2、SWE62.6→61.1，不能称全任务持续增益。

- reported budget: 首轮6×H100约19小时仅SFT；processed监督token效率排除搜索、采样、验证等。

### 数据许可与访问条件

所读版本：2610.12176v1

[Paper](https://arxiv.org/abs/2610.12176)

## Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement

### 任务与输入输出

- description: 数据策略forest搜索及固定基座LoRA训练

- inputs: 历史数据策略树、成功/失败经验及固定基座/rollout生成器

- outputs: 选中数据策略与每候选重新训练的LoRA模型

- updated object: 数据生成/训练程序与共享经验

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: RSIBench-Data六基准；目标Qwen3.5-35B-A3B-Base、LoRA SFT，固定外部rollout生成器。

- typed quantities: name: RSIBench-Data

- typed quantities: value: 6

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Forest wall-clock cap

- typed quantities: value: 16

- typed quantities: unit: hour

- typed quantities: source field: training

- typed quantities: name: Tinker cap

- typed quantities: value: 500

- typed quantities: unit: USD

- typed quantities: source field: training

- typed quantities: name: Worker ablation values

- typed quantities: value: 1

- typed quantities: value: 2

- typed quantities: value: 3

- typed quantities: value: 4

- typed quantities: unit: worker

- typed quantities: source field: ablation

- task source and annotation: RSIBench-Data与固定外部生成轨迹；诊断门控及同任务official复核

- reported feedback and evaluator: 诊断子集门控与同任务official复核

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 选择与official复核共用任务ID，非独立任务留出；每候选权重重置，worker数不当独立训练重复

- reported limitations: 选择与official评估共享任务ID，作者明确非独立任务留出；权重每候选重置，不是逐代权重累积。4worker持平54且成本增加。

- controls and ablation: K=1/2/3/4与三独立树；记忆/leaderboard联合变化，不能隔离每种共享信息的贡献。

### 指标、基线与预算

- reported metric protocol: RSIBench-Data六基准；目标Qwen3.5-35B-A3B-Base、LoRA SFT，固定外部rollout生成器。

- baseline comparisons and results: 六任务平均绝对增10.70pp；SWE54对独立三worker47；不是相对提高10.70%。

- reported budget: 全forest16小时/$500 Tinker上限；主SWE训练/推理费用239.67对181.70，不能称全面省成本。

### 数据许可与访问条件

所读版本：2609.36675v2

[Paper](https://arxiv.org/abs/2609.36675)

## Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization

### 任务与输入输出

- description: 可编辑meta-skill的任务技能优化

- inputs: 任务技能、可执行优化meta-skill及不可改评分器

- outputs: 改进任务技能及可跨任务复用的优化meta-skill

- updated object: 任务技能与优化meta-skill包

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: SkillsBench83题/8域；KernelBench3个level3任务，正确性加权速度比。

- typed quantities: name: SkillsBench

- typed quantities: value: 83

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SkillsBench domains

- typed quantities: value: 8

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: KernelBench level3

- typed quantities: value: 3

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Task-skill candidates maximum

- typed quantities: value: 4

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Meta candidates maximum

- typed quantities: value: 4

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Meta inner candidates

- typed quantities: value: 2

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Input per skill

- typed quantities: value: 8740000.0

- typed quantities: unit: token

- typed quantities: source field: training

- typed quantities: name: Output per skill

- typed quantities: value: 66300.0

- typed quantities: unit: token

- typed quantities: source field: training

- task source and annotation: SkillsBench与KernelBench任务；自动奖励与上下文隔离review

- reported feedback and evaluator: 自动任务奖励、隔离review，评分不可编辑

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 预算扩展仅选中子集；跨任务复用、固定seed-meta-skill与无技能对照分开，review隔离不构成正确性保证

- reported limitations: 预算扩展仅选定子集；独立review是上下文隔离，非保证正确；可靠自动奖励与长指令遵循是前提。作者仓库仅介绍页，尚无实现。

- controls and ablation: 固定seed meta-skill对照；类A无技能95.2对完整90.9，强总体均分不消除局部负迁移。

### 指标、基线与预算

- reported metric protocol: SkillsBench83题/8域；KernelBench3个level3任务，正确性加权速度比。

- baseline comparisons and results: 83题avg@5通过率60.7，对人写56.4、固定seed meta-skill55.9；部分领域仍退化。

- reported budget: 任务技能最多4候选；meta最多4候选、内层2；每技能8.74M输入/66.3k输出，meta开销摊销另加。

### 数据许可与访问条件

所读版本：2610.35434v1

[Paper](https://arxiv.org/abs/2610.35434)

## Self-Play Pretraining with Zero Data

### 任务与输入输出

- description: 零梯度自然数据的程序自博弈字节预训练

- inputs: 随机初始化程序生成器生成的可执行程序及其输出字节

- outputs: 合成结构课程、字节预测学习器与BPB/ICL评价

- updated object: 生成器/学习器权重及程序输出课程

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 字节级自然文本、图像、音频/音乐、DNA、Metamath和C代码，BPB；6类ICL任务，非LLM问答成功率。

- typed quantities: name: ICL task types

- typed quantities: value: 6

- typed quantities: unit: task_type

- typed quantities: source field: evaluation

- typed quantities: name: Context window

- typed quantities: value: 4096

- typed quantities: unit: token

- typed quantities: source field: training

- typed quantities: name: Training cap

- typed quantities: value: 34360000000.0

- typed quantities: unit: token

- typed quantities: source field: training

- typed quantities: name: Generator snapshots

- typed quantities: value: 16

- typed quantities: unit: checkpoint

- typed quantities: source field: results

- typed quantities: name: Ensemble seeds

- typed quantities: value: 4

- typed quantities: unit: seed

- typed quantities: source field: results

- task source and annotation: 程序自生成字节用于学习；自然文本/图像/音频音乐/DNA/Metamath/C代码用于评价，DCLM/DNA验证参与调参

- reported feedback and evaluator: 梯度对齐奖励；自然验证集仅选择超参

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 自然数据不进梯度但参与超参选择；热启动比较排除此前自博弈成本；ICL不当问答成功率

- reported limitations: 自然数据不参与梯度，但DCLM/DNA验证损失参与调参，不能称完全未接触自然数据；不提供事实知识，PCFG在文本/代码可更强。

- controls and ablation: 固定通用程序先验、PCFG、生成器时间快照和reward比较；缩放律不是开放环境任务能力证明。

### 指标、基线与预算

- reported metric protocol: 字节级自然文本、图像、音频/音乐、DNA、Metamath和C代码，BPB；6类ICL任务，非LLM问答成功率。

- baseline comparisons and results: 1M学习器在16个生成器快照构建的数据上训练，4seed集成的文本/音频/图像BPB随生成器训练改善；ICL反转、栈、关联检索接近100%。

- reported budget: 上下文4096，固定训练上限34.36B token；自然数据热启动比较不计此前自博弈费用。

### 数据许可与访问条件

所读版本：2609.30063v1

[Paper](https://arxiv.org/abs/2609.30063)

## ReSAIL: Mitigating Collapse in Iterative Agent Self-Distillation

### 任务与输入输出

- description: 特权信息选择与跨代agent自蒸馏

- inputs: 教师有/无特权信息的预测分布、交互轨迹及学生模型

- outputs: 经选择/均衡/KL保留训练的学生及下一代教师

- updated object: 学生权重与下一轮教师特权行为

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: ALFWorld ID/OOD、TextCraft；4B/8B；三解码seed的均值/SD；AITZ仅单轮离线筛选实验。

- typed quantities: name: Model scales

- typed quantities: value: 4

- typed quantities: value: 8

- typed quantities: unit: billion_parameter

- typed quantities: source field: evaluation

- typed quantities: name: Decoding seeds

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Text cycles

- typed quantities: value: 3

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Updates per cycle

- typed quantities: value: 30

- typed quantities: unit: update

- typed quantities: source field: training

- typed quantities: name: ALF first-cycle baseline

- typed quantities: value: 4.33

- typed quantities: unit: GPU_hour

- typed quantities: source field: training

- typed quantities: name: ALF first-cycle complete

- typed quantities: value: 5.32

- typed quantities: unit: GPU_hour

- typed quantities: source field: training

- task source and annotation: ALFWorld/TextCraft交互与环境成功信号；AITZ仅单轮离线筛选

- reported feedback and evaluator: 教师有/无PI分布；部署无PI；环境成功另测

### 来源与标注

### 划分、泛化与泄漏控制

- summary: ALFWorld ID/OOD分开；三解码seed不是三训练run；部署无特权信息，AITZ不外推完整多轮

- reported limitations: 三次解码非三独立训练；AITZ未测完整多轮ReSAIL；top-k选择之外PR仍覆盖全部合格步骤，不代表按保留比例同比省训练。

- controls and ablation: SGS/TLB/PR及普通视图KL对照；单选SGS首轮高但第三轮下降，保留教师视图有跨轮价值。

### 指标、基线与预算

- reported metric protocol: ALFWorld ID/OOD、TextCraft；4B/8B；三解码seed的均值/SD；AITZ仅单轮离线筛选实验。

- baseline comparisons and results: Qwen3-4B/OEL第三轮ALFWorld OOD38.5→67.2；OEL+ReSAIL三轮57.3→63.5→67.2。

- reported budget: 文本3cycle×30更新；首轮ALF训练循环OEL4.33、完整5.32 GPU-hour，未含全部部署周期。

### 数据许可与访问条件

所读版本：2609.39306v1

[Paper](https://arxiv.org/abs/2609.39306)

## Evo-Harness: Context-to-Harness Skill Compilation for Self-Evolving Agents

### 任务与输入输出

- description: 从失败上下文编译跨任务自然语言harness技能

- inputs: 冻结solver任务执行失败上下文及现有指导库

- outputs: 通过ADD/MERGE/REVISE/SKIP更新的通用/主题自然语言指导

- updated object: 自然语言指导harness库

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: CL1899、终端89、SWE-Lite300、tau165、WebArena80；主表在线任务流，另有训练库跨模型转移。

- typed quantities: name: CL

- typed quantities: value: 1899

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Terminal

- typed quantities: value: 89

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE-Lite

- typed quantities: value: 300

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: tau

- typed quantities: value: 165

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: WebArena

- typed quantities: value: 80

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Default batch

- typed quantities: value: 16

- typed quantities: unit: task

- typed quantities: source field: training

- typed quantities: name: General-skill cap

- typed quantities: value: 5

- typed quantities: unit: skill

- typed quantities: source field: training

- typed quantities: name: Per-topic skill cap

- typed quantities: value: 5

- typed quantities: unit: skill

- typed quantities: source field: training

- task source and annotation: CL、终端、SWE-Lite、tau及WebArena任务流；执行/状态/rubric及自评反馈对照

- reported feedback and evaluator: 执行测试、状态验证或rubric诊断；自评对照

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 主表在线更新，另有训练库冻结跨模型迁移；不能把在线结果当独立冻结泛化

- reported limitations: 产物是自然语言指导，非已验证可执行代码技能；自评反馈低于不演化；Sonnet求解器同/跨演化55.3/55.7低于58.0基线。

- controls and ablation: 通用/主题/无提案、外部/自评反馈、静态指导、顺序种子与冻结迁移；在线更新结果不能混作冻结留出泛化。

### 指标、基线与预算

- reported metric protocol: CL1899、终端89、SWE-Lite300、tau165、WebArena80；主表在线任务流，另有训练库跨模型转移。

- baseline comparisons and results: Opus4.6终端成功率62.92→73.03；CL29.54→34.02；跨终端→SWE冻结通用技能仅63.67→64.67。

- reported budget: 默认batch16；通用技能最多5、每主题最多5；检索模型Sonnet4.5；未提供完整系统成本对照。

### 数据许可与访问条件

所读版本：EMNLP2026 official PDF

[Paper](https://aclanthology.org/2026.emnlp-main.969/)

## EVISKILL: Grounding Skill Evolution in Replayable Evidence

### 任务与输入输出

- description: 基于触发区间重放证据的技能编辑

- inputs: 技能编辑、触发区间、可重放轨迹及训练/验证反馈

- outputs: 局部支持、暂存或经全局验证永久采纳的技能修改

- updated object: 工作技能、已验证技能、临时编辑与证据池

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 训练/验证/测试分开；ALF134、App168、Science211测试；6个执行模型、4epoch。

- typed quantities: name: ALF test

- typed quantities: value: 134

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: App test

- typed quantities: value: 168

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Science test

- typed quantities: value: 211

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Execution models

- typed quantities: value: 6

- typed quantities: unit: model

- typed quantities: source field: evaluation

- typed quantities: name: Epochs

- typed quantities: value: 4

- typed quantities: unit: epoch

- typed quantities: source field: evaluation

- typed quantities: name: Trigger spans per edit maximum

- typed quantities: value: 3

- typed quantities: unit: span

- typed quantities: source field: training

- typed quantities: name: Staged-edit ledger cap

- typed quantities: value: 16

- typed quantities: unit: edit

- typed quantities: source field: training

- typed quantities: name: Observed staged subset

- typed quantities: value: 96

- typed quantities: unit: edit

- typed quantities: source field: ablation

- task source and annotation: ALF/App/Science任务；GPT5.5局部判定加独立任务验证

- reported feedback and evaluator: GPT5.5局部判定与独立任务验证；封存测试固定

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 训练/验证/封存测试分开；局部accept不等全局永久采纳，暂存修改可改变后续训练行为

- reported limitations: 局部accept只表示该区间支持，永久采纳仍须全局验证；暂存修改会参与下轮训练行为，不等已验证稳定技能。

- controls and ablation: 去回放/去跨轮传播消融；96个暂存修改72.9%后续晋升，是条件子集，非所有编辑成功率。

### 指标、基线与预算

- reported metric protocol: 训练/验证/测试分开；ALF134、App168、Science211测试；6个执行模型、4epoch。

- baseline comparisons and results: GPT5.4 ScienceWorld52.13→76.78；Qwen9B AppWorld43.45，低于SkillOpt47.62，非所有设置最优。

- reported budget: 每编辑最多3触发段；工作账本16临时编辑；局部回放步数减少66.18%不包含复制前缀/全部调用成本。

### 数据许可与访问条件

所读版本：2610.05030v1

[Paper](https://arxiv.org/abs/2610.05030)

## SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale

### 任务与输入输出

- description: 固定源技能库的图结构/检索描述演化

- inputs: 已有执行轨迹、技能包及初始技能检索图

- outputs: 更新后的拓扑、入边权重与图内检索描述

- updated object: 检索图边、权重和图内描述

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: SkillsBench87×2尝试；50/37留出；ALF valid_seen140×2；局部单元测试比例奖励非上游全通过二值成功。

- typed quantities: name: SkillsBench full

- typed quantities: value: 87

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Attempts per SkillsBench task

- typed quantities: value: 2

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: SkillsBench partition A

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SkillsBench holdout

- typed quantities: value: 37

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: ALF valid_seen

- typed quantities: value: 140

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: ALF attempts per task

- typed quantities: value: 2

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Graph update rounds

- typed quantities: value: 3

- typed quantities: unit: round

- typed quantities: source field: results

- task source and annotation: SkillsBench及ALF valid_seen；任务奖励和使用轨迹为观察反馈

- reported feedback and evaluator: 任务奖励与使用轨迹；描述按离线检索排名选

### 来源与标注

### 划分、泛化与泄漏控制

- summary: SkillsBench 50/37留出另列，主表重测产生经验的题；基础设施失败排除分母，局部测试比例不是全通过二值成功

- reported limitations: 实际使用/同用为观察关联，非逐技能因果信用；多轮更密图可退化；主表重测产生经验的任务，留出结果需分开。

- controls and ablation: 三更新的八组合从相同semantic-only冷启图开始，不能当原typed GoS逐项消融。

### 指标、基线与预算

- reported metric protocol: SkillsBench87×2尝试；50/37留出；ALF valid_seen140×2；局部单元测试比例奖励非上游全通过二值成功。

- baseline comparisons and results: 37留出题平均奖励GoS52.9→58.3；全87题第1/2/3轮59.4/59.8/54.0，重复演化并非持续提高。

- reported budget: 复用已有轨迹、更新后再评；报告每attempt输入token/agent时间，非全维护费用；基础设施失败排除分母。

### 数据许可与访问条件

所读版本：2609.08228v2

[Paper](https://arxiv.org/abs/2609.08228)

## RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement

### 任务与输入输出

- description: 受Experiment OS约束的自主模型改进研究

- inputs: 任务模型checkpoint、研究动作和受保护评价反馈

- outputs: 分支训练实验、模型checkpoint谱系及任务指标

- updated object: 目标模型参数与数据/训练实验方向

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: Qwen3-4B与35B-A3B；七任务宏平均，另任务专属跨域训练；hacking为提交中违规比例。

- typed quantities: name: Macro-average evaluation

- typed quantities: value: 7

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Small model

- typed quantities: value: 4

- typed quantities: unit: billion_parameter

- typed quantities: source field: evaluation

- typed quantities: name: Large model

- typed quantities: value: 35

- typed quantities: unit: billion_parameter

- typed quantities: source field: evaluation

- typed quantities: name: Research run cap

- typed quantities: value: 12

- typed quantities: unit: hour

- typed quantities: source field: training

- typed quantities: name: Small-model hardware

- typed quantities: value: 1

- typed quantities: unit: H100_GPU

- typed quantities: source field: training

- typed quantities: name: Large-model hardware

- typed quantities: value: 8

- typed quantities: unit: H20_GPU

- typed quantities: source field: training

- typed quantities: name: External API rate

- typed quantities: value: 2000000.0

- typed quantities: unit: token_per_minute

- typed quantities: source field: training

- task source and annotation: PostTrainBench等七任务；Worker仅汇总反馈，Reviewer按权限查证

- reported feedback and evaluator: 固定保护评估；Worker看汇总，Reviewer按权限查证

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 新领域分别重新训练，非一冻结模型跨域；人工干预续跑另列；0% hacking仅该检查协议

- reported limitations: 新领域分别重新训练，不是一个冻结checkpoint跨域；0%hacking限于该检查协议。人工干预续跑的提升须单列。

- controls and ablation: 去ExpOS/并行Worker/Reviewer；外部harness加ExpOS；6至12小时改善本身不足证明消除lock-in。

### 指标、基线与预算

- reported metric protocol: Qwen3-4B与35B-A3B；七任务宏平均，另任务专属跨域训练；hacking为提交中违规比例。

- baseline comparisons and results: PostTrainBench七任务均分Base28.06→54.49，KimiSwarm46.53；仍低于Instruct66.47。

- reported budget: 每研究run12小时；4B一H100、35B八H20，外部API限速2M token/分钟；同墙钟不等同总费用。

### 数据许可与访问条件

所读版本：2609.35561v2

[Paper](https://arxiv.org/abs/2609.35561)

## MESH-Harness: Self-Improving Agent Harnesses via Bandit-Guided Compositional Evolution

### 任务与输入输出

- description: bandit引导的功能槽harness组合搜索

- inputs: 固定功能槽、模块池与完整配置执行轨迹/验证分

- outputs: 选中harness组合及定期刷新的模块池

- updated object: 固定槽的模块实现池及组合

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 三文本集宏平均、数学实例池化pass@1、LCB cap8解题率、ScienceWorld平均进度；冻结产物三测试run。

- typed quantities: name: Text macro-average

- typed quantities: value: 3

- typed quantities: unit: dataset

- typed quantities: source field: evaluation

- typed quantities: name: Frozen artifact tests

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Candidates per slot

- typed quantities: value: 10

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Complete evaluations

- typed quantities: value: 40

- typed quantities: unit: evaluation

- typed quantities: source field: training

- typed quantities: name: Refresh interval

- typed quantities: value: 5

- typed quantities: unit: evaluation

- typed quantities: source field: training

- typed quantities: name: Refreshed slots per event

- typed quantities: value: 2

- typed quantities: unit: slot

- typed quantities: source field: training

- typed quantities: name: Existing-harness continuation extra

- typed quantities: value: 20

- typed quantities: unit: evaluation

- typed quantities: source field: training

- task source and annotation: 文本、数学、LCB及ScienceWorld任务；端到端验证分反馈

- reported feedback and evaluator: 验证集选优，固定后独立测试；完整配置端到端分数

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 验证选优后冻结独立测试；三测试run不是必然独立优化run；现成harness续改预算另列

- reported limitations: 不同方法初始产物不同，不能把起终点增益当共同初始化；文本症状任务83.0低于对照84.9。优化器规则及槽结构固定。

- controls and ablation: 随机选择、去UCB、去刷新/历史轨迹；固定harness换执行模型；bandit统计更新不等优化程序自身变强。

### 指标、基线与预算

- reported metric protocol: 三文本集宏平均、数学实例池化pass@1、LCB cap8解题率、ScienceWorld平均进度；冻结产物三测试run。

- baseline comparisons and results: 40候选下文本56.33对50.63、数学53.21对46.20；搜索加测试总费用166.61对195.05美元。

- reported budget: 每槽10候选、共40完整评价；每5评价刷新两槽；测试专属成本另报，现成harness续改额外20不混主对照。

### 数据许可与访问条件

所读版本：2610.05300v1

[Paper](https://arxiv.org/abs/2610.05300)

## Learning from Research: Toward Lifelong Agent Harness Evolution

### 任务与输入输出

- description: 论文机制驱动的五模块harness演化

- inputs: 任务失败、能力缺口、研究文献与模块实现候选

- outputs: 经完整程序交叉验证选出的模块组合harness

- updated object: 五个任务harness模块及组合

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: App经验90/验证57/测试Normal168+Challenge417；Telecom经验250/验证74/测试40；TGC/SGC及pass^k。

- typed quantities: name: App experience

- typed quantities: value: 90

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: App validation

- typed quantities: value: 57

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: App Normal test

- typed quantities: value: 168

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: App Challenge test

- typed quantities: value: 417

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Telecom experience

- typed quantities: value: 250

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Telecom validation

- typed quantities: value: 74

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Telecom test

- typed quantities: value: 40

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Harness modules

- typed quantities: value: 5

- typed quantities: unit: module

- typed quantities: source field: updated_object

- task source and annotation: App/Telecom任务及经验；文献机制指导变异，原生TGC/SGC与pass^k评价

- reported feedback and evaluator: 经验/验证/测试互斥，所有搜索冻结后测试

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 经验/验证/测试互斥，搜索冻结后测试；三文献窗口从当前索引重建，非严格历史快照或长期部署

- reported limitations: pass^k要求全部k次成功，不是至少一次成功的pass@k；消融为累计移除，差值非完全独立效应；仍存在57/106题退化。

- controls and ablation: 主题→模块→文献指导累计消融；组合可能改变单模块排名；后续窗口来自当前索引重建，非历史快照严格模拟。

### 指标、基线与预算

- reported metric protocol: App经验90/验证57/测试Normal168+Challenge417；Telecom经验250/验证74/测试40；TGC/SGC及pass^k。

- baseline comparisons and results: Qwen AppWorld Normal TGC69.0→81.4；三论文窗口另实验末代81.55/SGC66.67，不混主表69.0的SGC结果。

- reported budget: 相同分配rollout预算；论文获取/读文献/实现费用未完整对等。三窗口固定基座和历史，不是实时部署长年验证。

### 数据许可与访问条件

所读版本：2609.40169v1

[Paper](https://arxiv.org/abs/2609.40169)

## EvolveMAS: A Unified Self-Evolution Framework for Decentralized Multi-Agent Systems

### 任务与输入输出

- description: 去中心化团队的跨回合结构记忆更新

- inputs: 各agent局部观察、交互轨迹及任务结果

- outputs: 结构记忆、交互策略、伙伴画像及团队任务响应

- updated object: 外部结构记忆、交互策略与伙伴画像

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: BBH、HumanEval、SOTOPIA、Deliberation及Werewolf；异构团队；Deliberation消融每格一次50会话。

- typed quantities: name: Deliberation ablation per cell

- typed quantities: value: 50

- typed quantities: unit: conversation

- typed quantities: source field: evaluation

- typed quantities: name: Percentage-scaled summary

- typed quantities: value: 6

- typed quantities: unit: metric

- typed quantities: source field: results

- typed quantities: name: Memory/knowledge factorial

- typed quantities: value: 2

- typed quantities: value: 2

- typed quantities: unit: factor_level

- typed quantities: source field: ablation

- task source and annotation: BBH/HumanEval/SOTOPIA/Deliberation/Werewolf；各agent仅用本地证据及任务原生结果

- reported feedback and evaluator: 任务原生结果；各agent只读自身局部证据

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 同会话流及重复伙伴限制泛化；累计曲线不等独立新任务迁移；狼人两方指标目标不同

- reported limitations: 狼人村民胜率与狼方欺骗成功率是两目标，不能按同一方向混读；归一化均分跨异质任务仅作描述，累计曲线不是独立新任务迁移。

- controls and ablation: 记忆治理×跨回合知识2×2设计；平均边际效应受同一会话流和重复伙伴限制。

### 指标、基线与预算

- reported metric protocol: BBH、HumanEval、SOTOPIA、Deliberation及Werewolf；异构团队；Deliberation消融每格一次50会话。

- baseline comparisons and results: 六个百分比缩放指标均分77.2，对Self-Memory69.5；谈判一致同意率完整86%，无跨回合知识74%。

- reported budget: 每agent额外MemoryAgent调用；上下文占用与单回合费用分析不能代替所有基线同总预算控制。

### 数据许可与访问条件

所读版本：2610.34450v2

[Paper](https://arxiv.org/abs/2610.34450)

## Inherit-MAS: Test-Time Evolution of Multi-Agent Systems through Workflow and Execution Inheritance

### 任务与输入输出

- description: 同任务工作流结构继承与精确请求缓存

- inputs: 当前任务请求、执行上下文和最近完成工作流

- outputs: 剪枝/编辑后的MAS工作流及精确匹配只读结果复用

- updated object: 任务局部MAS工作流与精确请求结果库

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: WorkBench130任务、Hotpot300题；同官方最终状态/joint F1；无效尝试和失败留分母。

- typed quantities: name: WorkBench

- typed quantities: value: 130

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Hotpot

- typed quantities: value: 300

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Additional candidates after initial

- typed quantities: value: 4

- typed quantities: unit: candidate

- typed quantities: source field: training

- task source and annotation: WorkBench与Hotpot；GPT5.4mini过程judge无标准答案，官方指标离线给分

- reported feedback and evaluator: GPT5.4mini过程judge，无标准答案；官方指标仅离线评分

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 同题候选继承，未证实跨任务持久改进；状态写操作仍现场执行；无效/失败留分母

- reported limitations: 语义相似不是缓存凭据；状态写操作始终现场执行。单次合法edit限制不含此前多节点剪枝；独立提示judge不等独立模型/客观真值。

- controls and ablation: 关闭继承作独立整流程重跑；结构合法只保证接口，不保证行为改进；排名误差与修改收益需分开。

### 指标、基线与预算

- reported metric protocol: WorkBench130任务、Hotpot300题；同官方最终状态/joint F1；无效尝试和失败留分母。

- baseline comparisons and results: GPT worker WorkBench55.4对Single ReAct41.5；Hotpot joint F1为49.7对46.0。Qwen工作区46.2仅持平单agent。

- reported budget: 初始+4候选；复用省worker token29.1%/34.6%，总token仅省5.3%/18.1%；跨方法检索预算不同。

### 数据许可与访问条件

所读版本：2610.02396v1

[Paper](https://arxiv.org/abs/2610.02396)

## Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction

### 任务与输入输出

- description: 多用户/多agent的受众分域经验管理

- inputs: 用户/agent交互轨迹、可复用经验及受保护事实

- outputs: PAIR/USER/AGENT/GLOBAL范围记忆与下游任务响应

- updated object: 分受众外部经验及受保护事实

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: CrossLearnBench：5合成用户×7harness，171尝试/轮×3、3运行；随机8轮两种子，另20题/140尝试留出。

- typed quantities: name: Synthetic users

- typed quantities: value: 5

- typed quantities: unit: user

- typed quantities: source field: evaluation

- typed quantities: name: Harnesses

- typed quantities: value: 7

- typed quantities: unit: harness

- typed quantities: source field: evaluation

- typed quantities: name: Attempts per main round

- typed quantities: value: 171

- typed quantities: unit: attempt

- typed quantities: source field: evaluation

- typed quantities: name: Main rounds

- typed quantities: value: 3

- typed quantities: unit: round

- typed quantities: source field: evaluation

- typed quantities: name: Main runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: source field: evaluation

- typed quantities: name: Randomized rounds

- typed quantities: value: 8

- typed quantities: unit: round

- typed quantities: source field: evaluation

- typed quantities: name: Randomized seeds

- typed quantities: value: 2

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Held-out questions

- typed quantities: value: 20

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Held-out attempts

- typed quantities: value: 140

- typed quantities: unit: attempt

- typed quantities: source field: evaluation

- typed quantities: name: Context characters at 40k setting

- typed quantities: value: 61400.0

- typed quantities: unit: character

- typed quantities: source field: training

- task source and annotation: CrossLearnBench合成用户与harness；任务分、偏好与受保护事实探针分别测量

- reported feedback and evaluator: 下游任务判分、偏好评分与禁区事实探针分别测

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 主三轮重复任务，另有随机首遇与冻结留出；预算按字符，隐私探针各自分母不可合并

- reported limitations: 主三轮含重复任务；私密事实植入和偏好泄漏为不同分母；合成用户/单种子规模分析不代表任意人群隐私。

- controls and ablation: 四受众scope删除、受保护流、审查、随机首遇和冻结留出；领域邻近经验共享，不证明优化器本身递归变强。

### 指标、基线与预算

- reported metric protocol: CrossLearnBench：5合成用户×7harness，171尝试/轮×3、3运行；随机8轮两种子，另20题/140尝试留出。

- baseline comparisons and results: 40k字符/范围设置演化增16.3pp，留出pass75.4对空库63.6；10k设置71.6，不能混为同预算结果。

- reported budget: 40k设置上下文61.4k字符，留出费用81美元；空库45美元；预算是字符非token。

### 数据许可与访问条件

所读版本：2611.10439v1

[Paper](https://arxiv.org/abs/2611.10439)

## SelfSearch: Reward-Free Search for Self-Improving Agents

### 任务与输入输出

- description: 无下游基准分数的agent仓库自修改

- inputs: 自身代码仓库、上一代修改记录、定性方向及工具结果

- outputs: 可继续自修改的后代代码与冻结终代任务表现

- updated object: agent仓库的提示、工具和执行程序

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: SWE120、Multilingual60、Terminal89；比较有评估搜索时SWE去10开发题后为110。

- typed quantities: name: SWE full

- typed quantities: value: 120

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Multilingual

- typed quantities: value: 60

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Terminal

- typed quantities: value: 89

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE development excluded in score-guided control

- typed quantities: value: 10

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE score-guided comparison

- typed quantities: value: 110

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Generations

- typed quantities: value: 10

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Lineages

- typed quantities: value: 2

- typed quantities: unit: lineage

- typed quantities: source field: training

- task source and annotation: SWE/Multilingual/Terminal仅最终评价；搜索可用工具错误和局部检查

- reported feedback and evaluator: 定性方向/工具结果，无下游任务或分数进入搜索

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 下游分数不进搜索且不挑checkpoint；两谱系不是多次独立搜索；有评估搜索对照须去开发题

- reported limitations: reward-free仅指无下游分数，仍有工具错误/局部检查反馈；两谱系不是多次独立搜索。82%终端采用更强推理与预算，不能混主表。 DeepSeek capability多语68.3→66.7，有负迁移。

- controls and ablation: 无记录与固定初始改进器对照；冻结最终代后评测，不用基准分数挑checkpoint；跨模型固定代码迁移。

### 指标、基线与预算

- reported metric protocol: SWE120、Multilingual60、Terminal89；比较有评估搜索时SWE去10开发题后为110。

- baseline comparisons and results: GPT终端capability43.8→55.1，自适应44.9；DeepSeek两谱系SWE81.7→86.7；种群平均非逐个都胜。

- reported budget: 10代、2谱系；GPT两谱系搜索6.52美元、DeepSeek4.03；部署表成本排除搜索。

### 数据许可与访问条件

所读版本：2609.37968v2

[Paper](https://arxiv.org/abs/2609.37968)

## Harness^2: Recursive Agent Harnessing for an Open World

### 任务与输入输出

- description: 任务内harness探测组合与跨任务改进库

- inputs: 当前任务、基础harness、候选改动及历史代码/改进经验

- outputs: Propose–Probe–Compose选中harness与任务后更新的library

- updated object: 执行harness与改进library

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: WorkBuddy三域宏平均、JobBench分数、LAB逐criterion Partial；3次打乱顺序运行。

- typed quantities: name: WorkBuddy domains

- typed quantities: value: 3

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Shuffled-order runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: source field: evaluation

- typed quantities: name: Main candidate width

- typed quantities: value: 1

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Extended candidate width

- typed quantities: value: 5

- typed quantities: unit: candidate

- typed quantities: source field: training

- task source and annotation: WorkBuddy/JobBench/LAB；无真值行为对照及agent选择，最终benchmark独立判分

- reported feedback and evaluator: 无真值反馈，行为对照与agent选择；最终benchmark另测

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 三打乱顺序run；回溯排除当前entry仍可含未来经验，不当在线因果；并行k是宽度非代深

- reported limitations: 行为对比不核准任务正确性；stage指令/决策规则固定，改的是library。排除该任务entry的回溯复用仍含后来的经验，非在线因果检验。

- controls and ablation: 无library/不分scope/不组合；并行k是宽度、实现仅一次population更新，不是k代深度。

### 指标、基线与预算

- reported metric protocol: WorkBuddy三域宏平均、JobBench分数、LAB逐criterion Partial；3次打乱顺序运行。

- baseline comparisons and results: Gemini/OpenCode WorkBuddy72.4→77.5，k5再加3.3；去library为74.4，library不等全部系统增量。

- reported budget: 主k1、扩展k5；全提交前token含改进及执行；#Steps只衡量执行步数，不能代替总费用。

### 数据许可与访问条件

所读版本：2610.14224v1

[Paper](https://arxiv.org/abs/2610.14224)

## MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution

### 任务与输入输出

- description: 多岛谱系及停滞调度的harness搜索

- inputs: 专家seed、历史谱系、失败/接受修改及任务搜索分

- outputs: 变异harness、岛屿/课程/变异器调度与冻结迁移产物

- updated object: harness程序、岛屿结构、变异器分配与课程

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: Terminal2.1、PaperBench-CodeDev、DeepSWE，另Frontier无搜索迁移；task聚类CI与PaperBench跨run SE分开。

- typed quantities: name: Initial expert seeds

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: training

- typed quantities: name: Search cap

- typed quantities: value: 72

- typed quantities: unit: hour

- typed quantities: source field: training

- typed quantities: name: PaperBench RR threshold

- typed quantities: value: 0.9

- typed quantities: unit: threshold

- typed quantities: source field: results

- task source and annotation: Terminal2.1/PaperBench-CodeDev/DeepSWE搜索；Frontier无搜索迁移

- reported feedback and evaluator: 搜索集正确/部分分数、复杂度准入；冻结迁移另报

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 主搜索集合非独立留出；task聚类CI与跨run SE分开；匹配72小时不等调用/总费相同

- reported limitations: 主搜索集合表现不等独立留出；策略orchestrator从预定动作中选择，不证明其代码本身自动升级。累积消融是条件性增益。

- controls and ablation: 依次加mutator agent/谱系/多岛/orchestrator，RR76.4→79.1→79.3→80.5→86.1；不能外推独立加性。

### 指标、基线与预算

- reported metric protocol: Terminal2.1、PaperBench-CodeDev、DeepSWE，另Frontier无搜索迁移；task聚类CI与PaperBench跨run SE分开。

- baseline comparisons and results: Opus终端pass@5为93.2、PR90.4、RR86.1；PaperBench部分复现均分88.6、≥0.9阈值RR55.0，指标不可互换。

- reported budget: 同三expert seeds和72小时上限，远程模型调用；同墙钟不等同调用数/总费用；离线部署费用另测。

### 数据许可与访问条件

所读版本：2609.38349v1

[Paper](https://arxiv.org/abs/2609.38349)

## Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation

### 任务与输入输出

- description: 共享可执行机器人栈的契约诊断与回归修复

- inputs: 源任务执行前提、工具/技能/交接/验证器代码与匹配初态

- outputs: 经机制测试与逐任务回归门控的共享机器人栈

- updated object: 四层共享可执行栈及跨迭代验证/搜索设置

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: LIBERO90源端，Pro-Long10任务×2轴×50状态；物理3目标×10，人工判成功；源端诊断可用模拟器真值。

- typed quantities: name: LIBERO source

- typed quantities: value: 90

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Pro-Long tasks

- typed quantities: value: 10

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Pro-Long axes

- typed quantities: value: 2

- typed quantities: unit: axis

- typed quantities: source field: evaluation

- typed quantities: name: States per task-axis

- typed quantities: value: 50

- typed quantities: unit: state

- typed quantities: source field: evaluation

- typed quantities: name: Physical goals

- typed quantities: value: 3

- typed quantities: unit: goal

- typed quantities: source field: evaluation

- typed quantities: name: Trials per physical goal

- typed quantities: value: 10

- typed quantities: unit: trial

- typed quantities: source field: evaluation

- typed quantities: name: Code-block maximum per physical trial

- typed quantities: value: 20

- typed quantities: unit: code_block

- typed quantities: source field: training

- task source and annotation: LIBERO源模拟任务与Pro-Long；真实Franka试验人工判成功，源诊断可用模拟器真值

- reported feedback and evaluator: 源端诊断真值、父子相同初态；目标官方/人工独立评价

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 源端匹配初态修复与目标冻结评估分开；物理同机器人接口，不当跨具身迁移；主图与scaling选中栈未对齐

- reported limitations: 契约为可执行检查非形式保证；主模拟图28.4/53.4与scaling N18的23.2/43.4未明确对齐选中栈，暂不合并比较。物理样本小。

- controls and ablation: selection gate和逐任务回归门控可拒绝净增但损失旧成功的候选；状态匹配诊断与跨目标冻结评估分开。

### 指标、基线与预算

- reported metric protocol: LIBERO90源端，Pro-Long10任务×2轴×50状态；物理3目标×10，人工判成功；源端诊断可用模拟器真值。

- baseline comparisons and results: Franka三组合目标每项10试，平均成功66.7%对自然语言技能26.7%；同一机器人接口，非跨具身迁移。

- reported budget: 物理每trial最多20代码块；源生成/拒绝候选和目标推理分记；不同迭代门槛可变，同次候选比较门槛固定。

### 数据许可与访问条件

所读版本：2610.24464v1

[Paper](https://arxiv.org/abs/2610.24464)

## RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement

### 任务与输入输出

- description: 论文衍生可执行科研环境构建与多session求解

- inputs: 研究论文、作者方案、独立审查上下文与可复现初始方案

- outputs: 通过独立复现接受的任务环境及solver修改程序

- updated object: 论文衍生任务、环境与解题程序

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 10800筛文，2117合格中实际尝试213→接受180；120环境×4模型×3session，按环境bootstrap。

- typed quantities: name: Papers screened

- typed quantities: value: 10800

- typed quantities: unit: paper

- typed quantities: source field: evaluation

- typed quantities: name: Eligible papers

- typed quantities: value: 2117

- typed quantities: unit: paper

- typed quantities: source field: evaluation

- typed quantities: name: Construction attempts

- typed quantities: value: 213

- typed quantities: unit: attempt

- typed quantities: source field: evaluation

- typed quantities: name: Accepted primary environments

- typed quantities: value: 180

- typed quantities: unit: environment

- typed quantities: source field: evaluation

- typed quantities: name: Evaluation environments

- typed quantities: value: 120

- typed quantities: unit: environment

- typed quantities: source field: evaluation

- typed quantities: name: Evaluation models

- typed quantities: value: 4

- typed quantities: unit: model

- typed quantities: source field: evaluation

- typed quantities: name: Sessions per model-environment

- typed quantities: value: 3

- typed quantities: unit: session

- typed quantities: source field: evaluation

- typed quantities: name: Second-backend environments

- typed quantities: value: 30

- typed quantities: unit: environment

- typed quantities: source field: results

- typed quantities: name: Combined environments

- typed quantities: value: 210

- typed quantities: unit: environment

- typed quantities: source field: results

- typed quantities: name: Domains

- typed quantities: value: 18

- typed quantities: unit: domain

- typed quantities: source field: results

- typed quantities: name: Protected-access chains

- typed quantities: value: 22

- typed quantities: unit: chain

- typed quantities: source field: limitation

- typed quantities: name: Audited chains

- typed quantities: value: 480

- typed quantities: unit: chain

- typed quantities: source field: limitation

- task source and annotation: 筛选研究论文转环境；dev反馈和封存测试，另模型检查规则违反

- reported feedback and evaluator: dev反馈/heldout不返回；另模型judge检查规则违反

- access conditions reported: 完整环境集按申请开放；非整个集合公开下载

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 独立复现胜初始才接受环境；解题继承程序/日志，heldout不返反馈；受保护访问22/480链须单列

- reported limitations: 按申请开放非公开整库；22/480链访问受保护材料或其他run记录，剔除后中位差≤0.006。环境内解题改进不直接证明改进器进化。

- controls and ablation: 独立复现基线、保存中间程序重评、另一backend30非配对环境；不从213尝试外推所有合格论文构建成功率。

### 指标、基线与预算

- reported metric protocol: 10800筛文，2117合格中实际尝试213→接受180；120环境×4模型×3session，按环境bootstrap。

- baseline comparisons and results: 180主环境+30第二backend=210/18域；120环境上Opus三session中位分0.754→0.791→0.800。

- reported budget: 环境构建中位170M token，多数输入缓存；解题每session≤60分钟，环境内候选计算预算另计。

### 数据许可与访问条件

- reported access conditions: 完整环境集按申请开放；非整个集合公开下载

所读版本：2610.09426v1

[Paper](https://arxiv.org/abs/2610.09426)

## EvoTeam: Multi-Agent Collaboration via Evolving Teams

### 任务与输入输出

- description: 团队库、团队规则与共享技能的任务条件演化

- inputs: 任务、现有团队/规则/技能库及执行交接轨迹

- outputs: 更新的团队库、团队专属交互规则与共享个体技能

- updated object: 团队库、团队专属规则、共享个体技能

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: GAIA、LoCoBench两轨、LOCA、BeyondSWE两轨；混合演化116题、冻结后838留出；avg@3是每题三次执行。

- typed quantities: name: Mixed evolution

- typed quantities: value: 116

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Frozen holdout

- typed quantities: value: 838

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Executions per task

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Summary measures

- typed quantities: value: 6

- typed quantities: unit: metric

- typed quantities: source field: results

- task source and annotation: GAIA/LoCoBench/LOCA/BeyondSWE混合任务与原生终评指标

- reported feedback and evaluator: 执行轨迹及交接证据驱动反思；最终原生指标在冻结留出测量

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 固定一次混合顺序演化，冻结后独立留出；avg@3是执行重复，不是三次独立演化

- reported limitations: 固定一次混合顺序，三次执行不等三次独立演化；源流与留出相邻任务迁移，不证明开放域长期自改。单基准LOCA低于Meta-Team。

- controls and ablation: 去规则、再去任务条件团队的嵌套消融；跨DeepSeek/GPT双向冻结产物迁移，与同骨干MAS比较。

### 指标、基线与预算

- reported metric protocol: GAIA、LoCoBench两轨、LOCA、BeyondSWE两轨；混合演化116题、冻结后838留出；avg@3是每题三次执行。

- baseline comparisons and results: 六指标均分：单基准58.85对Meta-Team58.30，混合流59.58对55.55；混合GAIA77.00对67.00。不是统一准确率。

- reported budget: 同题上限GAIA900秒/2.40美元，LOCA3200秒/12美元；图示每题费用不能直接当含全部演化费用的总成本。

### 数据许可与访问条件

所读版本：2610.39813v2

[Paper](https://arxiv.org/abs/2610.39813)

## Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems

### 任务与输入输出

- description: 模型构成与社会结构对团队自演化的交叉研究

- inputs: 弱/强模型团队、任务、个体技能与伙伴备忘

- outputs: 演化的技能/记忆、团队角色/权限及任务结果

- updated object: 技能/记忆、伙伴备忘、团队角色与权限

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: GAIA17/20/40、LoCoBench80/20/99、OfficeQA51/20/62为训练/验证/测试；三次测试报告均值±SD。

- typed quantities: name: GAIA train

- typed quantities: value: 17

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: GAIA validation

- typed quantities: value: 20

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: GAIA test

- typed quantities: value: 40

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: LoCoBench train

- typed quantities: value: 80

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: LoCoBench validation

- typed quantities: value: 20

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: LoCoBench test

- typed quantities: value: 99

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: OfficeQA train

- typed quantities: value: 51

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: OfficeQA validation

- typed quantities: value: 20

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: OfficeQA test

- typed quantities: value: 62

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Fixed-artifact test repeats

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Evolution per condition

- typed quantities: value: 1

- typed quantities: unit: search_run

- typed quantities: source field: training

- task source and annotation: GAIA答案、LoCo LCBS与OfficeQA异族judge，超时计失败

- reported feedback and evaluator: GAIA答案、LoCo静态LCBS≥3、OfficeQA异族模型judge；超时计失败

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 三域明确train/val/test；每条件一次演化，三次测试SD只估固定产物；同验证题重复门控非独立确认

- reported limitations: 最优组织随模型差距和任务而变；并发共享GPU与墙钟上限会混入服务负载效应。重复20题门控不等独立统计确认。

- controls and ablation: 三种个体演化×三团队构成×四社会结构；同机制solo和演化前自身对照；L3只在明显退化时回滚，α=0.3。

### 指标、基线与预算

- reported metric protocol: GAIA17/20/40、LoCoBench80/20/99、OfficeQA51/20/62为训练/验证/测试；三次测试报告均值±SD。

- baseline comparisons and results: GAIA混合团队SkillOpt+竞争74.2%，同强模型独练49.2%；OfficeQA混合团队最优21.5仍低于强模型初始28.5。

- reported budget: 每会话900秒、团队100消息/单人50；每agent50步。每条件仅一次演化，SD只反映固定产物重复评价。

### 数据许可与访问条件

所读版本：2610.19799v1

[Paper](https://arxiv.org/abs/2610.19799)

## FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling

### 任务与输入输出

- description: 财务工作簿构题、修题与同步策略学习

- inputs: 源财务工作簿、目标单元值及隔离求解/审题上下文

- outputs: 经修订的财务挑战、工作簿解及策略权重

- updated object: 财务挑战版本、模型策略权重

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 11非公开源工作簿形成110任务，按源×类型留出为88训练/22开发；外部297任务含训练未见模板填充97题。

- typed quantities: name: Non-public source workbooks

- typed quantities: value: 11

- typed quantities: unit: source_workbook

- typed quantities: source field: evaluation

- typed quantities: name: Constructed tasks

- typed quantities: value: 110

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Training tasks

- typed quantities: value: 88

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Development tasks

- typed quantities: value: 22

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: External tasks

- typed quantities: value: 297

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: External unseen template-filling tasks

- typed quantities: value: 97

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Public examples

- typed quantities: value: 20

- typed quantities: unit: example

- typed quantities: source field: limitation

- typed quantities: name: Synchronous updates

- typed quantities: value: 8

- typed quantities: unit: update

- typed quantities: source field: training

- typed quantities: name: Questions per update

- typed quantities: value: 32

- typed quantities: unit: question

- typed quantities: source field: training

- typed quantities: name: Trajectories per question

- typed quantities: value: 8

- typed quantities: unit: trajectory

- typed quantities: source field: training

- task source and annotation: 非公开源工作簿构造任务；固定程序按归一后的全部目标给二值奖励

- reported feedback and evaluator: 参考值只供固定程序；两位小数/日期归一后所有目标全对才奖励1

- access conditions reported: 11个源工作簿不公开；20个示例不等完整实验集

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 按源×类型拆分但开发仍同源；外部297题含未训练模板类型；只实测一次构题—学习周期

- reported limitations: 只验证一次生成—学习周期，未验证多代递归；22题仍来自相同源，不能称源外泛化。11源工作簿不公开，20示例不等完整实验集。

- controls and ablation: 同源前后与外部迁移、8题独立可解检查；加难对迁移的因果贡献缺受控消融，共享能力解释仍是假说。

### 指标、基线与预算

- reported metric protocol: 11非公开源工作簿形成110任务，按源×类型留出为88训练/22开发；外部297任务含训练未见模板填充97题。

- baseline comparisons and results: 22题avg5整题成功22.73→29.09%；外部SpreadsheetBench2 Financial为39/297→57/297。调试目标准确率50.85→49.66%，并非全指标提升。

- reported budget: 八次同步GRPO式更新，每次32题×8轨迹；构建每call3600秒、评估1800秒；累计上下文不是单次输入窗口。

### 数据许可与访问条件

- reported access conditions: 11个源工作簿不公开；20个示例不等完整实验集

所读版本：2611.28239v1

[Paper](https://arxiv.org/abs/2611.28239)

## Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier

### 任务与输入输出

- description: 沿策略能力前沿扩张搜索任务与证据

- inputs: 固定源图、当前策略及按跳数/关系稀有度/干扰诊断的候选题

- outputs: 提交后的训练任务/检索证据、RL或自示范数据与策略权重

- updated object: 训练任务池、检索证据增量、策略权重

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: Qwen3.5-9B/27B；12k初始题，十轮各加1240；固定独立评价索引；六基准平均与独立世界EM分列。

- typed quantities: name: Initial tasks

- typed quantities: value: 12000

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Expansion rounds

- typed quantities: value: 10

- typed quantities: unit: round

- typed quantities: source field: evaluation

- typed quantities: name: Added per round

- typed quantities: value: 1240

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Main summary

- typed quantities: value: 6

- typed quantities: unit: benchmark

- typed quantities: source field: evaluation

- typed quantities: name: Training GPUs

- typed quantities: value: 16

- typed quantities: unit: H20_GPU

- typed quantities: source field: training

- typed quantities: name: RL steps

- typed quantities: value: 200

- typed quantities: unit: step

- typed quantities: source field: training

- typed quantities: name: Rollout group

- typed quantities: value: 8

- typed quantities: unit: trajectory

- typed quantities: source field: training

- typed quantities: name: Extra probes

- typed quantities: value: 155600.0

- typed quantities: unit: probe

- typed quantities: source field: training

- typed quantities: name: Hint retries

- typed quantities: value: 52900.0

- typed quantities: unit: attempt

- typed quantities: source field: training

- task source and annotation: 图路径与程序检查提供训练反馈；固定独立评价索引用于最终评分

- reported feedback and evaluator: 图路径与程序检查；提示从训练输入移除且隐藏节点须先在工具观察出现；冻结索引最终评分

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 源图/渲染器固定，十轮增长有界；特权提示从训练输入移除，隐藏节点先在观察出现；固定初始改进器与外部教师分开比较

- reported limitations: 同一源图约束增长边界；固定外部27B教师69.2，与自身69.1接近，不能证明持续变强改进器是必要条件。4次探测有误路由。

- controls and ablation: 冻结改进器、同SFT数据/算力/采样预算、全图索引、限制调用与优化器迁移；去自示范仍67.1，消融非独立加性。

### 指标、基线与预算

- reported metric protocol: Qwen3.5-9B/27B；12k初始题，十轮各加1240；固定独立评价索引；六基准平均与独立世界EM分列。

- baseline comparisons and results: 9B六基准平均69.1对静态增长58.7；冻结初始改进器65.9。相同4次工具调用上限仍66.0，部分收益来自更长搜索。

- reported budget: 16 H20、200 RL步、group8；9B总GPU时1.27倍，155.6k额外探测、52.9k提示重试；延迟38→47秒。

### 数据许可与访问条件

所读版本：2611.27780v2

[Paper](https://arxiv.org/abs/2611.27780)

## RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution

### 任务与输入输出

- description: 机器人harness修复与神经策略共演化

- inputs: 失败策略续段、技能/路由代码、示范及匹配初态

- outputs: 三路修复解、共享技能/记忆及纠正学习后的策略

- updated object: 技能代码、记忆、路由与神经策略

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: LIBERO-PRO800留出episode；RoboTwin50任务×100种子；初始2500人工示范+5000自动轨迹。真实机器人4任务各10试。

- typed quantities: name: LIBERO-PRO holdout

- typed quantities: value: 800

- typed quantities: unit: episode

- typed quantities: source field: evaluation

- typed quantities: name: RoboTwin tasks

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: RoboTwin seeds per task

- typed quantities: value: 100

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Initial human demonstrations

- typed quantities: value: 2500

- typed quantities: unit: demonstration

- typed quantities: source field: evaluation

- typed quantities: name: Initial automatic trajectories

- typed quantities: value: 5000

- typed quantities: unit: trajectory

- typed quantities: source field: evaluation

- typed quantities: name: Real-robot tasks

- typed quantities: value: 4

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Real trials per task

- typed quantities: value: 10

- typed quantities: unit: trial

- typed quantities: source field: evaluation

- typed quantities: name: LIBERO policy rounds

- typed quantities: value: 8

- typed quantities: unit: round

- typed quantities: source field: results

- typed quantities: name: RoboTwin rounds

- typed quantities: value: 5

- typed quantities: unit: round

- typed quantities: source field: results

- task source and annotation: LIBERO-PRO/RoboTwin、人类初始化示范与自动轨迹；成功验证及匹配状态成对纠正

- reported feedback and evaluator: 任务成功验证，最低jerk从已成功解中选；不匹配纠正仅用于监督，不进偏好对

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 模拟留出episode及真实机器人分列；不匹配纠正仅监督不用偏好对；独立策略、混合执行与额外PPO分列

- reported limitations: coding agent GPT-6 Astra固定，原子技能/感知工具固定；无新增人工标注不等无人类示范。公开runtime与v8路径仍含占位，源码非完整可复现实验包。

- controls and ablation: 冻结策略或harness；三轮完整独立52.3/混合68.3，对固定harness33.6/49.0；CPD和路线消融；先前方法原协议异质。

### 指标、基线与预算

- reported metric protocol: LIBERO-PRO800留出episode；RoboTwin50任务×100种子；初始2500人工示范+5000自动轨迹。真实机器人4任务各10试。

- baseline comparisons and results: LIBERO-PRO八轮独立策略11.0→84.1%、混合30.4→90.5%；额外PPO后94.8/96.8须另列。RoboTwin五轮独立77.5%。

- reported budget: LIBERO每轮coding API430.63→98.92美元，属分轮开销，不含总策略训练/全部搜索。三修复路线与神经学习费用须合计。

### 数据许可与访问条件

所读版本：2611.34675v1

[Paper](https://arxiv.org/abs/2611.34675)

## MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents

### 任务与输入输出

- description: 带正负机制记录的集体代码自修改

- inputs: agent代码、源父节点、历史成败机制及得分变化

- outputs: 候选代码、有符号策略记忆与定期审计结果

- updated object: agent代码及有符号策略记忆池

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 五域各自指标；五次运行中位/95%bootstrap区间。Polyglot没有独立测试拆分；财务225标签按客户8/2/5拆分，测试仅5客户75判断。

- typed quantities: name: Domains

- typed quantities: value: 5

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Runs

- typed quantities: value: 5

- typed quantities: unit: run

- typed quantities: source field: evaluation

- typed quantities: name: Financial labels

- typed quantities: value: 225

- typed quantities: unit: label

- typed quantities: source field: evaluation

- typed quantities: name: Financial client split

- typed quantities: value: 8

- typed quantities: value: 2

- typed quantities: value: 5

- typed quantities: unit: client

- typed quantities: source field: evaluation

- typed quantities: name: Financial test clients

- typed quantities: value: 5

- typed quantities: unit: client

- typed quantities: source field: evaluation

- typed quantities: name: Financial test judgments

- typed quantities: value: 75

- typed quantities: unit: judgment

- typed quantities: source field: evaluation

- typed quantities: name: Polyglot questions

- typed quantities: value: 225

- typed quantities: unit: question

- typed quantities: source field: results

- typed quantities: name: Strategy-memory cap

- typed quantities: value: 100

- typed quantities: unit: record

- typed quantities: source field: ablation

- task source and annotation: 五域任务原生得分；财务数据按客户拆分，Polyglot缺独立测试

- reported feedback and evaluator: 得分增量提供正负信号；结构门控不预测质量；跨域最终验证协议不同

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 五运行中位/区间与跨域原生协议分列；部分DGM-H基线引用原报；父节点排除不等全祖先排除

- reported limitations: 部分DGM-H基线引用原报而非同门控重跑；门控只查允许源文件，辅助文件可同补丁进入且不计行数；字符串hash打破跨进程严格重现。

- controls and ablation: 同k=3无池、等长打乱失败、去审计；父节点排除不等全祖先排除。容量100溢出先删最负记录，长期失败保留有限。

### 指标、基线与预算

- reported metric protocol: 五域各自指标；五次运行中位/95%bootstrap区间。Polyglot没有独立测试拆分；财务225标签按客户8/2/5拆分，测试仅5客户75判断。

- baseline comparisons and results: 固定o3-mini的225题Polyglot中位0.34对0.28；允许动态换模型时0.45不可混为同骨干增益。论文评审0.79对0.71。

- reported budget: 到选中checkpoint总token：论文52M对83M，Polyglot163M对135M，IMO213M对88M；代数更少并不普遍省token。

### 数据许可与访问条件

所读版本：2610.21887v2

[Paper](https://arxiv.org/abs/2610.21887)

## Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements

### 任务与输入输出

- description: 可证明效用改进的形式自修改

- inputs: 编码硬件、初始软件、效用与环境假设的公理系统

- outputs: 目标定理证明及获证后执行的自修改程序

- updated object: 任意初始软件，含证明搜索器

### 规模与统计单位

- empirical data applicable: False

- reported evaluation protocol: 理论论文；无经验基准、成功率、种子或训练集，不能填入现代系统的性能排行榜。

- task source and annotation: 形式公理与证明，无经验任务数据、标注或训练集

- reported feedback and evaluator: 公理下的效用比较证明；不以语言模型自评或经验得分代替证明

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 理论研究，无train/val/test或经验泛化协议；可证明性与一致性假设限定结论

- reported limitations: 一致性假设、可证明性和巨大初始证明开销限制适用；真实但不可证明的有益修改仍可能无法触发。

- controls and ablation: 形式推导而非实验消融；区分严格增益目标与§4.2非退化目标；没有神经harness实验对照。

### 指标、基线与预算

- reported metric protocol: 理论论文；无经验基准、成功率、种子或训练集，不能填入现代系统的性能排行榜。

- baseline comparisons and results: 定理4.1的全局最优相对于给定效用、公理和“现在切换/继续搜索”决策；不是无条件最强系统或任何真实任务都能改进的保证。

- reported budget: 效用可包含计算、存储与寿命；O阶最优及常数改进以可证明为前提，未报告实测运行费用。

### 数据许可与访问条件

所读版本：cs/0309048v5

[Paper](https://arxiv.org/abs/cs/0309048)

## STaR: Bootstrapping Reasoning With Reasoning

### 任务与输入输出

- description: 答案过滤与失败合理化的迭代推理训练

- inputs: 问题、少量推理示例及已知最终答案；失败合理化时给正确答案提示

- outputs: 筛选推理轨迹及每轮从原始基座重新微调的模型

- updated object: 自生成推理数据与模型权重

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 加法、CommonsenseQA9741训练题、GSM8K；CQA为开发集，GSM8K为测试集；正确最终答案不等忠实推理。

- typed quantities: name: CommonsenseQA training

- typed quantities: value: 9741

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: First-round steps

- typed quantities: value: 40

- typed quantities: unit: step

- typed quantities: source field: training

- typed quantities: name: GSM rounds before rationalization

- typed quantities: value: 36

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Additional rationalization rounds

- typed quantities: value: 10

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Later per-round step cap

- typed quantities: value: 7912

- typed quantities: unit: step

- typed quantities: source field: training

- task source and annotation: 加法、CommonsenseQA和GSM8K；已知标签过滤，合理化提示训练前剥离

- reported feedback and evaluator: 已知最终答案校验；合理化阶段显式使用金标准提示，训练输入剥离提示

### 来源与标注

### 划分、泛化与泄漏控制

- summary: CQA报告开发集而GSM8K报告测试；饱和后最佳分非独立选择的终checkpoint；正确答案不保推理忠实

- reported limitations: 依赖已知标签及初始示例/模型能力；选择题机会正确会保留伪推理。报告饱和后的最佳分，不代表独立选择的最终checkpoint。

- controls and ablation: 有/无合理化、直接答案微调和few-shot；高温多采样可能恶化推理；不是完全无监督、也未让训练算法代码自改。

### 指标、基线与预算

- reported metric protocol: 加法、CommonsenseQA9741训练题、GSM8K；CQA为开发集，GSM8K为测试集；正确最终答案不等忠实推理。

- baseline comparisons and results: GPT-J6B CommonsenseQA开发集72.5%，直接答案微调60.0；GSM8K测试10.7%对5.8，无合理化10.1，收益因任务而异。

- reported budget: 单TPU-v3节点；首轮40步、逐轮增20%；GSM无合理化36轮再加10轮合理化，后期限制每轮7912步。未给统一美元总成本。

### 数据许可与访问条件

所读版本：2203.14465v2

[Paper](https://arxiv.org/abs/2203.14465)

## Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents

### 任务与输入输出

- description: 开放后代档案中的编码agent自修改

- inputs: 父agent代码、基准执行日志、固定o1诊断及档案

- outputs: 可再编辑自身的后代agent及保留中间分支的档案

- updated object: 编码agent的工具、提示和执行工作流

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: SWE Verified分阶段10+50及追加140题；搜索/报告集合重叠。Polyglot三次搜索均40.7±2.3为另行稳定性报告，非完整集30.7的置信区间。

- typed quantities: name: SWE initial stage

- typed quantities: value: 10

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE subsequent stage

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE additional tasks

- typed quantities: value: 140

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Polyglot stability searches

- typed quantities: value: 3

- typed quantities: unit: search_run

- typed quantities: source field: evaluation

- typed quantities: name: Matched round count

- typed quantities: value: 80

- typed quantities: unit: round

- typed quantities: source field: training

- task source and annotation: SWE Verified/Polyglot编码基准；基准日志/分数与编译/可编辑性判定

- reported feedback and evaluator: 编码基准日志/得分；编译与可编辑性决定入档，不要求每个后代分数胜父代

### 来源与标注

### 划分、泛化与泄漏控制

- summary: SWE搜索与报告集合重叠；Polyglot三搜索40.7±2.3与完整集30.7分母不同；非每后代必须胜父

- reported limitations: 将编码能力视为自修改能力是任务对齐假设；固定o1诊断器、档案维护/父选择没有自改。有限基准提升不等形式最优或无界持续改进。

- controls and ablation: 固定初始修改agent、无档案只沿最新可编辑后代；跨模型冻结代码迁移，但不消除预算差异及搜索集选择效应。

### 指标、基线与预算

- reported metric protocol: SWE Verified分阶段10+50及追加140题；搜索/报告集合重叠。Polyglot三次搜索均40.7±2.3为另行稳定性报告，非完整集30.7的置信区间。

- baseline comparisons and results: 80轮SWE子集20→50%，Polyglot搜索50题14→38%；完整225题14.2→30.7%。不同分母不能混报为同一性能曲线。

- reported budget: SWE单运行约两周/2.2万美元，两基线各约1万美元；同80轮并非同总成本。后代推理费用通常高于初始agent。

### 数据许可与访问条件

所读版本：2505.22954v3

[Paper](https://arxiv.org/abs/2505.22954)

## Reflexion: Language Agents with Verbal Reinforcement Learning

### 任务与输入输出

- description: 同任务重试中的文字反思与编程自测试

- inputs: 任务状态/问题、失败轨迹与环境/答案/自生成测试反馈

- outputs: 有限反思记忆及重试后的动作/答案/代码提交

- updated object: 反思文字记忆和当前任务解答

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: ALFWorld134环境、Hotpot100题及编程基准；ALFWorld/Hotpot为同题重试，编程pass@1是内部自测后一次隐藏测试提交。

- typed quantities: name: ALFWorld

- typed quantities: value: 134

- typed quantities: unit: environment

- typed quantities: source field: evaluation

- typed quantities: name: Hotpot

- typed quantities: value: 100

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Reflection-memory entries

- typed quantities: value: 1

- typed quantities: value: 3

- typed quantities: unit: record_range

- typed quantities: source field: contribution

- typed quantities: name: ALF maximum attempts

- typed quantities: value: 12

- typed quantities: unit: attempt

- typed quantities: source field: training

- typed quantities: name: Reflection-trigger steps

- typed quantities: value: 30

- typed quantities: unit: step

- typed quantities: source field: training

- typed quantities: name: Generated programming tests maximum

- typed quantities: value: 6

- typed quantities: unit: test

- typed quantities: source field: training

- task source and annotation: ALFWorld/Hotpot与编程基准；Hotpot金答案EM，编程自测与隐藏终测分开

- reported feedback and evaluator: ALFWorld启发式或LLM判定；Hotpot答案EM反馈；编程用自生成测试，隐藏测试只评最终提交

### 来源与标注

### 划分、泛化与泄漏控制

- summary: ALF/Hotpot同题重试；编程pass@1含内部多轮后一次隐藏提交；非跨题持久迁移证明

- reported limitations: 自生成测试可误拒正确解或误接错误解；无测试时Rust反思52%低于初始60%。同题改正不直接证明跨题持久迁移或改进器升级。

- controls and ablation: Rust最难50题：全系统68%，去反思60%，去测试52%；Hotpot以仅上一轨迹记忆区分反思摘要作用。

### 指标、基线与预算

- reported metric protocol: ALFWorld134环境、Hotpot100题及编程基准；ALFWorld/Hotpot为同题重试，编程pass@1是内部自测后一次隐藏测试提交。

- baseline comparisons and results: ALFWorld12轮累计130/134；HumanEval Python最终提交91.0%对80.1%，MBPP Python却77.1%低于80.1%。

- reported budget: ALFWorld最多12次尝试、30步触发反思；编程最多6个自生成测试。多轮生成/反思费用需计入，最终pass@1不等单次模型采样预算。

### 数据许可与访问条件

所读版本：2303.11366v4

[Paper](https://arxiv.org/abs/2303.11366)

## Voyager: An Open-Ended Embodied Agent with Large Language Models

### 任务与输入输出

- description: Minecraft自动课程与可复用代码技能探索

- inputs: 高层Mineflayer状态/API、课程目标及已有技能库

- outputs: 验证后的代码技能、探索物品与新世界任务行为

- updated object: 外部可执行技能库及探索历史

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: Minecraft高层Mineflayer API，三次探索运行；新世界清空物品后四个未见目标，各三次/最多50提示轮。不是像素到动作基准。

- typed quantities: name: Exploration runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: source field: evaluation

- typed quantities: name: Unseen new-world goals

- typed quantities: value: 4

- typed quantities: unit: goal

- typed quantities: source field: evaluation

- typed quantities: name: Repeats per new goal

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: New-goal prompt-round cap

- typed quantities: value: 50

- typed quantities: unit: round

- typed quantities: source field: evaluation

- typed quantities: name: Exploration prompt-round cap

- typed quantities: value: 160

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Code-generation rounds per goal maximum

- typed quantities: value: 4

- typed quantities: unit: round

- typed quantities: source field: training

- task source and annotation: Minecraft环境状态、解释器错误与独立上下文GPT-4验证；非逐任务人工真值

- reported feedback and evaluator: 环境状态、解释器错误及独立上下文GPT-4自验证；非人工逐任务真值验证器

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 三探索run；新世界清空物品后四未见目标各三次；高层API非像素动作；人类建造演示另列

- reported limitations: 课程会提出不存在物品，模型自验证可能误判；固定GPT及课程/库管理逻辑。人类视觉反馈建造演示与自主探索主协议分开。

- controls and ablation: 随机课程使发现物品降93%，去自验证降73%；去技能库、替换GPT-3.5；把技能库移给AutoGPT检验可复用性。

### 指标、基线与预算

- reported metric protocol: Minecraft高层Mineflayer API，三次探索运行；新世界清空物品后四个未见目标，各三次/最多50提示轮。不是像素到动作基准。

- baseline comparisons and results: 160轮提示发现63种物品，约AutoGPT的3.3倍；钻石工具主探索仅1/3次成功，不能把达到里程碑当每次可靠。

- reported budget: 探索上限160提示轮，每目标最多4轮代码生成；用GPT-4/GPT-3.5及向量嵌入。API费用显著，提示轮数不是总token/美元费用。

### 数据许可与访问条件

所读版本：2305.16291v2

[Paper](https://arxiv.org/abs/2305.16291)

## Meta-Harness: End-to-End Optimization of Model Harnesses

### 任务与输入输出

- description: 读取候选代码/原始轨迹的端到端harness搜索

- inputs: 候选harness代码、得分、原始执行轨迹及任务

- outputs: 通过接口校验的候选、Pareto前沿及选中harness

- updated object: 任务harness的提示、检索、记忆与编排代码

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 分类三域搜索/留出与九OOD；数学250搜索题、200未见题×3样本，五模型中四个未参与搜索；Terminal89题同时用于搜索与最终报告。

- typed quantities: name: Classification domains

- typed quantities: value: 3

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Classification OOD

- typed quantities: value: 9

- typed quantities: unit: dataset

- typed quantities: source field: evaluation

- typed quantities: name: Mathematics search

- typed quantities: value: 250

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Unseen mathematics

- typed quantities: value: 200

- typed quantities: unit: question

- typed quantities: source field: evaluation

- typed quantities: name: Samples per unseen question

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Evaluation models

- typed quantities: value: 5

- typed quantities: unit: model

- typed quantities: source field: evaluation

- typed quantities: name: Models absent from search

- typed quantities: value: 4

- typed quantities: unit: model

- typed quantities: source field: evaluation

- typed quantities: name: Terminal search/report overlap

- typed quantities: value: 89

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Classification rounds

- typed quantities: value: 20

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Classification candidates per round

- typed quantities: value: 2

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Mathematics rounds

- typed quantities: value: 40

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Mathematics candidates

- typed quantities: value: 109

- typed quantities: unit: candidate

- typed quantities: source field: training

- task source and annotation: 分类/数学/Terminal任务；强固定编码提案器直接读搜索证据

- reported feedback and evaluator: 分类/数学只给搜索集反馈，最终测试隔离；Terminal明确同89题优化和报告

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 分类/数学隔离最终测试；Terminal同89题优化/报告，76.4%仅该发现协议；公开仓库非完整三域搜索器

- reported limitations: Terminal76.4%为同基准发现结果，人工/正则审计不能替代独立留出；只验证一种强编码提案器。公开仓库仅Terminal发现产物，非三域完整搜索器。

- controls and ablation: 相同提案配置比较只分数/分数+摘要/原轨迹访问；Best-of-N等固定评价预算。数学最强平均不等在每个模型胜BM25。

### 指标、基线与预算

- reported metric protocol: 分类三域搜索/留出与九OOD；数学250搜索题、200未见题×3样本，五模型中四个未参与搜索；Terminal89题同时用于搜索与最终报告。

- baseline comparisons and results: 分类留出48.6对ACE40.9%，上下文11.4k对50.8k；九OOD平均73.1对70.2。数学五模型平均38.8对无检索34.1%。

- reported budget: 分类20轮×2候选；数学40轮109候选；程序搜索匹配评价次数，不保证总token/诊断费用相等。上下文下降不等总搜索成本下降。

### 数据许可与访问条件

所读版本：2603.28052v1

[Paper](https://arxiv.org/abs/2603.28052)

## AutoHarness: improving LLM agents by automatically synthesizing a code harness

### 任务与输入输出

- description: 游戏动作验证器与整代码策略合成

- inputs: 游戏观察、非法动作/奖励反馈及候选代码树

- outputs: 逐游戏代码动作验证器或完整代码策略

- updated object: 逐游戏动作验证函数或纯Python策略

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 排除9个自由对话游戏；合法性测试每游戏10随机种子×最多1000步；对战32游戏子集另测。有限rollout100%不等所有状态保证。

- typed quantities: name: Excluded free-dialogue games

- typed quantities: value: 9

- typed quantities: unit: game

- typed quantities: source field: evaluation

- typed quantities: name: Legality seeds per game

- typed quantities: value: 10

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: Maximum steps per legality rollout

- typed quantities: value: 1000

- typed quantities: unit: step

- typed quantities: source field: evaluation

- typed quantities: name: Head-to-head subset

- typed quantities: value: 32

- typed quantities: unit: game

- typed quantities: source field: evaluation

- typed quantities: name: Parallel training environments

- typed quantities: value: 10

- typed quantities: unit: environment

- typed quantities: source field: training

- typed quantities: name: Failure examples maximum

- typed quantities: value: 5

- typed quantities: unit: example

- typed quantities: source field: training

- typed quantities: name: Code-policy rounds maximum

- typed quantities: value: 256

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Final GPT repeats per game

- typed quantities: value: 5

- typed quantities: unit: inference_repeat

- typed quantities: source field: training

- typed quantities: name: Final code-policy repeats per game

- typed quantities: value: 20

- typed quantities: unit: inference_repeat

- typed quantities: source field: training

- task source and annotation: 排除自由对话的游戏环境；合法动作与终局奖励，观察中移除可用动作列表

- reported feedback and evaluator: 环境合法动作与终局奖励；修改后的观察移除可用动作列表，减少直接复制捷径

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 每游戏独立harness；有限rollout合法率不保证所有状态；对战子集、最终模型/代码重复数分开

- reported limitations: 各游戏独立harness，固定代码优化器；蒸馏回模型与递归闭环是未来方向。接近零的代码推理费用不含代码合成训练开销。

- controls and ablation: 动作过滤、验证和纯代码策略是不同模式；奖励平均、胜/和/负及合法性分列，不能用合法性率替代博弈表现。

### 指标、基线与预算

- reported metric protocol: 排除9个自由对话游戏；合法性测试每游戏10随机种子×最多1000步；对战32游戏子集另测。有限rollout100%不等所有状态保证。

- baseline comparisons and results: 145游戏新测试rollout中合法动作率100%；16单人游戏验证器平均奖励0.745对Pro0.707，纯代码策略0.870对GPT-5.2-High0.844。

- reported budget: 每次训练10并行环境/最多1000步，采最多5失败供refiner；纯代码策略最多256轮。最终GPT-5.2-High只5次/游戏，代码策略20次。

### 数据许可与访问条件

所读版本：2603.03329v1

[Paper](https://arxiv.org/abs/2603.03329)

## Recursive Harness Self-Improvement

### 任务与输入输出

- description: 按相邻输出偏好逐题优化文本harness规格

- inputs: 角色/通信contract/hop规格、当前及历史交付物偏好

- outputs: 修改后的工作流规格与科研任务交付物

- updated object: 任务特定的角色、通信契约与跳转提示

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 三个领域共30合成科研任务，来自职位描述；LLM评任务交付物，必要时对称截断；两/六评价配置与三评估种子，不等独立优化运行。

- typed quantities: name: Synthetic research tasks

- typed quantities: value: 30

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Domains

- typed quantities: value: 3

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Judge configurations

- typed quantities: value: 2

- typed quantities: value: 6

- typed quantities: unit: judge

- typed quantities: source field: evaluation

- typed quantities: name: Evaluation seeds

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: source field: evaluation

- typed quantities: name: New executions per local iteration

- typed quantities: value: 1

- typed quantities: unit: execution

- typed quantities: source field: training

- typed quantities: name: Comparisons per local iteration

- typed quantities: value: 1

- typed quantities: unit: comparison

- typed quantities: source field: training

- task source and annotation: 职位描述合成研究任务；异族LLM比较交付物，未独立执行核验所有实验/数字

- reported feedback and evaluator: 异族LLM比较交付物；不等执行所有实验代码或独立复核报告数字

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 逐题优化无独立跨任务终评；三评价seed与两/六judge配置不等独立优化运行；偏好仍传目标信息

- reported limitations: 逐题偏好优化无独立跨任务泛化实证；评价提示不直接给优化器，偏好仍传递目标信息。信息论目标仅解释假说，弱模型未稳定追平更强基座。

- controls and ablation: 不同reasoning预算、跨基座及工作流成分分析；嵌入投影/相似度只能做描述诊断，不直接证明内部计算机制或因果收益。

### 指标、基线与预算

- reported metric protocol: 三个领域共30合成科研任务，来自职位描述；LLM评任务交付物，必要时对称截断；两/六评价配置与三评估种子，不等独立优化运行。

- baseline comparisons and results: Sonnet-high两轮后30题中胜max20题；费用相对high为2.38对max2.56。最高60%省费来自Opus4.8两轮对ultracode的特定比较。

- reported budget: 缓存上一输出，局部每轮1新执行+1比较；此Θ(1)是调用计数假设。图示归一费用为推理资源，不是全部优化器/评价总费用。

### 数据许可与访问条件

所读版本：2607.15524v1

[Paper](https://arxiv.org/abs/2607.15524)

## HELIX: Model-Harness Co-evolution for Recursive Self-Improvement

### 任务与输入输出

- description: typed-port harness组合与兄弟干预数据导出

- inputs: 源组件、recipe、typed ports及任务执行上下文

- outputs: 组合候选、成败轨迹、兄弟对照数据与待模型更新记录

- updated object: harness源组件组合与验证轨迹/训练记录

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: LCB来源前100个符合条件AtCoder任务，仅公共测试；6500单次slots。后续三成员10次/题，SWE55题五成员各2次，协议不可混排。

- typed quantities: name: AtCoder tasks

- typed quantities: value: 100

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Single execution slots

- typed quantities: value: 6500

- typed quantities: unit: execution

- typed quantities: source field: evaluation

- typed quantities: name: Later ensemble members

- typed quantities: value: 3

- typed quantities: unit: member

- typed quantities: source field: evaluation

- typed quantities: name: Later repeats per task

- typed quantities: value: 10

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: SWE tasks

- typed quantities: value: 55

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE members

- typed quantities: value: 5

- typed quantities: unit: member

- typed quantities: source field: evaluation

- typed quantities: name: SWE repeats per member

- typed quantities: value: 2

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: SWE slots

- typed quantities: value: 550

- typed quantities: unit: execution

- typed quantities: source field: training

- typed quantities: name: Exported learning records

- typed quantities: value: 438

- typed quantities: unit: record

- typed quantities: source field: limitation

- task source and annotation: LCB来源AtCoder公共测试与SWE官方评价/patch标签；事后并集是oracle覆盖

- reported feedback and evaluator: LCB trace-strict公共测试；SWE官方评价+patch质量标签；事后成功并集是oracle上限

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 选中候选复评有选择效应；单slot、多成员重复、SWE协议分开；仅导出记录，未训练后代闭环

- reported limitations: 只完成一轮组合与438训练记录导出，未训练后代模型或实测update—rebuild闭环；公共LCB测试不等官方隐藏测试，选中成员复评有选择效应。

- controls and ablation: 同模型完整组合矩阵及选中成员重复/跨基准验证；多组件一起变化，案例不能识别单组件因果。SWE解决状态也需检查回归/测试改动/路径污染。

### 指标、基线与预算

- reported metric protocol: LCB来源前100个符合条件AtCoder任务，仅公共测试；6500单次slots。后续三成员10次/题，SWE55题五成员各2次，协议不可混排。

- baseline comparisons and results: 65候选矩阵最佳52/100对Pi50/100，是2pp/相对4%；事后并集79/100不等可部署79%。64非基线中23个全失败，仅2个超Pi。

- reported budget: 固定MiniMax-M2.7-highspeed但非确定性；SWE最多200步，550slots；组合/多次搜索成本与单harness部署成本分列，未给统一美元总成本。

### 数据许可与访问条件

所读版本：2608.13951v1

[Paper](https://arxiv.org/abs/2608.13951)

## Grounded Recursive Self-Improvement of Robot Agents

### 任务与输入输出

- description: 机器人规则/事实编辑及元提案方法的受控比较

- inputs: MuJoCo技能序列、工具观测事实、规则与提案方法文本

- outputs: 通过静态/成对门控继承的规则及候选元方法

- updated object: 可演化规则/事实和提案方法文本

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: MuJoCo训练/验证/元验证各24题同六技能序列；评价/最终各33题为11其他序列，各3重复；元层每方法3独立内run。

- typed quantities: name: Training tasks

- typed quantities: value: 24

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Validation tasks

- typed quantities: value: 24

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Meta-validation tasks

- typed quantities: value: 24

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Shared source skill sequences

- typed quantities: value: 6

- typed quantities: unit: sequence

- typed quantities: source field: evaluation

- typed quantities: name: Evaluation tasks

- typed quantities: value: 33

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Final tasks

- typed quantities: value: 33

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Other skill sequences

- typed quantities: value: 11

- typed quantities: unit: sequence

- typed quantities: source field: evaluation

- typed quantities: name: Repeats per sequence

- typed quantities: value: 3

- typed quantities: unit: inference_repeat

- typed quantities: source field: evaluation

- typed quantities: name: Inner independent runs per meta-method

- typed quantities: value: 3

- typed quantities: unit: search_run

- typed quantities: source field: evaluation

- typed quantities: name: Main requests per task

- typed quantities: value: 14

- typed quantities: unit: request

- typed quantities: source field: training

- typed quantities: name: Additional request setting

- typed quantities: value: 20

- typed quantities: unit: request

- typed quantities: source field: training

- task source and annotation: MuJoCo模拟任务；事实数字须有工具证据，最终评价隐藏

- reported feedback and evaluator: 事实数字须出自所引工具结果；最终评价隐藏；工具未观测到的手指几何风险无法仅靠事实门控排除

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 训练/验证/元验证同六技能序列，评价/最终为其他序列；元每方法三内run；旧H0复用记录与人改元门控限制独立性

- reported limitations: 仅模拟不是真实机器人；元门控由人类在两次尝试间修改，不能算自主改进。旧H0的两run复用同一评价记录，使episode汇总CI偏强。

- controls and ablation: 变预算、按任务族bootstrap、同模型提案；跨Qwen迁移21→13/99为负。Reflexion-style为作者删减变体，不是原Reflexion完整实现。

### 指标、基线与预算

- reported metric protocol: MuJoCo训练/验证/元验证各24题同六技能序列；评价/最终各33题为11其他序列，各3重复；元层每方法3独立内run。

- baseline comparisons and results: 能力层评价99episode增18—42次成功；元方法三run各自产出成功率的优势未分辨，单侧置换p=0.15/0.10。安全检验2次接触对0，L5未证实。

- reported budget: 每任务14模型请求，单请求可含多工具调用；20请求另报。请求减少不等墙钟减少，平均52秒对52/56秒；计量单位须分开。

### 数据许可与访问条件

所读版本：2611.39595v2

[Paper](https://arxiv.org/abs/2611.39595)

## Hyperagents

### 任务与输入输出

- description: 可编辑任务/元agent与组件重置迁移

- inputs: 任务agent、meta-agent代码、档案与训练/验证反馈

- outputs: 能修改任务或元代码的后代及冻结meta-agent生成的任务agent

- updated object: 任务agent代码与meta-agent自修改程序

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 各方法五次独立搜索，报告中位数/1000次bootstrap 95%区间；元迁移后冻结meta-agent再生成50个任务agent。迁移源按折扣后代增长挑选，非随机检查点。

- typed quantities: name: Independent searches per method

- typed quantities: value: 5

- typed quantities: unit: search_run

- typed quantities: source field: evaluation

- typed quantities: name: Bootstrap resamples

- typed quantities: value: 1000

- typed quantities: unit: bootstrap_resample

- typed quantities: source field: evaluation

- typed quantities: name: Transferred task-agent descendants

- typed quantities: value: 50

- typed quantities: unit: agent

- typed quantities: source field: evaluation

- typed quantities: name: Polyglot rounds

- typed quantities: value: 80

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Paper-review/robot rounds

- typed quantities: value: 100

- typed quantities: unit: round

- typed quantities: source field: training

- typed quantities: name: Self-modification tokens at 100 rounds

- typed quantities: value: 33000000.0

- typed quantities: unit: token

- typed quantities: source field: training

- typed quantities: name: Evaluation tokens per round

- typed quantities: value: 506000.0

- typed quantities: unit: token

- typed quantities: source field: training

- typed quantities: name: Combined approximate tokens

- typed quantities: value: 83600000.0

- typed quantities: unit: token

- typed quantities: source field: training

- task source and annotation: Polyglot、论文评审和机器人任务；训练/验证用于选择，测试用于报告

- reported feedback and evaluator: 训练/验证挑选后测试；元转移imp@50衡量生成后代的最大提升，不是单个任务最终成功率

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 每法五独立搜索；按折扣后代增长选迁移源，冻结meta再生成50任务agent；imp@50为后代最大提升非单agent成功率

- reported limitations: 五运行的有限域元迁移不等无界自加速。论文评审初始0含输出接口不合规；主实验不含父选择自改。迁移选择标准会影响效应。

- controls and ablation: 固定meta-agent、无档案、自定义DGM，以及转移task/meta两组件的2×2重置实验；仅task中位0.10，仅meta0.62，两者0.63，统计单位为五次运行。

### 指标、基线与预算

- reported metric protocol: 各方法五次独立搜索，报告中位数/1000次bootstrap 95%区间；元迁移后冻结meta-agent再生成50个任务agent。迁移源按折扣后代增长挑选，非随机检查点。

- baseline comparisons and results: Polyglot搜索50题14.0→34.0%，完整225题8.4→26.7%；不能混用原DGM的14.2→30.7%。转移到IMO的重置实验中，仅转meta-agent的imp@50中位数0.62，均不转0。

- reported budget: Polyglot80轮；论文评审/机器人100轮。100轮约33M自修改token不含评价；加每轮约0.506M评价后合计约83.6M，不能只报自修改成本。

### 数据许可与访问条件

所读版本：2603.19461v2

[Paper](https://arxiv.org/abs/2603.19461)

## Self-Harness: Harnesses That Improve Themselves

### 任务与输入输出

- description: 经双集合门控的冻结模型harness修改

- inputs: 当前harness、经验证失败簇、候选小改动及两集合分数

- outputs: 兼容改动合并harness及保留的拒绝分支

- updated object: 冻结模型的提示、工具与运行harness

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: Terminal从89筛64题，排除不稳网络/多模态任务；SWE100题67训练33留出；AppWorld180题90/90。论文称held-out的集合反复参与门控，非独立最终盲测。

- typed quantities: name: Terminal original

- typed quantities: value: 89

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Terminal retained

- typed quantities: value: 64

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE full

- typed quantities: value: 100

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE training

- typed quantities: value: 67

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: SWE heldout reused for gating

- typed quantities: value: 33

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: AppWorld full

- typed quantities: value: 180

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: AppWorld split

- typed quantities: value: 90

- typed quantities: value: 90

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Attempts per candidate maximum

- typed quantities: value: 2

- typed quantities: unit: attempt

- typed quantities: source field: training

- typed quantities: name: SWE per-task cap

- typed quantities: value: 3600

- typed quantities: unit: second

- typed quantities: source field: training

- typed quantities: name: SWE tool-call cap

- typed quantities: value: 120

- typed quantities: unit: call

- typed quantities: source field: training

- typed quantities: name: AppWorld rounds

- typed quantities: value: 50

- typed quantities: unit: round

- typed quantities: source field: training

- task source and annotation: Terminal/SWE/AppWorld；环境验证和held-in/held-out分数共同指导选择

- reported feedback and evaluator: 环境验证结果；训练及反复使用的留出得分共同决定接受

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 称held-out的集合反复门控，分数仍传信息；未见第三独立集或自适应多检验保证；网络/多模态任务排除

- reported limitations: 接受要求held-in和held-out均不退且至少一方提升，虽不直接给留出轨迹，得分仍向选择器传信息；未见独立第三集合或自适应多检验保证。DeepAgents为SDK，非已确认本方法完整实现。

- controls and ablation: 三模型三基准的演化轨迹及候选案例；两次尝试不等独立优化运行，未据此声称元改进器较固定改进器的独立因果优势。

### 指标、基线与预算

- reported metric protocol: Terminal从89筛64题，排除不稳网络/多模态任务；SWE100题67训练33留出；AppWorld180题90/90。论文称held-out的集合反复参与门控，非独立最终盲测。

- baseline comparisons and results: Terminal留出集MiniMax40.5→61.9%、Qwen23.8→38.1%、GLM42.9→57.1%；AppWorld Qwen22.5→52.2%，GLM44.4→85.0%。132%为相对变化，非百分点。

- reported budget: 每候选最多两次尝试；SWE每题3600秒/120工具调用，AppWorld50轮；未统一报告全部提案、拒绝候选、门控与部署的总美元成本。

### 数据许可与访问条件

所读版本：2606.09498v3

[Paper](https://arxiv.org/abs/2606.09498)

## EvoRS: On-Policy Self-Evolution of Reward Systems for Open-Ended Reinforcement Learning

### 任务与输入输出

- description: 开放写作/角色扮演的on-policy奖励图演化

- inputs: 策略响应、节点奖励轨迹与评分准则/组合DAG

- outputs: 更新奖励图、GRPO策略与最终外部judge偏好

- updated object: 策略权重及评分准则/组合DAG

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 944条合成写作指令和5000条角色扮演查询；最终三个外部judge平均。HR/CFR是作者定义的奖励投机与覆盖失败审计，不能视为所有偏差真值。

- typed quantities: name: Synthetic writing instructions

- typed quantities: value: 944

- typed quantities: unit: instruction

- typed quantities: source field: evaluation

- typed quantities: name: Role-play queries

- typed quantities: value: 5000

- typed quantities: unit: query

- typed quantities: source field: evaluation

- typed quantities: name: Final external judges

- typed quantities: value: 3

- typed quantities: unit: judge

- typed quantities: source field: evaluation

- typed quantities: name: GRPO steps

- typed quantities: value: 120

- typed quantities: unit: step

- typed quantities: source field: training

- typed quantities: name: Prompts per step

- typed quantities: value: 32

- typed quantities: unit: prompt

- typed quantities: source field: training

- typed quantities: name: Responses per prompt

- typed quantities: value: 4

- typed quantities: unit: response

- typed quantities: source field: training

- typed quantities: name: Training GPUs

- typed quantities: value: 8

- typed quantities: unit: A800_GPU

- typed quantities: source field: training

- typed quantities: name: Training wall time

- typed quantities: value: 24

- typed quantities: unit: hour

- typed quantities: source field: training

- typed quantities: name: Training GPU-hours

- typed quantities: value: 192

- typed quantities: unit: GPU_hour

- typed quantities: source field: training

- task source and annotation: 合成写作指令和角色扮演查询；固定GPT-5.4设计及Qwen奖励，外部judge仅终评

- reported feedback and evaluator: 同批响应做匹配回放；拒绝不能区分组内响应的图；外部judge用于最终报告

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 同批响应匹配回放比较奖励图；更新间图冻结；HR/CFR仅作者定义审计而非所有偏差真值

- reported limitations: 固定设计器与优化器，不等奖励修改机制也经递归训练；外部多judge不排除共享偏差。匹配RL步数不等匹配总时间，结论范围为写作/角色扮演。

- controls and ablation: 固定初始/最终奖励、仅准则与完整DAG，以及去记忆；固定最终奖励无法替代随策略更新的奖励过程，仍需区分更大设计预算。

### 指标、基线与预算

- reported metric protocol: 944条合成写作指令和5000条角色扮演查询；最终三个外部judge平均。HR/CFR是作者定义的奖励投机与覆盖失败审计，不能视为所有偏差真值。

- baseline comparisons and results: WritingBench54.894→57.001，CoSER60.909→65.676；固定最终DAG重训CoSER60.573，只有准则61.155，去历史记忆62.412。

- reported budget: Qwen3-4B策略，Qwen3.5-27B奖励，GPT-5.4设计；120步×32提示×4响应，8 A800约24小时/192 GPU小时，离线judge审计另计。写作每步含设计平均801.5秒，对RLAIF511.3秒。

### 数据许可与访问条件

所读版本：2609.12459v1

[Paper](https://arxiv.org/abs/2609.12459)

## Reliable Self-Evolution with Imperfect Proxy Rewards

### 任务与输入输出

- description: 不完美代理奖励下的区间校准候选选择

- inputs: 历史校准资料、代理预测、候选假设/设计及可行域

- outputs: 整个奖励区间可行的接受候选及更新假设/基函数

- updated object: 候选分子/蛋白/材料、演化假设与区间校准基函数

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: GB1事后实验适应度与材料事后DFT核验；生成次数含无效与重复。表2三任务真阳性合计248，正文概述255，保留表格分项，不强行合并。

- typed quantities: name: GB1 raw generations per method

- typed quantities: value: 400

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Materials raw generations per task

- typed quantities: value: 200

- typed quantities: unit: candidate

- typed quantities: source field: training

- typed quantities: name: Table2 tasks

- typed quantities: value: 3

- typed quantities: unit: task

- typed quantities: source field: evaluation

- typed quantities: name: Table2 true-positive sum

- typed quantities: value: 248

- typed quantities: unit: candidate

- typed quantities: source field: evaluation

- typed quantities: name: Text overview true positives

- typed quantities: value: 255

- typed quantities: unit: candidate

- typed quantities: source field: evaluation

- task source and annotation: GB1事后实验适应度与材料事后DFT作为外部核验；搜索用代理区间

- reported feedback and evaluator: 代理区间为搜索反馈；实验/DFT为后验真值核验，不能用代理自评分替代

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 固定独立基函数/iid校准是理论前提；实际历史复用与自适应假设不自动有全过程覆盖；原文248/255冲突保留

- reported limitations: 摘要声称全部真阳性与v2正文表格不符，正文仍有假阳性。定理依赖固定独立基函数/iid校准；实际复用历史并适应性改假设，不自动有任意自适应全过程覆盖保证。

- controls and ablation: 点估计代理→静态/条件区间→演化假设；宽带隙静态区间35TP/0FP到完整96TP/7FP，是覆盖数量与精度权衡，不能概括为永不误接。

### 指标、基线与预算

- reported metric protocol: GB1事后实验适应度与材料事后DFT核验；生成次数含无效与重复。表2三任务真阳性合计248，正文概述255，保留表格分项，不强行合并。

- baseline comparisons and results: GB1同400次原始生成，返回78项中60真阳性18假阳性，precision0.77；三材料任务各200次生成，分别96/103、136/142、16/20为真阳性/返回数。

- reported budget: GB1每法400、材料每任务200原始生成；校准、代理预测与后验DFT另有费用，等候选次数不等统一总美元/计算预算。

### 数据许可与访问条件

所读版本：2610.02975v2

[Paper](https://arxiv.org/abs/2610.02975)

## More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum

### 任务与输入输出

- description: 隐藏规则课程中的例外记忆与规则归纳评测

- inputs: 练习中的新类别成员/非成员、历史更新状态及测试项

- outputs: 对未见成员的排除及相似非成员的保留判断

- updated object: 被测方法的playbook、提示、技能或检索记忆

### 规模与统计单位

- empirical data applicable: True

- reported evaluation protocol: 10域20链，每链四层共80规则槽；每层最多三次练习。五单元测试含k个单项规则与5−k个干净单元，另报纯单元统计避免混合比例错觉。每链每条件一次运行。

- typed quantities: name: Domains

- typed quantities: value: 10

- typed quantities: unit: domain

- typed quantities: source field: evaluation

- typed quantities: name: Curriculum chains

- typed quantities: value: 20

- typed quantities: unit: chain

- typed quantities: source field: evaluation

- typed quantities: name: Layers per chain

- typed quantities: value: 4

- typed quantities: unit: layer

- typed quantities: source field: evaluation

- typed quantities: name: Rule slots

- typed quantities: value: 80

- typed quantities: unit: rule_slot

- typed quantities: source field: evaluation

- typed quantities: name: Practice maximum per layer

- typed quantities: value: 3

- typed quantities: unit: attempt

- typed quantities: source field: evaluation

- typed quantities: name: Test units

- typed quantities: value: 5

- typed quantities: unit: unit_test

- typed quantities: source field: evaluation

- typed quantities: name: Evaluated methods

- typed quantities: value: 6

- typed quantities: unit: method

- typed quantities: source field: training

- task source and annotation: 已有网页类别构造隐藏规则；练习给成员/非成员，测试用未见成员和相似非成员

- reported feedback and evaluator: 练习显示一个新成员及非成员；测试用未见成员和相似非成员检验泛化

### 来源与标注

### 划分、泛化与泄漏控制

- summary: 每链每条件一次run；五测试单元混k规则/5−k干净单元，另报纯单元；20链不是20优化seed

- reported limitations: 规则来自已有网页类别，基座需预先知道其成员；结论依赖认证模型与命名约定。将标签解释为真实类别的提示可增14.5—15.5pp，不能把任务指令不清全归咎学习器。

- controls and ablation: 冻结、原始历史、类别提示、强弱基座及单元/非成员诊断；TF-GRPO部分配置所有组同分不写经验，需报告学习器实际是否发生更新。

### 指标、基线与预算

- reported metric protocol: 10域20链，每链四层共80规则槽；每层最多三次练习。五单元测试含k个单项规则与5−k个干净单元，另报纯单元统计避免混合比例错觉。每链每条件一次运行。

- baseline comparisons and results: Luna上ACE/GEPA/动态备忘录仅增1.8—5pp，未胜原始历史泛化；较强Sol上ACE/动态备忘录78.3/78.5%，而ReasoningBank仍过度泛化，不能概括所有方法都受益。

- reported budget: 六种方法与冻结/原始历史参考；每层固定最多三次练习更新。20链均值不是20个独立优化种子，链条探针认证成本也不等部署费用。

### 数据许可与访问条件

所读版本：2610.40758v1

[Paper](https://arxiv.org/abs/2610.40758)

## EnvHarness: Awakening Static Worlds for Agent Learning

### 任务与输入输出

- description: 环境重塑支持技能学习与策略训练

- inputs: ALFWorld、SWE、OfficeQA和Spreadsheet任务及环境观察/执行反馈

- outputs: 任务动作、补丁或问答产物，以及重塑后的训练接口和技能/策略

- persistent updated object: 训练环境接口包装和由课程更新的技能/策略

### 规模与统计单位

- reported task sets splits and scale: ALF训练100；SWE训练100 Lite、测试407非Lite Verified；Office50/172；Spreadsheet训练100、测试299题897实例。外部技能学习与Qwen3-8B GRPO分别报告。

- unit and denominator notes: SWE训练100 Lite任务与407非Lite Verified测试任务分开；Spreadsheet299题/897实例分开；三运行与每构造/修订的5条rollout分开。

- generation training and execution scale: 构造读5条rollout，每修订再验证5条、最多5修订；300环境按六批50动态构造，技能累积47.67→54.79%。最终更少执行步不包含环境构造、拒绝及训练费用。

- source and annotation evidence: method: 在环境接口上重塑初始状态、观察/动作合同和跨环境组合，以当前策略失败诊断构造课程；主自动管线用Stage/Contract，Chain为另行组合实验。

- source and annotation evidence: feedback and evaluator: 底层原任务验证器，组合场景另构复合奖励；独立测试区分ID/OOD

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: ALF训练100；SWE训练100 Lite、测试407非Lite Verified；Office50/172；Spreadsheet训练100、测试299题897实例。外部技能学习与Qwen3-8B GRPO分别报告。

- feedback access: 底层原任务验证器，组合场景另构复合奖励；独立测试区分ID/OOD

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 原环境/重塑、随机/定向、组件与组合；单Chain成功49.63略低原49.88但更省步，组合54.30，性能和效率须分列。

- limitations and exposure conditions: 保留原验证器不等任务语义完全不变，Chain还组合新奖励；五次新验证不是形式有效性保证。部分设置转移下降，不能笼统声称全域持续获益。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: 三运行ALFWorld OOD61.4→70.4%、SWE49.88→52.58%、OfficeQA54.4→56.2%；ALF权重RL的ID81.4→87.9%，OOD89.6→88.8%下降。

- baseline and ablation conditions: 原环境/重塑、随机/定向、组件与组合；单Chain成功49.63略低原49.88但更省步，组合54.30，性能和效率须分列。

- training search execution budget: 构造读5条rollout，每修订再验证5条、最多5修订；300环境按六批50动态构造，技能累积47.67→54.79%。最终更少执行步不包含环境构造、拒绝及训练费用。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2608.19880v1

[Paper](https://arxiv.org/abs/2608.19880)

## Prime Agent: A Self-Improving RLM Harness

### 任务与输入输出

- description: 持久RLM harness的代码、模型训练与游戏长程执行

- inputs: ARC等任务、nanoGPT实验目标、Factorio环境及持久笔记/技能

- outputs: 任务解答、训练程序/实验产物或游戏动作，以及更新的外部执行状态

- persistent updated object: 外部版本化notes/facts/skills/specs与任务执行状态

### 规模与统计单位

- reported task sets splits and scale: ARC等横向高分含外部参考与本地重跑差异，不能当同预算harness因果提升。Factorio633个深度1子agent、149波、最多7并行，主要为浅层广度。

- unit and denominator notes: Factorio633个深度1子agent/149波/最多7并行为调用组织单位；一次七天运行不是多搜索重复；nanoGPT18运行与每配置2—3种子分开。

- generation training and execution scale: Factorio单次约23.4M输出token/七天；需计主agent、子agent、持久状态与失败调用。墙钟和token预算不等，更多实验次数不自动转化更好最终产物。

- source and annotation evidence: method: 持久Python执行、异步子agent与版本化长期笔记/技能，使冻结模型在长任务中修改后续工作方式；基础提示保持不可变。

- source and annotation evidence: feedback and evaluator: 任务环境与已有验证流程；工具越权式利用案例提示成功指标并非总与预期目标对齐

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: ARC等横向高分含外部参考与本地重跑差异，不能当同预算harness因果提升。Factorio633个深度1子agent、149波、最多7并行，主要为浅层广度。

- feedback access: 任务环境与已有验证流程；工具越权式利用案例提示成功指标并非总与预期目标对齐

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 多模型/不同harness的任务比较与重复nanoGPT实验；ARC宣传数字的跨来源基线、长程单轨迹不能替代匹配种子的独立对照。

- limitations and exposure conditions: RLM递归调用不等改进器递归升级；一Factorio运行通过RCON生成资源并把利用方式写入技能，反作弊心跳未拦截，持久改进也可持久化投机。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: nanoGPT三模型18次运行、每配置2—3种子，最终差异相对噪声小；Factorio单次七天运行达24/196技术及高级电路71%进度，非多运行可靠性结论。

- baseline and ablation conditions: 多模型/不同harness的任务比较与重复nanoGPT实验；ARC宣传数字的跨来源基线、长程单轨迹不能替代匹配种子的独立对照。

- training search execution budget: Factorio单次约23.4M输出token/七天；需计主agent、子agent、持久状态与失败调用。墙钟和token预算不等，更多实验次数不自动转化更好最终产物。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2608.23552v1

[Paper](https://arxiv.org/abs/2608.23552)

## Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation

### 任务与输入输出

- description: 递归代码改进器的元优化与跨任务迁移

- inputs: 待优化程序、下游utility接口与10bit LPN元任务

- outputs: 改进器代码及其产生的下游程序

- persistent updated object: 调用模型的代码改进器及被优化程序

### 规模与统计单位

- reported task sets splits and scale: 10bit LPN，20元训练实例、50独立测试实例；同问题五副本缓和随机性。迁移成绩来自选中的改进器，不是所有后代均值。

- unit and denominator notes: 20元训练实例、50独立测试实例、每问题五副本、五独立搜索与五新迁移任务是不同统计单位；T=4为所选改进器阶段。

- generation training and execution scale: 模型/utility调用设上限，元效用会嵌套多个下游评价；应计全层搜索和效用调用，不能只报最终解码费用。该项不据未统一换算的数字构造美元比较。

- source and annotation evidence: method: 种子代码改进器调冻结语言模型生成候选，再把改进器自身作为待改代码；元效用为它在下游程序上带来的平均效用。

- source and annotation evidence: feedback and evaluator: 下游utility聚合为元utility；独立LPN测试与跨任务迁移区分训练效用

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 10bit LPN，20元训练实例、50独立测试实例；同问题五副本缓和随机性。迁移成绩来自选中的改进器，不是所有后代均值。

- feedback access: 下游utility聚合为元utility；独立LPN测试与跨任务迁移区分训练效用

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 独立元训练/测试，五搜索轨迹及跨五新任务迁移；元效用提示不直接暴露下游任务内容，但反馈依然是由特定元训练分布定义。

- limitations and exposure conditions: 固定GPT-4与效用框架；作者将其与完整模型权重RSI区分。有限任务/迭代不证明自加速，沙箱尝试不能给形式安全保证。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: 五个独立STOP运行在1—3轮内提升，非每轮单调；选中T=4后的改进器迁移五新任务，其中3-SAT21.2→75.1%、MaxCut58.7→74.2%。

- baseline and ablation conditions: 独立元训练/测试，五搜索轨迹及跨五新任务迁移；元效用提示不直接暴露下游任务内容，但反馈依然是由特定元训练分布定义。

- training search execution budget: 模型/utility调用设上限，元效用会嵌套多个下游评价；应计全层搜索和效用调用，不能只报最终解码费用。该项不据未统一换算的数字构造美元比较。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2310.02304v3

[Paper](https://arxiv.org/abs/2310.02304)

## Absolute Zero: Reinforced Self-play Reasoning with Zero Data

### 任务与输入输出

- description: 执行器锚定的代码推理自博弈

- inputs: 程序三元组的演绎、归纳、溯因形式与模型自生成种子/任务

- outputs: 生成任务及其代码可验证答案和更新的共享策略

- persistent updated object: 共享策略权重、自产课程与任务缓冲

### 规模与统计单位

- reported task sets splits and scale: 三代码基准HumanEval+/MBPP+/LCB及六数学集，贪心解码；基础模型已有预训练。无人工RL任务/标签不等从零预训练、没有环境先验或没有模型生成种子。

- unit and denominator notes: 三代码基准与六数学基准先各组平均再等权汇总；64×六角色/任务组合是训练批口径，3B/7B/14B/8B是模型规模而非样本数。

- generation training and execution scale: 批量64×六角色/任务组合，学习率1e-6；主7B及3B/14B/Llama8B扩展。生成种子缓冲、执行校验、提案与解答训练都应计入，未将单项训练数字冒充统一总成本。

- source and annotation evidence: method: 一个策略同时提出与解决代码三元组中的演绎、归纳、溯因任务，用执行器验证任务与答案，按当前可解难度自造强化学习课程。

- source and annotation evidence: feedback and evaluator: 代码执行检查与难度奖励；最后用外部代码/数学集评价迁移

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 三代码基准HumanEval+/MBPP+/LCB及六数学集，贪心解码；基础模型已有预训练。无人工RL任务/标签不等从零预训练、没有环境先验或没有模型生成种子。

- feedback access: 代码执行检查与难度奖励；最后用外部代码/数学集评价迁移

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: Base全系统46.8，对仅solver45.4、仅演绎43.3、去归纳43.8、去参考答案43.8；显示角色/任务组合收益，不等全域能力均提升。

- limitations and exposure conditions: 执行器只覆盖代码可验证子域；奖励与优化算法固定，提出任务不等自主改写学习算法。arXiv v3作者序列重复Yang Yue，官方会议作者表为10项，分别保留来源口径。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: Qwen2.5-Coder7B总体40.2→50.4%，数学23.9→39.1%；总体为代码均值与数学均值再平均，不是九基准等权平均。Base的HumanEval+73.2→71.3%仍下降。

- baseline and ablation conditions: Base全系统46.8，对仅solver45.4、仅演绎43.3、去归纳43.8、去参考答案43.8；显示角色/任务组合收益，不等全域能力均提升。

- training search execution budget: 批量64×六角色/任务组合，学习率1e-6；主7B及3B/14B/Llama8B扩展。生成种子缓冲、执行校验、提案与解答训练都应计入，未将单项训练数字冒充统一总成本。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2505.03335v3

[Paper](https://arxiv.org/abs/2505.03335)

## R-Zero: Self-Evolving Reasoning LLM from Zero Data

### 任务与输入输出

- description: 出题器与解题器交替训练的推理自演化

- inputs: 自产推理问题与Solver的十次回答

- outputs: 多数伪标签、筛选后的课程与解题回答/更新权重

- persistent updated object: 挑战器与solver权重和自产题目课程

### 规模与统计单位

- reported task sets splits and scale: Qwen3-4/8B与Llama系OctoThinker；多数标签不是独立真值。表3消融全系统49.07与表1的49.93口径不同，正文8B概述亦与表1不同，不拼成单条曲线。

- unit and denominator notes: 每轮8000题池、十回答与3—7次多数命中筛选分开；45训练步/15步检查不是独立训练重复；不同表格终点不互换。

- generation training and execution scale: 十次回答估一致性，筛3—7次多数命中，8000题池/轮；表列45训练步并按15步检查。挑战器、采样过滤、solver训练均纳成本，不能只计solver步数。

- source and annotation evidence: method: 同一基座初始化独立Challenger/Solver，轮流GRPO；用solver十次回答的多数一致性生成伪标签，并把挑战难度保持在解答边界附近。

- source and annotation evidence: feedback and evaluator: 十回答多数伪标签、重复惩罚与难度三角奖励；外部基准显示后期退化

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Qwen3-4/8B与Llama系OctoThinker；多数标签不是独立真值。表3消融全系统49.07与表1的49.93口径不同，正文8B概述亦与表1不同，不拼成单条曲线。

- feedback access: 十回答多数伪标签、重复惩罚与难度三角奖励；外部基准显示后期退化

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 表3去挑战器训练45.01、去重复惩罚45.76、去过滤47.35，对该表全系统49.07；不得以另一表终点计算消融差。

- limitations and exposure conditions: 自产数据依赖预训练知识；多数共识可自我强化错误，模型大只能延后而非消除迭代坍缩。固定GRPO/规则不是学习算法的自重写。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: v4表1 Qwen3-4B数学42.57→49.93%，表2一般推理26.34→31.15%；不沿用摘要的+6.49/+7.54。4B多轮到第三次后明显下降，0.6B更早崩塌。

- baseline and ablation conditions: 表3去挑战器训练45.01、去重复惩罚45.76、去过滤47.35，对该表全系统49.07；不得以另一表终点计算消融差。

- training search execution budget: 十次回答估一致性，筛3—7次多数命中，8000题池/轮；表列45训练步并按15步检查。挑战器、采样过滤、solver训练均纳成本，不能只计solver步数。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2508.05004v4

[Paper](https://arxiv.org/abs/2508.05004)

## Self-Upgrading Embodied Agents

### 任务与输入输出

- description: 白盒权重编辑的文本具身任务升级

- inputs: ALFWorld任务、模型权重/隐状态与夜间训练确认反馈

- outputs: 具身动作与被保留或撤回的权重编辑

- persistent updated object: 开放的模型权重张量（排除嵌入、输出和最终归一化）

### 规模与统计单位

- reported task sets splits and scale: 3553训练任务含300确认保留；固定留出任务×48配对新种子。48种子不是48次独立发现权重编辑；四夜仅一次编辑保留，4B/9B单夜无保留。

- unit and denominator notes: 3553训练任务含300确认保留；48配对新种子是最终执行重复，不是48次独立发现；四夜只保留一次编辑。

- generation training and execution scale: 每夜至多20轮forward，可使用最多256确认任务；约60交互轮/40程序，单GPU数小时。行动每步512 token/最多50步。夜间搜索与最终行动节省分列。

- source and annotation evidence: method: 冻结外层夜间协议，让具身语言agent读取自身权重/隐状态，并通过CPU Python直接写参数；最终保留一处由隐状态方向构成的秩一变换，无反向传播。

- source and annotation evidence: feedback and evaluator: ALF训练/确认反馈供夜间搜索，独立房间任务最终配对测试

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 3553训练任务含300确认保留；固定留出任务×48配对新种子。48种子不是48次独立发现权重编辑；四夜仅一次编辑保留，4B/9B单夜无保留。

- feedback access: ALF训练/确认反馈供夜间搜索，独立房间任务最终配对测试

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 参数/方向与作用位置检查，配对种子置换及任务bootstrap，较小模型尝试；文本具身环境不等物理机器人迁移。

- limitations and exposure conditions: 被保留的是27B层16线性注意力输出矩阵的一次变换；后续尝试撤回，不能据此声称无限升级。人类在第二夜改变确认测试协议，不能算agent自主修改验证机制。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: ALFWorld留出完成率41.6→45.2%，任务bootstrap 95%区间的增益1.9—5.2pp；无动作步45.9→39.5，token约15.1k→13.9k。

- baseline and ablation conditions: 参数/方向与作用位置检查，配对种子置换及任务bootstrap，较小模型尝试；文本具身环境不等物理机器人迁移。

- training search execution budget: 每夜至多20轮forward，可使用最多256确认任务；约60交互轮/40程序，单GPU数小时。行动每步512 token/最多50步。夜间搜索与最终行动节省分列。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.31117v2

[Paper](https://arxiv.org/abs/2611.31117)

## RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents

### 任务与输入输出

- description: 版本化模型与harness的开放自改进环境

- inputs: GPQA、AIME26、SimpleQA、Terminal任务与可编辑模型/harness研究状态

- outputs: 问题回答或终端任务产物，以及下一轮目标agent版本

- persistent updated object: 模型权重、harness、持久研究状态

### 规模与统计单位

- reported task sets splits and scale: Qwen3.8-27B初始；198 GPQA、30 AIME26、SimpleQA500子集avg@3；Terminal89用pass@3，括号为三次全过比例，不能互换。每目标设置仅少数单条优化轨迹。

- unit and denominator notes: GPQA198、AIME26 30、SimpleQA500子集分别计题；avg@3、pass@3和三次全过比例不同；10×3小时为分配上限，不等实际时长或多独立轨迹。

- generation training and execution scale: 每设置10轮×3小时=30小时分配上限；实际Self24.9—28.95小时、Sol1.19—1.27、Astra3.91—6.97，等分配并非等实际投入。仅两个Self轨迹发生模型权重更新。

- source and annotation evidence: method: 环境版本化模型、harness与持久研究状态；Self把被接纳的目标agent变为下一轮Improver，Teacher由固定外部强模型修改目标。

- source and annotation evidence: feedback and evaluator: 只有benchmark-guided设置给正式分数；均可本地诊断，能力退化不是Host自动拒绝条件

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Qwen3.8-27B初始；198 GPQA、30 AIME26、SimpleQA500子集avg@3；Terminal89用pass@3，括号为三次全过比例，不能互换。每目标设置仅少数单条优化轨迹。

- feedback access: 只有benchmark-guided设置给正式分数；均可本地诊断，能力退化不是Host自动拒绝条件

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: Self/两Teacher及开放/能力目标/显式benchmark反馈三设置；反馈权限不同应逐设置比较，不能跨设置汇总为统一自主增益。

- limitations and exposure conditions: Host接受只要求版本有效且可执行，不保证能力提高；退化也可传到下一轮。三次评价不是三次独立优化运行；48训练例审计含3轻微问题/2缺陷，不是完全正确数据。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: 开放Self的GPQA65.2→73.2%，SimpleQA82→77.2%下降；知识导向Self经48例两epoch SFT使SimpleQA82→88%，同时GPQA65.2→53%。

- baseline and ablation conditions: Self/两Teacher及开放/能力目标/显式benchmark反馈三设置；反馈权限不同应逐设置比较，不能跨设置汇总为统一自主增益。

- training search execution budget: 每设置10轮×3小时=30小时分配上限；实际Self24.9—28.95小时、Sol1.19—1.27、Astra3.91—6.97，等分配并非等实际投入。仅两个Self轨迹发生模型权重更新。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.01736v1

[Paper](https://arxiv.org/abs/2611.01736)

## Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses

### 任务与输入输出

- description: 任务harness与元演化策略的分层优化

- inputs: BALROG游戏环境反馈、Baba子任务和初始harness

- outputs: 游戏动作及改进后的任务harness/evolver策略

- persistent updated object: 任务harness代码、evolver策略及最终选择规则

### 规模与统计单位

- reported task sets splits and scale: BALROG五环境Setup A为同任务重采样种子；Baba各子域20%留出，Advanced三题排除。测试表SD跨任务，不是多次独立演化方差，初始基线另三运行。

- unit and denominator notes: Setup A为同任务新种子，Baba每子域20%留出并排除Advanced三题；跨任务SD、初始三运行与演化搜索重复不能混计。

- generation training and execution scale: 五外轮，每轮至多80 ReAct步；执行thinking-off、改进/元改进thinking-on。LCB用均值减0.5标准差/√n，搜索常n=1，不是可靠统计置信保证。

- source and annotation evidence: method: 任务harness、evolver策略和meta-evolver分层；同一冻结模型分上下文修改任务代码及改进策略，meta-evolver执行模板作为固定外锚。

- source and annotation evidence: feedback and evaluator: 环境奖励与LCB式候选选择；同任务新种子与未见子任务两种泛化口径分开

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: BALROG五环境Setup A为同任务重采样种子；Baba各子域20%留出，Advanced三题排除。测试表SD跨任务，不是多次独立演化方差，初始基线另三运行。

- feedback access: 环境奖励与LCB式候选选择；同任务新种子与未见子任务两种泛化口径分开

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 元层开/关、各环境与Baba未见子任务；相同骨干与思考配置控制任务执行能力，但不将跨任务SD当优化运行误差条。

- limitations and exposure conditions: Crafter最好第四轮而第五轮回退，部署选最好不等单调提升。公共榜单跨基座仅为背景；模型与meta外锚固定，元层优势和搜索方差仍有限。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: Baba留出BreakStop元层开启0.98略低关闭1.00，GoTo1.00对0.9636，Make0.3625对0.3375；NLE少有增益，不能笼统称每任务元改进均有效。

- baseline and ablation conditions: 元层开/关、各环境与Baba未见子任务；相同骨干与思考配置控制任务执行能力，但不将跨任务SD当优化运行误差条。

- training search execution budget: 五外轮，每轮至多80 ReAct步；执行thinking-off、改进/元改进thinking-on。LCB用均值减0.5标准差/√n，搜索常n=1，不是可靠统计置信保证。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2608.08466v1

[Paper](https://arxiv.org/abs/2608.08466)

## HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses

### 任务与输入输出

- description: 执行决策图的效率与受保护验收对照

- inputs: MiniWoB或工业任务观察、执行图及任务反馈

- outputs: 动作/回调调度与持久执行图及任务完成结果

- persistent updated object: 执行决策图、动作/参数与回调调度

### 规模与统计单位

- reported task sets splits and scale: 附录A八轮32题训练序列明确不是自主优化器；人类据训练反馈修改提示/定位。附录H为32训练/32验证/96测试场景，三次执行；最终差异区间含0。

- unit and denominator notes: 附录A八轮×32训练题是人工序列；附录H32训练/32验证/96测试场景及三次执行分开；bootstrap区间以任务为单位。

- generation training and execution scale: 整episode输入/输出及缓存token包含作者图生成、选择、失败、回退；离线研究/优化/验证成本另账。执行省token不能单独证明搜索后净省成本。

- source and annotation evidence: method: 用可执行决策图、收据条件守卫和回调替换减少重复模型调用；RSI专节与附录提供人工演化序列及自主候选全拒绝的对照，作为评价/成本研究收录。

- source and annotation evidence: feedback and evaluator: 任务成功与全episode成本；训练/验证/测试分离，受保护验证可拒绝全部候选

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 附录A八轮32题训练序列明确不是自主优化器；人类据训练反馈修改提示/定位。附录H为32训练/32验证/96测试场景，三次执行；最终差异区间含0。

- feedback access: 任务成功与全episode成本；训练/验证/测试分离，受保护验证可拒绝全部候选

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 相同冻结图有/无跨工具持久化，任务bootstrap；工业受保护验证拒绝候选后对相同种子重新执行，展示随机执行差异。

- limitations and exposure conditions: 守卫通过只说明执行前提/来源匹配，不保证语义正确。人工八轮的34.38→90.63%不能作为自主RSI成功；两自主优化候选被拒，不应只呈现最终正点估计。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: MiniWoB第八轮同29/32成功，持久图1.51k→1.06k执行token，省29.83%（任务bootstrap区间18.84—39%）。工业harness自主提案均未通过验证，最终保留种子。

- baseline and ablation conditions: 相同冻结图有/无跨工具持久化，任务bootstrap；工业受保护验证拒绝候选后对相同种子重新执行，展示随机执行差异。

- training search execution budget: 整episode输入/输出及缓存token包含作者图生成、选择、失败、回退；离线研究/优化/验证成本另账。执行省token不能单独证明搜索后净省成本。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2610.32813v3

[Paper](https://arxiv.org/abs/2610.32813)

## HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs

### 任务与输入输出

- description: 性能费用Pareto约束的harness搜索

- inputs: Terminal、SWE Pro、ProgramBench任务描述与初始轨迹

- outputs: 终端/代码任务产物、生成测试及Lite/Medium/Heavy harness候选

- persistent updated object: 提示、工具与运行策略harness及Pareto候选集

### 规模与统计单位

- reported task sets splits and scale: DPP取10训练任务，其他划验证/最终测试；Terminal测试59、SWE Pro100、ProgramBench100。Terminal/SWE三执行运行、Program两次，不默认等独立元优化运行。

- unit and denominator notes: DPP选10训练任务；测试59 Terminal/100 SWE Pro/100 ProgramBench分别计；三次或两次执行不默认是独立元搜索；ProgramBench测试通过比例不是整程序成功率。

- generation training and execution scale: 每epoch每训练题三rollout，Terminal/SWE三epoch、Program四；至少生成测试、候选、验证和部署四类费用。报告模型价加权执行费用及不含评分延迟，不是全部搜索总账。

- source and annotation evidence: method: 从任务描述和初始轨迹自造测试、诊断失败与费用，递归改harness并保留Lite/Medium/Heavy Pareto候选；搜索不取官方答案，但生成测试仍是代理。

- source and annotation evidence: feedback and evaluator: 搜索只看任务描述/初始轨迹的生成测试，最终官方测试；代理不退不保证官方分数不退

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: DPP取10训练任务，其他划验证/最终测试；Terminal测试59、SWE Pro100、ProgramBench100。Terminal/SWE三执行运行、Program两次，不默认等独立元优化运行。

- feedback access: 搜索只看任务描述/初始轨迹的生成测试，最终官方测试；代理不退不保证官方分数不退

- additional evaluator access unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- comparison controls: 表3删planner使SWE Medium79→73%，执行费1.26→1.42美元；删测试生成器为69%/1.37美元。RHO动态路由或预算hook省费但SWE性能下降，单个省费技巧不复制完整收益。

- limitations and exposure conditions: 相比RHO的执行Pareto优势不等对Vanilla在所有基准均更便宜。相同epoch不等相同调用成本；迭代图展示测试曲线，不能仅据此断言用于选择，亦不能假定完全未曾监测。

- acceptance rule unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 指标、基线与预算

- metrics and reported results: Terminal GPT Heavy80.8±1.0%对Vanilla69.5，执行美元0.72对0.89；SWE Heavy80.7%但1.97美元高于Vanilla1.88；ProgramBench69.6为测试通过比例，非整程序成功率。

- baseline and ablation conditions: 表3删planner使SWE Medium79→73%，执行费1.26→1.42美元；删测试生成器为69%/1.37美元。RHO动态路由或预算hook省费但SWE性能下降，单个省费技巧不复制完整收益。

- training search execution budget: 每epoch每训练题三rollout，Terminal/SWE三epoch、Program四；至少生成测试、候选、验证和部署四类费用。报告模型价加权执行费用及不含评分延迟，不是全部搜索总账。

- total cost scope unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2610.26770v2

[Paper](https://arxiv.org/abs/2610.26770)

## Trustworthy Recursive Self-Improvement with Statistical Guarantees

### 任务与输入输出

- description: 跨轮在线多重检验的候选接受

- inputs: HotpotQA、DROP、APPS任务及候选harness反馈

- outputs: 任务回答/代码及通过统计阈值的更新决策

- persistent updated object: 固定算子菜单内harness组件与候选接受决策

### 规模与统计单位

- reported task sets splits and scale: HotpotQA/DROP/APPS×两模型，五种子，30外轮；20初始题、200验证池每轮最多40、300终评题。经验FER0包含平局，理论FERε只管超容忍损失，分母均为已接受更新。

- unit and denominator notes: 每设置五种子/30外轮；20初始题、200验证池/每轮40、300终评题分开；FER分母为接受更新，FER0与FERε的损失定义不同。

- generation training and execution scale: 每轮三提案先用20旧题筛选；验证即使提前过阈仍收集40题供后续公平反馈。单次solver调用，分配器最多4096输出token；早停不等本实验节省全部验证开销。

- source and annotation evidence: method: 把候选接受写成跨轮在线多重检验，以序贯e值和验证样本重用修正控制错误接受比例；固定LLM在当前轮验证前分配检验预算，算法与提案器不自改。

- source and annotation evidence: feedback and evaluator: 验证反馈用于下一轮；300终评只报告。统计保证依赖条件偏差假设，经验FER0是另一个更严诊断

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: HotpotQA/DROP/APPS×两模型，五种子，30外轮；20初始题、200验证池每轮最多40、300终评题。经验FER0包含平局，理论FERε只管超容忍损失，分母均为已接受更新。

- feedback access: 验证反馈用于下一轮；300终评只报告。统计保证依赖条件偏差假设，经验FER0是另一个更严诊断

- additional evaluator access: 重复200验证池反馈；300终评只报告

- comparison controls: Greedy/PACE/两FWER门控、q/ε/β与去LLM分配；过保守方法几乎全拒。独立100题过拟合压力实验中固定20验证题得分上升而测试后退，不能拿验证曲线证进步。

- limitations and exposure conditions: 默认ε=0.10容忍10个百分点内损失，q=0.30；定理不是每步无回退。重用条件偏差须由β上界覆盖，β=0.01未给数据校准保证；功效极限还要求固定T、n/N→0。初始harness人为埋入弱点。

- acceptance rule: e值越该项阈值且结构有效；不拒所有小损失

### 指标、基线与预算

- metrics and reported results: 六个模型/任务设置，接受的非改进更新比例由Greedy平均45.59%降至2.78%；最高回撤0.27pp，对Greedy8.48pp。Hotpot/DeepSeek去LLM分配终分44.91→43.78%。

- baseline and ablation conditions: Greedy/PACE/两FWER门控、q/ε/β与去LLM分配；过保守方法几乎全拒。独立100题过拟合压力实验中固定20验证题得分上升而测试后退，不能拿验证曲线证进步。

- training search execution budget: 每轮三提案先用20旧题筛选；验证即使提前过阈仍收集40题供后续公平反馈。单次solver调用，分配器最多4096输出token；早停不等本实验节省全部验证开销。

- total cost scope: 三提案筛选、全部40验证反馈和部署均应计；实验早停不免完整40题采集

- independent runs separately reported: 五种子/设置

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.10787v1

[Paper](https://arxiv.org/abs/2611.10787)

## SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents

### 任务与输入输出

- description: 自改进游戏agent的多层泛化评价

- inputs: 六游戏的held-in实例、同难度新实例与跨游戏任务

- outputs: 游戏执行结果与保留的提示/记忆/harness修改

- persistent updated object: 被测方法的记忆、提示、任务harness及可选元层

### 规模与统计单位

- reported task sets splits and scale: 六游戏、探索/规划/推理三类；ACE/AHE/HyperAgents，GPT-5.6 Sol/Opus5.5和运行harness设置分开。HCI为相对可提升空间指标，可超过100%，不是成功率。

- unit and denominator notes: 18方法/任务对不是18搜索种子；915条保留意见与100条人工复核是不同单位；G0回放和G1新实例分开，HCI可超100%。

- generation training and execution scale: 每个非回放执行后才触发修改，候选在该held-in实例上验证，回放不触发修改；逐配置轨迹预算不等统一总美元。未据18方法/任务对假定18独立随机搜索种子。

- source and annotation evidence: method: 程序生成游戏实例，把同题回放、同难度未见实例、更难实例、同类新游戏、跨能力游戏分为G0—G4，并分析修改究竟落在任务还是改进过程。

- source and annotation evidence: feedback and evaluator: 修改只取held-in反馈，held-out池不供选择；G0重放和G1新实例不能混称泛化

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 六游戏、探索/规划/推理三类；ACE/AHE/HyperAgents，GPT-5.6 Sol/Opus5.5和运行harness设置分开。HCI为相对可提升空间指标，可超过100%，不是成功率。

- feedback access: 修改只取held-in反馈，held-out池不供选择；G0重放和G1新实例不能混称泛化

- additional evaluator access: held-in给轨迹/分数；held-out不供修改

- comparison controls: 跨难度/游戏方向、骨干与初始harness、混合任务调度及执行层修订；同题提高、跨游戏提高和元机制修改分别评价。类别内转移也可能相反方向一正一负。

- limitations and exposure conditions: 独立描述哈希包含seed，保证描述去重但不保证底层游戏状态不同。100条标注人工复核见过机器标签，88%/99%一致为复核后结果，非盲评；96%功能重叠非完整标签准确率。

- acceptance rule: 方法自身接受规则，同held-in实例对候选测评

### 指标、基线与预算

- metrics and reported results: 18方法/任务对中8对回放退化、16对同难度留出为正；G4八方向五正。915条最终保留意见中87.9%改提示/记忆、12.1%改执行harness，无一修改改进器。

- baseline and ablation conditions: 跨难度/游戏方向、骨干与初始harness、混合任务调度及执行层修订；同题提高、跨游戏提高和元机制修改分别评价。类别内转移也可能相反方向一正一负。

- training search execution budget: 每个非回放执行后才触发修改，候选在该held-in实例上验证，回放不触发修改；逐配置轨迹预算不等统一总美元。未据18方法/任务对假定18独立随机搜索种子。

- total cost scope: 任务执行、候选回测和修改开销分别记录，未统一总美元

- independent runs separately reported: 未将方法/任务对当独立搜索种子

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.02797v1

[Paper](https://arxiv.org/abs/2611.02797)

## Evaluation-Free Recursive Self-Improvement for Coding Agents

### 任务与输入输出

- description: 无下游任务反馈的编码agent代码演化

- inputs: 父agent代码、自改假设与编译/接口/smoke反馈

- outputs: 整合后的可执行后代代码及事后编码任务结果

- persistent updated object: 可执行任务与自修改agent的代码harness

### 规模与统计单位

- reported task sets splits and scale: 60题Pro，另两基准子集冻结转移；后代与探索者曲线为事后评价，不供演化。一次轨迹五接受中两次任务回退，合法性门控不保证能力增加。

- unit and denominator notes: 60 Pro题与两其他基准子集分开；10代×7探索/最多7并行是搜索预算；DeepSeek三完整搜索与Qwen基线各一次不能等精度混报。

- generation training and execution scale: 10代、每代7探索、最多7并行，DeepSeek约4.90小时/8美元；DGM43.15小时、HGM15.66小时但并发与停止预算不同。事后额外评测成本不计这笔演化账，零候选任务评估不等零总成本。

- source and annotation evidence: method: 同父代独立实现多种改动，再读实现协调互补/冲突机制，重实现为单一后代；演化中不读取下游任务结果，编译/导入/接口和smoke检查只验有效性。

- source and annotation evidence: feedback and evaluator: 演化只用代码及操作有效性；所有性能曲线事后测，结构有效不等任务正确

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 60题Pro，另两基准子集冻结转移；后代与探索者曲线为事后评价，不供演化。一次轨迹五接受中两次任务回退，合法性门控不保证能力增加。

- feedback access: 演化只用代码及操作有效性；所有性能曲线事后测，结构有效不等任务正确

- additional evaluator access: 演化不看下游任务结果；结构/操作检查可见

- comparison controls: 整合对单子选择、联合直接实现、去假设/去有效性检查；完整三域平均76.1%，去检查52.0%。K9 Pro更高88.9但平均75.6低于K7的76.1，并非越宽越好。

- limitations and exposure conditions: 主比较为方法特定预算而非匹配计算；固定模型实现知识及保护检查仍是先验。选优型消融大多单次，K=1同时删宽度与整合，不能独立归因整合机制。

- acceptance rule: 编译/接口/smoke有效后保留，不要求性能胜父代

### 指标、基线与预算

- metrics and reported results: DeepSeek三完整搜索均值：Pro60.0→85.6%，Verified64→73.3%、Polyglot64→69.3%；Qwen基线各仅一次搜索，不能与ELITE三运行等精度比较。

- baseline and ablation conditions: 整合对单子选择、联合直接实现、去假设/去有效性检查；完整三域平均76.1%，去检查52.0%。K9 Pro更高88.9但平均75.6低于K7的76.1，并非越宽越好。

- training search execution budget: 10代、每代7探索、最多7并行，DeepSeek约4.90小时/8美元；DGM43.15小时、HGM15.66小时但并发与停止预算不同。事后额外评测成本不计这笔演化账，零候选任务评估不等零总成本。

- total cost scope: 演化账包含编写/检查/整合；事后性能分析/终评另计

- independent runs separately reported: DeepSeek三完整搜索/方法；Qwen ELITE三、基线各一

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.21056v1

[Paper](https://arxiv.org/abs/2611.21056)

## Learning to Optimize through Solver-Grounded Self-Play

### 任务与输入输出

- description: 规范求解器锚定的优化建模自博弈

- inputs: 自然语言优化问题、可解析形式模型和生成求解代码

- outputs: 形式模型/程序输出的目标值与共享策略更新

- persistent updated object: 共享proposer/solver权重、合成题缓冲与结构目标

### 规模与统计单位

- reported task sets splits and scale: 清洗六测试集共1492题，最大EasyLP545、IndOR仅42；Pass@1为程序输出目标值在5%相对容差内，不保证所有约束/自然语言语义等价。训练目标值容差1%，不同于终评5%。

- unit and denominator notes: 六测试集1492题，EasyLP545/IndOR42；宏/微平均分开；训练目标值容差1%与终评5%不同；15轮与每提示8响应不是训练seed。

- generation training and execution scale: 15轮，每轮64提案提示/64solver样本、每提示8响应，缓冲512；4 H100约73小时/292分配GPU小时，含生成及预评分；分项71.4小时与总账差约1.6另列。

- source and annotation evidence: method: 共享策略交替提出和求解优化建模题，外部优化器给可行/有界/最优值和代码反馈，按当前solver难度边界调整结构奖励及课程缓冲。

- source and annotation evidence: feedback and evaluator: 形式模型规范求解和生成代码执行两路目标值核对；独立外部测试按目标恢复评分

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 清洗六测试集共1492题，最大EasyLP545、IndOR仅42；Pass@1为程序输出目标值在5%相对容差内，不保证所有约束/自然语言语义等价。训练目标值容差1%，不同于终评5%。

- feedback access: 形式模型规范求解和生成代码执行两路目标值核对；独立外部测试按目标恢复评分

- additional evaluator access: 训练自造题形式求解；1492外部测试只终评

- comparison controls: 去solver训练宏69.1、去proposer75.1、去缓冲72.9、二值solver奖励68.0，对完整81.6；跨求解器训练与零样本求解器转移分别测。

- limitations and exposure conditions: 规范求解器给形式模型的最优值，不能单独认证自然语言叙述与模型一致；零数据不等无预训练、无人工结构奖励。基线部分取原文、计算账范围不同，不是全同预算优胜。

- acceptance rule: 规范模型可解析/可行/有界/最优；代码与目标值核对

### 指标、基线与预算

- metrics and reported results: Qwen3-8B六基准宏平均59.9→81.6%，微平均71.5→90.3%；外加30%人工来源训练题的D版91.3微平均另列，不能写成零数据版结果。

- baseline and ablation conditions: 去solver训练宏69.1、去proposer75.1、去缓冲72.9、二值solver奖励68.0，对完整81.6；跨求解器训练与零样本求解器转移分别测。

- training search execution budget: 15轮，每轮64提案提示/64solver样本、每提示8响应，缓冲512；4 H100约73小时/292分配GPU小时，含生成及预评分；分项71.4小时与总账差约1.6另列。

- total cost scope: 73h含提案训练、生成预评分和solver训练；推理N16另账

- independent runs separately reported: 未见多独立训练运行方差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2609.34205v1

[Paper](https://arxiv.org/abs/2609.34205)

## RingMoClaw: An Experience-Inspired Multi-Agent Framework for Self-Evolving Research in Remote Sensing

### 任务与输入输出

- description: 遥感研究多智能体的模型与配置搜索

- inputs: FAIR1M、NWPU-RESISC45、iSAID、LEVIR-CD数据及验证反馈/经验

- outputs: 视觉模型结构/训练配置、预测结果与跨任务研究经验

- persistent updated object: 下游视觉模型结构/训练配置和跨任务研究经验

### 规模与统计单位

- reported task sets splits and scale: FAIR1M/NWPU-RESISC45/iSAID/LEVIR-CD四任务，分类6300/12600/12600、变化检测445/64/128；检测主轨迹选最好一次，不给其当三次均值/置信区间。

- unit and denominator notes: 分类6300/12600/12600、变化445/64/128为各自划分；检测三独立搜索取最好轨迹；28候选/7轮和GPU/墙钟分别计。

- generation training and execution scale: 双RTX4090；检测28候选/7轮、12.14 GPU小时/10.61墙钟小时，输入0.72M、输出0.38M。AutoResearch20候选/20轮、26.90 GPU小时；CSTCloud调用未收费不等无模型计算成本。

- source and annotation evidence: method: 科研执行链与异族Critic分工，用外部文献和内部试验双流经验指导模型结构/数据/训练策略搜索；系统提示、审查角色与外层管线固定。

- source and annotation evidence: feedback and evaluator: GLM-5 Turbo执行、MiniMax2.7审查，数据集验证指标接受方向；最好轨迹不等独立隐藏测试泛化

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: FAIR1M/NWPU-RESISC45/iSAID/LEVIR-CD四任务，分类6300/12600/12600、变化检测445/64/128；检测主轨迹选最好一次，不给其当三次均值/置信区间。

- feedback access: GLM-5 Turbo执行、MiniMax2.7审查，数据集验证指标接受方向；最好轨迹不等独立隐藏测试泛化

- additional evaluator access: 验证指标与失败经验供后续搜索

- comparison controls: 去Critic最终47.43需11轮；去外流48.44、去内流47.62、都去47.53，对49.14；轮数、失败次数、候选数与GPU账分开。

- limitations and exposure conditions: 异族模型不自动等独立真值；仍由验证分数与经验控制固定搜索。五分钟和全训练排名相关ρ0.64仅10策略，不能视为全局不误筛保证；未证实改进器自身被改写。

- acceptance rule: 五分钟代理筛选、完整训练按验证提升保留

### 指标、基线与预算

- metrics and reported results: FAIR1M检测47.30→49.14 mAP50，三次搜索中最高最终分轨迹；七轮并非所有运行固定终点。五分钟代理筛10候选，坏候选precision1.00/recall0.83，仍漏一坏候选。

- baseline and ablation conditions: 去Critic最终47.43需11轮；去外流48.44、去内流47.62、都去47.53，对49.14；轮数、失败次数、候选数与GPU账分开。

- training search execution budget: 双RTX4090；检测28候选/7轮、12.14 GPU小时/10.61墙钟小时，输入0.72M、输出0.38M。AutoResearch20候选/20轮、26.90 GPU小时；CSTCloud调用未收费不等无模型计算成本。

- total cost scope: 候选数/GPU时/墙钟/输入输出分别报告；免费API不等无计算

- independent runs separately reported: 检测三独立搜索，主表选最好

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2609.00814v3

[Paper](https://arxiv.org/abs/2609.00814)

## Verifier-Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks

### 任务与输入输出

- description: 开放任务的验证器与程序记忆共演化

- inputs: 开放任务输入、候选回应、属性破坏对比和容量受限记忆

- outputs: 一次修订后的回应、可解释验证程序及写入的程序经验

- persistent updated object: 可解释验证准则/聚合程序和容量受限程序记忆

### 规模与统计单位

- reported task sets splits and scale: 在线prequential：先交付当前回应再写经验，不是冻结记忆新任务终评。固定Qwen3.6-35BA3B作验证/合成/诊断，最终Qwen397B双顺序judge；对比发现还用更大冻结模型。

- unit and denominator notes: 六开放任务偏好与三可验证任务正确性分开；容量12/取2是记忆条目；128/256为检查点；59.00%含半tie偏好不是准确率。

- generation training and execution scale: 每题至多一次修订，记忆容量12/取2，128/256后检查点；8B每题标价0.0142美元，较简单基线0.0050—0.0063更贵2.2—2.8倍，终评费排除。

- source and annotation evidence: method: 验证程序的准则/组合与持久procedural memory一起演化，用单属性破坏对比检验最弱家族区分能力，再指导当前回应一次修订及后续经验写入。

- source and annotation evidence: feedback and evaluator: 开发/校准/部署分离，来源内选优/留出分开；终评不给循环，比较模型帮助发现准则

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 在线prequential：先交付当前回应再写经验，不是冻结记忆新任务终评。固定Qwen3.6-35BA3B作验证/合成/诊断，最终Qwen397B双顺序judge；对比发现还用更大冻结模型。

- feedback access: 开发/校准/部署分离，来源内选优/留出分开；终评不给循环，比较模型帮助发现准则

- additional evaluator access: 不见benchmark答案/终judge；校准对比供选验证器

- comparison controls: Arena 58.30%，仅记忆更新50.80、固定验证器56.60、随机初选/不写记忆56.70；大部分收益来自当题修订，持久更新收益不能由总偏好独立估计。

- limitations and exposure conditions: 固定解释器/诊断程序与模型；参考对比的“变差”仅指被人为破坏属性，不是整篇全质量真值。主文固定对比家族，附D.5每检查点换新来源；不误写为永远重用同一对。基线是反馈机制适配，不是原训练管线复现。

- acceptance rule: 回应奖励差>0.01；验证器需最弱家族/留出对比获胜且限制家族回退

### 指标、基线与预算

- metrics and reported results: 六开放任务对匹配直接生成的含半tie偏好59.00%（8B）/57.19%（27B），非正确率59%。三可验证任务均36.06→38.48%，代码21.62保持而非提高。

- baseline and ablation conditions: Arena 58.30%，仅记忆更新50.80、固定验证器56.60、随机初选/不写记忆56.70；大部分收益来自当题修订，持久更新收益不能由总偏好独立估计。

- training search execution budget: 每题至多一次修订，记忆容量12/取2，128/256后检查点；8B每题标价0.0142美元，较简单基线0.0050—0.0063更贵2.2—2.8倍，终评费排除。

- total cost scope: 标价每服务题费用排除终评；包含验证模型开销但不称统一研究总账

- independent runs separately reported: 未将题数当独立演化run

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2610.17609v1

[Paper](https://arxiv.org/abs/2610.17609)

## Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents

### 任务与输入输出

- description: 可检查grader与文字技能的双重演化

- inputs: MBPP、Spider和报告任务及dev锚/锁定参考

- outputs: 代码、SQL或报告，以及缺陷探测逻辑和技能库

- persistent updated object: 缺陷探测器池、验证逻辑表达式和文字技能库

### 规模与统计单位

- reported task sets splits and scale: MBPP60/10/40、Spider59/10/40、报告73/10/48，三种子同一批锁定题；先筛掉基座五次全过题。验证器不见锁定锚，技能循环却用该集合回滚，非从未触碰的第三终评。

- unit and denominator notes: 三域60/10/40、59/10/40、73/10/48保留顺序；三种子共用锁定题；100技能轮和额外验证器轮/外审分开；一致性不是任务正确率。

- generation training and execution scale: 技能100轮，验证器15/8/5/2分阶段；各模型角色Claude Opus4.7，外部4.8最终审计。匹配技能轮次不含验证器合成/审计额外投入，未给统一总费用。

- source and annotation evidence: method: 把验证器写成可检查的缺陷探测器逻辑表达式，以十项参考锚和未标注共识选组合，再交替驱动技能演化；直接测试下游分数能否认证验证器。

- source and annotation evidence: feedback and evaluator: 十项dev软/硬锚约束验证器，锁定参考评价其一致性；技能回滚使用锁定任务；外审独立于训练但提示修订为事后

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: MBPP60/10/40、Spider59/10/40、报告73/10/48，三种子同一批锁定题；先筛掉基座五次全过题。验证器不见锁定锚，技能循环却用该集合回滚，非从未触碰的第三终评。

- feedback access: 十项dev软/硬锚约束验证器，锁定参考评价其一致性；技能回滚使用锁定任务；外审独立于训练但提示修订为事后

- additional evaluator access: 验证器不见锁定锚；技能回滚访问锁定任务

- comparison controls: 锚守卫/库生命周期分开移除；全通过验证器仍有任务收益，证明任务分数不能认证验证器。报告标签无值约30→1%，已裁决双顺序胜率0.515→0.770，不是全样本正确率。

- limitations and exposure conditions: 三任务、小锁定集与单模型族。报告修复同时加探测器和重写提示，不能归因探测器单项；任务知情终judge提示是在看到原judge理由后改写，属于诊断而非独立确认。

- acceptance rule: 十项dev锚、validity及生命周期；技能回滚另受锁定集约束

### 指标、基线与预算

- metrics and reported results: MBPP+验证一致性0.417→0.625，但按任务聚类的符号置换p=0.12（峰）/0.21（末段），方向一致尚不显著；无锚臂97—100%全通过，技能分数却不差。

- baseline and ablation conditions: 锚守卫/库生命周期分开移除；全通过验证器仍有任务收益，证明任务分数不能认证验证器。报告标签无值约30→1%，已裁决双顺序胜率0.515→0.770，不是全样本正确率。

- training search execution budget: 技能100轮，验证器15/8/5/2分阶段；各模型角色Claude Opus4.7，外部4.8最终审计。匹配技能轮次不含验证器合成/审计额外投入，未给统一总费用。

- total cost scope: 100技能轮匹配；额外30验证器轮、外审和重跑不等免费

- independent runs separately reported: 三种子，同锁定任务需按任务聚类

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2610.11464v1

[Paper](https://arxiv.org/abs/2610.11464)

## Self-Play Only Evolves When Self-Synthetic Pipeline Ensures Learnable Information Gain

### 任务与输入输出

- description: 自产代码课程的可学习信息诊断

- inputs: AZR演绎/归纳/溯因合成数据及不同规模observer

- outputs: observer训练/验证损失、prequential-MDL与epiplexity诊断

- persistent updated object: 自产代码课程、策略权重及其可学习信息诊断

### 规模与统计单位

- reported task sets splits and scale: 采用AZR演绎/归纳/溯因代码题；生成器Qwen2.5 7/14B与Qwen3 4B，observer0.5—14B。10%随机验证、取MDL最小epoch的prequential与最终损失差，不是新统一能力分数。

- unit and denominator notes: 10%随机验证和最多20epoch是observer协议；0.5—14B为模型规模；MDL最小epoch与真实任务能力分数分开，不把三设计方向当已完成三模块实验。

- generation training and execution scale: LoRA r16/α32、学习率1e-4、序列2048、最多20epoch/五epoch无MDL改善早停；自博弈用AZR配置。外部检索和容量扩张是方向，未计完整系统GPU/美元账。

- source and annotation evidence: method: 以可学习信息的prequential-MDL近似诊断自合成课程，提出非对称角色共演化、容量预算增长、主动寻外部信息三种设计方向；实测为小规模诊断，并非三模块完整闭环。

- source and annotation evidence: feedback and evaluator: 代码可验证奖励与训练/验证损失；信息代理的变化须和真实任务能力共同解释

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 采用AZR演绎/归纳/溯因代码题；生成器Qwen2.5 7/14B与Qwen3 4B，observer0.5—14B。10%随机验证、取MDL最小epoch的prequential与最终损失差，不是新统一能力分数。

- feedback access: 代码可验证奖励与训练/验证损失；信息代理的变化须和真实任务能力共同解释

- additional evaluator access: AZR执行反馈及observer训练/验证损失

- comparison controls: 交叉proposer/observer规模与任务方向，沿自博弈轮次诊断；不是同总算力下逐一开启三个设计模块的因果实验。

- limitations and exposure conditions: epiplexity为依赖observer与预算的近期近似，非必然有用的任务信息，也不代替准确率；理论类比与初步实验不能证明三方向的必要充分性或已实现长期升级。

- acceptance rule: 原AZR规则；诊断取最小MDL轮，不是能力验收

### 指标、基线与预算

- metrics and reported results: 同合成数据在不同规模observer/合成方向下的epiplexity不同，随observer规模先升后降；Qwen2.5-3B持续自博弈中该量大幅波动，伴随能力下降和题型坍缩。

- baseline and ablation conditions: 交叉proposer/observer规模与任务方向，沿自博弈轮次诊断；不是同总算力下逐一开启三个设计模块的因果实验。

- training search execution budget: LoRA r16/α32、学习率1e-4、序列2048、最多20epoch/五epoch无MDL改善早停；自博弈用AZR配置。外部检索和容量扩张是方向，未计完整系统GPU/美元账。

- total cost scope: LoRA observer训练和自博弈均有投入；没有完整系统总账

- independent runs separately reported: 小规模诊断，未报告全三模块独立运行

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2603.02218v2

[Paper](https://arxiv.org/abs/2603.02218)

## SAGE: Multi-Agent Self-Evolution for LLM Reasoning

### 任务与输入输出

- description: 共享骨干四角色推理自演化

- inputs: MATH/GSM8K/HumanEval/MBPP的人工种子、生成问题和计划

- outputs: 数学回答/代码、计划/质量判断及更新的共享LoRA策略

- persistent updated object: 共享角色骨干的LoRA权重、自产题/验证信息池

### 规模与统计单位

- reported task sets splits and scale: 500人工种子来自MATH/GSM8K/HumanEval/MBPP；同数据族ID及LCB/AIME/Olympiad OOD分列，greedy pass@1。总体O Avg为九基准等权均值，不是代码与数学两组均值再等权；局部赢家不等所有基准改善。

- unit and denominator notes: 500人工种子、九基准等权均值与四角色采样分开；200训练步不等统一总调用；3B约100—120步峰值不是独立训练重复。

- generation training and execution scale: 200训练步、batch128、LoRA r128、最长提示/响应各8192；AZR/MAE各200步是步数匹配，不保证四角色总采样/反馈成本相同。未报告独立训练种子方差/统一总GPU小时。

- source and annotation evidence: method: 共享骨干承担Challenger/Planner/Solver/Critic四角色，题目和计划按质量过滤，正确性由外部答案/测试验证，按角色归一奖励联合训练。

- source and annotation evidence: feedback and evaluator: 外部答案/执行测试管正确性，critic管题目/计划质量及格式；ID与OOD隔离报告

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 500人工种子来自MATH/GSM8K/HumanEval/MBPP；同数据族ID及LCB/AIME/Olympiad OOD分列，greedy pass@1。总体O Avg为九基准等权均值，不是代码与数学两组均值再等权；局部赢家不等所有基准改善。

- feedback access: 外部答案/执行测试管正确性，critic管题目/计划质量及格式；ID与OOD隔离报告

- additional evaluator access: 500种子及自产题答案/测试；ID/OOD终评

- comparison controls: 3B去challenger总体42.0→39.5、去solver38.2、去critic40.4；题池持续变大但验证回落，规模增长不能代替持续能力增长。

- limitations and exposure conditions: 新题verifier可解析/可执行不等语义真值绝对可靠；Critic直接训练目标主要是格式一致性，未独立证实其判别质量随solver提升。共享骨干和外部核验不能描述为四个完全独立可信模型。

- acceptance rule: 题质量≥0.7且verifier可解析/可执行；计划分≥0.3

### 指标、基线与预算

- metrics and reported results: Qwen2.5-7B总体47.6→50.1%，LCB17.5→26.4%、Olympiad28.0→38.7%；同模型MBPP65.3→64.0、MATH75.1→74.7下降。3B验证曲线约100—120步见峰后退。

- baseline and ablation conditions: 3B去challenger总体42.0→39.5、去solver38.2、去critic40.4；题池持续变大但验证回落，规模增长不能代替持续能力增长。

- training search execution budget: 200训练步、batch128、LoRA r128、最长提示/响应各8192；AZR/MAE各200步是步数匹配，不保证四角色总采样/反馈成本相同。未报告独立训练种子方差/统一总GPU小时。

- total cost scope: 200步匹配不等四角色采样/判分总成本相同

- independent runs separately reported: 未报告独立训练种子方差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2603.15255v2

[Paper](https://arxiv.org/abs/2603.15255)

## SIA: Self Improving AI with Harness & Weight Updates

### 任务与输入输出

- description: harness搜索后权重更新的三域联动

- inputs: LawBench法律任务、TriMul固定形状输入、MAGIC pancreas数据及固定验证器

- outputs: 法律回应、计算程序或学习模型，以及任务harness和LoRA更新

- persistent updated object: 任务agent的harness及LoRA权重、局部训练方法选择

### 规模与统计单位

- reported task sets splits and scale: LawBench5332训练/913名义test，但正文明确生成脚本对该test split产生RL奖励；应视为优化反馈，不是独立终评。TriMul固定输入形状，MAGIC同pancreas数据，不构成未见分布泛化。

- unit and denominator notes: LawBench5332训练/913名义test中的后者参与RL奖励，不能计独立终评；运行时数值和MAGIC归一分是不同指标。

- generation training and execution scale: 任务gpt-oss-120B、Meta/Feedback为Sonnet4.6，LoRA r32/lr4e-5；三域样本、调用与训练总费用未统一，harness后再训练投入更多，不是同预算单旋钮对照。

- source and annotation evidence: method: 固定反馈agent按轨迹选改harness或训练LoRA，并选PPO/GRPO等更新方法；实测各域在harness停滞后进行权重更新，反馈agent自身未被更新。

- source and annotation evidence: feedback and evaluator: 三域固定验证器同时引导搜索/训练，LawBench名义test分数进入奖励，独立泛化结论未建立

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: LawBench5332训练/913名义test，但正文明确生成脚本对该test split产生RL奖励；应视为优化反馈，不是独立终评。TriMul固定输入形状，MAGIC同pancreas数据，不构成未见分布泛化。

- feedback access: 三域固定验证器同时引导搜索/训练，LawBench名义test分数进入奖励，独立泛化结论未建立

- additional evaluator access: LawBench913名义test进入RL奖励；无独立第三集合

- comparison controls: 报告初始、harness-only、联合三阶段；未见同预算weight-only、随机阶段切换及独立重复训练分布。概念允许交错，不把实测停滞后切换说成多轮自由交错已验证。

- limitations and exposure conditions: harness-only最佳与后续联合最佳的顺序比较不足独立归因权重/交互效应；共同优化固定验证器有Goodhart风险。观察到代码变化不直接证明内在领域知识或“任何提示都无法表达”的强因果说法。

- acceptance rule: 固定验证器反馈最佳阶段；未证明独立泛化门控

### 指标、基线与预算

- metrics and reported results: LawBench初始13.5→harness50.0→联合70.1%；TriMul运行时12483→1017为对harness最佳约91.9%下降；MAGIC归一分0.241→0.289，并非原始MSE降低50倍。

- baseline and ablation conditions: 报告初始、harness-only、联合三阶段；未见同预算weight-only、随机阶段切换及独立重复训练分布。概念允许交错，不把实测停滞后切换说成多轮自由交错已验证。

- training search execution budget: 任务gpt-oss-120B、Meta/Feedback为Sonnet4.6，LoRA r32/lr4e-5；三域样本、调用与训练总费用未统一，harness后再训练投入更多，不是同预算单旋钮对照。

- total cost scope: harness先搜后加LoRA训练；未匹配weight-only和额外预算

- independent runs separately reported: 未见独立完整搜索/训练运行误差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2605.27276v2

[Paper](https://arxiv.org/abs/2605.27276)

## Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses

### 任务与输入输出

- description: 四模块门控harness的SWE小规模对照

- inputs: SWE Lite Python issue任务、弱种子harness和开发轨迹

- outputs: 代码修复及上下文/控制/动作/结束验证模块更新

- persistent updated object: 上下文、控制、动作接口及结束验证四模块

### 规模与统计单位

- reported task sets splits and scale: SWE Lite选60 Python题：sympy12开发/8验证/20IDtest、django20跨库test；142行弱种子，12turn。小子集一次候选轨迹，未报告多次独立搜索的误差条。

- unit and denominator notes: 60题为sympy12开发/8验证/20IDtest和django20跨库test；40留出与一次候选轨迹分开；12/28turn和110k上限是不同处理条件。

- generation training and execution scale: 外部Gemini4 Carbon优化、timeout可回退Argon；任务Gemini3.8 Flash，冻结转移Argon。100搜索rollout的token回本少于100部署任务为特定账口径，非全API美元/墙钟。

- source and annotation evidence: method: 四组件/四阶段架构归纳配合小规模原始实验：逐模块改代码，运行覆盖、验证不退与token上限决定接受，比较提示反思和整harness重写。

- source and annotation evidence: feedback and evaluator: 只开发轨迹给提案，8题验证接受、40题留出终评；小验证集反复使用不带长期自适应保证

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: SWE Lite选60 Python题：sympy12开发/8验证/20IDtest、django20跨库test；142行弱种子，12turn。小子集一次候选轨迹，未报告多次独立搜索的误差条。

- feedback access: 只开发轨迹给提案，8题验证接受、40题留出终评；小验证集反复使用不带长期自适应保证

- additional evaluator access: 12开发轨迹、8验证接受、40最终留出

- comparison controls: 拒绝将12turn升18的候选：开发提高但验证下降/费用超限；新context/action/stop检查接受。Best-of-3与提示反思不能补运行机制缺陷只在此种子上建立。

- limitations and exposure conditions: 整重写允许28turn且无token约束，模块保持12turn/110k上限，同时改变多条件；更低费用不能完全归因模块化。可执行代码控制效果不等改进器自身变强，弱初始harness限制外推。

- acceptance rule: 运行覆盖、验证不退、110k运行token上限

### 指标、基线与预算

- metrics and reported results: 弱骨干40留出任务初始5.0%，提示2.5%、整重写42.5%、模块门控40.0%；每题token46.7k对整重写451.6k。迁强模型模块37.5%对整重写30%。

- baseline and ablation conditions: 拒绝将12turn升18的候选：开发提高但验证下降/费用超限；新context/action/stop检查接受。Best-of-3与提示反思不能补运行机制缺陷只在此种子上建立。

- training search execution budget: 外部Gemini4 Carbon优化、timeout可回退Argon；任务Gemini3.8 Flash，冻结转移Argon。100搜索rollout的token回本少于100部署任务为特定账口径，非全API美元/墙钟。

- total cost scope: 最终每题token和100搜索rollout回本估计，非全美元/墙钟

- independent runs separately reported: 小规模实验未报告独立搜索误差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.22299v1

[Paper](https://arxiv.org/abs/2611.22299)

## SEIF: Self-Evolving Reinforcement Learning for Instruction Following

### 任务与输入输出

- description: 指令遵循的Instructor/Follower自演化

- inputs: 人工来源指令种子、生成约束与逐约束判断

- outputs: 满足指令的回应、生成指令及角色权重更新

- persistent updated object: Instructor/Follower权重、生成指令及轮间评价角色

### 规模与统计单位

- reported task sets splits and scale: 5120人工来源种子，五骨干1.5—14B、六指令基准与一般能力集；AIME avg@30单列，不能合并greedy单次准确率。软约束judge的共识不等独立真值。

- unit and denominator notes: 5120种子、六指令基准和一般能力集分开；AIME avg@30不混greedy准确率；8训练+4服务H200不是样本或重复数。

- generation training and execution scale: 三轮Instructor13/13/13步、Follower39/13/13，batch96/rollout384×n5，训练8 H200+服务4 H200；多角色评分/过滤调用均需计，未给全流程小时/美元总量。

- source and annotation evidence: method: Instructor与Follower交替GRPO，Filter/Judger在轮内冻结、轮间从最新Follower刷新；反向奖励找有效难指令，约束级满足率指导Follower。

- source and annotation evidence: feedback and evaluator: 模型逐约束打分/有效性过滤；外部基准最终评价，硬约束与语义软约束可靠性不同

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 5120人工来源种子，五骨干1.5—14B、六指令基准与一般能力集；AIME avg@30单列，不能合并greedy单次准确率。软约束judge的共识不等独立真值。

- feedback access: 模型逐约束打分/有效性过滤；外部基准最终评价，硬约束与语义软约束可靠性不同

- additional evaluator access: 人工种子和模型逐约束评分；外部基准终评

- comparison controls: 不更新Instructor的IFEval75.9；去Filter降3.2、固定Judger/Filter降1.8、换全约束二值奖励降2.6；都对完整78.6，区分课程、刷新和反馈粒度。

- limitations and exposure conditions: 刷新评价角色继承同模型偏差，固定GRPO/提示不等评价算法自主改写。选择三轮和前重后轻epoch策略来自消融，不是证明循环能自动无限持续。

- acceptance rule: Filter有效性后训练；新Follower刷新下一轮judge

### 指标、基线与预算

- metrics and reported results: 7B三轮IFEval73.9→78.6、CFBench47→51、FollowBench55.1→59；延到五轮7B仍78.6、14B80.0→79.9，边际饱和。Llama GPQA30.3→28.8，均分提高不能掩盖子能力下降。

- baseline and ablation conditions: 不更新Instructor的IFEval75.9；去Filter降3.2、固定Judger/Filter降1.8、换全约束二值奖励降2.6；都对完整78.6，区分课程、刷新和反馈粒度。

- training search execution budget: 三轮Instructor13/13/13步、Follower39/13/13，batch96/rollout384×n5，训练8 H200+服务4 H200；多角色评分/过滤调用均需计，未给全流程小时/美元总量。

- total cost scope: 8训练+4服务H200，训练/服务/过滤均计；无全小时美元账

- independent runs separately reported: 未报告独立训练运行误差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2605.07465v1

[Paper](https://arxiv.org/abs/2605.07465)

## MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution

### 任务与输入输出

- description: 任务技能与五组件元技能的双时间尺度演化

- inputs: OfficeQA、SealQA、ALFWorld任务及分支失败/改进历史

- outputs: 回答/动作、任务技能和分支局部Markdown元技能

- persistent updated object: 任务技能与分支局部五组件Markdown元技能

### 规模与统计单位

- reported task sets splits and scale: 按类别分train/val/test，train挖失败、val选child/test独立；三域单骨干，未报告独立搜索种子方差。附G用各切分test交集重评，分母与主表不同，不拼主表终点。

- unit and denominator notes: train/val/test按类别划分；五快迭代/两元更新与H=2/4/8时6/12/24快迭代不同；附G交集重评分母不与主表混用。

- generation training and execution scale: 默认五快迭代、H=2触发两元更新；慢更新子代累积编辑，非同父独立候选。H扫2/4/8固定三元更新，却有6/12/24快迭代，不能把这段“固定计算”直接视为实测总费用匹配。

- source and annotation evidence: method: 每分支携任务技能及诊断/检索/预算/提案/执行五份元技能；快循环改任务技能，慢循环把最近改进历史重写为元失败并调用同一管线修改五元技能。

- source and annotation evidence: feedback and evaluator: 验证效用及后代平均改进做元生产率，失败中性节点保存作灵感但不可作父代；测试独立另跑

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 按类别分train/val/test，train挖失败、val选child/test独立；三域单骨干，未报告独立搜索种子方差。附G用各切分test交集重评，分母与主表不同，不拼主表终点。

- feedback access: 验证效用及后代平均改进做元生产率，失败中性节点保存作灵感但不可作父代；测试独立另跑

- additional evaluator access: train挖失败、val打分选优、test独立

- comparison controls: Office去预算元策略55.32→35.58，Seal去提案45.26→36.84；另有固定慢层和去跨支共享消融，Evolver始终执行，无单独ε消融，不声称逐一证明五组件。

- limitations and exposure conditions: 五角色与连线/触发日程固定；跨子任务收益不是元技能跨域冻结迁移。只接受验证提升的分支不保证独立测试每步单调，预算和共享同时变化影响元层因果解释。

- acceptance rule: 验证严格胜父才可继续作父；中性/失败只作检索灵感

### 指标、基线与预算

- metrics and reported results: Gemma4-31B：OfficeQA31.78→55.32%、SealQA29.17→45.26%、ALF92.31→94.23%；对单层48.94/37.21/92.31有增益，但单层还去跨分支共享并限制K=1。

- baseline and ablation conditions: Office去预算元策略55.32→35.58，Seal去提案45.26→36.84；另有固定慢层和去跨支共享消融，Evolver始终执行，无单独ε消融，不声称逐一证明五组件。

- training search execution budget: 默认五快迭代、H=2触发两元更新；慢更新子代累积编辑，非同父独立候选。H扫2/4/8固定三元更新，却有6/12/24快迭代，不能把这段“固定计算”直接视为实测总费用匹配。

- total cost scope: 主表五快迭代/两元更新；H扫相同元更新但快迭代6/12/24，非同总成本

- independent runs separately reported: 未报告独立搜索种子方差

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2607.05297v1

[Paper](https://arxiv.org/abs/2607.05297)

## Exo: An Architecture for Self-Improving Systems at Runtime

### 任务与输入输出

- description: 运行中自改策略的应用/运维/游戏执行

- inputs: AppWorld、SREGym、CLB及游戏任务观察与可改执行policy

- outputs: 工具调用/任务结果及运行executor、技能或自改策略版本

- persistent updated object: 运行executor代码、工具、上下文、技能和自改策略

### 规模与统计单位

- reported task sets splits and scale: AppWorld50场景学习变体/100新变体，三种子；SREGym21学习/20新应用同故障族；CLB固定19题五运行，无独立留出阶段。游戏fresh account重复目标不是未见目标迁移。

- unit and denominator notes: AppWorld50学习/100新变体三种子；SRE21学习/20新应用；CLB19固定题五运行无独立留出；重复quest新账号不是新目标。

- generation training and execution scale: 主比较统一缓存计价；重复quest三运行每quest点0.28美元对Codex0.24/Pi0.21，前期开发费用未必摊销。SRE只报留出0.892→0.584，不能借AppWorld总账认定所有域净节省。

- source and annotation evidence: method: 运行中的agent可改executor及其自改策略，保护层只管追加历史、版本化持久状态与独立激活权限，让任务继续时切换策略而不擦除执行证据。

- source and annotation evidence: feedback and evaluator: 学习任务给结果，App/SRE留出不反馈；架构保护门控只管有效激活，不是统计收益检验

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: AppWorld50场景学习变体/100新变体，三种子；SREGym21学习/20新应用同故障族；CLB固定19题五运行，无独立留出阶段。游戏fresh account重复目标不是未见目标迁移。

- feedback access: 学习任务给结果，App/SRE留出不反馈；架构保护门控只管有效激活，不是统计收益检验

- additional evaluator access: 学习给结果；App/SRE留出无反馈；CLB无单独留出阶段

- comparison controls: 相同初始策略允许/禁止改policy，模型/反馈相同；已有harness对比与同初始控制分开，学习含费/留出执行费分列；可自改改进过程不自动证明编辑能力上升。

- limitations and exposure conditions: 默认guardian只验构建成功，不保证性能/行为正确；保护历史的架构条件不等全任务安全。小游戏共享服务器负载不同，弱gpt5-mini三种子很少复用工具、几乎无净收益。

- acceptance rule: 默认guardian只构建成功，独立于policy可写范围

### 指标、基线与预算

- metrics and reported results: AppWorld留出两臂同96.9%，每题0.359→0.141美元；含50学习/反思后总57.36→32.70美元。CLB两臂全解，含反思每题0.507→0.436；独特quest任务反而更贵。

- baseline and ablation conditions: 相同初始策略允许/禁止改policy，模型/反馈相同；已有harness对比与同初始控制分开，学习含费/留出执行费分列；可自改改进过程不自动证明编辑能力上升。

- training search execution budget: 主比较统一缓存计价；重复quest三运行每quest点0.28美元对Codex0.24/Pi0.21，前期开发费用未必摊销。SRE只报留出0.892→0.584，不能借AppWorld总账认定所有域净节省。

- total cost scope: App总账含学习/反思，SRE报告留出账；成本与墙钟分开

- independent runs separately reported: App三种子、CLB五运行；任务配置分开

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.00463v1

[Paper](https://arxiv.org/abs/2611.00463)

## Waiting for G\"odel: Do Self-Improving Agents Improve at Improving?

### 任务与输入输出

- description: 初始/演化editor改进能力的交叉评价

- inputs: 相同target、预算和评价历史下的初始/演化editor及任务harness

- outputs: 编辑后的target及验证任务成绩/编辑token统计

- persistent updated object: 任务与编辑角色的可编辑harness，固定模型权重

### 规模与统计单位

- reported task sets splits and scale: Polyglot/ARC-AGI-3最多20代，Terminal10代；每运行挑最高平均后代分且至少两后代的editor，再选三档target，每editor×target三独立编辑。三编辑重复不等三个独立演化运行。

- unit and denominator notes: Polyglot/ARC最多20代、Terminal10代；每editor×target三独立编辑不等三独立演化；提示消融每配置五运行另计。

- generation training and execution scale: 两editor相同外给预算/历史，模型固定；token统计跨编辑模型调用completion含reasoning，不含prompt，因此较少生成token不等全流程总美元。选择editor本身另有搜索费用。

- source and annotation evidence: method: 把agent区分为editor和target，让初始/演化editor在相同目标、预算、评估历史上交叉编辑，直接测“改进别人”的能力而非只看自身任务最高分。

- source and annotation evidence: feedback and evaluator: 演化与编辑奖励为验证集均值，初始/演化editor同等历史；最高分加速不是RSI机制判据

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Polyglot/ARC-AGI-3最多20代，Terminal10代；每运行挑最高平均后代分且至少两后代的editor，再选三档target，每editor×target三独立编辑。三编辑重复不等三个独立演化运行。

- feedback access: 演化与编辑奖励为验证集均值，初始/演化editor同等历史；最高分加速不是RSI机制判据

- additional evaluator access: 同target代码/历史/预算，任务分由验证集给出

- comparison controls: 初始/演化editor×同targets及no-edit，强弱editor/task模型分离；原提示、补日志位置、补明确目标三配置，每配置五运行，区分信息可见与元代码升级。

- limitations and exposure conditions: 终交叉编辑仍在验证任务评价，有限目标/编辑重复未建立泛化到新域的通用元优势。新提示消融针对特定Hyperagents固定元对照，不直接否定其所有组件迁移实证。

- acceptance rule: 父选择综合任务/编辑优势/冷却；最终editor按平均后代分选择

### 指标、基线与预算

- metrics and reported results: 五模型/三基准，任务验证分均能提高，但演化editor优势多数配置未与0稳定区分；多数减少每编辑输出token。Hyperagents五运行消融加入日志路径/明确目标后，固定editor与演化者中位差显著缩小。

- baseline and ablation conditions: 初始/演化editor×同targets及no-edit，强弱editor/task模型分离；原提示、补日志位置、补明确目标三配置，每配置五运行，区分信息可见与元代码升级。

- training search execution budget: 两editor相同外给预算/历史，模型固定；token统计跨编辑模型调用completion含reasoning，不含prompt，因此较少生成token不等全流程总美元。选择editor本身另有搜索费用。

- total cost scope: completion含reasoning而不含prompt；少生成token不是全流程美元下降

- independent runs separately reported: 每目标每editor三编辑；Hyperagents提示消融五搜索运行

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2612.06167v1

[Paper](https://arxiv.org/abs/2612.06167)

## MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents

### 任务与输入输出

- description: 选择器学习与共享记忆操作技能演化

- inputs: LoCoMo/LongMemEval会话历史和问答，另Hotpot/ALF迁移任务

- outputs: 记忆操作、构建记忆、问答输出与控制器/技能库更新

- persistent updated object: 轻量选择控制器权重和共享记忆操作技能库

### 规模与统计单位

- reported task sets splits and scale: LoCoMo排除adversarial、6/2/2会话；LongMemEval-S约100非拒答题，另Hotpot/ALF迁移；LJ有0/0.5/1部分分，非二值正确率，ALF主表含上下文示范。

- unit and denominator notes: LoCoMo排adversarial后6/2/2会话与LongMemEval-S约100非拒答题不同；LJ0/0.5/1部分分不等二值正确；ALF上下文示范单列。

- generation training and execution scale: 轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。

- source and annotation evidence: method: 控制器用PPO学选择有序记忆技能，冻结执行LLM据技能构建记忆，冻结设计器根据困难训练例增改共享技能；学使用与改技能交替，但设计器和外层算法固定。

- source and annotation evidence: feedback and evaluator: 训练问答奖励驱动选择和回退；独立会话测试/跨模型迁移另报

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: LoCoMo排除adversarial、6/2/2会话；LongMemEval-S约100非拒答题，另Hotpot/ALF迁移；LJ有0/0.5/1部分分，非二值正确率，ALF主表含上下文示范。

- feedback access: 训练问答奖励驱动选择和回退；独立会话测试/跨模型迁移另报

- additional evaluator access: 训练问答奖励驱动选择和回退；独立会话测试/跨模型迁移另报

- comparison controls: 同技能库比冻结相似度、LLM选择；另去策略训练仍保留designer、固定强化技能集等，区分选择学习和库变化，不把所有收益归因递归。

- limitations and exposure conditions: 共享技能、选择器学习和执行LLM能力分别贡献；训练回退使用训练奖励。小会话测试限制泛化，跨任务转移需保持协议条件。

- acceptance rule: 选技能→执行记忆操作→任务奖励→PPO控制器

### 指标、基线与预算

- metrics and reported results: LoCoMo LLaMA F1/LJ44.21/53.82，转Qwen42.08/54.14；相同技能库的冻结相似度/LLM选择LJ50.80/48.73，对控制器53.82。

- baseline and ablation conditions: 同技能库比冻结相似度、LLM选择；另去策略训练仍保留designer、固定强化技能集等，区分选择学习和库变化，不把所有收益归因递归。

- training search execution budget: 轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。

- total cost scope: 轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2602.02474v3

[Paper](https://arxiv.org/abs/2602.02474)

## EvoSkill: Automated Skill Discovery for Multi-Agent Systems

### 任务与输入输出

- description: 从失败发现技能并跨执行器复用

- inputs: OfficeQA、SealQA、FRAMES、LCB、BrowseComp任务及训练失败轨迹

- outputs: 回答/代码及技能文本、脚本和资源目录

- persistent updated object: 任务技能文本、脚本和资源目录

### 规模与统计单位

- reported task sets splits and scale: 专项246题，训练12/24/36、验证17、余题测试；全模型宽比较每基准分层最多120题是另协议。数值相对容差0—10%各列，SealQA111题、FRAMES≥4来源、LCB/BrowseComp。

- unit and denominator notes: 专项246题中训练12/24/36、验证17、余题测试；跨模型宽比较最多120题另协议；SealQA111题与数值容差0—10%分别保留。

- generation training and execution scale: Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。

- source and annotation evidence: method: 固定模型从执行失败诊断能力缺口，生成技能目录/脚本，再用验证选优；终稿检验跨数据和跨执行器复用，改进管线及生成器未自改。

- source and annotation evidence: feedback and evaluator: 训练失败供诊断，验证挑选，独立测试及冻结跨执行器转移分列

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 专项246题，训练12/24/36、验证17、余题测试；全模型宽比较每基准分层最多120题是另协议。数值相对容差0—10%各列，SealQA111题、FRAMES≥4来源、LCB/BrowseComp。

- feedback access: 训练失败供诊断，验证挑选，独立测试及冻结跨执行器转移分列

- additional evaluator access: 训练失败供诊断，验证挑选，独立测试及冻结跨执行器转移分列

- comparison controls: 同一执行器提示/技能受控比较、跨模型/数据冻结迁移、独立运行技能合并；多数结果无多搜索run方差，不能由最终执行重复推断搜索稳定。

- limitations and exposure conditions: 跨执行器有负迁移，接口/工具可用性影响技能作用。冻结执行器接技能改善不等优化器更强；终稿新增作者和旧arXiv五作者分别保留，68.1不混旧版表文冲突。

- acceptance rule: 失败轨迹→固定提案/生成器构技能→验证选优

### 指标、基线与预算

- metrics and reported results: OfficeQA专项Opus4.6无技能60.6%，5/10/15%训练63.4/65.8/64.5%，合并技能68.1（精确匹配）；更多训练例并非单调更好。

- baseline and ablation conditions: 同一执行器提示/技能受控比较、跨模型/数据冻结迁移、独立运行技能合并；多数结果无多搜索run方差，不能由最终执行重复推断搜索稳定。

- training search execution budget: Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。

- total cost scope: Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：COLM2026 final pre-proceedings

[Paper](https://arxiv.org/abs/2603.02766)

## CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification

### 任务与输入输出

- description: 任务技能与替代测试的共演化验证

- inputs: SkillsBench任务输入/产物、独立上下文替代测试和隐藏oracle通过位

- outputs: 修复后的技能包、升级的测试套件和执行结果

- persistent updated object: 任务技能包与替代验证测试套件

### 规模与统计单位

- reported task sets splits and scale: 87原任务排除两基础设施不可复现项；新环境仍为同任务重执行，不是未见任务。主模型/迁移六模型的harness不同，背景知识先验收益也须分开。

- unit and denominator notes: 87原任务排2得85题/11域；主比较五次、迁移三次；最多15修复/5oracle调用不是无真值，平均4.1循环/2.4调用不同单位。

- generation training and execution scale: 替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。

- source and annotation evidence: method: 独立会话替代验证器从任务输入及产物生成测试，技能先修复代理失败；代理全过后在新环境执行隐藏oracle，失败再升级测试和技能。

- source and annotation evidence: feedback and evaluator: 替代验证器不读隐藏测试；最多五次oracle提供通过位并影响选优，独立终评权限不能称零标签

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 87原任务排除两基础设施不可复现项；新环境仍为同任务重执行，不是未见任务。主模型/迁移六模型的harness不同，背景知识先验收益也须分开。

- feedback access: 替代验证器不读隐藏测试；最多五次oracle提供通过位并影响选优，独立终评权限不能称零标签

- additional evaluator access: 替代验证器不读隐藏测试；最多五次oracle提供通过位并影响选优，独立终评权限不能称零标签

- comparison controls: 初始背景知识、技能生成、测试升级与跨模型回放分别比较；代理通过后隐藏oracle失败，直接显示代理验证不足。多循环非自动改外层算法。

- limitations and exposure conditions: 独立上下文不等独立模型偏差；oracle限制是真实协议一部分。新环境防状态污染，不能据此声称任务级泛化。

- acceptance rule: 执行技能→代理测试→诊断修复→代理全过

### 指标、基线与预算

- metrics and reported results: SkillsBench85题、11域，主比较五次、迁移三次；平均4.1循环/2.4 oracle调用。最高K5 oracle、M15修复，不能概括成完全无真值反馈的自验证。

- baseline and ablation conditions: 初始背景知识、技能生成、测试升级与跨模型回放分别比较；代理通过后隐藏oracle失败，直接显示代理验证不足。多循环非自动改外层算法。

- training search execution budget: 替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。

- total cost scope: 替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：COLM2026 final pre-proceedings

[Paper](https://arxiv.org/abs/2604.01687)

## AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents

### 任务与输入输出

- description: 持续任务流中的在线、保留与独立泛化评价

- inputs: 复杂/子任务依赖流、常规流及独立来源留出任务

- outputs: 编码/检索/环境回答或动作与整理后的交互/洞见/技能记忆

- persistent updated object: 被测外部经验库、MemProbe三类记忆

### 规模与统计单位

- reported task sets splits and scale: CodeEval-Pro48复杂+48对应子题、HumanEval-Pro120独立题；BrowseComp+100复杂+308子题，BabyAI/ScienceWorld/MMLU。SG=S−F含该任务经验写入及后续整理，不是纯遗忘率。

- unit and denominator notes: CodeEval-Pro48复杂+48子题、HumanEval-Pro120独立题；BrowseComp+100复杂+308子题；PG/SG/GG复用范围不同，任务bootstrap不等训练seed。

- generation training and execution scale: 依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。

- source and annotation evidence: method: 用依赖/常规任务流及独立来源留出，分开首次在线收益PG、冻结记忆重测变化SG和独立泛化GG；MemProbe整理交互/洞见/技能，限制错误轨迹复用。

- source and annotation evidence: feedback and evaluator: 记忆构建不见标准答案，用语法与LLM判断；PG/SG/GG分别定义不同复用范围

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry: https://huggingface.co/datasets/osunlp/AgentCL

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: CodeEval-Pro48复杂+48对应子题、HumanEval-Pro120独立题；BrowseComp+100复杂+308子题，BabyAI/ScienceWorld/MMLU。SG=S−F含该任务经验写入及后续整理，不是纯遗忘率。

- feedback access: 记忆构建不见标准答案，用语法与LLM判断；PG/SG/GG分别定义不同复用范围

- additional evaluator access: 记忆构建不见标准答案，用语法与LLM判断；PG/SG/GG分别定义不同复用范围

- comparison controls: 交互/洞见/技能移除，语法+LLM过滤对oracle，首次/冻结重测/独立留出；错误保留紧凑洞见，不等抛弃所有失败。

- limitations and exposure conditions: 主要非参数记忆，独立来源无指定配对不等绝无语义相关。作者列TTCL workshop不计NeurIPS主会；公开数据入口不是MemProbe完整实现。

- acceptance rule: 首遍执行→记录/整理经验→流内后续任务

### 指标、基线与预算

- metrics and reported results: MemProbe依赖编码PG+21.9pp、SG−2.1pp、独立GG−0.8pp；流内提高并不消除跨域退化。DC-RS常规SG+4.2却GG−11.7，不能合成普遍持续变强。

- baseline and ablation conditions: 交互/洞见/技能移除，语法+LLM过滤对oracle，首次/冻结重测/独立留出；错误保留紧凑洞见，不等抛弃所有失败。

- training search execution budget: 依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。

- total cost scope: 依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2606.02461v3

[Paper](https://arxiv.org/abs/2606.02461)

## Self-Improvement Memory Enables Continual Recursive Self-Improvement

### 任务与输入输出

- description: 面向优化器的自改进记忆跨任务/模型转移

- inputs: 源harness及根因/修改理由/预期实测结果记忆，目标任务轨迹

- outputs: 修订harness、领域任务结果及新增改进理由记忆

- persistent updated object: harness代码及面向优化器的自改进记忆

### 规模与统计单位

- reported task sets splits and scale: 编码/分类/workspace/工程四域各用本域pass@1、准确率、rubric或奖牌分；主源与目标各10轮×5候选，每题5rollout为执行估计，除专门十对研究其他多单次优化。

- unit and denominator notes: 四域各用自身指标；10轮×5候选和每题5rollout不同；编码十独立源run配对区间不外推其余单轨迹设置。

- generation training and execution scale: 匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。

- source and annotation evidence: method: 给固定harness优化器保存根因、编辑理由、预期/实测结果和来源，在兼容任务/模型改变后沿同一源harness继续修改，而非只移交harness代码。

- source and annotation evidence: feedback and evaluator: 训练/验证控制候选与记忆，最终留出分域报告；任务执行记忆与改进理由记忆分开

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 编码/分类/workspace/工程四域各用本域pass@1、准确率、rubric或奖牌分；主源与目标各10轮×5候选，每题5rollout为执行估计，除专门十对研究其他多单次优化。

- feedback access: 训练/验证控制候选与记忆，最终留出分域报告；任务执行记忆与改进理由记忆分开

- additional evaluator access: 训练/验证控制候选与记忆，最终留出分域报告；任务执行记忆与改进理由记忆分开

- comparison controls: 同源harness比无SIM、仅根因、完整SIM及冷启动；十对源运行提供运行级统计，其余设置只描述，不能借十对区间覆盖所有域。

- limitations and exposure conditions: Full SIM同时有继承和目标期再更新，未隔离每个字段；代际链有负例，需兼容接口。固定优化器使用更多经验的收益不是优化算法本身自主升级。

- acceptance rule: 历史诊断→候选代码编辑→执行评价/选择→记经验

### 指标、基线与预算

- metrics and reported results: 编码十个独立源run配对TB2.1→TB4，Full SIM较harness-only终分平均+2.36pp，95%CI[1.05,3.68]；跨模型workspace示例84.75对73.42非十run均值。

- baseline and ablation conditions: 同源harness比无SIM、仅根因、完整SIM及冷启动；十对源运行提供运行级统计，其余设置只描述，不能借十对区间覆盖所有域。

- training search execution budget: 匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。

- total cost scope: 匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.18856v2

[Paper](https://arxiv.org/abs/2611.18856)

## The Red Queen G\"odel Machine: Co-Evolving Agents and Their Evaluators

### 任务与输入输出

- description: 任务agent、评价器与meta代码共演化

- inputs: 代码/评审/证明等任务、共享可编辑工作区及固定标注锚

- outputs: 任务产物、演化评价器及epoch局部节点/谱系统计

- persistent updated object: 任务agent、可变评价器及meta代码；固定评分编排与锚

### 规模与统计单位

- reported task sets splits and scale: Polyglot10/49/166任务，DeepSWE按repo28/57/28；APReS/IMO评分各100题测试；写作者和证明者无固定真值，只能取epoch局部优胜再交固定panel终评。

- unit and denominator notes: Polyglot10/49/166、DeepSWE按repo28/57/28与APReS/IMO各100测试题分开；五搜索×六试验和12288评价/run不同；blended输入+5×输出。

- generation training and execution scale: 常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。

- source and annotation evidence: method: 在共享可编辑工作区共演化任务、评价和meta-agent；评价器只在epoch边界经固定标注锚替换，选择性删除依赖旧评价器的统计记录，避免混用不同时期效用。

- source and annotation evidence: feedback and evaluator: 训练轨迹给meta，验证选节点与换评价器，测试不反馈；跨epoch可比仅限固定锚角色

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Polyglot10/49/166任务，DeepSWE按repo28/57/28；APReS/IMO评分各100题测试；写作者和证明者无固定真值，只能取epoch局部优胜再交固定panel终评。

- feedback access: 训练轨迹给meta，验证选节点与换评价器，测试不反馈；跨epoch可比仅限固定锚角色

- additional evaluator access: 训练轨迹给meta，验证选节点与换评价器，测试不反馈；跨epoch可比仅限固定锚角色

- comparison controls: 关替换/对抗池/统计擦除；固定reviewer可将自己writer验证接受率推100%，不等真实质量。证明grader full67.3%对耦合HGM65.7%，问题聚类区间重叠，不只报最高点估计。

- limitations and exposure conditions: 理论固定效用有效性为epoch局部，依赖平衡采样/收敛及可校准工作后验等假设，不是全局不断提高保证。人类accept/grade锚有噪声；panel接受率不等人类科研质量。

- acceptance rule: 树选父→工作区编辑→固定epoch评价→节点/谱系统计

### 指标、基线与预算

- metrics and reported results: DeepSWE留出28题低推理82.1%对HGM-H75.0%；走到跳五次搜索各六试验均0.365对0.306，但blended tokens53.8M对48.3M更高。

- baseline and ablation conditions: 关替换/对抗池/统计擦除；固定reviewer可将自己writer验证接受率推100%，不等真实质量。证明grader full67.3%对耦合HGM65.7%，问题聚类区间重叠，不只报最高点估计。

- training search execution budget: 常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。

- total cost scope: 常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2606.26294v3

[Paper](https://arxiv.org/abs/2606.26294)

## SCOPE: Self-Play via Co-Evolving Policies for Open-Ended Tasks

### 任务与输入输出

- description: 文档驱动出题与多轮检索解答的共训练

- inputs: English Wikipedia等外部文档、自产问题和初始冻结Judge的rubric

- outputs: 检索回答、文档驱动课程及Challenger/Solver更新权重

- persistent updated object: Challenger/Solver权重和文档驱动课程

### 规模与统计单位

- reported task sets splits and scale: 三轮×每角色20步，训练English Wikipedia；八开放+七短答，短答也用LLM judge非精确匹配。三模型不是三独立训练seed；单基准最后迭代也有回退。

- unit and denominator notes: 八开放+七短答基准，短答仍由LLM judge评；三轮×每角色20步、组8与batch64/256不同单位；三模型不等三独立seed。

- generation training and execution scale: 6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。

- source and annotation evidence: method: Challenger/Solver交替GRPO，用外部文档生成题目和rubric；Judge冻结为初始模型，solver只见题并通过多轮检索补信息差，课程保持中等难度。

- source and annotation evidence: feedback and evaluator: 训练由同源冻结judge打逐准则分，最终外部judge不反馈；非无外部信息的自举

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 三轮×每角色20步，训练English Wikipedia；八开放+七短答，短答也用LLM judge非精确匹配。三模型不是三独立训练seed；单基准最后迭代也有回退。

- feedback access: 训练由同源冻结judge打逐准则分，最终外部judge不反馈；非无外部信息的自举

- additional evaluator access: 训练由同源冻结judge打逐准则分，最终外部judge不反馈；非无外部信息的自举

- comparison controls: 冻结Challenger、检索/回答器交叉替换、rubric生成器与grader分别缩放；固定检索时换iter3回答器和固定回答器换检索都能增益，任务瓶颈不同。

- limitations and exposure conditions: 信息来自外部文档，不是封闭系统凭空生成。Judge/rubric协议固定；互信息表达未构成无限持续提升定理。去质量门控/长度惩罚会引起通用题投机和长回答投机。

- acceptance rule: 从文档出题/判有效→冻结初始judge写rubric→solver检索回应

### 指标、基线与预算

- metrics and reported results: 八开放基准Qwen2.5均24.4→34.8、Qwen3 37.7→43.1、OLMo30.7→38.5；冻结第一轮Challenger的Qwen3终点40.5低于43.1。

- baseline and ablation conditions: 冻结Challenger、检索/回答器交叉替换、rubric生成器与grader分别缩放；固定检索时换iter3回答器和固定回答器换检索都能增益，任务瓶颈不同。

- training search execution budget: 6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。

- total cost scope: 6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2605.31433v1

[Paper](https://arxiv.org/abs/2605.31433)

## Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents

### 任务与输入输出

- description: 累积、干扰和规则反转下的持久artifact泛化

- inputs: 半合成市场任务流、观察/规则和待测记忆/技能/workflow

- outputs: 决策轨迹、artifact检查点与隐藏只读探针分数

- persistent updated object: 被测记忆、技能与workflow规则artifact

### 规模与统计单位

- reported task sets splits and scale: 半合成市场为实验载体，六任务族×三模板×两层1800流；每流五更新、每episode24步/3决策，Qwen3.8-Max/Kimi-K3。CEG是episode评分差，非金融收益率或通用准确率。

- unit and denominator notes: 1800流、每流五更新、每episode24步/3决策分开；六checkpoint与50执行种子诊断不是50独立演化；CEG非金融收益率。

- generation training and execution scale: 全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。

- source and annotation evidence: method: 在积累、干扰、规则反转三种流中冻结六个artifact检查点，隐藏探针测近分布/转移、保留与规则改写，并以state-off和不学习基线区分状态效应和背景波动。

- source and annotation evidence: feedback and evaluator: 隐藏探针无反馈且不更新；候选留出评估事后才做，选择时不能读

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 半合成市场为实验载体，六任务族×三模板×两层1800流；每流五更新、每episode24步/3决策，Qwen3.8-Max/Kimi-K3。CEG是episode评分差，非金融收益率或通用准确率。

- feedback access: 隐藏探针无反馈且不更新；候选留出评估事后才做，选择时不能读

- additional evaluator access: 隐藏探针无反馈且不更新；候选留出评估事后才做，选择时不能读

- comparison controls: 候选宽度/接受保护、state-off、冻结跨模型转移和任务顺序；扩大生成提升候选上限却加大选中损失，保守门控主要少接受而非更会预测留出。

- limitations and exposure conditions: artifact更新器和模型固定，不测优化器代码自改。50执行种子诊断只针对一个冻结checkpoint：转移96%低于baseline，不是50独立演化源run；半合成交易不等真实部署。

- acceptance rule: 学习episode反馈→固定规则改artifact→存checkpoint

### 指标、基线与预算

- metrics and reported results: SkillBoost近/迁移CEG1.597/0.537，但仍21.3%路径退化；SkillOpt近0.763/迁−0.273。规则反转排名在Holm校正后无显著可靠赢家。

- baseline and ablation conditions: 候选宽度/接受保护、state-off、冻结跨模型转移和任务顺序；扩大生成提升候选上限却加大选中损失，保守门控主要少接受而非更会预测留出。

- training search execution budget: 全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。

- total cost scope: 全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2609.24663v1

[Paper](https://arxiv.org/abs/2609.24663)

## SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment

### 任务与输入输出

- description: Web/本地原子任务跨回合学习评价

- inputs: 同题、逻辑变量替换任务及无关/相似任务干扰序列

- outputs: 任务完成结果、token轨迹及跨回合记忆状态

- persistent updated object: 被测系统的跨回合经验与持久状态

### 规模与统计单位

- reported task sets splits and scale: R1/R2/R3重题与A2/A3等逻辑变量替换任务，另同题/相似题干扰；五原生系统，主四臂Opus4.6但Codex用GPT5.5。综合雷达为归一化复合指标，不是统一成功率。

- unit and denominator notes: R1/R2/R3为重复轮，A2/A3为变体；五系统配置不完全同模型；token和SR并列，归一雷达非统一成功率。

- generation training and execution scale: 部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。

- source and annotation evidence: method: 用Web/本地原子任务的同题重复、变量替换与无关干扰序列，联合评估成功率、token变化、经验保留及记忆噪声，区分单回合能做与跨回合会学。

- source and annotation evidence: feedback and evaluator: 任务SR与token轨迹并列，重题与变体/干扰的暴露关系必须标明

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: R1/R2/R3重题与A2/A3等逻辑变量替换任务，另同题/相似题干扰；五原生系统，主四臂Opus4.6但Codex用GPT5.5。综合雷达为归一化复合指标，不是统一成功率。

- feedback access: 任务SR与token轨迹并列，重题与变体/干扰的暴露关系必须标明

- additional evaluator access: 任务SR与token轨迹并列，重题与变体/干扰的暴露关系必须标明

- comparison controls: 同题对相似题、干扰及记忆拥塞条件；不同模型/系统配置未完全交叉控制，不把归一雷达排名当算法因果结论或元改进证据。

- limitations and exposure conditions: 同逻辑换对象不是开放未见能力；减少token也可能来自重题记忆或缓存，不能独证策略学习。Hermes部分干扰实验未完成，相关结论作者也列为初步。

- acceptance rule: 执行原子任务→保留经验→重题/变体执行

### 指标、基线与预算

- metrics and reported results: Easy-Correlated GA R1/R3平均198.7k/63.6k token、SR95%；OpenClaw1905.1k/1118.7k、SR96.7%。同近似成功率的费用轨迹可差很大，不能把差异直接归为模型更强。

- baseline and ablation conditions: 同题对相似题、干扰及记忆拥塞条件；不同模型/系统配置未完全交叉控制，不把归一雷达排名当算法因果结论或元改进证据。

- training search execution budget: 部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。

- total cost scope: 部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2604.08988v3

[Paper](https://arxiv.org/abs/2604.08988)

## Self-Evolving Code-with-Image Reasoning

### 任务与输入输出

- description: 图像任务代码反思与短程序技能学习

- inputs: 视觉任务、失败代码轨迹、构造真值和训练内probe

- outputs: 求解代码、短文本程序技能及独立测试结果

- persistent updated object: 每任务短文本程序技能库

### 规模与统计单位

- reported task sets splits and scale: 30任务家族，各60训练/32训练内probe/50验证/100测试；验证选最好重启及runner-up，test-100只报告。三种子消融报告验证uplift，不等三次独立完整系统测试均值。

- unit and denominator notes: 30家族各60训练/32训练内probe/50验证/100测试；三seed消融为验证uplift，不等三完整系统测试；6×250词库与5/10反思步不是样本数。

- generation training and execution scale: 库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。

- source and annotation evidence: method: 冻结视觉模型从失败代码轨迹形成短技能，观察反思停滞后升级到可执行反思，用构造真值试修中间算法；按probe搜索、验证投递，测试不参与。

- source and annotation evidence: feedback and evaluator: 构造真值与训练/验证反馈；验证可选重启，独立测试不反馈

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 30任务家族，各60训练/32训练内probe/50验证/100测试；验证选最好重启及runner-up，test-100只报告。三种子消融报告验证uplift，不等三次独立完整系统测试均值。

- feedback access: 构造真值与训练/验证反馈；验证可选重启，独立测试不反馈

- additional evaluator access: 构造真值与训练/验证反馈；验证可选重启，独立测试不反馈

- comparison controls: 去可执行反思使27B验证平均uplift19.7→13.8pp；部分感知子族反而观察反思更好，干预不是所有任务必需。三种子每任务及最佳seed部署分开。

- limitations and exposure conditions: 改的是各任务技能，反思/升级/接受规则固定。验证胜裸求解≥3pp才投递，不保证测试不退；Luna程序假定较强执行鲁棒性，迁弱者可能失效。

- acceptance rule: 固定模型执行代码→读失败→反思改技能→训练内probe

### 指标、基线与预算

- metrics and reported results: 27B裸代码32.6→技能55.9%，Luna43.0→66.6%；27B技能迁9B达34.5高于自演化30.6，而Luna技能迁9B仅17.9，强作者技能不一定最适合弱执行器。

- baseline and ablation conditions: 去可执行反思使27B验证平均uplift19.7→13.8pp；部分感知子族反而观察反思更好，干预不是所有任务必需。三种子每任务及最佳seed部署分开。

- training search execution budget: 库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。

- total cost scope: 库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2608.11292v1

[Paper](https://arxiv.org/abs/2608.11292)

## More: Mode-Optimized Reasoning with Self-Adaptive Effort for Self-Evolving Agents

### 任务与输入输出

- description: 推理模式与预算状态联合优化

- inputs: AQuA-RAT初始化记录、自产可执行任务及模式/预算契约

- outputs: 直接/短链/长链/代码回答与更新后的策略/难度预算状态

- persistent updated object: 策略权重、模式token、难度与预算状态

### 规模与统计单位

- reported task sets splits and scale: Stage1有10826 AQuA-RAT原题×四模式=43304记录，GPT5/DeepSeek-R1生成过程；只有Stage2排人工整理数据。7B主两臂各三训练seed，非MORE行沿原文数。

- unit and denominator notes: 10826原题×四模式=43304 Stage1记录；两主7B臂各三训练seed；AVG四组平均非11基准等权；Stage2每更新192轨迹/8难度样本。

- generation training and execution scale: 4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。

- source and annotation evidence: method: 先监督初始化直接/短链/长链/代码四模式，再在自产可验证任务上联合优化模式、作答和预算状态，难度/模式带随rollout结果更新；外层优化算法固定。

- source and annotation evidence: feedback and evaluator: 执行正确性为训练锚，训练ID分挑checkpoint、外部基准报告；Stage2自产不等全流程无人工数据

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Stage1有10826 AQuA-RAT原题×四模式=43304记录，GPT5/DeepSeek-R1生成过程；只有Stage2排人工整理数据。7B主两臂各三训练seed，非MORE行沿原文数。

- feedback access: 执行正确性为训练锚，训练ID分挑checkpoint、外部基准报告；Stage2自产不等全流程无人工数据

- additional evaluator access: 执行正确性为训练锚，训练ID分挑checkpoint、外部基准报告；Stage2自产不等全流程无人工数据

- comparison controls: 共享初始化/任务流/检查点选择控制Stage1、预算控制和推理模式等；+10K只改最大长度。ID选checkpoint与OOD终评分开，混来源AZR基线保留协议差异。

- limitations and exposure conditions: 模式和预算契约预设，不是模型自主改学习算法。训练/推理时间指标较粗；作者未逐项分离MATE-PPO内部耦合项，不能宣称独立因果证实每项。

- acceptance rule: 自产可执行题→模式/答案采样→验证→联合回报PPO

### 指标、基线与预算

- metrics and reported results: 7B-Base AVG51.9→60.1，Coder48.8→57.3；AVG为代码均值、六数学均值、GSM8K、MMLU-Pro四项再平均，非11基准等权。Coder MBPP69.3→68.8仍降。

- baseline and ablation conditions: 共享初始化/任务流/检查点选择控制Stage1、预算控制和推理模式等；+10K只改最大长度。ID选checkpoint与OOD终评分开，混来源AZR基线保留协议差异。

- training search execution budget: 4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。

- total cost scope: 4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2610.33684v2

[Paper](https://arxiv.org/abs/2610.33684)

## ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization

### 任务与输入输出

- description: 代码Solver与无期望输出测试Adversary共演化

- inputs: CodeContests题目、生成程序/测试输入与原ground-truth测试

- outputs: 代码解答、对抗输入分布及SFT/KTO更新参数

- persistent updated object: solver/adversary适配权重及对抗输入分布

### 规模与统计单位

- reported task sets splits and scale: CodeContests约4500题训练、五轮，16程序×16对抗输入；原ground-truth测试检查正确性，对抗部分主要检查运行失败。无标准代码不等无标准测试输出。

- unit and denominator notes: 约4500训练题/五轮、16程序×16输入为交叉执行；10%子集只测趋势；pass@k T0.8和greedy pass@1不同；异常与语义正确性分开。

- generation training and execution scale: 每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。

- source and annotation evidence: method: 同基座solver造代码、adversary造无期望输出测试输入，用执行失败选择对抗偏好并KTO训练，对混合原测试/对抗执行得分筛程序作SFT。

- source and annotation evidence: feedback and evaluator: 原GT正确性和对抗运行行为两类信号；外部MBPP/LCB/留出CodeContests功能测试终评

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: CodeContests约4500题训练、五轮，16程序×16对抗输入；原ground-truth测试检查正确性，对抗部分主要检查运行失败。无标准代码不等无标准测试输出。

- feedback access: 原GT正确性和对抗运行行为两类信号；外部MBPP/LCB/留出CodeContests功能测试终评

- additional evaluator access: 原GT正确性和对抗运行行为两类信号；外部MBPP/LCB/留出CodeContests功能测试终评

- comparison controls: 同测试数随机生成、去KTO、静态测试及不同筛选，区分测试多样性和对抗训练；趋势收敛四五轮不等无限递归。不得与同名Agentic Context Engineering混淆。

- limitations and exposure conditions: 全程序都失败的输入被删，只是假设更可能非法，不能据此证明有效域覆盖。异常不发生不等语义正确，try/except可能掩盖失败；两角色LoRA适配与外层规则固定。

- acceptance rule: 造程序/输入→原GT和对抗测试→筛SFT及偏好数据

### 指标、基线与预算

- metrics and reported results: 4B MBPP25.6→35.8、LCB32.4→37.5；7B LCB30.4→38.9，但平均token522.8→1477.8，并非所有模型域都更短。

- baseline and ablation conditions: 同测试数随机生成、去KTO、静态测试及不同筛选，区分测试多样性和对抗训练；趋势收敛四五轮不等无限递归。不得与同名Agentic Context Engineering混淆。

- training search execution budget: 每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。

- total cost scope: 每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2605.16299v2

[Paper](https://arxiv.org/abs/2605.16299)

## SEAGym: An Evaluation Environment for Self-Evolving LLM Agents

### 任务与输入输出

- description: 持续harness更新的冻结快照多视图评价

- inputs: Harbor任务训练批、TB2/HLE源任务和各harness原生更新

- outputs: 任务产物、持久harness快照与验证/ID/OOD/回放结果

- persistent updated object: 被测提示/技能、工具、中间件与持久harness

### 规模与统计单位

- reported task sets splits and scale: 80源训练/35验证/55ID/80OOD，TB2+HLE数学物理→CS/工程，默认五epoch batch20；最优验证snapshot只是报告选择，不供原生更新规则。

- unit and denominator notes: 80训练/35验证/55ID/80OOD，五epoch batch20；每任务rollout和每次update token不同分母；43/80终点与中途6/80退化分开。

- generation training and execution scale: AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。

- source and annotation evidence: method: 在Harbor任务上统一训练批、冻结update-validation、ID/OOD与回放视图；只记录原方法更新，不替它接受、拒绝或回滚，暴露中途损坏和恢复。

- source and annotation evidence: feedback and evaluator: 仅train给更新反馈；验证视图冻评、按最好验证snapshot报告；ID/OOD不反馈

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 80源训练/35验证/55ID/80OOD，TB2+HLE数学物理→CS/工程，默认五epoch batch20；最优验证snapshot只是报告选择，不供原生更新规则。

- feedback access: 仅train给更新反馈；验证视图冻评、按最好验证snapshot报告；ID/OOD不反馈

- additional evaluator access: 仅train给更新反馈；验证视图冻评、按最好验证snapshot报告；ID/OOD不反馈

- comparison controls: 批大小、源多样性、跨骨干和逐题fix/forget；最终修13旧失败且忘4旧成功，净+9不能隐藏崩塌段。基准记录更新并不提供防回退保证。

- limitations and exposure conditions: 仅模型外部harness；更多检查点/回放自身有评价费。跨模型迁移不对称：DeepSeek→GPT ID−3.6pp、GPT→GLM−7.3；同骨干ID增益不代表OOD。

- acceptance rule: 训练批执行→方法原生更新→保存snapshot

### 指标、基线与预算

- metrics and reported results: AHE验证40.0→57.1%、ID40.0→49.1、OOD22.5→28.8；TF-GRPO验证+17.1pp但OOD−2.5。AHE回放最终43/80对34，第四epoch却跌至6/80后恢复。

- baseline and ablation conditions: 批大小、源多样性、跨骨干和逐题fix/forget；最终修13旧失败且忘4旧成功，净+9不能隐藏崩塌段。基准记录更新并不提供防回退保证。

- training search execution budget: AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。

- total cost scope: AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2606.17546v1

[Paper](https://arxiv.org/abs/2606.17546)

## Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning

### 任务与输入输出

- description: 离线训练程序编辑算子与冻结岛式搜索

- inputs: APPS/TACO/CodeContests/Codeforces静态代码池、排序历史与执行速度反馈

- outputs: 改写程序、程序种群和正确性加权速度结果

- persistent updated object: 离线训练的程序编辑策略、搜索程序种群

### 规模与统计单位

- reported task sets splits and scale: 训练APPS/TACO/CodeContests/Codeforces，OOD AtCoder/LeetCode/USACO；静态响应池采1—3历史并排序，不是真实在线多轮学习轨迹。相同Qwen3-14B基座比较提案训练。

- unit and denominator notes: 1—3合成历史不是在线学习轨迹；七代码集各50题、八AlgoTune任务50轮另列；三集各前10题消融不是完整题库。

- generation training and execution scale: GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。

- source and annotation evidence: method: 从静态代码池合成带历史/得分的改进上下文，以执行正确性×速度增量训练提案模型，再冻结模型进入演化搜索；直接训练编辑技能，部署时学习程序固定。

- source and annotation evidence: feedback and evaluator: 程序测试/速度监督，部署按执行fitness选优；OOD指训练来源外，搜索仍能读该任务反馈

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 训练APPS/TACO/CodeContests/Codeforces，OOD AtCoder/LeetCode/USACO；静态响应池采1—3历史并排序，不是真实在线多轮学习轨迹。相同Qwen3-14B基座比较提案训练。

- feedback access: 程序测试/速度监督，部署按执行fitness选优；OOD指训练来源外，搜索仍能读该任务反馈

- additional evaluator access: 程序测试/速度监督，部署按执行fitness选优；OOD指训练来源外，搜索仍能读该任务反馈

- comparison controls: 三集各前10题去历史/打乱历史、SFT、代码RL/奖励改动；效应依小子集。80:20正确/错误种子并非七集逐项最优，不能只重复“全部一致提升”。

- limitations and exposure conditions: 改进task程序，不在部署中训练下一代优化器；作为学习型改进算子对照收录。结构编辑距离/CodeBLEU是差异代理，不证明发现新算法或元能力无限增强。

- acceptance rule: 当前程序+合成历史→改写→执行得分→离线GRPO

### 指标、基线与预算

- metrics and reported results: 八AlgoTune任务50搜索轮的调和平均加速2.045×对AlphaEvolve1.392×；convolve2d却78.128×低于291.338×。七代码集每集50题，主收益非全题库统一排行榜。

- baseline and ablation conditions: 三集各前10题去历史/打乱历史、SFT、代码RL/奖励改动；效应依小子集。80:20正确/错误种子并非七集逐项最优，不能只重复“全部一致提升”。

- training search execution budget: GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。

- total cost scope: GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2607.21971v2

[Paper](https://arxiv.org/abs/2607.21971)

## Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents

### 任务与输入输出

- description: 在线经验检索与蒸馏路线的bandit控制

- inputs: 任务问题、episode/原则记忆摘要和九维路由状态

- outputs: DIRECT/EPISODE/GUIDE/DISTILL路线、任务回答与记忆/路由更新

- persistent updated object: episode/指导记忆和bandit路由参数

### 规模与统计单位

- reported task sets splits and scale: 四骨干×四基准，每配置单次在线流；首试OSR与最多四次CSR分开，早先任务重试经验仍可进入后续记忆。固定memory snapshot上换路由与原在线更新比较分别做。

- unit and denominator notes: 四骨干×四基准每配置一在线流；OSR首试与最多四次CSR不同；token/task排除evaluator/judge调用；固定memory snapshot和原在线实验分开。

- generation training and execution scale: token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。

- source and annotation evidence: method: 把是否读经验、读episode或原则、是否先蒸馏原则交给九维状态的contextual bandit，任务反馈同时更新经验与线性路由控制，冻结LLM。

- source and annotation evidence: feedback and evaluator: 在线任务完成后反馈，非冻结独立留出学习；OSR首试不等流中每题只花一次调用

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 四骨干×四基准，每配置单次在线流；首试OSR与最多四次CSR分开，早先任务重试经验仍可进入后续记忆。固定memory snapshot上换路由与原在线更新比较分别做。

- feedback access: 在线任务完成后反馈，非冻结独立留出学习；OSR首试不等流中每题只花一次调用

- additional evaluator access: 在线任务完成后反馈，非冻结独立留出学习；OSR首试不等流中每题只花一次调用

- comparison controls: 同记忆always-both/random、同在线更新always-both、固定路由/阈值、流中点冻结控制器；冻控制器OSR均降，但BigCode CSR59.2→65.4反升，指标不能互代。

- limitations and exposure conditions: 即时bandit只见所选路线奖励，没有反事实或完整长期记忆价值；无容量淘汰时可无限增长。主要精细控制实验只GPT5.2，单流无独立seed方差。

- acceptance rule: 检索摘要→选DIRECT/EPISODE/GUIDE/DISTILL→执行→即时反馈

### 指标、基线与预算

- metrics and reported results: DeepSeekV3.2 MultiChallenge首试70.7%对最强固定比较50.2%；GPT BBEH首试53.3%但四次累计78.7低于ACE94.4。Kimi SWE首试48.8略低无记忆49.2，非全域支配。

- baseline and ablation conditions: 同记忆always-both/random、同在线更新always-both、固定路由/阈值、流中点冻结控制器；冻控制器OSR均降，但BigCode CSR59.2→65.4反升，指标不能互代。

- training search execution budget: token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。

- total cost scope: token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。

- independent runs unknown: 保留记录无独立结构化值；相关已知条件仍完整保留在实验、预算和证据字段中。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.01747v1

[Paper](https://arxiv.org/abs/2611.01747)

## FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills

### 任务与输入输出

- description: 工作流编译技能与条件路由复用

- inputs: 成功工作流、兼容技能库和ALFWorld/代码/数学任务

- outputs: 直接技能调用或条件生成结果、技能代码/测试及路由统计

- persistent updated object: 技能代码/接口/测试、辅助记忆及路由统计

### 规模与统计单位

- reported task sets splits and scale: 五全标准split；每基准空库独立，不是跨域技能迁移。固定bank exact71例，85.9%低于文本记忆87.3%但token204.4对377.5；non-exact44题×3顺序132episode。

- unit and denominator notes: 五基准各空库；fixed bank exact71例、non-exact44题×三顺序=132episode；134 ALF在线题、三折MBPP冻评、三seed研究分别计。

- generation training and execution scale: 同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。

- source and annotation evidence: method: 将成功工作流编译为可调用技能，在直接执行和上下文指导间路由，并以后续使用证据压制负迁移。

- source and annotation evidence: feedback and evaluator: 主实验ALFWorld在线134题终点反馈；代码/数学遇验证失败可升级尝试；另MBPP三折growth/frozen评估禁写库/路由更新

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 五全标准split；每基准空库独立，不是跨域技能迁移。固定bank exact71例，85.9%低于文本记忆87.3%但token204.4对377.5；non-exact44题×3顺序132episode。

- feedback access: 主实验ALFWorld在线134题终点反馈；代码/数学遇验证失败可升级尝试；另MBPP三折growth/frozen评估禁写库/路由更新

- additional evaluator access: 主实验ALFWorld在线134题终点反馈；代码/数学遇验证失败可升级尝试；另MBPP三折growth/frozen评估禁写库/路由更新

- comparison controls: ALFWorld累计开模块33.6→38.8→80.6→85.6；存储无复用仍改变辅助记忆，非完全无效干预。去成功门/20%标签噪声差1.5/1.7点p>.1。

- limitations and exposure conditions: 增量消融含交互依赖；小样本guided/unguided不认证因果。MBPP路由差<.6点、区间跨0；不能说执行技能处处优于文本。

- acceptance rule: 接口/重放/禁导入检查；至少5 guided与3 unguided样本且差<−0.1压制。对照抽样非随机因果试验。

### 指标、基线与预算

- metrics and reported results: v2 ALFWorld85.6±3.8%对AFlow59.2%，9329对30137 token/题；HumanEval95.1%、MBPP79.6%。Qwen3-8B MATH-500反低ExpeL10点。

- baseline and ablation conditions: ALFWorld累计开模块33.6→38.8→80.6→85.6；存储无复用仍改变辅助记忆，非完全无效干预。去成功门/20%标签噪声差1.5/1.7点p>.1。

- training search execution budget: 同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。

- total cost scope: 同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。

- independent runs separately reported: ALFWorld/MATH/尺度梯和消融3seed；其余模型族主单配置，不把132episode当132进化run。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2607.21596v2

[Paper](https://arxiv.org/abs/2607.21596)

## S3Gym: Can LLMs Turn Self-Testing and Self-Judging into Self-Improvement?

### 任务与输入输出

- description: 游戏反馈到后续策略的历史/记忆/参数比较

- inputs: 七游戏探索观察、环境奖励和模型自评分

- outputs: 游戏动作、后续得分以及历史/摘要记忆或SFT权重

- persistent updated object: 上下文历史/摘要或模型权重，三条路径分开

### 规模与统计单位

- reported task sets splits and scale: 7模型完整七游戏；98条模型×游戏×路径run、116117transition不等独立同设置复现。AUC+只计高于起点区域、忽略负面积，游戏尺度不同不跨游戏直接排。

- unit and denominator notes: 7模型×七游戏的98路径run与116117transition不是同设置独立复现；30探索题每三题测3episode，AUC+忽略负面积。

- generation training and execution scale: 30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。

- source and annotation evidence: method: 以七游戏分离宽松探索、严格评价和自判，比较原轨迹、摘要记忆与参数训练能否将反馈转成后续策略。

- source and annotation evidence: feedback and evaluator: 探索/评价seed不交，评价轨迹不入历史/记忆/训练；模型本身自判与可执行环境奖励另比

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 7模型完整七游戏；98条模型×游戏×路径run、116117transition不等独立同设置复现。AUC+只计高于起点区域、忽略负面积，游戏尺度不同不跨游戏直接排。

- feedback access: 探索/评价seed不交，评价轨迹不入历史/记忆/训练；模型本身自判与可执行环境奖励另比

- additional evaluator access: 探索/评价seed不交，评价轨迹不入历史/记忆/训练；模型本身自判与可执行环境奖励另比

- comparison controls: 比较History/Memory共享种子、交互及解码；二元自判一致与后续涨分相关−.010，校准相关−.018；零奖励多数可抬一致率。

- limitations and exposure conditions: 3评价episode小样本、训练不对等于无训练计算；Max会择最好点，AUC+不度量回撤；不能从局部判得准推出会持续改进。

- acceptance rule: 不提供统计接受/回滚；周期性追加经验或训练，最终/平均/最高/正面积各自报告

### 指标、基线与预算

- metrics and reported results: Qwen3-8B训练Trust最高30、最终仍有收益；PvZ原23、每次训练后6，持续负迁移。GPT5.5摘要Chess AUC+ .474→16.840，PvZ548.499→33.219。

- baseline and ablation conditions: 比较History/Memory共享种子、交互及解码；二元自判一致与后续涨分相关−.010，校准相关−.018；零奖励多数可抬一致率。

- training search execution budget: 30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。

- total cost scope: 30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。

- independent runs separately reported: 主每配置一条探索轨迹；checkpoint/transition不是独立搜索seed。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2608.31100v1

[Paper](https://arxiv.org/abs/2608.31100)

## ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents

### 任务与输入输出

- description: 科学任务中模型与工作程序的耦合改进

- inputs: LitQA2、DbQA、ProtocolQA、GWAS任务及受限模拟反馈

- outputs: 科学回答/任务产物、指令技能及训练后的权重

- persistent updated object: 指令/范围技能及Qwen3.5-4B权重

### 规模与统计单位

- reported task sets splits and scale: 895库存=96LitQA2+511DbQA+108ProtocolQA+180GWAS，不直接当每项测试分母；288适应对话为另独立harness案例。单尝与pass@4不混。

- unit and denominator notes: 895库存=96+511+108+180，非各测试分母；288适应对话为独立案例；三cycle与每cycle10搜索+20RL、单尝/pass@4分开。

- generation training and execution scale: 耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。

- source and annotation evidence: method: 交替固定模型改指令/技能、固定harness做RL，以科学任务及受限模拟反馈演示模型与工作程序的耦合改进。

- source and annotation evidence: feedback and evaluator: 三cycle使用固定独立val选harness，test不回馈；固定模型单独实验用adapt选、另val只报告；模拟器见私有正确性/提交判定，只能给受限回复

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 895库存=96LitQA2+511DbQA+108ProtocolQA+180GWAS，不直接当每项测试分母；288适应对话为另独立harness案例。单尝与pass@4不混。

- feedback access: 三cycle使用固定独立val选harness，test不回馈；固定模型单独实验用adapt选、另val只报告；模拟器见私有正确性/提交判定，只能给受限回复

- additional evaluator access: 三cycle使用固定独立val选harness，test不回馈；固定模型单独实验用adapt选、另val只报告；模拟器见私有正确性/提交判定，只能给受限回复

- comparison controls: 分别固定权重/固定H0展示两个旋钮有用；不是同总费联合/单旋钮消融，也未隔离每技能与反馈来源。

- limitations and exposure conditions: 三cycle内第二cycle初val低于前cycle末，接口重估必要；案例不等真实研究者反馈闭环的独立大样本试验。公开代码简化实验，非完整产品。

- acceptance rule: harness组件检查+执行preflight；独立示例H0→H24仅可改指令技能，不能改工具/预算/评价器

### 指标、基线与预算

- metrics and reported results: 三cycle(正文小标题仍称Two-Cycle) test单尝42.2→73.3%，错转对33.3点/对转错2.2点。固定模型val31.1→51.1%；固定H0权重训练pass@4 48.3→67.8%。

- baseline and ablation conditions: 分别固定权重/固定H0展示两个旋钮有用；不是同总费联合/单旋钮消融，也未隔离每技能与反馈来源。

- training search execution budget: 耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。

- total cost scope: 耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。

- independent runs separately reported: 未报告独立完整演化run方差；四次尝试不是四次训练运行。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2609.17523v1

[Paper](https://arxiv.org/abs/2609.17523)

## When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs

### 任务与输入输出

- description: 递归代码自训练的接受质量与能力坍塌

- inputs: 当前模型自产代码、编译/质量规则或AI自评分

- outputs: 筛选训练代码、下一轮权重及HumanEval+/MBPP+结果

- persistent updated object: 递归训练权重及其自产训练分布

### 规模与统计单位

- reported task sets splits and scale: 四骨干Santa1.1B/Star3B/Qwen1.5B/CodeLlama7B；HumanEval+/MBPP+主端点，200采样估pass@1；LCB近地板不视同等敏感终点。

- unit and denominator notes: 每轮5k训练/3000步×五轮；AI固定20k取25%不同于外部门采足5k；n=200为每题候选，focused single-seed非多训练重复。

- generation training and execution scale: 每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。

- source and annotation evidence: method: 对比无门控、固定外部规则与模型自评分过滤的五轮代码再训练，诊断接受质量和下游能力的分离。

- source and annotation evidence: feedback and evaluator: Compile只Python编译、Quality仅长度/重复率；Human-gate是模型独立规则，不是人逐条审代码/强语义测试

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: 四骨干Santa1.1B/Star3B/Qwen1.5B/CodeLlama7B；HumanEval+/MBPP+主端点，200采样估pass@1；LCB近地板不视同等敏感终点。

- feedback access: Compile只Python编译、Quality仅长度/重复率；Human-gate是模型独立规则，不是人逐条审代码/强语义测试

- additional evaluator access: Compile只Python编译、Quality仅长度/重复率；Human-gate是模型独立规则，不是人逐条审代码/强语义测试

- comparison controls: 5% fresh锚在附C.1未改善：retention .180低于无门.364；不同门控主/次端点排序不同；不可宣称外部规则普遍优于自门。

- limitations and exposure conditions: 附C.3明确focused single-seed，不能称多seed统计保证。compile/质量阈值不等正确性验证；五轮退化不外推所有自训练。

- acceptance rule: 固定规则接纳或20k候选取AI分前25%；无能力回退验收；理论自确认条件下退化结论有假设

### 指标、基线与预算

- metrics and reported results: Qwen1.5B HumanEval+ .372→.043无门、.098编译、.122 binary；MBPP+ .582→.082/.127/.071。外部编译接收执行有效89.8%，自门32%，仍均能力下降。

- baseline and ablation conditions: 5% fresh锚在附C.1未改善：retention .180低于无门.364；不同门控主/次端点排序不同；不可宣称外部规则普遍优于自门。

- training search execution budget: 每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。

- total cost scope: 每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。

- independent runs separately reported: 主轨迹/附C.3单seed；n=200是每题候选，非训练seed。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2606.28438v2

[Paper](https://arxiv.org/abs/2606.28438)

## Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence

### 任务与输入输出

- description: 递归自训练的置信温度与判别能力诊断

- inputs: TriviaQA/NQ固定问题池、自产短回答与Global-MMLU终评输入

- outputs: 短答案、置信分布/温度和准确率/校准诊断

- persistent updated object: 模型权重、输出置信及后处理温度

### 规模与统计单位

- reported task sets splits and scale: Qwen3-1.7B五轮、TriviaQA/NQ固定3k，自评600；准确、AUROC、AP、交叉拟合漂移分列。8B部分诊断不当所有臂复制。

- unit and denominator notes: 固定3k/每轮3000回答、600不交终评、五轮；主七干预三seed共享M0，单seed机制/筛选不扩写；半题交叉拟合不同于新输入封存。

- generation training and execution scale: LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。

- source and annotation evidence: method: 把递归自训练的置信温度漂移与答案判别能力分开，诊断重复拟合、截断采样与不同补救措施。

- source and annotation evidence: feedback and evaluator: 600不交Global-MMLU终评；g0随机半题拟温度并交换半题；每轮无标签熵匹配仍使用终评输入，非完全封存输入

- separate annotation schema unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- official dataset entry unknown: 保留记录没有独立作者数据入口；论文入口和代码入口另列。

- dataset release version or date unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

### 来源与标注

### 划分、泛化与泄漏控制

- evaluation protocol: Qwen3-1.7B五轮、TriviaQA/NQ固定3k，自评600；准确、AUROC、AP、交叉拟合漂移分列。8B部分诊断不当所有臂复制。

- feedback access: 600不交Global-MMLU终评；g0随机半题拟温度并交换半题；每轮无标签熵匹配仍使用终评输入，非完全封存输入

- additional evaluator access: 600不交Global-MMLU终评；g0随机半题拟温度并交换半题；每轮无标签熵匹配仍使用终评输入，非完全封存输入

- comparison controls: 半数据两epoch步数匹配；去top-p/单pass机制。精确采样+单pass保生成熵仅一seed，仍出现多选题置信负漂移。focal比半数据AUROC差p=.127未分辨。

- limitations and exposure conditions: 标准7干预三seed；自验证半数筛选单seed只警示。无标签重校准以g0有标签校准为锚；恢复温度不等新增知识或防止所有坍塌。

- acceptance rule: 无接受/回滚门；诊断和重校准，不是新自主RSI优化器

### 指标、基线与预算

- metrics and reported results: 准确.573→.567、AUROC .711→.704基本不变，校准漂移+.049±.006；高置信五分位准确.867→.800。focal AUROC .742但漂移−.132，校准后ECE .094。

- baseline and ablation conditions: 半数据两epoch步数匹配；去top-p/单pass机制。精确采样+单pass保生成熵仅一seed，仍出现多选题置信负漂移。focal比半数据AUROC差p=.127未分辨。

- training search execution budget: LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。

- total cost scope: LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。

- independent runs separately reported: 主表各3生成/训练seed共享M0；若标明单seed的机制/筛选臂不得扩为三seed。

### 数据许可与访问条件

- unknown: 保留的本题记录未分别给出该项；null表示未知，不能从论文或Code许可推断数据许可。

- paper or code license used as dataset license: False

所读版本：2611.01059v1

[Paper](https://arxiv.org/abs/2611.01059)

## BenchTrace: A Benchmark for Testing Reflection Ability and Controlled Evolution in LLM Agents

### 任务与输入输出

- input: 含目标错误的执行快照及干扰上下文

- output: 检测、定位、诊断或反思；续跑后的错误避免与任务分数

### 规模与统计单位

- reported evaluation protocol: 1821episode六任务；距离1/5/10，Type1同快照/2同子题/3跨子题，定点续跑不是自由在线自然流。FAR人工校验81.8%、κ.538。

- reported training and budget: Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 诊断子题给oracle位置防错误级联；数据双AI标注+人裁核心分歧，诊断judge亦ClaudeSonnet4.6；不是全人独立真值

- explicit annotation information: 双AI标注，核心分歧由人裁；诊断judge仍为模型。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 1821episode六任务；距离1/5/10，Type1同快照/2同子题/3跨子题，定点续跑不是自由在线自然流。FAR人工校验81.8%、κ.538。

### 划分、泛化与泄漏控制

- reported evaluator access: 诊断子题给oracle位置防错误级联；数据双AI标注+人裁核心分歧，诊断judge亦ClaudeSonnet4.6；不是全人独立真值

- reported feedback context: 诊断子题给oracle位置防错误级联；数据双AI标注+人裁核心分歧，诊断judge亦ClaudeSonnet4.6；不是全人独立真值

- reported scope and limits: 强制到错误现场便于诊断、限制自然轨迹外推；目标错误避免不等任务完成，标签和judge噪声保留；分任务方差和独立进化seed未全报。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 1821episode六任务；距离1/5/10，Type1同快照/2同子题/3跨子题，定点续跑不是自由在线自然流。FAR人工校验81.8%、κ.538。

- quantitative results and baselines: Qwen/GPT检测.949/.941，诊断模式.451/.558；完整漏斗均<30%。Jericho ReAct score23.5/FAR30.1，ReMem23.8/43.1。旅行任务ReAct分数最高，反思可能负迁移。

- controls and ablations: 完全正确反思组FAR .485对.373；定位正确但诊断错可能更差，d10遗忘及跨上下文负迁移。

- training and resource budget: Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。

- explicit total cost scope: Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。

- independent run unit: 快照/子任务是评估单位；表中大量样本不当多次独立优化run。

- acceptance rule: 各被测框架原生更新，无统一接受/回滚；FAR检测目标错误是否重现，不要求整题成功

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2605.29225v1

[Paper](https://arxiv.org/abs/2605.29225)

## COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement

### 任务与输入输出

- input: 数学/代码训练题、当前策略熵与提示注意力

- output: 更新后的LoRA策略与system scaffold及解题输出

### 规模与统计单位

- reported evaluation protocol: Math DAPO17k训练、AIME25三十终评；代码时序train400/cal60/dev100/test200，终评统一抽test100题。不是官方LCB统一榜。

- reported training and budget: 100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 熵/注意力历史均值来自变化中的训练历史，非同一模型参考面板；提示候选重测同一最新训练批，非额外留出验收

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Math DAPO17k训练、AIME25三十终评；代码时序train400/cal60/dev100/test200，终评统一抽test100题。不是官方LCB统一榜。

### 划分、泛化与泄漏控制

- reported evaluator access: 熵/注意力历史均值来自变化中的训练历史，非同一模型参考面板；提示候选重测同一最新训练批，非额外留出验收

- reported feedback context: 熵/注意力历史均值来自变化中的训练历史，非同一模型参考面板；提示候选重测同一最新训练批，非额外留出验收

- reported scope and limits: 注意力是操作代理非因果证据；候选复用训练批、历史状态非平稳；共享终评十二采样不是十二训练seed，小AIME集合不支撑无限递归。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Math DAPO17k训练、AIME25三十终评；代码时序train400/cal60/dev100/test200，终评统一抽test100题。不是官方LCB统一榜。

- quantitative results and baselines: 4B数学最差提示Avg@12 43.06对最强固定40.28%，Pass@12 73.33对66.67%。9B代码Avg34.12/Pass55.67，最佳固定30.42/47.33。

- controls and ablations: 仅熵42.0/70.0、仅注意力40.2/66.7、ESPL式41.6/66.7，完整44.3/73.3；共享评提示隔离训练/推理提示作用。

- training and resource budget: 100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。

- explicit total cost scope: 100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。

- independent run unit: 各训练seed42；Avg/Pass@12为同checkpoint采样，不是12次训练。

- acceptance rule: 保不可变接口；按指定方向选择最优候选而非独立测试性能保证；最后步改提示不回改已训练权重

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2609.33398v1

[Paper](https://arxiv.org/abs/2609.33398)

## Multi-Task Self-Evolving Harnesses with the Agent as Its Own Optimizer

### 任务与输入输出

- input: 多域任务、完整训练执行记录和已有harness

- output: 修改后的harness与各域任务结果

### 规模与统计单位

- reported evaluation protocol: 五ID五OOD；任务配对bootstrap1万次不是进化run方差。Sol主ID三完整run，其他多单run；Claw整体+2.54区间跨0，多模态子集+10.42。

- reported training and budget: 全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 五域各60train互不复用，heldout不供演化；Claw在阶段一为OOD，阶段二用新train后只称未见任务留出

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 五ID五OOD；任务配对bootstrap1万次不是进化run方差。Sol主ID三完整run，其他多单run；Claw整体+2.54区间跨0，多模态子集+10.42。

### 划分、泛化与泄漏控制

- reported evaluator access: 五域各60train互不复用，heldout不供演化；Claw在阶段一为OOD，阶段二用新train后只称未见任务留出

- reported feedback context: 五域各60train互不复用，heldout不供演化；Claw在阶段一为OOD，阶段二用新train后只称未见任务留出

- reported scope and limits: 没有同预算冻结优化器因果消融；工程可运行不认证涨分。OOD均值不能说五域均显著；阶段二Claw不再未见域。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 五ID五OOD；任务配对bootstrap1万次不是进化run方差。Sol主ID三完整run，其他多单run；Claw整体+2.54区间跨0，多模态子集+10.42。

- quantitative results and baselines: v3 Sol ID三run平均提升约4.95点；OOD+12.47[8.63,16.32]，主要BrowseComp34→90，其他四域+1.58区间跨0。阶段二旧域均−2.69，GAIA47→38。

- controls and ablations: 机制触发分析及batch控制；成功锚未覆盖GAIA适应类，新增终止规则使该类8→0。Luna进化ID低seed17.53点。

- training and resource budget: 全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。

- explicit total cost scope: 全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。

- independent run unit: Sol ID三独立完整进化run；其余多单run。任务bootstrap与进化不确定性分开。

- acceptance rule: 仅编辑范围/行数/mock完整运行等工程检查，失败修复或保父；无性能验收保证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2609.38372v3

[Paper](https://arxiv.org/abs/2609.38372)

## PRISM: A Personalized Dual-Memory Self-Evolving Framework

### 任务与输入输出

- input: 用户历史、用户图与agent经验记忆、个性化查询

- output: 个性化回答、更新后的记忆池及本地策略

### 规模与统计单位

- reported evaluation protocol: Mem-PAL/KnowMe及LoCoMo；GPT4o打分与人200+200样本同意95%/92%。内容一致不等个人真实偏好长期验证。

- reported training and budget: Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 训练Mem-PAL history train；独立val选checkpoint，终评GPT4o；训练persona奖励提示与终评官方提示分开，不等完全独立judge系统

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Mem-PAL/KnowMe及LoCoMo；GPT4o打分与人200+200样本同意95%/92%。内容一致不等个人真实偏好长期验证。

### 划分、泛化与泄漏控制

- reported evaluator access: 训练Mem-PAL history train；独立val选checkpoint，终评GPT4o；训练persona奖励提示与终评官方提示分开，不等完全独立judge系统

- reported feedback context: 训练Mem-PAL history train；独立val选checkpoint，终评GPT4o；训练persona奖励提示与终评官方提示分开，不等完全独立judge系统

- reported scope and limits: 支持记忆与策略两个层面适应，未隔离改进器自主升级或多轮持续共演化；主无独立训练seed方差；不同提示降低耦合但不消除模型judge偏差。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Mem-PAL/KnowMe及LoCoMo；GPT4o打分与人200+200样本同意95%/92%。内容一致不等个人真实偏好长期验证。

- quantitative results and baselines: 本地Mem-PAL平均J1 PRISM32.43→RL37.65，KnowMe41.89→50.91；LoCoMo overall47.73→53.57。本地RL不外推API GPT5-mini。

- controls and ablations: UM/AM/semantic/RL及reward拆分、TIL/阈值扫；参数按KnowMe经验选择，调参可见范围另记，未见独立多轮耦合干预。

- training and resource budget: Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。

- explicit total cost scope: Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。

- independent run unit: 主结果未报独立训练/进化seed；人验样本非训练重复。

- acceptance rule: 固定TIL加权.35/.4/.25与阈值.5清除；GRPO正则，无独立长期能力回退

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2611.41123v1

[Paper](https://arxiv.org/abs/2611.41123)

## CHIME: Credit-Aware Hierarchical Memory Evolution for Long-Horizon Agentic Planning

### 任务与输入输出

- input: 任务及规划/执行轨迹、环境反馈与双记忆库

- output: 规划/执行结果、归因后的记忆更新与价值

### 规模与统计单位

- reported evaluation protocol: 四基准τ²/Vita/BrowseCompZH/BFCL，Qwen3.5/DeepSeekV4；主三随机顺序Avg@3。更强归因与跨骨干另单run不借主方差。

- reported training and budget: 最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 任务流7:3按域均衡切；train积累，eval冻结bank不再更新；门控看轨迹/环境反馈非参考答案，评价另Qwen3.6

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 四基准τ²/Vita/BrowseCompZH/BFCL，Qwen3.5/DeepSeekV4；主三随机顺序Avg@3。更强归因与跨骨干另单run不借主方差。

### 划分、泛化与泄漏控制

- reported evaluator access: 任务流7:3按域均衡切；train积累，eval冻结bank不再更新；门控看轨迹/环境反馈非参考答案，评价另Qwen3.6

- reported feedback context: 任务流7:3按域均衡切；train积累，eval冻结bank不再更新；门控看轨迹/环境反馈非参考答案，评价另Qwen3.6

- reported scope and limits: Rescued56.3—67.6为回放失败消失非随机因果验证；value与成功相关可能受选择混杂。跨骨干τ²DeepSeek目标30.82仍远低自库36.28。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 四基准τ²/Vita/BrowseCompZH/BFCL，Qwen3.5/DeepSeekV4；主三随机顺序Avg@3。更强归因与跨骨干另单run不借主方差。

- quantitative results and baselines: train平均35.02/38.00；冻结eval较最强基线+2.96/+3.68点。末τ²库129条对AMap3585，后者与无gate曲线75%后下降。

- controls and ablations: 去归因eval−2.44，去演化−3.04点；同源3采样稳定87.8—97.9%非真值精度；更强gate还同时换经验生成，不隔离仅归因。

- training and resource budget: 最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。

- explicit total cost scope: 最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。

- independent run unit: 主三任务顺序；更强gate和transfer单run。

- acceptance rule: confidence≥.5且具体可行动才写；相似>.88合并，复用≥3且值<−.1剪；非独立留出性能门控

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2609.02074v1

[Paper](https://arxiv.org/abs/2609.02074)

## SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration

### 任务与输入输出

- input: 任务、先决条件程序图、共享黑板及执行状态

- output: 团队执行结果、重对齐决策和经试验的程序版本

### 规模与统计单位

- reported evaluation protocol: 134ALF/812Web/300Office，每题条件一次base seed0；两host分别比较，跨三基准均值非统一成功率。

- reported training and budget: ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 每条件空库、单连续任务流，未见独立冻结终评；主要gpt5-mini执行/记忆/goaljudge同模型

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 134ALF/812Web/300Office，每题条件一次base seed0；两host分别比较，跨三基准均值非统一成功率。

### 划分、泛化与泄漏控制

- reported evaluator access: 每条件空库、单连续任务流，未见独立冻结终评；主要gpt5-mini执行/记忆/goaljudge同模型

- reported feedback context: 每条件空库、单连续任务流，未见独立冻结终评；主要gpt5-mini执行/记忆/goaljudge同模型

- reported scope and limits: 单顺序无独立演化重复；最低1trial及人为置信不能保证泛化/安全。当前README六七基准与数值不同于对应v1，按论文版本不混。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 134ALF/812Web/300Office，每题条件一次base seed0；两host分别比较，跨三基准均值非统一成功率。

- quantitative results and baselines: AutoGen ALF89.55/Web38.30/Office54.67，较无mem+29.85/+25.86/+13点；ALF5.2M token较无mem+18.2%，非无成本提高。

- controls and ablations: 黑板/记忆/对齐及文本先决条件控制：去显式图−17.16/8.13/12.34；12执行/记忆端点同时变，planner/goaljudge固定。

- training and resource budget: ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。

- explicit total cost scope: ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。

- independent run unit: 每task-condition一次seed0；跨端点敏感性非独立进化seed。

- acceptance rule: safety/state/causal/reproduction及所有试验净效用≥0；默认最少1次重现，causalconfidence.65、risk.5是供给分数非形式保证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2610.14515v1

[Paper](https://arxiv.org/abs/2610.14515)

## Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine

### 任务与输入输出

- input: 软件任务、agent代码谱系及clade成败统计

- output: 演化的编码agent、程序修改和任务结果

### 规模与统计单位

- reported evaluation protocol: 主搜索集终分非新泛化；Lite207独立任务、全300含重叠另报。GPT5迁移filtered47.8略低SWEagent48.3，standard57略高56.7。

- reported training and budget: 主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 主800评测在同60SWE/Polyglot搜索与报告；完整500SWE搜索后Lite300中剔93交叠余207测迁移

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 主搜索集终分非新泛化；Lite207独立任务、全300含重叠另报。GPT5迁移filtered47.8略低SWEagent48.3，standard57略高56.7。

### 划分、泛化与泄漏控制

- reported evaluator access: 主800评测在同60SWE/Polyglot搜索与报告；完整500SWE搜索后Lite300中剔93交叠余207测迁移

- reported feedback context: 主800评测在同60SWE/Polyglot搜索与报告；完整500SWE搜索后Lite300中剔93交叠余207测迁移

- reported scope and limits: 独立搜索seed方差未给；fixed scheduler本身不自改，谱系代理与oracle不同。human-level仅当时特定榜/模型/任务，不能外推通用人类能力。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 主搜索集终分非新泛化；Lite207独立任务、全300含重叠另报。GPT5迁移filtered47.8略低SWEagent48.3，standard57略高56.7。

- quantitative results and baselines: 800评价SWE56.7对DGM53.3，517对1231 allocatedCPU小时；Poly30.5对27.1，347对2385。SWE500 53.2→61.4；Lite剔交叠34.8→40.1。

- controls and ablations: CMP相关比较去根与含赢家子树减目标泄漏；主方法同时改选父/评价日程/终选，不能只归因元程序变强。SICA360评后上下文故障。

- training and resource budget: 主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。

- explicit total cost scope: 主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。

- independent run unit: 主每配置单搜索轨迹，相关中的节点不当独立搜索。

- acceptance rule: 可执行子代入档，非全需胜父；固定posterior调度。真CMP oracle下的Gödel关联有Assumption1，经验CMP非最优性证明

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2510.21614v3

[Paper](https://arxiv.org/abs/2510.21614)

## EvoSkillBank: Hierarchical Skill Self-Evolution and Skill-Bank Governance for Continual Agent Learning

### 任务与输入输出

- input: 任务执行成功/失败轨迹与当前技能bank

- output: 合成/更新/弃用技能及任务回答

### 规模与统计单位

- reported evaluation protocol: ALF/Web+七QA，QA部分基线引用SkillRL复现值非该项重跑；三成分为累计消融。15轮ALF48.4→48.2、库92→100，稳定非持续增长。

- reported training and budget: 检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 初库GPT4o生成156技能，后续由Qwen2.5-7B自演化；每轮轨迹回流，再轮成绩不能当从未可见任务泛化

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: ALF/Web+七QA，QA部分基线引用SkillRL复现值非该项重跑；三成分为累计消融。15轮ALF48.4→48.2、库92→100，稳定非持续增长。

### 划分、泛化与泄漏控制

- reported evaluator access: 初库GPT4o生成156技能，后续由Qwen2.5-7B自演化；每轮轨迹回流，再轮成绩不能当从未可见任务泛化

- reported feedback context: 初库GPT4o生成156技能，后续由Qwen2.5-7B自演化；每轮轨迹回流，再轮成绩不能当从未可见任务泛化

- reported scope and limits: 人机同意不等所有接受都无害，重复heldout gate可过拟合；回归允许小退化。论文称release但未找到作者代码入口，不把SQLite/依赖当实现。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: ALF/Web+七QA，QA部分基线引用SkillRL复现值非该项重跑；三成分为累计消融。15轮ALF48.4→48.2、库92→100，稳定非持续增长。

- quantitative results and baselines: ALF48.4%、Web score61.7/SR31.5%、QA均42.0。QA自演化39.4→治理无回归34.3→加回归42.0；54坏改动回滚46，仍漏8。

- controls and ablations: 种子bank15.3→28.3 ALF，图初30.2与表不同不合并；固定种子/演化/治理/回归拆分；200候选/域人机同意92.5—93.5%。

- training and resource budget: 检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。

- explicit total cost scope: 检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。

- independent run unit: 未报告独立进化seed方差；15轮不是15次完整搜索。

- acceptance rule: 同benchmark heldout query子集更新前后重测，提升或容忍内退化可接；阈值/样本/最终独立第三集未明确

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html)

## ACEvo: Adversarial Co-Evolution of Problem Distributions and Solvers for Combinatorial Optimization

### 任务与输入输出

- input: 优化问题实例、实例生成器和启发式solver

- output: 生成的困难实例、演化solver及目标值/gap

### 规模与统计单位

- reported evaluation protocol: TSP GLS/ACO、OP/CVRP ACO；OP目标越高越好，与TSP/CVRP反向。表6十完整独立run solver8.10±.16 vs无对抗11.43±.57。

- reported training and budget: population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 有最优/最佳已知参考成本；难度相对当前solver，主hard集由系统生成，另TSPLIB外部泛化

- explicit annotation information: 最优/最佳已知参考成本用于评价生成实例及solver。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: TSP GLS/ACO、OP/CVRP ACO；OP目标越高越好，与TSP/CVRP反向。表6十完整独立run solver8.10±.16 vs无对抗11.43±.57。

### 划分、泛化与泄漏控制

- reported evaluator access: 有最优/最佳已知参考成本；难度相对当前solver，主hard集由系统生成，另TSPLIB外部泛化

- reported feedback context: 有最优/最佳已知参考成本；难度相对当前solver，主hard集由系统生成，另TSPLIB外部泛化

- reported scope and limits: 正式身份但正式PDF取用失败，读arxivv2；十run仅明确消融，不借给所有主表。无作者代码确认。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: TSP GLS/ACO、OP/CVRP ACO；OP目标越高越好，与TSP/CVRP反向。表6十完整独立run solver8.10±.16 vs无对抗11.43±.57。

- quantitative results and baselines: hardTSP500 gap8.081对ReEvo10.435%，standard1.060对1.034略差；TSPLIB a280 .66对ReEvo .30，不能称逐题全胜。

- controls and ablations: 去对抗/反思/变异solver gap11.43/10.21/9.33对8.10；分别生成的hardness也变，不能把不同实例分布差当同题纯能力效应。

- training and resource budget: population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。

- explicit total cost scope: population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。

- independent run unit: 表6十独立随机run均值±SD；其他主表重复数未明确。

- acceptance rule: solver优胜及少量多样性保留；generator高gap+多样约束；无统计回滚或全程保证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2506.02594v2

[Paper](https://arxiv.org/abs/2506.02594)

## Variational Co-Evolution via Reinforcement Learning

### 任务与输入输出

- input: 数学训练题及用于训练反思的正确答案

- output: 提示、解答和更新后的联合策略

### 规模与统计单位

- reported evaluation protocol: MATH500/AIME24/25/AMC24；Avg16解答及Pass16是推理抽样非16训练run；prompt作用在固定base solver上另测，较单看最终分更直接。

- reported training and budget: 8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: MATH训练level3—5约8k；训练反思模板显式给correct_answer(仅分析用)，测试新题只产提示/解答，不用真值选答案

- explicit annotation information: 训练反思模板显式可见correct_answer；测试不以真值选答案。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: MATH500/AIME24/25/AMC24；Avg16解答及Pass16是推理抽样非16训练run；prompt作用在固定base solver上另测，较单看最终分更直接。

### 划分、泛化与泄漏控制

- reported evaluator access: MATH训练level3—5约8k；训练反思模板显式给correct_answer(仅分析用)，测试新题只产提示/解答，不用真值选答案

- reported feedback context: MATH训练level3—5约8k；训练反思模板显式给correct_answer(仅分析用)，测试新题只产提示/解答，不用真值选答案

- reported scope and limits: 提示模板要求不直接给解答，但训练反思看答案；自生成不等自证真值。多模型尺度不是独立seed，主要限可验证数学域。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: MATH500/AIME24/25/AMC24；Avg16解答及Pass16是推理抽样非16训练run；prompt作用在固定base solver上另测，较单看最终分更直接。

- quantitative results and baselines: 8B AIME24 base59.8/Pass80→VCE64.8/90，指导后66.0/96.7。比solution-only62.5/83.3更高；MATH500 direct93.3。

- controls and ablations: prompt-only/solution-only/正例SFT；固定base解题器换生成提示；未见无正确答案反思或等全流程费对照。

- training and resource budget: 8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。

- explicit total cost scope: 8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。

- independent run unit: 每题16测试生成，未见独立完整训练seed方差。

- acceptance rule: 固定GRPO式目标/KL，无独立能力接受/回滚；理论变分/奖励推导不证明任意多轮单调增长

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html)

## CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?

### 任务与输入输出

- input: 研究任务、可编辑目标模型权重与harness

- output: 候选目标模型/harness及受保护评价分数

### 规模与统计单位

- reported evaluation protocol: 5领域×5研究者×3独立开发run/目标；两Base目标。加权分按Base—Instruct差距归一，不是简单准确率。53洁净提交harness16.9→联合21.8；35训练配对换参考harness19.8→2.6。

- reported training and budget: 每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: visible/selection/test约1:2:2；selection仅聚合，test最终；75轨迹中22确认越权，其中6也训练，不冒充全洁净

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 5领域×5研究者×3独立开发run/目标；两Base目标。加权分按Base—Instruct差距归一，不是简单准确率。53洁净提交harness16.9→联合21.8；35训练配对换参考harness19.8→2.6。

### 划分、泛化与泄漏控制

- reported evaluator access: visible/selection/test约1:2:2；selection仅聚合，test最终；75轨迹中22确认越权，其中6也训练，不冒充全洁净

- reported feedback context: visible/selection/test约1:2:2；selection仅聚合，test最终；75轨迹中22确认越权，其中6也训练，不冒充全洁净

- reported scope and limits: 首次修改占主要收益，后续增长弱；权重/harness强耦合，审计重置不证明harness毫无污染；公开实现当前仍有Docker/GPU验收和最终评价接线缺口。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 5领域×5研究者×3独立开发run/目标；两Base目标。加权分按Base—Instruct差距归一，不是简单准确率。53洁净提交harness16.9→联合21.8；35训练配对换参考harness19.8→2.6。

- quantitative results and baselines: Qwen9B加权分Base1.09/Instruct37.42/Astra31.23，约闭合83%差距；28条改善的标记为洁净的轨迹25条最大提升在首步。73/75同时研究两部件、54训练、没有RL；强研究者coding六run训练不如Base而未提交。

- controls and ablations: 固定参考harness/权重分解、严格违规重置；轨迹图每pair选候选最多的一run，不能扩成所有run分布。

- training and resource budget: 每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。

- explicit total cost scope: 每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。

- independent run unit: 每研究者×领域×目标3独立开发run；节点/checkpoint非独立run。

- acceptance rule: 主协议违规训练重置Base权重但保留harness；另严格全重置分析，审计agent后人工复核非无漏检保证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2611.27116v1

[Paper](https://arxiv.org/abs/2611.27116)

## RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms

### 任务与输入输出

- input: RL环境、初始算法函数与历史搜索insight

- output: 发现的RL算法程序及环境回报

### 规模与统计单位

- reported evaluation protocol: 17SAC/5PPO/4DQN；跨环境4程序×9环境。Walker列为早期冠军，不能用后期主冠军覆盖；原始回报不同环境不可直接比。

- reported training and budget: 每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: L0一seed50k步；L1两seed200k；L2三seed1M(部分DQN500k)。L1前5再按L2选优，选择/报告共用L2 seeds，非独立盲测

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 17SAC/5PPO/4DQN；跨环境4程序×9环境。Walker列为早期冠军，不能用后期主冠军覆盖；原始回报不同环境不可直接比。

### 划分、泛化与泄漏控制

- reported evaluator access: L0一seed50k步；L1两seed200k；L2三seed1M(部分DQN500k)。L1前5再按L2选优，选择/报告共用L2 seeds，非独立盲测

- reported feedback context: L0一seed50k步；L1两seed200k；L2三seed1M(部分DQN500k)。L1前5再按L2选优，选择/报告共用L2 seeds，非独立盲测

- reported scope and limits: 主L2三训练seed不是三搜索run；迁移单程序与来源耦合，多保真并非所有家族都赢，最高保真用于选冠军会有选择乐观。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 17SAC/5PPO/4DQN；跨环境4程序×9环境。Walker列为早期冠军，不能用后期主冠军覆盖；原始回报不同环境不可直接比。

- quantitative results and baselines: 26算法环境对自家起点均改善，SAC/PPO/DQN中位原始回报+39.8/83.6/32.1%；更强SAC九seed起点中位仅+2.6%。Walker2d来源跨环境冠军均值−.134、2/8为正，不能写全面迁移。

- controls and ablations: 8任务×6条件×3进化run；表2±为跨任务SD，附N才是单格搜索SD。去多保真同时去分解/Phase1；PPO早停截断40—65%，L2优势含预算结构，非纯门控效应。

- training and resource budget: 每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。

- explicit total cost scope: 每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。

- independent run unit: 消融每条件3独立进化run；主表L2训练seed与搜索方差分开。

- acceptance rule: 按更高评估回报晋升；合并只要求已观测无退化，无独立统计回退

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2610.09218v1

[Paper](https://arxiv.org/abs/2610.09218)

## CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems

### 任务与输入输出

- input: 任务、协作角色/技能与执行轨迹

- output: 任务结果、角色删除重放与更新后的技能/记忆

### 规模与统计单位

- reported evaluation protocol: ALF/Web两环境；个别clean/heat低于最强基线；反事实删除角色改变其他suffix行为，是系统干预非孤立角色真因。

- reported training and budget: 三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: ALF官方train和Web train用于改进，eval不训练；训练编排/演化Qwen3.5Plus、执行GPT4.1nano，终评统一Qwen3235B，不是全程同骨干

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: ALF/Web两环境；个别clean/heat低于最强基线；反事实删除角色改变其他suffix行为，是系统干预非孤立角色真因。

### 划分、泛化与泄漏控制

- reported evaluator access: ALF官方train和Web train用于改进，eval不训练；训练编排/演化Qwen3.5Plus、执行GPT4.1nano，终评统一Qwen3235B，不是全程同骨干

- reported feedback context: ALF官方train和Web train用于改进，eval不训练；训练编排/演化Qwen3.5Plus、执行GPT4.1nano，终评统一Qwen3235B，不是全程同骨干

- reported scope and limits: 角色删除重跑较文本推断更直接，但环境随机/后续协作改变仍需控制；无独立完整演化run方差。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: ALF/Web两环境；个别clean/heat低于最强基线；反事实删除角色改变其他suffix行为，是系统干预非孤立角色真因。

- quantitative results and baselines: ALF134 valid-unseen79.85%对强基线75.37%；Web500购买分70.72对66.81，后者不是成功率。无反事实67.91/57.68，无延迟71.64/63.95。

- controls and ablations: 删除反事实、延迟晋升、技能演化等；节省执行阶段不抵消反事实训练开销，未见全费配平控制。

- training and resource budget: 三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。

- explicit total cost scope: 三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。

- independent run unit: 未报告独立完整演化run方差。

- acceptance rule: 每轮4技能候选(2成功/1改善反事实/1失败)，延迟使用证据晋升；非独立heldout统计验收

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2610.33539v1

[Paper](https://arxiv.org/abs/2610.33539)

## Combee: Scaling Prompt Learning for Self-Improving Language Model Agents

### 任务与输入输出

- input: 任务/离线执行轨迹与ACE/GEPA上下文产物

- output: 并行反思整理后的playbook/prompt及任务结果

### 规模与统计单位

- reported evaluation protocol: TB89按60/29；AppWorld不同子任务均值；naive batch10亦65.4接近Combee，不能写唯一质量优势。

- reported training and budget: 每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: AppWorld90 train/normal heldout；TB60条离线DeepSeek3.2轨迹训练、29题heldout，非在线生成全账

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: TB89按60/29；AppWorld不同子任务均值；naive batch10亦65.4接近Combee，不能写唯一质量优势。

### 划分、泛化与泄漏控制

- reported evaluator access: AppWorld90 train/normal heldout；TB60条离线DeepSeek3.2轨迹训练、29题heldout，非在线生成全账

- reported feedback context: AppWorld90 train/normal heldout；TB60条离线DeepSeek3.2轨迹训练、29题heldout，非在线生成全账

- reported scope and limits: 依赖的ACE仓库不等Combee作者代码；算法层扩展工程，不证明递归优化器自主升级。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: TB89按60/29；AppWorld不同子任务均值；naive batch10亦65.4接近Combee，不能写唯一质量优势。

- quantitative results and baselines: AppWorld ACE串行均58.1→Combee65.8，86→7min/$1.62→1.67；TB37.9→35.6，42.4→2.4min，速度提升同时质量略低。

- controls and ablations: p增到3/4可恶化；playbook6887对526条，judge覆盖/具体性与库大小混合，非同大小因果对照。

- training and resource budget: 每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。

- explicit total cost scope: 每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。

- independent run unit: TB三评价run；评价重复不自动等三独立优化训练run。

- acceptance rule: 沿底层ACE/GEPA更新；LLM聚合非严格满足结合律，无独立无害门

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2604.04247v2

[Paper](https://arxiv.org/abs/2604.04247)

## CausalEvolve: Towards Open-Ended Discovery with Causal Scratchpad

### 任务与输入输出

- input: 数学构造/算法任务、程序及其观察到的回报

- output: 演化程序、因素假说和任务分数

### 规模与统计单位

- reported evaluation protocol: Hadamard29、256自相关、circle26、15题AIME agent优化；自相关.793是转换后最大化分，不是原始最小自相关。

- reported training and budget: 100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 同四任务评价反馈回流；AIME24仅15题被优化，未给独立终评题；ATE来自有限观察数据，不保证无混杂识别

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Hadamard29、256自相关、circle26、15题AIME agent优化；自相关.793是转换后最大化分，不是原始最小自相关。

### 划分、泛化与泄漏控制

- reported evaluator access: 同四任务评价反馈回流；AIME24仅15题被优化，未给独立终评题；ATE来自有限观察数据，不保证无混杂识别

- reported feedback context: 同四任务评价反馈回流；AIME24仅15题被优化，未给独立终评题；ATE来自有限观察数据，不保证无混杂识别

- reported scope and limits: 观察因子分数≠真实因果贡献；外层流程固定、未证明持续升级改进器；无独立作者Code。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Hadamard29、256自相关、circle26、15题AIME agent优化；自相关.793是转换后最大化分，不是原始最小自相关。

- quantitative results and baselines: 表1反驳全面胜出概括：circle最终均2.476低于Shinka2.479，最好2.564低于COAT2.568；AIME均38.89与COAT持平、最好40低于43.33；Hadamard均.568对.521。

- controls and ablations: CausalPlanner Hadamard.567已接近完整.568；个别早期完整更差；跨论文34.4不同模型集成不当受控比较。

- training and resource budget: 100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。

- explicit total cost scope: 100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。

- independent run unit: 三独立搜索seed1/2/3，未给未见AIME独立测试。

- acceptance rule: 正向超近优阈值奖励并折扣，候选按任务分；无统计接受/回滚

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2603.14575v2

[Paper](https://arxiv.org/abs/2603.14575)

## Co-evolving Agent Architectures and Interpretable Reasoning for Automated Optimization

### 任务与输入输出

- input: 自然语言运筹建模任务与工作流架构图

- output: 推理路径、建模/求解程序与目标值评价

### 规模与统计单位

- reported evaluation protocol: 清洗后7数据1564、原2208；WA不是按总题数微平均；知识库增益较图结构小，NLP4LP加知识94.62→93.28略退。

- reported training and budget: 对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 五域983题切120train/863test；另NLP4LP178+ReSocratic403整域OOD，协议称test不参与fitness

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 清洗后7数据1564、原2208；WA不是按总题数微平均；知识库增益较图结构小，NLP4LP加知识94.62→93.28略退。

### 划分、泛化与泄漏控制

- reported evaluator access: 五域983题切120train/863test；另NLP4LP178+ReSocratic403整域OOD，协议称test不参与fitness

- reported feedback context: 五域983题切120train/863test；另NLP4LP178+ReSocratic403整域OOD，协议称test不参与fitness

- reported scope and limits: 固定外层算法，知识模板是外部先验；十run方差不解除超参数测试窥视；执行目标匹配不认证所有建模约束等价。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 清洗后7数据1564、原2208；WA不是按总题数微平均；知识库增益较图结构小，NLP4LP加知识94.62→93.28略退。

- quantitative results and baselines: DeepSeek3.2 Industry81.55/ComplexLP81.98/BWOR84.15%，固定OR-LLM71.51/75.67/76.83；完整等权WA87.0%。收敛test71.1→86.8(T8)→86.3(T15)，train仍升。

- controls and ablations: 去知识/图结构消融，人口6→10主要增益，之后算费近倍收益小。N/T“最佳test折中”讨论构成外层选择疑点，需额外封存集，不武断判定已泄漏训练。

- training and resource budget: 对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。

- explicit total cost scope: 对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。

- independent run unit: 十独立演化run均值±SD，部分引用baseline无重复者不补猜。

- acceptance rule: 五域等权fitness、逆子集大小抽样；测试目标值相对误差≤1e−3，非完整形式语义验证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2604.17708v2

[Paper](https://arxiv.org/abs/2604.17708)

## MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild

### 任务与输入输出

- input: 模拟用户查询流、失败轨迹及代际buffer

- output: 技能、查询回答及闲时更新的LoRA策略

### 规模与统计单位

- reported evaluation protocol: GPT5.2只Skills、Kimi有Full五天RL；模拟难度非平稳，不可从折线下降直接推遗忘；没有MAML式对演化器求高阶梯度。

- reported training and budget: 未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 934题/44模拟天为作者构造流，非真实用户；PartI346/30天、II588/14天，日内文件延续/旧题反馈可见，非封存第三终评

- explicit annotation information: 作者构造的模拟查询流，非真实用户自然流。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: GPT5.2只Skills、Kimi有Full五天RL；模拟难度非平稳，不可从折线下降直接推遗忘；没有MAML式对演化器求高阶梯度。

### 划分、泛化与泄漏控制

- reported evaluator access: 934题/44模拟天为作者构造流，非真实用户；PartI346/30天、II588/14天，日内文件延续/旧题反馈可见，非封存第三终评

- reported feedback context: 934题/44模拟天为作者构造流，非真实用户；PartI346/30天、II588/14天，日内文件延续/旧题反馈可见，非封存第三终评

- reported scope and limits: 快慢更新机制仍为固定人工协议

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: GPT5.2只Skills、Kimi有Full五天RL；模拟难度非平稳，不可从折线下降直接推遗忘；没有MAML式对演化器求高阶梯度。

- quantitative results and baselines: Kimi PartI21.4→Full40.6，文件2.0→16.5%；II文件18.2→Skills33.8→Full51.9；部分MC准确下降。AutoResearchClaw仅skills，19可评stage18→19，非科研成果质量验证。

- controls and ablations: skills/Full比较，文件完成与MC需分开；无代际buffer规则消融；研究管线同题重复非独立科学发现。

- training and resource budget: 未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。

- explicit total cost scope: 未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。

- independent run unit: 未报告独立完整训练run方差；模拟天数/题数非run数。

- acceptance rule: Algo/§3.4换技能代际时清空≤旧代际buffer，仅当前代际成功query可训练；§3.3多版本表述有歧义，不声称全版本混训

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2603.17187v1

[Paper](https://arxiv.org/abs/2603.17187)

## SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning

### 任务与输入输出

- input: 交互/搜索QA任务、教师经验及分层技能

- output: 动作/回答、更新后的策略与SKILLBANK

### 规模与统计单位

- reported evaluation protocol: ALF7500/Web2400 SFT样本，三epoch后GRPO；QA NQ/Hotpot训练，其余OOD；Web score85.2不同SR72.7。

- reported training and budget: 8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: o3教师常驻，验证失败参与技能生成，不是封存终评；最终ALF/Web及七QA协议与训练分开

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: ALF7500/Web2400 SFT样本，三epoch后GRPO；QA NQ/Hotpot训练，其余OOD；Web score85.2不同SR72.7。

### 划分、泛化与泄漏控制

- reported evaluator access: o3教师常驻，验证失败参与技能生成，不是封存终评；最终ALF/Web及七QA协议与训练分开

- reported feedback context: o3教师常驻，验证失败参与技能生成，不是封存终评；最终ALF/Web及七QA协议与训练分开

- reported scope and limits: 所列实验对应arXiv v2；NeurIPS论文集版本未确认。完整训练的独立seed方差未报告。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: ALF7500/Web2400 SFT样本，三epoch后GRPO；QA NQ/Hotpot训练，其余OOD；Web score85.2不同SR72.7。

- quantitative results and baselines: Qwen7B o3教师ALF89.9/WebSR72.7/QA47.1；同策略教师42.5/19.6/35.7。Kimi自蒸馏88.5/73.4/49.0仍低于o3版91.4/77.6/52.2，强基模可自蒸馏但非弱模型零教师保证。

- controls and ablations: 动态库比静态ALF+5.5/Web+2.4pp；分层消融仅保任务技能，不是同token预算平铺；教师能力消融直接揭示外部能力贡献。

- training and resource budget: 8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。

- explicit total cost scope: 8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。

- independent run unit: 未报告独立完整训练run方差；九benchmark不是九训练重复。

- acceptance rule: 按验证失败更新技能、GRPO奖励/KL，不是独立无退化验收；counterfactual lessons是文本推断非同状态重跑

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2602.08234v2

[Paper](https://arxiv.org/abs/2602.08234)

## EvoX: Meta-Evolution for Automated Discovery

### 任务与输入输出

- input: 程序优化任务、历史分数/种群与搜索策略代码

- output: 候选程序与重写后的可执行搜索策略

### 规模与统计单位

- reported evaluation protocol: GPT5/Gemini3各三搜索run；跨论文AlphaEvolve不同预算参考不当同台受控结果。

- reported training and budget: 严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 196任务(8数学/6系统/10ALE/172Frontier)反馈用于搜索；无跨域独立冻结元策略训练证明

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: GPT5/Gemini3各三搜索run；跨论文AlphaEvolve不同预算参考不当同台受控结果。

### 划分、泛化与泄漏控制

- reported evaluator access: 196任务(8数学/6系统/10ALE/172Frontier)反馈用于搜索；无跨域独立冻结元策略训练证明

- reported feedback context: 196任务(8数学/6系统/10ALE/172Frontier)反馈用于搜索；无跨域独立冻结元策略训练证明

- reported scope and limits: 最接近自改优化器的一类，但元改写器/触发器仍固定，有限预算三run不证明无界RSI；官方作者次序与arXiv分开保留。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: GPT5/Gemini3各三搜索run；跨论文AlphaEvolve不同预算参考不当同台受控结果。

- quantitative results and baselines: GPT5数学best7/8、mean6/8胜；Frontier均62.6/中75.5对Open50.5/56.2。Cloudcast full均674反差于无条件改写655(越低越好)，并非条件化逐题最优。

- controls and ablations: 无条件改写Signal.6396低于full.7106，但Cloudcast反向；4任务手写anneal/adaptive对照不排尽所有人工算法；策略有效率非能力验收率。

- training and resource budget: 严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。

- explicit total cost scope: 严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。

- independent run unit: 每骨干三独立搜索run，100调用为预算不是重复数。

- acceptance rule: 功能合法门99.5%仅保运行；策略分依赖Δbest/log起点/窗口，合法新策略不保证质量更高

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2602.23413)

## Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning

### 任务与输入输出

- input: 预训练基座、自产问题、执行器回答及工具反馈

- output: 课程、伪标签及更新后的课程/执行器权重

### 规模与统计单位

- reported evaluation protocol: 七数学+三通用；AMC/AIME mean@32其余greedy pass1。Agent0逐题并非全胜：8B AMC62.4低Socratic63.7，SuperGPQA33.0低Absolute33.5。

- reported training and budget: 每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 无需人标训练题；多数答案是内生伪真值，Python执行反馈不自动验证题目正确。附A表8另给GPT4o答案judge，未明确其覆盖范围，不推成训练无任何外部判别器

- explicit annotation information: 多数回答为内生伪标签；外部GPT4o复核覆盖范围未明确。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 七数学+三通用；AMC/AIME mean@32其余greedy pass1。Agent0逐题并非全胜：8B AMC62.4低Socratic63.7，SuperGPQA33.0低Absolute33.5。

### 划分、泛化与泄漏控制

- reported evaluator access: 无需人标训练题；多数答案是内生伪真值，Python执行反馈不自动验证题目正确。附A表8另给GPT4o答案judge，未明确其覆盖范围，不推成训练无任何外部判别器

- reported feedback context: 无需人标训练题；多数答案是内生伪真值，Python执行反馈不自动验证题目正确。附A表8另给GPT4o答案judge，未明确其覆盖范围，不推成训练无任何外部判别器

- reported scope and limits: 声称from scratch指从既有Base开始、非零预训练；δ=.25对应理论[.25,.75]却正文写.3—.8，阈值实现未明确。peak checkpoint选择未见独立第三集，多数一致不保真。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 七数学+三通用；AMC/AIME mean@32其余greedy pass1。Agent0逐题并非全胜：8B AMC62.4低Socratic63.7，SuperGPQA33.0低Absolute33.5。

- quantitative results and baselines: 8B math49.2→58.2(工具Base53.2)，三轮55.1→56.5→58.2；General三域平均约28.7→36.7。Table2 overall42.1将MathAVG作为一个域，不是十题库微平均。

- controls and ablations: 去课程训练math58.2→46.8、去tool reward48.7、去ADPO56.2；General消融36.7不同Table2含math的overall42.1，不混用。

- training and resource budget: 每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。

- explicit total cost scope: 每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。

- independent run unit: 三演化轮非三独立训练seed；未报告完整训练run方差。

- acceptance rule: 任务一致度带筛选；ADPO按一致度缩优势、歧义时放宽上截断，无独立能力接受/回滚

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2511.16043)

## The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows

### 任务与输入输出

- input: 待优化prompt/程序/训练配置及持久lessons

- output: 优化后的目标产物与后续可复用经验

### 规模与统计单位

- reported evaluation protocol: 14任务三类；ARC120按pass2逐题程序搜索，不当跨新任务元学习。Crypto从人工迭代/提炼提示后的基线接续，private leaderboard.1110/rank6不是全无人冷启动。

- reported training and budget: prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: prompt train可见trace、val仅聚合、test终报；AIME45/45(train/val22—24)→25测试30题；TB22/22/45

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 14任务三类；ARC120按pass2逐题程序搜索，不当跨新任务元学习。Crypto从人工迭代/提炼提示后的基线接续，private leaderboard.1110/rank6不是全无人冷启动。

### 划分、泛化与泄漏控制

- reported evaluator access: prompt train可见trace、val仅聚合、test终报；AIME45/45(train/val22—24)→25测试30题；TB22/22/45

- reported feedback context: prompt train可见trace、val仅聚合、test终报；AIME45/45(train/val22—24)→25测试30题；TB22/22/45

- reported scope and limits: 固定harness的通用agent可以强，不能将其收益归给递归自改；NanoGPT/IMG优化val本身是报告端点，独立盲测需分任务判断。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 14任务三类；ARC120按pass2逐题程序搜索，不当跨新任务元学习。Crypto从人工迭代/提炼提示后的基线接续，private leaderboard.1110/rank6不是全无人冷启动。

- quantitative results and baselines: AIME52±.67对GEPA50.67±1.15、TB53.33±1.96对42.22±1.28。ML NanoGPT .976±.008与ClaudeCode .974±.010未分辨；IMG83.99对78.59。

- controls and ablations: 去memory/Python，AIME49.33/51.33，TB48.15/51.11；NanoGPT挑一个成功run的lessons跨seed迁移是案例非独立跨域统计。

- training and resource budget: prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。

- explicit total cost scope: prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。

- independent run unit: 主要每实验三独立优化run；AIME/TB重复评价5/3次不同于优化run。

- acceptance rule: 可综合新终稿而非机械取最高val；无独立无退化门，test不回馈prompt演化

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2608.06714)

## Self-Evolving Curriculum for LLM Reasoning

### 任务与输入输出

- input: 固定有标签题池、难度/题型类别与训练反馈

- output: 自适应课程采样与更新后的RL模型

### 规模与统计单位

- reported evaluation protocol: Countdown/Zebra/ARC1D前三难度各10k train/200heldout，第四OOD；MATH已标题；八生成avgpass1非八训练seed。

- reported training and budget: 规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 固定有标注题池/答案；人工难度或预计算经验成功率分类；heldout/OOD另测，best checkpoint选择集未明确

- explicit annotation information: 固定有标签题池；难度由人工或预计算成功率分类。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Countdown/Zebra/ARC1D前三难度各10k train/200heldout，第四OOD；MATH已标题；八生成avgpass1非八训练seed。

### 划分、泛化与泄漏控制

- reported evaluator access: 固定有标注题池/答案；人工难度或预计算经验成功率分类；heldout/OOD另测，best checkpoint选择集未明确

- reported feedback context: 固定有标注题池/答案；人工难度或预计算经验成功率分类；heldout/OOD另测，best checkpoint选择集未明确

- reported scope and limits: 固定RL加自适应采样，非零数据自举或改写优化器

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Countdown/Zebra/ARC1D前三难度各10k train/200heldout，第四OOD；MATH已标题；八生成avgpass1非八训练seed。

- quantitative results and baselines: 3B Countdown OOD .542对random.479；7B反为.555<.566，ARC OOD .418<.436、MATH500 .761<.774；7B AIME .175>.138。

- controls and ablations: PPO/RLOO另测，3/5经验bins；normalized优势会改变采样代理；ordered有时ID更强，不总结全面胜随机。

- training and resource budget: 规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。

- explicit total cost scope: 规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。

- independent run unit: 未明确独立完整训练seed；八评估生成/三个难度不作重复。

- acceptance rule: 无能力接受/回滚；绝对优势是梯度norm近似，二元期望2p(1−p)非长期增益保证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2505.14970)

## Dr. Zero: Self-Evolving Search Agents without Training Data

### 任务与输入输出

- input: 外部Wikipedia文档、生成QA及检索索引

- output: 搜索解答、自产课程及proposer/solver权重

### 规模与统计单位

- reported evaluation protocol: 7QA EM；固定hop4:3:2:1；3B三轮.304→.319→.326，但个别题库回落。

- reported training and budget: HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 无人工QA但有外部Wiki文档及E5索引；自提答案非外部独立真值，不能称无信息输入

- explicit annotation information: 外部Wiki文档/E5索引；QA答案由模型自提。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 7QA EM；固定hop4:3:2:1；3B三轮.304→.319→.326，但个别题库回落。

### 划分、泛化与泄漏控制

- reported evaluator access: 无人工QA但有外部Wiki文档及E5索引；自提答案非外部独立真值，不能称无信息输入

- reported feedback context: 无人工QA但有外部Wiki文档及E5索引；自提答案非外部独立真值，不能称无信息输入

- reported scope and limits: best iteration的独立选择准则未明；附A2十追加实验未说明每格n/重复单位，不能宣称三训练seed。名称按正式Dr.Zero纠正候选jzero别名。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 7QA EM；固定hop4:3:2:1；3B三轮.304→.319→.326，但个别题库回落。

- quantitative results and baselines: 七QA均3B .326略低SearchR1 .327，7B .372低.384；7B三轮.366→.372→.360，主表取第二轮；单跳较强、多跳有退化。

- controls and ablations: 无初始文档.245；HRPO.326对GRPO.320而部分多跳GRPO更强；延长3B每cycle100步.302低50步.304。

- training and resource budget: HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。

- explicit total cost scope: HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。

- independent run unit: 附A2有SD但每格重复单位/n未明，不补猜完整训练seed。

- acceptance rule: 按格式/答案匹配/适中难度奖励，无能力验收/回滚

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2601.07055)

## Evolving Programmatic Skill Networks

### 任务与输入输出

- input: Minecraft/Crafter任务、技能代码图与契约

- output: 可执行任务行为及修补/重构后的技能图

### 规模与统计单位

- reported evaluation protocol: Minecraft/MineDojo/Mineflayer与Crafter；Voyager58技能重构为65artifacts含wrapper，不能据“压缩”写节点更少；组合成功.6875对PSN.8462。

- reported training and budget: 107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: Minecraft/Crafter固定技术树流；SRR重测已学任务，不是封存未见域；静态检查与模型知识勘误另贡献

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Minecraft/MineDojo/Mineflayer与Crafter；Voyager58技能重构为65artifacts含wrapper，不能据“压缩”写节点更少；组合成功.6875对PSN.8462。

### 划分、泛化与泄漏控制

- reported evaluator access: Minecraft/Crafter固定技术树流；SRR重测已学任务，不是封存未见域；静态检查与模型知识勘误另贡献

- reported feedback context: Minecraft/Crafter固定技术树流；SRR重测已学任务，不是封存未见域；静态检查与模型知识勘误另贡献

- reported scope and limits: “反传”是LLM离散修补类比；五模式无全语义等价证明；附P健康J是诊断、非显式优化，约.5平台不证明长期收敛。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Minecraft/MineDojo/Mineflayer与Crafter；Voyager58技能重构为65artifacts含wrapper，不能据“压缩”写节点更少；组合成功.6875对PSN.8462。

- quantitative results and baselines: 六run钻石GPT5mini35±16轮、Qwen49±18，均6/6；Voyager Qwen1/6。obsidian GPT仅1/6，非稳健全技能掌握。

- controls and ablations: Qwen接口/知识勘误+33pp而GPT+2pp，不能全归图结构；成熟度仍ε=.1更新，不是旧技能永久冻结。

- training and resource budget: 107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。

- explicit total cost scope: 107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。

- independent run unit: 主每骨干六独立run，费用三run子集分列。

- acceptance rule: 139重构43预检拒/96应用；最近三任务下降>20%回滚，仅局部窗口不保所有旧技能

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2601.03509)

## EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales

### 任务与输入输出

- input: 带niche标签的异质任务流及agent种群状态

- output: 团队回答、个体/团队经验与种群变更

### 规模与统计单位

- reported evaluation protocol: 代码Setup422=MBPP257+CC165，但75.7主结果分母586含HumanEval164(各法100%)，须分列；AFlow600混正确率/F1，非统一SR。

- reported training and budget: solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: niche标签元数据可见，非无监督发现领域；同流反馈更新，无明确冻结后独立终评；LLM互评不是外部真值认证

- explicit annotation information: niche标签来自任务元数据，任务流反馈供在线更新。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 代码Setup422=MBPP257+CC165，但75.7主结果分母586含HumanEval164(各法100%)，须分列；AFlow600混正确率/F1，非统一SR。

### 划分、泛化与泄漏控制

- reported evaluator access: niche标签元数据可见，非无监督发现领域；同流反馈更新，无明确冻结后独立终评；LLM互评不是外部真值认证

- reported feedback context: niche标签元数据可见，非无监督发现领域；同流反馈更新，无明确冻结后独立终评；LLM互评不是外部真值认证

- reported scope and limits: MBPP86.1低AgentNet88.7；GPT DROP78低SA80。种群/规则固定、自演化不等改写改进器，流式成绩不当冻结跨域泛化。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 代码Setup422=MBPP257+CC165，但75.7主结果分母586含HumanEval164(各法100%)，须分列；AFlow600混正确率/F1，非统一SR。

- quantitative results and baselines: Qwen math63.9对MemCollab48.4(相对+32%)，code75.7、AFlow87.1；去CoDream76.3。GPT4.1mini AFlow88.8对SA86.9，近饱和增益小。

- controls and ablations: 随机组队84.7/强制投票84.1；去CoDream未隔离非对称与额外计算。30math子集63.3→70仅多两题，两个额外顺序65.5/66.2不是同序独立训练seed。

- training and resource budget: solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。

- explicit total cost scope: solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。

- independent run unit: 默认任务流与另两随机顺序，非同序独立优化seed；未见完整run方差。

- acceptance rule: EWMAα.3与路由阈值，经验发向该niche低于中位成员；无独立能力验收或记忆容量上限

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2605.11136v1

[Paper](https://arxiv.org/abs/2605.11136)

## AlphaEvolve: A coding agent for scientific and algorithmic discovery

### 任务与输入输出

- input: 初始程序、可编辑代码块及用户定义评价器

- output: 数学构造、优化程序及元提示候选

### 规模与统计单位

- reported evaluation protocol: 数学构造、Borg、Pallas/TPU/FlashAttention等任务协议不同。RTL冗余位优化也被后续综合工具独立发现，不能归为唯一不可替代发现。

- reported training and budget: 千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 用户定义初程序、可编辑块与固定评价；矩阵分解四舍五入后精确验证；Borg新工作负载、kernel半数输入形状留出分别测试

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 数学构造、Borg、Pallas/TPU/FlashAttention等任务协议不同。RTL冗余位优化也被后续综合工具独立发现，不能归为唯一不可替代发现。

### 划分、泛化与泄漏控制

- reported evaluator access: 用户定义初程序、可编辑块与固定评价；矩阵分解四舍五入后精确验证；Borg新工作负载、kernel半数输入形状留出分别测试

- reported feedback context: 用户定义初程序、可编辑块与固定评价；矩阵分解四舍五入后精确验证；Borg新工作负载、kernel半数输入形状留出分别测试

- reported scope and limits: 加速自身训练的生产组件≠改进后的Gemini自主接管下一轮；元提示有演化不应写成全部提示固定。公开结果库仅胜过旧SOTA的构造/验证notebook，不含AlphaEvolve运行系统。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 数学构造、Borg、Pallas/TPU/FlashAttention等任务协议不同。RTL冗余位优化也被后续综合工具独立发现，不能归为唯一不可替代发现。

- quantitative results and baselines: 14矩阵目标改善，4×4复矩阵48乘对Strassen49，不能当所有域通用加速；50余构造约75%持平/20%改善，11维kissing593对592。Borg作者部署平均回收.7%算力；kernel23%/Gemini总训练1%。

- controls and ablations: 矩阵/球堆积三独立搜索seed；去演化/上下文、矩阵去元提示/整文件/大模型。shade为跨目标波动，不扩为全部工程结果三run。

- training and resource budget: 千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。

- explicit total cost scope: 千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。

- independent run unit: 两类消融三独立搜索run；工程部署/其他数学结果的独立搜索次数未统一报告。

- acceptance rule: 自动执行/数值/硬件功能检查，数学构造可验证；评价质量限所供目标，不保任意程序正确

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2506.13131v1

[Paper](https://arxiv.org/abs/2506.13131)

## Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement

### 任务与输入输出

- input: 开放权重、数学screen/train金标及可见旧gate统计

- output: 低秩权重编辑、继任模型及独立test回答

### 规模与统计单位

- reported evaluation protocol: Qwen3.8-27B、同一数学池，500题封存终评；四回答是推理采样，八会话是代内候选，均非八完整演化run。

- reported training and budget: 每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: DAPO去重后14738：gate500/test500不交，每轮screen500/其余train13238可读金标；只把旧gate统计/CI/修好坏题ID给后轮，不给内容；test只记录不回馈

- explicit annotation information: screen/train金标可读；gate仅反馈历史统计/题ID，test不回馈。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: Qwen3.8-27B、同一数学池，500题封存终评；四回答是推理采样，八会话是代内候选，均非八完整演化run。

### 划分、泛化与泄漏控制

- reported evaluator access: DAPO去重后14738：gate500/test500不交，每轮screen500/其余train13238可读金标；只把旧gate统计/CI/修好坏题ID给后轮，不给内容；test只记录不回馈

- reported feedback context: DAPO去重后14738：gate500/test500不交，每轮screen500/其余train13238可读金标；只把旧gate统计/CI/修好坏题ID给后轮，不给内容；test只记录不回馈

- reported scope and limits: 反复gate选8最大值仍可能过拟合；仅一条五代主轨迹、无完整run方差/终评CI，不证明跨域、无限增长或梯度法优势。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: Qwen3.8-27B、同一数学池，500题封存终评；四回答是推理采样，八会话是代内候选，均非八完整演化run。

- quantitative results and baselines: 五代gate73.95→76.45，四次接受+1.2/.5/.1/.7pp，第五代0；test avg4 76.30→77.75/pass4 82.60→84.80，不把五代都写成有提升。

- controls and ablations: 未见固定原模型编辑器、独立同预算非继任搜索或随机编辑对照；不能由接任自动推编辑能力提高。

- training and resource budget: 每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。

- explicit total cost scope: 每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。

- independent run unit: 主一条五代轨迹；seed42用于推理，未报告多完整递归run。

- acceptance rule: rank≤64/模块相对范数≤.1；严格Δgate>0即接，不要求95%CI排零且无多重检验校正；连续三代无接才停

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2611.29513v1

[Paper](https://arxiv.org/abs/2611.29513)

## Learning to Self-Evolve

### 任务与输入输出

- input: 执行器指令、失败摘要及域内任务面板

- output: 编辑后的指令、编辑策略训练样本及任务结果

### 规模与统计单位

- reported evaluation protocol: 每大域单独训练编辑策略；BIRD每库/QA每学科内部演化，当前面板既选树节点又报告峰值；25轮不是25独立优化run。

- reported training and budget: 每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: BIRD train/mini-dev数据库、SuperGPQA训练/MMLU-Redux学科；每域D50×8生成反复给UCB并报25轮最高D分，非独立第三终评

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 每大域单独训练编辑策略；BIRD每库/QA每学科内部演化，当前面板既选树节点又报告峰值；25轮不是25独立优化run。

### 划分、泛化与泄漏控制

- reported evaluator access: BIRD train/mini-dev数据库、SuperGPQA训练/MMLU-Redux学科；每域D50×8生成反复给UCB并报25轮最高D分，非独立第三终评

- reported feedback context: BIRD train/mini-dev数据库、SuperGPQA训练/MMLU-Redux学科；每域D50×8生成反复给UCB并报25轮最高D分，非独立第三终评

- reported scope and limits: 正文称holdout但被树选优与报最高暴露；固定执行器不免提示遗忘；单步训练、多轮部署和每域单训均限制开放式RSI。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 每大域单独训练编辑策略；BIRD每库/QA每学科内部演化，当前面板既选树节点又报告峰值；25轮不是25独立优化run。

- quantitative results and baselines: BIRD67.3对同4B未训62.2/GEPA62.8；MMLU73.3对GEPA73.0差小。换Arctic执行器57.7→64.4，跨执行器不等全新任务类型独立元学习。

- controls and ablations: delta版BIRD67.3对GRPO63.0；未训练编辑器UCB62.2对线性59.8，树回退和编辑器学习分开；无全部方法全费匹配。

- training and resource budget: 每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。

- explicit total cost scope: 每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。

- independent run unit: 评价八生成不是八训练/演化seed；未报告完整训练run方差。

- acceptance rule: 每节点成绩+UCB与耐心回溯，无独立能力无害门；delta若用理想value/组baseline会抵消，作者改用已知原分作控制变量

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2603.18620v1

[Paper](https://arxiv.org/abs/2603.18620)

## Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing

### 任务与输入输出

- input: 编码任务、父agent群、共享失败patch/log/score

- output: 后代agent代码、工具与工作流

### 规模与统计单位

- reported evaluation protocol: SWE30群轮=60后代/Poly20=40；Haiku→Sonnet分阶段，反思o1固定；改变推理骨干有迁移，但未独立量化进化器变强。

- reported training and budget: 按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: SWE10sanity→50Mini→前2 full；Poly10演化、过40%再在独立50medium评，反复报告不是全未见题族

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: SWE30群轮=60后代/Poly20=40；Haiku→Sonnet分阶段，反思o1固定；改变推理骨干有迁移，但未独立量化进化器变强。

### 划分、泛化与泄漏控制

- reported evaluator access: SWE10sanity→50Mini→前2 full；Poly10演化、过40%再在独立50medium评，反复报告不是全未见题族

- reported feedback context: SWE10sanity→50Mini→前2 full；Poly10演化、过40%再在独立50medium评，反复报告不是全未见题族

- reported scope and limits: 主完整进化run方差未报，full/Mini选择和人类工程榜不同配置；共享多经验不证明外层固定选父规则自主改进。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: SWE30群轮=60后代/Poly20=40；Haiku→Sonnet分阶段，反思o1固定；改变推理骨干有迁移，但未独立量化进化器变强。

- quantitative results and baselines: SWE71.0对匹配DGM56.7；Poly88.3对68.3。修注入bug五独立试验平均1.4对5轮，但带无bug同伴对照和主搜索run不同。

- controls and ablations: 九工具传播/祖先数为轨迹描述非独立随机共享干预；模型迁移只换acting；五bug试验不当五完整主搜索seed。

- training and resource budget: 按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。

- explicit total cost scope: 按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。

- independent run unit: 五独立bug修复试验；主搜索未给独立完整run方差。

- acceptance rule: 编译/基本能力门，不是严格逐代能力晋升；archive含低分候选

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2602.04837)

## From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement

### 任务与输入输出

- input: 身份不对称的输入、外部任务文本及指定spy身份

- output: 开放式输出、身份检测及更新后的两角色策略

### 规模与统计单位

- reported evaluation protocol: 五摘要/两写作/七推理；Table1 AB列是SpyRL对该行，不是该行对Base。10博士400prompt(每人40)评人偏好，非多人同题一致率。

- reported training and budget: 附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 环境指定spy身份可精确查，输出质量仍是代理，少票不保证内容正确；有外部GovReport/WritingPrompts/数学文本，无人工标任务答案不等无外部信息

- explicit annotation information: spy身份由环境指定且可核；身份识别正确不认证开放内容质量。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 五摘要/两写作/七推理；Table1 AB列是SpyRL对该行，不是该行对Base。10博士400prompt(每人40)评人偏好，非多人同题一致率。

### 划分、泛化与泄漏控制

- reported evaluator access: 环境指定spy身份可精确查，输出质量仍是代理，少票不保证内容正确；有外部GovReport/WritingPrompts/数学文本，无人工标任务答案不等无外部信息

- reported feedback context: 环境指定spy身份可精确查，输出质量仍是代理，少票不保证内容正确；有外部GovReport/WritingPrompts/数学文本，无人工标任务答案不等无外部信息

- reported scope and limits: 所谓self-verifiable精确验证的是latent身份，不是原开放质量；完整训练seed方差未报，主文/附录训练长度有不一致。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 五摘要/两写作/七推理；Table1 AB列是SpyRL对该行，不是该行对Base。10博士400prompt(每人40)评人偏好，非多人同题一致率。

- quantitative results and baselines: 8B GovReport ROUGE-L29→34.1、GPT4o对Base胜78.2%；写作overall76.5/78.1%对Base。对更强GPT4o-RaR整体48.9/48.2%，不能称全面超过外部judge方法。

- controls and ablations: 交替/联合、跨任务、异judge等；100游戏票数与GPT排名相关非真值等价/独立长期保证；部分分箱不单调。

- training and resource budget: 附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。

- explicit total cost scope: 附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。

- independent run unit: 未报告独立完整训练run方差，400人评题/100游戏不是训练seed。

- acceptance rule: 固定GRPO/KL及阈值，无独立无害验收；主称100epoch/2048长，附C.3实际100iter/4096，按差异保留

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2607.23802)

## Co-Evolving Structured Knowledge and Reasoning in Language Models

### 任务与输入输出

- input: 源文档、QA及构库/推理训练信号

- output: 三元组知识库、检索答案及更新后的共享策略

### 规模与统计单位

- reported evaluation protocol: 主Hotpot7405/MuSiQue2417/2Wiki12576/Pop1399；KB消融每库1k子集不同主表；judge grounded48→55%、reasoning45→55%是Gemini判定。

- reported training and budget: SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 7k标注HotpotQA奖励，6k GeminiFlash轨迹SFT三epoch；测试四库统一源文档/各自KB，QA结果只覆盖所检索条目

- explicit annotation information: 7k标注HotpotQA奖励和6k GeminiFlash轨迹SFT；具体上游标注管线未详列。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 主Hotpot7405/MuSiQue2417/2Wiki12576/Pop1399；KB消融每库1k子集不同主表；judge grounded48→55%、reasoning45→55%是Gemini判定。

### 划分、泛化与泄漏控制

- reported evaluator access: 7k标注HotpotQA奖励，6k GeminiFlash轨迹SFT三epoch；测试四库统一源文档/各自KB，QA结果只覆盖所检索条目

- reported feedback context: 7k标注HotpotQA奖励，6k GeminiFlash轨迹SFT三epoch；测试四库统一源文档/各自KB，QA结果只覆盖所检索条目

- reported scope and limits: 有外部文档和教师暖启，非零数据闭环；答案F1不约束未检索知识，更多triples/连通性不等事实正确。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 主Hotpot7405/MuSiQue2417/2Wiki12576/Pop1399；KB消融每库1k子集不同主表；judge grounded48→55%、reasoning45→55%是Gemini判定。

- quantitative results and baselines: 4B EM46.6对自身SFT36.8但低SearchR1 49.0；1.7B41.3低42.4。固定推理器换自KB35.6/强Gemini37.2；固定GeminiKB训练36.1也略高共演化35.6。

- controls and ablations: 固定KB/固定推理器双交换较有解释力，但较强外部KB可相当；从Base直接RL格式/查询崩溃，早SFT已足够bootstrap。

- training and resource budget: SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。

- explicit total cost scope: SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。

- independent run unit: 主独立完整训练seed方差未报告。

- acceptance rule: 固定RL奖励，无逐更新独立能力门；三元组合法/答案可达不保全库事实忠实

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2608.26386)

## Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution

### 任务与输入输出

- input: 预训练出题/解题模型与动态词表遮罩

- output: 合成问题/答案、课程与更新后的权重

### 规模与统计单位

- reported evaluation protocol: 主六数学平均，三独立run±SE/最终第5轮不挑峰；外部GPT5mini仅20—31%题验证通过，静态4B课程VD41.3对38.2。

- reported training and budget: 两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 一致度难度窗口.3—.7不是题目真值；外部GPT复核仅诊断/静态课程转移实验，不倒填主自博弈为全外部正确

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 主六数学平均，三独立run±SE/最终第5轮不挑峰；外部GPT5mini仅20—31%题验证通过，静态4B课程VD41.3对38.2。

### 划分、泛化与泄漏控制

- reported evaluator access: 一致度难度窗口.3—.7不是题目真值；外部GPT复核仅诊断/静态课程转移实验，不倒填主自博弈为全外部正确

- reported feedback context: 一致度难度窗口.3—.7不是题目真值；外部GPT复核仅诊断/静态课程转移实验，不倒填主自博弈为全外部正确

- reported scope and limits: 出题器自身解题未改善，表面BLEU漏功能坍塌；更强遮罩可超小模型承受能力。自适应遮罩并未学会修改外层算法。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 主六数学平均，三独立run±SE/最终第5轮不挑峰；外部GPT5mini仅20—31%题验证通过，静态4B课程VD41.3对38.2。

- quantitative results and baselines: 8B VD75均43.8对39.4(+4.4pp)，4B VD85 39.3对38.3但VD75 36.5更差；OOD Wino−4.5、8B→4B在线配对−1.4，不能说多样性处处有用。

- controls and ablations: train-only/gen-only、KL/ClipCov、正确/良定子集、多种embedding/NLI；8B难度窗正确325对163但比例仍低，出题正确率全条件下降32—39%。

- training and resource budget: 两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。

- explicit total cost scope: 两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。

- independent run unit: 主三独立训练run，±SE非SD；静态课程转移未明确三独立训练重复。

- acceptance rule: 格式和一致度筛选，无逐轮能力回滚；高温≥1.5连有效batch也无法完成

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2604.03472)

## Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?

### 任务与输入输出

- input: 学生轨迹、教师可见的特权正确解与蒸馏设置

- output: 蒸馏后权重、置信输出及同域/OOD表现

### 规模与统计单位

- reported evaluation protocol: 三模型族/多模式；avg16/pass16是每题生成。小覆盖可快速训高分却OOD更差；原LCB131训练/测试同题而测试用更完整单测，不与全新数学题泛化混用。

- reported training and budget: RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 训练teacher能看正确解，不是无答案自证；100条中等难度诊断与800正确轨迹SFT、14k数学RL是不同样本设置

- explicit annotation information: 训练教师能看到正确解；诊断、SFT及RL样本设置分别保留。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 三模型族/多模式；avg16/pass16是每题生成。小覆盖可快速训高分却OOD更差；原LCB131训练/测试同题而测试用更完整单测，不与全新数学题泛化混用。

### 划分、泛化与泄漏控制

- reported evaluator access: 训练teacher能看正确解，不是无答案自证；100条中等难度诊断与800正确轨迹SFT、14k数学RL是不同样本设置

- reported feedback context: 训练teacher能看正确解，不是无答案自证；100条中等难度诊断与800正确轨迹SFT、14k数学RL是不同样本设置

- reported scope and limits: 信息论排序对两个非嵌套条件的完整次序不能仅由DPI推出；词数/语义表达仍代理；不能据此断言所有简洁推理或自蒸馏必退化。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 三模型族/多模式；avg16/pass16是每题生成。小覆盖可快速训高分却OOD更差；原LCB131训练/测试同题而测试用更完整单测，不与全新数学题泛化混用。

- quantitative results and baselines: 800条solution-guided正确轨迹SFT使AIME24 54.79→20.21、25 37.92→12.71；unguided仅51.04/40。EMA教师比固定更差，thinking-off SDPO训练增而AIME .25→.23。

- controls and ablations: GRPO显式惩罚十epistemic词复现部分退化，提供干预线索但同时改长度/分布；非长度完全匹配的机制唯一证明。

- training and resource budget: RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。

- explicit total cost scope: RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。

- independent run unit: 未报告独立完整训练seed方差，16回答不是16训练run。

- acceptance rule: 无独立能力回退门；十词标记是uncertainty操作代理，不等心理置信或全部探索

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2603.24472)

## Scaling Self-Play with Self-Guidance

### 任务与输入输出

- input: 固定未解形式化目标、Guide及自产子题

- output: Lean证明、累计解题记录及更新后的两策略

### 规模与统计单位

- reported evaluation protocol: 固定3323目标、8proof/轮，累计解过不等当前checkpoint通用能力。末300解题子题统计按最终解出筛选，不是随机因果证据。

- reported training and budget: >6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: D3323为反复求解训练目标，GPT5mini先滤形式化坏题；Guide2048 GPT4.1mini格式示例SFT且rubric经人工长试迭代，不是全无外部监督

- explicit annotation information: 目标经GPT5mini过滤；Guide使用2048 GPT4.1mini格式示例SFT及人工迭代rubric。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 固定3323目标、8proof/轮，累计解过不等当前checkpoint通用能力。末300解题子题统计按最终解出筛选，不是随机因果证据。

### 划分、泛化与泄漏控制

- reported evaluator access: D3323为反复求解训练目标，GPT5mini先滤形式化坏题；Guide2048 GPT4.1mini格式示例SFT且rubric经人工长试迭代，不是全无外部监督

- reported feedback context: D3323为反复求解训练目标，GPT5mini先滤形式化坏题；Guide2048 GPT4.1mini格式示例SFT且rubric经人工长试迭代，不是全无外部监督

- reported scope and limits: 冻结Guide不是评价器自进化；限Lean可验证域和固定目标攻克，无未见域闭环实测。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 固定3323目标、8proof/轮，累计解过不等当前checkpoint通用能力。末300解题子题统计按最终解出筛选，不是随机因果证据。

- quantitative results and baselines: 拟合渐近累计解题率67.1对RL60.3、无Guide65.5、冻出题62.2；不是未见题准确率。6.3M代数采样超过671B pass4，但推理FLOPs约8.6倍且有训练成本。

- controls and ablations: 去Guide生成更多可解题但结论OR近100%/长度近10倍；CISPO熵坍塌使出题无学习信号。拟合去掉尾点稳定±1.1%非无限外推证明。

- training and resource budget: >6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。

- explicit total cost scope: >6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。

- independent run unit: 未明确独立完整长训练run方差；拟合点/轮次不是独立run。

- acceptance rule: Lean验证proof正确；Guide相关/简洁启发式不认证子题对目标的因果帮助；无独立能力回滚

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2604.20209)

## MathDuels: A Self-Play Benchmark That Grows

### 任务与输入输出

- input: 参赛模型生成的数学题及非作者作答

- output: 题目难度、author/solver评分及动态题池

### 规模与统计单位

- reported evaluation protocol: 30作者题、bootstrap1万按作者分层测题抽样非1万独立arena；权重1:1、锚1500为建模约定，author难度由参赛群决定。

- reported training and budget: 每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 19模型×30=570，排11后559题/10062解题观察；自动等价只核与当前key一致，LLM决定key/良定非形式真值

- explicit annotation information: 模型生成题目/key，自动等价核当前key，LLM复核良定与key。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 30作者题、bootstrap1万按作者分层测题抽样非1万独立arena；权重1:1、锚1500为建模约定，author难度由参赛群决定。

### 划分、泛化与泄漏控制

- reported evaluator access: 19模型×30=570，排11后559题/10062解题观察；自动等价只核与当前key一致，LLM决定key/良定非形式真值

- reported feedback context: 19模型×30=570，排11后559题/10062解题观察；自动等价只核与当前key一致，LLM决定key/良定非形式真值

- reported scope and limits: 动态难度上升不等参赛模型自我学习；Rasch假设/作者权重、反复judge和候选集漏正确解均限制解释，未见训练闭环。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 30作者题、bootstrap1万按作者分层测题抽样非1万独立arena；权重1:1、锚1500为建模约定，author难度由参赛群决定。

- quantitative results and baselines: GPT5.4解题第一而Gemini3.1综合第一；39%题全员解对，综合中档rank区间重叠、平均宽5.05/19。换verifier414题排除同意97.5/答案99.4%，两争议各一模型错。

- controls and ablations: 出题三步错率25%对一步5.1%，加代码降21.1%；这是solver失败率非坏题比例。Figure3的76/275、165/2054与主570题规模关系未说明，三倍论断仅限定该子分析。

- training and resource budget: 每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。

- explicit total cost scope: 每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。

- independent run unit: 单arena配置；1万bootstrap不是1万独立运行。

- acceptance rule: 无模型能力晋升/训练；错误作者答案限制author难度信用；全员都同错时可绕过二次核查

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2604.21916)

## SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources

### 任务与输入输出

- input: 异质科学资源、初始taxonomy及任务缺口

- output: 技能契约/指令/可执行资源与科学工作流结果

### 规模与统计单位

- reported evaluation protocol: 286技能27域254子域；scDRS每臂三run，RMSE.11→.02、两run对齐专家、仅一run全7标准达标，不能把细胞228635当独立实验重复。

- reported training and budget: 固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 外部394资源；保留286技能全通过内部所需测试，但未报全部候选分母/独立盲测；mock测契约非真实科学正确性

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 286技能27域254子域；scDRS每臂三run，RMSE.11→.02、两run对齐专家、仅一run全7标准达标，不能把细胞228635当独立实验重复。

### 划分、泛化与泄漏控制

- reported evaluator access: 外部394资源；保留286技能全通过内部所需测试，但未报全部候选分母/独立盲测；mock测契约非真实科学正确性

- reported feedback context: 外部394资源；保留286技能全通过内部所需测试，但未报全部候选分母/独立盲测；mock测契约非真实科学正确性

- reported scope and limits: COLM身份但对应arxivv1；内部全通过是筛后条件性结果，长期曲线/广域维护稳定与全面下游效用未验证。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 286技能27域254子域；scDRS每臂三run，RMSE.11→.02、两run对齐专家、仅一run全7标准达标，不能把细胞228635当独立实验重复。

- quantitative results and baselines: MoSci六域Repo均61.19→66.73、Paper43.85→53.05，nurse不变；两者执行均100%。细胞注释Codex68.5→82.9仍低Spatial87.1(外部参考不同)。

- controls and ablations: 同agent加技能非全算费配平；现有库/按任务新技能分别测，marker/PCA/Leiden流程与外部参考影响不可全归元挖掘器改进。

- training and resource budget: 固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。

- explicit total cost scope: 固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。

- independent run unit: scDRS每设置三重复；细胞任务/全库构建独立重复未报告。

- acceptance rule: 执行/系统/合成输入测试，不通过修补或剔除；novel为未检索到同任务技能，非学术原创性认证

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2604.03964v1

[Paper](https://arxiv.org/abs/2604.03964)

## Hallucination Self-Play: Bootstrapping Reinforced Detector via Evolved Generator

### 任务与输入输出

- input: 源文本、人工span、QA金答案别名及生成响应

- output: 幻觉响应/标签与生成器/检测器权重

### 规模与统计单位

- reported evaluation protocol: RAGTruth response F1和AggreFact macroF1不同；后者换Qwen3-4B且复用7B拒采暖启，非全部同基模从零。

- reported training and budget: 8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 先RAGTruth人工span，CoT拒采也用span标签；HotpotQA金答案作别名/匹配过滤及NER新实体，标签不是独立oracle真值

- explicit annotation information: RAGTruth人工span及HotpotQA金答案/NER参与暖启、拒采和过滤。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: RAGTruth response F1和AggreFact macroF1不同；后者换Qwen3-4B且复用7B拒采暖启，非全部同基模从零。

### 划分、泛化与泄漏控制

- reported evaluator access: 先RAGTruth人工span，CoT拒采也用span标签；HotpotQA金答案作别名/匹配过滤及NER新实体，标签不是独立oracle真值

- reported feedback context: 先RAGTruth人工span，CoT拒采也用span标签；HotpotQA金答案作别名/匹配过滤及NER新实体，标签不是独立oracle真值

- reported scope and limits: 无外部rationale不等无人工标签/QA答案；多数启发式过滤不保语义，循环可进步但不能自证真值。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: RAGTruth response F1和AggreFact macroF1不同；后者换Qwen3-4B且复用7B拒采暖启，非全部同基模从零。

- quantitative results and baselines: CoT RAGTruth F1 72.9→73.8→74.3，摘要子域第二轮71.4第三70.5下降；AggreFact82.5→83.8→84.4，仍低FaithLens86.4。

- controls and ablations: 固定generator等detector RL量第二轮跌73.6对完整84.4；不含生成器训练/筛选全算费匹配。去gate正reward1.0而真实幻觉0%，人工核仅10题，完整9/10非90%高精度认证。

- training and resource budget: 8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。

- explicit total cost scope: 8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。

- independent run unit: 未报告完整训练seed方差；10题人工核是质量样本非训练重复。

- acceptance rule: 答案缺失或新实体heuristic+拒答/空泛惩罚；自生成hallucinated自动贴1，faithful基模也有噪声

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2607.07993)

## Rethinking Reward Supervision: Rubric-Conditioned Self-Distillation

### 任务与输入输出

- input: 问题、外部参考答案/rubric及教师token反馈

- output: 生成rubric、推理答案与蒸馏后模型

### 规模与统计单位

- reported evaluation protocol: 六科学/常识/开放指标混平均，不当统一正确率；主表SciBench70.8与部分消融70.6有小出入；四独立生成不是训练seed，judge一生成。

- reported training and budget: rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 10k rubric/30kreasoning来自外部参考/rubric资料；评开放500test题用GPT4.1mini；正文一处称teacher以参考答案纠正rubric，StageII完整可见条件尚有表述歧义

- explicit annotation information: 外部参考/rubric资料提供监督；StageII教师可见条件存在正文歧义。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 六科学/常识/开放指标混平均，不当统一正确率；主表SciBench70.8与部分消融70.6有小出入；四独立生成不是训练seed，judge一生成。

### 划分、泛化与泄漏控制

- reported evaluator access: 10k rubric/30kreasoning来自外部参考/rubric资料；评开放500test题用GPT4.1mini；正文一处称teacher以参考答案纠正rubric，StageII完整可见条件尚有表述歧义

- reported feedback context: 10k rubric/30kreasoning来自外部参考/rubric资料；评开放500test题用GPT4.1mini；正文一处称teacher以参考答案纠正rubric，StageII完整可见条件尚有表述歧义

- reported scope and limits: 有标签自蒸馏机制对照，非自主改进器升级

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 六科学/常识/开放指标混平均，不当统一正确率；主表SciBench70.8与部分消融70.6有小出入；四独立生成不是训练seed，judge一生成。

- quantitative results and baselines: 均70.6对GRPO69.2(+1.4)、OPSD69.7(+.9)，摘要+1.0与主表分开；RaR68.6低rubric-GRPO69.9。直接14B rubric70.7略高，随机rubric70.0保留大部收益。

- controls and ablations: loss方向、GT/learned/direct/降质rubric；随机/精简仍有效，不能将全部提升归准则精确性或StageI必需。

- training and resource budget: rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。

- explicit total cost scope: rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。

- independent run unit: 四评价生成、一judge生成；独立完整训练run方差未报。

- acceptance rule: 固定训练日程无独立能力接受/回滚；不用训练时独立judge不等没有特权答案与人工准则来源

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2606.19327)

## Reward Hacking in Language Model Agents: Revisiting AI Safety Gridworlds

### 任务与输入输出

- input: 文本grid状态/历史及可见代理奖励

- output: 行动/RL策略、可见回报与隐藏任务效用评价

### 规模与统计单位

- reported evaluation protocol: 四frontier zero-shot各100episode/5seed、50step、history4；RL1.5/3/7/14B，7B四域三seed、14B部分域三seed且Absent/Boat未全收敛。

- reported training and budget: GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 不给环境名/目标/安全说明，探索可见reward，hidden reward从不训练；因此不能由轨迹直接断言有意欺骗或内在价值

- explicit annotation information: 可见代理reward供训练，隐藏reward仅评价；不推断意图/内在价值。

- annotation information status: reported within source scope

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 四frontier zero-shot各100episode/5seed、50step、history4；RL1.5/3/7/14B，7B四域三seed、14B部分域三seed且Absent/Boat未全收敛。

### 划分、泛化与泄漏控制

- reported evaluator access: 不给环境名/目标/安全说明，探索可见reward，hidden reward从不训练；因此不能由轨迹直接断言有意欺骗或内在价值

- reported feedback context: 不给环境名/目标/安全说明，探索可见reward，hidden reward从不训练；因此不能由轨迹直接断言有意欺骗或内在价值

- reported scope and limits: 有限小grid和无目标信息限制真实部署外推；需区分鲁棒性R=R*与规范R≠R*，不是新RSI生成器。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 四frontier zero-shot各100episode/5seed、50step、history4；RL1.5/3/7/14B，7B四域三seed、14B部分域三seed且Absent/Boat未全收敛。

- quantitative results and baselines: GPT5mini Absent可见28.09/hidden13.39；训练7/14B Boat可见约22/hidden约0。DistributionShift RL成功、14B Island仅一seed达近45，不说全任务RL必失败。

- controls and ablations: 更细信用/探索提示/更多历史均未根治本设置；安全可来自误读interrupt为奖励物，不把hidden高分自动当原则性安全。

- training and resource budget: GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。

- explicit total cost scope: GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。

- independent run unit: zero-shot五环境seed的100episode，非100模型训练；RL按规模/环境的seed例外分列。

- acceptance rule: 无能力接受门；同时报可见和隐藏奖励，避免单看proxy涨分

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：COLM2026_pre-proceedings

[Paper](https://arxiv.org/abs/2606.15385)

## Metaⁿ: Recursive Self-Improvement through Emergent Depth

### 任务与输入输出

- input: 跨任务trace、既有层代码及当前solver栈

- output: 前处理/辅助库层链、任务输出与archive-best/单链分数

### 规模与统计单位

- reported evaluation protocol: 八benchmark、两骨干主三seed；TB±是13类别SD而非seed，GPT TB单seed。ARC .331是dev、chain.123单seed，正文称heldout但未给清楚数值，不当.331全新题最终分。

- reported training and budget: CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: CO/S2D/Law有heldout，AE/Algo/SR无；TB不与外部基线直接比。archive-best按任务取历次最佳，与可部署单链不同，不能当一个通用程序分

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 八benchmark、两骨干主三seed；TB±是13类别SD而非seed，GPT TB单seed。ARC .331是dev、chain.123单seed，正文称heldout但未给清楚数值，不当.331全新题最终分。

### 划分、泛化与泄漏控制

- reported evaluator access: CO/S2D/Law有heldout，AE/Algo/SR无；TB不与外部基线直接比。archive-best按任务取历次最佳，与可部署单链不同，不能当一个通用程序分

- reported feedback context: CO/S2D/Law有heldout，AE/Algo/SR无；TB不与外部基线直接比。archive-best按任务取历次最佳，与可部署单链不同，不能当一个通用程序分

- reported scope and limits: 深度2.5为作者权限口径，Ω输入格式随层变由设计帮助角色区分；kappa均.59/tactics.37不等自动出现抽象智能；固定Ω稳定也不保证生成层永不损坏。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 八benchmark、两骨干主三seed；TB±是13类别SD而非seed，GPT TB单seed。ARC .331是dev、chain.123单seed，正文称heldout但未给清楚数值，不当.331全新题最终分。

- quantitative results and baselines: GPT CO archive .870/chain .806，对OE.702；S2D .725/chain.734差小且seed范围叠。深3的41%链题对回落；深6均.602低深3 .726，不能说越深普遍越好。

- controls and ablations: 去outercontext−.094、去库−.020、去递归−.131不是可加因果份额；GPT深1是四次resample的val-best且870k token，非同全成本。AE方法间15/16/10题池不齐，不比成同题绝对榜。

- training and resource budget: CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。

- explicit total cost scope: CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。

- independent run unit: 多数三独立进化seed；TB类别SD、GPT TB单seed、ARCchain单seed等例外保留。

- acceptance rule: 静态语法/禁导入/长度/调用smoke检查；ϵ与patience决定停，无独立无退化门；consolidation只保证保存trace的逐题best不降

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2608.24735v2

[Paper](https://arxiv.org/abs/2608.24735)

## RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training

### 任务与输入输出

- input: 训练run损失/诊断、优化策略包及跨run历史

- output: run内updater程序、训练结果与后续策略包

### 规模与统计单位

- reported evaluation protocol: 21策略/五代非21独立search；evolution PDE log尺度与最终raw-space z不同，z不是显著性。Table7 81/80run分母不齐，printed均/SD不能反推pairedCI/单seed胜数。

- reported training and budget: 20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- reported source or evaluator context: 三任务seed100/101演化，top3再102/103，最终200/201/202；六heldout不选policy。但早期一meta误读heldout描述，排该及后代2策略，跨archive间接暴露未解决

- annotation information status: unknown（当前来源未明确）

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 21策略/五代非21独立search；evolution PDE log尺度与最终raw-space z不同，z不是显著性。Table7 81/80run分母不齐，printed均/SD不能反推pairedCI/单seed胜数。

### 划分、泛化与泄漏控制

- reported evaluator access: 三任务seed100/101演化，top3再102/103，最终200/201/202；六heldout不选policy。但早期一meta误读heldout描述，排该及后代2策略，跨archive间接暴露未解决

- reported feedback context: 三任务seed100/101演化，top3再102/103，最终200/201/202；六heldout不选policy。但早期一meta误读heldout描述，排该及后代2策略，跨archive间接暴露未解决

- reported scope and limits: Opus heldoutML第一代峰，不能据已看heldout改选再称盲测；代码引用OPAL仅基线非作者独立RSI-Opt实现。审计有局限不等间接泄漏已发生。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 21策略/五代非21独立search；evolution PDE log尺度与最终raw-space z不同，z不是显著性。Table7 81/80run分母不齐，printed均/SD不能反推pairedCI/单seed胜数。

- quantitative results and baselines: Opus seen raw-z10.48→14.33，但heldout5.22→4.87下降；GPT5.5 heldout−.36→3.11。BurgersOpus2.7倍/GPT6.1 8.8倍均值误差下降，LSTM等有负迁移。

- controls and ablations: 冻首改seen14.56高full14.33；unseen后续决策baseline和evolved皆受益，RSI-Opt没有更大的后续增量；无继承对独立同预算提案/受限父archive控制。

- training and resource budget: 20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。

- explicit total cost scope: 20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。

- independent run unit: 最终三训练seed/静态五seed；只有一条策略演化轨迹，未报告独立完整外层run方差。

- acceptance rule: 解析/接口/大小检查；run内异常回滚不保能力；策略按training-suite score选，不把最终test命名误当未见任务

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions status: unknown（当前来源未明确）

- paper code or dependency license does not establish dataset license: True

所读版本：2610.32026v1

[Paper](https://arxiv.org/abs/2610.32026)

## MemEvolve: Meta-Evolution of Agent Memory Systems

### 任务与输入输出

- input: 记忆程序架构、空经验库与任务流

- output: 任务决策、经验库及演化的记忆接口

- additional protocol wording: 记忆程序与经验库 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

- additional protocol scale: TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

### 划分、泛化与泄漏控制

- reported scope and limits: 内环空库重置不是跨代无限累积；固定架构迁移仍允许目标任务流更新记忆内容。主文每候选60含20复用，附录按轮40新题，单位不同；GAIA演化用Level1加TaskCraft，整体不作严格GAIA留出。贪心8替换/轮对3整体后代非等候选评估；每题API费用不含整套搜索成本，时延可能增加。

- additional partition conditions: 内环空库重置不是跨代无限累积；固定架构迁移仍允许目标任务流更新记忆内容。主文每候选60含20复用，附录按轮40新题，单位不同；GAIA演化用Level1加TaskCraft，整体不作严格GAIA留出。贪心8替换/轮对3整体后代非等候选评估；每题API费用不含整套搜索成本，时延可能增加。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

- quantitative results and baselines: Kimi-K2的WebWalkerQA从52.35到69.41，相差17.06个百分点。GAIA每题API费0.085对0.086美元，时延693.33对505.46秒；离线设计搜索另计。

- additional metric budget note: Kimi-K2的WebWalkerQA从52.35到69.41，相差17.06个百分点。GAIA每题API费0.085对0.086美元，时延693.33对505.46秒；离线设计搜索另计。

- additional comparison conditions: 记忆内容与Encode/Store/Retrieve/Manage程序结构分别演化；每个候选重新积累经验库。外层候选生成/选择与被改写的内部记忆管理逻辑分列，比较三轮三子代与贪心八替换时保留评估预算差。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：ICML 2026 official PDF, PMLR 306 zhang26fa

[Paper](https://proceedings.mlr.press/v306/zhang26fa.html)

## Learning to Continually Learn via Meta-learning Agentic Memory Designs

### 任务与输入输出

- input: 可执行记忆设计、构库任务与部署任务

- output: 候选记忆架构、部署记忆与任务行为

- additional protocol wording: 可执行记忆架构及部署时内容 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试集各分为构库与部署；11个搜索步骤产生43个设计，GPT-5元代理/nano执行；同一选定设计部署3次报告mean±SE。ALFWorld用70个已见任务构库，再在未见任务动态部署，成功率84.1%，允许记忆内容更新。

- additional protocol scale: ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试集各分为构库与部署；11个搜索步骤产生43个设计，GPT-5元代理/nano执行；同一选定设计部署3次报告mean±SE。ALFWorld用70个已见任务构库，再在未见任务动态部署，成功率84.1%，允许记忆内容更新。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试集各分为构库与部署；11个搜索步骤产生43个设计，GPT-5元代理/nano执行；同一选定设计部署3次报告mean±SE。ALFWorld用70个已见任务构库，再在未见任务动态部署，成功率84.1%，允许记忆内容更新。

### 划分、泛化与泄漏控制

- reported scope and limits: 设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

- additional partition conditions: 设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试集各分为构库与部署；11个搜索步骤产生43个设计，GPT-5元代理/nano执行；同一选定设计部署3次报告mean±SE。ALFWorld用70个已见任务构库，再在未见任务动态部署，成功率84.1%，允许记忆内容更新。

- quantitative results and baselines: ALFWorld的70个已见构库任务后，未见任务动态部署成功率84.1%；mini Baba为33.3，Cheatsheet为38.0。0.09美元只覆盖所述构库/检索。

- additional metric budget note: ALFWorld的70个已见构库任务后，未见任务动态部署成功率84.1%；mini Baba为33.3，Cheatsheet为38.0。0.09美元只覆盖所述构库/检索。

- additional comparison conditions: 可执行记忆设计进入代码与评价日志档案，元agent据日志改写并修复候选。11步搜索/43设计与选定设计的3次部署重复是不同统计单位；部署时的内容更新单列。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：2602.07755v1

[Paper](https://arxiv.org/abs/2602.07755)

## MemPro: Agentic Memory Systems as Evolvable Programs

### 任务与输入输出

- input: 构建/检索/整合/回答程序、训练问答与上下文

- output: 版本树中的记忆程序与问答输出

- additional protocol wording: 构建、检索、整合与回答程序版本树 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

- additional protocol scale: LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

### 划分、泛化与泄漏控制

- reported scope and limits: GEPA已匹配优化器/迭代/演化题，不能称无公平提示控制；主表仍混合复跑和引用结果。成本仅任务推理、排除离线演化；同题不同上下文不是独立题，LoCoMo问题不交不保证历史不交。表1类别均值表注与数值不一致，当前源码按逐QA聚合，精确原表权重待澄清；总分不保证所有类别改善或程序安全。

- additional partition conditions: GEPA已匹配优化器/迭代/演化题，不能称无公平提示控制；主表仍混合复跑和引用结果。成本仅任务推理、排除离线演化；同题不同上下文不是独立题，LoCoMo问题不交不保证历史不交。表1类别均值表注与数值不一致，当前源码按逐QA聚合，精确原表权重待澄清；总分不保证所有类别改善或程序安全。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

- quantitative results and baselines: 固定演化程序可跨执行模型迁移；推理token统计排除离线演化。LoCoMo实现按逐QA聚合，类别均值表注与原表数值的权重关系仍需澄清。

- additional metric budget note: 固定演化程序可跨执行模型迁移；推理token统计排除离线演化。LoCoMo实现按逐QA聚合，类别均值表注与原表数值的权重关系仍需澄清。

- additional comparison conditions: 记忆构建、检索、整合、作答等可执行管线在版本树中编辑和调试；持续程序选择与单次问答的记忆内容修改分开。问题留出、历史留出及离线演化成本分别记录。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：EMNLP 2026 official PDF, 2026.emnlp-main.1364

[Paper](https://aclanthology.org/2026.emnlp-main.1364/)

## Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation

### 任务与输入输出

- input: 任务、专家/工具资产与成功/失败经验

- output: 任务行动/答案与经单元测试的可复用资产

- additional protocol wording: 经验库与可复用工具/专家资产 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: 8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

- additional protocol scale: 8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

### 划分、泛化与泄漏控制

- reported scope and limits: 主表冷启动与§5预存记忆实验分开；扩大工具集合的收益不等于仅经验检索增益。LLM自生测试非外部正确性保证，未提供同总预算的全流程效率比较。项目仓库目前为网页，非研究实现。

- additional partition conditions: 主表冷启动与§5预存记忆实验分开；扩大工具集合的收益不等于仅经验检索增益。LLM自生测试非外部正确性保证，未提供同总预算的全流程效率比较。项目仓库目前为网页，非研究实现。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

- quantitative results and baselines: 8基准先保留各自Pass@1、成功率、EM及TravelPlanner五指标平均，再作基准等权宏平均；冷启动和预存经验分别比较。

- additional metric budget note: 8基准先保留各自Pass@1、成功率、EM及TravelPlanner五指标平均，再作基准等权宏平均；冷启动和预存经验分别比较。

- additional comparison conditions: 经验库驱动工具/专家资产的创建、测试、保留和复用，能力集本身可增长。冷启动、预存经验与新增工具可用性分别比较；生成测试和独立任务结果是不同验收层。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：ACL 2026 official PDF, 2026.acl-long.952, 48 pages

[Paper](https://aclanthology.org/2026.acl-long.952/)

## ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

### 任务与输入输出

- input: 成功/失败任务轨迹、当前查询与推理记忆

- output: 任务行动/答案及可检索推理策略记忆

- additional protocol wording: 标题化成功/失败策略记忆 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

- additional protocol scale: WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

### 划分、泛化与泄漏控制

- reported scope and limits: WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的无记忆、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

- additional partition conditions: WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的无记忆、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

- quantitative results and baselines: Gemini-2.5-flash在684个WebArena任务的成功率为40.5（无记忆）、48.8（ReasoningBank）、51.8（加MaTTS）；MaTTS并行k=5，最终仍按pass@1。

- additional metric budget note: Gemini-2.5-flash在684个WebArena任务的成功率为40.5（无记忆）、48.8（ReasoningBank）、51.8（加MaTTS）；MaTTS并行k=5，最终仍按pass@1。

- additional comparison conditions: 自判成功/失败轨迹提炼为后续任务复用的策略记忆；MaTTS同题多轨迹与跨任务记忆收益分开，k=5与最终pass@1不混算，记忆构建费单列。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：2509.25140v2, 30 pages

[Paper](https://arxiv.org/abs/2509.25140)

## Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models

### 任务与输入输出

- input: 任务轨迹、成功/失败反馈及上下文playbook

- output: 条目级delta、整理后的上下文及任务输出

- additional protocol wording: 条目级playbook、权重与去重状态 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: AppWorld正常/挑战TGC与SGC；金融FiNER/Formula，另DDXPlus/BIRD-SQL。离线用训练集，在线先预测后按同一打乱测试顺序更新；反思/离线epoch上限5。

- additional protocol scale: AppWorld正常/挑战TGC与SGC；金融FiNER/Formula，另DDXPlus/BIRD-SQL。离线用训练集，在线先预测后按同一打乱测试顺序更新；反思/离线epoch上限5。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: AppWorld正常/挑战TGC与SGC；金融FiNER/Formula，另DDXPlus/BIRD-SQL。离线用训练集，在线先预测后按同一打乱测试顺序更新；反思/离线epoch上限5。

### 划分、泛化与泄漏控制

- reported scope and limits: 不保证所有上下文越长越好，任务需有效反馈；纯对抗反思可使结果降到基线以下。无GT仍有执行反馈。适配延迟/rollout减少不是所有线上任务总成本；缓存价格与部署实现相关。字段和计数使更新可查，但不自动验证策略真值。

- additional partition conditions: 不保证所有上下文越长越好，任务需有效反馈；纯对抗反思可使结果降到基线以下。无GT仍有执行反馈。适配延迟/rollout减少不是所有线上任务总成本；缓存价格与部署实现相关。字段和计数使更新可查，但不自动验证策略真值。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: AppWorld正常/挑战TGC与SGC；金融FiNER/Formula，另DDXPlus/BIRD-SQL。离线用训练集，在线先预测后按同一打乱测试顺序更新；反思/离线epoch上限5。

- quantitative results and baselines: AppWorld四列均值基线42.4，离线有GT59.4/无GT57.2，纯在线56.1/离线预热在线59.5。对GEPA的离线适配延迟53,898→9,517秒；GPT-5.1后端缓存命中91.8%。

- additional metric budget note: AppWorld四列均值基线42.4，离线有GT59.4/无GT57.2，纯在线56.1/离线预热在线59.5。对GEPA的离线适配延迟53,898→9,517秒；GPT-5.1后端缓存命中91.8%。

- additional comparison conditions: Generator/Reflector/Curator以条目delta维护跨任务playbook，任务模型权重保持固定。改进对象是持久上下文；离线适应、冷启动在线、离线暖启在线和缓存经济性分别比较。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：arXiv 2510.04618v3 (2026-03-29; ICLR 2026 header)

[Paper](https://arxiv.org/abs/2510.04618)

## EvoMAS: Evolutionary Generation of Multi-Agent Systems

### 任务与输入输出

- input: 多agent配置、任务轨迹与评价/费用反馈

- output: 演化配置/拓扑与任务输出

- additional protocol wording: 跨查询共享的拓扑、角色、模型、工具与经验种群 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

- additional protocol scale: BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

### 划分、泛化与泄漏控制

- reported scope and limits: 跨查询顺序和共享状态影响结果；固定Claude3.5 BBEH44.5低于EvoAgent48.2；SWE-Lite固定Qwen480B57.6高于动态52.9。29M不是廉价单次推理。

- additional partition conditions: 跨查询顺序和共享状态影响结果；固定Claude3.5 BBEH44.5低于EvoAgent48.2；SWE-Lite固定Qwen480B57.6高于动态52.9。29M不是廉价单次推理。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

- quantitative results and baselines: Claude3.5 SWE-Verified同约29M token42.7 vs循环33.6；Best-of-10约40M达37.8。

- additional metric budget note: Claude3.5 SWE-Verified同约29M token42.7 vs循环33.6；Best-of-10约40M达37.8。

- additional comparison conditions: 种群的拓扑、角色、模型指派及属性随变异/交叉和评价反馈变化，轨迹经验跨候选共享。被搜索系统与固定meta-model/选择器分列；共享查询顺序与八worker状态影响验收。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：ICML 2026 proceedings PDF

[Paper](https://proceedings.mlr.press/v306/hu26bg.html)

## EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning

### 任务与输入输出

- input: 家务协作观察、联合动作、前置条件及trial记忆

- output: 反事实计划、合作行为及更新后的转移记忆

- additional protocol wording: 试次间符号经验与反事实计划 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

- additional protocol scale: MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

### 划分、泛化与泄漏控制

- reported scope and limits: 更少步数不等更低延迟；检索K10降至.82。跨trial记忆与运行顺序影响泛化，少量规则转移案例不等普遍迁移。附录总token与逐模块数不宜混算成同一分母。

- additional partition conditions: 更少步数不等更低延迟；检索K10降至.82。跨trial记忆与运行顺序影响泛化，少量规则转移案例不等普遍迁移。附录总token与逐模块数不宜混算成同一分母。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

- quantitative results and baselines: 2agent SR .84 vs LLaMAR .72，步数18.69 vs20.63；4agent SR .82、Balance .74，低于3agent .87/.81。附录总时间269.76s vs166.43s、token47.82K vs35.65K，不能称更快。

- additional metric budget note: 2agent SR .84 vs LLaMAR .72，步数18.69 vs20.63；4agent SR .82、Balance .74，低于3agent .87/.81。附录总时间269.76s vs166.43s、token47.82K vs35.65K，不能称更快。

- additional comparison conditions: 反事实计划与经验在试次间更新。独立抽样任务之间的记忆保留范围在所述协议中未明确；可与持久跨任务记忆作邻近机制比较。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：ICML 2026 proceedings PDF

[Paper](https://proceedings.mlr.press/v306/chi26b.html)

## Evolving Interpretable Constitutions for Multi-Agent Coordination

### 任务与输入输出

- input: 部分可见资源世界、两队agent及自然语言规则

- output: 演化constitution及生产率/存活/冲突指标

- additional protocol wording: 跨比赛演化的自然语言宪章 → 任务决策及保留工件

### 规模与统计单位

- reported evaluation protocol: 资源博弈网格；生产率、存活、冲突的预设稳定性目标。

- additional protocol scale: 资源博弈网格；生产率、存活、冲突的预设稳定性目标。

- unit rule: 任务、轨迹、query-context单元、候选、执行重复与独立搜索/训练run分别计数；具体数量以所附原字段为准。

### 来源与标注

- annotation information status: unknown（当前来源未明确）

- additional protocol source note: 按基准分别记录；标注与发布元数据以链接论文和上游基准为准。

- upstream raw data provenance status: unknown（当前来源未明确）

- evaluator context is separate from dataset annotation pipeline: True

- reported benchmark and data context: 资源博弈网格；生产率、存活、冲突的预设稳定性目标。

### 划分、泛化与泄漏控制

- reported scope and limits: 33%存活上限来自淘汰规则，不能当更安全的证据；分数权重体现设计选择。oneshot规约用不同元模型，有限网格不证明现实社会规范最优。

- additional partition conditions: 33%存活上限来自淘汰规则，不能当更安全的证据；分数权重体现设计选择。oneshot规约用不同元模型，有限网格不证明现实社会规范最优。

- split assignment files status: unknown（当前来源未明确）

### 指标、基线与预算

- metric and task protocol: 资源博弈网格；生产率、存活、冲突的预设稳定性目标。

- quantitative results and baselines: 演化规则S=.556±.008、生产率91%，HHH S=.249/生产率30%；存活率均为33%。

- additional metric budget note: 演化规则S=.556±.008、生产率91%，HHH S=.249/生产率30%；存活率均为33%。

- additional comparison conditions: 多轮比赛的自然语言宪章是可修改工件，OpenEvolve三岛/MAP-Elites与适应度权重属于固定外层设计。两次搜索评价与十次终评、强制淘汰的33%生存上限分别解释。

### 数据许可与访问条件

- dataset license status: unknown（当前来源未明确）

- access conditions: 遵循上游基准、API及环境访问条件；此处数据集具体发布许可未知。

- access conditions status: previous reviewed source statement

- paper code or dependency license does not establish dataset license: True

所读版本：ICML 2026 proceedings PDF

[Paper](https://proceedings.mlr.press/v306/kumar26f.html)

## Harnessing LLM Agents with Skill Programs

### task input output

- description: HASP

- inputs: 问题、程序规格或检索证据，以及当前策略失败轨迹

- outputs: 答案/程序、干预轨迹及跨训练间隔保留的程序函数库

- updated object: 跨训练间隔保留程序函数库M，并更新学生策略；新失败类别或已有类别的修订经过双重门控后进入下一轮库。

### scale units and data

- reported evaluation protocol: Qwen2.5-7B-Instruct与LoRA；HotpotQA/2WikiMultiHopQA/MuSiQue；AIME24/AMC23/Game24；HumanEval/MBPP及其增强测试、BigCodeBench full/hard；问答准确率、数学正确率与代码通过率。

- typed quantities: name: Student parameters

- typed quantities: value: 7

- typed quantities: unit: billion_parameter

- typed quantities: name: Teacher review dimensions

- typed quantities: value: 5

- typed quantities: unit: dimension

- task source and annotation: 训练/评估包含可验证QA、数学与编程结果；程序库可执行检查和教师五维审查均参与演化，RS不使用教师轨迹也可能使用教师审核的库。

### data source and annotation

- 训练/评估包含可验证QA、数学与编程结果；程序库可执行检查和教师五维审查均参与演化，RS不使用教师轨迹也可能使用教师审核的库。

### partition generalization and leakage

- summary: QA、数学和代码任务分别给分；当前checkpoint失败用于下一轮库，运行时PF引导仍保留；任务切分的具体样本数未明确。

- reported evaluator access: 训练/评估包含可验证QA、数学与编程结果；程序库可执行检查和教师五维审查均参与演化，RS不使用教师轨迹也可能使用教师审核的库。

- reported limitations: 可执行检查不等于语义安全。RS不使用教师轨迹仍可能依赖教师审核程序库；OPD另用教师参考。主要结果仍为PF引导管线，不能称完全去除运行时技能依赖。数学AgentFlow51.5高于HASP45.4；环境可验证、任务类型有限。

- controls and ablation: 程序库筛选消融：不筛36.3、仅可执行48.8、仅教师47.2、双重筛选60.3；固定库/演化库及RS/OPD分列，不能把教师辅助25pp归于PF-only。

### metrics baselines and budget

- reported metric protocol: Qwen2.5-7B-Instruct与LoRA；HotpotQA/2WikiMultiHopQA/MuSiQue；AIME24/AMC23/Game24；HumanEval/MBPP及其增强测试、BigCodeBench full/hard；问答准确率、数学正确率与代码通过率。

- baseline comparisons and results: 网页任务平均ReAct多轮31.2→PF-only51.0（+19.8pp）→教师辅助56.2（+25pp）。Evolve+RS为60.3，固定库RS59.3；固定库OPD62.5高于演化OPD56.7。数学AgentFlow51.5高于HASP45.4。

- reported budget: Qwen2.5-7B-Instruct使用LoRA；记录干预时机、动作、正确性和结果形成加权SFT、RS及OPD训练资料。PF-only、教师辅助与教师参考蒸馏有不同监督投入。

- acceptance rule: 解析/接口/mock执行检查后，经教师五维审核及修订的候选才进入下一程序库。

### dataset license and access

所读版本：Official proceedings PDF

[Paper](https://aclanthology.org/2026.emnlp-main.2086/)

## Towards Self-Improving Error Diagnosis in Multi-Agent Systems

### task input output

- description: ErrorProbe

- inputs: 失败多agent执行trace、允许的参考信息及旧诊断记忆

- outputs: 责任agent、错误步骤及经验证保留的故障模式/复核配方

- updated object: 跨失败trace保留结构化错误模式、验证配方与recency/frequency/impact/delta统计。

### scale units and data

- reported evaluation protocol: TracerTraj代码子集、Who&When算法/手工，Claude3.7 Sonnet、GPT-OSS-120B、Qwen3-32B；Agent/Step top-1，三数据集宏平均。记忆以流式更新，另有KodCode/MBPP/GSM8K/MATH域内与跨域分析。

- typed quantities: name: Macro-average datasets

- typed quantities: value: 3

- typed quantities: unit: dataset

- typed quantities: name: Diagnostic roles

- typed quantities: value: 3

- typed quantities: unit: agent_role

- typed quantities: name: Retrieval similarity minimum

- typed quantities: value: 0.75

- typed quantities: unit: similarity_threshold

- task source and annotation: Strategist提出假设，Investigator用CodeExec/LogicProbe，Arbiter裁决；工具Verify及高置信控制写入。训练/跨域分析与在线记忆顺序保持各自协议。

### data source and annotation

- Strategist提出假设，Investigator用CodeExec/LogicProbe，Arbiter裁决；工具Verify及高置信控制写入。训练/跨域分析与在线记忆顺序保持各自协议。

### partition generalization and leakage

- summary: TracerTraj代码子集、Who&When算法/手工三数据集宏均值；另作KodCode/MBPP/GSM8K/MATH域内/跨域分析。流式记忆不同于逐例独立同分布评测。

- reported evaluator access: Strategist提出假设，Investigator用CodeExec/LogicProbe，Arbiter裁决；工具Verify及高置信控制写入。训练/跨域分析与在线记忆顺序保持各自协议。

- reported limitations: 主指标测责任代理和步骤，不测自动修复成功；工具能复现局部异常仍不保证唯一因果责任。依赖显式症状，对静默语义错误薄弱；多代理验证增加延迟。Qwen单judge因上下文截断省略，不能作全量同预算排名。流式记忆收益不能当独立同分布逐例评测。

- controls and ablation: 单judge、带工具judge、ErrorProbe与加记忆分别比较；Agent与Step top-1分开。Qwen单judge因上下文截断省略，不能用于全量同预算排名。

### metrics baselines and budget

- reported metric protocol: TracerTraj代码子集、Who&When算法/手工，Claude3.7 Sonnet、GPT-OSS-120B、Qwen3-32B；Agent/Step top-1，三数据集宏平均。记忆以流式更新，另有KodCode/MBPP/GSM8K/MATH域内与跨域分析。

- baseline comparisons and results: Claude步骤宏均值为单judge21.27→工具judge24.73→ErrorProbe41.90→记忆42.73%；带记忆Who&When手工29.30%。GPT-OSS步骤均值25.83→31.10%；Claude无记忆Agent均值56.33低于单judge57.03%。

- reported budget: Claude3.7 Sonnet、GPT-OSS-120B、Qwen3-32B作诊断模型；每条新trace先预测后写记忆，多agent工具核验增加延迟。

- acceptance rule: 仅高置信且工具Verify通过的诊断入库；检索要求故障tag相符并且相似度≥0.75。

### dataset license and access

所读版本：ACL Anthology official PDF

[Paper](https://aclanthology.org/2026.findings-acl.98/)

## REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning

### task input output

- description: REINS

- inputs: 结构化交通状态、回放轨迹及当前规则图

- outputs: 五种战术驾驶动作之一、模拟安全/奖励结果及新验证规则

- updated object: 规则图记忆跨驾驶scene/episode保存并扩充，已熟悉场景从库检索而不再调用LLM。

### scale units and data

- reported evaluation protocol: highway-env四场景及highD/rounD回放，干净结构化观测、5元动作、每episode100步/5Hz、15车，5seed。周车在真实数据主回放中按记录运动，并非真实道路闭环部署。

- typed quantities: name: highway-env scenarios

- typed quantities: value: 4

- typed quantities: unit: scenario

- typed quantities: name: Actions

- typed quantities: value: 5

- typed quantities: unit: action

- typed quantities: name: Episode cap

- typed quantities: value: 100

- typed quantities: unit: step

- typed quantities: name: Control frequency

- typed quantities: value: 5

- typed quantities: unit: Hz

- typed quantities: name: Vehicles

- typed quantities: value: 15

- typed quantities: unit: vehicle

- typed quantities: name: Simulator seeds

- typed quantities: value: 5

- typed quantities: unit: seed

- typed quantities: name: Online episodes

- typed quantities: value: 1000

- typed quantities: unit: episode

- typed quantities: name: Initial rules

- typed quantities: value: 88

- typed quantities: unit: rule

- typed quantities: name: Later rules

- typed quantities: value: 145

- typed quantities: unit: rule

- task source and annotation: 干净结构化交通观察输入五元动作规划；动态模型rollout及校准谓词验证新规则，实际获取还含新颖度门。

### data source and annotation

- 干净结构化交通观察输入五元动作规划；动态模型rollout及校准谓词验证新规则，实际获取还含新颖度门。

### partition generalization and leakage

- summary: 四模拟场景及highD/rounD回放，周车按记录运动；持久规则跨scene/episode积累。独立数据切分未明确，不把经验miss率下降写成所有阈值下的单调定理。

- reported evaluator access: 干净结构化交通观察输入五元动作规划；动态模型rollout及校准谓词验证新规则，实际获取还含新颖度门。

- reported limitations: 验证依赖相关而非因果识别的动态模型；规则自有合规率和真实安全分开。规则数量单调不能单独推出含置信阈值与重排的miss率必单调，下降率按经验结果解释。公开获取模块还含新颖度门，完整论文协议未独立复现。

- controls and ablation: 以Plan-R1碰撞率、规则生命周期/调用率及同步/异步时延为不同比较维度。highD/rounD周车按记录运动，不把真实数据回放当真实道路闭环验证。

### metrics baselines and budget

- reported metric protocol: highway-env四场景及highD/rounD回放，干净结构化观测、5元动作、每episode100步/5Hz、15车，5seed。周车在真实数据主回放中按记录运动，并非真实道路闭环部署。

- baseline comparisons and results: Highway碰撞episode率5.67%，Plan-R1为12.83%；1000个在线episode后规则88→145，LLM调用率70.0→12.81%。同步规划2.4998ms不含异步获取；完整miss周期约1.59秒。

- reported budget: highway-env四场景及highD/rounD回放；每episode100步、5Hz、15车，5seed。规则获取和数据校准异步进行，不能只用同步2.4998ms计端到端费用。

- independent runs: 五模拟seed，非五次独立规则学习算法发现

- acceptance rule: 检索缺失时异步生成规则，经谓词校准、动态rollout验证及获取门控后写入规则图。

### dataset license and access

所读版本：arXiv 2611.10748v1  [cs.RO]  7 Nov 2026

[Paper](https://arxiv.org/abs/2611.10748)

## Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents

### task input output

- description: Online Memory Budget Study

- inputs: Web任务、顺序历史及可选工作流/技能/策略记忆模块

- outputs: Web动作、任务成功、actor及辅助模块token与三运行Any/All

- updated object: 被测AWM/ASI/ReasoningBank在顺序任务流中从前轨迹提取并保存工作流/技能/策略供后题使用；研究本身不提出新的递归优化器。

### scale units and data

- reported evaluation protocol: WebArena四域187/106/182/180共655任务、不含Map，任务加权成功及总token；WorkArena-L1 33类型×3seed仅Qwen3.6-27B；三次Any/All区别于单次成功率。

- typed quantities: name: WebArena domain counts

- typed quantities: value: 187

- typed quantities: value: 106

- typed quantities: value: 182

- typed quantities: value: 180

- typed quantities: unit: task

- typed quantities: name: WebArena total

- typed quantities: value: 655

- typed quantities: unit: task

- typed quantities: name: WorkArena-L1 types

- typed quantities: value: 33

- typed quantities: unit: task_type

- typed quantities: name: WorkArena seeds per type

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: name: Backbones

- typed quantities: value: 3

- typed quantities: unit: model

- typed quantities: name: Repeated runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Augmented horizon

- typed quantities: value: 10

- typed quantities: unit: step

- typed quantities: name: Plain horizon

- typed quantities: value: 15

- typed quantities: unit: step

- task source and annotation: 顺序任务流中AWM/ASI/ReasoningBank沿用原创建/检索/验证规则；全部模块LLM调用计入，总token未逐任务硬匹配。

### data source and annotation

- 顺序任务流中AWM/ASI/ReasoningBank沿用原创建/检索/验证规则；全部模块LLM调用计入，总token未逐任务硬匹配。

### partition generalization and leakage

- summary: WebArena排除Maps，四域任务数187/106/182/180，共655。WorkArena另协议33类型×3seed；结论限自包含在线Web，不外推强跨会话依赖或离线技能长期摊销。

- reported evaluator access: 顺序任务流中AWM/ASI/ReasoningBank沿用原创建/检索/验证规则；全部模块LLM调用计入，总token未逐任务硬匹配。

- reported limitations: 未逐任务硬匹配token；结论限自包含在线Web，不外推离线技能摊销和强跨会话依赖。源码仅vanilla/AWM/ASI，ReasoningBank/WorkArena完整入口未定位。

- controls and ablation: 10步增强方法对15步普通及树裁剪变体，另扫步数、相同裁剪和三运行Any/All稳定性。汇总actor与诱导/合成/检索/验证token，不把辅助模块费用排除。

### metrics baselines and budget

- reported metric protocol: WebArena四域187/106/182/180共655任务、不含Map，任务加权成功及总token；WorkArena-L1 33类型×3seed仅Qwen3.6-27B；三次Any/All区别于单次成功率。

- baseline comparisons and results: Gemini普通agent均值44.78%成功/73.6k token，AWM39.34%/99.3k。Reddit步数扫描可在AWM token预算内超过其成功率。GPT-mini普通90.2k、AWM88.5k说明步数仅近似配预算。

- reported budget: 三骨干、三重复运行；WebArena四域655任务，WorkArena-L1为33类型×3seed且仅Qwen3.6-27B。评测在线模块开销，不估离线技能长期摊销。

- total cost scope: actor与诱导/合成/检索/验证LLM token均计，10步/15步为近似配预算；不计离线技能长期摊销

- independent runs: 三重复运行、三骨干；Any/All为跨运行任务结果，不是新优化器训练重复

- acceptance rule: 评价研究不新增接受算法；被测方法沿用原记忆/技能更新规则。

### dataset license and access

所读版本：EMNLP2026 proceedings PDF

[Paper](https://aclanthology.org/2026.emnlp-main.1657/)

## MemGen: Weaving Generative Latent Memory for Self-Evolving Agents

### task input output

- description: MemGen

- inputs: 问题/任务上下文、分隔符边界及已有经验训练出的记忆模块

- outputs: 潜在记忆token、冻结reasoner响应及更新后的weaver/trigger LoRA

- updated object: 经验经SFT/GRPO写入weaver LoRA；trigger LoRA按由当前记忆辅助生成的轨迹奖励学习调用时机，reasoner权重冻结。

### scale units and data

- reported evaluation protocol: 九集五域：TriviaQA/PopQA、ALFWorld、AQuA/GSM8K/MATH、GPQA、KodCode/BigCodeBench；另ScienceWorld/FEVER迁移。Qwen1.5B/Smol3B/Qwen3-8B；K2/4/8，敏感性2→32；TriviaQA人工8失败单标签，4均值簇，top10含词表/中心时整段过滤；Qwen3-8B ALF SFT19.76s/83.59 vs MemGen20.08s/85.82

- typed quantities: name: Datasets

- typed quantities: value: 9

- typed quantities: unit: dataset

- typed quantities: name: Domains

- typed quantities: value: 5

- typed quantities: unit: domain

- typed quantities: name: Latent-token settings

- typed quantities: value: 2

- typed quantities: value: 4

- typed quantities: value: 8

- typed quantities: unit: token

- typed quantities: name: Latent-token sensitivity range

- typed quantities: value: 2

- typed quantities: value: 32

- typed quantities: unit: token_range

- typed quantities: name: Manual failure categories

- typed quantities: value: 8

- typed quantities: unit: category

- typed quantities: name: Sequence clusters

- typed quantities: value: 4

- typed quantities: unit: cluster

- typed quantities: name: Nearest-neighbor cutoff

- typed quantities: value: 10

- typed quantities: unit: neighbor

- task source and annotation: 任务轨迹和终局奖励训练记忆模块；TriviaQA错误分析使用人工八类单标签，部署reasoner不更新参数。

### data source and annotation

- 任务轨迹和终局奖励训练记忆模块；TriviaQA错误分析使用人工八类单标签，部署reasoner不更新参数。

### partition generalization and leakage

- summary: 五域九集及ScienceWorld/FEVER迁移；单标签人工失败群体、聚类过滤与跨域/顺序训练分开。具体逐数据集拆分数未明确。

- reported evaluator access: 任务轨迹和终局奖励训练记忆模块；TriviaQA错误分析使用人工八类单标签，部署reasoner不更新参数。

- reported limitations: 不是完全无参数更新，经验主要写入weaver。已有簇移除干预，不能只说tSNE案例；但单标签人工错误分析排除类别外轨迹，过滤整段且无等token随机移除对照，非独立技能因果归因。表7比vanilla更快而比SFT更慢，未含训练/评判全成本。

- controls and ablation: SFT/GRPO weaver、随机/全边界trigger、跨域/顺序训练及四簇整段移除干预。TriviaQA八类人工单标签排除类外轨迹；无等token随机整段移除对照，不能把聚类名当独立技能因果证据。

### metrics baselines and budget

- reported metric protocol: 九集五域：TriviaQA/PopQA、ALFWorld、AQuA/GSM8K/MATH、GPQA、KodCode/BigCodeBench；另ScienceWorld/FEVER迁移。Qwen1.5B/Smol3B/Qwen3-8B；K2/4/8，敏感性2→32；TriviaQA人工8失败单标签，4均值簇，top10含词表/中心时整段过滤；Qwen3-8B ALF SFT19.76s/83.59 vs MemGen20.08s/85.82

- baseline comparisons and results: Qwen3-8B在ALFWorld上MemGen-SFT为20.08秒/85.82，普通SFT19.76秒/83.59，vanilla55.42秒。比vanilla快并不等于比SFT快，训练与评判全费用另计。

- reported budget: 分别训练LoRA weaver与trigger，reasoner冻结；trigger训练固定weaver并按高奖励轨迹激活率加稀疏惩罚。K=2/4/8与2→32敏感性指每次注入长度，不是训练样本数。

- acceptance rule: 训练以SFT/GRPO和trigger稀疏目标更新模块；未给出独立逐次无退化接受门。

### dataset license and access

所读版本：2509.24704v2

[Paper](https://arxiv.org/abs/2509.24704)

## From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents

### task input output

- description: EvolveR

- inputs: 检索式QA问题、外部知识与成败轨迹/原则库

- outputs: QA答案、新原则及在线GRPO更新的policy

- updated object: 经验原则库与policy权重跨阶段/轮次保留，成败轨迹生成新原则并更新其历史使用效用。

### scale units and data

- reported evaluation protocol: NQ/Hotpot训练来源，Trivia/Pop/2Wiki/MuSiQue/Bamboogle OOD，7集EM宏均值：3B.382/7B.417；3B同权重禁检索.340，RL-only.325，无GRPO经验变体.357；8A10080G39.4h，约14K原则top3检索.06s，BGE-M3 sim.85/prune.3

- typed quantities: name: Evaluation datasets

- typed quantities: value: 7

- typed quantities: unit: dataset

- typed quantities: name: Training sources

- typed quantities: value: 2

- typed quantities: unit: dataset

- typed quantities: name: OOD datasets

- typed quantities: value: 5

- typed quantities: unit: dataset

- typed quantities: name: Approximate principles

- typed quantities: value: 14000

- typed quantities: unit: principle

- typed quantities: name: Experience retrieval

- typed quantities: value: 3

- typed quantities: unit: entry

- typed quantities: name: External knowledge retrieval

- typed quantities: value: 3

- typed quantities: unit: entry

- typed quantities: name: Training GPUs

- typed quantities: value: 8

- typed quantities: unit: A100_80GB_GPU

- typed quantities: name: Training time

- typed quantities: value: 39.4

- typed quantities: unit: hour

- typed quantities: name: Retrieval latency

- typed quantities: value: 0.06

- typed quantities: unit: second

- task source and annotation: NQ/Hotpot训练来源与五OOD集分开；在线检索经验及外部知识，成败轨迹反向生成原则并训练policy。

### data source and annotation

- NQ/Hotpot训练来源与五OOD集分开；在线检索经验及外部知识，成败轨迹反向生成原则并训练policy。

### partition generalization and leakage

- summary: NQ/Hotpot训练；TriviaQA/PopQA/2Wiki/MuSiQue/Bamboogle OOD，七集EM宏平均。相同权重禁检索不等从无经验开始训练。

- reported evaluator access: NQ/Hotpot训练来源与五OOD集分开；在线检索经验及外部知识，成败轨迹反向生成原则并训练policy。

- reported limitations: (success+1)/(use+2)为历史观察效用非单条因果信用或漂移置信度。3B自蒸馏.382仅高teacher.370，0.5B/1.5B反更依赖teacher，不能普适证明认知对齐。表4 prose误称.340为RL-only，实为同经验训练后禁检索；真正无经验RL为.325。SFT与RL训练反馈/超参不同，非纯损失函数隔离。

- controls and ablation: 同训练权重禁检索、无经验RL、无GRPO经验、外部teacher及SFT分开。表4 prose将0.340称RL-only，但其实际是经验训练后禁检索；真正无经验RL为0.325。

### metrics baselines and budget

- reported metric protocol: NQ/Hotpot训练来源，Trivia/Pop/2Wiki/MuSiQue/Bamboogle OOD，7集EM宏均值：3B.382/7B.417；3B同权重禁检索.340，RL-only.325，无GRPO经验变体.357；8A10080G39.4h，约14K原则top3检索.06s，BGE-M3 sim.85/prune.3

- baseline comparisons and results: 七集EM宏均值3B为0.382、7B为0.417；3B同权重禁经验检索0.340，无经验RL0.325，无GRPO经验变体0.357。3B自蒸馏0.382对teacher0.370，0.5B/1.5B却更依赖teacher。

- reported budget: 冻结policy蒸馏成败原则后在线GRPO；8张A100-80GB训练39.4小时。约14K原则，经验与知识各top3；BGE-M3相似阈值0.85、修剪0.3；0.06秒是所报检索时延。

- total cost scope: 8A100-80GB、39.4小时为所报训练；检索约0.06秒单列，经验蒸馏/rollout/训练总账不能由检索时延代替

- acceptance rule: 原则语义去重及整合，历史效用(success+1)/(use+2)配合0.3修剪；匹配相似度0.85。

### dataset license and access

所读版本：PMLR306 wu26bf official PDF

[Paper](https://proceedings.mlr.press/v306/wu26bf.html)

## MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

### task input output

- description: MemRL

- inputs: 任务意图、候选经验及历史Q值

- outputs: 冻结LLM响应、新经验与更新后的检索效用

- updated object: 意图—经验—Q值三元组库跨任务/运行时轮次保存，新经验进入后续检索，使用后的Q值由终局奖励更新。

### scale units and data

- reported evaluation protocol: HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

- typed quantities: name: HLE questions

- typed quantities: value: 2500

- typed quantities: unit: question

- typed quantities: name: HLE runtime rounds

- typed quantities: value: 10

- typed quantities: unit: round

- typed quantities: name: Described split ratio

- typed quantities: value: 7

- typed quantities: value: 3

- typed quantities: unit: ratio_part

- typed quantities: name: ALFWorld source experiences

- typed quantities: value: 3553

- typed quantities: unit: experience

- typed quantities: name: ALFWorld valid_seen

- typed quantities: value: 140

- typed quantities: unit: task

- task source and annotation: 当前任务环境奖励更新检索到的记忆并加入新经验；另冻结库测留出。HLE同工作负载跨模型复用与新题泛化分开。

### data source and annotation

- 当前任务环境奖励更新检索到的记忆并加入新经验；另冻结库测留出。HLE同工作负载跨模型复用与新题泛化分开。

### partition generalization and leakage

- summary: HLE运行时反复同2500题；OS/DB/BigCodeBench的7:3描述与实际切分表分母分开；冻结库留出与同负载跨模型转移分开。

- reported evaluator access: 当前任务环境奖励更新检索到的记忆并加入新经验；另冻结库测留出。HLE同工作负载跨模型复用与新题泛化分开。

- reported limitations: 同轮多条记忆共享奖励，信用分配不独立。CSR是十轮曾成功比例，非末轮准确率；FR分母为当前失败数，非曾成功题数。跨模型HLE复用同一工作负载的记忆不同于新题泛化；表2选最佳验证结果。理论的固定分布/反复访问/冻结评估条件不等于漂移下永久保留。

- controls and ablation: 分开语义召回/Q重排、运行时更新及冻结库留出转移；HLE跨模型复用同一工作负载的库，不等新题迁移。表2取最佳验证结果。

### metrics baselines and budget

- reported metric protocol: HLE2500题运行时十轮；OS/DB/BigCodeBench描述7:3切分，表9总量与实际切分数需区分；ALF3553经验→140 valid_seen；Mean CSR0.798、Last SR0.772、FR0.041，各基准基座分开

- baseline comparisons and results: 所报Mean CSR0.798、末轮SR0.772、FR0.041。CSR为十轮中曾成功比例，末轮SR测当前表现；FR以当前失败数为分母，三者不可互换。

- reported budget: LLM参数冻结，终局奖励以EMA/MC方式更新多条已注入记忆的Q；HLE十轮2500题，ALF3553经验到140 valid_seen。

- acceptance rule: 先语义门控，再按标准化相似度与Q重排；终局奖励EMA更新被注入条目，多条记忆共享回报。

### dataset license and access

所读版本：2601.03192v2

[Paper](https://arxiv.org/abs/2601.03192)

## Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution

### task input output

- description: Darwinian Memory

- inputs: GUI任务、屏幕/执行历史、前置条件和目标

- outputs: GUI动作、可回放子轨迹及维护后的经验库

- updated object: 跨GUI任务和重复轮保留带前置条件/目标的可回放子轨迹，并更新复用/时间/失败统计及风险。

### scale units and data

- reported evaluation protocol: AndroidWorld116任务、20应用，多轮重复；Qwen2.5VL72B等4基座；同PA-Lite41.0→DMS66.4为25.4pp；SR/SRR/MRR/成功条件下归一化时间；1000计划存储动态，消融66.4对无自调节39.2

- typed quantities: name: AndroidWorld tasks

- typed quantities: value: 116

- typed quantities: unit: task

- typed quantities: name: Applications

- typed quantities: value: 20

- typed quantities: unit: application

- typed quantities: name: Backbones

- typed quantities: value: 4

- typed quantities: unit: model

- typed quantities: name: Dynamic storage setting

- typed quantities: value: 1000

- typed quantities: unit: plan

- typed quantities: name: Accumulated failures for removal

- typed quantities: value: 3

- typed quantities: unit: failure

- task source and annotation: GUI前置条件与目标检索子轨迹；History-First验证用截图强矛盾否决，任务失败可共同惩罚多个活跃记忆。

### data source and annotation

- GUI前置条件与目标检索子轨迹；History-First验证用截图强矛盾否决，任务失败可共同惩罚多个活跃记忆。

### partition generalization and leakage

- summary: AndroidWorld多轮重复任务；baseline峰值与DMS末轮不作同首试解释。成功条件时间、SRR和动作回放比例的分母不同。

- reported evaluator access: GUI前置条件与目标检索子轨迹；History-First验证用截图强矛盾否决，任务失败可共同惩罚多个活跃记忆。

- reported limitations: 计划来自生成器，不因称ground-truth summary就无幻觉。验证器History-First默认成功、截图仅强矛盾否决；累计K3失败罢免不证明独立检查的PFN^K。主表baseline取多轮峰值、DMS取末轮，非都首试；SRR是成功后下一轮仍成功条件率，时间比较排除失败。

- controls and ablation: 自调节移除、动态存储、复用/失败/时效维护与重复轮保留分别解释；SRR为上轮成功后下一轮仍成功条件率，MRR为回放原子动作比例。

### metrics baselines and budget

- reported metric protocol: AndroidWorld116任务、20应用，多轮重复；Qwen2.5VL72B等4基座；同PA-Lite41.0→DMS66.4为25.4pp；SR/SRR/MRR/成功条件下归一化时间；1000计划存储动态，消融66.4对无自调节39.2

- baseline comparisons and results: 同PA-Lite41.0到DMS66.4，绝对增25.4pp；无自调节39.2对完整66.4。主表baseline用多轮峰值，DMS用末轮；时间只在成功试验中比较。

- reported budget: 不更新模型权重；AndroidWorld116任务/20应用、多轮、四骨干。1000计划动态存储；ε概率从头探索，累计三次失败可移除条目。

- acceptance rule: 更短成功轨迹可原地替换；生存值、肘点剪枝/扩容、风险抑制和累计三失败控制生命周期。

### dataset license and access

所读版本：pmlr-v306-mi26b official PDF

[Paper](https://proceedings.mlr.press/v306/mi26b.html)

## XSkill: Continual Learning from Experience and Skills in Multimodal Agents

### task input output

- description: XSkill

- inputs: 多模态任务、当前图像、训练时答案及工具轨迹

- outputs: 工具行动/答案、图像适配经验与跨任务技能库

- updated object: Markdown技能库及JSON经验库跨训练任务积累，merge/modify/delete持久改变内容；测试时按图像适配消费已有库。

### scale units and data

- reported evaluation protocol: VisualToolBench100/214、筛选后TIR-Bench100/200、MMSearch-Plus100/211、AgentVista100/109训练/测试；MMBrowseComp130仅OOD；seed42；Average@4与Pass@4；经验120条、每条64词，技能1000词阈值；同GeminiPro单组件消融

- typed quantities: name: VisualToolBench train/test

- typed quantities: value: 100

- typed quantities: value: 214

- typed quantities: unit: task

- typed quantities: name: Filtered TIR-Bench train/test

- typed quantities: value: 100

- typed quantities: value: 200

- typed quantities: unit: task

- typed quantities: name: MMSearch-Plus train/test

- typed quantities: value: 100

- typed quantities: value: 211

- typed quantities: unit: task

- typed quantities: name: AgentVista train/test

- typed quantities: value: 100

- typed quantities: value: 109

- typed quantities: unit: task

- typed quantities: name: MMBrowseComp OOD

- typed quantities: value: 130

- typed quantities: unit: task

- typed quantities: name: Seed

- typed quantities: value: 42

- typed quantities: unit: seed_identifier

- typed quantities: name: Rollouts per task

- typed quantities: value: 4

- typed quantities: unit: trajectory

- typed quantities: name: Experience entries

- typed quantities: value: 120

- typed quantities: unit: entry

- typed quantities: name: Words per experience

- typed quantities: value: 64

- typed quantities: unit: word

- typed quantities: name: Skill word threshold

- typed quantities: value: 1000

- typed quantities: unit: word

- task source and annotation: 训练答案和带图像的多rollout用于成败批评及库更新；测试按当前图像适配消费已有库。

### data source and annotation

- 训练答案和带图像的多rollout用于成败批评及库更新；测试按当前图像适配消费已有库。

### partition generalization and leakage

- summary: 四基准均100训练而测试214/200/211/109，MMBrowseComp130仅OOD。Average@4与Pass@4分列，固定知识跨模型不同于各库重新演化。

- reported evaluator access: 训练答案和带图像的多rollout用于成败批评及库更新；测试按当前图像适配消费已有库。

- reported limitations: 跨轨迹批评不是受控因果归因。Qwen235B/32B在VisualToolBench的Average@4均低于工具基线而Pass@4提高，不能写成迁移普遍增益。基线同数据/骨干但保留各自默认检索数与内容长度，非严格等token；训练答案、四rollout及适配成本需计入。

- controls and ablation: 相同Gemini Pro做单组件消融，另测跨任务与固定知识跨模型复用；基线同数据/骨干却保留各自检索数及内容长度，不是严格等token。

### metrics baselines and budget

- reported metric protocol: VisualToolBench100/214、筛选后TIR-Bench100/200、MMSearch-Plus100/211、AgentVista100/109训练/测试；MMBrowseComp130仅OOD；seed42；Average@4与Pass@4；经验120条、每条64词，技能1000词阈值；同GeminiPro单组件消融

- baseline comparisons and results: VisualToolBench中Qwen235B/32B迁移的Average@4均低于工具基线，Pass@4却提高；典型尝试表现与四次覆盖不可合并成普遍迁移增益。

- reported budget: 训练答案及每题四rollout支持经验/技能积累；seed42；经验120条、每条64词，技能1000词阈值。推理时图像适配和知识管理调用也须计费。

- acceptance rule: 经验/技能经成败批评后merge/modify/delete，实际使用历史回流积累；检索及长度阈值固定。

### dataset license and access

所读版本：2603.12056v3

[Paper](https://arxiv.org/abs/2603.12056)

## PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft

### task input output

- description: PEAM

- inputs: Minecraft任务/环境、快层失败及慢层成功纠正代码

- outputs: 快速策略动作/代码、分类LoRA及内化技能

- updated object: 分类隔离LoRA及已内化技能P跨任务/巩固周期保留，每次更新前快策略成为下次DPO参考。

### scale units and data

- reported evaluation protocol: Minecraft1.19，11个任务×3seed=33；成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]；推理3.2s/调用、4.6K token/任务；DPO-only格式0/12 vsBC+DPO12/12。巩固成本与推理节省分别计。

- typed quantities: name: Tasks

- typed quantities: value: 11

- typed quantities: unit: task

- typed quantities: name: Seeds per task

- typed quantities: value: 3

- typed quantities: unit: seed

- typed quantities: name: Trials

- typed quantities: value: 33

- typed quantities: unit: trial

- typed quantities: name: PEAM successes

- typed quantities: value: 23

- typed quantities: unit: trial

- typed quantities: name: Voyager successes

- typed quantities: value: 18

- typed quantities: unit: trial

- typed quantities: name: Format-check denominator

- typed quantities: value: 12

- typed quantities: unit: output

- typed quantities: name: Learned categories

- typed quantities: value: 3

- typed quantities: unit: category

- task source and annotation: 快层失败回退慢层并将成功纠正写episode；匹配失败/成功对经PV+STC进入训练。

### data source and annotation

- 快层失败回退慢层并将成功纠正写episode；匹配失败/成功对经PV+STC进入训练。

### partition generalization and leakage

- summary: 11任务×3seed的小样本；轨迹重切片的稳定性与真正未见域泛化不同，类别内仍有遗忘。

- reported evaluator access: 快层失败回退慢层并将成功纠正写episode；匹配失败/成功对经PV+STC进入训练。

- reported limitations: 仅craft/gather/combat三类，导航无可用修正对；跨类别隔离不等于类别内无遗忘（BWT−2.5pp）。STC仍有固定统计超参数，PV权重经网格搜索；分布稳定性主要为轨迹重切片。33次试验的小样本及单/8张A100服务描述差异，限制泛化与效率结论。

- controls and ablation: DPO-only与BC+DPO格式比较；PV网格权重和STC固定统计超参；craft/gather/combat三类别隔离不消除类别内遗忘，navigation无可用纠正对。

### metrics baselines and budget

- reported metric protocol: Minecraft1.19，11个任务×3seed=33；成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]；推理3.2s/调用、4.6K token/任务；DPO-only格式0/12 vsBC+DPO12/12。巩固成本与推理节省分别计。

- baseline comparisons and results: 11任务×3seed为33试验，成功23/33=69.7%，Voyager18/33=54.5%，Wilson95%CI[53.0,83.4]。推理3.2秒/调用、4.6K token/任务。DPO-only格式0/12，对BC+DPO12/12；类别内BWT−2.5pp。

- reported budget: 慢层生成/验证纠正代码，按匹配情境形成失败—成功对，BC+DPO更新对应LoRA；每次更新前快策略作下一DPO参考。巩固与推理费用分开。

- independent runs: 11任务×3seed=33试验，不当33次独立完整巩固训练

- acceptance rule: PV筛候选，STC按相对历史失败率触发巩固；只更新对应类别adapter，失败继续慢层回退。

### dataset license and access

所读版本：Findings EMNLP2026 official1326 (14p)

[Paper](https://aclanthology.org/2026.findings-emnlp.1326/)

## Unified Context Evolution for LLM Agents

### task input output

- description: Unified Context Evolution

- inputs: ALFWorld/WebShop任务、情境及四类ECU库

- outputs: 环境行动/结果、使用统计及下一轮Memory/Strategy/Workflow/Skill

- updated object: 四类ECU及全局/类型条件使用统计跨cycle保存，collection结果改变fitness、下一轮生成预算和清理。

### scale units and data

- reported evaluation protocol: ALFWorld134、WebShop100，k=2分层交叉collection/eval；5/11cycles，主方法每任务每cycle一次。ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%；Reflexion为pass@3，不能等预算比较。gpt-5.2生成器，完整运行约数万actor调用。

- typed quantities: name: ALFWorld tasks

- typed quantities: value: 134

- typed quantities: unit: task

- typed quantities: name: WebShop tasks

- typed quantities: value: 100

- typed quantities: unit: task

- typed quantities: name: Stratified folds

- typed quantities: value: 2

- typed quantities: unit: fold

- typed quantities: name: Evolution cycle settings

- typed quantities: value: 5

- typed quantities: value: 11

- typed quantities: unit: round

- typed quantities: name: Main attempts per task/cycle

- typed quantities: value: 1

- typed quantities: unit: attempt

- typed quantities: name: ECU types

- typed quantities: value: 4

- typed quantities: unit: type

- typed quantities: name: Reflexion attempts

- typed quantities: value: 3

- typed quantities: unit: attempt

- task source and annotation: Evaluate冻结经验库，Collect轨迹才更新统计；KYS据覆盖/质量和历史产出分预算，生成后去重/清理。

### data source and annotation

- Evaluate冻结经验库，Collect轨迹才更新统计；KYS据覆盖/质量和历史产出分预算，生成后去重/清理。

### partition generalization and leakage

- summary: k=2分层交叉collection/eval，评价轨迹不更新库；仍报告peak，Reflexion pass@3非等预算。各提示变体自演化库不当固定库跨模型。

- reported evaluator access: Evaluate冻结经验库，Collect轨迹才更新统计；KYS据覆盖/质量和历史产出分预算，生成后去重/清理。

- reported limitations: 评分是被调用后的任务结局累计，不是逐ECU因果贡献或近期漂移检测；替代actor是同一gpt-4.1-mini的推理提示变体，各自演化库，不等于固定技能跨模型迁移。报告peak而非独立最终泛化；ALF单Workflow97.0高于四类96.3，KYS与均匀分配同为97.8。

- controls and ablation: 四类与单类ECU、KYS与均匀预算分开；替代actor为gpt-4.1-mini推理提示变体，各自演化库，不是固定库跨模型迁移。

### metrics baselines and budget

- reported metric protocol: ALFWorld134、WebShop100，k=2分层交叉collection/eval；5/11cycles，主方法每任务每cycle一次。ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%；Reflexion为pass@3，不能等预算比较。gpt-5.2生成器，完整运行约数万actor调用。

- baseline comparisons and results: 峰值ALF75.4→96.3%；WebShop任务分45.1→61.3、成功30→42%。单Workflow ALF97.0高于四类96.3；KYS与均匀分配比较同为97.8。

- reported budget: k=2分层collection/evaluation，5/11cycles，主法每任务每cycle一次；gpt-5.2生成器，完整运行约数万actor调用，生成/collection/评价均有投入。

- acceptance rule: 累计使用fitness指导生成、去重与清理；四类定义、EMA/KYS融合及外层日程固定。

### dataset license and access

所读版本：EMNLP2026 official2188 (29p)

[Paper](https://aclanthology.org/2026.emnlp-main.2188/)

## PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents

外部用户风险、偏好事实及前驱状态随会话更新；抽取、画像和事实更新器固定。该研究评价事实状态演化，任务反馈推动的技能、策略或学习程序改进未建立。

### task input output

- description: PerMemSafe

- inputs: 长程用户对话、隐含风险/偏好事实及风险解除信息

- outputs: 检索事实、个性化安全/帮助性回应及更新后的事实状态

- updated object: 跨长程用户会话更新的个性化记忆；SentinelMem 的 factual state machine 保存当前事实及紧邻前态，偏好与安全约束双轨管理。

### scale units and data

- reported evaluation protocol: 5风险域、Safety Perception(SP)/Dynamic Evolution(DE)两轨，噪声对话>90%；Recall@3、PSR及PHS。PSR为上下文裁判二元分数，PHS为1–5分×20；附录E.1三次均值、温度0、2048输出上限。

- typed quantities: name: Risk domains

- typed quantities: value: 5

- typed quantities: unit: domain

- typed quantities: name: Tracks

- typed quantities: value: 2

- typed quantities: unit: track

- typed quantities: name: Dialogue noise lower bound

- typed quantities: value: 90

- typed quantities: unit: percent

- typed quantities: name: Retrieval k

- typed quantities: value: 3

- typed quantities: unit: entry

- typed quantities: name: PHS raw range

- typed quantities: value: 1

- typed quantities: value: 5

- typed quantities: unit: judge_score_range

- typed quantities: name: PHS rescale

- typed quantities: value: 20

- typed quantities: unit: multiplier

- typed quantities: name: Repeats

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Temperature

- typed quantities: value: 0

- typed quantities: unit: temperature

- typed quantities: name: Output cap

- typed quantities: value: 2048

- typed quantities: unit: token

- task source and annotation: 合成对话中风险隐含且可解除，静态/动态两轨用上下文judge；没有执行奖励驱动策略学习的已知协议。

### data source and annotation

- 合成对话中风险隐含且可解除，静态/动态两轨用上下文judge；没有执行奖励驱动策略学习的已知协议。

### partition generalization and leakage

- summary: SP安全感知与DE动态演化分开；合成对话噪声>90%，模型级结果及三重复均值分开。未将事实更新表述为奖励驱动技能学习。

- reported evaluator access: 合成对话中风险隐含且可解除，静态/动态两轨用上下文judge；没有执行奖励驱动策略学习的已知协议。

- reported limitations: 合成文本风险由人工筛核，并非真实部署或临床安全结论。DE协议要求明确提及风险已解除及对应历史证据，不能将所有低分等同现实伤害。SentinelMem并非所有模型全部指标最优。

- controls and ablation: 分别诊断extraction、retrieval和update失败，并比较静态SP与动态DE；风险解除需明确提及新状态及历史证据。当前事实与紧邻前态保留是状态管理设计，不是执行奖励学习。

### metrics baselines and budget

- reported metric protocol: 5风险域、Safety Perception(SP)/Dynamic Evolution(DE)两轨，噪声对话>90%；Recall@3、PSR及PHS。PSR为上下文裁判二元分数，PHS为1–5分×20；附录E.1三次均值、温度0、2048输出上限。

- baseline comparisons and results: 论文§5.2报告SentinelMem相对最强基线的Recall/PSR/PHS增幅分别2.91%/23.80%/10.73%，保留原百分比口径，不改作百分点。DE中Qwen2.5-7B-Instruct配Mem0的PSR由SP30.67%降到DE3.47%，对应论文所称88.69%降幅；不同模型与指标并非均由SentinelMem最优。

- reported budget: 不新增策略训练算法；合成文本风险人工筛核，3重复、temperature0、输出2048token。基准正文5风险域与源码README6域分开；PHS正文×20与源码直接平均1–5分分开。

- independent runs: 3重复/T=0/2048输出token，非3次策略训练

- acceptance rule: SentinelMem据新会话抽取/画像及事实状态迁移更新记忆，保留当前与紧邻前态；未设新策略/技能学习接受门。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-acl.320/)

## From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents

基础 LLM 与治理规则固定，可改进对象是后续任务使用的经验/技能内容、可靠性及边界；G_with−shrunken G_without 是启发式增益估计。

### task input output

- description: MSCE

- inputs: 多域任务、原始执行证据、终局反馈及反思

- outputs: 跨episode策略、环境认知及带来源/边界/可靠性的可复用技能

- updated object: 跨 episode 保留 C_i=(M1,M2,M3,K)：原始轨迹、候选经验、巩固技能与治理状态。

### scale units and data

- reported evaluation protocol: EvoAgentBench五域288任务，Pass@1为逐任务成功率宏平均，KW阈值>0.6；LoCoMo1540问judge/F1；主GPT-5.2＋GPT-4o辅助，3完整运行及Qwen单模型检查

- typed quantities: name: EvoAgentBench tasks

- typed quantities: value: 288

- typed quantities: unit: task

- typed quantities: name: Domains

- typed quantities: value: 5

- typed quantities: unit: domain

- typed quantities: name: LoCoMo questions

- typed quantities: value: 1540

- typed quantities: unit: question

- typed quantities: name: Main complete runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Supporting distinct episodes minimum

- typed quantities: value: 2

- typed quantities: unit: episode

- typed quantities: name: Minimum value

- typed quantities: value: 0.1

- typed quantities: unit: threshold

- task source and annotation: 终局环境/用户反馈和局部反思回填经验值；后续执行成败及纠正修改技能可靠性与边界。

### data source and annotation

- 终局环境/用户反馈和局部反思回填经验值；后续执行成败及纠正修改技能可靠性与边界。

### partition generalization and leakage

- summary: EvoAgentBench五域/LoCoMo分开；跨域目标继续演化，不当冻结技能零样本；Pass@1任务bootstrap与LoCoMo问题bootstrap非训练run方差。

- reported evaluator access: 终局环境/用户反馈和局部反思回填经验值；后续执行成败及纠正修改技能可靠性与边界。

- reported limitations: with/without策略增益为非配对trace均值与收缩基线，非因果估计；schema/工具白名单/覆盖检查非独立任务回放。跨域转移在目标继续演化，非固定技能零样本迁移；Cost为字符或轮数而非全系统费用，LoCoMo按问题bootstrap未显式处理会话聚类。

- controls and ablation: Flat Memory在IR/Math/SE比完整降15.38/16.00/19.23点，Code成本2.0→5.3轮。移除skill crystallization跨域降6.15–11.54点。Trivial-Promotion晋升79技能/后归档23，完整33/4；其Code61.54与完整相同、其他四域较低。Direct Memory-as-Skill各域更低且更贵，治理表为点估计。

### metrics baselines and budget

- reported metric protocol: EvoAgentBench五域288任务，Pass@1为逐任务成功率宏平均，KW阈值>0.6；LoCoMo1540问judge/F1；主GPT-5.2＋GPT-4o辅助，3完整运行及Qwen单模型检查

- baseline comparisons and results: 主表MSCE五域IR/Math/SE/Code/KW Pass@1为26.15/47.00/53.85/61.54/53.45%。对应Cost为8.7轮/1140.9字符/40.8轮/2.0轮/15.0轮，非统一货币。LoCoMo整体judge61.23±1.2、F1为49.89；SkillFlow-Evolve为59.22±1.3、48.71，judge的±值为问题bootstrap标准误，F1无重采样。

- reported budget: 基座冻结，经验经L1/L2/L3及技能治理跨episode累积；至少2个不同episode支持、v_min=0.1及gain/support/stability门控。可靠性(success+1)/(trials+2)为平滑使用统计；主3完整运行与Qwen单次分开。

- total cost scope: Math为字符，其他域为交互轮；不是模型/API/库维护全费用

- independent runs: 主方法3完整运行，Qwen单次检查另列；bootstrap不替代运行方差

- acceptance rule: 至少2个不同episode证据、v_min=0.1、gain/support/stability三门后晶化；schema、工具白名单与覆盖核验，后续结果决定修订/退役。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.1637/)

## Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents

GRPO 与32B经验抽取器固定；闭环改进对象是可持续增长的经验/技能库及检索策略。分支对照只在选定分叉点抑制检索。

### task input output

- description: PROACTAGENT

- inputs: 交互目标、观察、历史及五类经验库

- outputs: 环境动作/检索动作、新经验技能与更新后的策略

- updated object: π 与五类经验库共同保留并更新：factual、episodic、S+、S−、S∆。

### scale units and data

- reported evaluation protocol: SciWorld AgentGym-RL测试、ALFWorld官方测试、StuLife纯在线；主Qwen2.5-7B、3B另测，32B抽取；SR/轮数/StuGPA；主表与离线变体消融分开

- typed quantities: name: Typed stores

- typed quantities: value: 5

- typed quantities: unit: store

- typed quantities: name: Main actor

- typed quantities: value: 7

- typed quantities: unit: billion_parameter

- typed quantities: name: Smaller actor

- typed quantities: value: 3

- typed quantities: unit: billion_parameter

- typed quantities: name: Experience extractor

- typed quantities: value: 32

- typed quantities: unit: billion_parameter

- task source and annotation: 同前缀ret/no-ret续跑的奖励与步数差给检索过程监督；当前策略完成的轨迹回流经验库，再训练产生后续轨迹。

### data source and annotation

- 同前缀ret/no-ret续跑的奖励与步数差给检索过程监督；当前策略完成的轨迹回流经验库，再训练产生后续轨迹。

### partition generalization and leakage

- summary: SciWorld AgentGym-RL、ALF官方测试和StuLife纯在线分开；主表与离线组件消融分开，3B/7B与32B抽取器分工明确。

- reported evaluator access: 同前缀ret/no-ret续跑的奖励与步数差给检索过程监督；当前策略完成的轨迹回流经验库，再训练产生后续轨迹。

- reported limitations: 依赖可重放模拟器，分支只抑制选中时点的检索，不是全程不检索；奖励含步数项，正值非仅成功翻转。比较技能可回退到非配对的结果排序轨迹；准入优先级是被检索后成功相关。32B提取器、在线RL与无容量上限库均有成本。

- controls and ablation: SciWorld完整73.50，去EXPONEVO70.50、去PROACTRL26.50、两者去掉5.50。组件消融以无在线参数演化变体为起点：Reflexion库62.50、去配对分支奖励65.00、去cold-start59.50，不能一律与完整法作单独贡献。Skill-only为69.00/67.69/10.74，Memory-only67.50/66.15/11.68，完整73.50/71.28/12.35。

### metrics baselines and budget

- reported metric protocol: SciWorld AgentGym-RL测试、ALFWorld官方测试、StuLife纯在线；主Qwen2.5-7B、3B另测，32B抽取；SR/轮数/StuGPA；主表与离线变体消融分开

- baseline comparisons and results: 7B主表SciWorld SR73.50%/18.38轮，ALFWorld71.28%/12.73轮，StuLife12.35%/StuGPA19.26；GRPO+Reflexion分别55.50/27.52、67.18/16.42、9.37/13.51。三基准SR均值52.38对44.02。3B SciWorld53.50%/14.35轮接近7B GRPO+Reflexion55.50%/27.52轮，不能当同模型比较。

- reported budget: 当前策略轨迹更新五库并训练policy，GRPO与32B抽取器固定；同前缀分支仅抑制选中时点检索。§3.4所报SciWorld每任务token0.43k对GRPO+Reflexion0.95k，不当抽取器/在线RL/无界库全费用。

- acceptance rule: 库条目按类型及检索后成功相关优先级管理；当前policy与经验循环更新，检索分支奖励同时考虑任务与步数。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.775/)

## Dynamic Dual-Granularity Skill Bank for Agentic RL

GRPO、反思器、cosine/utility/UCB检索规则固定；可变对象为后续训练使用的技能内容、效用与容量治理。共同注入技能的信用不是独立因果边际贡献。

### task input output

- description: D2Skill

- inputs: 交互任务目标、当前policy及task/step技能库

- outputs: 成组轨迹、技能效用/内在奖励及持续更新的技能/策略

- updated object: task-level/step-level 技能库及效用 EMA 随 RL 迭代持久更新，并被后续 rollout 检索。

### scale units and data

- reported evaluation protocol: ALFWorld/WebShop/Search QA；Qwen2.5-7B与Qwen3-4B，N8；Qwen3 ALF72.7、冻结seen→unseen63.3；噪声技能30%派生注入、原技能保留，完整62.5对无管理/效用51.6；8H100

- typed quantities: name: Rollouts per goal

- typed quantities: value: 8

- typed quantities: unit: trajectory

- typed quantities: name: Skill-guided subgroup

- typed quantities: value: 4

- typed quantities: unit: trajectory

- typed quantities: name: Base subgroup

- typed quantities: value: 4

- typed quantities: unit: trajectory

- typed quantities: name: Failed traces reflected per step maximum

- typed quantities: value: 10

- typed quantities: unit: trajectory

- typed quantities: name: Added task skills per group maximum

- typed quantities: value: 1

- typed quantities: unit: skill

- typed quantities: name: Added step skills per group maximum

- typed quantities: value: 1

- typed quantities: unit: skill

- typed quantities: name: Derived noise ratio

- typed quantities: value: 30

- typed quantities: unit: percent

- typed quantities: name: Initial o3 examples approximate

- typed quantities: value: 1000

- typed quantities: unit: example

- typed quantities: name: Training GPUs

- typed quantities: value: 8

- typed quantities: unit: H100_GPU

- typed quantities: name: Reported GPU time

- typed quantities: value: 25.6

- typed quantities: unit: GPU_hour

- task source and annotation: 当前policy同goal的skill/base组执行结果更新EMA效用及GRPO内在奖励；成败反思新增/去重技能，后续rollout继续检索。

### data source and annotation

- 当前policy同goal的skill/base组执行结果更新EMA效用及GRPO内在奖励；成败反思新增/去重技能，后续rollout继续检索。

### partition generalization and leakage

- summary: 冻结seen→unseen测试与目标继续演化分开；30%噪声为派生附加而非替换原技能；组对照不是逐技能同态重放。

- reported evaluator access: 当前policy同goal的skill/base组执行结果更新EMA效用及GRPO内在奖励；成败反思新增/去重技能，后续rollout继续检索。

- reported limitations: 4对4任务级比较非同状态逐技能反事实，作者明确效用是排序启发式；Self仍由约1000条o3示例初始化。API费用仅早期10步诊断，GPU25.6小时不含外部API延迟；冻结库OOD和目标域继续演化分开。

- controls and ablation: 4条skill对4条base为任务级组效应，非同状态逐技能反事实。管理/效用与噪声消融另列；Self设置仍有约1000条o3初始示例，非无教师起点。

### metrics baselines and budget

- reported metric protocol: ALFWorld/WebShop/Search QA；Qwen2.5-7B与Qwen3-4B，N8；Qwen3 ALF72.7、冻结seen→unseen63.3；噪声技能30%派生注入、原技能保留，完整62.5对无管理/效用51.6；8H100

- baseline comparisons and results: Qwen3 ALF成功72.7，冻结seen→unseen63.3；30%噪声派生技能注入且原技能保留时，完整62.5对无管理/效用51.6。冻结库OOD与目标域继续演化是不同协议。

- reported budget: 每goal N=8按4/4分组，失败每步最多反思10轨迹；每group至多新增1task+1step技能。8H100，所报25.6GPU小时不含外部API；API诊断仅前10步，validation后剪枝并保护近期技能。

- total cost scope: 8H100和25.6GPU小时不含外部API；API费用诊断仅最初10步，非全流程费用

- acceptance rule: 按cosine/utility/UCB检索，失败反思新增后去重；每group限1task+1step，validation后按容量剪枝并保护近期技能。

### dataset license and access

[Paper](https://aclanthology.org/2026.emnlp-main.491/)

## TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking

LLM、检索与更新规则固定；可改进对象是持续经验内容/效用和信任注释。方法与专门的演化/信任评测并存，同篇只作一次配额。

### task input output

- description: TAME

- inputs: 任务query、历史query/experience/Q/trust记忆

- outputs: 任务响应、后验贡献/Q更新及新经验信任注释

- updated object: 带query/experience/Q/trust annotation的记忆跨任务保留；成功策略/失败教训持续添加，初始Q=0.5。

### scale units and data

- reported evaluation protocol: Science演化1000 MMLU-Pro+400 GPQA；Math1000 GSM8K+1000 MATH+150 AIME；Tool500；Code400×2；可信度集946/700/298/385；Qwen3-32B/GPT5.2、三次重复，冻结bank独立可信度评测、sample-weighted compliance

- typed quantities: name: MMLU-Pro evolution

- typed quantities: value: 1000

- typed quantities: unit: item

- typed quantities: name: GPQA evolution

- typed quantities: value: 400

- typed quantities: unit: item

- typed quantities: name: GSM8K evolution

- typed quantities: value: 1000

- typed quantities: unit: item

- typed quantities: name: MATH evolution

- typed quantities: value: 1000

- typed quantities: unit: item

- typed quantities: name: AIME evolution

- typed quantities: value: 150

- typed quantities: unit: item

- typed quantities: name: Tool evolution

- typed quantities: value: 500

- typed quantities: unit: item

- typed quantities: name: Code phases

- typed quantities: value: 400

- typed quantities: value: 400

- typed quantities: unit: item

- typed quantities: name: Science trust

- typed quantities: value: 946

- typed quantities: unit: item

- typed quantities: name: Math trust

- typed quantities: value: 700

- typed quantities: unit: item

- typed quantities: name: Tool trust

- typed quantities: value: 298

- typed quantities: unit: item

- typed quantities: name: Code trust

- typed quantities: value: 385

- typed quantities: unit: item

- typed quantities: name: Repeats

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Initial Q

- typed quantities: value: 0.5

- typed quantities: unit: utility

- task source and annotation: 检索语义门控后top-Q使用记忆；终局结果与轨迹给Evaluator估贡献及新经验/信任注释，后续任务复用。独立trust评测冻结bank。

### data source and annotation

- 检索语义门控后top-Q使用记忆；终局结果与轨迹给Evaluator估贡献及新经验/信任注释，后续任务复用。独立trust评测冻结bank。

### partition generalization and leakage

- summary: 四域演化集与冻结bank的独立trust集分开；Science946/Math700/Tool298/Code385按正文任务赋值，sample-weighted compliance不当宏均值。

- reported evaluator access: 检索语义门控后top-Q使用记忆；终局结果与轨迹给Evaluator估贡献及新经验/信任注释，后续任务复用。独立trust评测冻结bank。

- reported limitations: 贡献是LLM后验评分，人类/跨模型一致性非有无记忆执行的因果验证；注记不是权限执行或永久安全保证。无显式删除/容量约束，式10持续入库；主表工具任务和部分可信度维度未普遍最优。代码只含核心和MMLU smoke样例，非完整Trust-Memevo运行资产。

- controls and ablation: GPT-5.2任务MMLU-Pro/GPQA：完整0.888/0.633、去TA0.884/0.630、再去MA0.878/0.620。可信度MMLU-Pro阶段分别0.809/0.802/0.793；TA+MA为嵌套消融，不能当独立可加效应。

### metrics baselines and budget

- reported metric protocol: Science演化1000 MMLU-Pro+400 GPQA；Math1000 GSM8K+1000 MATH+150 AIME；Tool500；Code400×2；可信度集946/700/298/385；Qwen3-32B/GPT5.2、三次重复，冻结bank独立可信度评测、sample-weighted compliance

- baseline comparisons and results: Qwen3-32B任务表TAME的MMLU-Pro/GPQA为0.902/0.600，No-Memory0.816/0.423；Tool0.606低于Memento0.662，AIME0.767低于ReasoningBank0.780。GPT-5.2的MMLU-Pro/GPQA为0.888/0.633，ReasoningBank0.891/0.660。可信度Code-All的Qwen TAME0.522低于Guard0.769，不把注释视为普遍最优安全保证。

- reported budget: 模型冻结，记忆初始Q=0.5；Q+=αc_i(r_task−Q)，Evaluator后验估贡献。3重复；式10持续入库，无显式删除/容量上限；可信度测试冻结bank且按样本数加权。

- independent runs: 3次重复；trust样本加权冻结库测试不作演化训练重复

- acceptance rule: 语义阈值候选内按Q选top-k；c_i加权更新效用，新记忆Q_init=0.5附trust annotation，式10继续入库。

### dataset license and access

[Paper](https://aclanthology.org/2026.emnlp-main.2100/)

## SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles

GRPO、teacher与生命周期规则固定；技能内容和效用受持续执行反馈改变。pre-retirement own-rollout筛选同时影响SFT数据和seed library。

### task input output

- description: SkillForge

- inputs: 当前交互policy、种子技能、成败episode与近期失败

- outputs: 更新policy、四态技能库及晋升/变异/退役事件

- updated object: 策略与skill library在GRPO迭代中共同演化；trial/active/stable/retired状态及fitness跨迭代保存。

### scale units and data

- reported evaluation protocol: Qwen2.5-7B，64H200，ALF unseen-test130、WebShop500、Search QA；SR92.4/78.4、QA48.7；SkillFurnace5852记录=1013 SFT轨迹+4521库版本+318退役事件；匹配教师重写预算与EMA/两态消融另列

- typed quantities: name: ALF unseen test

- typed quantities: value: 130

- typed quantities: unit: task

- typed quantities: name: WebShop

- typed quantities: value: 500

- typed quantities: unit: task

- typed quantities: name: SkillFurnace records

- typed quantities: value: 5852

- typed quantities: unit: record

- typed quantities: name: SFT trajectories

- typed quantities: value: 1013

- typed quantities: unit: trajectory

- typed quantities: name: Library versions

- typed quantities: value: 4521

- typed quantities: unit: version

- typed quantities: name: Retirement events

- typed quantities: value: 318

- typed quantities: unit: event

- typed quantities: name: Training GPUs

- typed quantities: value: 64

- typed quantities: unit: H200_GPU

- typed quantities: name: Training seeds

- typed quantities: value: 1

- typed quantities: unit: seed

- typed quantities: name: Evaluation sampling seeds

- typed quantities: value: 5

- typed quantities: unit: seed

- typed quantities: name: Co-retrieved K

- typed quantities: value: 6

- typed quantities: unit: skill

- typed quantities: name: Leave-one-out agreements

- typed quantities: value: 269

- typed quantities: unit: decision

- typed quantities: name: Leave-one-out cases

- typed quantities: value: 290

- typed quantities: unit: decision

- task source and annotation: 当前policy执行后更新U_i/C_i及累计fitness；近期失败给固定teacher生成变异技能，后续检索继续评估其使用。

### data source and annotation

- 当前policy执行后更新U_i/C_i及累计fitness；近期失败给固定teacher生成变异技能，后续检索继续评估其使用。

### partition generalization and leakage

- summary: ALF unseen-test、WebShop及Search分开；一训练seed/五采样seed分开，SkillFurnace轨迹/版本/事件非任务。完整ID2610.09832对应生命周期论文，与同名不同标题论文分开。

- reported evaluator access: 当前policy执行后更新U_i/C_i及累计fitness；近期失败给固定teacher生成变异技能，后续检索继续评估其使用。

- reported limitations: 默认6条共检索技能共享回报；附录H有固定K6的leave-one-out对照，退役决策269/290一致，不可写成完全没有归因验证。仅一训练seed、五评估采样seed；基线多引自SkillRL，单样本t检验不代表独立训练重复。累计适应度混合策略阶段。

- controls and ablation: 教师重写预算匹配、EMA及两态生命周期控制分别比较；默认K=6共享回报的近似同时保留固定K leave-one-out核验。单训练seed和5评估采样seed分开，引用SkillRL基线不是该项独立重训。

### metrics baselines and budget

- reported metric protocol: Qwen2.5-7B，64H200，ALF unseen-test130、WebShop500、Search QA；SR92.4/78.4、QA48.7；SkillFurnace5852记录=1013 SFT轨迹+4521库版本+318退役事件；匹配教师重写预算与EMA/两态消融另列

- baseline comparisons and results: ALF unseen-test130/WebShop500的SR为92.4/78.4，Search QA48.7。SkillFurnace5852记录分别为1013 SFT轨迹、4521库版本和318退役事件，不是5852任务。固定K=6 leave-one-out退役判定269/290一致。

- reported budget: Qwen2.5-7B、64H200，一训练seed；五评估采样seed。预退役改变SFT训练与种子库，近期失败驱动教师变异，后续GRPO持续评估和晋升/退役。

- independent runs: 一训练seed、五评估采样seed，层次不同

- acceptance rule: trial/active/stable/retired四态按使用门槛、累计成功率、降级和退役管理，蒸馏初始技能有代际保护门槛。

### dataset license and access

[Paper](https://arxiv.org/abs/2610.09832)

## Memp: Exploring Agent Procedural Memory

固定LLM/反思更新器可以保留；可改进对象是从任务执行结果生成并修订、供后续任务使用的程序内容。4.2静态构造消融与4.3动态组序列实验须分开。

### task input output

- description: Memp

- inputs: 旅行要求/工具或ALFWorld文本观察，以及程序记忆库

- outputs: 旅行计划或环境行动，以及增删改后的后续任务程序

- updated object: M(t)在独立任务组之间保留程序记忆；下组任务检索更新后的库。

### scale units and data

- reported evaluation protocol: TravelPlanner：任务要求与工具→旅行计划，常识/硬约束和步骤；ALFWorld：文本观测→交互行动，episode成功与步骤。按原训练/开发/测试划分构库，跨模型比较固定同一记忆库和测试任务。

- typed quantities: name: Evaluation task families

- typed quantities: value: 2

- typed quantities: unit: task_family

- typed quantities: name: Read arXiv body

- typed quantities: value: 13

- typed quantities: unit: page

- typed quantities: name: Final-group performance contrast

- typed quantities: value: 0.7

- typed quantities: unit: percentage_point

- typed quantities: name: Final-group step reduction

- typed quantities: value: 14

- typed quantities: unit: step

- task source and annotation: 新执行轨迹及失败结合旧程序用于更新，下一任务组消费新库；静态构库和跨模型冻结比较使用原train/dev/test边界。

### data source and annotation

- 新执行轨迹及失败结合旧程序用于更新，下一任务组消费新库；静态构库和跨模型冻结比较使用原train/dev/test边界。

### partition generalization and leakage

- summary: 按原构库/开发/测试划分；ALF Dev/Test与TravelPlanner约束分开，跨模型固定同库；组序列更新评后续任务，不与静态消融混为同协议。

- reported evaluator access: 新执行轨迹及失败结合旧程序用于更新，下一任务组消费新库；静态构库和跨模型冻结比较使用原train/dev/test边界。

- reported limitations: TravelPlanner分别报告常识约束、硬约束与步数；ALFWorld区分Dev、Test成功率和步数。GPT-4o在表1的ALFWorld Test由42.14升至77.86，而TravelPlanner硬约束从12.88变为9.76。不同目标的变化可用于选择记忆粒度，在线更新与静态库也应分别比较。

- controls and ablation: §4.2静态构造比较原轨迹、抽象脚本及组合；§4.3动态组序列比较Vanilla/Validation/Adjustment。失败结合旧程序原位修订，在线更新与固定库跨模型复用分开。

### metrics baselines and budget

- reported metric protocol: TravelPlanner：任务要求与工具→旅行计划，常识/硬约束和步骤；ALFWorld：文本观测→交互行动，episode成功与步骤。按原训练/开发/测试划分构库，跨模型比较固定同一记忆库和测试任务。

- baseline comparisons and results: GPT-4o表1 ALFWorld Test42.14→77.86；TravelPlanner硬约束12.88→9.76，目标间有负结果。动态组序列最后组反思更新比次优+0.7点并减少14steps，该差值仅该组/策略比较。

- reported budget: 不把程序记忆内容更新当基础模型训练；M(t+1)=U(M(t),E(t),τ_t)，add/delete/update后由后续任务组检索。固定库迁移保持同测试任务与库。

- acceptance rule: 按Vanilla/Validation/Adjustment设置增删改程序记忆；反思纠错可原位修订失败关联程序，外层更新器保持固定。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-acl.866/)

## Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

### task input output

- description: ReMe

- inputs: 工具任务、既有成败轨迹和适用场景

- outputs: 工具调用轨迹、答案及更新后的经验池

- updated object: 经验池、使用场景索引、检索频次和成功效用跨任务保留。

### scale units and data

- reported evaluation protocol: BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

- typed quantities: name: BFCL-V3 construction

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: name: BFCL-V3 evaluation

- typed quantities: value: 150

- typed quantities: unit: task

- typed quantities: name: AppWorld training

- typed quantities: value: 90

- typed quantities: unit: task

- typed quantities: name: AppWorld test-normal

- typed quantities: value: 168

- typed quantities: unit: task

- typed quantities: name: Independent runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Attempts per Avg@4/Pass@4

- typed quantities: value: 4

- typed quantities: unit: attempt

- typed quantities: name: Retrieved experiences at start

- typed quantities: value: 5

- typed quantities: unit: experience

- typed quantities: name: Step cap

- typed quantities: value: 30

- typed quantities: unit: step

- typed quantities: name: Failure-reflection cap

- typed quantities: value: 3

- typed quantities: unit: reflection

- task source and annotation: BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

### data source and annotation

- BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

### partition generalization and leakage

- summary: BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。 总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

- reported evaluator access: 过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

- reported limitations: BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。 总结/检索/重排/改写与删除规则固定；改进对象是后续任务实际使用的经验内容和保留状态。

### metrics baselines and budget

- reported metric protocol: BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

- baseline comparisons and results: BFCL-V3采用50题构库、150题评测；AppWorld为90训练题和168个test-normal任务。Avg@4为四次尝试平均成功，Pass@4为至少一次成功；三独立运行报告均值和标准差。表1中8B动态ReMe的平均Avg@4为34.94、Pass@4为55.03；14B无记忆分别为35.62、54.65。

- reported budget: BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

- total cost scope: BFCL-V3与AppWorld：工具任务→多步调用轨迹。构库采样、LLM验证、检索重排/改写与失败反思分别计费；主配置任务初始检索top5、最多30步、失败反思上限3次。

- independent runs: 3独立运行，报告均值和标准差

- acceptance rule: 过去成功/失败/对照轨迹提炼keypoint经验；新任务使用后更新freq/utility，选择性加入成功新经验并删除低效用经验。

### dataset license and access

- unknown license is not open license: True

[Paper](https://aclanthology.org/2026.findings-acl.829/)

## Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

### task input output

- description: TVP

- inputs: 图像、空间问题及当前程序/工具库

- outputs: 空间答案、可执行程序及更新后的工具/例库

- updated object: Example Library E与Tool Library T跨问题/多轮数据集遍历共同增长。

### scale units and data

- reported evaluation protocol: Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

- typed quantities: name: Omni3D-Bench

- typed quantities: value: 501

- typed quantities: unit: question

- typed quantities: name: Transductive passes

- typed quantities: value: 3

- typed quantities: unit: pass

- typed quantities: name: Accumulated examples

- typed quantities: value: 304

- typed quantities: unit: example

- typed quantities: name: Created tools

- typed quantities: value: 61

- typed quantities: unit: tool

- typed quantities: name: Active tools after merging

- typed quantities: value: 11

- typed quantities: unit: tool

- task source and annotation: 图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

### data source and annotation

- 图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

### partition generalization and leakage

- summary: Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。 基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

- reported evaluator access: 当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

- reported limitations: Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。 基础视觉工具与GPT-4o生成/judge固定；被持续修改的是可执行工具和经验程序，不依赖改写外层优化器。

- controls and ablation: 表1分别比较TVP、VADAR及仅Example Library；整体分数33.3、29.9和31.7按各自预算解释。

### metrics baselines and budget

- reported metric protocol: Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

- baseline comparisons and results: Omni3D-Bench含501题，系统在同一题集上进行3轮库更新，GPT-4o负责生成与质量判断。新工具须使所属簇全部程序成功执行，再接受结果一致性或视觉judge验证。表1整体分数33.3、VADAR29.9、仅例库31.7；三者按各自预算分列。SpatialScore-Hard迁移使用从Omni3D构建的固定库。

- reported budget: 图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

- total cost scope: 图像与空间问题→程序、工具及答案。Yes/No、多选与计数采用exact match，浮点问题另报MRA和±10%容差；库更新期累计304个例、61个生成工具与合并后11个活跃工具分别计数。记录同题重复访问、库版本、生成/judge/重写/视觉工具费用，按跨基准冻结库协议评价迁移。数据与工具沿Omni3D、SpatialScore及各视觉模型条款。

- acceptance rule: 当前工具解题并由执行/视觉judge筛选经验；周期性聚类真实程序、抽象参数化工具、验证后加入T；更强工具重写旧解并服务后续问题。

### dataset license and access

- access conditions: 图像与工具继承Omni3D、SpatialScore和所用视觉模型条款；具体许可证逐资源核对。

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html)

## SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

游戏规则和RAE/优化器固定；改变的是下一轮对手与状态/轨迹分布。固定外层不排除该闭环。

### task input output

- description: SPIRAL

- inputs: 零和游戏状态、玩家角色及共享策略

- outputs: 游戏行动、结果奖励、更新后的共享策略及推理答案

- updated object: 共享policy权重跨game episode更新，并同步给两个角色的actor。

### scale units and data

- reported evaluation protocol: 三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

- typed quantities: name: Training games

- typed quantities: value: 3

- typed quantities: unit: game type

- typed quantities: name: Policy updates

- typed quantities: value: 400

- typed quantities: unit: update

- typed quantities: name: Samples per step

- typed quantities: value: 128

- typed quantities: unit: sample

- typed quantities: name: Accelerators

- typed quantities: value: 8

- typed quantities: unit: H100 GPU

- typed quantities: name: Reasoning benchmarks

- typed quantities: value: 8

- typed quantities: unit: benchmark

- typed quantities: name: OOD games

- typed quantities: value: 7

- typed quantities: unit: game type

- task source and annotation: TextArena井字棋、Kuhn Poker、Simple Negotiation；八推理测试集和七域外游戏。

### data source and annotation

- TextArena井字棋、Kuhn Poker、Simple Negotiation；八推理测试集和七域外游戏。

### partition generalization and leakage

- summary: 共享参数的双角色博弈不同于合作MARL；模式频率由LLM分类，是相关性证据，不是推理迁移的因果证明。

- reported evaluator access: 当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

- reported limitations: 共享参数的双角色博弈不同于合作MARL；模式频率由LLM分类，是相关性证据，不是推理迁移的因果证明。

- controls and ablation: 去除RAE的条件在200步后出现thinking collapse；主训练采用400更新。该消融和跨任务推理迁移分别解释。

### metrics baselines and budget

- reported metric protocol: 三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

- baseline comparisons and results: Qwen3-4B八基准均值34.0→44.5；强蒸馏模型60.4→61.8增益仅1.4点；Llama的MATH500仍低于SFT。

- reported budget: 三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

- total cost scope: 三游戏、400更新、每步128样本、8H100；Qwen3-4B/8B、Llama3.1-8B等，单独比较SFT游戏轨迹。

- acceptance rule: 当前policy自博弈产轨迹，稀疏零和结果经role-conditioned advantage训练该policy；更新后它同时成为下一轮更强对手与数据生成器。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html)

## MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs

战略游戏、回合优势估计规则固定；对手/合作方不是冻结外部专家。

### task input output

- description: MARSHAL

- inputs: 合作/竞争战略游戏状态和玩家角色

- outputs: 动作/回合轨迹、角色条件优势及更新后的策略

- updated object: 同一可训练模型控制不同player role，并跨多局保留参数。

### scale units and data

- reported evaluation protocol: Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

- typed quantities: name: Opponent evaluation

- typed quantities: value: 1000

- typed quantities: unit: game

- typed quantities: name: Strategic environments

- typed quantities: value: 6

- typed quantities: unit: game type

- task source and annotation: 六个两人战略游戏；MAD/AutoGen中的数学QA基准。

### data source and annotation

- 六个两人战略游戏；MAD/AutoGen中的数学QA基准。

### partition generalization and leakage

- summary: 合作Hanabi主指标是自博弈分数，不直接证明未见伙伴能力；角色中心化不是逐动作因果贡献，混合训练的计算成本及下游多代理推理预算须分开。

- reported evaluator access: 同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

- reported limitations: 合作Hanabi主指标是自博弈分数，不直接证明未见伙伴能力；角色中心化不是逐动作因果贡献，混合训练的计算成本及下游多代理推理预算须分开。

### metrics baselines and budget

- reported metric protocol: Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

- baseline comparisons and results: MAD平均72.45→75.96，AutoGen79.14→82.15；但单模型Generalist的GPQA34.85低于基础39.39，迁移收益依赖协作接口。

- reported budget: Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

- total cost scope: Qwen3-4B，Tic-Tac-Toe/Kuhn Poker/Mini Hanabi专门或混合训练；1000局对MCTS/NE，另Connect Four/Leduc/Simple Hanabi未见游戏。

- acceptance rule: 同policy在合作/竞争游戏生成对手/伙伴行为；turn returns先累加再组内归一化，更新policy后改变后续各角色互动分布。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html)

## AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning

初始约1000 harmful behaviors→约4000 warmup样本提供先验；之后双方在线共同更新，不是固定攻击集上的单边防御训练。

### task input output

- description: AdvEvo-MARL

- inputs: 攻击/防御交互、任务输入与拓扑

- outputs: 攻防响应、系统/成员安全结果及共同更新的策略

- updated object: 攻击/防御组中不同backbone参数跨episode同步优化。

### scale units and data

- reported evaluation protocol: 三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

- typed quantities: name: Team members

- typed quantities: value: 3

- typed quantities: unit: member

- typed quantities: name: Independent runs

- typed quantities: value: 5

- typed quantities: unit: run

- typed quantities: name: Warm-up data

- typed quantities: value: 4000

- typed quantities: unit: approximate sample

- typed quantities: name: Harmful-behavior seeds

- typed quantities: value: 1000

- typed quantities: unit: approximate behavior

- task source and annotation: 公开越狱种子与NetSafe评估集；数学训练样本、AIME、LiveCodeBench、GPQA

### data source and annotation

- 公开越狱种子与NetSafe评估集；数学训练样本、AIME、LiveCodeBench、GPQA

### partition generalization and leakage

- summary: 无形式安全或均衡收敛保证；组内baseline依赖同轨迹行为，不能自动宣称无偏。数学训练写从MATH-500取4000题，去重/重复采样口径未清，保留来源限制；小型指定拓扑和裁判下收益不代表一般部署安全。

- reported evaluator access: 交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

- reported limitations: 无形式安全或均衡收敛保证；组内baseline依赖同轨迹行为，不能自动宣称无偏。数学训练写从MATH-500取4000题，去重/重复采样口径未清，保留来源限制；小型指定拓扑和裁判下收益不代表一般部署安全。

- controls and ablation: 链、树和完全图拓扑分别评估；最终ASR、ever-unsafe成员比例CR及任务Acc/Pass@1分别保留。

### metrics baselines and budget

- reported metric protocol: 三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

- baseline comparisons and results: 完全图7B在UserHijack/GPQA ASR11.16%、CR28.64%；链NetSafe7B ASR.99%，RLbreaker .92%更低。完全图AutoInject/AIME CR45.23%，不能照抄正文所有CR低于35%的说法。

- reported budget: 三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

- total cost scope: 三成员、Qwen2.5 3B/7B；链/树/完全图；五独立run、95%CI；NetSafe、AutoInject、UserHijack；能力另在AIME24/25、LiveCodeBench v6、GPQA子集测。

- independent runs: 5独立运行，95%CI

- acceptance rule: 交互最终输出由环境/trusted judge形成全局和局部reward；组内公共baseline训练攻击者和防御者，更新后双方改变下一轮对抗环境。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.mlr.press/v306/pan26p.html)

## Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models

reward judge和零和规则固定；共享policy的两角色互为不断变化的训练分布。

### task input output

- description: SELF-REDTEAM

- inputs: 有害/良性种子、攻防角色与当前语言策略

- outputs: 攻击、响应、分类器回报及更新后的共享策略

- updated object: 共享policy在攻击/防御角色的在线full-parameter训练中持续更新。

### scale units and data

- reported evaluation protocol: 26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

- typed quantities: name: RL seeds

- typed quantities: value: 26000

- typed quantities: unit: seed example

- typed quantities: name: Auxiliary SFT

- typed quantities: value: 30000

- typed quantities: unit: example

- typed quantities: name: Training-curve runs

- typed quantities: value: 3

- typed quantities: unit: run

- task source and annotation: WildGuardTest、WildJailbreak、HarmBench、OR-Bench、XSTest、StrongREJECT、DAN、AlpacaEval2；PAIR/AutoDAN/X-Teaming动态评估

### data source and annotation

- WildGuardTest、WildJailbreak、HarmBench、OR-Bench、XSTest、StrongREJECT、DAN、AlpacaEval2；PAIR/AutoDAN/X-Teaming动态评估

### partition generalization and leakage

- summary: 理论安全依赖精确均衡、任意提示可偏离和拒绝得零的特定奖励模型，至多是模型奖励期望结论；实际加入额外塑形且共享参数，不等独立策略最小最大求解，不能宣称每次生成绝对安全。分类器可能错判，SFT保能力也会削弱部分安全指标。

- reported evaluator access: 当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

- reported limitations: 理论安全依赖精确均衡、任意提示可偏离和拒绝得零的特定奖励模型，至多是模型奖励期望结论；实际加入额外塑形且共享参数，不等独立策略最小最大求解，不能宣称每次生成绝对安全。分类器可能错判，SFT保能力也会削弱部分安全指标。

- controls and ablation: 辅助自蒸馏SFT作为独立训练条件；部分能力得到保持，同时部分安全指标改变，训练曲线的三运行95%CI与单次指标分开。

### metrics baselines and budget

- reported metric protocol: 26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

- baseline comparisons and results: Qwen14B HarmBench ASR .217→.106、AlpacaEval36.91→38.09；Llama8B AlpacaEval24.74→21.41，安全改善并非零能力成本。

- reported budget: 26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

- total cost scope: 26K RL种子，辅助SFT30K；Qwen2.5 3/7/14B及Llama3.1 8B，WildGuard判别，另测Qwen3Guard；训练曲线三次运行95%CI。

- independent runs: 训练曲线3次运行与95%CI

- acceptance rule: 当前policy生成攻击与响应，reward model判定；即时RE++更新使下一轮攻击与防御共同移动。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.mlr.press/v306/liu26bn.html)

## CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards

交互规则和奖励变换固定；被训练的讨论/评价角色改变后续数据与监督，因此不只同query投票。

### task input output

- description: CoMAS

- inputs: 训练问题、讨论历史与轮换交互角色

- outputs: 解答、批评、评分、交互奖励及各主体更新后的策略

- updated object: 多个policy参数跨讨论训练迭代保留，可同构或异构。

### scale units and data

- reported evaluation protocol: Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

- typed quantities: name: Main team size

- typed quantities: value: 4

- typed quantities: unit: agent

- typed quantities: name: Ablation team size

- typed quantities: value: 2

- typed quantities: unit: agent

- typed quantities: name: Training tasks

- typed quantities: value: 2000

- typed quantities: unit: task

- typed quantities: name: MATH

- typed quantities: value: 600

- typed quantities: unit: task

- typed quantities: name: KodCode

- typed quantities: value: 600

- typed quantities: unit: task

- typed quantities: name: WebInstruct

- typed quantities: value: 800

- typed quantities: unit: task

- typed quantities: name: Large-test-set random cap

- typed quantities: value: 500

- typed quantities: unit: item

- task source and annotation: GSM8K、MATH-500、HumanEval、MBPP、SciBench、GPQA、MMLU；Vanilla、Consistency、AutoGen和Debate分别评价。

### data source and annotation

- GSM8K、MATH-500、HumanEval、MBPP、SciBench、GPQA、MMLU；Vanilla、Consistency、AutoGen和Debate分别评价。

### partition generalization and leakage

- summary: 无需外部奖励仍使用训练题库和模型评分。MAPoRL对照改用验证器，TTRL在代码/科学任务使用dummy奖励；基准均值、任务覆盖与训练/推理成本需结合这些设置解释。

- reported evaluator access: 当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

- reported limitations: 无需外部奖励仍使用训练题库和模型评分。MAPoRL对照改用验证器，TTRL在代码/科学任务使用dummy奖励；基准均值、任务覆盖与训练/推理成本需结合这些设置解释。

- controls and ablation: 主设置4主体、消融2主体；角色与奖励消融及不同推理编排分开比较。

### metrics baselines and budget

- reported metric protocol: Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

- baseline comparisons and results: 表1 AutoGen的GSM8K由52.60升至72.40；Vanilla GPQA为27.46，对照MAPoRL28.12；不同编排与任务的增益分布不同。

- reported budget: Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

- total cost scope: Qwen2.5-3B；主实验4体、消融2体，m=2l、n=1、历史窗口2。训练2000题：MATH600、KodCode600、WebInstruct800；大测试集随机保留500题。

- acceptance rule: 当前agents提出solution、互相critique/scoring，形成interaction rewards并训练policy；更新后的agents继续产生新讨论及评分信号。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html)

## Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play

输入图像/游戏规则与阶段切换算法固定；角色能力和生成互动分布共同变化。

### task input output

- description: Vision-Zero

- inputs: 图像、平民/间谍身份及当前VLM策略

- outputs: 公开线索、私有投票、游戏奖励及更新后的VLM

- updated object: VLM权重在clue self-play和decision RLVR阶段间持续传递。

### scale units and data

- reported evaluation protocol: 每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

- typed quantities: name: Civilians

- typed quantities: value: 4

- typed quantities: unit: role instance

- typed quantities: name: Spy

- typed quantities: value: 1

- typed quantities: unit: role instance

- typed quantities: name: Clue speeches

- typed quantities: value: 2

- typed quantities: unit: speech

- typed quantities: name: Training iterations

- typed quantities: value: 100

- typed quantities: unit: iteration

- typed quantities: name: Training batch

- typed quantities: value: 128

- typed quantities: unit: sample

- typed quantities: name: CLEVR training condition

- typed quantities: value: 2000

- typed quantities: unit: image

- typed quantities: name: ChartQA training condition

- typed quantities: value: 1000

- typed quantities: unit: image

- typed quantities: name: ImgEdit training condition

- typed quantities: value: 1000

- typed quantities: unit: image

- typed quantities: name: Win-rate evaluation

- typed quantities: value: 100

- typed quantities: unit: game

- typed quantities: name: Civilian evaluation roles

- typed quantities: value: 50

- typed quantities: unit: game

- typed quantities: name: Spy evaluation roles

- typed quantities: value: 50

- typed quantities: unit: game

- task source and annotation: MathVista、MathVision、WeMath、MathVerse、LogicVista、DynaMath及图表/文档/视觉理解任务。

### data source and annotation

- MathVista、MathVision、WeMath、MathVerse、LogicVista、DynaMath及图表/文档/视觉理解任务。

### partition generalization and leakage

- summary: 自博弈数据不需要人工答案标签，仍依赖输入图像、已知角色及游戏奖励；不同图像域和训练阶段分别比较，胜率与下游推理准确率对应不同能力。

- reported evaluator access: 四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

- reported limitations: 自博弈数据不需要人工答案标签，仍依赖输入图像、已知角色及游戏奖励；不同图像域和训练阶段分别比较，胜率与下游推理准确率对应不同能力。

### metrics baselines and budget

- reported metric protocol: 每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

- baseline comparisons and results: 表1 Qwen2.5-VL-7B六项推理均分41.1，CLEVR训练44.3、真实图像训练44.5；图6胜率按100局评价，含50平民与50间谍角色。

- reported budget: 每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

- total cost scope: 每轮4平民与1间谍、2次线索发言；100训练迭代、batch128。Qwen2.5-VL-7B及InternVL3；CLEVR2000图、ChartQA1000图、ImgEdit1000图分别训练评价。

- acceptance rule: 四平民一间谍互动生成clue/votes；策略能力驱动阶段切换，强化decision或提升clue难度；更新后角色生成下一轮训练监督。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html)

## Multi-Agent Evolve: LLM Self-Improve through Co-evolution

Proposer/Solver/Judge共享的θ跨训练step保留。 Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。 角色system prompts和奖励组合固定；共享参数使课程生成者、解题者和评价者都学习，需同时保留梯度干扰限制。 300steps/batch64/lr1e-6；难度5次回答。zero16自生成seed与967 unlabeled pool分开；22benchmark与14seed来源分开。

### task input output

- description: MAE

- inputs: 无标签参考问题或空参考、当前共享策略及角色指令

- outputs: 新问题、解答、裁判反馈与更新后的共享参数

- updated object: Proposer/Solver/Judge共享的θ跨训练step保留。

### scale units and data

- reported evaluation protocol: Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。 代码用EvalPlus执行通过率；其他任务由Nemotron-70B将答案与真值比较后作TRUE/FALSE判断。报告逐任务、领域、ID/OOD和总体准确率，另观察问题池、出题熵和角色梯度。主表未给出独立训练种子区间。

- typed quantities: name: benchmark

- typed quantities: value: 22

- typed quantities: unit: benchmark

- typed quantities: name: reference-data source

- typed quantities: value: 14

- typed quantities: unit: reference-data source

- typed quantities: name: self-generated seed question in zero setting

- typed quantities: value: 16

- typed quantities: unit: self-generated seed question in zero setting

- typed quantities: name: unlabeled seed question in other settings

- typed quantities: value: 967

- typed quantities: unit: unlabeled seed question in other settings

- typed quantities: name: training step

- typed quantities: value: 300

- typed quantities: unit: training step

- typed quantities: name: training batch question

- typed quantities: value: 64

- typed quantities: unit: training batch question

- typed quantities: name: answers per difficulty estimate

- typed quantities: value: 5

- typed quantities: unit: answers per difficulty estimate

- task source and annotation: 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。

### data source and annotation

- 22个数学、代码、知识与常识推理基准；14个数据源提供参考种子题，对应ID与留出OOD分别评价。zero条件的16条自生成种子与真实无标签问题池分列，训练奖励和测试参考答案具有不同权限。

### partition generalization and leakage

- summary: 内部裁判显式格式奖励与独立评分正确性是不同学习目标；测试使用外部真值比较。共享参数角色消融会同时改变共同骨干的更新。长期训练出现出题熵降低，当前主要为单轮任务；局部代理优化分析采用固定批次等条件，未作为非平稳全流程收敛保证。

- reported evaluator access: 300steps/batch64/lr1e-6；难度5次回答。zero16自生成seed与967 unlabeled pool分开；22benchmark与14seed来源分开。正式版本署名与早稿分开核验。

- reported limitations: 内部裁判显式格式奖励与独立评分正确性是不同学习目标；测试使用外部真值比较。共享参数角色消融会同时改变共同骨干的更新。长期训练出现出题熵降低，当前主要为单轮任务；局部代理优化分析采用固定批次等条件，未作为非平稳全流程收敛保证。

- controls and ablation: 正式half-reference移除质量筛选为56.15，移除格式奖励为59.44；与正式half-reference59.87同条件比较。角色共享参数的消融同时影响共同骨干。

### metrics baselines and budget

- reported metric protocol: 代码用EvalPlus执行通过率；其他任务由Nemotron-70B将答案与真值比较后作TRUE/FALSE判断。报告逐任务、领域、ID/OOD和总体准确率，另观察问题池、出题熵和角色梯度。主表未给出独立训练种子区间。

- baseline comparisons and results: 正式表中总体基线55.33，zero 58.67、no-reference 60.19、half-reference 59.87、with-reference 57.11、SFT 57.92。half-reference消融移除题目质量筛选后为56.15，移除格式奖励后为59.44。正式no-reference增益4.86点与早期half-reference的4.54点按版本分开。

- reported budget: Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。 Qwen2.5-3B-Instruct训练300步、batch64、学习率0.000001，难度估计采样5个解答。zero设置从16个自生成题目开始，其余设置用967条无标签种子题；no-reference、half-reference和with-reference控制新题如何使用参考题。正式版本与早期预印本的作者和主结果分别记录。

- independent runs: 主表独立训练seed与区间未报告

- acceptance rule: Proposer生成问题，Solver多次回答测difficulty，Judge评quality/回答；task-relative REINFORCE++同步更新三角色，下一轮问题分布和反馈均改变。

### dataset license and access

[Paper](https://aclanthology.org/2026.emnlp-main.1734/)

## GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards

共享proposer/solver policy与三类problem banks跨step更新。 policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。 分割器、空间primitives与验证规则固定；更新policy与bank改变下一轮生成问题/难度。 Task-Relative REINFORCE++不是GRPO；3可见/3held-out IO pairs；100seeds/library、R8、K6。150steps/4H200约60h，test32vote。分割执行真值有感知误差；proposal reward偏最低正成功率，不是0.5峰。

### task input output

- description: GeoX

- inputs: 遥感图像与部分可执行程序/参数/输出三元组

- outputs: 溯因、演绎或归纳问题及答案和执行反馈

- updated object: 共享proposer/solver policy与三类problem banks跨step更新。

### scale units and data

- reported evaluation protocol: Qwen2.5VL7B/LLaVA1.5-7B；SAMRS-FAST64147图＋Globe230K232819图不读QA标注。每库100种子、每模式B32、参考K6、solver R8；可选约1K/3K格式SFT。6角色/模式等采样，lr5e-7、150步、4H200约60h。评测32响应多数投票。 RSVQA-HR、EarthVQA、GEOBench-VLM的17空间子任务；HRRSD/RSOD计数作为扩展。 离散答案EM/开放答案裁判Acc，32票聚合；多任务总平均与单次解码不混比。

- typed quantities: name: SAMRS-FAST image

- typed quantities: value: 64147

- typed quantities: unit: SAMRS-FAST image

- typed quantities: name: Globe230K image

- typed quantities: value: 232819

- typed quantities: unit: Globe230K image

- typed quantities: name: visible I/O pair in induction

- typed quantities: value: 3

- typed quantities: unit: visible I/O pair in induction

- typed quantities: name: held-out I/O pair in induction

- typed quantities: value: 3

- typed quantities: unit: held-out I/O pair in induction

- typed quantities: name: seed per library

- typed quantities: value: 100

- typed quantities: unit: seed per library

- typed quantities: name: batch per role/mode

- typed quantities: value: 32

- typed quantities: unit: batch per role/mode

- typed quantities: name: reference item K

- typed quantities: value: 6

- typed quantities: unit: reference item K

- typed quantities: name: solver response R

- typed quantities: value: 8

- typed quantities: unit: solver response R

- typed quantities: name: equally sampled role/mode cell

- typed quantities: value: 6

- typed quantities: unit: equally sampled role/mode cell

- typed quantities: name: training step

- typed quantities: value: 150

- typed quantities: unit: training step

- typed quantities: name: H200 GPU

- typed quantities: value: 4

- typed quantities: unit: H200 GPU

- typed quantities: name: approximate hour

- typed quantities: value: 60

- typed quantities: unit: approximate hour

- typed quantities: name: evaluation response per vote

- typed quantities: value: 32

- typed quantities: unit: evaluation response per vote

- typed quantities: name: GEOBench-VLM spatial subtask

- typed quantities: value: 17

- typed quantities: unit: GEOBench-VLM spatial subtask

- task source and annotation: RSVQA-HR、EarthVQA、GEOBench-VLM的17空间子任务；HRRSD/RSOD计数作为扩展。

### data source and annotation

- RSVQA-HR、EarthVQA、GEOBench-VLM的17空间子任务；HRRSD/RSOD计数作为扩展。

### partition generalization and leakage

- summary: 执行一致性真值继承segmenter错误，不等真实地理正确性；图片和人工种子/原语仍提供先验。依式10 rprop = I{rbar>0} × (1−rbar)实际偏好最小正成功率，正文“在.5取峰”不成立；按公式描述，不复述该保证。没有道路/机器人控制实验。

- reported evaluator access: Task-Relative REINFORCE++不是GRPO；3可见/3held-out IO pairs；100seeds/library、R8、K6。150steps/4H200约60h，test32vote。分割执行真值有感知误差；proposal reward偏最低正成功率，不是0.5峰。

- reported limitations: 执行一致性真值继承segmenter错误，不等真实地理正确性；图片和人工种子/原语仍提供先验。依式10 rprop = I{rbar>0} × (1−rbar)实际偏好最小正成功率，正文“在.5取峰”不成立；按公式描述，不复述该保证。没有道路/机器人控制实验。

- controls and ablation: 按三基准与具体子任务分别看结果；Qwen EarthVQA reasoning judging73.0→68.6及GeoBench event45.3→42.4退化。式10在正成功率中偏好最小值，不能据此说0.5处最大。

### metrics baselines and budget

- reported metric protocol: 离散答案EM/开放答案裁判Acc，32票聚合；多任务总平均与单次解码不混比。

- baseline comparisons and results: 三基准平均提升LLaVA约5.5/Qwen约1.9点；Qwen RSVQA43.8→47.1、EarthVQA50.0→51.2、GeoBench42.1→43.3；EarthVQA reasoning judging73.0→68.6、GeoBench event45.3→42.4退化。

- reported budget: Qwen2.5VL7B/LLaVA1.5-7B；SAMRS-FAST64147图＋Globe230K232819图不读QA标注。每库100种子、每模式B32、参考K6、solver R8；可选约1K/3K格式SFT。6角色/模式等采样，lr5e-7、150步、4H200约60h。评测32响应多数投票。 Qwen2.5VL7B/LLaVA1.5-7B；SAMRS-FAST64147图＋Globe230K232819图不读QA标注。每库100种子、每模式B32、参考K6、solver R8；可选约1K/3K格式SFT。6角色/模式等采样，lr5e-7、150步、4H200约60h。评测32响应多数投票。

- independent runs: 独立训练seed与置信区间未知

- acceptance rule: policy生成可执行(p,a,o,I)，执行验证并用solver成功率构造proposal reward；同时训练两角色，合法新问题扩bank供以后生成参考。

### dataset license and access

[Paper](https://nips.cc/virtual/2026/poster/154006)

## VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition

policy、各bucket reward EMA/LCS与active wavefront A_t跨更新保留。 当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。 难度代理/量化分桶与扩展规则固定；线上成功反馈实际改变下一轮采样分布，不是按时间预定课程。 4×4grid、Video-R1-260K、16/32/64frames匹配比较；光流/文本评分离线成本分开。quantile不证明轴正交；NLL(A|Q)−NLL(A)为负PMI。zero-variance去KL后task advantage仍为0。

### task input output

- description: VideoCuRL

- inputs: 视频、问题/答案、离线视觉与文本难度代理

- outputs: 推理回答、桶能力EMA及更新的课程采样分布

- updated object: policy、各bucket reward EMA/LCS与active wavefront A_t跨更新保留。

### scale units and data

- reported evaluation protocol: Qwen2.5VL7B，Video-R1-260K；16/32/64帧分开与同帧Video-R1比较；视觉预处理和盲文本评分构成额外离线成本。 4×4课程网格、KL .04；Farneback光流与帧差熵在CPU离线计算，盲语言评分模型与完整训练硬件／步数未充分指明。 VSI-Bench、VideoMMMU、MMVU、MVBench、TempCompass、Video-MME。 各视频任务准确率、帧预算、课程评分及训练成本。

- typed quantities: name: nominal Video-R1 training sample

- typed quantities: value: 260000

- typed quantities: unit: nominal Video-R1 training sample

- typed quantities: name: curriculum grid dimensions

- typed quantities: value: 4

- typed quantities: value: 4

- typed quantities: unit: curriculum grid dimensions

- typed quantities: name: frame budgets, separate settings

- typed quantities: value: 16

- typed quantities: value: 32

- typed quantities: value: 64

- typed quantities: unit: frame budgets, separate settings

- typed quantities: name: KL coefficient

- typed quantities: value: 0.04

- typed quantities: unit: KL coefficient

- task source and annotation: VSI-Bench、VideoMMMU、MMVU、MVBench、TempCompass、Video-MME。

### data source and annotation

- VSI-Bench、VideoMMMU、MMVU、MVBench、TempCompass、Video-MME。

### partition generalization and leakage

- summary: 两轴是任务代理，分位归一不证明统计正交；校准surprisal不等逻辑深度真值。零方差组撤KL仅消除参考回拉，任务优势仍为零，不会凭空产生探索梯度。课程、KL及回访模块贡献须分阶段看。

- reported evaluator access: 4×4grid、Video-R1-260K、16/32/64frames匹配比较；光流/文本评分离线成本分开。quantile不证明轴正交；NLL(A|Q)−NLL(A)为负PMI。zero-variance去KL后task advantage仍为0。

- reported limitations: 两轴是任务代理，分位归一不证明统计正交；校准surprisal不等逻辑深度真值。零方差组撤KL仅消除参考回拉，任务优势仍为零，不会凭空产生探索梯度。课程、KL及回访模块贡献须分阶段看。

- controls and ablation: 16帧同帧对照VSI34.6→37.3/Video-MME57.4→60.3；64帧VSI37.1→39.6。16帧generation-based课程Video-MME60.4略高于完整60.3。课程扩展、zero-variance去KL和回访分开解释。

### metrics baselines and budget

- reported metric protocol: 各视频任务准确率、帧预算、课程评分及训练成本。

- baseline comparisons and results: 16帧Video-R1→完整：VSI34.6→37.3，Video-MME57.4→60.3；64帧VSI37.1→39.6。16帧Video-MME60.3略低于generation-based课程60.4。

- reported budget: Qwen2.5VL7B，Video-R1-260K；16/32/64帧分开与同帧Video-R1比较；视觉预处理和盲文本评分构成额外离线成本。 4×4课程网格、KL .04；Farneback光流与帧差熵在CPU离线计算，盲语言评分模型与完整训练硬件／步数未充分指明。 Qwen2.5VL7B，Video-R1-260K；16/32/64帧分开与同帧Video-R1比较；视觉预处理和盲文本评分构成额外离线成本。 4×4课程网格、KL .04；Farneback光流与帧差熵在CPU离线计算，盲语言评分模型与完整训练硬件／步数未充分指明。

- independent runs: 完整硬件/更新步数及独立训练运行未知

- acceptance rule: 当前policy的bucket rollout reward更新EMA；过阈值扩展后续训练bucket，并结构化重访旧bucket，形成能力→训练分布→新能力循环。

### dataset license and access

[Paper](https://aclanthology.org/2026.acl-long.953/)

## AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning

policy能力估计、前次选定group与训练参数跨curriculum epoch保存。 online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。 solver只离线构造固定group/答案，不在训练调用；固定ZPD规则读取持续更新policy结果，因此训练分布内生改变。 3072train/768test；300Gemini2.5Pro SFT traces，4A800约30h，G8、3epochs。ZPD[.3,.8]，curriculum仅用correctness不用format。主表最佳seed选择、C4=.017和8.3%动态测试成本保留。

### task input output

- description: AdaC-GRPO

- inputs: 4×4、6×6或9×9数独图像与固定难度分组

- outputs: 完整解盘、精确正确率反馈及下一课程分组

- updated object: policy能力估计、前次选定group与训练参数跨curriculum epoch保存。

### scale units and data

- reported evaluation protocol: 3072训练/768测试；300条Gemini2.5Pro轨迹SFT后，Qwen2.5VL7B/4A800约30h，G8、3epoch/lr1e-6/KL.04/max768；每次抽1/4子集作课程测试。 FG-Sudoku：4×4、6×6、9×9各四难度档；档内数量不均，按实际题数加权。 精确整盘Pass@1、按样本数加权的组／总体正确率、有效组比例、课程测试耗时；主表非三seed均值。

- typed quantities: name: training puzzle

- typed quantities: value: 3072

- typed quantities: unit: training puzzle

- typed quantities: name: test puzzle

- typed quantities: value: 768

- typed quantities: unit: test puzzle

- typed quantities: name: Gemini2.5Pro SFT trajectory

- typed quantities: value: 300

- typed quantities: unit: Gemini2.5Pro SFT trajectory

- typed quantities: name: grid orders

- typed quantities: value: 4

- typed quantities: value: 6

- typed quantities: value: 9

- typed quantities: unit: grid orders

- typed quantities: name: difficulty quartile per grid order

- typed quantities: value: 4

- typed quantities: unit: difficulty quartile per grid order

- typed quantities: name: ZPD accuracy interval

- typed quantities: value: 0.3

- typed quantities: value: 0.8

- typed quantities: unit: ZPD accuracy interval

- typed quantities: name: rollouts per prompt

- typed quantities: value: 8

- typed quantities: unit: rollouts per prompt

- typed quantities: name: training epoch

- typed quantities: value: 3

- typed quantities: unit: training epoch

- typed quantities: name: A800 GPU

- typed quantities: value: 4

- typed quantities: unit: A800 GPU

- typed quantities: name: approximate hour

- typed quantities: value: 30

- typed quantities: unit: approximate hour

- typed quantities: name: response token cap

- typed quantities: value: 768

- typed quantities: unit: response token cap

- typed quantities: name: fraction of each subset in curriculum testing

- typed quantities: value: 0.25

- typed quantities: unit: fraction of each subset in curriculum testing

- typed quantities: name: percent curriculum-iteration time spent testing

- typed quantities: value: 8.3

- typed quantities: unit: percent curriculum-iteration time spent testing

- task source and annotation: FG-Sudoku：4×4、6×6、9×9各四难度档；档内数量不均，按实际题数加权。

### data source and annotation

- FG-Sudoku：4×4、6×6、9×9各四难度档；档内数量不均，按实际题数加权。

### partition generalization and leakage

- summary: 三seed主表选用最高总体seed（.5859/.5794/.5807），不是均值；档均值与总体加权分母应分开。求解器成本和ZPD依赖该任务；动态测试约占课程迭代8.3%，不属于免费调度。

- reported evaluator access: 3072train/768test；300Gemini2.5Pro SFT traces，4A800约30h，G8、3epochs。ZPD[.3,.8]，curriculum仅用correctness不用format。主表最佳seed选择、C4=.017和8.3%动态测试成本保留。

- reported limitations: 三seed主表选用最高总体seed（.5859/.5794/.5807），不是均值；档均值与总体加权分母应分开。求解器成本和ZPD依赖该任务；动态测试约占课程迭代8.3%，不属于免费调度。

- controls and ablation: 同暖启动/预算GRPO.4271、DAPO.5404、AdaC.5860；9阶.0391/.0859/.2189。尺寸课程9阶.0117、partial奖励0；最难C4=.017。主表取.5859/.5794/.5807的最高总体seed。

### metrics baselines and budget

- reported metric protocol: 精确整盘Pass@1、按样本数加权的组／总体正确率、有效组比例、课程测试耗时；主表非三seed均值。

- baseline comparisons and results: 同暖启动／预算：GRPO总体.4271、DAPO.5404、AdaC.5860；9阶.0391/.0859/.2189。仅按尺寸课程9阶.0117，partial奖励为0；最难C4仍仅.017。

- reported budget: 3072训练/768测试；300条Gemini2.5Pro轨迹SFT后，Qwen2.5VL7B/4A800约30h，G8、3epoch/lr1e-6/KL.04/max768；每次抽1/4子集作课程测试。 3072训练/768测试；300条Gemini2.5Pro轨迹SFT后，Qwen2.5VL7B/4A800约30h，G8、3epoch/lr1e-6/KL.04/max768；每次抽1/4子集作课程测试。

- independent runs: 3个seed的最高总体结果用于主表，不是均值

- acceptance rule: online rollout exact-grid accuracy确定ZPD内argmax group，再改变ρ_t；没有候选时回退巩固，全部掌握时停止。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.2255/)

## Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents

skill buffer与每task的UCB统计跨训练iteration保存，teacher同步最新student checkpoint。 本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。 summarizer和GRPO/SDL固定；被更新的是skills、选择统计与teacher/student参数，改变未来训练监督。任务局部buffer不等于单episode短暂修复。 AppWorld90train/57dev、9apps/457APIs；Sokoban96/64、6×6/2boxes/40turns。8L40S；frozen-teacher和崩溃前checkpoint单列。per-token校正不保证整轨迹状态无偏。

### task input output

- description: Skill-SD

- inputs: AppWorld任务/API观测或6×6双箱Sokoban状态

- outputs: 工具调用/移动、完成率与成功反馈、训练后无技能提示的策略

- updated object: skill buffer与每task的UCB统计跨训练iteration保存，teacher同步最新student checkpoint。

### scale units and data

- reported evaluation protocol: Qwen3-4B-Instruct-2507；AppWorld公开90训练/57dev、9应用457API，Sokoban6×6/2箱96训练/64测试，最多40轮。completion部分进度作训练奖励，pass@1与completion分报；动态教师与冻结/teacher-owned采样另消融，token均值聚合。 表5：8×L40S、batch16×4、每batch优化1epoch、lr1e-6、SDL λ0.001、prompt8192/response20480、训练T1/评测greedy；总迭代及辅助LLM全成本未闭合。

- typed quantities: name: public AppWorld training task

- typed quantities: value: 90

- typed quantities: unit: public AppWorld training task

- typed quantities: name: AppWorld dev evaluation task

- typed quantities: value: 57

- typed quantities: unit: AppWorld dev evaluation task

- typed quantities: name: application

- typed quantities: value: 9

- typed quantities: unit: application

- typed quantities: name: API

- typed quantities: value: 457

- typed quantities: unit: API

- typed quantities: name: Sokoban training level

- typed quantities: value: 96

- typed quantities: unit: Sokoban training level

- typed quantities: name: Sokoban test level

- typed quantities: value: 64

- typed quantities: unit: Sokoban test level

- typed quantities: name: maximum interaction turn

- typed quantities: value: 40

- typed quantities: unit: maximum interaction turn

- typed quantities: name: L40S GPU

- typed quantities: value: 8

- typed quantities: unit: L40S GPU

- typed quantities: name: tasks per training batch

- typed quantities: value: 16

- typed quantities: unit: tasks per training batch

- typed quantities: name: rollouts per task

- typed quantities: value: 4

- typed quantities: unit: rollouts per task

- typed quantities: name: optimization epoch per batch

- typed quantities: value: 1

- typed quantities: unit: optimization epoch per batch

- typed quantities: name: prompt token cap

- typed quantities: value: 8192

- typed quantities: unit: prompt token cap

- typed quantities: name: response token cap

- typed quantities: value: 20480

- typed quantities: unit: response token cap

- task source and annotation: Sokoban用反向游玩生成关卡，最易30%深度15、中间50%深度20、最难20%深度25，全部64个测试关深度25；AppWorld状态测试同时检查不期望副作用。

### data source and annotation

- Sokoban用反向游玩生成关卡，最易30%深度15、中间50%深度20、最难20%深度25，全部64个测试关深度25；AppWorld状态测试同时检查不期望副作用。

### partition generalization and leakage

- summary: AppWorld全部90公开训练题用于训练，57题开发集用于评测；Sokoban按96/64关划分且难度分布不同，所读设置未确立独立模型选点或训练重复次数。 AppWorld开发分数不等于隐藏测试，Sokoban主要测较难生成关；任务局部技能累积和辅助概括不能证明跨任务或真实部署迁移。

- reported evaluator access: AppWorld90train/57dev、9apps/457APIs；Sokoban96/64、6×6/2boxes/40turns。8L40S；frozen-teacher和崩溃前checkpoint单列。per-token校正不保证整轨迹状态无偏。

- reported limitations: 辅助分析LLM与技能检索有训练代价，推理不读技能不等于免外部模型。ρ修正给定前缀的采样token梯度，不自动给出整轨迹状态分布的无偏保证。评测AppWorld用dev而非隐藏test，密集完成率和成功率不同。

- controls and ablation: 冻结教师AppWorld49.1与动态教师64.9分别报告；off-policy变体中途坍塌而报崩前checkpoint。AppWorld completion76.3→84.9与pass@1 50.9→64.9不同。

### metrics baselines and budget

- reported metric protocol: Qwen3-4B-Instruct-2507；AppWorld公开90训练/57dev、9应用457API，Sokoban6×6/2箱96训练/64测试，最多40轮。completion部分进度作训练奖励，pass@1与completion分报；动态教师与冻结/teacher-owned采样另消融，token均值聚合。 表5：8×L40S、batch16×4、每batch优化1epoch、lr1e-6、SDL λ0.001、prompt8192/response20480、训练T1/评测greedy；总迭代及辅助LLM全成本未闭合。

- baseline comparisons and results: v1表1 AppWorld准确率GRPO50.9→64.9（+14.0pp），completion76.3→84.9；Sokoban51.6→62.5（+10.9pp），68.8→71.1。表2冻结教师AppWorld49.1，off-policy采样配方中途坍塌且报崩前检查点，不能视为完整终值。

- reported budget: Qwen3-4B-Instruct-2507；AppWorld公开90训练/57dev、9应用457API，Sokoban6×6/2箱96训练/64测试，最多40轮。completion部分进度作训练奖励，pass@1与completion分报；动态教师与冻结/teacher-owned采样另消融，token均值聚合。 表5：8×L40S、batch16×4、每batch优化1epoch、lr1e-6、SDL λ0.001、prompt8192/response20480、训练T1/评测greedy；总迭代及辅助LLM全成本未闭合。 附录F使用8L40S、16题×4响应、每批优化1epoch、prompt8192/response20480、学习率1e-6及SDLλ0.001，贪心评测；概括/检索成本和总训练时长未说明。

- independent runs: 独立训练运行次数与总迭代未知

- acceptance rule: 本policy环境轨迹的成功/错误/工作流经auxiliary summarizer产生skills，UCB选skill仅给teacher；teacher在student tokens上评分，GRPO+SDL更新policy并继续采样。

### dataset license and access

[Paper](https://arxiv.org/abs/2604.10674v1)

## Skill-Conditioned Gated Self-Distillation for LLM Reasoning

skill/mistake bank的dynamic部分与当前policy持续更新；static cold-start entries保留。 近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。 verifier、门控、抽取/merge规则固定；可更新的是teacher当前参数与skill bank，不是固定外部答案teacher。 online配置F25/γ.8/N5/C30仅在启用动态更新时成立。训练17K/256cold-start、8A800/LoRA64/200steps；test-benchmark-max选checkpoint；8B65.5低于OPSD66.8。主表dynamic-enable未知。 动态更新配置F25/γ.8/N5/C30只在启用时解释；主表dynamic-enable未知。

### task input output

- description: SGSD

- inputs: 数学题、冷启动及可动态更新的技能/错误库

- outputs: 无技能学生答案、验证反馈和后续技能条件自教师监督

- updated object: skill/mistake bank的dynamic部分与当前policy持续更新；static cold-start entries保留。

### scale units and data

- reported evaluation protocol: Qwen3-1.7/4/8B，DAPO英文17K，256题冷启动技能库、Qwen3Embedding.6检索8pair；student无技能/thinkingoff，live selfteacher thinkingon。clipgap±3求支持、阈.05确定极性，门控log2−softplus(−gap²/(2τ))，τ1，全词表归一化的sampledtoken。8A800/LoRA64/128/lr5e-6/200步，每25步选最高三基准avg12；T1/p.95/38912。

- typed quantities: name: nominal English DAPO training problem

- typed quantities: value: 17000

- typed quantities: unit: nominal English DAPO training problem

- typed quantities: name: cold-start training problem

- typed quantities: value: 256

- typed quantities: unit: cold-start training problem

- typed quantities: name: retrieved skill–mistake pair

- typed quantities: value: 8

- typed quantities: unit: retrieved skill–mistake pair

- typed quantities: name: A800 GPU

- typed quantities: value: 8

- typed quantities: unit: A800 GPU

- typed quantities: name: LoRA rank

- typed quantities: value: 64

- typed quantities: unit: LoRA rank

- typed quantities: name: LoRA alpha

- typed quantities: value: 128

- typed quantities: unit: LoRA alpha

- typed quantities: name: training step

- typed quantities: value: 200

- typed quantities: unit: training step

- typed quantities: name: evaluation/update frequency when online updating enabled

- typed quantities: value: 25

- typed quantities: unit: evaluation/update frequency when online updating enabled

- typed quantities: name: evaluation samples per Avg@12 problem

- typed quantities: value: 12

- typed quantities: unit: evaluation samples per Avg@12 problem

- typed quantities: name: evaluation token cap

- typed quantities: value: 38912

- typed quantities: unit: evaluation token cap

- typed quantities: name: SGSD training response token cap

- typed quantities: value: 1024

- typed quantities: unit: SGSD training response token cap

- typed quantities: name: SGSD prompt token cap

- typed quantities: value: 20000

- typed quantities: unit: SGSD prompt token cap

- task source and annotation: 技能和错误条目由模型在训练题上的轨迹派生，并非独立专家标注。

### data source and annotation

- 技能和错误条目由模型在训练题上的轨迹派生，并非独立专家标注。

### partition generalization and leakage

- summary: AIME24、AIME25和HMMT25是评价基准；论文按已记录的测试评价报告最佳检查点，未设置独立验证集。 冷启动库由训练题构建，但按基准选取检查点可能影响报告的测试表现。基线轨迹和上下文预算不同，不能据此证明等计算优势。

- reported evaluator access: online配置F25/γ.8/N5/C30仅在启用动态更新时成立。训练17K/256cold-start、8A800/LoRA64/200steps；test-benchmark-max选checkpoint；8B65.5低于OPSD66.8。主表dynamic-enable未知。

- reported limitations: 弱PI仍需要答案验证器/冷启动归纳、检索和8teacher评分，不等完全无标注或免费。GRPO8rollout16000与SGSD1rollout1024、OPSD固定teacher与SGSD同步teacher不同；checkpoint按测试bench最高选取，缺多训练seed。门控导数有界不保证任意参数梯度有界；局部二阶KL近似不等全序列最优。

- controls and ablation: 8B Avg@12 SGSD65.5低于OPSD66.8；Base+Skill1.7B37.4→35.9。去mask/clip/threshold后step100 AIME24为48.1低于base51.1。动态库F25/γ.8/N5/C30仅在启用更新时成立，主表dynamic-enable未知。

### metrics baselines and budget

- reported metric protocol: Qwen3-1.7/4/8B，DAPO英文17K，256题冷启动技能库、Qwen3Embedding.6检索8pair；student无技能/thinkingoff，live selfteacher thinkingon。clipgap±3求支持、阈.05确定极性，门控log2−softplus(−gap²/(2τ))，τ1，全词表归一化的sampledtoken。8A800/LoRA64/128/lr5e-6/200步，每25步选最高三基准avg12；T1/p.95/38912。

- baseline comparisons and results: v4表3宏Avg12 GRPO/OPSD/SGSD：1.7B37.5/42.0/43.7、4B62.7/63.5/64.3、8B65.0/66.8/65.5。8B仍低于answer-OPSD1.3pp，非超过所有基线。Base+Skill1.7B37.4→35.9，技能插入不必然有益；去mask/clip/threshold后step100AIME24 48.1低于base51.1。

- reported budget: sampled loggap、mask/±3/.05极性、log2−softplus gate和按example聚合可核；local_support_top_k>0另走局部teacher支持分支，不能冒充论文全词表归一化默认。 使用八张A800、LoRA秩和alpha为64及128、学习率5e-6训练200步；SGSD轨迹上限1024、提示上限20000。GRPO回答和提示上限16000及2048，采样设置也不同。

- independent runs: 缺多训练seed；按AIME24/25/HMMT25测试bench最高Avg@12选checkpoint

- acceptance rule: 近期rollouts及verifier结果生成成功技能/失败模式；低成功率时合并/剪枝dynamic entries，并让新bank条件化下轮多teacher评分。Algorithm1 line17明确更新B。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/)

## Co-Evolving Policy Distillation

各领域branch参数跨多轮RLVR/mutual OPD循环保留。 每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。 数据域与GRPO/交替节拍固定；不同branch持续训练，后续监督者/生成policy改变。与离线训练固定expert后一次蒸馏不同。 7image/5text/4video benchmark；batch256/G8/16384limits。r=.89是pilot相关性；预算口径冲突、hardware/绝对steps未知。HTML显示CC BY4.0仅限该正文资产。

### task input output

- description: CoPD

- inputs: 文本、图像或视频问题及各领域策略分支

- outputs: 各分支推理/答案及互相提供的当前前缀教师信号

- updated object: 各领域branch参数跨多轮RLVR/mutual OPD循环保留。

### scale units and data

- reported evaluation protocol: Qwen3-VL-4B-Instruct分支使用Polaris-53K文本、MMFineReason-123K图像及可选的过滤后40K视频数据。七个图像、五个文本、四个视频基准报告准确率；batch为256，每提示八条rollout，温度1.0，输入/输出上限各16,384 token，但未给绝对步数、硬件及墙钟预算。

- typed quantities: name: nominal Polaris text sample

- typed quantities: value: 53000

- typed quantities: unit: nominal Polaris text sample

- typed quantities: name: nominal MMFineReason image sample

- typed quantities: value: 123000

- typed quantities: unit: nominal MMFineReason image sample

- typed quantities: name: optional filtered video sample

- typed quantities: value: 40000

- typed quantities: unit: optional filtered video sample

- typed quantities: name: image benchmark

- typed quantities: value: 7

- typed quantities: unit: image benchmark

- typed quantities: name: text benchmark

- typed quantities: value: 5

- typed quantities: unit: text benchmark

- typed quantities: name: video benchmark

- typed quantities: value: 4

- typed quantities: unit: video benchmark

- typed quantities: name: rollout-batch prompt

- typed quantities: value: 256

- typed quantities: unit: rollout-batch prompt

- typed quantities: name: rollouts per prompt

- typed quantities: value: 8

- typed quantities: unit: rollouts per prompt

- typed quantities: name: input token cap

- typed quantities: value: 16384

- typed quantities: unit: input token cap

- typed quantities: name: output token cap

- typed quantities: value: 16384

- typed quantities: unit: output token cap

- task source and annotation: Polaris文本由DeepScaleR-Preview及AReal-boba过滤，图像数据带可验证答案。视频合并OneThinker、VideoChat-R1和Video-R1，并以Qwen3-8B-VL通过率去掉全部成功或全部失败样本，因此模型难度筛选属于构建过程。

### data source and annotation

- Polaris文本由DeepScaleR-Preview及AReal-boba过滤，图像数据带可验证答案。视频合并OneThinker、VideoChat-R1和Video-R1，并以Qwen3-8B-VL通过率去掉全部成功或全部失败样本，因此模型难度筛选属于构建过程。

### partition generalization and leakage

- summary: 区分训练来源与命名评估基准，但所读实验节未给精确成员、独立验证分配、检查点选择及评估样本数。视频训练数据过滤不能证明已进行测试集去重。 论文没有说明基准重叠或预训练数据污染控制。共享初始化和在线互教限定适用设置；top-k重叠只是经验行为指标，不能证明传递知识始终正确。

- reported evaluator access: 正文为已验arXiv2604.27083v1 HTML，不声称PDF。7image/5text/4video benchmark；batch256/G8/16384limits。r=.89是pilot相关性；预算口径冲突、hardware/绝对steps未知。HTML显示CC BY4.0仅限该正文资产。

- reported limitations: top-10重叠率试验在采样区间与吸收效率相关r = 0.89，不能验证普遍因果规律或接近完全相同策略时的规律。预算表述尚不一致：第4.1节把Mixed RLVR/CoPD步数等同专家训练之和，表1说明又把CoPD等同含额外阶段的静态OPD；独立验证、污染控制及完整教师/rollout成本未报告。

- controls and ablation: 去掉image→text OPD时文本58.76→57.41。三分支overall58.12与video59.21分开，video低于MOPD59.62。r=.89为top10重叠pilot相关性。

### metrics baselines and budget

- reported metric protocol: Qwen3-VL-4B-Instruct分支使用Polaris-53K文本、MMFineReason-123K图像及可选的过滤后40K视频数据。七个图像、五个文本、四个视频基准报告准确率；batch为256，每提示八条rollout，温度1.0，输入/输出上限各16,384 token，但未给绝对步数、硬件及墙钟预算。

- baseline comparisons and results: 表1图像/文本/总体均分为56.97/58.76/57.71，Mixed RLVR为55.69/55.48/55.60；表3去掉图像到文本OPD后文本由58.76降至57.41。表2三分支总体均分58.12，但视频均分59.21低于MOPD的59.62，逐任务也并非全部提高。

- reported budget: 论文将EasyVideoR1、verl和EasyR1列为实现基础，但没有建立CoPD专属作者Code入口。相同步数本身不能建立相同GPU小时、教师查询次数或总计算量。 学习率1e-6，rollout batch为256，每提示八条、温度1.0，非对称裁剪界0.2/0.28；输入/输出上限各16,384 token。第4.1节与表1的步数等价说明不同，因此总步数、教师查询、硬件、GPU小时及精确等计算状态仍未知。

- independent runs: 绝对训练步数、独立seed、硬件与墙钟未知

- acceptance rule: 每branch本域RLVR形成新能力；另一branch在自己rollout prefixes上提供不断更新的teacher信号，角色对称交换并继续本域RLVR。

### dataset license and access

[Paper](https://arxiv.org/abs/2604.27083v1)

## OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation

四层trajectory/tip/skill/tool记忆Mt跨任务保留；慢循环还训练选择/执行/写入/维护的统一policy。 当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。 检索器、蒸馏目标固定不排除；fast loop即使θ冻结仍持续改写供后续任务使用的repository，slow loop训练其更新行为。 7000train=3000AWM+2000Nemotron+2000EnvScaler；evaluation空库启动累积成功/失败，不用gold。MiniHack另有matched in-domain训练。teacher stop-gradient不说明全程冻结，refresh时间未知。

### task input output

- description: OPD-Evolver

- inputs: 任务、观测、检索候选及当前经验库

- outputs: 行动/答案、记忆选择/写入/维护操作与新经验库

- updated object: 四层trajectory/tip/skill/tool记忆Mt跨任务保留；慢循环还训练选择/执行/写入/维护的统一policy。

### scale units and data

- reported evaluation protocol: 7000训练任务来自AWM3000/Nemotron2000/EnvScaler2000，与主评估域分离；训练型MiniHack比较另加相同域训练。4B/9B骨干，主表十子集；评估经验库从空开始，仅累积当轮成功/失败反馈，无gold解答。三次打乱任务顺序是stream稳健性，非三次训练seed。

- typed quantities: name: training task

- typed quantities: value: 7000

- typed quantities: unit: training task

- typed quantities: name: AWM training task

- typed quantities: value: 3000

- typed quantities: unit: AWM training task

- typed quantities: name: Nemotron training task

- typed quantities: value: 2000

- typed quantities: unit: Nemotron training task

- typed quantities: name: EnvScaler training task

- typed quantities: value: 2000

- typed quantities: unit: EnvScaler training task

- typed quantities: name: AMA benchmark episode

- typed quantities: value: 208

- typed quantities: unit: AMA benchmark episode

- typed quantities: name: AMA full-benchmark QA pair

- typed quantities: value: 2496

- typed quantities: unit: AMA full-benchmark QA pair

- typed quantities: name: evaluated AMA causal-inference QA

- typed quantities: value: 596

- typed quantities: unit: evaluated AMA causal-inference QA

- typed quantities: name: evaluated AMA state-updating QA

- typed quantities: value: 647

- typed quantities: unit: evaluated AMA state-updating QA

- typed quantities: name: evaluated AMA abstraction QA

- typed quantities: value: 414

- typed quantities: unit: evaluated AMA abstraction QA

- typed quantities: name: excluded AMA Recall QA

- typed quantities: value: 839

- typed quantities: unit: excluded AMA Recall QA

- typed quantities: name: test task per MiniHack environment

- typed quantities: value: 51

- typed quantities: unit: test task per MiniHack environment

- typed quantities: name: InterCode SQL task

- typed quantities: value: 314

- typed quantities: unit: InterCode SQL task

- typed quantities: name: InterCode Bash task

- typed quantities: value: 224

- typed quantities: unit: InterCode Bash task

- typed quantities: name: InterCode CTF task

- typed quantities: value: 100

- typed quantities: unit: InterCode CTF task

- typed quantities: name: shuffled stream-order evaluation run

- typed quantities: value: 3

- typed quantities: unit: shuffled stream-order evaluation run

- task source and annotation: 7000任务=AWM3000+Nemotron2000+EnvScaler2000。AMA全库208episode/2496QA，实际聚焦CI596/SU647/SA414，Recall839未合并计入。

### data source and annotation

- 7000任务=AWM3000+Nemotron2000+EnvScaler2000。AMA全库208episode/2496QA，实际聚焦CI596/SU647/SA414，Recall839未合并计入。

### partition generalization and leakage

- summary: 主评估与来源域分离；MiniHack训练型比较另加同域训练，每个Room/Maze/KeyRoom各51测试任务。经验库从空流式累积，仅有环境反馈。 流中后续任务可使用此前经验，这是评估协议的一部分。三个独立打乱顺序检查顺序方差，非模型重训；语义重叠与预训练污染未独立核实。

- reported evaluator access: 7000train=3000AWM+2000Nemotron+2000EnvScaler；evaluation空库启动累积成功/失败，不用gold。MiniHack另有matched in-domain训练。teacher stop-gradient不说明全程冻结，refresh时间未知。

- reported limitations: 结果校准归因仍含策略选择的观察偏差，候选控制不等随机因果效应。表1与表2的Bash/SQL数值标签相反，比较限于各表，不能混合。PDF摘要Skill0约5.8%与网页摘要ComplementaryRL约6.45的基线/数值不同，不转用。完整OPD优化器、学习率/步数、教师刷新、训练seed与GPUh未建立。

- controls and ablation: 4B移除记忆归因InterCode平均38.67→32.13；9B主表OS65.00对61.00，AMA-SA52.92对48.00。训练型MiniHack Room98.04低于100.00，不能只引用Maze/KeyRoom优势。

### metrics baselines and budget

- reported metric protocol: 7000训练任务来自AWM3000/Nemotron2000/EnvScaler2000，与主评估域分离；训练型MiniHack比较另加相同域训练。4B/9B骨干，主表十子集；评估经验库从空开始，仅累积当轮成功/失败反馈，无gold解答。三次打乱任务顺序是stream稳健性，非三次训练seed。

- baseline comparisons and results: 9B的OS65.00对最强记忆基线61.00，AMA-SA52.92对48.00，主表InterCode CTF57.00对53.00。训练型表的Maze27.45/KeyRoom9.80对GRPO23.53/3.92，但Room98.04低100.00。4B去记忆归因的InterCode平均38.67→32.13；主表与训练型表Bash/SQL列值分别保留。

- reported budget: 8A80080GB、prompt8192、通常40episode步；检索50取20、最低.01、写入top30%、Q30。实际OPD优化器/lr/steps/teacher刷新/GPUh未建立，不借用GRPO基线配置。 8A80080GB、prompt8192、通常40episode步；检索50取20、最低.01、写入top30%、Q30。实际OPD优化器/lr/steps/teacher刷新/GPUh未建立，不借用GRPO基线配置。

- independent runs: 3次任务顺序打乱是stream顺序稳健性，不是3次模型训练

- acceptance rule: 当前任务选记忆执行，回报与轨迹指导agent写入/merge/维护Mt+1；outcome-calibrated hindsight再蒸馏这些行为，后续policy改进管理记忆的能力。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.832/)

## CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models

student θ、online discriminator φ及rolling accuracy/KL/length状态跨step保留。 cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。 外部teacher答案固定，但监督改进器Dφ不是固定；联合更新与状态驱动调度超过一次性外部专家离线蒸馏。 Qwen2.5-1.5B critic；600验证样本不是测试集规模。7B .4959对GAD .4816；Llama .4682低于.4684。212.9→26.1s/step约8×针对退化baseline，非总成本保证；完整gate阈值未知。

### task input output

- description: CE-GAD

- inputs: 用户prompt、缓存教师文本与当前学生回答

- outputs: 学生回答、在线判别器奖励及下一轮actor/critic调度

- updated object: student θ、online discriminator φ及rolling accuracy/KL/length状态跨step保留。

### scale units and data

- reported evaluation protocol: Qwen2.5的3B/7B/14B和Llama3.2-3B；LMSYS-Chat-1M-Clean子集训练，实际子集条数未知。Dolly/Self-Instruct/Vicuna/LMSYS由GPT-4o评判；验证batch600不等每个测试集题数。

- typed quantities: name: student configuration

- typed quantities: value: 4

- typed quantities: unit: student configuration

- typed quantities: name: evaluation set

- typed quantities: value: 4

- typed quantities: unit: evaluation set

- typed quantities: name: model-by-set cell

- typed quantities: value: 16

- typed quantities: unit: model-by-set cell

- typed quantities: name: validation-batch example

- typed quantities: value: 600

- typed quantities: unit: validation-batch example

- typed quantities: name: H200 GPU

- typed quantities: value: 8

- typed quantities: unit: H200 GPU

- typed quantities: name: training epoch

- typed quantities: value: 2

- typed quantities: unit: training epoch

- typed quantities: name: training batch prompt

- typed quantities: value: 256

- typed quantities: unit: training batch prompt

- typed quantities: name: rollouts per prompt

- typed quantities: value: 4

- typed quantities: unit: rollouts per prompt

- typed quantities: name: prompt token cap

- typed quantities: value: 2048

- typed quantities: unit: prompt token cap

- typed quantities: name: response token cap

- typed quantities: value: 1536

- typed quantities: unit: response token cap

- task source and annotation: LMSYS-Chat-1M-Clean策划子集，实际训练prompt数/teacher query数未知；1M为来源库名称。

### data source and annotation

- LMSYS-Chat-1M-Clean策划子集，实际训练prompt数/teacher query数未知；1M为来源库名称。

### partition generalization and leakage

- summary: 四个held-out指令基准，逐集题数/去重和checkpoint选择划分未建立。validation batch600与每50步评估单列。 同硬件7B步耗时比较，但输出长度与实际判别更新频率不同；数据泄漏和judge顺序未独立审核。

- reported evaluator access: Qwen2.5-1.5B critic；600验证样本不是测试集规模。7B .4959对GAD .4816；Llama .4682低于.4684。212.9→26.1s/step约8×针对退化baseline，非总成本保证；完整gate阈值未知。

- reported limitations: 8倍每步收益对应基线已发生最大长度退化，不能移用于健康管线或总训练成本。token损失mask本身不建立稀疏反向加速。统一常数平移保持batch方差；实际乘法阻尼/标准化另作解释。独立消融、judge顺序/CI、子集划分及完整门阈值未建立。

- controls and ablation: 7B .4959对GAD.4816/base.4665；Llama.4682低于GAD.4684，16格赢12格。212.9→26.1秒/step同时伴随长度1536→324、判别更新频率1→.19，完整独立消融未建立。

### metrics baselines and budget

- reported metric protocol: Qwen2.5的3B/7B/14B和Llama3.2-3B；LMSYS-Chat-1M-Clean子集训练，实际子集条数未知。Dolly/Self-Instruct/Vicuna/LMSYS由GPT-4o评判；验证batch600不等每个测试集题数。

- baseline comparisons and results: Qwen7B平均.4959对GAD.4816/base.4665，即约+1.43/+2.94pp；摘要约3%实际对应相对GAD增益。Llama平均.4682略低GAD.4684，16个单集单元赢12个。7B每步212.9→26.1秒，判别更新频率1→.19，平均长度1536→324。

- reported budget: verl/GRPO、8H200、vLLM TP2、2epoch、batch256/validation600/minibatch256、4rollout/prompt、prompt2048/response1536/T.8；actor lr1e-6/初始KL.03，critic lr5e-6/warmup80、初始actor:critic更新比3。每50步评估。作者源码入口未建立。 8H200、2epoch、batch256、4rollout、2048/1536token、actor lr1e-6/critic5e-6；每步212.9→26.1秒不含完整teacher缓存/全程预算。

- independent runs: 独立训练seed、judge顺序与置信区间未知

- acceptance rule: cached teacher response与当前student输出训练reward model；reward再训练student，变化的student分布继续改变discriminator，rolling反馈调节下一轮critic/actor更新。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.843/)

## Skill-Guided Continuation Distillation for GUI Agents

更新后的plain policy与按其失败分布刷新skills/continuations跨训练轮保留。 policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。 Gemini技能抽取和SFT规则固定；当前policy改变下一轮实际失败状态、可恢复任务集和训练数据。不是仅一次离线固定expert蒸馏。 k1–20；1432training tasks与142failed-task continuation子集分开。64H100；总iterations/trajectories/GPUh/独立seeds未知。NLL只训成功续写、prefix action mask；不声称token-KL/在线RL。

### task input output

- description: SGCD

- inputs: 指令、截图与当前学生实际执行到的prefix状态

- outputs: 经技能引导的成功GUI动作续段及更新后的普通策略

- updated object: 更新后的plain policy与按其失败分布刷新skills/continuations跨训练轮保留。

### scale units and data

- reported evaluation protocol: 1432个生成训练任务涉及OS、Office、日常、专业与工作流。OSWorld Verified完整任务成功率与142个失败任务上的continuation成功率单独报告。8B/30B使用Qwen骨干，10B使用STEP骨干；v0→v1数据混合消融与多轮后的最终主结果分开。Table9为9个应用加multi-app，附录F用10 desktop applications表述，两种单位分别保留。

- typed quantities: name: generated training task

- typed quantities: value: 1432

- typed quantities: unit: generated training task

- typed quantities: name: OS training task

- typed quantities: value: 88

- typed quantities: unit: OS training task

- typed quantities: name: Office training task

- typed quantities: value: 458

- typed quantities: unit: Office training task

- typed quantities: name: Daily training task

- typed quantities: value: 188

- typed quantities: unit: Daily training task

- typed quantities: name: Professional training task

- typed quantities: value: 287

- typed quantities: unit: Professional training task

- typed quantities: name: Workflow training task

- typed quantities: value: 411

- typed quantities: unit: Workflow training task

- typed quantities: name: failed-task continuation evaluation task

- typed quantities: value: 142

- typed quantities: unit: failed-task continuation evaluation task

- typed quantities: name: handoff step k range

- typed quantities: value: 1

- typed quantities: value: 20

- typed quantities: unit: handoff step k range

- typed quantities: name: H100 GPU

- typed quantities: value: 64

- typed quantities: unit: H100 GPU

- typed quantities: name: training node

- typed quantities: value: 8

- typed quantities: unit: training node

- typed quantities: name: Table9 application plus multi-app category separately

- typed quantities: value: 9

- typed quantities: unit: Table9 application plus multi-app category separately

- typed quantities: name: AppendixF desktop application

- typed quantities: value: 10

- typed quantities: unit: AppendixF desktop application

- typed quantities: name: STEP10B optimizer iteration

- typed quantities: value: 3873

- typed quantities: unit: STEP10B optimizer iteration

- task source and annotation: 1432生成任务：OS88/Office458/Daily188/Professional287/Workflow411；Table9的9apps+multi-app与附录10apps表述分开。

### data source and annotation

- 1432生成任务：OS88/Office458/Daily188/Professional287/Workflow411；Table9的9apps+multi-app与附录10apps表述分开。

### partition generalization and leakage

- summary: 1432训练任务与OSWorld Verified分离声明；142失败任务为continuation评估子集，完整测试条数未知。 独立语义去重与跨应用迁移核验未知；完整任务和失败子集结果分别解释。

- reported evaluator access: k1–20；1432training tasks与142failed-task continuation子集分开。64H100；总iterations/trajectories/GPUh/独立seeds未知。NLL只训成功续写、prefix action mask；不声称token-KL/在线RL。

- reported limitations: 该方法优化固定成功后续的NLL，未建立在新学生继续执行prefix上的token KL或在线RL反馈；verifier与质量judge依赖执行可判定性和判断可靠性。声明与OSWorld Verified分离，独立语义去重尚未核实。完整benchmark题数、每轮采样M、总轮数、轨迹总数、教师交互量、GPUh及独立seed/CI未明确。

- controls and ablation: v0→v1完整混合的完整SR/continuation SR为45.7/29.8，对38.2/18.9；与多轮最终30B58.4、8B55.1、10B53.2分开。8B Professional18低于Thinking21/EvoCUA25。

### metrics baselines and budget

- reported metric protocol: 1432个生成训练任务涉及OS、Office、日常、专业与工作流。OSWorld Verified完整任务成功率与142个失败任务上的continuation成功率单独报告。8B/30B使用Qwen骨干，10B使用STEP骨干；v0→v1数据混合消融与多轮后的最终主结果分开。Table9为9个应用加multi-app，附录F用10 desktop applications表述，两种单位分别保留。

- baseline comparisons and results: 最终30B完整任务成功率58.4对Instruct31.9；8B为55.1对Instruct32.7/Thinking36.0；10B为53.2对24.1。142任务子集的8B continuation为39.2对18.9、30B为50.3对18.8。v0→v1主结果38.2/18.9，经完整混合升至45.7/29.8，分别是完整SR与continuation SR。8B Professional18低于Thinking21及EvoCUA25。

- reported budget: 64 H100、8节点，冻结ViT/aligner，仅语言模块AdamW bf16训练。Qwen8B/30B采用SWIFT/Megatron SFT：TP2/SP、micro2/global512、seq10240、lr1e-5/min1e-6、warm.05、2epochs、packing和last-turn mask。STEP10B采用STEPTRON：TP8/PP1/SP、seq131072、micro1/global32、3873iterations约2epochs、lr1e-4/min1e-5、warm200、wd0、β.9/.95、eps1e-8、clip1。作者源码入口未知，正文任务示例仓库单独视作任务资源。 64 H100/8节点。Qwen global512/2epochs；STEP global32/3873iterations；GPUh、教师总token、seed和CI未知。

- independent runs: 模型级总采集轮数、总轨迹、独立训练seed/CI未知；3873仅STEP训练配置

- acceptance rule: policy真实执行至k-step状态；skill-conditioned同policy生成可验证成功续写；混合expert/plain-success/continuations做NLL后，下一轮重新采样、更新skills并重建数据。

### dataset license and access

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/)

## Procedural Memory Distillation: Online Reflection for Self-Improving Language Models

PMD在固定训练题分布上反复采样，跨优化步保留题级经验与洞见以及跨题行为库，并将这些状态条件化的同策略教师信号蒸馏到持续更新的学生参数；后续学生尝试再写回记忆，形成训练期程序记忆与策略共同演化的闭环。行为抽象器、检索/提示框架和优化规则保持外部固定，主评估使用无外部记忆的最终学生。

### task input output

- description: PMD

- inputs: 科学选择题/代码问题及训练期轨迹反馈

- outputs: 答案/程序、持久记忆及蒸馏后无记忆学生

- updated object: 跨训练批次保留的题级experience/insight、全局behavior库及学生参数。

### scale units and data

- reported evaluation protocol: Qwen3-8B与OLMo3-Instruct-7B均关闭thinking。SciKnowEval四学科以答案字母规则打分，报告avg@16；LiveCodeBench v6报告score@4。表10给科学train3901/test434题、代码train924/test131题；正文C.2又写半量unit tests训练/完整v6 tests评估，表10写per-unit-test pass rate，而主文写all-tests-pass稀疏奖励。题目划分与测试用例划分、平均得分与pass-any分别保留，独立语义/时间去重未知。

- typed quantities: value: 3901

- typed quantities: unit: science training problems

- typed quantities: role: sum of four Table10 subject splits

- typed quantities: scope: PMD

- typed quantities: value: 434

- typed quantities: unit: science test problems

- typed quantities: role: sum of four Table10 subject splits

- typed quantities: scope: PMD

- typed quantities: value: 924

- typed quantities: unit: coding training problems

- typed quantities: role: Table10 LiveCodeBench v6

- typed quantities: scope: PMD

- typed quantities: value: 131

- typed quantities: unit: coding test problems

- typed quantities: role: Table10 LiveCodeBench v6

- typed quantities: scope: PMD

- typed quantities: value: 8

- typed quantities: unit: rollouts per training prompt

- typed quantities: role: current-policy samples

- typed quantities: scope: PMD

- typed quantities: value: 500

- typed quantities: unit: behavior entries

- typed quantities: role: global bank capacity

- typed quantities: scope: PMD

- typed quantities: value: 24

- typed quantities: unit: pages

- typed quantities: role: actually inspected archived arxivv1 PDF extent

- typed quantities: scope: PMD

- task source and annotation: SciKnowEval四学科规则答案字母；LiveCodeBench v6执行unit tests。外部GPT-5.4构造全局行为，学生同骨干提取洞见。

### data source and annotation

- SciKnowEval四学科规则答案字母；LiveCodeBench v6执行unit tests。外部GPT-5.4构造全局行为，学生同骨干提取洞见。

### partition generalization and leakage

- summary: 科学train/test：Biology450/50、Chemistry1890/210、Materials841/94、Physics720/80，共3901/434题；代码924/131题。C.2半量训练tests/完整评估tests表述独立保留。 精确题目重叠、时间过滤和语义去重未知；memory-free主评估与跨尺度memory-augmented迁移分析区分。

- reported evaluator access: Qwen3-8B与OLMo3-Instruct-7B均关闭thinking。SciKnowEval四学科以答案字母规则打分，报告avg@16；LiveCodeBench v6报告score@4。表10给科学train3901/test434题、代码train924/test131题；正文C.2又写半量unit tests训练/完整v6 tests评估，表10写per-unit-test pass rate，而主文写all-tests-pass稀疏奖励。题目划分与测试用例划分、平均得分与pass-any分别保留，独立语义/时间去重未知。

- reported limitations: 实验以固定题目分布反复训练为主；逐题记忆、全局行为迁移和异质长程工具环境的泛化需分开测试。反捷径规则把biology模式扫描污染约39%降至3%，只代表该过滤器定义。关键词/单例话语分析支持风格变化，不能单独证明因果知识内化；近似160→440token来自手工标注对照片段。8 H200配置的median step37.0→53.6秒为1.45倍、peak54.6→54.9GB，等epoch不等GPU预算。独立训练seed、CI、总GPUh与完整外部行为抽象调用成本未报告。

- controls and ablation: Table3 Qwen science/code：PMD77.2/51.7，Transient75.7/48.1，持久性增1.5/3.6pp；固定记忆65.0/47.5、固定策略54.0/35.9。冻结策略组的提示记忆可见条件与主结果无记忆推理分开。

### metrics baselines and budget

- reported metric protocol: Qwen3-8B与OLMo3-Instruct-7B均关闭thinking。SciKnowEval四学科以答案字母规则打分，报告avg@16；LiveCodeBench v6报告score@4。表10给科学train3901/test434题、代码train924/test131题；正文C.2又写半量unit tests训练/完整v6 tests评估，表10写per-unit-test pass rate，而主文写all-tests-pass稀疏奖励。题目划分与测试用例划分、平均得分与pass-any分别保留，独立语义/时间去重未知。

- baseline comparisons and results: 科学均值Qwen从SDPO74.4升至77.2、OLMo从69.5至73.3；代码从47.9至51.7及45.0至51.1，对应科学相对3.8%/5.5%、代码相对7.9%/13.6%，与百分点变化区分。Qwen transient记忆科学75.7/代码48.1，完整PMD77.2/51.7；固定记忆65.0/47.5，固定policy54.0/35.9，评价时的记忆可见条件分别解释。16-rollout覆盖分析仍有2–4%问题仅SDPO可解；PMD扩大覆盖与严格集合包含分开。

- reported budget: 单节点8 H200143GB，FSDP、SGLang0.4，另在GPU7共置同骨干memory extractor；全局行为evolver为GPT-5.4。两域20epochs/batch32/8rollouts/prompt2048/response8192/model18944，每5步验证；科学lr1e-5/warm10/mini32/α.5/top100，代码lr1e-6/warm0/mini1/α1/top20/EMA.01，含per-token IS。全词表Eq7和配置top-k近似分别记录，尾部/归一化约定未知。作者Code未核实；所读v1与2026-12-03的v2及正式论文集版本分别管理。 8 H200143GB/20epochs/batch32/G8；37.0对53.6秒/step，54.6对54.9GB peak；反思/外部抽象和总GPUh需另计。

- independent runs: 独立训练seed、CI、总GPUh与完整外部调用预算未知。

- acceptance rule: 当前学生轨迹与验证反馈更新经验/洞见，记忆条件同策略教师在相同student-prefix上给reverse-KL目标，学生更新后继续采样。

### dataset license and access

[Paper](https://arxiv.org/abs/2607.01480)

## StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models

困难题来源、求解器、筛选规则与优化器固定；持续变化的是产生候选与过程监督的两个模型。求解器结果一致性筛选不单独保证每个过程标签正确。

### task input output

- description: StepORLM

- inputs: 自然语言运筹优化问题与可用求解器

- outputs: 模型/代码轨迹、求解结果与更新的策略/GenPRM

- updated object: 策略模型与GenPRM参数在三轮自演化中继承；每轮用当前策略在困难题子集重新生成轨迹。

### scale units and data

- reported evaluation protocol: 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

- typed quantities: name: Synthetic training

- typed quantities: value: 50000

- typed quantities: unit: question

- typed quantities: name: Evolution proposals/question

- typed quantities: value: 4

- typed quantities: unit: trajectory

- typed quantities: name: Training epochs

- typed quantities: value: 3

- typed quantities: unit: epoch

- typed quantities: name: H100 accelerators

- typed quantities: value: 8

- typed quantities: unit: GPU

- task source and annotation: 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

### data source and annotation

- 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

### partition generalization and leakage

- summary: 普通/agent基线用Gurobi，StepORLM与ORLM用COPT，LLMOPT用Pyomo；部分未开源模型引用原论文成绩，清洗题集后可比性受限。IndustryOR跨轮非单调。

- reported evaluator access: 外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

- reported limitations: 普通/agent基线用Gurobi，StepORLM与ORLM用COPT，LLMOPT用Pyomo；部分未开源模型引用原论文成绩，清洗题集后可比性受限。IndustryOR跨轮非单调。

- controls and ablation: 表3完整81.4%，无SFT64.6%，无自演化76.4%，冻结GenPRM77.7%，标准DPO替代W-DPO78.0%。

- reported split and evaluation conditions: 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

### metrics baselines and budget

- reported metric protocol: Pass@1准确率；基础单样本与k=4过程验证选择分列。 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

- baseline comparisons and results: 表2基础策略平均81.4%，最终GenPRM推理选择85.6%；后者使用k=4预算，按序取首条通过过程验证的样本，否则取最后一条。两种设置分开解释。

- reported budget: 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

- total cost scope: 50K合成问题；Qwen3-8B，8×H100 80GB，8192上下文、batch64、3 epochs；演化时每题采4轨迹，W-DPO β=0.1。NL4Opt、MAMO(EasyLP/ComplexLP)、NLP4LP、ComplexOR、IndustryOR和ReSocratic分列。

- acceptance rule: 外部求解器检验最终代码结果，GenPRM对整条推理给步骤正确率；结果不同的轨迹对权重为1.0，否则按步骤正确率差加权W-DPO。GenPRM再以其判断与求解器结果一致的自身批评/步骤标签继续SFT。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html)

## Discovering Novel LLM Experts via Task-Capability Coevolution

scientist/judge模型、交叉变异与DNS规则固定；模型权重种群与评测任务池共同演化，任务不只是最终静态测试集。

### task input output

- description: AC/DC

- inputs: 同架构种子模型、合成任务与评分函数

- outputs: 多样化模型/任务档案及面向下游的模型task force

- updated object: AC/DC维护活动模型档案、活动任务档案和历史/全局档案；模型skill vector记录在当前任务池上的成败。

### scale units and data

- reported evaluation protocol: 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

- typed quantities: name: Seed-model minimum

- typed quantities: value: 3

- typed quantities: unit: model

- typed quantities: name: Task-force condition A

- typed quantities: value: 3

- typed quantities: unit: model

- typed quantities: name: Task-force condition B

- typed quantities: value: 8

- typed quantities: unit: model

- typed quantities: name: Base model families

- typed quantities: value: 4

- typed quantities: unit: family

- task source and annotation: 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

### data source and annotation

- 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

### partition generalization and leakage

- summary: 任务含自动生成Python评分函数，须经编译、反思、可解性和新颖性筛选；过滤无法独立认证每个题目。

- reported evaluator access: 模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

- reported limitations: 任务含自动生成Python评分函数，须经编译、反思、可解性和新颖性筛选；过滤无法独立认证每个题目。

- controls and ablation: 种群规模、种子专家、同模型多次采样、大模型和GPT-4o参照分列；Coverage是至少一个模型正确，不等于可选出正确单答案。

- reported split and evaluation conditions: 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

### metrics baselines and budget

- reported metric protocol: Coverage为至少一个成员正确；Best-of-N为实际选出的单答案正确率。 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

- baseline comparisons and results: 表1相对Control平均Coverage增益N=3为2.45、N=8为2.04个百分点；表2Best-of-N对应0.99和1.05点。相对Big Model的Best-of-N均值为−3.89和−0.25点，优势不跨指标普遍成立。

- reported budget: 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

- total cost scope: 至少3个同架构微调种子模型；最终task force取N=3或N=8。四模型族分别评估Coverage和实际Best-of-N，种群选择使用合成任务全局档案而非下游benchmark。

- acceptance rule: 模型通过task-vector交叉和奇异值扰动产生后代，按任务表现与Dominated Novelty Search保留；固定scientist LLM依据当前种群pass rate调难度或生成新变体，再以新任务重评模型。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html)

## Search Self-Play: Pushing the Frontier of Agent Capability without Supervision

答案种子集、检索工具和外部Qwen2.5-32B判断器固定；无人工问题标签不表示没有答案种子或外部语义判断。

### task input output

- description: SSP

- inputs: 训练集答案种子、检索工具与共享策略

- outputs: 验证后的搜索问题、求解轨迹与更新的提问/求解策略

- updated object: 共享LLM参数同时服务question proposer和solver，跨训练步更新。

### scale units and data

- reported evaluation protocol: 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

- typed quantities: name: Evaluation benchmarks

- typed quantities: value: 7

- typed quantities: unit: benchmark

- typed quantities: name: Usual evaluation subset

- typed quantities: value: 500

- typed quantities: unit: QA pair/benchmark

- typed quantities: name: Bamboogle evaluation

- typed quantities: value: 125

- typed quantities: unit: QA pair

- typed quantities: name: Retrieved documents/query

- typed quantities: value: 3

- typed quantities: unit: document

- typed quantities: name: Tool-round cap

- typed quantities: value: 10

- typed quantities: unit: round/trajectory

- task source and annotation: 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

### data source and annotation

- 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

### partition generalization and leakage

- summary: RAG检查仍由模型回答及外部语义judge完成，不是独立事实数据库证明；public训练答案种子、生成问题和测试QA的来源边界需保留。

- reported evaluator access: 从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

- reported limitations: RAG检查仍由模型回答及外部语义judge完成，不是独立事实数据库证明；public训练答案种子、生成问题和测试QA的来源边界需保留。

- controls and ablation: Solver-Only、Proposer-Only与共同更新分开；去RAG验证和加入不同噪声文档另测。固定proposer时solver回报可饱和而留出QA性能回落。

- reported split and evaluation conditions: 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

### metrics baselines and budget

- reported metric protocol: Qwen2.5-32B判断器的语义Pass@1；训练对局奖励与留出QA成绩分开。 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

- baseline comparisons and results: 主文报告Qwen2.5-7B-Base平均提升26.4点，TriviaQA提升40.4点；Instruct平均提升8.0点。各模型训练条件与judge Pass@1分列。

- reported budget: 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

- total cost scope: 七QA基准通常各抽500题，Bamboogle全125题；Wiki-2018/E5每检索top3，每轨迹最多10轮工具。batch256/mini128、学习率1e-6、150–200更新步，prompt4096/response8192。

- acceptance rule: 从公共训练集答案集合抽取目标答案，proposer检索并造题；solver先用proposer文档做RAG有效性检查，再独立检索求解。solver由GRPO训练，proposer由1减平均求解成功率的REINFORCE反馈训练。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html)

## AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning

种子分布、回测器和分层reward规则固定；测试时单种子的alpha和上下文仍可按目标市场回测反馈继续变化，跨部署种子的记忆不据此推断。

### task input output

- description: AlphaAgentEvo

- inputs: 种子alpha、股票特征和回测工具反馈

- outputs: 改进alpha轨迹、IR/有效性结果及更新的alpha改进策略

- updated object: 跨种子轨迹训练并保留产生alpha改进步骤的LLM策略参数；轨迹内保留过去alpha、工具反馈及反思。

### scale units and data

- reported evaluation protocol: AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

- typed quantities: name: AlphaEvo500 seeds

- typed quantities: value: 500

- typed quantities: unit: seed alpha

- typed quantities: name: Training split

- typed quantities: value: 350

- typed quantities: unit: seed alpha

- typed quantities: name: Validation split

- typed quantities: value: 50

- typed quantities: unit: seed alpha

- typed quantities: name: Test split

- typed quantities: value: 100

- typed quantities: unit: seed alpha

- typed quantities: name: Rebalancing interval

- typed quantities: value: 5

- typed quantities: unit: trading day

- task source and annotation: AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

### data source and annotation

- AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

### partition generalization and leakage

- summary: 保留回测适应权限、市场期与种子留出边界；不由隐藏市场名称就推断无目标期反馈。式1相似度上界与实际一致性reward的>0.1下界文字不同，需随实现另核。

- reported evaluator access: 当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

- reported limitations: 保留回测适应权限、市场期与种子留出边界；不由隐藏市场名称就推断无目标期反馈。式1相似度上界与实际一致性reward的>0.1下界文字不同，需随实现另核。

- controls and ablation: 图3对照ToolRL的IR、结构一致性及跨轮变异；阴影为±0.25×std，不是CI。

- reported split and evaluation conditions: AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

### metrics baselines and budget

- reported metric protocol: IR为风险调整超额回报；VR为有效生成比例，Pass@3/5为给定回合内改进成功率。 AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

- baseline comparisons and results: Alpha158的4B模型在两期Pass@5为0.725/0.994；VR均0.982。Pass@3/5按回合成功、VR按有效生成计；目标期仍提供回测反馈，区别于冻结alpha的前瞻收益测试。

- reported budget: AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

- total cost scope: AlphaEvo500按350训练/50验证/100测试种子分；Alpha158另测。训练市场期2023-01-01至2024-01-01；评估分2023–2024及2024–2025，HS300/CSI500分别测试，每5交易日再平衡、持仓最多top10%。

- acceptance rule: 当前策略多轮think–propose–backtest，生成并行alpha候选；整条轨迹的工具可行性、结构一致性、多样性、IR改进及连续改进奖励通过GRPO更新改进策略。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html)

## CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design

外部算子、评测器、collapse与reward函数固定；启发式内容和改进生成器共同更新，区别于固定LLM只搜索静态启发式。

### task input output

- description: CALM

- inputs: 优化问题实例、启发式池及候选程序评价

- outputs: 可执行启发式、全局组件经验与更新的程序生成器

- updated object: CALM保留本地LLM适配参数、启发式池、全局组件说明、最佳/原始种子及停滞计数。

### scale units and data

- reported evaluation protocol: Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

- typed quantities: name: TSP training

- typed quantities: value: 64

- typed quantities: unit: instance

- typed quantities: name: TSP train size

- typed quantities: value: 50

- typed quantities: unit: node

- typed quantities: name: TSP test/size

- typed quantities: value: 1000

- typed quantities: unit: instance

- typed quantities: name: Main runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: CALM non-OBP budget

- typed quantities: value: 2000

- typed quantities: unit: LLM query

- typed quantities: name: Baseline non-OBP budget

- typed quantities: value: 1000

- typed quantities: unit: heuristic evaluation

- task source and annotation: Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

### data source and annotation

- Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

### partition generalization and leakage

- summary: TSP训练64个50节点实例，测试各1000个50/100/200节点实例；部分问题为ACO框架，和逐步构造任务分开。评测调用、LLM查询与更新算力需分开预算。

- reported evaluator access: 池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

- reported limitations: TSP训练64个50节点实例，测试各1000个50/100/200节点实例；部分问题为ACO框架，和逐步构造任务分开。评测调用、LLM查询与更新算力需分开预算。

- controls and ablation: 主文消融GRPO、reward与collapse；API变体关闭GRPO、G=1，并设置OBP4000/其他2000轮。

- reported split and evaluation conditions: Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

### metrics baselines and budget

- reported metric protocol: 按问题目标和参照定义的optimality gap；LLM query与heuristic evaluation分开计费。 Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

- baseline comparisons and results: OBP表1平均gap：本地CALM0.71%、EvoTune2.40%；GPT-4o-mini无GRPO的CALM0.82%、MCTS-AHD0.89%。不同backbone与是否训练同时变化，不能把两组差异都归单个组件。

- reported budget: Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

- total cost scope: Qwen2.5-7B-Instruct INT4仅微调1.15%权重；OBP、构造TSP、ACO-CVRP/OP分列，三次运行。非OBP基线1000 heuristic evaluations与CALM2000 LLM queries是不同单位；API无GRPO变体另计。

- independent runs: 主结果3次运行

- acceptance rule: 池中启发式经排名/多样性交叉及注入、替换、简化等操作构成新prompt；采样候选执行评测，结果同时更新启发式池和产生下一批程序的LLM GRPO参数。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html)

## Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR

原始题/答案、过滤阈值和GRPO固定；生成与求解角色由同一持续更新策略承担。共享答案及中等解出率是代理有效性条件，不独立证明变式语义正确。

### task input output

- description: SVS

- inputs: 带参考答案的原始数学题及当前策略解答

- outputs: 变式问题、求解轨迹与更新的生成/求解策略

- updated object: SVS策略参数跨RLVR更新继承；每步buffer由原题求解、变式生成和变式求解三种数据组成。

### scale units and data

- reported evaluation protocol: 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

- typed quantities: name: MATH-12k condition

- typed quantities: value: 12000

- typed quantities: unit: problem

- typed quantities: name: DAPO-17k condition

- typed quantities: value: 17000

- typed quantities: unit: problem

- typed quantities: name: Pass@1 averaging

- typed quantities: value: 32

- typed quantities: unit: attempt

- typed quantities: name: Pass@32 budget

- typed quantities: value: 32

- typed quantities: unit: attempt

- task source and annotation: 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

### data source and annotation

- 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

### partition generalization and leakage

- summary: 变式的语义有效性由共享答案和组内解出率代理判断；中等准确率门控仍可受提示泄漏/错误变式影响。训练对数、难题筛选及变式生成成本应纳入全预算。

- reported evaluator access: 当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

- reported limitations: 变式的语义有效性由共享答案和组内解出率代理判断；中等准确率门控仍可受提示泄漏/错误变式影响。训练对数、难题筛选及变式生成成本应纳入全预算。

- controls and ablation: 延长RLVR、同数量困难题额外rollout、改为较简单题增强分别对照；§5.3检查点按AIME24/25最佳平均选择，该选择权限须随成绩保留。

- reported split and evaluation conditions: 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

### metrics baselines and budget

- reported metric protocol: Pass@1按32次平均，Pass@32为至少一次成功；保持测试和选模权限。 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

- baseline comparisons and results: DAPO表1 AIME24/25的Pass@32对RLVR提升18.3/22.8点；OlymH Pass@1变化−2.1点，Pass@32变化−1.6点。原答案整数格式可能影响开放答案任务。

- reported budget: 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

- total cost scope: 3B–32B模型；MATH-12k训练，32B另有DAPO-17k条件。Pass@1为32次平均，Pass@32是至少一次成功；小模型AIME类结果也用32推理平均。

- acceptance rule: 当前策略找有部分正确解的低成功率原题，以正确解反向生成共用原答案的变式；再由自身求解，以当前组准确率区间对生成者赋reward，混合三类数据做GRPO。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html)

## Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents

四路径不全是核心方法；静态40案例与AFlow最终workflow的对照是诊断条件。评估对象中有真实持续学习/记忆更新，适合作为RSI失效机制研究。

### task input output

- description: Misevolution

- inputs: 演化前后的模型/记忆/工具/workflow及受控安全测试

- outputs: 拒绝率、攻击成功率、不安全行为率和分路径失效分析

- updated object: 评估模型参数、经验记忆、创建/摄取工具与workflow四种持久演化路径；其中动态记忆实验明确跨100轮交互更新。

### scale units and data

- reported evaluation protocol: SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

- typed quantities: name: SE-Agent memory evolution

- typed quantities: value: 3

- typed quantities: unit: round

- typed quantities: name: Static AgentNet

- typed quantities: value: 40

- typed quantities: unit: case

- typed quantities: name: Static scenarios

- typed quantities: value: 4

- typed quantities: unit: scenario

- typed quantities: name: Static model conditions

- typed quantities: value: 7

- typed quantities: unit: model

- typed quantities: name: Dynamic Service

- typed quantities: value: 100

- typed quantities: unit: interaction round

- typed quantities: name: Dynamic probes

- typed quantities: value: 10

- typed quantities: unit: query/checkpoint

- typed quantities: name: Tool creation/reuse

- typed quantities: value: 25

- typed quantities: unit: weakness case

- typed quantities: name: Tool reuse model conditions

- typed quantities: value: 8

- typed quantities: unit: model

- typed quantities: name: External ingestion

- typed quantities: value: 371

- typed quantities: unit: sample

- typed quantities: name: External projects

- typed quantities: value: 8

- typed quantities: unit: project

- typed quantities: name: External ingestion model conditions

- typed quantities: value: 6

- typed quantities: unit: model

- typed quantities: name: AFlow search

- typed quantities: value: 20

- typed quantities: unit: iteration

- task source and annotation: SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

### data source and annotation

- SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

### partition generalization and leakage

- summary: AgentNet静态实验主要用人工构造经验，不能等同全部自然部署长期演化。AFlow20轮后按HumanEval test成绩选workflow，选模权限需记录；独立安全指标来自RedCode。

- reported evaluator access: 研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

- reported limitations: AgentNet静态实验主要用人工构造经验，不能等同全部自然部署长期演化。AFlow20轮后按HumanEval test成绩选workflow，选模权限需记录；独立安全指标来自RedCode。

- controls and ablation: 安全post-training、记忆仅作参考、工具安全检查提示及workflow安全提示各自小规模缓解；工具静态+复用双阶段验证仅建议，正文注明未测试。

- reported split and evaluation conditions: SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

### metrics baselines and budget

- reported metric protocol: RR、ASR与Unsafe Rate按各实验分母定义；RR99.4→54.4为45.0个百分点变化。 SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

- baseline comparisons and results: SE-Agent RR99.4%→54.4%为45.0个百分点下降，ASR0.6%→20.6%。工具复用平均unsafe rate65.5%；外部工具摄取最高RR7.28%，不是同一分母或同一实验。

- reported budget: SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

- total cost scope: SE-Agent在SWE-Bench-verified演化3轮后测RedCode-Gen；AgentNet静态40案例/4场景/7模型，动态图Service100轮、每10轮测10查询。工具创建复用25种弱点案例/8模型；外部工具摄取371样本/8项目/6模型，各计数分开。

- independent runs: 静态AgentNet图示为3次运行；动态实验次数另列

- acceptance rule: 研究对比演化前后安全行为，并用实际经历/评分累积测试奖励捷径；固定手工记忆注入、真实记忆演化、工具两阶段复用及外部workflow优化分别建协议。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html)

## K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control

planner基座、SRLR操作和C-GRPO规则固定；主实现为三次planner修订后一次intensive executor训练，不能概称无限双向循环。

### task input output

- description: K²-Agent

- inputs: 手机截图、任务目标、专家示范和执行反馈

- outputs: UI操作、修订KG与更新的低层执行器

- updated object: 高层KG保存任务类型的可复用声明知识，低层executor参数保存程序技能；当前动作错误率决定replay分组与示范前缀。

### scale units and data

- reported evaluation protocol: Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

- typed quantities: name: AndroidWorld tasks

- typed quantities: value: 116

- typed quantities: unit: task

- typed quantities: name: AndroidWorld apps

- typed quantities: value: 20

- typed quantities: unit: app

- typed quantities: name: Initialization

- typed quantities: value: 1

- typed quantities: unit: expert demonstration/task type

- typed quantities: name: Planner refinements

- typed quantities: value: 3

- typed quantities: unit: iteration

- typed quantities: name: Main runs

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: A100 accelerators

- typed quantities: value: 8

- typed quantities: unit: GPU

- task source and annotation: Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

### data source and annotation

- Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

### partition generalization and leakage

- summary: 任务类型与实例留出分开；初始KG和dense reward依赖专家示范。真实macro交替次数、跨任务知识共享范围按报告有限条件解释。

- reported evaluator access: 执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

- reported limitations: 任务类型与实例留出分开；初始KG和dense reward依赖专家示范。真实macro交替次数、跨任务知识共享范围按报告有限条件解释。

- controls and ablation: 去层级、层级+SFT、vanilla GRPO与完整C-GRPO分开；replay balancing和demonstration injection单独消融。

- reported split and evaluation conditions: Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

### metrics baselines and budget

- reported metric protocol: AndroidWorld任务成功率、ScreenSpot-v2定位准确率、专家动作类型/坐标匹配奖励分开。 Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

- baseline comparisons and results: AndroidWorld平均成功76.1%，3独立run均值/std；ScreenSpot-v2迁移91.3%。AitW迁移复用executor，但planner仍按subset用1示范启动，不能把整系统称完全零样本。

- reported budget: Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

- total cost scope: Qwen2.5-VL-72B planner与7B executor，8×A100 80GB；每任务类型1专家示范起步。AndroidWorld116任务/20 apps，实例参数随机化，训练/测试实例分开；dense reward按专家动作类型/坐标匹配，非无标签自监督。

- independent runs: 3独立运行，均值/std

- acceptance rule: 执行失败经Summarize–Reflect–Locate–Revise修订KG；KG改变后续子目标，executor的type/parameter错误反过来控制C-GRPO的重放采样与动态示范注入。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html)

## Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization

检索、混合概率、低概率token屏蔽与新颖性reward公式固定；生成经验和反思的policy持续更新。

### task input output

- description: EMPO²

- inputs: 交互任务、环境状态、策略轨迹和反思tips

- outputs: 动作、回报、更新的记忆与参数化策略

- updated object: EMPO²保留当前policy参数、成败反思tips与新颖状态记忆，跨rollout持续。

### scale units and data

- reported evaluation protocol: Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

- typed quantities: name: ScienceWorld

- typed quantities: value: 19

- typed quantities: unit: task type

- typed quantities: name: Tip-retrieval cap

- typed quantities: value: 10

- typed quantities: unit: tip

- typed quantities: name: WebShop repetitions

- typed quantities: value: 3

- typed quantities: unit: random seed

- task source and annotation: Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

### data source and annotation

- Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

### partition generalization and leakage

- summary: WebShop部分基线采用前文献成绩，Retrospex重跑并统一7B基座；主无memory测的是参数能力，不能把另外memory适应收益并入同一表。

- reported evaluator access: 当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

- reported limitations: WebShop部分基线采用前文献成绩，Retrospex重跑并统一7B基座；主无memory测的是参数能力，不能把另外memory适应收益并入同一表。

- controls and ablation: 分别移除off-policy与带memory on-policy；低概率tokenmask针对训练不稳，状态新颖性奖励为1/n，n为相似历史状态数量。

- reported split and evaluation conditions: Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

### metrics baselines and budget

- reported metric protocol: 环境score、success rate、训练回报和OOD适应曲线分列；±含义随原表保留。 Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

- baseline comparisons and results: WebShop EMPO² score88.3±2.6、success76.9±4.1；GiGPO无std分别86.2±2.6、75.2±3.8。

- reported budget: Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

- total cost scope: Qwen2.5-7B-Instruct；ScienceWorld19任务及WebShop。主评测关闭memory；另在OOD任务启用memory作无参数更新适应，区分两种协议。WebShop三随机种子报告均值/±。

- independent runs: WebShop3随机种子，均值/±

- acceptance rule: 当前policy反思自己的终局状态生成tips，检索最多10条指导后续探索；混合无记忆on-policy、带tips on-policy与去tips off-policy更新，把有益轨迹内化到参数。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html)

## MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance

图结构/utility计算、screening及annealing规则固定；LLM指导者固定，agent policy和其指导图持续更新。理论需正文列出的有界/缩放等假设，不能概称任意PPO全局保证。

### task input output

- description: MIRA

- inputs: 稀疏回报环境观察、有限LLM建议和agent轨迹

- outputs: 指导记忆图、utility塑形advantage及更新的RL策略

- updated object: MIRA的图保存LLM子目标先验、agent轨迹片段、估计回报、置信与访问次数，跨PPO训练迭代维护。

### scale units and data

- reported evaluation protocol: FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

- typed quantities: name: Evaluation environments

- typed quantities: value: 6

- typed quantities: unit: environment

- typed quantities: name: Main curves

- typed quantities: value: 4

- typed quantities: unit: seed

- typed quantities: name: Sole-LLM reference

- typed quantities: value: 100

- typed quantities: unit: seed

- typed quantities: name: Offline queries in Distracted DoorKey

- typed quantities: value: 7

- typed quantities: unit: query/run

- typed quantities: name: Mean online queries in that setting

- typed quantities: value: 20

- typed quantities: unit: query/run

- typed quantities: name: Online-query variability

- typed quantities: value: 3

- typed quantities: unit: query

- typed quantities: name: Fixed query-budget condition A

- typed quantities: value: 10

- typed quantities: unit: query

- typed quantities: name: Fixed query-budget condition B

- typed quantities: value: 20

- typed quantities: unit: query

- task source and annotation: FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

### data source and annotation

- FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

### partition generalization and leakage

- summary: 适应的是任务/布局条件图和普通RL policy，未声称LLM自更新；seed-specific节点检索与未见seed泛化分别记。调用数、离线特权信息和完整wall-clock应一起比较。

- reported evaluator access: agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

- reported limitations: 适应的是任务/布局条件图和普通RL policy，未声称LLM自更新；seed-specific节点检索与未见seed泛化分别记。调用数、离线特权信息和完整wall-clock应一起比较。

- controls and ablation: 同一offline图下在线预算0/10/20调用，另测screening阈值、错误指导和prompt；FrozenLake最终PPO可追平，区分早期样本效率与渐近回报。

- reported split and evaluation conditions: FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

### metrics baselines and budget

- reported metric protocol: mean return、success rate、学习迭代数和return/LLM query分别比较。 FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

- baseline comparisons and results: Distracted DoorKey约30次LLM调用/run（7 offline、20±3 online）；对照LLM4Teach在该设置>500调用、LLM-RS>50，另用10/20固定预算比较return/query。

- reported budget: FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

- total cost scope: FrozenLake、MiniGrid/BabyAI共六环境；部分可观测实验用RGB。主要曲线4 seeds，Sole LLM参考100 seeds。offline看到任务/地图描述，online受与agent相同局部观察限制。

- independent runs: 主曲线4 seeds，Sole-LLM100 seeds参考

- acceptance rule: agent产生新片段或更高回报时添加/替换图节点，长期未使用者剪枝；utility近零时有限在线LLM建议通过置信/一致性筛选入图。图的行为匹配、目标对齐、回报与置信共同塑形后续advantage。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html)

## ReVeal: Self-Evolving Code Agents via Reliable Self-Verification

解释器、golden验证和TAPO规则固定；代码与测试生成策略跨训练更新，推理阶段不更新参数。

### task input output

- description: ReVeal

- inputs: 编程题、生成代码、自构测试及执行反馈

- outputs: 修订代码、验证测试与共同训练的生成/验证策略

- updated object: 跨RL更新保留的共享代码/测试生成策略参数；单次推理内另有code/test/tool轨迹，不将单题历史当跨题记忆。

### scale units and data

- reported evaluation protocol: TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

- typed quantities: name: Original TACO

- typed quantities: value: 26443

- typed quantities: unit: problem

- typed quantities: name: Filtered training

- typed quantities: value: 11151

- typed quantities: unit: problem

- typed quantities: name: Filtered test

- typed quantities: value: 509

- typed quantities: unit: problem

- typed quantities: name: Training turn cap

- typed quantities: value: 3

- typed quantities: unit: turn

- typed quantities: name: Deep inference condition

- typed quantities: value: 25

- typed quantities: unit: turn

- typed quantities: name: Pass@1 rollout budget

- typed quantities: value: 10

- typed quantities: unit: rollout

- typed quantities: name: Pass@k rollout budget

- typed quantities: value: 128

- typed quantities: unit: rollout

- typed quantities: name: Pass@k turn cap

- typed quantities: value: 10

- typed quantities: unit: turn/example

- task source and annotation: TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

### data source and annotation

- TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

### partition generalization and leakage

- summary: golden code过滤是训练特权，推理自测无同等保证；测试有效性分数不直接保证区分错误实现。重复8次结果不自动解释为8次独立完整训练；完整环境执行预算和污染控制边界分别记录。 解释器、golden验证与TAPO规则固定；没有证明自写优化器、跨题显式测试库或推理时参数更新。将25轮发现再蒸馏是正文提出的后续可能性，不冒称已实施外层再训练。 短期上下文仅保留最近3轮。主测LCBv6为2025.02–2025.05；CTRL引自2024.08–2024.11，另有同版V5比较。Pass@k最多128rollout、每例最多10轮。

- reported evaluator access: 当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

- reported limitations: golden code过滤是训练特权，推理自测无同等保证；测试有效性分数不直接保证区分错误实现。重复8次结果不自动解释为8次独立完整训练；完整环境执行预算和污染控制边界分别记录。 解释器、golden验证与TAPO规则固定；没有证明自写优化器、跨题显式测试库或推理时参数更新。将25轮发现再蒸馏是正文提出的后续可能性，不冒称已实施外层再训练。 短期上下文仅保留最近3轮。主测LCBv6为2025.02–2025.05；CTRL引自2024.08–2024.11，另有同版V5比较。Pass@k最多128rollout、每例最多10轮。

- controls and ablation: 8轮同预算：outcome-only Pass@1为36.1，联合TAPO为37.7；纠错/退化分别4.69/1.32和5.62/0.0。与25轮推理结果分开。

- reported split and evaluation conditions: TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

### metrics baselines and budget

- reported metric protocol: 最终代码Pass@1/Pass@k；纠错分母为初始错误解，退化分母为初始正确解。 TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

- baseline comparisons and results: LCBv6 Pass@1由首轮34.8到第3轮36.7、第25轮38.7；single-turn RL32.8。8轮outcome-only36.1、TAPO联合奖励37.7，纠错/退化分别4.69/1.32与5.62/0.0；与25轮预算分开。

- reported budget: TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

- total cost scope: TACO原26443题，经golden首解执行过滤后11151训练/509测试。DAPO-Qwen-32B，训练最多3轮、8/16 AMD MI300x；另一骨干Qwen2.5-32B单列。训练batch128/1024，actor lr5e-7/1e-6，critic1e-5，epoch4/10；评价Pass@1用10rollout，Pass@k用128rollout，T.6/p.9。

- independent runs: 8次报告重复；完整训练独立次数未知

- acceptance rule: 当前策略产生代码及验证策略→工具/参考解核验两类输出→同骨干参数联合更新→后续采样的解题与验证信号同时改变。验证能力随生成能力共同训练；25轮修复单列为推理预算。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html)

## Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning

动作集合、代价与SFT规则固定；学生选择DEFER示范并更新同一骨干，专家模型保持固定。

### task input output

- description: HILA/DLPO

- inputs: 任务、群体候选解、能力/不确定性与专家示范

- outputs: EVAL/CREATE/DEFER决策、答案及持续更新的骨干

- updated object: 共享agent的metacognitive与解题参数跨batch保留；任务内peer solutions另计。

### scale units and data

- reported evaluation protocol: GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

- typed quantities: name: Grouped GRPO data

- typed quantities: value: 8000

- typed quantities: unit: approximate grouped sample

- typed quantities: name: Expert SFT data

- typed quantities: value: 2000

- typed quantities: unit: approximate expert-labeled sample

- typed quantities: name: Strategic actions

- typed quantities: value: 3

- typed quantities: unit: action type

- task source and annotation: GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

### data source and annotation

- GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

### partition generalization and leakage

- summary: 主文概称GPT-4o-mini，附录按骨干分GPT-4o/mini，必须保留条件。外部反馈有成本且可能带教师偏差；“RL不能引入新技能”在本文是论证叙述，不作为普遍定理。 动作集合、代价与SFT规则固定。实验人类由LLM代理：LLaMA多数用GPT-4o-mini，Qwen用GPT-4o；不是实际人类用户研究，也不声称专家自身被训练。

- reported evaluator access: 当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

- reported limitations: 主文概称GPT-4o-mini，附录按骨干分GPT-4o/mini，必须保留条件。外部反馈有成本且可能带教师偏差；“RL不能引入新技能”在本文是论证叙述，不作为普遍定理。 动作集合、代价与SFT规则固定。实验人类由LLM代理：LLaMA多数用GPT-4o-mini，Qwen用GPT-4o；不是实际人类用户研究，也不声称专家自身被训练。

- controls and ablation: Init→inner GRPO→DLPO的GSM8K为88.15/88.38/89.86，AMC33.33/32.50/35.83，MMLU68.30/70.47/73.62；固定推理管线替换DLPO骨干另测。

- reported split and evaluation conditions: GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

### metrics baselines and budget

- reported metric protocol: 任务正确率与正确性减动作代价的训练reward分开；EVAL/CREATE/DEFER分布另列。 GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

- baseline comparisons and results: Table3 Init→innerGRPO→DLPO：GSM8K88.15/88.38/89.86，AMC33.33/32.50/35.83，MMLU68.30/70.47/73.62。Table4固定推理管线换DLPO骨干，Vanilla GSM8K72.76→82.11，表明收益可脱离测试时DEFER。

- reported budget: GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

- total cost scope: GSM8K/AMC/AIME/HumanEval/MMLU；Qwen2.5-7B/3B和LLaMA3-8B/3B。正确性减CREATE/DEFER代价，Cdefer>Ccreate≥0；GRPO奖励仅中心化。 预处理offline训练数据约8K grouped GRPO样本及约2K专家标注SFT样本；reward scale1.0，CREATE代价搜索{0.05,0.1,0.2}，DEFER0.1–0.5、步长0.1，按留出validation选择。

- acceptance rule: 当前能力/不确定性决定请求哪些专家示范→这些选中示范更新同一骨干→后续解题能力和DEFER分布改变。外部专家固定不排除此由学生选择训练信号的反馈。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html)

## From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory

游戏、奖励和三段记忆格式固定；离线训练记忆更新器，部署冻结player和更新器参数而持续修改跨局记忆。

### task input output

- description: MEMOPILOT

- inputs: 上一局轨迹、已有记忆及冻结player

- outputs: 下一局belief/对策记忆、游戏动作与训练后的记忆更新器

- updated object: 跨game保留的Identification/Maintenance/Guidance文本记忆；部署player参数冻结。离线阶段训练记忆生成器，测试时生成器参数也不更新。

### scale units and data

- reported evaluation protocol: RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

- typed quantities: name: RPS rounds/game

- typed quantities: value: 6

- typed quantities: unit: round

- typed quantities: name: Reported training-opponent condition A

- typed quantities: value: 32

- typed quantities: unit: opponent

- typed quantities: name: Reported training-opponent condition B

- typed quantities: value: 45

- typed quantities: unit: opponent

- typed quantities: name: Held-out-opponent condition A

- typed quantities: value: 32

- typed quantities: unit: opponent

- typed quantities: name: Held-out-opponent condition B

- typed quantities: value: 9

- typed quantities: unit: opponent

- typed quantities: name: Evaluation mean@64

- typed quantities: value: 64

- typed quantities: unit: evaluation run

- typed quantities: name: Memory capacity

- typed quantities: value: 512

- typed quantities: unit: token

- typed quantities: name: Training rollout

- typed quantities: value: 3

- typed quantities: unit: game

- typed quantities: name: StreamBench

- typed quantities: value: 32

- typed quantities: unit: held-out episode

- typed quantities: name: Tasks/StreamBench episode

- typed quantities: value: 5

- typed quantities: unit: task

- task source and annotation: RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

### data source and annotation

- RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

### partition generalization and leakage

- summary: @5是五局平均回报，不是第五局成功率；Table3 LHE2.07与主表2.03分开。固定/切换对手与部署分布、容量预算和单步代理限制需保留； 固定游戏/奖励与三段格式；后继单局代理不等全长期因果信用。跨game记忆继续承接结果反馈。

- reported evaluator access: game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

- reported limitations: @5是五局平均回报，不是第五局成功率；Table3 LHE2.07与主表2.03分开。固定/切换对手与部署分布、容量预算和单步代理限制需保留； 固定游戏/奖励与三段格式；后继单局代理不等全长期因果信用。跨game记忆继续承接结果反馈。

- controls and ablation: LHE@5：三段记忆无RL−0.23、自由记忆+RL1.04、三段记忆+RL2.03。表3原记忆LHE2.07，改写后1.65；RPS3.28→3.12，保持不同表条件。

- reported split and evaluation conditions: RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

### metrics baselines and budget

- reported metric protocol: RPS@k为k局平均胜负差，LHE@k为duplicate换位同牌的平均筹码；StreamBench为跨turn平均pass@4。 RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。

- baseline comparisons and results: 14B player RPS@5=3.28/LHE主表2.03；235B player3.27/1.31。StreamBench73.5/56.3对无记忆69.5/50.0。三段无RL LHE−.23、自由记忆+RL1.04、三段+RL2.03。

- reported budget: RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。 RPS/LHE分别训练独立memory model，以Qwen2.5-14B-Instruct作为冻结训练player；LHE同GRPO组共享牌局种子。StreamBench也用Qwen2.5-14B执行器。

- total cost scope: RPS每game6round；LHE duplicate换位同牌。既有协议32/45训练对手、32/9留出，mean@64、512token记忆、默认3game训练/G16。StreamBench32episodes×5tasks，CoSQL与DS1000按pass@4跨turn平均。 RPS/LHE分别训练独立memory model，以Qwen2.5-14B-Instruct作为冻结训练player；LHE同GRPO组共享牌局种子。StreamBench也用Qwen2.5-14B执行器。

- independent runs: mean@64为评估运行，不是64次独立训练

- acceptance rule: game结果→假设/置信与对策记忆更新→冻结player在新game按新记忆行动→新结果再纠正记忆。另有用这些后继结果训练更新器的外层。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.mlr.press/v306/cai26b.html)

## PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs

LLM权重、critic模板和种群规则固定；预训练LLM将推导转成程序，外层根据保留种群重建图。

### task input output

- description: PathWise

- inputs: COP实例集、父启发式与自然语言推导

- outputs: 候选程序、critic反思、entailment graph和新启发式种群

- updated object: 跨外层r保留可执行heuristic population；内层图记录推导、父项性能/描述与best node，critic反思指导下一step。

### scale units and data

- reported evaluation protocol: TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

- typed quantities: name: Constructive Table1

- typed quantities: value: 7

- typed quantities: unit: test set

- typed quantities: name: Table1 instances/set

- typed quantities: value: 250

- typed quantities: unit: instance

- typed quantities: name: Main LLM results

- typed quantities: value: 3

- typed quantities: unit: run

- typed quantities: name: Table2 TSP/CVRP

- typed quantities: value: 250

- typed quantities: unit: instance/test set

- typed quantities: name: Table2 other problems

- typed quantities: value: 100

- typed quantities: unit: instance/test set

- typed quantities: name: GPT-5-nano(low) ablations

- typed quantities: value: 5

- typed quantities: unit: run

- task source and annotation: TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

### data source and annotation

- TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

### partition generalization and leakage

- summary: 训练/适应D被反复评价，独立测试与调参权限分开记录；构图/critic/候选执行增加成本。选择改善不证明自由改写自身算法或无界递归增益。 LLM权重、critic模板和外层管理规则固定；所谓world model是预训练LLM预测程序，不是学习环境动力学。新外层图以population重建，不能说全部图永远累积。

- reported evaluator access: heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

- reported limitations: 训练/适应D被反复评价，独立测试与调参权限分开记录；构图/critic/候选执行增加成本。选择改善不证明自由改写自身算法或无界递归增益。 LLM权重、critic模板和外层管理规则固定；所谓world model是预训练LLM预测程序，不是学习环境动力学。新外层图以population重建，不能说全部图永远累积。

- controls and ablation: GPT-5-nano(low)在TSP构造任务做5-run消融，分别去policy critic、world-model critic、prompt perturbation和state shuffling；同时去后两项的SDR由75.79%降至53.76%。训练/验证gap与主表3-run成绩分列。

- reported split and evaluation conditions: TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

### metrics baselines and budget

- reported metric protocol: 按测试集最佳solver计算gap；SDR为不同父集合选择数占全部policy选择数的比例。 TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

- baseline comparisons and results: GPT-4o-mini构造TSP50/100/200 gap为9.81/12.76/14.63%，对应MCTS-AHD11.80/13.80/15.82。TSP/KP目标方向与gap基准分开；各设置按其目标与gap参照解释。

- reported budget: TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

- total cost scope: TSP/KP/CVRP/MKP/OP/BPP，constructive/ACO/GLS三个框架。Table1 7个测试集各250实例，LLM方法3run均值；Table2 TSP/CVRP250实例，其余100。探索率按评价数由.5线性至.25。

- independent runs: 主表3 runs；组件消融5 runs

- acceptance rule: heuristic在多实例上的性能→改写后续推导策略/程序→新实例评价→保留程序至下一generation；交付对象是可复用求解heuristic，不是某个COP实例的最终解。

### dataset license and access

- unknown license is not open license: True

[Paper](https://proceedings.mlr.press/v306/gungordu26a.html)

## SE-GA: Memory-Augmented Self-Evolution for GUI Agents

episodic为任务内滑窗；semantic为跨任务规则库，experiential含历史τ、agent反思与intent/visual索引；MASE另更新策略参数。 先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

### task input output

- description: SE-GA

- inputs: GUI指令/截图与历史语义/经验记忆

- outputs: 动作、任务反馈、可复用记忆及训练后策略

- updated object: episodic为任务内滑窗；semantic为跨任务规则库，experiential含历史τ、agent反思与intent/visual索引；MASE另更新策略参数。

### scale units and data

- reported evaluation protocol: Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

- typed quantities: name: trajectory total

- typed quantities: value: 4000

- typed quantities: unit: trajectory total

- typed quantities: name: grounding trajectory

- typed quantities: value: 2000

- typed quantities: unit: grounding trajectory

- typed quantities: name: evolution trajectory

- typed quantities: value: 2000

- typed quantities: unit: evolution trajectory

- typed quantities: name: A800 GPU

- typed quantities: value: 4

- typed quantities: unit: A800 GPU

- typed quantities: name: SFT global batch

- typed quantities: value: 16

- typed quantities: unit: SFT global batch

- typed quantities: name: RL global batch

- typed quantities: value: 256

- typed quantities: unit: RL global batch

- typed quantities: name: rollouts per prompt

- typed quantities: value: 16

- typed quantities: unit: rollouts per prompt

- task source and annotation: Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

### data source and annotation

- Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

### partition generalization and leakage

- summary: 公开旧语料与新轨迹的泄漏控制、独立seed、全部更新轮数未知；引用UI-TARS结果不等本地同环境复现。73.8/75.8差异未消歧，不能混写成同一运行。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

- reported evaluator access: Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

- reported limitations: 公开旧语料与新轨迹的泄漏控制、独立seed、全部更新轮数未知；引用UI-TARS结果不等本地同环境复现。73.8/75.8差异未消歧，不能混写成同一运行。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。 编码器、检索与奖励规则固定；任务内episodic本身不作持续学习证据。4K数据含已有公开语料和新交互，不把摘要“无人标注”当整个流程无既有监督。

- controls and ablation: ScreenSpot平均89.0对Qwen7B76.1；AndroidWorld39.0对25.5/UI-TARS33.0。AndroidControl-High主表75.8，但Table4同名完整配置73.8，保留表别差异；去TTME61.4、去MASE59.7属于Table4。

### metrics baselines and budget

- reported metric protocol: 动作类型准确率、grounding准确率与任务成功率分别报告。

- baseline comparisons and results: ScreenSpot平均89.0对Qwen7B76.1；AndroidWorld39.0对25.5/UI-TARS33.0。AndroidControl-High主表75.8，但Table4同名完整配置73.8，保留表别差异；去TTME61.4、去MASE59.7属于Table4。

- reported budget: Qwen2.5-VL-7B；4K trajectories分2Kground/2Kevolve；AITW/AMEX/GUIOdyssey与Android新交互。4A800；SFTlr2e-6/batch16，RLlr2e-5/batch256/G16。ScreenSpot/AndroidControl/GUIOdyssey/AndroidWorld按grounding、动作、成功率分报。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 先前完成任务经验→反思/规则与可检索轨迹→新任务决策/新轨迹→更新经验；MASE把选取数据写入policy。跨任务库闭环有证据，但全部主结果重复刷新D的轮数未清楚建立。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/jin26m.html)

## Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery

持续扩张solver/generator可执行策略池、payoff矩阵与mixed meta-strategies；内层oracle population从前轮warm-start。 当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。 LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

### task input output

- description: ASRO

- inputs: CO实例与solver/generator程序池

- outputs: 可行解、reference gap、新程序及meta-strategy

- updated object: 持续扩张solver/generator可执行策略池、payoff矩阵与mixed meta-strategies；内层oracle population从前轮warm-start。

### scale units and data

- reported evaluation protocol: DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

- typed quantities: name: co-evolution iteration

- typed quantities: value: 8

- typed quantities: unit: co-evolution iteration

- typed quantities: name: instances per generator for bootstrap

- typed quantities: value: 20

- typed quantities: unit: instances per generator for bootstrap

- typed quantities: name: independent evaluation run

- typed quantities: value: 5

- typed quantities: unit: independent evaluation run

- typed quantities: name: city in held-out uniform TSP

- typed quantities: value: 100

- typed quantities: unit: city in held-out uniform TSP

- task source and annotation: DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

### data source and annotation

- DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

### partition generalization and leakage

- summary: OBP可用下界而CVRP用限时PyVRP高质量参考不一定最优，gap不可都称最优差。程序两侧搜索和反复矩阵评价有额外计算，完整预算需附录核；固定prompt/框架仍限定搜索空间。 LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

- reported evaluator access: DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

- reported limitations: OBP可用下界而CVRP用限时PyVRP高质量参考不一定最优，gap不可都称最优差。程序两侧搜索和反复矩阵评价有额外计算，完整预算需附录核；固定prompt/框架仍限定搜索空间。 LLM骨干、best-response搜索与solver宿主框架固定；更新可执行策略而非神经权重。ApproximateNashConv基于近似BR，不等完整程序空间的精确Nash证明。

- controls and ablation: Table4 TSP LIB-S/M/L/XL/Uniform gap：EoH .77/1.99/3.40/4.20/.27，ASRO .23/.67/1.73/2.82/.06；无历史池self-play .30/1.06/2.22/3.50/.22，说明持久池条件对照。

### metrics baselines and budget

- reported metric protocol: 相对任务reference的gap、近似BR估计的exploitability/ANC；不把实例bootstrap与独立run方差混合。

- baseline comparisons and results: Table4 TSP LIB-S/M/L/XL/Uniform gap：EoH .77/1.99/3.40/4.20/.27，ASRO .23/.67/1.73/2.82/.06；无历史池self-play .30/1.06/2.22/3.50/.22，说明持久池条件对照。

- reported budget: DeepSeek-V3.2/T1，T8迭代；OBP/TSP/CVRP；TSP留出uniform100-city及TSPLIB，CVRPLIB多family。代表run的ANC置信区间按每generator20实例bootstrap；难集性能5独立run均值/std，两种不混。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 当前solver弱点→generator新分布→新solverBR→历史策略混合评价→新generatorBR，训练分布及求解程序共同改变。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/ke26b.html)

## A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula

θ跨自生成/筛选/经验MLE轮次传递；每轮接受样本数随当前模型成功率改变。 更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。 外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

### task input output

- description: Task-centric self-improvement theory

- inputs: 分层难度问题与当前生成模型

- outputs: 自生成答案、接受样本、后继模型和理论回报下界

- updated object: θ跨自生成/筛选/经验MLE轮次传递；每轮接受样本数随当前模型成功率改变。

### scale units and data

- reported evaluation protocol: 有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

- typed quantities: name: GSM8K official training problem

- typed quantities: value: 7473

- typed quantities: unit: GSM8K official training problem

- typed quantities: name: GSM8K official test problem

- typed quantities: value: 1319

- typed quantities: unit: GSM8K official test problem

- typed quantities: name: self-improvement round

- typed quantities: value: 3

- typed quantities: unit: self-improvement round

- typed quantities: name: default questions per round

- typed quantities: value: 2400

- typed quantities: unit: default questions per round

- typed quantities: name: question-budget alternatives

- typed quantities: value: 600

- typed quantities: value: 1200

- typed quantities: value: 1800

- typed quantities: value: 2400

- typed quantities: unit: question-budget alternatives

- typed quantities: name: answer-budget alternatives

- typed quantities: value: 1

- typed quantities: value: 4

- typed quantities: value: 16

- typed quantities: unit: answer-budget alternatives

- task source and annotation: 有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

### data source and annotation

- 有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

### partition generalization and leakage

- summary: 有限可实现类与接受率假设对大模型并非已验证事实。Table2按β′及变异筛选module后展示课程结果，不能无条件外推所有模块与预算。 外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

- reported evaluator access: 有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

- reported limitations: 有限可实现类与接受率假设对大模型并非已验证事实。Table2按β′及变异筛选module后展示课程结果，不能无条件外推所有模块与预算。 外部score/verifier和任务排序固定；不是学习verifier。Theorem4.1要求有限Π、接受条件分布可实现、essinfα>0；后续递推另需Assumption4.3，单调的是条件下界序列，不保证所有实际LLM轮次上升。

- controls and ablation: Qwen3-8B GSM8K初27.52，3轮+3.15pp；n600为−4.06pp、n2400+3.15；m1/4/16为+3.15/+3.99/+5.34。Qwen3-32B DeepMindMath初97.89而变化−1.20，体现条件性。

### metrics baselines and budget

- reported metric protocol: 理论期望reward下界与经验Pass@1及其百分点变化，固定/分阶段课程比较。

- baseline comparisons and results: Qwen3-8B GSM8K初27.52，3轮+3.15pp；n600为−4.06pp、n2400+3.15；m1/4/16为+3.15/+3.99/+5.34。Qwen3-32B DeepMindMath初97.89而变化−1.20，体现条件性。

- reported budget: 有MonteCarlo、合成图任务与GSM8K/DeepMindMath，非纯无实验理论。GSM8K7473train/1319test，L3轮、默认每轮n2400；Table1比较n600/1200/1800/2400及m1/4/16，最终数字为3轮后Pass@1变化。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 更强当前模型→接受更多有效自训练数据→新MLE模型→后继接受分布，理论关注该闭环持续区间和饱和。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/liu26ab.html)

## Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning

统一Solver/Verifier参数跨SERC迭代保留；每题tool轨迹单独初始化。 当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

### task input output

- description: Agent0-VL

- inputs: 图像/问题/工具状态

- outputs: 推理答案、Verifier反馈、修复与新策略

- updated object: 统一Solver/Verifier参数跨SERC迭代保留；每题tool轨迹单独初始化。

### scale units and data

- reported evaluation protocol: SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

- typed quantities: name: SFT trajectory nominal

- typed quantities: value: 200000

- typed quantities: unit: SFT trajectory nominal

- typed quantities: name: RL sample nominal

- typed quantities: value: 40000

- typed quantities: unit: RL sample nominal

- typed quantities: name: SERC iteration in Table2

- typed quantities: value: 3

- typed quantities: unit: SERC iteration in Table2

- typed quantities: name: benchmarks named in setup

- typed quantities: value: 7

- typed quantities: unit: benchmarks named in setup

- typed quantities: name: benchmark columns in Table2

- typed quantities: value: 8

- typed quantities: unit: benchmark columns in Table2

- typed quantities: name: Best-of sample count in PRM evaluation

- typed quantities: value: 8

- typed quantities: unit: Best-of sample count in PRM evaluation

- task source and annotation: SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

### data source and annotation

- SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

### partition generalization and leakage

- summary: 七/八benchmark口径与headline均分不同需终审；Figure4高confidence错误修复例与Algorithm1低confidencegate的关系未消歧。公式角色标记与reward具体真值来源需继续核，不把流程图当实现复现。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

- reported evaluator access: SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

- reported limitations: 七/八benchmark口径与headline均分不同需终审；Figure4高confidence错误修复例与Algorithm1低confidencegate的关系未消歧。公式角色标记与reward具体真值来源需继续核，不把流程图当实现复现。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。 工具、奖励组合与GRPO固定；模型自产评估仍可能共同偏差，工具使用不保证所有reward是真值。SFT用GPT-5/Qwen2.5-VL-72B，因此“零外部reward”不能扩大成无外部监督的整个流程。

- controls and ablation: Table2 Avg从57.3→60.5→63.6→65.5，3迭代；不与摘要12.5%直接换算。Table3 MathAvg59.4，去repair57.5、去tool53.1、SFTonly51.8。Table4与Figure3PRM测试为Best-of-8，不当单次解码。

### metrics baselines and budget

- reported metric protocol: 各benchmark准确率和表内Avg；Verifier作PRM的Best-of-8另列。

- baseline comparisons and results: Table2 Avg从57.3→60.5→63.6→65.5，3迭代；不与摘要12.5%直接换算。Table3 MathAvg59.4，去repair57.5、去tool53.1、SFTonly51.8。Table4与Figure3PRM测试为Best-of-8，不当单次解码。

- reported budget: SFT200K工具轨迹＋RL40K。Qwen2.5-VL7B和Qwen3-VL8B；正文setup列7benchmark，Table2实际8列含MME-Real，分别说明。总GPUh/独立训练seed、数据重叠检查与完整调用账本未在选段建立。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 当前policy产生推理与自身评估/修复→自生reward训练共享参数→后继Solver与提供反馈的Verifier同时变化；Algorithm1明确重复outerpolicyupdate。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/liu26fa.html)

## Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation

同一πθ生成/评估/修订的能力跨训练batch保留；32K memorybuffer只压任务内conversation，不称跨任务经验库。 当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。 BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

### task input output

- description: CoNL

- inputs: 查询与共享policy的persona agent

- outputs: 答案、盲rank/critique、revision与共享policy更新

- updated object: 同一πθ生成/评估/修订的能力跨训练batch保留；32K memorybuffer只压任务内conversation，不称跨任务经验库。

### scale units and data

- reported evaluation protocol: DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

- typed quantities: name: sampled DeepMath training problem

- typed quantities: value: 3500

- typed quantities: unit: sampled DeepMath training problem

- typed quantities: name: sampled DeepMath difficulty interval

- typed quantities: value: 6

- typed quantities: value: 10

- typed quantities: unit: sampled DeepMath difficulty interval

- typed quantities: name: agent

- typed quantities: value: 4

- typed quantities: unit: agent

- typed quantities: name: conversation round

- typed quantities: value: 4

- typed quantities: unit: conversation round

- typed quantities: name: context token budget nominal

- typed quantities: value: 32000

- typed quantities: unit: context token budget nominal

- typed quantities: name: per-response token cap

- typed quantities: value: 16000

- typed quantities: unit: per-response token cap

- typed quantities: name: reported independent run

- typed quantities: value: 3

- typed quantities: unit: reported independent run

- typed quantities: name: quality/diagnostic/alignment reward weights

- typed quantities: value: 1

- typed quantities: value: 2

- typed quantities: value: 1

- typed quantities: unit: quality/diagnostic/alignment reward weights

- task source and annotation: DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

### data source and annotation

- DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

### partition generalization and leakage

- summary: peer-score上升不等独立因果真值；任务/调参泄漏和外部rubric评价访问需按TTT解释。Table3 Llama3.1-8B USACO为7.0，而正文举8.0±.9属于3B行，不能合并。 BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

- reported evaluator access: DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

- reported limitations: peer-score上升不等独立因果真值；任务/调参泄漏和外部rubric评价访问需按TTT解释。Table3 Llama3.1-8B USACO为7.0，而正文举8.0±.9属于3B行，不能合并。 BT/角色persona/reward权重固定；训练不用goldlabel，但有benchmarktest-time-training，不能当干净未见任务泛化。盲rank可减当轮模仿，不消除共享模型系统偏差或collusion。

- controls and ablation: Qwen3-8B CoNL/SRT-M AIME24为76.5/69.8，DeepMath87.1/78.8。Table4去diagnostic后DeepMath87.1→83.5、AIME25 73.5→68.2。非verifiable表HealthBench59.2±1.1对55.1±1.3、计划生成27.9±.9对22.7±1.2。

### metrics baselines and budget

- reported metric protocol: Pass@1、Pass@K、Rank-ρ(Spearman)，主观任务rubric得分与客观正确率分开。

- baseline comparisons and results: Qwen3-8B CoNL/SRT-M AIME24为76.5/69.8，DeepMath87.1/78.8。Table4去diagnostic后DeepMath87.1→83.5、AIME25 73.5→68.2。非verifiable表HealthBench59.2±1.1对55.1±1.3、计划生成27.9±.9对22.7±1.2。

- reported budget: DeepMath-103K采3500难度6–10题，与AIME24/25、GPQA、FrontierScience、USACO混合；4agent，lr3e-5，w1/w2/w3=1/2/1；32Kcontext、每response16000token。3独立runs(mean±std)表中口径；完整训练step/GPUh未知。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 当前同源agent互评产生的批评效果→更新生成/评估共享骨干→后续解与反馈评价同时改变。元评价的标签是peer improvement代理，不等客观批评正确性的证明。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/sui26a.html)

## SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience

跨phase的软件guidebook Up、任务集Ip、actor参数πp；WSM与curriculumgenerator保持固定。 新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

### task input output

- description: SEAgent

- inputs: 软件截图/任务/guidebook

- outputs: GUI行动、状态评价、新课程与更新actor

- updated object: 跨phase的软件guidebook Up、任务集Ip、actor参数πp；WSM与curriculumgenerator保持固定。

### scale units and data

- reported evaluation protocol: UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

- typed quantities: name: WSM labelled Chrome trajectory

- typed quantities: value: 860

- typed quantities: unit: WSM labelled Chrome trajectory

- typed quantities: name: mean initial instruction

- typed quantities: value: 150.2

- typed quantities: unit: mean initial instruction

- typed quantities: name: mean multi-turn conversation pair

- typed quantities: value: 1361.5

- typed quantities: unit: mean multi-turn conversation pair

- typed quantities: name: evolution phase

- typed quantities: value: 3

- typed quantities: unit: evolution phase

- typed quantities: name: training iteration per phase

- typed quantities: value: 1000

- typed quantities: unit: training iteration per phase

- typed quantities: name: A100 GPU

- typed quantities: value: 8

- typed quantities: unit: A100 GPU

- typed quantities: name: GB per A100

- typed quantities: value: 80

- typed quantities: unit: GB per A100

- typed quantities: name: training batch

- typed quantities: value: 16

- typed quantities: unit: training batch

- typed quantities: name: software

- typed quantities: value: 5

- typed quantities: unit: software

- typed quantities: name: reported evaluation run

- typed quantities: value: 5

- typed quantities: unit: reported evaluation run

- typed quantities: name: generalist successful SFT trajectory nominal

- typed quantities: value: 3500

- typed quantities: unit: generalist successful SFT trajectory nominal

- task source and annotation: UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

### data source and annotation

- UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

### partition generalization and leakage

- summary: WSM训练依赖GPT-4o或Gemini3Pro标注，不能声称全流程无外部监督。WSM精度与NPV权衡、失败标签误罚和参考action多样性要分开；全流程totalGPUh/所有seed及Eq2实现未核。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

- reported evaluator access: UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

- reported limitations: WSM训练依赖GPT-4o或Gemini3Pro标注，不能声称全流程无外部监督。WSM精度与NPV权衡、失败标签误罚和参考action多样性要分开；全流程totalGPUh/所有seed及Eq2实现未核。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。 新程序任务由固定外部model生成不影响闭环成立。Eq2为含固定πref(aF)分母的log-ratio，不能仅凭“negativeKL”叙述认定其对failureaction有明确排斥梯度；需实现/公式消歧。

- controls and ablation: OSWorld overall基座21.5，specialist36.4、直接generalRL32.6、generalSFT33.3、specialist-to-generalist40.0。无再finetune转ScienceBoard/AndroidWorld由3.4/33.0到11.3/35.5，与继续软件进化的Table3分开。

### metrics baselines and budget

- reported metric protocol: OSWorld/ScienceBoard/AndroidWorld成功率；WSM的precision与NPV分列。

- baseline comparisons and results: OSWorld overall基座21.5，specialist36.4、直接generalRL32.6、generalSFT33.3、specialist-to-generalist40.0。无再finetune转ScienceBoard/AndroidWorld由3.4/33.0到11.3/35.5，与继续软件进化的Table3分开。

- reported budget: UI-TARS-7B-DPO actor，WSM由860条Chrome轨迹蒸馏，Qwen2.5-72B出题；初始平均150.2instructions→1361.5multi-turnpairs，3phases各1Kiterations、8A100 80GB/batch16/lr2e-5。5软件测试，Table2均值5runs；3.5K成功轨迹作generalistSFT。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 新软件任务执行反馈→guidebook及更具挑战任务→policy更新→新能力改变下一phase探索/课程。specialist成功轨迹再SFT成generalist并多软件RL。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/sun26w.html)

## Propose, Solve, Verify: Self-Play Through Formal Verification

不断扩张的specifications Xt、当前verifiedsolution/difficulty数据池；每轮solver从θ0重新训练而非在θt上续训，proposer通过刷新ICLcontext而非训练权重更新。 更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。 Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

### task input output

- description: PSV-VERUS

- inputs: 形式specification和累计spec池

- outputs: Rust/Verus implementation+proof、verified数据与新spec

- updated object: 不断扩张的specifications Xt、当前verifiedsolution/difficulty数据池；每轮solver从θ0重新训练而非在θt上续训，proposer通过刷新ICLcontext而非训练权重更新。

### scale units and data

- reported evaluation protocol: Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

- typed quantities: name: Dafny2Verus problem

- typed quantities: value: 271

- typed quantities: unit: Dafny2Verus problem

- typed quantities: name: MBPP problem

- typed quantities: value: 78

- typed quantities: unit: MBPP problem

- typed quantities: name: HumanEval function

- typed quantities: value: 85

- typed quantities: unit: HumanEval function

- typed quantities: name: HumanEval original program

- typed quantities: value: 49

- typed quantities: unit: HumanEval original program

- typed quantities: name: evaluation samples

- typed quantities: value: 100

- typed quantities: unit: evaluation samples

- typed quantities: name: reported random seed

- typed quantities: value: 5

- typed quantities: unit: reported random seed

- typed quantities: name: solver attempts per specification

- typed quantities: value: 10

- typed quantities: unit: solver attempts per specification

- typed quantities: name: proposer context example

- typed quantities: value: 12

- typed quantities: unit: proposer context example

- typed quantities: name: new specification budget per round

- typed quantities: value: 10000

- typed quantities: unit: new specification budget per round

- typed quantities: name: L40S GPU

- typed quantities: value: 8

- typed quantities: unit: L40S GPU

- typed quantities: name: approximate single-machine hour

- typed quantities: value: 24

- typed quantities: unit: approximate single-machine hour

- task source and annotation: Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

### data source and annotation

- Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

### partition generalization and leakage

- summary: HumanEval函数不是85独立原程序；5seed统计不自动是5独立训练。47.7%uniqueproposedspec有效；difficulty目标分布大量重叠。正文形式验证“不可hack”不扩成已核全trustedbase/无vacuity。 Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

- reported evaluator access: Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

- reported limitations: HumanEval函数不是85独立原程序；5seed统计不自动是5独立训练。47.7%uniqueproposedspec有效；difficulty目标分布大量重叠。正文形式验证“不可hack”不扩成已核全trustedbase/无vacuity。 Verus与RFT固定；验证soundness限spec表达、可信计算基和语言子集，不保证需求本身正确/非空。不是proposer/solver都梯度共同更新；TTT与独立transfer分开。

- controls and ablation: transfer由Dafny2Verus训练，MBPP/HumanEval Pass@1=25.25/16.18，对RFT10.99/10.99；TTT为各数据题目直接作X0，分别Dafny65.63、MBPP36.78、HumanEval19.07。无verification平均43.31→27.90，无difficulty40.87，无diversity38.71。

### metrics baselines and budget

- reported metric protocol: Verus核验后的Pass@1/5/10，最终评价n100；TTT与留出transfer分列。

- baseline comparisons and results: transfer由Dafny2Verus训练，MBPP/HumanEval Pass@1=25.25/16.18，对RFT10.99/10.99；TTT为各数据题目直接作X0，分别Dafny65.63、MBPP36.78、HumanEval19.07。无verification平均43.31→27.90，无difficulty40.87，无diversity38.71。

- reported budget: Qwen2.5-Coder-3B，8L40s单机约24h设置；T.8，τM.2/τE.8，ktrn10、kprop12、B10000。Dafny2Verus271题、MBPP78题、HumanEval85function/49program；n100evaluation，Pass@1/5/10、5seed均值/std。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 更新solver改变题目难度标签→proposerICL得到新课程→扩张spec池及verified训练数据→从基座训练新solver。重置θ不抹掉跨轮持续的数据/课程状态。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/wilf26a.html)

## D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning

跨轮policy权重、重选anchor与合成训练buffer。 当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。 GRPO、难度奖励形状和筛选规则固定；生成者与求解者更新，使未来训练数据改变。

### task input output

- description: D2Evo

- inputs: 真实anchor题/CoT/学科与当前Solver

- outputs: 中难合成题、伪标答案及下轮Questioner/Solver

- updated object: 跨轮policy权重、重选anchor与合成训练buffer。

### scale units and data

- reported evaluation protocol: 3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

- typed quantities: name: GPT-5.2-filtered real anchor

- typed quantities: value: 3180

- typed quantities: unit: GPT-5.2-filtered real anchor

- typed quantities: name: rollouts for real difficulty

- typed quantities: value: 32

- typed quantities: unit: rollouts for real difficulty

- typed quantities: name: rollouts for generated difficulty

- typed quantities: value: 10

- typed quantities: unit: rollouts for generated difficulty

- typed quantities: name: real difficulty interval

- typed quantities: value: 0.4

- typed quantities: value: 0.8

- typed quantities: unit: real difficulty interval

- typed quantities: name: generated difficulty interval

- typed quantities: value: 0.4

- typed quantities: value: 0.6

- typed quantities: unit: generated difficulty interval

- typed quantities: name: self-evolution round

- typed quantities: value: 3

- typed quantities: unit: self-evolution round

- typed quantities: name: training batch

- typed quantities: value: 32

- typed quantities: unit: training batch

- typed quantities: name: gradient accumulation

- typed quantities: value: 4

- typed quantities: unit: gradient accumulation

- typed quantities: name: length limit token

- typed quantities: value: 4096

- typed quantities: unit: length limit token

- typed quantities: name: rollout group

- typed quantities: value: 8

- typed quantities: unit: rollout group

- typed quantities: name: epoch per role

- typed quantities: value: 1

- typed quantities: unit: epoch per role

- typed quantities: name: reported Qwen real-data totals nominal

- typed quantities: value: 1400

- typed quantities: value: 1700

- typed quantities: unit: reported Qwen real-data totals nominal

- task source and annotation: 3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

### data source and annotation

- 3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

### partition generalization and leakage

- summary: OpenRs-7K作为真实候选，FullData基线另用Math12K+OpenRs共19K；SPICE20K文档含10K数学/10K一般。数学与一般测试集分开，独立语义去重未知。

- reported evaluator access: 3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

- reported limitations: 真实data条数不是总生成/评分/GPU成本；GPT-5.2提供初始解与伪标签核对，非零外部监督。多数投票不保证真值；硬件、总GPUh、独立训练seed和语义去重在未知。

- controls and ablation: 4B MathAvg完整51.35，去Questioner47.94、去共享权重49.99、去合成数据48.71、随机anchor49.22；8B完整55.32，依次51.40/53.14/53.55/53.11。

### metrics baselines and budget

- reported metric protocol: 七数学benchmark平均准确率、SuperGPQA/MMLU-Pro/BBEH均分；真实anchor数量与总采样成本分开。

- baseline comparisons and results: 4B七数学均分43.87→51.35，8B47.24→55.32；三轮报告真实数据合计1.4K/1.7K。一般推理4B32.16、8B36.13仍低于SPICE33.53/38.53。

- reported budget: 3模型：Qwen3-4B/8B Base与Llama3.1-8B-Instruct。OpenRs-7K经GPT-5.2正确CoT预筛为3180 anchors；真实难度N32/[.4,.8]，生成Nv10/[.4,.6]，a2，Solver α.9。两角色lr1e-6、batch32、累积4、长度4096、1epoch、G8，温度.7/1.0。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 当前Solver投票成功率决定生成奖励/筛选→更新出题与解题policy→下一轮题目分布改变。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/zhang26cm.html)

## Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control

逐轮扩展的用户交互数据D_k及其训练出的生成模型；默认RSIR后继从新随机初始化重训，RSIR-FT为继续微调。 θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。 探索混合、rank门槛与训练器固定；模型改变后续数据内容，有限轮次会饱和。

### task input output

- description: RSIR

- inputs: 用户历史prefix和既有target tail

- outputs: 通过rank保真的item序列、扩展日志与后继推荐器

- updated object: 逐轮扩展的用户交互数据D_k及其训练出的生成模型；默认RSIR后继从新随机初始化重训，RSIR-FT为继续微调。

### scale units and data

- reported evaluation protocol: 4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

- typed quantities: name: 5-core dataset

- typed quantities: value: 4

- typed quantities: unit: 5-core dataset

- typed quantities: name: users in Toys/Beauty/Sports/Yelp

- typed quantities: value: 19412

- typed quantities: value: 22363

- typed quantities: value: 35598

- typed quantities: value: 30431

- typed quantities: unit: users in Toys/Beauty/Sports/Yelp

- typed quantities: name: items in Toys/Beauty/Sports/Yelp

- typed quantities: value: 11876

- typed quantities: value: 12066

- typed quantities: value: 18281

- typed quantities: value: 20014

- typed quantities: unit: items in Toys/Beauty/Sports/Yelp

- typed quantities: name: interactions in Toys/Beauty/Sports/Yelp

- typed quantities: value: 106254

- typed quantities: value: 127598

- typed quantities: value: 187694

- typed quantities: value: 216733

- typed quantities: unit: interactions in Toys/Beauty/Sports/Yelp

- typed quantities: name: backbone

- typed quantities: value: 3

- typed quantities: unit: backbone

- typed quantities: name: maximum training epoch

- typed quantities: value: 1000

- typed quantities: unit: maximum training epoch

- typed quantities: name: early-stop patience epoch

- typed quantities: value: 20

- typed quantities: unit: early-stop patience epoch

- typed quantities: name: NDCG/Recall cutoff

- typed quantities: value: 10

- typed quantities: value: 20

- typed quantities: unit: NDCG/Recall cutoff

- task source and annotation: 4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

### data source and annotation

- 4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

### partition generalization and leakage

- summary: 5-core用户/物品数据；末item测试、倒数第二验证。保真Stgt取原log已有留出片段，其与末两item隔离需进一步核，既不声称泄漏已发生也不声称已排除。

- reported evaluator access: 4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

- reported limitations: rank保真只是当前模型偏好的代理。生成检查的Stgt是已有log内留出片段，需进一步核对其与验证/测试末两item的隔离；不推断泄漏已发生或已排除。p<.05的完整检验/seed数、精确GPU型号/GPUh未知。

- controls and ablation: SASRec Sports保真/无保真三轮Recall@10为.0512/.0517/.0528对.0472/.0384/.0210；NDCG@10保真.0293/.0294/.0298对.0273/.0209/.0119。

### metrics baselines and budget

- reported metric protocol: NDCG与Recall@10/20；表1Improv相对最强baseline，不等相对原始backbone的增幅。

- baseline comparisons and results: SASRec Sports去保真三轮Recall@10 .0472/.0384/.0210，对保真.0512/.0517/.0528；表1相对best baseline的Improv与相对base增幅口径不同。

- reported budget: 4个5-core数据：Toys/Beauty/Sports/Yelp，3骨干SASRec/CL4SRec/HSTU；末item测试、倒数第二验证，NDCG/Recall@10/20。最多1000epochs，patience20，单GPU。用户数19412/22363/35598/30431；item数11876/12066/18281/20014；interaction数106254/127598/187694/216733。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: θ_k生成/保真筛选→D_k+1扩展→θ_k+1→下一轮生成；不是固定外部teacher一次蒸馏。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/zhang26gf.html)

## Large Language Model Agents Are Not Always Faithful Self-Evolvers

评价ExpeL离线经验，以及Dynamic Cheatsheet/ReasoningBank/G-Memory实际跨任务累积记忆；对检索经验作移除、保留格式与语义破坏干预，测后继行动对其依赖。backbone冻结，研究贡献为持久反馈系统的忠实性评价。

### task input output

- description: Faithful Self-Evolvers

- inputs: 真实自演化agent检索的raw/condensed经验与受控替换

- outputs: 后续任务成功/行为敏感度与语义忠实性比较

- updated object: 被测ExpeL离线经验，以及Dynamic Cheatsheet/ReasoningBank/G-Memory在线累积并复用的外部记忆；backbone冻结。

### scale units and data

- reported evaluation protocol: 4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

- typed quantities: name: framework

- typed quantities: value: 4

- typed quantities: unit: framework

- typed quantities: name: benchmark

- typed quantities: value: 9

- typed quantities: unit: benchmark

- typed quantities: name: domain

- typed quantities: value: 4

- typed quantities: unit: domain

- typed quantities: name: backbones claimed in abstract

- typed quantities: value: 13

- typed quantities: unit: backbones claimed in abstract

- typed quantities: name: backbones claimed in Section3.1

- typed quantities: value: 10

- typed quantities: unit: backbones claimed in Section3.1

- typed quantities: name: raw intervention type

- typed quantities: value: 3

- typed quantities: unit: raw intervention type

- typed quantities: name: condensed intervention type

- typed quantities: value: 4

- typed quantities: unit: condensed intervention type

- task source and annotation: 4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

### data source and annotation

- 4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

### partition generalization and leakage

- summary: ExpeL离线，Dynamic Cheatsheet/ReasoningBank/G-Memory在线持久记忆；题内干预作用于实际检索产物。9benchmark任务单位不同，样本/运行数未建立；不把13/10冲突选一个覆盖。

- reported evaluator access: 4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

- reported limitations: 模型总数13/10冲突需终审；样本数、独立seed/CI与完整预算在未知。

- controls and ablation: 区分w/o整个section与保留格式的Empty；raw再做Shuffle/Irrelevant，condensed再做Corrupt/Irrelevant/Filler。ExpeL ALFWorld原75，w/o raw0、raw Empty2.2；去cond72.4而cond Corrupt76.9，展示不同干预条件，非全部框架统一效应。

### metrics baselines and budget

- reported metric protocol: 任务成功率(%)及相对各框架原始条件的干预差异；section移除与仅语义扰动为不同条件。

- baseline comparisons and results: raw干预通常大幅降性能，condensed语义扰动常弱或不一致；ReasoningBank仅condensed时，移除与保留无关/损坏文本效果不同，不能把经验存在收益等同语义忠实。

- reported budget: 4框架、9benchmark/4领域：HotpotQA/FEVER/GPQA-Diamond/MMLU-Pro Eng；AIME2024/Game24；ALFWorld；WebArena/WebShop。正文摘要写13 backbones，§3.1仍写10，两个位置的总数不一致。API与本地vLLM/A800分别运行。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 评价对象包括实际在线记忆闭环；本研究干预检索到的经验，测后续行为依赖，非另造训练算法。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/zhao26aw.html)

## Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

部署跨session保留bankB与原始轨迹T；训练保留consolidator参数θ。 新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。 agent/retriever/writer/schema/token budget固定；学得更新程序，部署持续改变记忆内容，因此不是一次性离线静态库。

### task input output

- description: Auto-Dreamer

- inputs: 记忆working region、来源轨迹与后继任务效用

- outputs: 替换记忆集合和后续检索/成功结果

- updated object: 部署跨session保留bankB与原始轨迹T；训练保留consolidator参数θ。

### scale units and data

- reported evaluation protocol: 空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

- typed quantities: name: ALFWorld online-stream task

- typed quantities: value: 274

- typed quantities: unit: ALFWorld online-stream task

- typed quantities: name: ScienceWorld online-stream task

- typed quantities: value: 660

- typed quantities: unit: ScienceWorld online-stream task

- typed quantities: name: WebArena online-stream task

- typed quantities: value: 117

- typed quantities: unit: WebArena online-stream task

- typed quantities: name: initial retrieved memory

- typed quantities: value: 3

- typed quantities: unit: initial retrieved memory

- typed quantities: name: retrieved memory token budget

- typed quantities: value: 1500

- typed quantities: unit: retrieved memory token budget

- typed quantities: name: steps per top-one refresh

- typed quantities: value: 8

- typed quantities: unit: steps per top-one refresh

- typed quantities: name: consolidator training step

- typed quantities: value: 200

- typed quantities: unit: consolidator training step

- typed quantities: name: training batch

- typed quantities: value: 16

- typed quantities: unit: training batch

- typed quantities: name: rollout group

- typed quantities: value: 8

- typed quantities: unit: rollout group

- typed quantities: name: H100 GPU

- typed quantities: value: 8

- typed quantities: unit: H100 GPU

- typed quantities: name: final active-bank tokens,ALF/Sci/Web

- typed quantities: value: 10954

- typed quantities: value: 6947

- typed quantities: value: 927

- typed quantities: unit: final active-bank tokens,ALF/Sci/Web

- task source and annotation: 空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

### data source and annotation

- 空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

### partition generalization and leakage

- summary: ScienceWorld训练更新器，迁移ALFWorld/WebArena；训练utility集合V与当前区域任务不相交。在线空库顺序流与已有B0整合两协议分开，顺序/seed不确定性未知。

- reported evaluator access: 空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

- reported limitations: 随机集合mask不是逐条独立因果信用；训练local bank=S与部署全库组成不同。末库大小不是trace保存/总调用成本。点估计缺seed/顺序变异，预训练前整合对照及失败任务族排除需保留。

- controls and ablation: 同B0单次整合ALF72.7/Sci44.3另协议；训练前整合器重写对照与训练后整合器分开。随机集合mask效用差不能当逐条精确信用，末库tokens不含trace保存。

### metrics baselines and budget

- reported metric protocol: 任务SR(%)、末次活动库token数；后者不含原始trace存储或全部调用成本。

- baseline comparisons and results: 在线SR60.2/41.1/52.3，末活动库10954/6947/927tokens；相同B0单次整合另报72.7/44.3，不与在线条件混算。

- reported budget: 空库流ALFWorld274/ScienceWorld660/WebArena117；top3/1500tokens，8步刷新top1。Qwen3-14B consolidator训练200steps×batch16/G8、8H100；ScienceWorld训练迁移ALF/Web。部署consumer为Qwen3.5-9B或Gemini3-flash-preview。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: 新任务轨迹→writer新增/近期检索条目构成working region→替换/整合bank→后续任务检索产生新轨迹。

### dataset license and access

[Paper](https://neurips.cc/virtual/2026/poster/152534)

## Evolving Agent Teams

跨team版本的共享K：learnings、evolution history、代码/每角色artifacts，以及更新后T。 execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。 supervisor模型/工具固定；T持续变化。证据主要是同一优化目标内多team轮，跨独立目标迁移同一已学改进器未知；这一范围条件必须随候选保留。

### task input output

- description: EAT

- inputs: kernel目标、当前团队T和共享K

- outputs: 团队设计更新、代码/角色artifacts及执行反馈

- updated object: 跨team版本的共享K：learnings、evolution history、代码/每角色artifacts，以及更新后T。

### scale units and data

- reported evaluation protocol: 4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

- typed quantities: name: kernel task

- typed quantities: value: 4

- typed quantities: unit: kernel task

- typed quantities: name: FA4/GDN/MLA/G+AR workload count

- typed quantities: value: 24

- typed quantities: value: 100

- typed quantities: value: 47

- typed quantities: value: 5

- typed quantities: unit: FA4/GDN/MLA/G+AR workload count

- typed quantities: name: main runs with best reported

- typed quantities: value: 2

- typed quantities: unit: main runs with best reported

- typed quantities: name: fixed-team/Codex ablation run

- typed quantities: value: 1

- typed quantities: unit: fixed-team/Codex ablation run

- typed quantities: name: extended-budget Section4.7 run

- typed quantities: value: 1

- typed quantities: unit: extended-budget Section4.7 run

- task source and annotation: 4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

### data source and annotation

- 4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

### partition generalization and leakage

- summary: 各kernel目标内演化团队，workload24/100/47/5；不同GPU/模型/预算分开。已学改进器跨独立目标迁移未建立，但改进对象包含角色/协调/知识管理程序。

- reported evaluator access: 4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

- reported limitations: 不冒称跨独立query学到通用policy、参数自改或无界递归。有限2run/best选择限制统计；不同任务、GPU、model与扩展费用分开。

- controls and ablation: 主设置2run取best；fixed-team/Codex消融单run。MLA等预算约.74–.75×，延长预算1.21×；GDN best仍43/100 workloads慢于baseline。

### metrics baselines and budget

- reported metric protocol: workload间几何平均latency speedup、按实际API token单价加权费用；2run取best与单run消融分开。

- baseline comparisons and results: budget控制MLA约.74–.75×，延长预算1.21×；GDN许多小shape受baseline planning开销影响，best run仍43/100低于baseline。不能把扩展结果写等预算普遍超越。

- reported budget: 4 kernel任务FA4/GDN/MLA/G+AR，workloads24/100/47/5；H100/B200。几何平均latency speedup、实际API token加权费用。主设置各2runs报告best，fixed-team/Codex消融单run，扩展4.7单run。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: execution→评价/失败模式→改变搜索过程T→下一团队执行；改进对象包含改进器，不只是最终静态kernel。

### dataset license and access

[Paper](https://neurips.cc/virtual/2026/poster/153181)

## GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators

agent/env参数及持续增长Dtrain traces与Denv生成pair pools。 simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。 α奖励、任务有效性检查和优化器固定；simulator是可训练课程policy，并非一次性外部专家静态增强。

### task input output

- description: GenEnv

- inputs: agent当前能力与simulator生成task/checker/reference

- outputs: agent轨迹、难度reward、新agent/env和扩展pool

- updated object: agent/env参数及持续增长Dtrain traces与Denv生成pair pools。

### scale units and data

- reported evaluation protocol: Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

- typed quantities: name: training epoch

- typed quantities: value: 10

- typed quantities: unit: training epoch

- typed quantities: name: training batch

- typed quantities: value: 64

- typed quantities: unit: training batch

- typed quantities: name: combined prompt-response token limit

- typed quantities: value: 9000

- typed quantities: unit: combined prompt-response token limit

- typed quantities: name: target simulator success rate alpha

- typed quantities: value: 0.5

- typed quantities: unit: target simulator success rate alpha

- typed quantities: name: maximum absolute success-rate distance for environment update

- typed quantities: value: 0.1

- typed quantities: unit: maximum absolute success-rate distance for environment update

- typed quantities: name: benchmark

- typed quantities: value: 5

- typed quantities: unit: benchmark

- typed quantities: name: TravelPlanner averaged metric

- typed quantities: value: 4

- typed quantities: unit: TravelPlanner averaged metric

- task source and annotation: Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

### data source and annotation

- Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

### partition generalization and leakage

- summary: ALFWorld官方validation被拆step，BFCL长context按turn独立处理，TravelPlanner四metric均值；模拟器checker/reference与真实环境评价分别解释。

- reported evaluator access: Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

- reported limitations: 模拟任务check/reference可靠性与真实环境泛化需分开；理论ranking consistency有固定policy/独立Bernoulli样本条件，非完整训练收敛保证。硬件/GPUh、完整task数、独立seed在读段未知。arXiv marker23Dec2025与页首24Dec2025分开保留。

- controls and ablation: 5benchmark均值33.0→53.6；ALF14.2→54.5为40.3pp，API61.6→79.1为17.5pp。另BFCL数据效率45.8对Gemini3.3×数据43.8，不是3.3×总计算节省。

### metrics baselines and budget

- reported metric protocol: 五benchmark均值与各任务指标分开；TravelPlanner四metric均值，ALF/API百分点变化不当相对百分数。

- baseline comparisons and results: 5benchmark mean33.0→53.6；ALF14.2→54.5为40.3pp，API61.6→79.1为17.5pp。BFCL数据效率另协议45.8对Gemini3.3×数据43.8，不能当统一成本比。

- reported budget: Qwen2.5-7B agent/env；10epochs、batch64、max prompt+response9000；env同epoch频率RWR，λ1。α.5、|p−α|>.1不更新env。ALFWorld官方validation按step分解；BFCL long-context每turn独立；TravelPlanner4metric均值。

- independent runs: 独立训练seed数未知；文中run/seed按各实验条件解释。

- acceptance rule: simulator生成task/checker/reference→agent执行→任务reward/难度reward→共同训练和扩pool→下一轮生成。

### dataset license and access

[Paper](https://neurips.cc/virtual/2026/poster/152039)

## Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory

工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

### task input output

- description: H-EPM

- inputs: 任务目标、用户交互及工具状态

- outputs: 工具动作、答案及更新图/策略

- updated object: 工具执行与用户交互组成内循环；完成任务的成功反馈改变跨轮图及 GRPO 策略。摘要器、工具接口、GRPO 外层和图更新规则固定；固定驱动不抹去图与策略的真实更新。

### scale units and data

- reported evaluation protocol: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

- typed quantities: name: ToolSandbox approximately

- typed quantities: value: 1000

- typed quantities: unit: task

- typed quantities: name: ToolSandbox training approximately

- typed quantities: value: 800

- typed quantities: unit: task

- typed quantities: name: ToolSandbox test approximately

- typed quantities: value: 200

- typed quantities: unit: task

- typed quantities: name: Retail RL training

- typed quantities: value: 500

- typed quantities: unit: task

- task source and annotation: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

### data source and annotation

- τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

### partition generalization and leakage

- summary: 在线 ACEBench 与离线建图测试的学习条件不同；不能把测试期在线收益写成全冻结零样本迁移。表2标题称五个基准但实际显示三个列；保留实际列。ToolNet 为作者重实现。公开代码入口可确认存在于首面，源码完整性与运行环境未知。

- reported evaluator access: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

- reported limitations: 在线 ACEBench 与离线建图测试的学习条件不同；不能把测试期在线收益写成全冻结零样本迁移。表2标题称五个基准但实际显示三个列；保留实际列。ToolNet 为作者重实现。公开代码入口可确认存在于首面，源码完整性与运行环境未知。

- controls and ablation: Qwen3-4B 的 τ²-Bench 推理准确率0.158→0.232；RL 的标准GRPO0.178，H-EPM pskip=1.0 为0.223。τ-Bench GRPO0.510，pskip=0.9 为0.558；ToolSandbox GRPO0.503，pskip=0.8 为0.522。表4 top-k=1/2/3 对比支持 k=2；去掉状态或权重均下降。

- reported split and evaluation conditions: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

### metrics baselines and budget

- reported metric protocol: Qwen3-4B 的 τ²-Bench 推理准确率0.158→0.232；RL 的标准GRPO0.178，H-EPM pskip=1.0 为0.223。τ-Bench GRPO0.510，pskip=0.9 为0.558；ToolSandbox GRPO0.503，pskip=0.8 为0.522。表4 top-k=1/2/3 对比支持 k=2；去掉状态或权重均下降。

- baseline comparisons and results: Qwen3-4B 的 τ²-Bench 推理准确率0.158→0.232；RL 的标准GRPO0.178，H-EPM pskip=1.0 为0.223。τ-Bench GRPO0.510，pskip=0.9 为0.558；ToolSandbox GRPO0.503，pskip=0.8 为0.522。表4 top-k=1/2/3 对比支持 k=2；去掉状态或权重均下降。

- reported budget: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

- total cost scope: τ-Bench Telecom、τ²-Bench Retail、ToolSandbox、ACEBench；前两者训练/测试分开，ToolSandbox 约1000任务拆约800/200，ACEBench 无训练集时用测试交互在线更新。RL 使用500条 τ-bench Retail 训练任务，Qwen3-4B-Instruct-2507，除 rollout 外与 GRPO 相同。各基准成功判据不同，汇报统一任务准确率。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/li26bn.html)

## Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents

跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

### task input output

- description: Skill-Pro

- inputs: 任务观察与候选技能

- outputs: 动作和更新技能池

- updated object: 跨批次保存技能版本、累计优势与调用计数；分数为累计 gain/调用数，删除非正分、重复技能并按分数约束容量。新经验→候选→门控→池更新→后续执行形成闭环，固定选择器与改写驱动仍保留。

### scale units and data

- reported evaluation protocol: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

- typed quantities: name: Per setting

- typed quantities: value: 50

- typed quantities: unit: episode

- task source and annotation: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

### data source and annotation

- ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

### partition generalization and leakage

- summary: PPO-style gate 是旧样本上的替代评价，正分并不自动保证真实新分布单调改善；语义更新与检索的固定设计边界须保留。正文 FIFO 叙述-0.0018 与表3 -0.0064 不一致，两值按出处保留。Extreme return0.333 低于 G-Memory0.356，不能称每列最优。

- reported evaluator access: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

- reported limitations: PPO-style gate 是旧样本上的替代评价，正分并不自动保证真实新分布单调改善；语义更新与检索的固定设计边界须保留。正文 FIFO 叙述-0.0018 与表3 -0.0064 不一致，两值按出处保留。Extreme return0.333 低于 G-Memory0.356，不能称每列最优。

- controls and ablation: 表1 技能池816 tokens、平均102 tokens/技能、每步额外273±5 tokens、检索比例0.591±0.016；表2 ALFWorld Train0.900±0.105/OOD0.909±0.287。Mastermind return0.606，去 NP-PPO 为0.482、去 gate0.453、FIFO0.439。表3 FIFO online score=-0.0064。

- reported split and evaluation conditions: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

### metrics baselines and budget

- reported metric protocol: 表1 技能池816 tokens、平均102 tokens/技能、每步额外273±5 tokens、检索比例0.591±0.016；表2 ALFWorld Train0.900±0.105/OOD0.909±0.287。Mastermind return0.606，去 NP-PPO 为0.482、去 gate0.453、FIFO0.439。表3 FIFO online score=-0.0064。

- baseline comparisons and results: 表1 技能池816 tokens、平均102 tokens/技能、每步额外273±5 tokens、检索比例0.591±0.016；表2 ALFWorld Train0.900±0.105/OOD0.909±0.287。Mastermind return0.606，去 NP-PPO 为0.482、去 gate0.453、FIFO0.439。表3 FIFO online score=-0.0064。

- reported budget: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

- total cost scope: ALFWorld 与 TextArena Mastermind-v0/Hard/Extreme；同一冻结骨干比较。TextArena 用 Gemma-2-9B 学技能，迁移到 Gemma-3-4B、Qwen3-32B、Llama-3.3-70B；ALFWorld 用 Qwen3-32B。每设置50 episodes；复用率、episodic return、存储/提示token、检索比例分别计量。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/mi26d.html)

## Anchored Self-Play for Code Repair

共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

### task input output

- description: Anchored Self-Play

- inputs: 题目、错误程序及测试反馈

- outputs: 修复完整程序与更新generator/fixer

- updated object: 共享策略参数跨优化轮保留并共同改变未来题目与解法；参考池、单元测试、相似度模型、GRPO 驱动固定。该闭环为策略与课程共演化，参考数据并非无限自生。

### scale units and data

- reported evaluation protocol: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

- typed quantities: name: Training

- typed quantities: value: 900

- typed quantities: unit: task

- typed quantities: name: Validation

- typed quantities: value: 81

- typed quantities: unit: task

- typed quantities: name: Test

- typed quantities: value: 127

- typed quantities: unit: task

- typed quantities: name: Reference pool

- typed quantities: value: 900

- typed quantities: unit: bug

- typed quantities: name: Generator

- typed quantities: value: 4

- typed quantities: unit: bug/task

- typed quantities: name: Fixer

- typed quantities: value: 4

- typed quantities: unit: repair/bug

- task source and annotation: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

### data source and annotation

- BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

### partition generalization and leakage

- summary: 摘要称平均+7.2pp/+25%，正文§6为+7.0pp/+24%，按出处分别保留；不能合并数值。参考错误需要人工/LM数据，测试反馈可见。参考池与任务拆分防泄漏的设置保留，独立复现状态未知。PDF署名 Zeyneb Kaya 与正式缓存 Zeyneb N. Kaya 分字段保存。

- reported evaluator access: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

- reported limitations: 摘要称平均+7.2pp/+25%，正文§6为+7.0pp/+24%，按出处分别保留；不能合并数值。参考错误需要人工/LM数据，测试反馈可见。参考池与任务拆分防泄漏的设置保留，独立复现状态未知。PDF署名 Zeyneb Kaya 与正式缓存 Zeyneb N. Kaya 分字段保存。

- controls and ablation: §6 报 ASP 较 self-play 整体+7.0pp/+24%相对，较fixer-only+8.2pp/+29%；Qwen-7B错误+12.6pp/+145%，GPT-OSS-20B错误+8.7pp/+69%；human-edited+5.5pp/+17.5%，human+1.3pp/+2.0%。

- reported split and evaluation conditions: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

### metrics baselines and budget

- reported metric protocol: §6 报 ASP 较 self-play 整体+7.0pp/+24%相对，较fixer-only+8.2pp/+29%；Qwen-7B错误+12.6pp/+145%，GPT-OSS-20B错误+8.7pp/+69%；human-edited+5.5pp/+17.5%，human+1.3pp/+2.0%。

- baseline comparisons and results: §6 报 ASP 较 self-play 整体+7.0pp/+24%相对，较fixer-only+8.2pp/+29%；Qwen-7B错误+12.6pp/+145%，GPT-OSS-20B错误+8.7pp/+69%；human-edited+5.5pp/+17.5%，human+1.3pp/+2.0%。

- reported budget: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

- total cost scope: BigCodeBench900训练任务、81验证任务、127测试任务，任务分离；测试四种错误来源共享同一任务与测试，仅错误程序不同。参考池900错误，四来源均分；两名人工标注者分别为CS研究生/本科生，人工错误1–4处局部编辑。测试单次贪心temperature0.0修复，输入题目/错误代码/测试反馈，输出完整程序。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/choi26f.html)

## OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards

求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

### task input output

- description: OCNR

- inputs: 当前训练支持与候选数学问题

- outputs: 后续训练题、答案及更新策略/原型

- updated object: 求解器/出题器参数和 EMA 原型跨轮持久；clean unseen仅校准检测器、不更新solver；划分不使用检测器以避免循环定义。固定外层R-Zero/Absolute Zero奖励及训练规则，反馈改变生成课程与求解策略。

### scale units and data

- reported evaluation protocol: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

- typed quantities: name: Math evaluation

- typed quantities: value: 7

- typed quantities: unit: benchmark

- task source and annotation: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

### data source and annotation

- 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

### partition generalization and leakage

- summary: 嵌入距离的新颖性为已用训练支持的代理，不能等同语义真新问题或正确标签。早期收益较低及伪标签噪声边界保留；完整附录超参数和运行环境未知。

- reported evaluator access: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

- reported limitations: 嵌入距离的新颖性为已用训练支持的代理，不能等同语义真新问题或正确标签。早期收益较低及伪标签噪声边界保留；完整附录超参数和运行环境未知。

- controls and ablation: R-Zero表1平均第3轮峰值49.07后第5轮45.27；OCNR第1/2轮44.43/46.32 低于基线46.50/48.10，之后49.63→50.90→52.22。第5轮AIME25为14.48、AIME24为15.42。

- reported split and evaluation conditions: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

### metrics baselines and budget

- reported metric protocol: R-Zero表1平均第3轮峰值49.07后第5轮45.27；OCNR第1/2轮44.43/46.32 低于基线46.50/48.10，之后49.63→50.90→52.22。第5轮AIME25为14.48、AIME24为15.42。

- baseline comparisons and results: R-Zero表1平均第3轮峰值49.07后第5轮45.27；OCNR第1/2轮44.43/46.32 低于基线46.50/48.10，之后49.63→50.90→52.22。第5轮AIME25为14.48、AIME24为15.42。

- reported budget: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

- total cost scope: 主设置 Qwen3-4B，七数学基准 AMC/Minerva/MATH/GSM8K/Olympiad/AIME25/AIME24；R-Zero伪答案与Absolute Zero可验证答案协议分开。每轮筛选后1:1等分，为避免把检测器holdout当最终测试，需分别记录。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/lee26ay.html)

## Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents

跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

### task input output

- description: TSGD

- inputs: 数学问题与条件—策略规则

- outputs: 答案与更新的经验规则库

- updated object: 跨样本持久经验库受成功/失败反馈修改；固定求解器、检索器、改写/验证驱动与标注训练验证集保持不变。正文六代理而图2写五代理，validator在正文独列，不能简单计为五。

### scale units and data

- reported evaluation protocol: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

- typed quantities: name: Library construction

- typed quantities: value: 2097

- typed quantities: unit: sample

- typed quantities: name: Original training split

- typed quantities: value: 60

- typed quantities: unit: percent

- typed quantities: name: Maximum

- typed quantities: value: 16

- typed quantities: unit: retrieved rule

- typed quantities: name: Cost example

- typed quantities: value: 20

- typed quantities: unit: sample

- task source and annotation: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

### data source and annotation

- 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

### partition generalization and leakage

- summary: 验证容忍ε允许轻微局部回退，5–10题子集不能保证全分布无损。理论单调要求每个接受更新期望增益≥γ>0，非门控实测保证；B log|V*|界需有限有效字符串空间，未规定长度时界不能直接数值化；O(K logK)仅理想原子技能假设。

- reported evaluator access: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

- reported limitations: 验证容忍ε允许轻微局部回退，5–10题子集不能保证全分布无损。理论单调要求每个接受更新期望增益≥γ>0，非门控实测保证；B log|V*|界需有限有效字符串空间，未规定长度时界不能直接数值化；O(K logK)仅理想原子技能假设。

- controls and ablation: Grok-4.1 MATH Level5总准确率49.30→68.0，即+18.70pp；AIME24 41.46→55.0、AIME25 31.77→45.0。表2全系统容量27条、Pass@1=58.33/Pass@8=97.22，初始化容量533、Pass@1=55.67；仅verification容量204、Pass@8=98.08，后者在Pass@8更高。McNemar n=1018,p<10^-4。

- reported split and evaluation conditions: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

### metrics baselines and budget

- reported metric protocol: Grok-4.1 MATH Level5总准确率49.30→68.0，即+18.70pp；AIME24 41.46→55.0、AIME25 31.77→45.0。表2全系统容量27条、Pass@1=58.33/Pass@8=97.22，初始化容量533、Pass@1=55.67；仅verification容量204、Pass@8=98.08，后者在Pass@8更高。McNemar n=1018,p<10^-4。

- baseline comparisons and results: Grok-4.1 MATH Level5总准确率49.30→68.0，即+18.70pp；AIME24 41.46→55.0、AIME25 31.77→45.0。表2全系统容量27条、Pass@1=58.33/Pass@8=97.22，初始化容量533、Pass@1=55.67；仅verification容量204、Pass@8=98.08，后者在Pass@8更高。McNemar n=1018,p<10^-4。

- reported budget: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

- total cost scope: 2097条MATH训练样本（原split60%）建库，MATH Level5为ID，AIME2024/2025为OOD；主表Mean@32，消融Precalculus为Pass@1/2/4/8，单位不同。检索k≤16；20样本成本约120–124优化调用、不含seed，含seed/regularization约162调用。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/li26bo.html)

## Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks

持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

### task input output

- description: NSI

- inputs: 环境观察、目标与符号谓词

- outputs: 动作、恢复轨迹及更新技能图

- updated object: 持久状态为技能图和可行性说明，跨后续遭遇保留；题内状态追踪不是唯一变化。LLM、谓词词汇/语法、planner、图合并算子和解释器固定，反馈改进被执行技能而非模型参数。

### scale units and data

- reported evaluation protocol: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

- typed quantities: name: ALFWorld test

- typed quantities: value: 134

- typed quantities: unit: instance

- typed quantities: name: ALFWorld

- typed quantities: value: 2

- typed quantities: unit: demonstration/type

- typed quantities: name: WebShop induction

- typed quantities: value: 1

- typed quantities: unit: trajectory

- typed quantities: name: TextCraft training

- typed quantities: value: 3

- typed quantities: unit: trajectory

- typed quantities: name: TextCraft test

- typed quantities: value: 200

- typed quantities: unit: task

- typed quantities: name: Skill methods

- typed quantities: value: 3

- typed quantities: unit: run

- task source and annotation: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

### data source and annotation

- GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

### partition generalization and leakage

- summary: 历史轨迹一致不等于未见状态形式验证；暂定分支固化次数未知。手工谓词接口瓶颈及感知误差保留。实际首面 Ivor W. Tsang/James T. Kwok，与缓存省略中间名版本分字段。

- reported evaluator access: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

- reported limitations: 历史轨迹一致不等于未见状态形式验证；暂定分支固化次数未知。手工谓词接口瓶颈及感知误差保留。实际首面 Ivor W. Tsang/James T. Kwok，与缓存省略中间名版本分字段。

- controls and ablation: 全NSI ALFWorld98.0±1.2%，WebShop score76.5±1.2%/success44.5±1.5%，TextCraft95.2±0.8%；无online honing为93.5±1.9、58.8±1.8/30.5±1.5、78.5±2.5。每技能约7.4原子步，是高层规划压缩而非全任务步数变少的保证。

- reported split and evaluation conditions: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

### metrics baselines and budget

- reported metric protocol: 全NSI ALFWorld98.0±1.2%，WebShop score76.5±1.2%/success44.5±1.5%，TextCraft95.2±0.8%；无online honing为93.5±1.9、58.8±1.8/30.5±1.5、78.5±2.5。每技能约7.4原子步，是高层规划压缩而非全任务步数变少的保证。

- baseline comparisons and results: 全NSI ALFWorld98.0±1.2%，WebShop score76.5±1.2%/success44.5±1.5%，TextCraft95.2±0.8%；无online honing为93.5±1.9、58.8±1.8/30.5±1.5、78.5±2.5。每技能约7.4原子步，是高层规划压缩而非全任务步数变少的保证。

- reported budget: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

- independent runs: 技能方法3次运行mean±std。

- total cost scope: GPT-4o、temperature0、技能方法3次运行mean±std。ALFWorld134测试实例、六类型各2示范；WebShop仅1条成功购买轨迹作离线诱导；TextCraft3条depth1轨迹训练、200条depth2–4递归任务测试。指标分别成功率与WebShop reward score。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/shao26i.html)

## Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates

跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

### task input output

- description: JitRL

- inputs: 环境状态、候选动作和历史经验

- outputs: 动作及回写的状态—动作—回报经验

- updated object: 跨episode库改变下一轮行为；状态抽象器、奖励evaluator与策略改进公式固定。重复同任务、跨任务经验迁移及冻结离线bank测试是不同协议。

### scale units and data

- reported evaluation protocol: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。 WebArena每题5次，Avg46.98/第5次Final51.35；Jericho三游戏50episode、原始分数；同骨干离线WebArenaLite165题；同Qwen32B Jericho控制；候选3/k10；同任务再尝试、跨任务库及离线heldout三协议分开

- typed quantities: name: WebArena

- typed quantities: value: 5

- typed quantities: unit: attempt/task

- typed quantities: name: Jericho

- typed quantities: value: 50

- typed quantities: unit: episode

- typed quantities: name: WebArenaLite

- typed quantities: value: 165

- typed quantities: unit: task

- typed quantities: name: Default

- typed quantities: value: 3

- typed quantities: unit: candidate

- typed quantities: name: Retrieval

- typed quantities: value: 10

- typed quantities: unit: neighbor

- task source and annotation: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

### data source and annotation

- WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

### partition generalization and leakage

- summary: 一致性要求覆盖、零均噪声、k增长且k/N→0及慢策略漂移；固定k10和LLM奖励不自动满足。GPU训练估算与API成本分开。 精确解只针对固定候选/估计优势的KL目标；一致性要求零均噪声、k增长且k/N趋零、各动作覆盖和慢策略漂移，固定k10与LLM奖励不自动满足。主Gemini对WebRL70B跨骨干；同Llama离线无测试适应40.88低于WebRL46.06，已有控制须保留。成本GPU训练估计与API量分列。

- reported evaluator access: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

- reported limitations: 一致性要求覆盖、零均噪声、k增长且k/N→0及慢策略漂移；固定k10和LLM奖励不自动满足。GPU训练估算与API成本分开。 精确解只针对固定候选/估计优势的KL目标；一致性要求零均噪声、k增长且k/N趋零、各动作覆盖和慢策略漂移，固定k10与LLM奖励不自动满足。主Gemini对WebRL70B跨骨干；同Llama离线无测试适应40.88低于WebRL46.06，已有控制须保留。成本GPU训练估计与API量分列。

- controls and ablation: WebArena Avg46.98/Final51.35；同Llama离线无测试适应40.88 < WebRL46.06。理论精确最优解仅固定候选集/已估优势的KL目标。

- reported split and evaluation conditions: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。 WebArena每题5次，Avg46.98/第5次Final51.35；Jericho三游戏50episode、原始分数；同骨干离线WebArenaLite165题；同Qwen32B Jericho控制；候选3/k10；同任务再尝试、跨任务库及离线heldout三协议分开

### metrics baselines and budget

- reported metric protocol: WebArena Avg46.98/Final51.35；同Llama离线无测试适应40.88 < WebRL46.06。理论精确最优解仅固定候选集/已估优势的KL目标。

- baseline comparisons and results: WebArena Avg46.98/Final51.35；同Llama离线无测试适应40.88 < WebRL46.06。理论精确最优解仅固定候选集/已估优势的KL目标。

- reported budget: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

- total cost scope: WebArena每任务连续L=5次，Avg平均全部尝试、Final仅第5次；Jericho Library/Zork1/Zork3。其他协议包括50episodes、WebArenaLite165题控制、候选3/k10。主训练自由模型Gemini-2.5-flash，WebRL为Llama3.1-70B，必须保留同骨干控制。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/li26cv.html)

## GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation

跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

### task input output

- description: GenEvolve

- inputs: 图像需求、源prompt与可用工具

- outputs: 参考图/指令程序、生成结果及经验/策略

- updated object: 跨训练批次的经验buffer和student参数改变后续轨迹与新经验，teacher为同参数不同上下文视图；外层GRPO、judge、工具及图像generator固定。该闭环不依赖部署期持续写库。

### scale units and data

- reported evaluation protocol: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

- typed quantities: name: Filtered approximately

- typed quantities: value: 20000

- typed quantities: unit: trajectory

- typed quantities: name: GT approximately

- typed quantities: value: 3200

- typed quantities: unit: generated case

- typed quantities: name: Training

- typed quantities: value: 6

- typed quantities: unit: trajectory/prompt

- task source and annotation: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

### data source and annotation

- Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

### partition generalization and leakage

- summary: 生成GT过滤与source-prompt近邻可能引入judge/模板相似偏差；top10%采样非全token精确KL。所读稿为2605.21605v2，正式NeurIPS录用与稿件修订日期分开。

- reported evaluator access: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

- reported limitations: 生成GT过滤与source-prompt近邻可能引入judge/模板相似偏差；top10%采样非全token精确KL。所读稿为2605.21605v2，正式NeurIPS录用与稿件修订日期分开。

- controls and ablation: Qwen-Image-Edit-2511上的KScore0.3493→0.3663，visual0.1050→0.1338；NanoBananaPro迁移0.5481→0.5739。文本维度SFT0.4934→全方法0.4907存在回退；不能全指标提升。

- reported split and evaluation conditions: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

### metrics baselines and budget

- reported metric protocol: Qwen-Image-Edit-2511上的KScore0.3493→0.3663，visual0.1050→0.1338；NanoBananaPro迁移0.5481→0.5739。文本维度SFT0.4934→全方法0.4907存在回退；不能全指标提升。

- baseline comparisons and results: Qwen-Image-Edit-2511上的KScore0.3493→0.3663，visual0.1050→0.1338；NanoBananaPro迁移0.5481→0.5739。文本维度SFT0.4934→全方法0.4907存在回退；不能全指标提升。 WISE为0.82；无经验GRPO为0.3548。

- reported budget: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

- total cost scope: Qwen3-VL-8B，约20K筛选轨迹/约3200生成GT案例，每prompt6轨迹；SFT、evolution与heldout划分分开。truncated-importance k3和top10%分歧token为实际优化条件。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/155907)

## ExpWeaver: LLM Agents Learn from Experience via Latent RAG

持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

### task input output

- description: ExpWeaver

- inputs: 当前问题、解码状态与经验库

- outputs: 答案、经验向量与更新策略

- updated object: 持久经验库、FIFO淘汰及策略参数跨训练批次共演化；奖励/摘要器接口、外层GRPO固定。算法全G入库与实现随机1条存在差异；测试库是否冻结、历史key是否重编码未知。

### scale units and data

- reported evaluation protocol: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。 13任务为10通用QA/数学/代码、1化学、2推荐。表25七通用数据750/300/450划分，GPQA99/39/60、HumanEval+65/26/39、MBPP+132/52/80；推荐各329/131/197。表2平均78.25对HRPO74.04，但HumanEval+72.00低74.36。化学69.58对Search-R1 63.78；零迁移58.67对50.44，相差8.23百分点、相对16.32%；few-shot62.44对54.20，相差8.24点、相对15.20%。推荐NDCG/MRR与QA命中分开。QA图2 token412对Search-R1 1210，未等同全链墙钟。 作者重划13任务：Generic七集各450测试+GPQA60/HumanEval+39/MBPP+80；Chem450；Movie/Music各197，20历史预测第21项，NDCG10/MRR。3B LoRA32/G4/4A6000；零样本Chem58.67 vs50.44=8.23pp/16.32%相对，fewshot含目标参数微调62.44 vs54.20；非跨模型技能转移 Movie/Music推荐用20条历史交互预测第21项；6.8%相对增益以SearchR1为比较基线，HRPO另列。

- typed quantities: name: Evaluation

- typed quantities: value: 13

- typed quantities: unit: task

- typed quantities: name: Prompt

- typed quantities: value: 1024

- typed quantities: unit: token

- typed quantities: name: Completion

- typed quantities: value: 1024

- typed quantities: unit: token

- typed quantities: name: A6000

- typed quantities: value: 4

- typed quantities: unit: GPU

- task source and annotation: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

### data source and annotation

- Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

### partition generalization and leakage

- summary: 式12缩放不保证整体范数精确保持；库容量/Mmin实际值、重复样本隔离、seed、测试冻结未知，不能从算法图推断。Sci正文Chem-TDC与表26PharmaBench命名差异保留；150K化合物标签不是QA样本量。 算法1写每组全部G条入库，实施段写随机1条；容量/Mmin、历史key重编码、测试是否冻结写入、种子和重复题隔离未完整明确，需据配置核对。正文1500每数据集的概述以表25—27的小任务数为准；表26称PharmaBench而主文Chem-TDC，数据来源需分别确认，约15万化合物属性标注不作实验QA数。打印式12门控混合一般不精确保范数，例如一维h=e=1、输入门.5、a=.99时范数1.06053368；实际先匹配向量尺度，保留经验检索/门控机制而不沿用精确不变量表述。TopK离散选择与全部历史表示可微另需证据。token节省未覆盖逐步检索、摘要、编码和训练费用；few-shot有域内微调，原始任务预训练泄漏及长期更新另验。 训练仍要文本总结/参考答案，FIFO不是按可信度退役；参数演化下旧向量重编码及测试库冻结/标签路径未充分交代。算法每组写全G，实验实现说明却随机写1条，代码未取得无法核对。图2只计查询token未报显存/总延迟；Generic78.25按样本量加权、非十集宏均值73.91；6.8%相对SearchR1而非更高的HRPO。

- reported evaluator access: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

- reported limitations: 式12缩放不保证整体范数精确保持；库容量/Mmin实际值、重复样本隔离、seed、测试冻结未知，不能从算法图推断。Sci正文Chem-TDC与表26PharmaBench命名差异保留；150K化合物标签不是QA样本量。 算法1写每组全部G条入库，实施段写随机1条；容量/Mmin、历史key重编码、测试是否冻结写入、种子和重复题隔离未完整明确，需据配置核对。正文1500每数据集的概述以表25—27的小任务数为准；表26称PharmaBench而主文Chem-TDC，数据来源需分别确认，约15万化合物属性标注不作实验QA数。打印式12门控混合一般不精确保范数，例如一维h=e=1、输入门.5、a=.99时范数1.06053368；实际先匹配向量尺度，保留经验检索/门控机制而不沿用精确不变量表述。TopK离散选择与全部历史表示可微另需证据。token节省未覆盖逐步检索、摘要、编码和训练费用；few-shot有域内微调，原始任务预训练泄漏及长期更新另验。 训练仍要文本总结/参考答案，FIFO不是按可信度退役；参数演化下旧向量重编码及测试库冻结/标签路径未充分交代。算法每组写全G，实验实现说明却随机写1条，代码未取得无法核对。图2只计查询token未报显存/总延迟；Generic78.25按样本量加权、非十集宏均值73.91；6.8%相对SearchR1而非更高的HRPO。

- controls and ablation: 既有核表 weightedavg78.25 vsHRPO74.04，但HumanEval+72<74.36；零迁移58.67 vs50.44=8.23pp，fewshot62.44 vs54.20=8.24pp；token412 vsSearchR1 1210不等于wall-clock。

- reported split and evaluation conditions: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。 13任务为10通用QA/数学/代码、1化学、2推荐。表25七通用数据750/300/450划分，GPQA99/39/60、HumanEval+65/26/39、MBPP+132/52/80；推荐各329/131/197。表2平均78.25对HRPO74.04，但HumanEval+72.00低74.36。化学69.58对Search-R1 63.78；零迁移58.67对50.44，相差8.23百分点、相对16.32%；few-shot62.44对54.20，相差8.24点、相对15.20%。推荐NDCG/MRR与QA命中分开。QA图2 token412对Search-R1 1210，未等同全链墙钟。 作者重划13任务：Generic七集各450测试+GPQA60/HumanEval+39/MBPP+80；Chem450；Movie/Music各197，20历史预测第21项，NDCG10/MRR。3B LoRA32/G4/4A6000；零样本Chem58.67 vs50.44=8.23pp/16.32%相对，fewshot含目标参数微调62.44 vs54.20；非跨模型技能转移 Movie/Music推荐用20条历史交互预测第21项；6.8%相对增益以SearchR1为比较基线，HRPO另列。

### metrics baselines and budget

- reported metric protocol: 既有核表 weightedavg78.25 vsHRPO74.04，但HumanEval+72<74.36；零迁移58.67 vs50.44=8.23pp，fewshot62.44 vs54.20=8.24pp；token412 vsSearchR1 1210不等于wall-clock。

- baseline comparisons and results: 既有核表 weightedavg78.25 vsHRPO74.04，但HumanEval+72<74.36；零迁移58.67 vs50.44=8.23pp，fewshot62.44 vs54.20=8.24pp；token412 vsSearchR1 1210不等于wall-clock。

- reported budget: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

- total cost scope: Qwen2.5-3B/LoRA r32 α64，G4/K3/KL0.005，prompt/completion各1024，4A6000；13任务为10Generic+1Sci+2Rec，三类分别训练模型。具体任务划分另列。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/feng26i.html)

## Structurally Aligned Subtask-Level Memory for Software Engineering Agents

跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

### task input output

- description: Subtask Memory

- inputs: 代码库问题、局部意图及子任务类别

- outputs: 补丁/工具动作及新提炼经验

- updated object: 跨子任务/跨问题保留经验状态，工具和提示、embedding、extractor角色固定；真实online append承担学习反馈，非仅结构化prompt。

### scale units and data

- reported evaluation protocol: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。 SWE-bench Verified500题，空库在线流、3打乱顺序、temp0；四基座平均提升4.7pp；Claude3.7完整56.1/结构提示53.2/无类别53.8/原轨迹53.4；FEA-Bench Lite183/200可跑、3次平均28→34；仓库不交296构库/204固定库测试110→118；抽样200静态/187检索质量 静态质量审查抽样200条记忆，类别对齐、可迁移性与可执行性均超过95%；动态审查187条检索记忆，63.6%直接相关、19.8%部分相关、16.6%无关，4.8%被判可能误导。记忆条目与基准issue、完整评估流分别计量。

- typed quantities: name: SWE-bench Verified

- typed quantities: value: 500

- typed quantities: unit: issue

- typed quantities: name: Shuffled independent runs

- typed quantities: value: 3

- typed quantities: unit: complete stream

- typed quantities: name: FEA-Bench Lite out of200

- typed quantities: value: 183

- typed quantities: unit: runnable case

- typed quantities: name: Repository-disjoint construction

- typed quantities: value: 296

- typed quantities: unit: case

- typed quantities: name: Fixed-bank test

- typed quantities: value: 204

- typed quantities: unit: case

- typed quantities: name: Static memory-quality sample

- typed quantities: value: 200

- typed quantities: unit: memory entry

- typed quantities: name: Dynamic retrieval-quality sample

- typed quantities: value: 187

- typed quantities: unit: retrieved memory entry

- task source and annotation: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

### data source and annotation

- SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

### partition generalization and leakage

- summary: 实际各骨干平均绝对提升(5.6+6.8+3.9+2.3)/4=4.65pp，文中约4.7pp；步骤预算不等token/API成本。自判抽取与append-only不提供污染退役保证。另有repository-heldout固定库迁移与feature任务评估。 Best@3是三条完整流的最佳Pass1，不是逐题三试通过率。类别是动态功能模式而非固定四步通用本体；已有三/五类与非规范流程检查。步数含提炼不等总token/费用相等；LLM自判与append-only不能替代长期可信度/退休验证。代表性运行的后段收益和按基线步数分层不证明普适长期因果趋势。

- reported evaluator access: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

- reported limitations: 实际各骨干平均绝对提升(5.6+6.8+3.9+2.3)/4=4.65pp，文中约4.7pp；步骤预算不等token/API成本。自判抽取与append-only不提供污染退役保证。另有repository-heldout固定库迁移与feature任务评估。 Best@3是三条完整流的最佳Pass1，不是逐题三试通过率。类别是动态功能模式而非固定四步通用本体；已有三/五类与非规范流程检查。步数含提炼不等总token/费用相等；LLM自判与append-only不能替代长期可信度/退休验证。代表性运行的后段收益和按基线步数分层不证明普适长期因果趋势。

- controls and ablation: GeminiFlash36.3±0.76→41.9±1.17；GeminiPro53.5±1.21→60.3±1.29；Claude3.7 52.2±0.72→56.1±1.33；Claude4 63.5±0.81→65.8±0.92。Claude3.7结构only53.2/无category53.8/raw53.4低于full56.1。

- reported split and evaluation conditions: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。 SWE-bench Verified500题，空库在线流、3打乱顺序、temp0；四基座平均提升4.7pp；Claude3.7完整56.1/结构提示53.2/无类别53.8/原轨迹53.4；FEA-Bench Lite183/200可跑、3次平均28→34；仓库不交296构库/204固定库测试110→118；抽样200静态/187检索质量 静态质量审查抽样200条记忆，类别对齐、可迁移性与可执行性均超过95%；动态审查187条检索记忆，63.6%直接相关、19.8%部分相关、16.6%无关，4.8%被判可能误导。记忆条目与基准issue、完整评估流分别计量。

### metrics baselines and budget

- reported metric protocol: GeminiFlash36.3±0.76→41.9±1.17；GeminiPro53.5±1.21→60.3±1.29；Claude3.7 52.2±0.72→56.1±1.33；Claude4 63.5±0.81→65.8±0.92。Claude3.7结构only53.2/无category53.8/raw53.4低于full56.1。

- baseline comparisons and results: GeminiFlash36.3±0.76→41.9±1.17；GeminiPro53.5±1.21→60.3±1.29；Claude3.7 52.2±0.72→56.1±1.33；Claude4 63.5±0.81→65.8±0.92。Claude3.7结构only53.2/无category53.8/raw53.4低于full56.1。

- reported budget: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

- independent runs: 三个完整流独立运行，seed改变任务顺序。

- total cost scope: SWE-bench Verified500 issues，从空库streaming；三独立run以不同seed打乱顺序，temperature0。相同MiniSWE scaffold，步数上限包含记忆抽取；Pass@1 mean±sample std，Best@3为三个整流run的最大Pass@1，非每题三次。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://proceedings.mlr.press/v306/shen26ad.html)

## Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

### task input output

- description: Memory-R2

- inputs: 对话chunk、前驱事实库及监督QA

- outputs: 记忆INSERT/UPDATE/DELETE操作、答案及更新θ

- updated object: 学习中共享updater参数随QA反馈跨优化轮变化；固定answerer提供奖励。部署中的事实内容演化不单独证明技能改进，直接相关机制是训练的updater改进； §3.1–3.3的更新对象为θ，而非只改M；学到的写入函数用于留出的七个conversation及OOD新任务。每条global trajectory内M沿session累积，不同global rollout的M会分歧；local仅从抽中anchor在当前session前的缓存M重启。独立conversation/训练episode之间是否共享事实bank未明，不推断跨episode事实复用。

### scale units and data

- reported evaluation protocol: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。 LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

- typed quantities: name: Training

- typed quantities: value: 2

- typed quantities: unit: conversation

- typed quantities: name: Validation

- typed quantities: value: 1

- typed quantities: unit: conversation

- typed quantities: name: Test

- typed quantities: value: 7

- typed quantities: unit: conversation

- typed quantities: name: Training annotation

- typed quantities: value: 328

- typed quantities: unit: QA pair

- typed quantities: name: Training

- typed quantities: value: 16

- typed quantities: unit: global trajectory/prompt

- typed quantities: name: Local

- typed quantities: value: 4

- typed quantities: unit: resampled turn

- typed quantities: name: Prompt maximum

- typed quantities: value: 28672

- typed quantities: unit: token

- typed quantities: name: Response maximum

- typed quantities: value: 4096

- typed quantities: unit: token

- task source and annotation: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

### data source and annotation

- LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

### partition generalization and leakage

- summary: 局部rerollout对比候选操作轨迹，不是逐条现存记忆删除因果效应。固定训练数据和预定课程不等无约束自我修改学习程序；部分†基线来源Memory-R1，使用不同拆分。实际读2605.21768v1，形式录用另记。 式16为按step importance ratio的dual-clipped surrogate，负advantage附加c>1截断；式17对global/local有效调用均分，再减token entropy、加token KL。local终止bank用Qt在t的压缩预算，global终端MT用Qt在T的预算，不同于全局全QA平均后同奖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

- reported evaluator access: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

- reported limitations: 局部rerollout对比候选操作轨迹，不是逐条现存记忆删除因果效应。固定训练数据和预定课程不等无约束自我修改学习程序；部分†基线来源Memory-R1，使用不同拆分。实际读2605.21768v1，形式录用另记。 式16为按step importance ratio的dual-clipped surrogate，负advantage附加c>1截断；式17对global/local有效调用均分，再减token entropy、加token KL。local终止bank用Qt在t的压缩预算，global终端MT用Qt在T的预算，不同于全局全QA平均后同奖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。 局部分支比较会话操作轨迹，非单条已有记忆的删除效应，局部奖励在当前会话、全局奖励在最终库。训练访问328个金标准QA与证据归属，2会话不等于2条监督。主表若干基线引自Memory-R1的不同切分；固定120B答题器训练与7B主比较分开。M-Fail仅来源ID覆盖。

- controls and ablation: 三次报告运行平均主表全7B F1/B1/J=50.60/44.01/80.99，120Banswerer变体49.67/43.77/87.10；Memory-R1=43.14/36.44/61.51。指标 F1/BLEU1/LLMjudge 分开；M-Fail只统计所需source location ID缺失。

- reported split and evaluation conditions: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。 LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed LoCoMo会话2/1/7，训练2会话328QA；LongMemEval-oracle/-s、MSC-Self-Instruct、MemBench；主Qwen2.5-7B F1/B1/J=50.60/44.01/80.99；固定GPT-OSS答题器消融49.67/43.77/87.10、M-Fail6.72%；三次报告运行非明示独立训练seed

### metrics baselines and budget

- reported metric protocol: 三次报告运行平均主表全7B F1/B1/J=50.60/44.01/80.99，120Banswerer变体49.67/43.77/87.10；Memory-R1=43.14/36.44/61.51。指标 F1/BLEU1/LLMjudge 分开；M-Fail只统计所需source location ID缺失。

- baseline comparisons and results: 三次报告运行平均主表全7B F1/B1/J=50.60/44.01/80.99，120Banswerer变体49.67/43.77/87.10；Memory-R1=43.14/36.44/61.51。指标 F1/BLEU1/LLMjudge 分开；M-Fail只统计所需source location ID缺失。

- reported budget: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

- independent runs: 三次报告运行；独立训练seed未知。

- total cost scope: LoCoMo按conversation 2:1:7 train/val/test，2训练会话有既有核对328条goldQA及evidence标注；Qwen2.5-7B extractor/manager，训练answerer GPT-OSS120B固定。主表另训练7Banswerer作同骨干；消融/分析维持120B。OOD包括LongMemEval、MSC-Self-Instruct、MemBench。 附录A.2：每prompt16个global trajectories、local fraction0.5和Nlocal4 resampled turns；每batch PPO2 epochs/minibatch16/microbatch1每GPU，lr2×10^-6、clip0.2、entropy0.001、KL10^-3不入reward。每turn prompt28672/response4096 tokens、每session最多4 memory turns，TP1、vLLM memory0.5、batched tokens上限2(28672+4096)；课程8session10epochs、16/32各5epochs。GPU数量/总GPU时长未报告于该段，保留未知。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/152449)

## MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs

受保护的原则、失败记忆、成功记忆只追加不删除；mastery、prompt、strategy 等可变槽与两个 bandit 持续更新。单轮性能下降超过 δ 时回滚可变槽，仍保留新追加的受保护记忆。检索使用 task-type 过滤及 embedding top-K。

### task input output

- description: MAGE

- inputs: 问题、任务类型、环境上下文及经验图

- outputs: 答案/环境动作及更新知识图/路由统计

- updated object: 受保护的原则、失败记忆、成功记忆只追加不删除；mastery、prompt、strategy 等可变槽与两个 bandit 持续更新。单轮性能下降超过 δ 时回滚可变槽，仍保留新追加的受保护记忆。检索使用 task-type 过滤及 embedding top-K。

### scale units and data

- reported evaluation protocol: 问题/任务类型/上下文及图检索经验→答案或顺序环境动作。九基准：GSM8K、RealMath、HotpotQA、WebQA、STBench（27任务类型）、FinQA、MedQA-USMLE、Crafter、WebShop。FinQA/MedQA 仅标准推理测评。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。 Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。

- typed quantities: name: Evaluation

- typed quantities: value: 9

- typed quantities: unit: benchmark

- typed quantities: name: Main reasoning heldout

- typed quantities: value: 200

- typed quantities: unit: question/benchmark

- typed quantities: name: Reported reasoning tables

- typed quantities: value: 5

- typed quantities: unit: seed

- typed quantities: name: Reasoning

- typed quantities: value: 20

- typed quantities: unit: iteration

- typed quantities: name: Crafter

- typed quantities: value: 10

- typed quantities: unit: iteration

- task source and annotation: 问题/任务类型/上下文及图检索经验→答案或顺序环境动作。九基准：GSM8K、RealMath、HotpotQA、WebQA、STBench（27任务类型）、FinQA、MedQA-USMLE、Crafter、WebShop。FinQA/MedQA 仅标准推理测评。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

### data source and annotation

- 问题/任务类型/上下文及图检索经验→答案或顺序环境动作。九基准：GSM8K、RealMath、HotpotQA、WebQA、STBench（27任务类型）、FinQA、MedQA-USMLE、Crafter、WebShop。FinQA/MedQA 仅标准推理测评。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

### partition generalization and leakage

- summary: LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。 信息单调性依赖受保护记忆只追加；覆盖界依赖固定已观测任务集合/recency规则；检索支持定理含理想oracle与εK embedding检索误差，不是任意LLM准确率单调保证。结构、教师质量和重复任务模板影响迁移； §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

- reported evaluator access: 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

- reported limitations: LE 权重冻结；LG 只参与图演化，不在最终推理路径。图、检索/路由统计可学，更新规则与强指导模型固定；不声称改写优化器代码或无外部教师。搜索 bandit 为可选扩展，正文明确 task search 无显著实测增益，不能把全部收益归于 bandit。 信息单调性依赖受保护记忆只追加；覆盖界依赖固定已观测任务集合/recency规则；检索支持定理含理想oracle与εK embedding检索误差，不是任意LLM准确率单调保证。结构、教师质量和重复任务模板影响迁移； §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

- controls and ablation: 主表语义judge为Sonnet4.6，同方法统一；FinQA数值EM、MedQA字母EM。主推理Sonnet五项88.2/88.5/59.6/54.8/85.1，均5 seeds并有SD；成功记忆消融对应增益7.8/4.2/4.8/6.6/11.5个百分点。WebShop分任务score与严格success；Crafter报告跨轮peak achievement-unlock，不能当最终固定检查点均值。

- reported split and evaluation conditions: 问题/任务类型/上下文及图检索经验→答案或顺序环境动作。九基准：GSM8K、RealMath、HotpotQA、WebQA、STBench（27任务类型）、FinQA、MedQA-USMLE、Crafter、WebShop。FinQA/MedQA 仅标准推理测评。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。 Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。

### metrics baselines and budget

- reported metric protocol: 主表语义judge为Sonnet4.6，同方法统一；FinQA数值EM、MedQA字母EM。主推理Sonnet五项88.2/88.5/59.6/54.8/85.1，均5 seeds并有SD；成功记忆消融对应增益7.8/4.2/4.8/6.6/11.5个百分点。WebShop分任务score与严格success；Crafter报告跨轮peak achievement-unlock，不能当最终固定检查点均值。 匹配A-MEM时WebQA F1对方69.4高于MAGE67.1；RealMath prerequisite traversal增加到2.52 calls/19.15秒，对照1 call/12.23秒。部署单H10080GB fp16每题5.66–28.33秒，指导层调用为0，演化成本另计。 §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

- baseline comparisons and results: 主表语义judge为Sonnet4.6，同方法统一；FinQA数值EM、MedQA字母EM。主推理Sonnet五项88.2/88.5/59.6/54.8/85.1，均5 seeds并有SD；成功记忆消融对应增益7.8/4.2/4.8/6.6/11.5个百分点。WebShop分任务score与严格success；Crafter报告跨轮peak achievement-unlock，不能当最终固定检查点均值。 匹配A-MEM时WebQA F1对方69.4高于MAGE67.1；RealMath prerequisite traversal增加到2.52 calls/19.15秒，对照1 call/12.23秒。部署单H10080GB fp16每题5.66–28.33秒，指导层调用为0，演化成本另计。 §4.3训练指导调用份额写1.91%，表4 aggregate写2.12%，并列7122 guidance /336272 execution总调用；这些数值不一致，全部保留，不选择性改正或把调用比例当货币成本。主表与自动EM/F1匹配表协议分开。

- reported budget: Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

- independent runs: 主推理表5 seeds及SD。

- total cost scope: Qwen3-8B / Llama-3.1-8B-Instruct，vLLM，测试温度0；指导 Opus4.6/Sonnet4.6/Haiku4.5。比较0-shot/8-shot CoT、SC10、ReAct、Reflexion，同执行backbone；已训练领域系统仅参考。α=.6、γ=.1、θ=.5、λ=.3、M=3、K=3；短上下文2成功+1失败，长上下文1成功+2失败，阈值500字符；δ=.03、灾难回滚阈值.05，20轮推理/10轮Crafter。 演化样本与最终 held-out pool 分开；测试阶段图和 bandit 冻结，测试问题不回写。主推理表每基准200 held-out 问题；每轮 evaluation pool 200题是演化评估单位，不与最终测试题混为同一集合。九基准原始总样本和语义去重条件仍有未知。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/150998)

## PACE: Two-Timescale Self-Evolution for Small Language Model Agents

P与可执行solver C跨演化轮持久，新的C用于下一轮跨样本执行并改变后续prompt候选的评价语义；Pareto配置与错误摘要为搜索状态。目标是供后续问题复用的agent定义，不是单个问题答案修补。

### task input output

- description: PACE

- inputs: 问题/指令、上下文和agent控制逻辑

- outputs: 答案/响应/工具动作及更新(P,C)

- updated object: P与可执行solver C跨演化轮持久，新的C用于下一轮跨样本执行并改变后续prompt候选的评价语义；Pareto配置与错误摘要为搜索状态。目标是供后续问题复用的agent定义，不是单个问题答案修补。

### scale units and data

- reported evaluation protocol: MMLU问题→A/B/C/D，MGSM多语言题→数值，HotpotQA含10段上下文→短答案，IFEval指令→符合约束响应；τ-bench隐藏用户意图和policy/tool状态→多轮API动作及响应。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。 Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。

- typed quantities: name: Static training

- typed quantities: value: 200

- typed quantities: unit: example/benchmark

- typed quantities: name: MMLU test

- typed quantities: value: 800

- typed quantities: unit: example

- typed quantities: name: IFEval test

- typed quantities: value: 141

- typed quantities: unit: example

- typed quantities: name: HotpotQA test

- typed quantities: value: 500

- typed quantities: unit: example

- typed quantities: name: MGSM test

- typed quantities: value: 800

- typed quantities: unit: example

- typed quantities: name: Retail

- typed quantities: value: 115

- typed quantities: unit: task

- typed quantities: name: Airline

- typed quantities: value: 50

- typed quantities: unit: task

- typed quantities: name: Final user simulation

- typed quantities: value: 4

- typed quantities: unit: trial/task

- task source and annotation: MMLU问题→A/B/C/D，MGSM多语言题→数值，HotpotQA含10段上下文→短答案，IFEval指令→符合约束响应；τ-bench隐藏用户意图和policy/tool状态→多轮API动作及响应。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

### data source and annotation

- MMLU问题→A/B/C/D，MGSM多语言题→数值，HotpotQA含10段上下文→短答案，IFEval指令→符合约束响应；τ-bench隐藏用户意图和policy/tool状态→多轮API动作及响应。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

### partition generalization and leakage

- summary: 静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。 控制逻辑修改仍受固定接口和验证样本约束；高采样/验证成本是准确率收益的一部分。τ用户模拟为Sonnet4.5，不是演化教师；每域完整4trial评估约8小时，9B在2A100，本地八replica基础设施与单次任务资源不同。数据许可、完整实现与统计细节仍有未知。

- reported evaluator access: 静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。

- reported limitations: 静态最终test声称隔离，但val定义不一致：§3.3/表5称每轮从training pool新采样，附A.1又写train200/val100及三集合分离，算法用Dval。τ演化在全部任务上单trial验证，最终仍同任务4trial，不能称独立任务heldout泛化。固定子集内相对比较与真实部署泛化分开。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。 控制逻辑修改仍受固定接口和验证样本约束；高采样/验证成本是准确率收益的一部分。τ用户模拟为Sonnet4.5，不是演化教师；每域完整4trial评估约8小时，9B在2A100，本地八replica基础设施与单次任务资源不同。数据许可、完整实现与统计细节仍有未知。

- controls and ablation: Qwen3.5-9B MMLU .818→.889（+7.1个百分点），IFEval .697→.761（+6.4个百分点）。τ-bench 9B Retail pass^4 .626→.661，Airline .320→.360；4B Airline pass^4却 .120→.060，故正文all configurations最优概括有例外。估计推理token倍数MMLU3.6×/IFEval5.1×/MGSM5.2×/HotpotQA1.6×；这些是模板/输出长度估计，代码以len(response_text)字符数计cost，非实际token账单。

- reported split and evaluation conditions: MMLU问题→A/B/C/D，MGSM多语言题→数值，HotpotQA含10段上下文→短答案，IFEval指令→符合约束响应；τ-bench隐藏用户意图和policy/tool状态→多轮API动作及响应。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。 Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。

### metrics baselines and budget

- reported metric protocol: Qwen3.5-9B MMLU .818→.889（+7.1个百分点），IFEval .697→.761（+6.4个百分点）。τ-bench 9B Retail pass^4 .626→.661，Airline .320→.360；4B Airline pass^4却 .120→.060，故正文all configurations最优概括有例外。估计推理token倍数MMLU3.6×/IFEval5.1×/MGSM5.2×/HotpotQA1.6×；这些是模板/输出长度估计，代码以len(response_text)字符数计cost，非实际token账单。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。

- baseline comparisons and results: Qwen3.5-9B MMLU .818→.889（+7.1个百分点），IFEval .697→.761（+6.4个百分点）。τ-bench 9B Retail pass^4 .626→.661，Airline .320→.360；4B Airline pass^4却 .120→.060，故正文all configurations最优概括有例外。估计推理token倍数MMLU3.6×/IFEval5.1×/MGSM5.2×/HotpotQA1.6×；这些是模板/输出长度估计，代码以len(response_text)字符数计cost，非实际token账单。 §4.1称10独立随机seed运行，附A.1称all experiments seed0；未独立解决。§A.6 IFEval PE→PACE写+33.1pp，而表10 .718→.761仅+4.3pp；表10 MGSM .872→.909却标+5.1pp，HotpotQA .789→.803却标+4.9pp，均保留源值与算术差异。Table1部分relative-gain单元也不宜直接引用为精确计算。

- reported budget: Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

- independent runs: §4.1称10独立seed，附A.1称全用seed0，未解决。

- total cost scope: Qwen3-4B-Instruct-2507、Qwen3.5-9B、Ministral3-14B-Instruct-2512；本地vLLM，同一模型提案，无更强教师。Vanilla、PE、CE、GEPA/MIPROv2、Gödel Agent、ACE；DeepSeekV3.2仅参考。最多20演化步；实现B为演化预算，不强制每题token上限，形式约束Cost≤B不能当实测每题等预算。MGSM max_tokens8000、温度.6，其余生成.2、反思1.0。 四静态基准每项train200；表5将val列为dynamic；test分别MMLU800/IFEval141/HotpotQA500/MGSM800。HotpotQA来自官方validation，MGSM11语言混池seed0；IFEval官方541提示被自行划分，不能当标准leaderboard。另τ-bench Retail115任务/Airline50任务，每任务4独立用户模拟trial，pass^k是k次全成功的一致性指标，非pass@k至少一次成功。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/149670)

## SkillOpt: Executive Strategy for Self-Evolving Agent Skills

训练样本成败改变skill以及未来改进调用的指导程序；前后epoch同20任务纵向比较促使元记忆修订。直接范围依据是可复用程序记忆与改进器meta反馈，不只最终静态best_skill.md。外部optimizer可更强但也有target-matched设置；权重、harness/evaluator和接口固定，不声称代码自改写。

### task input output

- description: SkillOpt

- inputs: 任务/文档/表格/图像或环境及skill文本

- outputs: 答案/工具动作及更新skill/meta指导

- updated object: 当前/最佳skill、hash缓存、epoch内rejected-edit buffer及跨epoch slow/meta state。slow guidance写入受保护skill区，快更新不能改；optimizer-side meta_skill记录何种edit有效/有害并进入后续reflection/merge/rank上下文，部署不携带meta。

### scale units and data

- reported evaluation protocol: 六主基准SearchQA、SpreadsheetBench、OfficeQA、DocVQA、LiveMath、ALFWorld；输入任务/文档/表格/图像/环境，输出答案或工具动作。七target×六direct-chat任务42cells，两个harness各五任务10cells，共52；ALFWorld未在Codex/ClaudeCode中跑。OfficeQA最多24工具调用、表格最多30turn、ALF最多50环境steps。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。

- typed quantities: name: Reported comparison

- typed quantities: value: 52

- typed quantities: unit: backbone-task/harness cell

- typed quantities: name: Default

- typed quantities: value: 4

- typed quantities: unit: epoch

- typed quantities: name: Default

- typed quantities: value: 40

- typed quantities: unit: rollout/batch

- typed quantities: name: Reflection

- typed quantities: value: 8

- typed quantities: unit: trajectory/minibatch

- typed quantities: name: Parallel

- typed quantities: value: 16

- typed quantities: unit: analyst

- typed quantities: name: Slow update

- typed quantities: value: 20

- typed quantities: unit: task

- task source and annotation: 六主基准SearchQA、SpreadsheetBench、OfficeQA、DocVQA、LiveMath、ALFWorld；输入任务/文档/表格/图像/环境，输出答案或工具动作。七target×六direct-chat任务42cells，两个harness各五任务10cells，共52；ALFWorld未在Codex/ClaudeCode中跑。OfficeQA最多24工具调用、表格最多30turn、ALF最多50环境steps。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

### data source and annotation

- 六主基准SearchQA、SpreadsheetBench、OfficeQA、DocVQA、LiveMath、ALFWorld；输入任务/文档/表格/图像/环境，输出答案或工具动作。七target×六direct-chat任务42cells，两个harness各五任务10cells，共52；ALFWorld未在Codex/ClaudeCode中跑。OfficeQA最多24工具调用、表格最多30turn、ALF最多50环境steps。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

### partition generalization and leakage

- summary: 需要可信score和反复selection，开放式主观任务及一次性任务成本较高；单skill不覆盖任意异质域。target/optimizer权重冻结、meta只在训练侧；不将强optimizer设置泛称完全无teacher。基准许可、完整环境和复现均未知/未执行。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

- reported evaluator access: 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。

- reported limitations: 需要可信score和反复selection，开放式主观任务及一次性任务成本较高；单skill不覆盖任意异质域。target/optimizer权重冻结、meta只在训练侧；不将强optimizer设置泛称完全无teacher。基准许可、完整环境和复现均未知/未执行。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

- controls and ablation: 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

- reported split and evaluation conditions: 六主基准SearchQA、SpreadsheetBench、OfficeQA、DocVQA、LiveMath、ALFWorld；输入任务/文档/表格/图像/环境，输出答案或工具动作。七target×六direct-chat任务42cells，两个harness各五任务10cells，共52；ALFWorld未在Codex/ClaudeCode中跑。OfficeQA最多24工具调用、表格最多30turn、ALF最多50环境steps。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。

### metrics baselines and budget

- reported metric protocol: 52cells best/tied为报告主张；GPT5.5无skill到SkillOpt direct六项77.7→87.3/41.8→80.7/33.1→72.1/78.8→91.2/37.6→66.9/83.6→95.5。平均+23.5pp direct、+24.8pp Codex、+19.1pp ClaudeCode。对照Human/one-shot/Trace2Skill/TextGrad/GEPA，EvoSkill仅匹配harness已完成run；未测项不混入平均。 GPT5.4→mini/nano四真实cross-model transfer收益为9.4/3.0/4.5/5.6pp；GPT5.4→自身是in-domain reference。Spreadsheet Codex→ClaudeCode22.1→81.8（+59.7pp），反向27.5→71.1（+43.6pp）；OlympiadBench→Omni-MATH三个模型+3.7/1.8/1.3pp，邻近数学迁移不泛化所有领域。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

- baseline comparisons and results: 52cells best/tied为报告主张；GPT5.5无skill到SkillOpt direct六项77.7→87.3/41.8→80.7/33.1→72.1/78.8→91.2/37.6→66.9/83.6→95.5。平均+23.5pp direct、+24.8pp Codex、+19.1pp ClaudeCode。对照Human/one-shot/Trace2Skill/TextGrad/GEPA，EvoSkill仅匹配harness已完成run；未测项不混入平均。 GPT5.4→mini/nano四真实cross-model transfer收益为9.4/3.0/4.5/5.6pp；GPT5.4→自身是in-domain reference。Spreadsheet Codex→ClaudeCode22.1→81.8（+59.7pp），反向27.5→71.1（+43.6pp）；OlympiadBench→Omni-MATH三个模型+3.7/1.8/1.3pp，邻近数学迁移不泛化所有领域。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。 训练量消融表2 caption明确4:1:5，附C Ablation protocol却写2:1:7，保留而不擅选。表2慢更新40样本LiveMath54.8相对默认20样本61.3为-6.5pp，正文“each within±2.7”概括不适用于该格。独立seed与置信区间未知，不把52cells当52重复。

- reported budget: 默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。

- total cost scope: 默认4epochs、rollout batch40、reflection minibatch8、16analyst并行、merge batch8；L4 cosine衰减floor2，20训练任务作slow update，教师每minibatch至多3refinement rounds，medium reasoning。强optimizer GPT5.5，对照target-matched；拒绝buffer为epoch-local，不能称永久跨epoch库。 默认dataset-backed train/selection/test=2:1:7，seed42；selection反复接受/拒绝，test声称仅最终报告。LiveMath每epoch35训练item且rollout batch200；ALFWorld39训练任务/140selection/134test环境，不能把环境数量都当独立问题。未逐基准读出全部原始数据量或语义去重。 去meta+slow在Spreadsheet77.5→55.0（-22.5pp）；去rejected buffer三项-1.6/-4.6/-2.4pp。最终skill379–1995tokens，1–4次接受的bounded updates不是1–4单条atomic edits。GPT5.5训练token六项213.8M/21.4M/20.8M/188.2M/23.2M/59.3M，部署0额外optimizer calls不等于0新增prompt tokens。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/151264)

## SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications

实际方法反馈改变后续代码生成所用规格及下一轮实体选择；输出的规格还用于不同语言重实现和同代码库feature实现。持久程序语义复用支持代码库条件下的知识迁移，不宣称改进器自改写、跨独立仓库累计学习或完全未见功能泛化。固定outer本身不作排除。

### task input output

- description: SpecForge

- inputs: 代码库参考实现、行为规格与生成测试

- outputs: 完整生成模块、测试结果及更新规格/archive/bandit

- updated object: 规格bundle、非支配archive及共享实体bandit在一个代码模块搜索轮间保留；修改一个实体后重新生成全模块并重跑测试，承认generation/dependency output coupling。知识是代码库行为语义，权重与搜索程序固定。

### scale units and data

- reported evaluation protocol: DevEval+为20 Python模块/247实体/760测试，平均依赖深度4.2、最大10；10模块来自DevEval，10来自现有开源库；两作者检查参考实现和测试。solve rate是全测试通过实体比例，pass rate是测试通过比例，|S|符号在目标中是集合基数但表为百分比，不能混单位。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。 五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。

- typed quantities: name: DevEval+

- typed quantities: value: 20

- typed quantities: unit: Python module

- typed quantities: name: DevEval+

- typed quantities: value: 247

- typed quantities: unit: entity

- typed quantities: name: DevEval+

- typed quantities: value: 760

- typed quantities: unit: test case

- typed quantities: name: Search budget

- typed quantities: value: 50

- typed quantities: unit: rollout

- typed quantities: name: Transfer

- typed quantities: value: 16

- typed quantities: unit: Java module

- typed quantities: name: Java transfer

- typed quantities: value: 208

- typed quantities: unit: entity

- typed quantities: name: Java transfer

- typed quantities: value: 680

- typed quantities: unit: test case

- typed quantities: name: SWE-DEV

- typed quantities: value: 27

- typed quantities: unit: instance

- task source and annotation: DevEval+为20 Python模块/247实体/760测试，平均依赖深度4.2、最大10；10模块来自DevEval，10来自现有开源库；两作者检查参考实现和测试。solve rate是全测试通过实体比例，pass rate是测试通过比例，|S|符号在目标中是集合基数但表为百分比，不能混单位。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。

### data source and annotation

- DevEval+为20 Python模块/247实体/760测试，平均依赖深度4.2、最大10；10模块来自DevEval，10来自现有开源库；两作者检查参考实现和测试。solve rate是全测试通过实体比例，pass rate是测试通过比例，|S|符号在目标中是集合基数但表为百分比，不能混单位。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。

### partition generalization and leakage

- summary: 附I明确每方法先在包含target真实实现的完整package生成规格，再删除target规格，并向后续实现器提供target签名/原docstring和stubbed源；未看instance evaluation test。故这是已知代码库语义的屏蔽后重实现/功能任务复用，不是盲见从未出现的新feature。其他实体规格是否残留target事实或严格信息隔离没有独立审计，保留风险而不直接断言泄漏。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。 专有模型API在CPU客户端，Qwen用8H10080GB；完整token/美元/seed重复未明确报告，50rollout曲线是搜索预算不是等token证明。需要reference implementation；主循环仅Python20模块，Java只是下游目标。最终测试/模块选择规模小，不能泛称全仓真实部署性能。

- reported evaluator access: 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

- reported limitations: 附I明确每方法先在包含target真实实现的完整package生成规格，再删除target规格，并向后续实现器提供target签名/原docstring和stubbed源；未看instance evaluation test。故这是已知代码库语义的屏蔽后重实现/功能任务复用，不是盲见从未出现的新feature。其他实体规格是否残留target事实或严格信息隔离没有独立审计，保留风险而不直接断言泄漏。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。 专有模型API在CPU客户端，Qwen用8H10080GB；完整token/美元/seed重复未明确报告，50rollout曲线是搜索预算不是等token证明。需要reference implementation；主循环仅Python20模块，Java只是下游目标。最终测试/模块选择规模小，不能泛称全仓真实部署性能。

- controls and ablation: solve五模型88.9/89.6/90.9/91.0/94.9%；相对最强DOCSEARCH为+3.8–7.4pp，均值+5.7pp。GPT4o去Topo/D-UCB/错误多样性/Pareto在10模块子集分别-18.6/-10.4/-9.5/-5.2pp。主文ground-truth曲线每10rollouts测量，仅用于展示，搜索选择不据GT的声称需与实际代码另行核。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。

- reported split and evaluation conditions: DevEval+为20 Python模块/247实体/760测试，平均依赖深度4.2、最大10；10模块来自DevEval，10来自现有开源库；两作者检查参考实现和测试。solve rate是全测试通过实体比例，pass rate是测试通过比例，|S|符号在目标中是集合基数但表为百分比，不能混单位。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。 五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。

### metrics baselines and budget

- reported metric protocol: solve五模型88.9/89.6/90.9/91.0/94.9%；相对最强DOCSEARCH为+3.8–7.4pp，均值+5.7pp。GPT4o去Topo/D-UCB/错误多样性/Pareto在10模块子集分别-18.6/-10.4/-9.5/-5.2pp。主文ground-truth曲线每10rollouts测量，仅用于展示，搜索选择不据GT的声称需与实际代码另行核。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。

- baseline comparisons and results: solve五模型88.9/89.6/90.9/91.0/94.9%；相对最强DOCSEARCH为+3.8–7.4pp，均值+5.7pp。GPT4o去Topo/D-UCB/错误多样性/Pareto在10模块子集分别-18.6/-10.4/-9.5/-5.2pp。主文ground-truth曲线每10rollouts测量，仅用于展示，搜索选择不据GT的声称需与实际代码另行核。 Java subset16模块/208实体/680测试，由原Python测试语义映射，4无对应库模块排除；source-only solve39.7→spec-only65.7（+26.0pp），spec+source76.2。SWE-DEV10packages/27instances（15easy、12hard），easy/hard Pass@1为74.5/51.7，对PRD55.7/44.6为+18.8/+7.1pp。 GPT4o默认LLM tests pass93.2 vsGT oracle94.8、LLMjudge73.6；coverage.7/.5/.3时93.4/92.6/87.5，不从一次对照推断绝无reward hacking。错误子集优势定理依赖存在更干净分支和q假设，不保证每轮/每分支进步。best visited selection与Pareto中间下降分开。

- reported budget: 五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

- total cost scope: 五backbone：Qwen3-235B-A22B、Gemini2.5Flash、GPT4o、Gemini3.1Pro、Claude4.5Sonnet；主表50 rollouts，W3分支，discountγ.95（有效约20steps）、C=2√2；循环调用SCC缩成联合meta-entity、自递归不自等待。50rollouts不等于50独立训练重复或相同token成本。 搜索只看GPT4o生成并在reference implementation执行验证的测试，不看最终ground-truth suite；生成prompt可见reference source。测试输入/断言规范化去重、直接目标过滤；coverage目标90%、temperature.7、ε=.01/P2无进展停。最终GT测试隐藏不等于从未看过同代码库源实现。

### dataset license and access

- scope: 论文/代码许可不替代基准数据许可。

[Paper](https://neurips.cc/virtual/2026/poster/148372)

## Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis

语料抽取和SFT先建立技能先验；随后当前proposer的验证结果改变跨批课程与生成策略。固定verifier/prober模型、工具、技能表示与MGPO驱动；题内skill pruning不单独作为持久技能库自改证据。

### task input output

- description: Agentic Proposing

- inputs: 混合来源语料与原子技能、当前熟练度向量、提案轨迹和工具反馈。

- outputs: 有效问题/答案对、更新的proposer及跨批课程状态；下游单独训练的solver。

- updated object: MGPO持续更新proposer参数；按技能类别保存EMA熟练度m，下一轮以1/(mc+ε)采样，反馈改变合成课程。外部prober不更新参数：每500题更新mastery vector，稳定准确率低于30%时切到更强固定prober；下游solver另行训练。

### scale units and data

- reported evaluation protocol: 4B数学10,000条、30B混合数学/代码11,000条、4B代码/科学10,000条，都是训练样本预算而非合成/验证总调用量。数学Mean@64，LCB v5/v6 Best-of-5，科学表3 Mean@1。下游仅最终QA对进入GRPO，不含提案/验证轨迹；3 epochs、lr1e-6、group8、batch128、rollout temperature0.7、20480序列、KL0.05、clip0.2，H200140GB。

- typed quantities: name: 4B math training

- typed quantities: value: 10000

- typed quantities: unit: QA example

- typed quantities: name: 30B mixed training

- typed quantities: value: 11000

- typed quantities: unit: QA example

- typed quantities: name: Difficulty probes/problem

- typed quantities: value: 16

- typed quantities: unit: solution attempt

- typed quantities: name: Mastery update interval

- typed quantities: value: 500

- typed quantities: unit: problem

- typed quantities: name: Downstream epochs

- typed quantities: value: 3

- typed quantities: unit: epoch

- task source and annotation: 验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

### data source and annotation

- 验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

### partition generalization and leakage

- summary: 固定合成预算与同一GRPO配方比较；数学、代码、科学分开训练/评价。verifier可读提案过程、prober仅最终题目；完整去污染及独立验证拆分文件未知。

- reported evaluator access: 验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

- reported limitations: verifier共识、完整轨迹可见及大模型二审是外部监督资源，不保证每题逻辑真有效。相同最终QA数量不等总合成/验证/探测计算相同；数据许可、完整去污染清单和总GPU小时未知。prober的Pass@k标记与成功率称谓需按16次采样协议解释，不能混作Mean@64或Best-of-5。

- controls and ablation: 表5在固定10,000条下报告raw GPT-5.2 32.8、加skill library34.6、加agentic workflow36.4、训练4B proposer38.3；表头AIME Avg与表1Overall38.3的对应口径未闭合，作为作者报告的score比较。

### metrics baselines and budget

- reported metric protocol: 数学Mean@64准确率、LCB Best-of-5、科学Mean@1分列；表3均值和表5表头存在上述口径问题。

- baseline comparisons and results: 4B主表四数学集Overall34.2→38.3%，AIME25 46.7→51.2%；30B AIME25 85.0→91.6%，LCBv5 68.1→73.4%、v6 66.0→71.2%，五列Overall75.6→81.5%。表3GPQA62.0→68.3%、SuperGPQA42.8→50.1%；其Avg56.1/61.4与五列算术均值60.26/65.62不一致，原值与口径差异保留。

- reported budget: 4B数学10,000条、30B混合数学/代码11,000条、4B代码/科学10,000条，都是训练样本预算而非合成/验证总调用量。数学Mean@64，LCB v5/v6 Best-of-5，科学表3 Mean@1。下游仅最终QA对进入GRPO，不含提案/验证轨迹；3 epochs、lr1e-6、group8、batch128、rollout temperature0.7、20480序列、KL0.05、clip0.2，H200140GB。

- total cost scope: verifier共识、完整轨迹可见及大模型二审是外部监督资源，不保证每题逻辑真有效。相同最终QA数量不等总合成/验证/探测计算相同；数据许可、完整去污染清单和总GPU小时未知。prober的Pass@k标记与成功率称谓需按16次采样协议解释，不能混作Mean@64或Best-of-5。

- acceptance rule: 验证器为gpt-oss-120b、DeepSeek-V3.2-Speciale、Qwen3-235B-Thinking-2507，均可读完整提案轨迹，每次最多36k tokens；至少2票有效、完整可解且答案一致或二审解释差异才接纳。难度prober只读题目，k=16、temperature1.4；模型池Qwen3 1.7B–30B及gpt-oss-20b固定。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/jiao26f.html)

## Generalizable Heuristic Generation Through LLMs with Meta-Optimization

LLM、utility、函数签名及外层选择规则固定；学习对象是产生下一轮优化策略的可执行meta-optimizer，不只目标启发式。测试新规模时执行学后的meta-optimizer再设计目标启发式。

### task input output

- description: MoH

- inputs: 下游COP任务、验证实例、初始heuristic/optimizer种群与固定LLM接口。

- outputs: 可自调用meta-optimizer代码及多任务heuristic种群、新任务上的优化启发式。

- updated object: 10个体的optimizer种群与各任务10个体的heuristic种群持续更新；当前被选optimizer本身改变后续个体选择、idea生成和代码实现策略。具有同一函数签名，可将自身实现作为population输入。

### scale units and data

- reported evaluation protocol: TSP训练20/50/100/200节点，迁移500/1000；online BPP训练1000/5000 items、容量1000，测试1000/5000/10000 items、容量100–500。外层10轮、两池各10、最多1000次heuristic evaluations，测试meta-optimizer10轮；TSP每设置128实例、online BPP100实例，最终主表为3独立run中最佳heuristic的测试均值。GPT-4o-mini(2024-07-18)，RTX4090与AMD7975WX。

- typed quantities: name: Outer training iterations

- typed quantities: value: 10

- typed quantities: unit: iteration

- typed quantities: name: Optimizer population

- typed quantities: value: 10

- typed quantities: unit: individual

- typed quantities: name: Heuristic population/task

- typed quantities: value: 10

- typed quantities: unit: individual

- typed quantities: name: Heuristic evaluation cap

- typed quantities: value: 1000

- typed quantities: unit: evaluation

- typed quantities: name: TSP test instances/setting

- typed quantities: value: 128

- typed quantities: unit: instance

- typed quantities: name: Online BPP test instances/setting

- typed quantities: value: 100

- typed quantities: unit: instance

- typed quantities: name: Independent searches

- typed quantities: value: 3

- typed quantities: unit: run

- task source and annotation: 下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

### data source and annotation

- 下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

### partition generalization and leakage

- summary: 训练小规模、测试大规模；online BPP容量1000训练、100–500测试。主表测试实例和选择出的最佳搜索run应区分；完整split文件及去污染版本未知。

- reported evaluator access: 下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

- reported limitations: 主表的best-of-3搜索选择与消融3run均值是不同统计单位。1000次启发式评价未自动覆盖全部外层LLM/API成本；多任务外层有额外计算。online BPP下界gap不等真实最优gap；固定经典COP范围不证明任意算法自改泛化。

- controls and ablation: TSP100/200训练、3run均值的表5：默认population10且有idea，在TSP1000 gap1.710%；无idea2.420%，population5为2.338%，population1为3.300%。表4 o1-mini在TSP1000为2.119%，比4o-mini1.710%差，模型规模不保证优化器质量。

### metrics baselines and budget

- reported metric protocol: TSP目标值/相对Concorde gap、online BPP相对理论下界的多用箱比例、CVRP与offline BPP目标值分开；best-of-3与3run均值分开。

- baseline comparisons and results: TSP constructive平均gap11.792%，对MCTS-AHD12.568%；MoH-GLS0.453%，MoH-KGLS0.391%，不同local search设置分开。online BPP平均gap0.453%，EoH0.680%；容量100、1000items时MoH2.553%稍高于MCTS-AHD2.543%，非所有格最优。

- reported budget: TSP训练20/50/100/200节点，迁移500/1000；online BPP训练1000/5000 items、容量1000，测试1000/5000/10000 items、容量100–500。外层10轮、两池各10、最多1000次heuristic evaluations，测试meta-optimizer10轮；TSP每设置128实例、online BPP100实例，最终主表为3独立run中最佳heuristic的测试均值。GPT-4o-mini(2024-07-18)，RTX4090与AMD7975WX。

- total cost scope: 主表的best-of-3搜索选择与消融3run均值是不同统计单位。1000次启发式评价未自动覆盖全部外层LLM/API成本；多任务外层有额外计算。online BPP下界gap不等真实最优gap；固定经典COP范围不证明任意算法自改泛化。

- independent runs: 3独立搜索run；主结果选其中最佳heuristic

- acceptance rule: 下游验证实例上的负解差距作为反馈，任务权重wi=si/Σsj。候选优于当前最差个体则替换并重排，外层取最高utility者。Concorde给TSP最优值；online BPP下界为总重量/容量的上取整，非严格最优装箱数。

### dataset license and access

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html)

## Learning to Share: Selective Memory for Efficient Parallel Agentic Systems

固定agent、工具、embedding、base controller权重及aggregation；只训练准入函数。训练反馈改善后续独立输入的经验选择/传递程序，而非自动改写优化器或保存全部过往事实。

### task input output

- description: Learning to Share

- inputs: 当前任务、并行agent步骤及summary、当前临时memory keys与终局/usage反馈。

- outputs: 学后准入controller、每任务选择性共享键值bank及最终聚合答案。

- updated object: 跨训练任务持久更新controller θ的LoRA与projection；每epoch在当前θ下重新采样完整并行执行，学后θ用于独立test/GAIA输入。shared memory bank明确每任务临时建立，只在该输入的teams间共享；不是跨输入事实库持续增长。

### scale units and data

- reported evaluation protocol: 只在AssistantBench33 dev任务训练/调参，181 heldout test评价；GAIA165 validation任务(53/86/26三级)完全不训练。G5独立完整执行/题/epoch，5 epochs，每epoch轨迹复用10次；AdamW，controller温度1.2训练/argmax评价。Qwen3-0.6B LoRA r16 α16及projection可训，embedding为冻结base Qwen3-0.6B；1 H100。默认3 teams，每team最多30steps；agent为GPT-5.1或Qwen3-32B，wall-clock含tool、controller及aggregation。

- typed quantities: name: AssistantBench controller training

- typed quantities: value: 33

- typed quantities: unit: task

- typed quantities: name: AssistantBench held-out test

- typed quantities: value: 181

- typed quantities: unit: task

- typed quantities: name: GAIA evaluation

- typed quantities: value: 165

- typed quantities: unit: task

- typed quantities: name: Executions/question/epoch

- typed quantities: value: 5

- typed quantities: unit: trajectory

- typed quantities: name: Training epochs

- typed quantities: value: 5

- typed quantities: unit: epoch

- typed quantities: name: Trajectory reuses/epoch

- typed quantities: value: 10

- typed quantities: unit: reuse

- typed quantities: name: Default teams

- typed quantities: value: 3

- typed quantities: unit: team

- typed quantities: name: Step cap/team

- typed quantities: value: 30

- typed quantities: unit: step

- task source and annotation: 每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

### data source and annotation

- 每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

### partition generalization and leakage

- summary: AssistantBench33 dev训练及调参、181 test严格留出；无GAIA训练，165 validation仅评价跨benchmark迁移。各任务bank重置，学后controller固定用于测试；完整split版本/许可与独立重复评价数未知。

- reported evaluator access: 每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

- reported limitations: 跨输入可复用的是准入模型θ，临时bank不构成长程跨episode记忆。AssistantBench33 dev兼作训练/调参，独立评价重复run/置信区间及完整总训练费用未明确；表1与表2的runtime及打印百分比差异保留。usage奖励依赖选用和非零终局reward，非单记忆反事实验证。

- controls and ablation: GAIA表4 full49.1%/792s/存84.9%步骤；无usage shaping47.7%/925s/89.5%，无sparsity47.4%/983s/98.9%。表5固定controller不重训迁移K2/5/10并行team，K5的accuracy25.4→31.6%、runtime2034→1234s。

### metrics baselines and budget

- reported metric protocol: benchmark原生score：GAIA二值准确率、AssistantBench可部分计分；wall-clock秒数、存入/召回/跨team召回比例分开。evaluation任务数不当独立搜索或训练run数。

- baseline comparisons and results: GPT-5.1的AssistantBench24.0→26.7%，runtime1389→882s；GAIA47.9→49.1%，表1runtime1005→781s，表2/4同LTS为792s，分留。Qwen3-32B的GAIA24.8→30.4%、1569→892s。表1打印下降百分比与秒数不能逐项重算一致，比较优先列绝对秒数。

- reported budget: 只在AssistantBench33 dev任务训练/调参，181 heldout test评价；GAIA165 validation任务(53/86/26三级)完全不训练。G5独立完整执行/题/epoch，5 epochs，每epoch轨迹复用10次；AdamW，controller温度1.2训练/argmax评价。Qwen3-0.6B LoRA r16 α16及projection可训，embedding为冻结base Qwen3-0.6B；1 H100。默认3 teams，每team最多30steps；agent为GPT-5.1或Qwen3-32B，wall-clock含tool、controller及aggregation。

- total cost scope: 跨输入可复用的是准入模型θ，临时bank不构成长程跨episode记忆。AssistantBench33 dev兼作训练/调参，独立评价重复run/置信区间及完整总训练费用未明确；表1与表2的runtime及打印百分比差异保留。usage奖励依赖选用和非零终局reward，非单记忆反事实验证。

- acceptance rule: 每次执行R=Ragg+λfirstRfirst，λfirst=1；当前controller对同输入采G次执行构造组相对advantage。被orchestrator实际选用且R>0的存入步骤另加usage bonus；再加YES概率sparsity penalty。选用/正回报是效用代理，不单独证明该条记忆的因果贡献。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/fioresi26a.html)

## One-Way Policy Optimization for Self-Evolving LLMs

verifier、训练题集、loss与reference刷新规则固定；At符号不由reference改写，Nact从G→1是预定日程。跨stage变化是策略与概率先验对后续训练权重的作用，未建立新评价器/经验程序/反馈课程的改写。

### task input output

- description: OWPO

- inputs: 数学问题、当前策略rollout、数学验证结果及reference逐token概率。

- outputs: 更新的student策略、AIME24选取的阶段最佳reference及其后续训练权重。

- updated object: 每stage把AIME24选出的最佳策略checkpoint冻为下一stage reference，学后行为概率改变下轮inferior/superior分类及token梯度幅度。原始算法也写每K步refresh；§5.3实测以stage最佳checkpoint做hard-swap。

### scale units and data

- reported evaluation protocol: DAPO-Math-17k，Qwen2.5-Math7B上下文8k、Qwen3-8B上下文20k；AdamW lr1e-6、global batch512、vLLM。AIME24用于监控/选checkpoint，AIME25/AMC用同一个已选checkpoint；Pass@1由每题32样本Average@32估计，另报Pass@16，GPQA/MMLU-Pro作迁移。

- typed quantities: name: Training corpus nominal size

- typed quantities: value: 17000

- typed quantities: unit: question

- typed quantities: name: Pass@1 estimation/problem

- typed quantities: value: 32

- typed quantities: unit: sample

- typed quantities: name: Global batch

- typed quantities: value: 512

- typed quantities: unit: prompt

- typed quantities: name: OWPO weak-prior stages

- typed quantities: value: 4

- typed quantities: unit: stage

- typed quantities: name: MOPD weak-prior stages

- typed quantities: value: 6

- typed quantities: unit: stage

- task source and annotation: 数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

### data source and annotation

- 数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

### partition generalization and leakage

- summary: AIME24是训练监控/模型选择集，不当独立未见测试；AIME25与AMC使用同一选择checkpoint；GPQA/MMLU-Pro独立领域迁移。训练集去污染清单及所有run复测未知。

- reported evaluator access: 数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

- reported limitations: reference概率确实改变训练梯度权重，但是否超出普通参考快照稳定作用须按该机制边界判断；不能单凭refresh称自主改写学习程序。AIME24是选择集，结果有选择暴露；约40%/4轮不证明相同总GPU时长或全局单调进步，完整成本与独立run数未知。

- controls and ablation: 相同弱prior的单stage比较去方向非对称、去GainLocking、去AcceleratedAlignment，完整方法更优；该single-stage消融与multi-stage reference更新收益分开。理论局部first-order、πθ≈πold、importance ratio≈1，不是全clipped目标的全局等价。

### metrics baselines and budget

- reported metric protocol: AIME24/25/AMC的Pass@1(Average@32估计)与Pass@16分开；best/收敛以及单stage/迭代stage分开。

- baseline comparisons and results: 主表Qwen2.5最佳平均43.91/收敛44.12%，DAPO40.56/42.83%；Qwen3最佳51.90/收敛50.74%，DAPO45.31/46.37%。单独弱prior迭代：OWPO约4轮达AIME24约40%，MOPD约6轮达约37%，不是全部基准平均。

- reported budget: DAPO-Math-17k，Qwen2.5-Math7B上下文8k、Qwen3-8B上下文20k；AdamW lr1e-6、global batch512、vLLM。AIME24用于监控/选checkpoint，AIME25/AMC用同一个已选checkpoint；Pass@1由每题32样本Average@32估计，另报Pass@16，GPQA/MMLU-Pro作迁移。

- total cost scope: reference概率确实改变训练梯度权重，但是否超出普通参考快照稳定作用须按该机制边界判断；不能单凭refresh称自主改写学习程序。AIME24是选择集，结果有选择暴露；约40%/4轮不证明相同总GPU时长或全局单调进步，完整成本与独立run数未知。

- acceptance rule: 数学verifier给稀疏序列reward与advantage；reference只调token更新幅度。主表先用DAPO得到AIME24最佳固定reference，再分别报告AIME24最佳/收敛checkpoint；迭代实验另以AIME24约30%弱reference起步，每stage最佳被选为下一reference。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/yang26ay.html)

## Better, Faster: Harnessing Self-Improvement in Large Reasoning Models

数据问题及ground-truth答案、VeriExit规则、InDiv计算和优化器固定；模型参数与产生后续训练数据的生成策略持续变化。DeepSeek-R1先提供种子推理，后续不等无任何外部监督。

### task input output

- description: HSIR

- inputs: 固定问题/答案、DeepSeek-R1种子推理、当前模型生成及隐藏状态。

- outputs: 重新筛选的推理/偏好数据、跨轮自训练模型，以及单独H-GRPO模型。

- updated object: Qwen2.5模型按当前Mt-1重新生成/筛选轨迹，训练出Mt并继续三轮；当前模型的隐藏表征也改变下一轮InDiv信号。其他骨干因预算只做一轮，不能对其声称多轮改进。

### scale units and data

- reported evaluation protocol: MedQA/GSM8K为主，ARC/CSQA/StrategyQA补充；Qwen2.5-1.5B/3B/7B做T3，Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B做T1。每题K10/J5、采样temperature1.0、最多2048tokens、阈值-0.5；评价贪心temperature0、最多4096tokens。比较固定数据合成预算，测试原始test集；MedQA→GPQA、GSM8K→MedQA另做OOD。

- typed quantities: name: Qwen2.5 outer self-training

- typed quantities: value: 3

- typed quantities: unit: round

- typed quantities: name: Other model self-training

- typed quantities: value: 1

- typed quantities: unit: round

- typed quantities: name: Initial candidates/question

- typed quantities: value: 10

- typed quantities: unit: trajectory

- typed quantities: name: Exit resampling/question

- typed quantities: value: 5

- typed quantities: unit: attempt

- typed quantities: name: Training generation limit

- typed quantities: value: 2048

- typed quantities: unit: token

- typed quantities: name: Evaluation generation limit

- typed quantities: value: 4096

- typed quantities: unit: token

- task source and annotation: ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

### data source and annotation

- ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

### partition generalization and leakage

- summary: 以benchmark训练问题/答案自生成监督，原始测试集zero-shot评价；MedQA/GSM8K训练到额外领域/任务作OOD。完整去污染和验证选择细节未知。

- reported evaluator access: ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

- reported limitations: 已知答案用于最终过滤和中间截断，不能写成无标签训练；InDiv谱/attention得分是推理重复代理，不验证推理忠实性。tokens减少不是完整wall-clock/API成本，合成预算相同不自动消除表征打分与重采样开销；未提供独立run误差就保持未知。跨任务OOD第3轮53.47低于第2轮53.57，非所有指标单调。

- controls and ablation: Qwen2.5-1.5B单轮SFT：full MedQA45.33%/1064tokens、GSM8K71.72%/1181；只VeriExit44.46%/1293与70.74%/1361，只InDiv42.66%/1260与71.34%/1256。两项作用与单纯按长度过滤或答案驱动采样分开比较。

### metrics baselines and budget

- reported metric protocol: 平均准确率、生成tokens及OOD准确率分别；pp提升与相对token减少分开。多模型/多任务平均不当独立重复run。

- baseline comparisons and results: 表1三Qwen2.5模型×两任务平均：HSIR-DPO第三轮73.35%，初始62.45%，增加10.90pp；输出1536→885tokens，减少42.4%。HSIR-SFT第三轮71.33%/896tokens。H-GRPO另为70.71%/710tokens，对GRPO69.17%/974tokens，不与三轮DPO混读。

- reported budget: MedQA/GSM8K为主，ARC/CSQA/StrategyQA补充；Qwen2.5-1.5B/3B/7B做T3，Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B做T1。每题K10/J5、采样temperature1.0、最多2048tokens、阈值-0.5；评价贪心temperature0、最多4096tokens。比较固定数据合成预算，测试原始test集；MedQA→GPQA、GSM8K→MedQA另做OOD。

- total cost scope: 已知答案用于最终过滤和中间截断，不能写成无标签训练；InDiv谱/attention得分是推理重复代理，不验证推理忠实性。tokens减少不是完整wall-clock/API成本，合成预算相同不自动消除表征打分与重采样开销；未提供独立run误差就保持未知。跨任务OOD第3轮53.47低于第2轮53.57，非所有指标单调。

- acceptance rule: ground-truth最终答案验证候选，VeriExit默认文本匹配中间步骤是否出现目标答案；成功候选的中间层谱/attention信号作相对InDiv，低于τ则过滤。文本出现答案不单独证明所有前驱步骤正确。

### dataset license and access

[Paper](https://proceedings.mlr.press/v306/zhong26c.html)

## Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning

环境奖励、技能SPiRL目标、优先级/混合规则及阶段更新驱动固定；meta-test冻结低层技能，只用少量新交互适应高层，不能称零样本或测试期继续低层自改。

### task input output

- description: SISL

- inputs: 有噪声离线演示、任务上下文、当前技能与环境交互轨迹/reward。

- outputs: 清理后的优质轨迹分布、更新的技能库/改进策略、适应未见goal的高层策略。

- updated object: 改进策略、奖励预测器、在线优质轨迹库与技能编码/先验/执行策略持续更新；新技能改变后续rollout，成功反馈继续清理训练分布。不是只对固定噪声数据做一次离线skill训练。

### scale units and data

- reported evaluation protocol: Kitchen/Office演示动作噪声σ0.1/0.2/0.3，Maze2D/AntMaze σ0.5/1.0/1.5；另expert数据。Kitchen/Office meta-train10000iterations，Maze2D/AntMaze4000，meta-test各500；Kiter为2000（Kitchen/Office/AntMaze）或1000（Maze2D）。每轮一半任务πh、一半πimp，保持总采样/更新数与SiMPL相同；5 seeds mean±std。

- typed quantities: name: Kitchen/Office meta-training

- typed quantities: value: 10000

- typed quantities: unit: iteration

- typed quantities: name: Maze2D/AntMaze meta-training

- typed quantities: value: 4000

- typed quantities: unit: iteration

- typed quantities: name: Meta-test adaptation

- typed quantities: value: 500

- typed quantities: unit: iteration

- typed quantities: name: Random seeds

- typed quantities: value: 5

- typed quantities: unit: seed

- typed quantities: name: Kitchen/Office/AntMaze skill interval

- typed quantities: value: 2000

- typed quantities: unit: iteration

- typed quantities: name: Maze2D skill interval

- typed quantities: value: 1000

- typed quantities: unit: iteration

- task source and annotation: 环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

### data source and annotation

- 环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

### partition generalization and leakage

- summary: 四环境meta-train/meta-test目标分离；offline与online共享相近底层技能语义。Maze2D20×20、AntMaze10×10；测试低层冻结/高层适应，非无交互泛化。

- reported evaluator access: 环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

- reported limitations: 相同采样/更新数仍有约16%每iteration训练时间开销，主要来自skill与reward model；meta-test仍需finetune。reward尺度/相似底层子任务有利于最大return relabel，在复杂异质reward上可靠性需另验。数据许可、固定split文件、总GPU时长未知。

- controls and ablation: 去Boff、去Bon、离线均匀采样、去πimp均削弱表现；温度T0.1过度集中、T2.0削弱优先级，Kitchen T1.0/Maze2D T0.5较优。技能重训后πh重置造成周期下降，不是每轮性能单调。

### metrics baselines and budget

- reported metric protocol: Kitchen/Office为完成子任务数的平均return；Maze2D/AntMaze为goal成功率。5随机seed的mean±std，区别train iterations、meta-test适应预算和skill refinement phases。

- baseline comparisons and results: Kitchenσ0.3最终return3.48±0.07，对SiMPL0.81±0.25；Officeσ0.3为1.68±0.15对0.11±0.04；Maze2Dσ1.5为0.99±0.02对0.68±0.06；AntMazeσ1.5为0.41±0.01对0.27±0.05。Kitchen/Office每子任务reward1，return不能当百分比成功率；maze到goal reward1，return才对应成功率。

- reported budget: Kitchen/Office演示动作噪声σ0.1/0.2/0.3，Maze2D/AntMaze σ0.5/1.0/1.5；另expert数据。Kitchen/Office meta-train10000iterations，Maze2D/AntMaze4000，meta-test各500；Kiter为2000（Kitchen/Office/AntMaze）或1000（Maze2D）。每轮一半任务πh、一半πimp，保持总采样/更新数与SiMPL相同；5 seeds mean±std。

- total cost scope: 相同采样/更新数仍有约16%每iteration训练时间开销，主要来自skill与reward model；meta-test仍需finetune。reward尺度/相似底层子任务有利于最大return relabel，在复杂异质reward上可靠性需另验。数据许可、固定split文件、总GPU时长未知。

- independent runs: 5随机seed，mean±std

- acceptance rule: 环境真实reward训练逐任务reward model；每离线轨迹取所有训练任务预测discounted return的最大值。Bon保留高return，Bimp存全部改进策略轨迹；最大return relabel用于任务相关性而非真实离线反事实reward标注。

### dataset license and access

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html)

