# 论文详解

[Catalogue](../README.md)

## Questioning the Questions: Sustaining Self-Evolution in Reasoning Models

[Paper](https://arxiv.org/abs/2610.04299) · [PDF](https://arxiv.org/pdf/2610.04299v2) · [Code](https://github.com/JinYuanLi0012/R-Quest)

作者：Li, Jinyuan; Huang, Chengsong; Huang, Langlin; Cai, Donghong; Gao, Shiping; Yang, Yuyi; Huang, Jiaxin

出处：arXiv 2026

所读版本：2610.04299v2

所读正文题名：Questioning the Questions: Sustaining Self-Evolution in Reasoning Models

所读正文署名顺序：Jinyuan Li; Chengsong Huang; Langlin Huang; Donghong Cai; Shiping Gao; Yuyi Yang; Jiaxin Huang

所读版本日期：2026-10-06

正文印刷日期标记：actual_read_revision_watermark: 06 Oct 2026

代码固定版本：085c8ac750e77ccca918272f7072d3cd64783587

first_arxiv_date: 2026-10-03; updated_date: 2026-10-06

[Body](https://arxiv.org/html/2610.04299v2)

**方法重点**：用有效性初始化与冻结基座的新颖性判断，交替训练出题器和解题器，抑制自生成问题的无效与重复。

**机制**：用有效性初始化与冻结基座的新颖性判断，交替训练出题器和解题器，抑制自生成问题的无效与重复。

**任务、设置与指标**：7数学基准，AMC/AIME用mean@32，其余贪心；另3通用推理、2代码pass@1；两个基座。

**重点结果**：Qwen3-4B第10轮数学均分51.92，R-Zero同轮34.60；17.32pp为同轮差，非各自最佳差。

**训练与搜索预算**：每轮1万候选，9次有效性投票、K=8新颖性比较、10%初始化数据重放。

**消融与控制**：移除有效性/新颖性及冻结有效性judge；后者数学49.93，完整51.64。

**持续改进对象**：出题器/解题器权重与训练数据

**内环**：交替GRPO生成与解题

**跨轮反馈与外层边界**：更新后的解题器给下一轮质量反馈；新颖性judge固定

**反馈与评价器**：多数投票有效性与伪标签；冻结模型判断同题型

**比较条件与限制**：各域按已评估轮次的最高域平均选checkpoint；有效性初始化用外部GPT标注，不能称零外部监督；1万候选不等总训练/判断费用相同。

**实现入口范围**：训练配置、GRPO训练及评估源码；外部模型和数据另配。

**章节与结果表**：§3.1—3.3；§4.1—4.3，表1—3/图5—7

## Dream-RSI: Recursive Self-Improvement through Evolving Worlds

[Paper](https://arxiv.org/abs/2609.14858) · [PDF](https://arxiv.org/pdf/2609.14858v2) · [Code](https://github.com/zhengkid/Dream-RSI)

作者：Zheng, Tong; Wu, Xidong; Zhang, Zheng; He, Zhankui; Zhang, Chaoyi; Coleman, Benjamin; Wei, Ruoqiao; Bai, Di; Liu, Haolin; Liu, Rui; Wang, Xue; Zhuan, Yue; Kang, Wang-Cheng; Xiang, Renkai; Huang, Heng; Cheng, Xinwu; Guo, Yunsong

出处：arXiv 2026

所读版本：2609.14858v2

所读正文署名顺序：Tong Zheng; Xidong Wu; Zheng Zhang; Zhankui He; Chaoyi Zhang; Benjamin Coleman; Ruoqiao Wei; Di Bai; Haolin Liu; Rui Liu; Xue Wang; Yue Zhuan; Wang-Cheng Kang; Renkai Xiang; Heng Huang; Xinwu Cheng; Yunsong Guo

所读版本日期：2026-10-06

first_arxiv_date: 2026-09-14; updated_date: 2026-10-06

[Body](https://arxiv.org/html/2609.14858v2)

**方法重点**：将历史发现树作为受限回放世界，离线选择探索策略代码，再部署在线积累新树；模型和评价器固定。

**机制**：将历史发现树作为受限回放世界，离线选择探索策略代码，再部署在线积累新树；模型和评价器固定。

**任务、设置与指标**：核优化、数学、Lasso、harness共9任务/4域；TB2.1每题两次执行。

**重点结果**：VGG16达到相近质量少2.43倍发现调用；TB2.1全89题分数0.7247→0.8090。

**训练与搜索预算**：每次离线比较当前策略与3个新版本；成本主口径为发现agent调用数。

**消融与控制**：科学任务固定探索对照；历史全量/当前轮对照的调用预算不同，不能仅用最终质量归因。

**持续改进对象**：探索策略代码

**内环**：固定发现agent在候选程序上搜索

**跨轮反馈与外层边界**：回放选择策略→在线采样→扩充回放世界

**反馈与评价器**：固定任务评价器；离线Pareto质量/调用目标

**比较条件与限制**：回放只能揭示已有树的结果，不能生成未记录反事实；harness未做固定策略对照，且全套TB用于搜索，不能作独立留出泛化。

**章节与结果表**：§3；§4.1—4.4；§5；附录B.2表3

## RRSI: Regularized Recursive Self-Improvement of Agent Harnesses

[Paper](https://arxiv.org/abs/2609.24972) · [PDF](https://arxiv.org/pdf/2609.24972v3) · [Code](https://github.com/google-research/rrsi)

作者：Xia, Peng; Han, Rujun; Wang, Zifeng; Chen, Yanfei; Zhuang, Yufan; Lee, Yoonho; Huang, Chengsong; Yu, Han; CuiZhu, Zhongying; Ming, Yifei; Yao, Huaxiu; Gokturk, Burak; Pfister, Tomas; Lee, Chen-Yu

出处：arXiv 2026

所读版本：2609.24972v3

所读正文署名顺序：Peng Xia; Rujun Han; Zifeng Wang; Yanfei Chen; Yufan Zhuang; Yoonho Lee; Chengsong Huang; Han Yu; Zhongying CuiZhu; Yifei Ming; Huaxiu Yao; Burak Gokturk; Tomas Pfister; Chen-Yu Lee

所读版本日期：2026-10-04

代码固定版本：be50316e1db05914068a973f322770ef08ed7ba1

first_arxiv_date: 2026-09-21; updated_date: 2026-10-04

[Body](https://arxiv.org/html/2609.24972v3)

**方法重点**：以退火编辑预算、历史证据和泄漏筛查约束harness搜索，并按噪声与费用接受修改、修剪低效组件。

**机制**：以退火编辑预算、历史证据和泄漏筛查约束harness搜索，并按噪声与费用接受修改、修剪低效组件。

**任务、设置与指标**：8基准/3域；Harvey LAB固定120 evolve、40 ID留出；另5个OOD基准。

**重点结果**：工作区OOD三基准均分39.7→43.6；非正则40.3；每trial策略token为2.42M，对非正则3.80M。

**训练与搜索预算**：相同候选预算与冻结策略；两次独立搜索，另有任务级配对bootstrap。

**消融与控制**：去掉proposal/acceptance约束均提高evolve分但降低OOD；换策略独立进化与固定产物迁移须分开。

**持续改进对象**：任务harness代码与组件

**内环**：固定提案/选择框架反复编辑

**跨轮反馈与外层边界**：历史改变提案与接受状态；不直接证明改进器自身升级

**反馈与评价器**：泄漏critic、噪声带、策略token与外部测试/模拟器

**比较条件与限制**：编辑器和规则并未自动演化为更强优化器；L0/L1/L2为离散复杂度控制类比，不是相应正则目标的严格求解。token节省不含整个进化总费用。

**实现入口范围**：进化引擎、三域适配器与评测入口；依赖外部模型/环境。

**章节与结果表**：§3—4，表1—4；附录A/B及E.2表7

## VERSE: Verified Self-Evolving Optimizer for Agent Harnesses

[Paper](https://arxiv.org/abs/2610.02616) · [PDF](https://arxiv.org/pdf/2610.02616v1) · [Code](https://github.com/wzekai/VERSE)

作者：Wang, Zekai; Ge, Yingqiang; Wang, Zekun; Wang, Hai; Xu, Yuhui; Frandsen, Joshua; Fu, Shancong; Wilson, Ashia C.; Reddy, Chandan K.

出处：arXiv 2026

所读版本：2610.02616v1

所读正文署名顺序：Zekai Wang; Yingqiang Ge; Zekun Wang; Hai Wang; Yuhui Xu; Joshua Frandsen; Shancong Fu; Ashia C. Wilson; Chandan K. Reddy

所读版本日期：2026-10-02

代码固定版本：d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9

first_arxiv_date: 2026-10-02; updated_date: 2026-10-02

[Body](https://arxiv.org/html/2610.02616v1)

**方法重点**：执行验证、失败回放和步骤扰动帮助修改任务harness，同时允许优化器修改自身提示、工具和技能。

**机制**：执行验证、失败回放和步骤扰动帮助修改任务harness，同时允许优化器修改自身提示、工具和技能。

**任务、设置与指标**：SWE-rebench训练110、验证50、ID测试108、时间/语言OOD107；avg@3为同一产物三次测试。

**重点结果**：Meta-Harness主机验证选优的ID/OOD准确率42.28/37.69，基础主机39.20/28.66。

**训练与搜索预算**：6轮、每轮3候选；Meta主机执行token550M→634M，21.6→38小时，非总算力相等。

**消融与控制**：无验证的自演化、仅验证、去自演化及组件消融；148修复伴134退化，需计新破坏。

**持续改进对象**：executor harness与optimizer harness

**内环**：草稿修复、验证、提交任务harness

**跨轮反馈与外层边界**：每轮后优化器自改；验证工具固定

**反馈与评价器**：训练执行/两次通过确认；独立验证选择与封存测试

**比较条件与限制**：每行仅一次进化run；自进化相对无自进化并非各主机均胜；验证集给文本反馈，封存测试另计。

**实现入口范围**：进化代码、配置、发布harness及结果；任务数据不再分发。

**章节与结果表**：§2.2；§3.1；§4，表1—3；附录D.3表4

## Recursive self-improvement of AI research agents

[Paper](https://arxiv.org/abs/2609.26457) · [PDF](https://arxiv.org/pdf/2609.26457v1)

作者：Srikanth, Dhruv; Zhao, Bingchen; Xu, Dixing; Wu, Yuxiang; Jiang, Zhengyao

出处：arXiv 2026

所读版本：2609.26457v1

所读正文署名顺序：Dhruv Srikanth; Bingchen Zhao; Dixing Xu; Yuxiang Wu; Zhengyao Jiang

所读版本日期：2026-09-22

first_arxiv_date: 2026-09-22; updated_date: 2026-09-22

[Body](https://arxiv.org/html/2609.26457v1)

**方法重点**：外层改写研究agent代码，内层以固定美元预算优化科研任务；私有任务成绩用于外层选优。

**机制**：外层改写研究agent代码，内层以固定美元预算优化科研任务；私有任务成绩用于外层选优。

**任务、设置与指标**：ALE10题×10seed，MLE22×3，FML18×3，Weather1×3；另38个kernel/上下文对测reward hacking。

**重点结果**：8天100节点、7次接受，选择grade0.703→0.778；外层点火对照终点0.780对0.782，未证明更强自改进器。

**训练与搜索预算**：内层预算覆盖模型token与执行成本；主轨迹外另两次完整搜索；点火对照每臂3seed/50步。

**消融与控制**：点火测试固定同一起始agent，仅改外层驱动；作者明确结论不足，不应宣传递归加速已成立。

**持续改进对象**：科研agent搜索/记忆/上下文代码

**内环**：候选agent优化任务程序

**跨轮反馈与外层边界**：外层改写并按私有分数保留；升级外层另做点火测试

**反馈与评价器**：内层公开反馈/外层私有grade分离，外部未选优基准另测

**比较条件与限制**：外层默认仍由人工设计agent驱动；外部泛化非处处单调；reward hacking55%→32%是特定协议且不能定位到某次修改。

**章节与结果表**：§2.1—2.2；§3.1—3.6，图2—7

## Recursive Self-Improvement through Multi-Agent Self-Supervision

[Paper](https://arxiv.org/abs/2610.12176) · [PDF](https://arxiv.org/pdf/2610.12176v1) · [Code](https://github.com/SakanaAI/mass)

作者：Lee, Hyunin; Xu, Jinglue; Seely, Jeffrey; Lee, Donghyun; Sojoudi, Somayeh; Zaharia, Matei; Tang, Yujin

出处：arXiv 2026

所读版本：2610.12176v1

所读正文署名顺序：Hyunin Lee; Jinglue Xu; Jeffrey Seely; Donghyun Lee; Somayeh Sojoudi; Matei Zaharia; Yujin Tang

所读版本日期：2026-10-08

first_arxiv_date: 2026-10-08; updated_date: 2026-10-08

[Body](https://arxiv.org/html/2610.12176v1)

**方法重点**：同一模型搜索、执行并自评多agent工作流，再SFT吸收轨迹；新权重用于下一代全部角色。

**机制**：同一模型搜索、执行并自评多agent工作流，再SFT吸收轨迹；新权重用于下一代全部角色。

**任务、设置与指标**：12合成研究题按9/3分，最终8题收集119轨迹、17.2M监督token；6个公开基准。

**重点结果**：两代后ScienceAgentBench28.8→31.7；同时Terminal37.5→35.2、SWE62.6→61.1，不能称全任务持续增益。

**训练与搜索预算**：首轮6×H100约19小时仅SFT；processed监督token效率排除搜索、采样、验证等。

**消融与控制**：工作流/执行/评价角色替换和信息流消融；训练token插值比较不是准确同预算训练的实测。

**持续改进对象**：工作流与执行/优化/评价共用模型权重

**内环**：搜索工作流、选择轨迹、LoRA SFT

**跨轮反馈与外层边界**：新模型接任三角色再搜索/训练

**反馈与评价器**：循环内同源比较；GPT/Claude外部评测排除tie

**比较条件与限制**：只有两轮；与强模型judge的一致率0.73→0.93不是客观正确率；算法内同源自评，外部judge仅评测。

**章节与结果表**：§3—5，图3；附录B.2/C.5/D.2

## Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement

[Paper](https://arxiv.org/abs/2609.36675) · [PDF](https://arxiv.org/pdf/2609.36675v2) · [Code](https://github.com/evolvent-ai/Godel-Forest)

作者：Zhao, Ziqi; Meng, Fanqing; Lu, Haocheng; Du, Lingxiao; Chen, Qiguang; Hu, Mengkang; Wu, Xiao-Ming

出处：arXiv 2026

所读版本：2609.36675v2

所读正文署名顺序：Ziqi Zhao; Fanqing Meng; Haocheng Lu; Lingxiao Du; Qiguang Chen; Mengkang Hu; Xiao-ming Wu

所读版本日期：2026-10-13

代码固定版本：5b56375068f01f97c865021649e506f2307cf47d

first_arxiv_date: 2026-09-29; updated_date: 2026-10-13

[Body](https://arxiv.org/html/2609.36675v2)

**方法重点**：持久数据策略搜索树共享精炼成功/失败经验，各候选由相同基座重新训练，兼顾搜索深度与广度。

**机制**：持久数据策略搜索树共享精炼成功/失败经验，各候选由相同基座重新训练，兼顾搜索深度与广度。

**任务、设置与指标**：RSIBench-Data六基准；目标Qwen3.5-35B-A3B-Base、LoRA SFT，固定外部rollout生成器。

**重点结果**：六任务平均绝对增10.70pp；SWE54对独立三worker47；不是相对提高10.70%。

**训练与搜索预算**：全forest16小时/$500 Tinker上限；主SWE训练/推理费用239.67对181.70，不能称全面省成本。

**消融与控制**：K=1/2/3/4与三独立树；记忆/leaderboard联合变化，不能隔离每种共享信息的贡献。

**持续改进对象**：数据生成/训练程序与共享经验

**内环**：从固定基座训练并反馈候选

**跨轮反馈与外层边界**：历史模型结果影响后续数据策略；worker模型固定

**反馈与评价器**：诊断子集门控与同任务official复核

**比较条件与限制**：选择与official评估共享任务ID，作者明确非独立任务留出；权重每候选重置，不是逐代权重累积。4worker持平54且成本增加。

**实现入口范围**：多树管理、共享经验、训练评估适配；需外部RSIBench-Data/Tinker。

**章节与结果表**：§3.1—3.3；§4.1—4.5，表1/图2—4

## Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization

[Paper](https://arxiv.org/abs/2610.35434) · [PDF](https://arxiv.org/pdf/2610.35434v1) · [Project](https://github.com/taowangcheng/Skill-Infinity)

作者：Tao, Wangcheng; Yan, Zhanglu; Wu, Han; Wong, Weng-Fai

出处：arXiv 2026

所读版本：2610.35434v1

所读正文题名：Skill∞: Recursive Self-Improvement for Agent Skill Optimization

所读正文署名顺序：Wangcheng Tao; Zhanglu Yan; Han Wu; Weng-Fai Wong

所读版本日期：2026-10-26

正文印刷日期标记：actual_read_revision_watermark: 26 Oct 2026

first_arxiv_date: 2026-10-26; updated_date: 2026-10-26

[Body](https://arxiv.org/html/2610.35434v1)

**方法重点**：把技能优化程序写为可改meta-skill，用技能优化任务的收益评价它，再跨任务复用；评分器不可改。

**机制**：把技能优化程序写为可改meta-skill，用技能优化任务的收益评价它，再跨任务复用；评分器不可改。

**任务、设置与指标**：SkillsBench83题/8域；KernelBench3个level3任务，正确性加权速度比。

**重点结果**：83题avg@5通过率60.7，对人写56.4、固定seed meta-skill55.9；部分领域仍退化。

**训练与搜索预算**：任务技能最多4候选；meta最多4候选、内层2；每技能8.74M输入/66.3k输出，meta开销摊销另加。

**消融与控制**：固定seed meta-skill对照；类A无技能95.2对完整90.9，强总体均分不消除局部负迁移。

**持续改进对象**：任务技能与优化meta-skill包

**内环**：按照meta-skill诊断、生成、评审候选

**跨轮反馈与外层边界**：同程序优化自身meta-skill后用于新任务

**反馈与评价器**：自动任务奖励、隔离review，评分不可编辑

**比较条件与限制**：预算扩展仅选定子集；独立review是上下文隔离，非保证正确；可靠自动奖励与长指令遵循是前提。作者仓库仅介绍页，尚无实现。

**章节与结果表**：§3.2—3.5；§4；Limitations；附录B/E

## Self-Play Pretraining with Zero Data

[Paper](https://arxiv.org/abs/2609.30063) · [PDF](https://arxiv.org/pdf/2609.30063v1)

作者：Cowsik, Aditya; Dolev, Kfir; Li, Michael Y.; De Luca, G. Bruno; Cohen, Nourya; Goodman, Noah D.; Levine, Yoav

出处：arXiv 2026

所读版本：2609.30063v1

所读正文署名顺序：Aditya Cowsik; Kfir Dolev; Michael Y. Li; G. Bruno De Luca; Nourya Cohen; Noah D. Goodman; Yoav Levine

所读版本日期：2026-09-24

first_arxiv_date: 2026-09-24; updated_date: 2026-09-24

[Body](https://arxiv.org/html/2609.30063v1)

**方法重点**：两个独立参数、随机初始化的Transformer分别生成可执行程序和学习其输出字节；用学习梯度与历史参数变化的对齐奖励改进生成课程。

**机制**：两个独立参数、随机初始化的Transformer分别生成可执行程序和学习其输出字节；用学习梯度与历史参数变化的对齐奖励改进生成课程。

**任务、设置与指标**：字节级自然文本、图像、音频/音乐、DNA、Metamath和C代码，BPB；6类ICL任务，非LLM问答成功率。

**重点结果**：1M学习器在16个生成器快照构建的数据上训练，4seed集成的文本/音频/图像BPB随生成器训练改善；ICL反转、栈、关联检索接近100%。

**训练与搜索预算**：上下文4096，固定训练上限34.36B token；自然数据热启动比较不计此前自博弈费用。

**消融与控制**：固定通用程序先验、PCFG、生成器时间快照和reward比较；缩放律不是开放环境任务能力证明。

**持续改进对象**：生成器/学习器权重及程序输出课程

**内环**：程序执行产生字节；生成器RL、学习器next-token训练

**跨轮反馈与外层边界**：学习器变化指导后续生成；不是单个预训练LLM兼任环境与agent

**反馈与评价器**：梯度对齐奖励；自然验证集仅选择超参

**比较条件与限制**：自然数据不参与梯度，但DCLM/DNA验证损失参与调参，不能称完全未接触自然数据；不提供事实知识，PCFG在文本/代码可更强。

**章节与结果表**：§2—3、§6；附录A.2

## ReSAIL: Mitigating Collapse in Iterative Agent Self-Distillation

[Paper](https://arxiv.org/abs/2609.39306) · [PDF](https://arxiv.org/pdf/2609.39306v1)

作者：Jin, Shengjie; Xu, Hengbo; Sun, Zelong; Guo, YuJie; Lu, Zhiwu

出处：arXiv 2026

所读版本：2609.39306v1

所读正文署名顺序：Shengjie Jin; Hengbo Xu; Zelong Sun; YuJie Guo; Zhiwu Lu

所读版本日期：2026-09-30

first_arxiv_date: 2026-09-30; updated_date: 2026-09-30

[Body](https://arxiv.org/html/2609.39306v1)

**方法重点**：按有无特权信息的预测JSD选步骤，按轨迹均衡损失，并以学生到冻结教师的特权视图KL保留下一代教师能力。

**机制**：按有无特权信息的预测JSD选步骤，按轨迹均衡损失，并以学生到冻结教师的特权视图KL保留下一代教师能力。

**任务、设置与指标**：ALFWorld ID/OOD、TextCraft；4B/8B；三解码seed的均值/SD；AITZ仅单轮离线筛选实验。

**重点结果**：Qwen3-4B/OEL第三轮ALFWorld OOD38.5→67.2；OEL+ReSAIL三轮57.3→63.5→67.2。

**训练与搜索预算**：文本3cycle×30更新；首轮ALF训练循环OEL4.33、完整5.32 GPU-hour，未含全部部署周期。

**消融与控制**：SGS/TLB/PR及普通视图KL对照；单选SGS首轮高但第三轮下降，保留教师视图有跨轮价值。

**持续改进对象**：学生权重与下一轮教师特权行为

**内环**：固定离线轨迹上的选择蒸馏和特权保留

**跨轮反馈与外层边界**：学生晋升下轮教师，重新采样轨迹；优化规则固定

**反馈与评价器**：教师有/无PI分布；部署无PI；环境成功另测

**比较条件与限制**：三次解码非三独立训练；AITZ未测完整多轮ReSAIL；top-k选择之外PR仍覆盖全部合格步骤，不代表按保留比例同比省训练。

**章节与结果表**：§3—4，表1—3；附录C.3/D.1

## Evo-Harness: Context-to-Harness Skill Compilation for Self-Evolving Agents

[Paper](https://aclanthology.org/2026.emnlp-main.969/) · [PDF](https://aclanthology.org/2026.emnlp-main.969.pdf) · [Project](https://github.com/A-EVO-Lab/a-evolve/tree/release/evo-harness)

作者：Tianxin Wei; Zhan Shi; Minhua Lin; Bing He; Zewen Liu; Yisi Sang; Yuanchen Bei; Xuying Ning; Jiaru Zou; Ting-Wei Li; Xiao Lin; Yanjun Zhao; Chi Wang; Benoit Dumoulin; Dakuo Wang; Jingrui He; Hanqing Lu

出处：EMNLP 2026 Main

所读版本：EMNLP2026 official PDF

所读正文署名顺序：Tianxin Wei; Zhan Shi; Minhua Lin; Bing He; Zewen Liu; Yisi Sang; Yuanchen Bei; Xuying Ning; Jiaru Zou; Ting-Wei Li; Xiao Lin; Yanjun Zhao; Chi Wang; Benoit Dumoulin; Dakuo Wang; Jingrui He; Hanqing Lu

正式元数据署名顺序：Tianxin Wei; Zhan Shi; Minhua Lin; Bing He; Zewen Liu; Yisi Sang; Yuanchen Bei; Xuying Ning; Jiaru Zou; Ting-Wei Li; Xiao Lin; Yanjun Zhao; Chi Wang; Benoit Dumoulin; Dakuo Wang; Jingrui He; Hanqing Lu

所读版本日期：未知

updated_date: 2026-10; formal_publication_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.969.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.969/)

**方法重点**：冻结求解器，从单次失败上下文反思出候选，批次后ADD/MERGE/REVISE/SKIP编译为跨任务及主题指导。

**机制**：冻结求解器，从单次失败上下文反思出候选，批次后ADD/MERGE/REVISE/SKIP编译为跨任务及主题指导。

**任务、设置与指标**：CL1899、终端89、SWE-Lite300、tau165、WebArena80；主表在线任务流，另有训练库跨模型转移。

**重点结果**：Opus4.6终端成功率62.92→73.03；CL29.54→34.02；跨终端→SWE冻结通用技能仅63.67→64.67。

**训练与搜索预算**：默认batch16；通用技能最多5、每主题最多5；检索模型Sonnet4.5；未提供完整系统成本对照。

**消融与控制**：通用/主题/无提案、外部/自评反馈、静态指导、顺序种子与冻结迁移；在线更新结果不能混作冻结留出泛化。

**持续改进对象**：自然语言指导harness库

**内环**：冻结solver执行任务并反思失败

**跨轮反馈与外层边界**：固定evolver在批次间整理指导；未显示优化器自改

**反馈与评价器**：执行测试、状态验证或rubric诊断；自评对照

**比较条件与限制**：产物是自然语言指导，非已验证可执行代码技能；自评反馈低于不演化；Sonnet求解器同/跨演化55.3/55.7低于58.0基线。

**章节与结果表**：§3—4，表1/4、图5/6；Limitations；附录A/F.1

## EVISKILL: Grounding Skill Evolution in Replayable Evidence

[Paper](https://arxiv.org/abs/2610.05030) · [PDF](https://arxiv.org/pdf/2610.05030v1) · [Code](https://github.com/Zhouyaner/eviskill)

作者：Zhou, Yan; Wang, Yili; Dai, Yiwei; Zhang, Qinggang; Wang, Xin

出处：arXiv 2026

所读版本：2610.05030v1

所读正文署名顺序：Yan Zhou; Yili Wang; Yiwei Dai; Qinggang Zhang; Xin Wang

所读版本日期：2026-10-04

first_arxiv_date: 2026-10-04; updated_date: 2026-10-04

[Body](https://arxiv.org/html/2610.05030v1)

**方法重点**：保存编辑与触发区间的证据卡，局部重放检查行为；全局拒绝后暂存局部支持修改，继续用新证据修订。

**机制**：保存编辑与触发区间的证据卡，局部重放检查行为；全局拒绝后暂存局部支持修改，继续用新证据修订。

**任务、设置与指标**：训练/验证/测试分开；ALF134、App168、Science211测试；6个执行模型、4epoch。

**重点结果**：GPT5.4 ScienceWorld52.13→76.78；Qwen9B AppWorld43.45，低于SkillOpt47.62，非所有设置最优。

**训练与搜索预算**：每编辑最多3触发段；工作账本16临时编辑；局部回放步数减少66.18%不包含复制前缀/全部调用成本。

**消融与控制**：去回放/去跨轮传播消融；96个暂存修改72.9%后续晋升，是条件子集，非所有编辑成功率。

**持续改进对象**：工作技能、已验证技能、临时编辑与证据池

**内环**：证据支撑编辑→局部重放→修订整合

**跨轮反馈与外层边界**：验证门控永久入库；拒绝后局部支持暂存并跨轮再查

**反馈与评价器**：GPT5.5局部判定与独立任务验证；封存测试固定

**比较条件与限制**：局部accept只表示该区间支持，永久采纳仍须全局验证；暂存修改会参与下轮训练行为，不等已验证稳定技能。

**章节与结果表**：§3—4，表1；附录C.5/F.2

## SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale

[Paper](https://arxiv.org/abs/2609.08228) · [PDF](https://arxiv.org/pdf/2609.08228v2)

作者：Fu, Dawei; Jiang, Cheng; Qian, Sitian; Wang, Huainan; Hao, Zhongkai

出处：arXiv 2026

所读版本：2609.08228v2

所读正文题名：SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale

所读正文署名顺序：Dawei Fu; Cheng Jiang; Sitian Qian; Huainan Wang; Zhongkai Hao

所读版本日期：2026-10-01

正文印刷日期标记：actual_read_revision_watermark: 1 Oct 2026

first_arxiv_date: 2026-09-08; updated_date: 2026-10-01

[Body](https://arxiv.org/html/2609.08228v2)

**方法重点**：离线从执行轨迹更新技能图拓扑、入边权重与图内检索描述，源技能包和检索算法保持固定。

**机制**：离线从执行轨迹更新技能图拓扑、入边权重与图内检索描述，源技能包和检索算法保持固定。

**任务、设置与指标**：SkillsBench87×2尝试；50/37留出；ALF valid_seen140×2；局部单元测试比例奖励非上游全通过二值成功。

**重点结果**：37留出题平均奖励GoS52.9→58.3；全87题第1/2/3轮59.4/59.8/54.0，重复演化并非持续提高。

**训练与搜索预算**：复用已有轨迹、更新后再评；报告每attempt输入token/agent时间，非全维护费用；基础设施失败排除分母。

**消融与控制**：三更新的八组合从相同semantic-only冷启图开始，不能当原typed GoS逐项消融。

**持续改进对象**：检索图边、权重和图内描述

**内环**：固定skill与执行器产生使用/奖励日志

**跨轮反馈与外层边界**：离线更新后再部署；规则固定，不即时在线自改

**反馈与评价器**：任务奖励与使用轨迹；描述按离线检索排名选

**比较条件与限制**：实际使用/同用为观察关联，非逐技能因果信用；多轮更密图可退化；主表重测产生经验的任务，留出结果需分开。

**章节与结果表**：§3—4，表2—5；附录C/D

## RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement

[Paper](https://arxiv.org/abs/2609.35561) · [PDF](https://arxiv.org/pdf/2609.35561v2) · [Code](https://github.com/DorothyDUUU/RSI-Master)

作者：Du, Yaxin; Yang, Xiyuan; Zhou, Zhifan; Ge, Yujie; Wang, Cheng; Wang, Jiajun; Chen, Sijie; Liu, Zehui; Zhang, Yuxin; Gu, Weicheng; Zhang, Julian; Lei, Zixing; Chen, Siheng

出处：arXiv 2026

所读版本：2609.35561v2

所读正文题名：RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement

所读正文署名顺序：Yaxin Du; Xiyuan Yang; Zhifan Zhou; Yujie Ge; Cheng Wang; Jiajun Wang; Sijie Chen; Zehui Liu; Yuxin Zhang; Weicheng Gu; Julian Zhang; Zixing Lei; Siheng Chen

所读版本日期：2026-09-30

正文印刷日期标记：actual_read_revision_watermark: 30 Sep 2026

first_arxiv_date: 2026-09-28; updated_date: 2026-09-30

[Body](https://arxiv.org/html/2609.35561v2)

**方法重点**：Experiment OS约束实验动作并保留checkpoint谱系，Main/Worker/Reviewer研究DAG根据证据分支和重定向训练探索。

**机制**：Experiment OS约束实验动作并保留checkpoint谱系，Main/Worker/Reviewer研究DAG根据证据分支和重定向训练探索。

**任务、设置与指标**：Qwen3-4B与35B-A3B；七任务宏平均，另任务专属跨域训练；hacking为提交中违规比例。

**重点结果**：PostTrainBench七任务均分Base28.06→54.49，KimiSwarm46.53；仍低于Instruct66.47。

**训练与搜索预算**：每研究run12小时；4B一H100、35B八H20，外部API限速2M token/分钟；同墙钟不等同总费用。

**消融与控制**：去ExpOS/并行Worker/Reviewer；外部harness加ExpOS；6至12小时改善本身不足证明消除lock-in。

**持续改进对象**：目标模型参数与数据/训练实验方向

**内环**：Worker执行数据构造、训练、评价；Reviewer审查

**跨轮反馈与外层边界**：实验图和研究DAG保留证据供固定agent重定向

**反馈与评价器**：固定保护评估；Worker看汇总，Reviewer按权限查证

**比较条件与限制**：新领域分别重新训练，不是一个冻结checkpoint跨域；0%hacking限于该检查协议。人工干预续跑的提升须单列。

**章节与结果表**：§2—3，表2—4；附录A.1/C/E

## MESH-Harness: Self-Improving Agent Harnesses via Bandit-Guided Compositional Evolution

[Paper](https://arxiv.org/abs/2610.05300) · [PDF](https://arxiv.org/pdf/2610.05300v1)

作者：Shang, Zhiwei; Huo, Yu; Gong, Mingrong; Yan, An; Qu, Zikun; Dong, Junhao; Low, Bryan Kian Hsiang; Wu, Chenglin; Dai, Zhongxiang

出处：arXiv 2026

所读版本：2610.05300v1

所读正文署名顺序：Zhiwei Shang; Yu Huo; Mingrong Gong; An Yan; Zikun Qu; Junhao Dong; Bryan Kian Hsiang Low; Chenglin Wu; Zhongxiang Dai

所读版本日期：2026-10-04

first_arxiv_date: 2026-10-04; updated_date: 2026-10-04

[Body](https://arxiv.org/html/2610.05300v1)

**方法重点**：按固定功能槽组合模块，用共享线性bandit与协方差指导整配置选择，执行轨迹驱动模块池刷新。

**机制**：按固定功能槽组合模块，用共享线性bandit与协方差指导整配置选择，执行轨迹驱动模块池刷新。

**任务、设置与指标**：三文本集宏平均、数学实例池化pass@1、LCB cap8解题率、ScienceWorld平均进度；冻结产物三测试run。

**重点结果**：40候选下文本56.33对50.63、数学53.21对46.20；搜索加测试总费用166.61对195.05美元。

**训练与搜索预算**：每槽10候选、共40完整评价；每5评价刷新两槽；测试专属成本另报，现成harness续改额外20不混主对照。

**消融与控制**：随机选择、去UCB、去刷新/历史轨迹；固定harness换执行模型；bandit统计更新不等优化程序自身变强。

**持续改进对象**：固定槽的模块实现池及组合

**内环**：整harness验证更新bandit与模块

**跨轮反馈与外层边界**：历史轨迹变异模块；不修改既定优化流程

**反馈与评价器**：验证集选优，固定后独立测试；完整配置端到端分数

**比较条件与限制**：不同方法初始产物不同，不能把起终点增益当共同初始化；文本症状任务83.0低于对照84.9。优化器规则及槽结构固定。

**章节与结果表**：§4—5，表1/4—8；附录C.1/C.4/C.5

## Learning from Research: Toward Lifelong Agent Harness Evolution

[Paper](https://arxiv.org/abs/2609.40169) · [PDF](https://arxiv.org/pdf/2609.40169v1) · [Code](https://github.com/UCSB-NLP-Chang/ScholarEvolve)

作者：Yang, Jingbo; Lai, Kwei-Herng; Wang, Xiaowen; Harari, Yaar; Gabrilovich, Evgeniy; Chang, Shiyu

出处：arXiv 2026

所读版本：2609.40169v1

所读正文署名顺序：Jingbo Yang; Kwei-Herng Lai; Xiaowen Wang; Yaar Harari; Evgeniy Gabrilovich; Shiyu Chang

所读版本日期：2026-09-30

first_arxiv_date: 2026-09-30; updated_date: 2026-09-30

[Body](https://arxiv.org/html/2609.40169v1)

**方法重点**：从失败提炼能力缺口，按论文机制主题探索五模块变异，并以完整程序验证模块交叉组合。

**机制**：从失败提炼能力缺口，按论文机制主题探索五模块变异，并以完整程序验证模块交叉组合。

**任务、设置与指标**：App经验90/验证57/测试Normal168+Challenge417；Telecom经验250/验证74/测试40；TGC/SGC及pass^k。

**重点结果**：Qwen AppWorld Normal TGC69.0→81.4；三论文窗口另实验末代81.55/SGC66.67，不混主表69.0的SGC结果。

**训练与搜索预算**：相同分配rollout预算；论文获取/读文献/实现费用未完整对等。三窗口固定基座和历史，不是实时部署长年验证。

**消融与控制**：主题→模块→文献指导累计消融；组合可能改变单模块排名；后续窗口来自当前索引重建，非历史快照严格模拟。

**持续改进对象**：五个任务harness模块及组合

**内环**：读取论文→生成模块实现→交叉验证

**跨轮反馈与外层边界**：固定backbone下让新文献驱动后续harness代际更新

**反馈与评价器**：经验/验证/测试互斥，所有搜索冻结后测试

**比较条件与限制**：pass^k要求全部k次成功，不是至少一次成功的pass@k；消融为累计移除，差值非完全独立效应；仍存在57/106题退化。

**章节与结果表**：§3—4，表1—4；附录A.1/A.2

## EvolveMAS: A Unified Self-Evolution Framework for Decentralized Multi-Agent Systems

[Paper](https://arxiv.org/abs/2610.34450) · [PDF](https://arxiv.org/pdf/2610.34450v2) · [Code](https://github.com/WuYalun/EvolveMAS)

作者：Wu, Yalun; Ma, Qiwei; Xu, Bingbing; Zhang, Dan; Bai, Long; Wang, Boyang; Li, Jiatong; Lv, Zheqi; Yuan, Shaozu; Wang, Peiying; Wang, Jiawei; Zhang, An; Chua, Tat-Seng

出处：arXiv 2026

所读版本：2610.34450v2

所读正文署名顺序：Yalun Wu; Qiwei Ma; Bingbing Xu; Dan Zhang; Long Bai; Boyang Wang; Jiatong Li; Zheqi Lv; Shaozu Yuan; Peiying Wang; Jiawei Wang; An Zhang; Tat-Seng Chua

所读版本日期：2026-11-24

代码固定版本：a7fcf4e527d1937f34b354531e3a24022366c7ae

first_arxiv_date: 2026-10-25; updated_date: 2026-11-24

[Body](https://arxiv.org/html/2610.34450v2)

**方法重点**：每个主agent配独立MemoryAgent，回合内更新结构记忆，回合后按任务结果提炼交互策略与伙伴画像，模型不训练。

**机制**：每个主agent配独立MemoryAgent，回合内更新结构记忆，回合后按任务结果提炼交互策略与伙伴画像，模型不训练。

**任务、设置与指标**：BBH、HumanEval、SOTOPIA、Deliberation及Werewolf；异构团队；Deliberation消融每格一次50会话。

**重点结果**：六个百分比缩放指标均分77.2，对Self-Memory69.5；谈判一致同意率完整86%，无跨回合知识74%。

**训练与搜索预算**：每agent额外MemoryAgent调用；上下文占用与单回合费用分析不能代替所有基线同总预算控制。

**消融与控制**：记忆治理×跨回合知识2×2设计；平均边际效应受同一会话流和重复伙伴限制。

**持续改进对象**：外部结构记忆、交互策略与伙伴画像

**内环**：回合内观察→MemoryAgent→主agent行动

**跨轮反馈与外层边界**：回合结果支持跨回合知识整理；整理协议保持固定

**反馈与评价器**：任务原生结果；各agent只读自身局部证据

**比较条件与限制**：狼人村民胜率与狼方欺骗成功率是两目标，不能按同一方向混读；归一化均分跨异质任务仅作描述，累计曲线不是独立新任务迁移。

**实现入口范围**：最小host-agnostic MemoryAgent插件及轻量benchmark适配；完整宿主路由/评价依赖外部集成。

**章节与结果表**：§3—4，表1、图4/5；附录A/E

## Inherit-MAS: Test-Time Evolution of Multi-Agent Systems through Workflow and Execution Inheritance

[Paper](https://arxiv.org/abs/2610.02396) · [PDF](https://arxiv.org/pdf/2610.02396v1) · [Code](https://github.com/CrazyMint/Inherit-MAS)

作者：Wei, Songtao; Li, Yi; Guo, Zhichun; Li, Bingzhe

出处：arXiv 2026

所读版本：2610.02396v1

所读正文题名：Inherit-MAS: Test-Time Evolution of Multi-Agent Systems through Workflow and Execution Inheritance

所读正文署名顺序：Songtao Wei; Yi Li; Zhichun Guo; Bingzhe Li

所读版本日期：2026-10-01

正文印刷日期标记：actual_read_revision_watermark: 1 Oct 2026

代码固定版本：25f9347baf0e828590bddaa323671de0729f801d

first_arxiv_date: 2026-10-01; updated_date: 2026-10-01

[Body](https://arxiv.org/html/2610.02396v1)

**方法重点**：继承最近完成工作流的有用节点，对保留图应用一次合法编辑；仅完整请求和执行上下文精确匹配时复用只读节点结果。

**机制**：继承最近完成工作流的有用节点，对保留图应用一次合法编辑；仅完整请求和执行上下文精确匹配时复用只读节点结果。

**任务、设置与指标**：WorkBench130任务、Hotpot300题；同官方最终状态/joint F1；无效尝试和失败留分母。

**重点结果**：GPT worker WorkBench55.4对Single ReAct41.5；Hotpot joint F1为49.7对46.0。Qwen工作区46.2仅持平单agent。

**训练与搜索预算**：初始+4候选；复用省worker token29.1%/34.6%，总token仅省5.3%/18.1%；跨方法检索预算不同。

**消融与控制**：关闭继承作独立整流程重跑；结构合法只保证接口，不保证行为改进；排名误差与修改收益需分开。

**持续改进对象**：任务局部MAS工作流与精确请求结果库

**内环**：judge诊断→保留/剪枝→编辑→执行与排名

**跨轮反馈与外层边界**：同任务候选继承；无跨任务持久改进器自改证据

**反馈与评价器**：GPT5.4mini过程judge，无标准答案；官方指标仅离线评分

**比较条件与限制**：语义相似不是缓存凭据；状态写操作始终现场执行。单次合法edit限制不含此前多节点剪枝；独立提示judge不等独立模型/客观真值。

**实现入口范围**：工作流控制器、精确请求结果复用、WorkBench/Hotpot插件及适配基线；数据按原许可另配。

**章节与结果表**：§4—5，表1/2；附录B.3/E/F

## Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction

[Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439v1)

作者：Wang, Yunzhe; Unal, Mesut Erhan; Zhang, Sheng; Ghadar, Shabnam; Tang, Peng

出处：arXiv 2026

所读版本：2611.10439v1

所读正文题名：Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction

所读正文署名顺序：Yunzhe Wang; Mesut Erhan Unal; Sheng Zhang; Shabnam Ghadar; Peng Tang

所读版本日期：2026-11-07

正文印刷日期标记：actual_read_revision_watermark: 7 Nov 2026

first_arxiv_date: 2026-11-07; updated_date: 2026-11-07

[Body](https://arxiv.org/html/2611.10439v1)

**方法重点**：按PAIR/USER/AGENT/GLOBAL受众范围存取可复用与受保护经验，并做重新定域、合并和周期审查。

**机制**：按PAIR/USER/AGENT/GLOBAL受众范围存取可复用与受保护经验，并做重新定域、合并和周期审查。

**任务、设置与指标**：CrossLearnBench：5合成用户×7harness，171尝试/轮×3、3运行；随机8轮两种子，另20题/140尝试留出。

**重点结果**：40k字符/范围设置演化增16.3pp，留出pass75.4对空库63.6；10k设置71.6，不能混为同预算结果。

**训练与搜索预算**：40k设置上下文61.4k字符，留出费用81美元；空库45美元；预算是字符非token。

**消融与控制**：四受众scope删除、受保护流、审查、随机首遇和冻结留出；领域邻近经验共享，不证明优化器本身递归变强。

**持续改进对象**：分受众外部经验及受保护事实

**内环**：执行轨迹→受众分域写入→检索

**跨轮反馈与外层边界**：跨用户/agent共享经验，固定写入审查程序

**反馈与评价器**：下游任务判分、偏好评分与禁区事实探针分别测

**比较条件与限制**：主三轮含重复任务；私密事实植入和偏好泄漏为不同分母；合成用户/单种子规模分析不代表任意人群隐私。

**章节与结果表**：§3—5.3，表2—4；Limitations；附录G

## SelfSearch: Reward-Free Search for Self-Improving Agents

[Paper](https://arxiv.org/abs/2609.37968) · [PDF](https://arxiv.org/pdf/2609.37968v2)

作者：Yang, Jungwoo; Kong, Injin; Jo, Yohan

出处：arXiv 2026

所读版本：2609.37968v2

所读正文题名：SELFSEARCH: REWARD-FREE SEARCH FOR SELF-IMPROVING AGENTS

所读正文署名顺序：Jungwoo Yang; Injin Kong; Yohan Jo

所读版本日期：2026-09-30

正文印刷日期标记：actual_read_revision_watermark: 30 Sep 2026

first_arxiv_date: 2026-09-29; updated_date: 2026-09-30

[Body](https://arxiv.org/html/2609.37968v2)

**方法重点**：agent读先前自修改记录，改自身仓库后由后代执行下一次修改；两条定性方向谱系共享上一代记录，搜索不访问下游基准。

**机制**：agent读先前自修改记录，改自身仓库后由后代执行下一次修改；两条定性方向谱系共享上一代记录，搜索不访问下游基准。

**任务、设置与指标**：SWE120、Multilingual60、Terminal89；比较有评估搜索时SWE去10开发题后为110。

**重点结果**：GPT终端capability43.8→55.1，自适应44.9；DeepSeek两谱系SWE81.7→86.7；种群平均非逐个都胜。

**训练与搜索预算**：10代、2谱系；GPT两谱系搜索6.52美元、DeepSeek4.03；部署表成本排除搜索。

**消融与控制**：无记录与固定初始改进器对照；冻结最终代后评测，不用基准分数挑checkpoint；跨模型固定代码迁移。

**持续改进对象**：agent仓库的提示、工具和执行程序

**内环**：自检与编辑生成后代

**跨轮反馈与外层边界**：后代成为下一轮改进器；外部runtime和模型固定

**反馈与评价器**：定性方向/工具结果，无下游任务或分数进入搜索

**比较条件与限制**：reward-free仅指无下游分数，仍有工具错误/局部检查反馈；两谱系不是多次独立搜索。82%终端采用更强推理与预算，不能混主表。 DeepSeek capability多语68.3→66.7，有负迁移。

**章节与结果表**：§2—4.1，表1—4；§6；附录C.3/C.4

## Harness^2: Recursive Agent Harnessing for an Open World

[Paper](https://arxiv.org/abs/2610.14224) · [PDF](https://arxiv.org/pdf/2610.14224v1) · [Code](https://github.com/google-research/harness2)

作者：Xu, Ruiyao; Chen, Yanfei; CuiZhu, Zhongying; Mishra, Bhavana Dalvi; Ming, Yifei; Yu, Han; Han, Rujun; Lee, Chen-Yu; Pfister, Tomas

出处：arXiv 2026

所读版本：2610.14224v1

所读正文署名顺序：Ruiyao Xu; Yanfei Chen; Zhongying CuiZhu; Bhavana Dalvi Mishra; Yifei Ming; Han Yu; Rujun Han; Chen-Yu Lee; Tomas Pfister

所读版本日期：2026-10-09

代码固定版本：6868817518876de8fd170c6a8354daca273b6191

first_arxiv_date: 2026-10-09; updated_date: 2026-10-09

[Body](https://arxiv.org/html/2610.14224v1)

**方法重点**：任务内Propose–Probe–Compose对比harness执行，任务后保留采纳代码及改进经验，指导下一任务的提案与组合。

**机制**：任务内Propose–Probe–Compose对比harness执行，任务后保留采纳代码及改进经验，指导下一任务的提案与组合。

**任务、设置与指标**：WorkBuddy三域宏平均、JobBench分数、LAB逐criterion Partial；3次打乱顺序运行。

**重点结果**：Gemini/OpenCode WorkBuddy72.4→77.5，k5再加3.3；去library为74.4，library不等全部系统增量。

**训练与搜索预算**：主k1、扩展k5；全提交前token含改进及执行；#Steps只衡量执行步数，不能代替总费用。

**消融与控制**：无library/不分scope/不组合；并行k是宽度、实现仅一次population更新，不是k代深度。

**持续改进对象**：执行harness与改进library

**内环**：同题提出不变/领域修改、探测并组合

**跨轮反馈与外层边界**：每题后更新代码/经验库；下一题从同一base开始选择性复用

**反馈与评价器**：无真值反馈，行为对照与agent选择；最终benchmark另测

**比较条件与限制**：行为对比不核准任务正确性；stage指令/决策规则固定，改的是library。排除该任务entry的回溯复用仍含后来的经验，非在线因果检验。

**实现入口范围**：递归提案/探测/组合与改进library管理、benchmark入口；依赖外部执行模型与环境。

**章节与结果表**：§2—4，表1—3；附录D.2/E.2/F

## MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution

[Paper](https://arxiv.org/abs/2609.38349) · [PDF](https://arxiv.org/pdf/2609.38349v1)

作者：Jana, Prithwish; Goswami, Mononito; Liu, Hao; Li, Xinyu; Huang, Langlin; Huang, Zhehui; Huang, Zhishen; Blöbaum, Patrick; Deoras, Anoop; Jain, Purak; Kanakaris, Nikos; Genc, Sahika

出处：arXiv 2026

所读版本：2609.38349v1

所读正文题名：MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution

所读正文署名顺序：Prithwish Jana; Mononito Goswami; Hao Liu; Xinyu Li; Langlin Huang; Zhehui Huang; Zhishen Huang; Patrick Blöbaum; Anoop Deoras; Purak Jain; Nikos Kanakaris; Sahika Genc

所读版本日期：2026-09-29

正文印刷日期标记：actual_read_revision_watermark: 29 Sep 2026

first_arxiv_date: 2026-09-29; updated_date: 2026-09-29

[Body](https://arxiv.org/html/2609.38349v1)

**方法重点**：保留接受与拒绝修改的岛屿谱系，由agent多步变异；停滞时orchestrator重派变异器、嫁接、分岛或调整课程。

**机制**：保留接受与拒绝修改的岛屿谱系，由agent多步变异；停滞时orchestrator重派变异器、嫁接、分岛或调整课程。

**任务、设置与指标**：Terminal2.1、PaperBench-CodeDev、DeepSWE，另Frontier无搜索迁移；task聚类CI与PaperBench跨run SE分开。

**重点结果**：Opus终端pass@5为93.2、PR90.4、RR86.1；PaperBench部分复现均分88.6、≥0.9阈值RR55.0，指标不可互换。

**训练与搜索预算**：同三expert seeds和72小时上限，远程模型调用；同墙钟不等同调用数/总费用；离线部署费用另测。

**消融与控制**：依次加mutator agent/谱系/多岛/orchestrator，RR76.4→79.1→79.3→80.5→86.1；不能外推独立加性。

**持续改进对象**：harness程序、岛屿结构、变异器分配与课程

**内环**：证据驱动的代码变异、候选评价和准入

**跨轮反馈与外层边界**：全局停滞诊断调整预定搜索动作；保留失败谱系

**反馈与评价器**：搜索集正确/部分分数、复杂度准入；冻结迁移另报

**比较条件与限制**：主搜索集合表现不等独立留出；策略orchestrator从预定动作中选择，不证明其代码本身自动升级。累积消融是条件性增益。

**章节与结果表**：§4—5，表2；附录A.1/A.5

## Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation

[Paper](https://arxiv.org/abs/2610.24464) · [PDF](https://arxiv.org/pdf/2610.24464v1)

作者：Chen, Yangzhi; Liu, Feiran; Wang, Zishuo; Jin, Zijian; Zhu, Xin; Ruan, Lecheng; Han, Wenjuan

出处：arXiv 2026

所读版本：2610.24464v1

所读正文署名顺序：Yangzhi Chen; Feiran Liu; Zishuo Wang; Zijian Jin; Xin Zhu; Lecheng Ruan; Wenjuan Han

所读版本日期：2026-10-17

first_arxiv_date: 2026-10-17; updated_date: 2026-10-17

[Body](https://arxiv.org/html/2610.24464v1)

**方法重点**：把工具、带执行契约的技能、交接和验证器作为共享代码栈，源任务定位首次违反的前提，再以机制测试及成对回归门控修复。

**机制**：把工具、带执行契约的技能、交接和验证器作为共享代码栈，源任务定位首次违反的前提，再以机制测试及成对回归门控修复。

**任务、设置与指标**：LIBERO90源端，Pro-Long10任务×2轴×50状态；物理3目标×10，人工判成功；源端诊断可用模拟器真值。

**重点结果**：Franka三组合目标每项10试，平均成功66.7%对自然语言技能26.7%；同一机器人接口，非跨具身迁移。

**训练与搜索预算**：物理每trial最多20代码块；源生成/拒绝候选和目标推理分记；不同迭代门槛可变，同次候选比较门槛固定。

**消融与控制**：selection gate和逐任务回归门控可拒绝净增但损失旧成功的候选；状态匹配诊断与跨目标冻结评估分开。

**持续改进对象**：四层共享可执行栈及跨迭代验证/搜索设置

**内环**：源端失败归因→单模块修复→机制与回归测试

**跨轮反馈与外层边界**：接受修复成为后续共享父栈；允许跨迭代调整搜索/门控

**反馈与评价器**：源端诊断真值、父子相同初态；目标官方/人工独立评价

**比较条件与限制**：契约为可执行检查非形式保证；主模拟图28.4/53.4与scaling N18的23.2/43.4未明确对齐选中栈，暂不合并比较。物理样本小。

**章节与结果表**：§2—3.3/3.6；§5；附录C.5/D

## RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement

[Paper](https://arxiv.org/abs/2610.09426) · [PDF](https://arxiv.org/pdf/2610.09426v1)

作者：Wang, Renxiong; Yi, Darvin; Herrlein, Abril; Mahmoud, Anas; Gosai, Advait; Hua, Lisiman; Rezaei, MohammadHossein; Guo, Xingang; Gunjal, Anisha; Tyagi, Utkarsh; Lee, David J.; Yang, Minglai; Riaz, Haris; Wang, Chenguang; Yao, Huaxiu; Zhang, Daniel Yue; Sabharwal, Aakash; Zhao, Tong; He, Yunzhong

出处：arXiv 2026

所读版本：2610.09426v1

所读正文题名：RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement

所读正文署名顺序：Renxiong Wang; Darvin Yi; Abril Herrlein; Anas Mahmoud; Advait Gosai; Lisiman Hua; MohammadHossein Rezaei; Xingang Guo; Anisha Gunjal; Utkarsh Tyagi; David J. Lee; Minglai Yang; Haris Riaz; Chenguang Wang; Huaxiu Yao; Daniel Yue Zhang; Aakash Sabharwal; Tong Zhao; Yunzhong He

所读版本日期：2026-10-07

正文印刷日期标记：actual_read_revision_watermark: 7 Oct 2026

first_arxiv_date: 2026-10-07; updated_date: 2026-10-07

[Body](https://arxiv.org/html/2610.09426v1)

**方法重点**：作者、独立上下文审查者与复现者把论文转成可执行环境，独立复现优于初始方案才纳入，并以封存测试评分。

**机制**：作者、独立上下文审查者与复现者把论文转成可执行环境，独立复现优于初始方案才纳入，并以封存测试评分。

**任务、设置与指标**：10800筛文，2117合格中实际尝试213→接受180；120环境×4模型×3session，按环境bootstrap。

**重点结果**：180主环境+30第二backend=210/18域；120环境上Opus三session中位分0.754→0.791→0.800。

**训练与搜索预算**：环境构建中位170M token，多数输入缓存；解题每session≤60分钟，环境内候选计算预算另计。

**消融与控制**：独立复现基线、保存中间程序重评、另一backend30非配对环境；不从213尝试外推所有合格论文构建成功率。

**持续改进对象**：论文衍生任务、环境与解题程序

**内环**：构建→审查→独立复现；solver多session修改方案

**跨轮反馈与外层边界**：下一session继承程序/日志，模型与公共harness固定

**反馈与评价器**：dev反馈/heldout不返回；另模型judge检查规则违反

**比较条件与限制**：按申请开放非公开整库；22/480链访问受保护材料或其他run记录，剔除后中位差≤0.006。环境内解题改进不直接证明改进器进化。

**章节与结果表**：§3—5，表1/4；附录C.3/D

## EvoTeam: Multi-Agent Collaboration via Evolving Teams

[Paper](https://arxiv.org/abs/2610.39813) · [PDF](https://arxiv.org/pdf/2610.39813v2) · [Code](https://github.com/DEEP-JLU/EvoTeam)

作者：Cao, Qinuo; He, Xin; Fu, Dianxuan; Zhang, Lizhi; Xing, Zhaoqing; Wang, Jiapu; Wang, Xin; Zou, Na; Chang, Yi; Zhang, Qinggang

出处：arXiv 2026

所读版本：2610.39813v2

所读正文题名：EvoTeam: Multi-Agent Collaboration via Evolving Teams

所读正文署名顺序：Qinuo Cao; Xin He; Dianxuan Fu; Lizhi Zhang; Zhaoqing Xing; Jiapu Wang; Xin Wang; Na Zou; Yi Chang; Qinggang Zhang

所读版本日期：2026-10-30

正文印刷日期标记：actual_read_revision_watermark: 30 Oct 2026

代码固定版本：0c104c2235d428473726087596b855a057ee1564

first_arxiv_date: 2026-10-29; updated_date: 2026-10-30

[Body](https://arxiv.org/html/2610.39813v2)

**方法重点**：按任务选择或新建团队，交互规则限团队复用，个体技能跨团队共享；三层反思分别更新队伍、规则和技能。

**机制**：按任务选择或新建团队，交互规则限团队复用，个体技能跨团队共享；三层反思分别更新队伍、规则和技能。

**任务、设置与指标**：GAIA、LoCoBench两轨、LOCA、BeyondSWE两轨；混合演化116题、冻结后838留出；avg@3是每题三次执行。

**重点结果**：六指标均分：单基准58.85对Meta-Team58.30，混合流59.58对55.55；混合GAIA77.00对67.00。不是统一准确率。

**训练与搜索预算**：同题上限GAIA900秒/2.40美元，LOCA3200秒/12美元；图示每题费用不能直接当含全部演化费用的总成本。

**消融与控制**：去规则、再去任务条件团队的嵌套消融；跨DeepSeek/GPT双向冻结产物迁移，与同骨干MAS比较。

**持续改进对象**：团队库、团队专属规则、共享个体技能

**内环**：选择/组队→协同执行→分层反思

**跨轮反馈与外层边界**：任务后累积可复用团队和经验；反思器与模型固定

**反馈与评价器**：执行轨迹及交接证据驱动反思；最终原生指标在冻结留出测量

**比较条件与限制**：固定一次混合顺序，三次执行不等三次独立演化；源流与留出相邻任务迁移，不证明开放域长期自改。单基准LOCA低于Meta-Team。

**实现入口范围**：团队/规则/技能演化与四基准适配；模型API、数据和环境需另配。

**章节与结果表**：§3—4；表1/2；附录B.4/C.2

## Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems

[Paper](https://arxiv.org/abs/2610.19799) · [PDF](https://arxiv.org/pdf/2610.19799v1)

作者：Hwang, Seojin; Choi, Youngmin; Lee, Hwanhee

出处：arXiv 2026

所读版本：2610.19799v1

所读正文题名：Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems

所读正文署名顺序：Seojin Hwang; Youngmin Choi; Hwanhee Lee

所读版本日期：2026-10-14

正文印刷日期标记：actual_read_revision_watermark: 14 Oct 2026

first_arxiv_date: 2026-10-14; updated_date: 2026-10-14

[Body](https://arxiv.org/html/2610.19799v1)

**方法重点**：交叉改变弱/强模型组成与协作、从众、竞争结构，研究个体技能、伙伴备忘与团队权限如何共同塑造演化。

**机制**：交叉改变弱/强模型组成与协作、从众、竞争结构，研究个体技能、伙伴备忘与团队权限如何共同塑造演化。

**任务、设置与指标**：GAIA17/20/40、LoCoBench80/20/99、OfficeQA51/20/62为训练/验证/测试；三次测试报告均值±SD。

**重点结果**：GAIA混合团队SkillOpt+竞争74.2%，同强模型独练49.2%；OfficeQA混合团队最优21.5仍低于强模型初始28.5。

**训练与搜索预算**：每会话900秒、团队100消息/单人50；每agent50步。每条件仅一次演化，SD只反映固定产物重复评价。

**消融与控制**：三种个体演化×三团队构成×四社会结构；同机制solo和演化前自身对照；L3只在明显退化时回滚，α=0.3。

**持续改进对象**：技能/记忆、伙伴备忘、团队角色与权限

**内环**：L1个体更新→L2伙伴备忘→L3团队修改和门控

**跨轮反馈与外层边界**：反复使用当前团队产物；更新模型与社会规则保持预设

**反馈与评价器**：GAIA答案、LoCo静态LCBS≥3、OfficeQA异族模型judge；超时计失败

**比较条件与限制**：最优组织随模型差距和任务而变；并发共享GPU与墙钟上限会混入服务负载效应。重复20题门控不等独立统计确认。

**章节与结果表**：§3—6；表4—7；Limitations；附录D/F

## FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling

[Paper](https://arxiv.org/abs/2611.28239) · [PDF](https://arxiv.org/pdf/2611.28239v1) · [Code](https://github.com/pcj-sudo/FinEvo)

作者：Pan, Chengjun; Liu, Shichun; Zhou, Zekai; Dou, Shihan; Lin, Jiahang; Huang, Chengsong; Zhu, Dingwei; Gui, Tao

出处：arXiv 2026

所读版本：2611.28239v1

所读正文题名：FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling

所读正文署名顺序：Chengjun Pan; Shichun Liu; Zekai Zhou; Shihan Dou; Jiahang Lin; Chengsong Huang; Dingwei Zhu; Tao Gui

所读版本日期：2026-11-20

正文印刷日期标记：actual_read_revision_watermark: 20 Nov 2026

first_arxiv_date: 2026-11-20; updated_date: 2026-11-20

[Body](https://arxiv.org/pdf/2611.28239v1)

**方法重点**：同一模型分上下文清理财务工作簿、出题、解题及审题；成功促加难、失败先排查题目缺陷，再用固定可执行奖励训练。

**机制**：同一模型分上下文清理财务工作簿、出题、解题及审题；成功促加难、失败先排查题目缺陷，再用固定可执行奖励训练。

**任务、设置与指标**：11非公开源工作簿形成110任务，按源×类型留出为88训练/22开发；外部297任务含训练未见模板填充97题。

**重点结果**：22题avg5整题成功22.73→29.09%；外部SpreadsheetBench2 Financial为39/297→57/297。调试目标准确率50.85→49.66%，并非全指标提升。

**训练与搜索预算**：八次同步GRPO式更新，每次32题×8轨迹；构建每call3600秒、评估1800秒；累计上下文不是单次输入窗口。

**消融与控制**：同源前后与外部迁移、8题独立可解检查；加难对迁移的因果贡献缺受控消融，共享能力解释仍是假说。

**持续改进对象**：财务挑战版本、模型策略权重

**内环**：固定检查→隔离解题→加难或修题→接受

**跨轮反馈与外层边界**：自身轨迹同步RL；返回新一代构题的箭头尚未多周期实测

**反馈与评价器**：参考值只供固定程序；两位小数/日期归一后所有目标全对才奖励1

**比较条件与限制**：只验证一次生成—学习周期，未验证多代递归；22题仍来自相同源，不能称源外泛化。11源工作簿不公开，20示例不等完整实验集。

**章节与结果表**：§3—4.4；表1；图5/6；Limitations；附录C

## Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier

[Paper](https://arxiv.org/abs/2611.27780) · [PDF](https://arxiv.org/pdf/2611.27780v2)

作者：Lv, Chengchao; Wang, Yin; Zhu, Chunzheng; Chang, Wanli

出处：arXiv 2026

所读版本：2611.27780v2

所读正文署名顺序：Chengchao Lv; Yin Wang; Chunzheng Zhu; Wanli Chang

所读版本日期：2026-11-23

first_arxiv_date: 2026-11-20; updated_date: 2026-11-23

[Body](https://arxiv.org/html/2611.27780v2)

**方法重点**：由当前策略诊断跳数/关系稀有度/干扰密度前沿，任务与证据先暂存再同步提交，按探测结果路由RL或带特权提示的自示范。

**机制**：由当前策略诊断跳数/关系稀有度/干扰密度前沿，任务与证据先暂存再同步提交，按探测结果路由RL或带特权提示的自示范。

**任务、设置与指标**：Qwen3.5-9B/27B；12k初始题，十轮各加1240；固定独立评价索引；六基准平均与独立世界EM分列。

**重点结果**：9B六基准平均69.1对静态增长58.7；冻结初始改进器65.9。相同4次工具调用上限仍66.0，部分收益来自更长搜索。

**训练与搜索预算**：16 H20、200 RL步、group8；9B总GPU时1.27倍，155.6k额外探测、52.9k提示重试；延迟38→47秒。

**消融与控制**：冻结改进器、同SFT数据/算力/采样预算、全图索引、限制调用与优化器迁移；去自示范仍67.1，消融非独立加性。

**持续改进对象**：训练任务池、检索证据增量、策略权重

**内环**：诊断→暂存证据→探测准入→自示范/SFT和RL

**跨轮反馈与外层边界**：更新策略决定下轮前沿和准入；源图/渲染器固定，递归有界

**反馈与评价器**：图路径与程序检查；提示从训练输入移除且隐藏节点须先在工具观察出现；冻结索引最终评分

**比较条件与限制**：同一源图约束增长边界；固定外部27B教师69.2，与自身69.1接近，不能证明持续变强改进器是必要条件。4次探测有误路由。

**章节与结果表**：§4—5；表1—3；附录C.6/C.7、D.3/D.8/D.11、E

## RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution

[Paper](https://arxiv.org/abs/2611.34675) · [PDF](https://arxiv.org/pdf/2611.34675v1) · [Code](https://github.com/kaiknower/RoboEvo2)

作者：Liu, Chenzhi; Lin, Jiehong; Huang, Wei; Huang, Xuzhao; Li, Haoyuan; Zhang, Yang; Huang, Junchao; Cai, Chenyeyang; Wang, Bo; Kosuge, Kazuhiro; Wang, Zhongrui; Qi, Xiaojuan

出处：arXiv 2026

所读版本：2611.34675v1

所读正文署名顺序：Chenzhi Liu; Jiehong Lin; Wei Huang; Xuzhao Huang; Haoyuan Li; Yang Zhang; Junchao Huang; Chenyeyang Cai; Bo Wang; Kazuhiro Kosuge; Zhongrui Wang; Xiaojuan Qi

所读版本日期：2026-11-25

代码固定版本：e017554c5ebd8d011f60846546d8952a4947ab82

first_arxiv_date: 2026-11-25; updated_date: 2026-11-25

[Body](https://arxiv.org/html/2611.34675v1)

**方法重点**：策略失败驱动代码、示范辅助及代码+策略三路修复，成功纠正反向蒸馏到策略；成对偏好只用相同初态的成败续段。

**机制**：策略失败驱动代码、示范辅助及代码+策略三路修复，成功纠正反向蒸馏到策略；成对偏好只用相同初态的成败续段。

**任务、设置与指标**：LIBERO-PRO800留出episode；RoboTwin50任务×100种子；初始2500人工示范+5000自动轨迹。真实机器人4任务各10试。

**重点结果**：LIBERO-PRO八轮独立策略11.0→84.1%、混合30.4→90.5%；额外PPO后94.8/96.8须另列。RoboTwin五轮独立77.5%。

**训练与搜索预算**：LIBERO每轮coding API430.63→98.92美元，属分轮开销，不含总策略训练/全部搜索。三修复路线与神经学习费用须合计。

**消融与控制**：冻结策略或harness；三轮完整独立52.3/混合68.3，对固定harness33.6/49.0；CPD和路线消融；先前方法原协议异质。

**持续改进对象**：技能代码、记忆、路由与神经策略

**内环**：失败定位→三路搜索→验证整合→成对纠正学习

**跨轮反馈与外层边界**：更新策略产生新失败和更强原语，回馈下一轮harness；开发集匹配状态选优

**反馈与评价器**：任务成功验证，最低jerk从已成功解中选；不匹配纠正仅用于监督，不进偏好对

**比较条件与限制**：coding agent GPT-6 Astra固定，原子技能/感知工具固定；无新增人工标注不等无人类示范。公开runtime与v8路径仍含占位，源码非完整可复现实验包。

**实现入口范围**：演化runner、初始技能、混合评价与CPD/EWC/PPO训练配方；companion runtime和v8检查点仍有占位路径，不是完整复现实验包。

**章节与结果表**：§3—4.2；表1—4；附录C/D/F/H

## MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents

[Paper](https://arxiv.org/abs/2610.21887) · [PDF](https://arxiv.org/pdf/2610.21887v2)

作者：Bhutani, Vishal; Gupta, Prasang; Chundru, Sumanth; Paul, Kevin

出处：arXiv 2026

所读版本：2610.21887v2

所读正文题名：MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents

所读正文署名顺序：Vishal Bhutani; Prasang Gupta; Sumanth Chundru; Kevin Paul

所读版本日期：2026-11-19

正文印刷日期标记：actual_read_revision_watermark: 19 Nov 2026

first_arxiv_date: 2026-10-15; updated_date: 2026-11-19

[Body](https://arxiv.org/html/2610.21887v2)

**方法重点**：把自修改写成含正负增量的机制记录，跨源父节点检索成功与失败，类型多样化和任务盲审计指导后续修改。

**机制**：把自修改写成含正负增量的机制记录，跨源父节点检索成功与失败，类型多样化和任务盲审计指导后续修改。

**任务、设置与指标**：五域各自指标；五次运行中位/95%bootstrap区间。Polyglot没有独立测试拆分；财务225标签按客户8/2/5拆分，测试仅5客户75判断。

**重点结果**：固定o3-mini的225题Polyglot中位0.34对0.28；允许动态换模型时0.45不可混为同骨干增益。论文评审0.79对0.71。

**训练与搜索预算**：到选中checkpoint总token：论文52M对83M，Polyglot163M对135M，IMO213M对88M；代数更少并不普遍省token。

**消融与控制**：同k=3无池、等长打乱失败、去审计；父节点排除不等全祖先排除。容量100溢出先删最负记录，长期失败保留有限。

**持续改进对象**：agent代码及有符号策略记忆池

**内环**：检索→多提案→结构合法筛选并随机破同分→评价

**跨轮反馈与外层边界**：每代最多写一记录并定期审计；预设检索/审计算法与模型固定

**反馈与评价器**：得分增量提供正负信号；结构门控不预测质量；跨域最终验证协议不同

**比较条件与限制**：部分DGM-H基线引用原报而非同门控重跑；门控只查允许源文件，辅助文件可同补丁进入且不计行数；字符串hash打破跨进程严格重现。

**章节与结果表**：§3—5；表1—3；附录C/F/G

## Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements

[Paper](https://arxiv.org/abs/cs/0309048) · [PDF](https://arxiv.org/pdf/cs/0309048v5)

作者：Schmidhuber, Juergen

出处：arXiv 2003

所读版本：cs/0309048v5

所读正文题名：Gödel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements

所读正文署名顺序：Jürgen Schmidhuber

所读版本日期：2006-12-17

正文印刷日期标记：actual_read_revision_watermark: 17 Dec 2006; technical_report_version_month: December 2006; first_manuscript_version: v1: 25 September 2003

first_arxiv_date: 2003-09-25; updated_date: 2006-12-17

[Body](https://arxiv.org/pdf/cs/0309048v5)

**方法重点**：把效用、硬件与初始软件编码为公理；仅当证明立即执行自修改优于继续搜索时切换，证明搜索器本身也可被重写。

**机制**：把效用、硬件与初始软件编码为公理；仅当证明立即执行自修改优于继续搜索时切换，证明搜索器本身也可被重写。

**任务、设置与指标**：理论论文；无经验基准、成功率、种子或训练集，不能填入现代系统的性能排行榜。

**重点结果**：定理4.1的全局最优相对于给定效用、公理和“现在切换/继续搜索”决策；不是无条件最强系统或任何真实任务都能改进的保证。

**训练与搜索预算**：效用可包含计算、存储与寿命；O阶最优及常数改进以可证明为前提，未报告实测运行费用。

**消融与控制**：形式推导而非实验消融；区分严格增益目标与§4.2非退化目标；没有神经harness实验对照。

**持续改进对象**：任意初始软件，含证明搜索器

**内环**：系统性搜索证明→检查目标定理→执行switchprog

**跨轮反馈与外层边界**：自修改可改变未来证明与修改机制，仍受形式系统表达/证明能力约束

**反馈与评价器**：公理下的效用比较证明；不以语言模型自评或经验得分代替证明

**比较条件与限制**：一致性假设、可证明性和巨大初始证明开销限制适用；真实但不可证明的有益修改仍可能无法触发。

**章节与结果表**：§2.1—2.3、§3—5、§6.7与§7

## STaR: Bootstrapping Reasoning With Reasoning

[Paper](https://arxiv.org/abs/2203.14465) · [PDF](https://arxiv.org/pdf/2203.14465v2) · [Code](https://github.com/ezelikman/STaR)

作者：Eric Zelikman; Yuhuai Wu; Jesse Mu; Noah D. Goodman

出处：NeurIPS 2022

所读版本：2203.14465v2

所读正文题名：STaR: Self-Taught Reasoner — Bootstrapping Reasoning With Reasoning

所读正文署名顺序：Eric Zelikman; Yuhuai Wu; Jesse Mu; Noah D. Goodman

所读版本日期：2022-05-20

正文印刷日期标记：actual_read_revision_watermark: 20 May 2022

代码固定版本：6ffd3c4743da6c7a7369834c434359d9f7e0ac38

first_arxiv_date: 2022-03-28; updated_date: 2022-05-20

[Body](https://arxiv.org/pdf/2203.14465v2)

[Venue](https://proceedings.neurips.cc/paper_files/paper/2022/hash/639a9a172c044fbb64175b5fad42e9a5-Abstract-Conference.html)

**方法重点**：少量推理示例引导生成，按已知答案过滤；失败题给正确答案再合理化，去提示后训练；每轮从原始预训练权重重新微调。

**机制**：少量推理示例引导生成，按已知答案过滤；失败题给正确答案再合理化，去提示后训练；每轮从原始预训练权重重新微调。

**任务、设置与指标**：加法、CommonsenseQA9741训练题、GSM8K；CQA为开发集，GSM8K为测试集；正确最终答案不等忠实推理。

**重点结果**：GPT-J6B CommonsenseQA开发集72.5%，直接答案微调60.0；GSM8K测试10.7%对5.8，无合理化10.1，收益因任务而异。

**训练与搜索预算**：单TPU-v3节点；首轮40步、逐轮增20%；GSM无合理化36轮再加10轮合理化，后期限制每轮7912步。未给统一美元总成本。

**消融与控制**：有/无合理化、直接答案微调和few-shot；高温多采样可能恶化推理；不是完全无监督、也未让训练算法代码自改。

**持续改进对象**：自生成推理数据与模型权重

**内环**：生成→答案过滤→失败题合理化→微调原始模型

**跨轮反馈与外层边界**：上轮改进模型生成下轮数据；过滤与训练程序固定

**反馈与评价器**：已知最终答案校验；合理化阶段显式使用金标准提示，训练输入剥离提示

**比较条件与限制**：依赖已知标签及初始示例/模型能力；选择题机会正确会保留伪推理。报告饱和后的最佳分，不代表独立选择的最终checkpoint。

**实现入口范围**：iteration_train及JAX训练/推理/数据生成程序；基于mesh-transformer-jax，TPU与权重另配。

**章节与结果表**：§3—5；表1/2；§6；附录H

## Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents

[Paper](https://arxiv.org/abs/2505.22954) · [PDF](https://arxiv.org/pdf/2505.22954v3) · [Code](https://github.com/jennyzzt/dgm)

作者：Zhang, Jenny; Hu, Shengran; Lu, Cong; Lange, Robert; Clune, Jeff

出处：ICLR 2026

所读版本：2505.22954v3

所读正文署名顺序：Jenny Zhang; Shengran Hu; Cong Lu; Robert Lange; Jeff Clune

正式元数据署名顺序：Zhang, Jenny; Hu, Shengran; Lu, Cong; Lange, Robert; Clune, Jeff

所读版本日期：2026-03-12

代码固定版本：a565fd2d1dca504ef5104a7cc0f3bdc4ab9b4fd2

first_arxiv_date: 2025-05-29; updated_date: 2026-03-12; formal_publication_date: 2026-04-20; formal_publication_month: 2026-04

[Body](https://arxiv.org/html/2505.22954v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aa5f5e6eb6f613ec412f1d948dfa21a5-Abstract-Conference.html)

**方法重点**：父agent修改自身代码产生后代，并保留暂时退化但仍能编辑代码的分支；档案选择和外部诊断步骤保持固定。

**机制**：父agent修改自身代码产生后代，并保留暂时退化但仍能编辑代码的分支；档案选择和外部诊断步骤保持固定。

**任务、设置与指标**：SWE Verified分阶段10+50及追加140题；搜索/报告集合重叠。Polyglot三次搜索均40.7±2.3为另行稳定性报告，非完整集30.7的置信区间。

**重点结果**：80轮SWE子集20→50%，Polyglot搜索50题14→38%；完整225题14.2→30.7%。不同分母不能混报为同一性能曲线。

**训练与搜索预算**：SWE单运行约两周/2.2万美元，两基线各约1万美元；同80轮并非同总成本。后代推理费用通常高于初始agent。

**消融与控制**：固定初始修改agent、无档案只沿最新可编辑后代；跨模型冻结代码迁移，但不消除预算差异及搜索集选择效应。

**持续改进对象**：编码agent的工具、提示和执行工作流

**内环**：固定o1读日志诊断→父agent实现自修改→分阶段测评

**跨轮反馈与外层边界**：后代可继续自修改；允许较差中间节点作后续分支起点

**反馈与评价器**：编码基准日志/得分；编译与可编辑性决定入档，不要求每个后代分数胜父代

**比较条件与限制**：将编码能力视为自修改能力是任务对齐假设；固定o1诊断器、档案维护/父选择没有自改。有限基准提升不等形式最优或无界持续改进。

**实现入口范围**：编码agent、档案搜索、SWE/Polyglot及基线程序；依赖外部模型API、Docker和基准资产。

**章节与结果表**：§3—4；§6；附录A.2/A.4、C.3、E.1

## Reflexion: Language Agents with Verbal Reinforcement Learning

[Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366v4) · [Code](https://github.com/noahshinn/reflexion)

作者：Shinn, Noah; Cassano, Federico; Berman, Edward; Gopinath, Ashwin; Narasimhan, Karthik; Yao, Shunyu

出处：NeurIPS 2023

所读版本：2303.11366v4

所读正文署名顺序：Noah Shinn; Federico Cassano; Edward Berman; Ashwin Gopinath; Karthik Narasimhan; Shunyu Yao

正式元数据署名顺序：Noah Shinn; Federico Cassano; Ashwin Gopinath; Karthik Narasimhan; Shunyu Yao

所读版本日期：2023-10-10

代码固定版本：218cf0ef1df84b05ce379dd4a8e47f17766733a0

first_arxiv_date: 2023-03-20; updated_date: 2023-10-10

[Body](https://arxiv.org/html/2303.11366v4)

[Venue](https://proceedings.neurips.cc/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)

**方法重点**：Actor、Evaluator与Self-Reflection把试错反馈转为文字经验，放入后续尝试上下文；冻结模型权重，记忆通常只保留1—3条。

**机制**：Actor、Evaluator与Self-Reflection把试错反馈转为文字经验，放入后续尝试上下文；冻结模型权重，记忆通常只保留1—3条。

**任务、设置与指标**：ALFWorld134环境、Hotpot100题及编程基准；ALFWorld/Hotpot为同题重试，编程pass@1是内部自测后一次隐藏测试提交。

**重点结果**：ALFWorld12轮累计130/134；HumanEval Python最终提交91.0%对80.1%，MBPP Python却77.1%低于80.1%。

**训练与搜索预算**：ALFWorld最多12次尝试、30步触发反思；编程最多6个自生成测试。多轮生成/反思费用需计入，最终pass@1不等单次模型采样预算。

**消融与控制**：Rust最难50题：全系统68%，去反思60%，去测试52%；Hotpot以仅上一轨迹记忆区分反思摘要作用。

**持续改进对象**：反思文字记忆和当前任务解答

**内环**：执行→反馈/自测→反思→重试当前任务

**跨轮反馈与外层边界**：有限试错经验在当前任务保留；算法与模型固定，无跨任务自改代码实证

**反馈与评价器**：ALFWorld启发式或LLM判定；Hotpot答案EM反馈；编程用自生成测试，隐藏测试只评最终提交

**比较条件与限制**：自生成测试可误拒正确解或误接错误解；无测试时Rust反思52%低于初始60%。同题改正不直接证明跨题持久迁移或改进器升级。

**实现入口范围**：ALFWorld、Hotpot和编程实验及日志；旧论文地址已迁移，复用作者仓库快照。

**章节与结果表**：§3—5；表1—3；附录B/C/D

## Voyager: An Open-Ended Embodied Agent with Large Language Models

[Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291v2) · [Code](https://github.com/MineDojo/Voyager) · [Project](https://voyager.minedojo.org)

作者：Wang, Guanzhi; Xie, Yuqi; Jiang, Yunfan; Mandlekar, Ajay; Xiao, Chaowei; Zhu, Yuke; Fan, Linxi; Anandkumar, Anima

出处：TMLR 2024

所读版本：2305.16291v2

所读正文署名顺序：Guanzhi Wang; Yuqi Xie; Yunfan Jiang; Ajay Mandlekar; Chaowei Xiao; Yuke Zhu; Linxi “Jim” Fan; Anima Anandkumar

所读版本日期：2023-10-19

代码固定版本：55e45a880755d0c8c66ca7fb5fe7962ac8974f89

first_arxiv_date: 2023-05-25; updated_date: 2023-10-19

[Body](https://arxiv.org/html/2305.16291v2)

[Venue](https://openreview.net/pdf/625b7da181479e7642abce270739da66290f0fa3.pdf)

**方法重点**：自动课程根据当前状态和成败出目标，代码技能经执行/模型验证后写入可检索库，再组合旧技能解决更难目标。

**机制**：自动课程根据当前状态和成败出目标，代码技能经执行/模型验证后写入可检索库，再组合旧技能解决更难目标。

**任务、设置与指标**：Minecraft高层Mineflayer API，三次探索运行；新世界清空物品后四个未见目标，各三次/最多50提示轮。不是像素到动作基准。

**重点结果**：160轮提示发现63种物品，约AutoGPT的3.3倍；钻石工具主探索仅1/3次成功，不能把达到里程碑当每次可靠。

**训练与搜索预算**：探索上限160提示轮，每目标最多4轮代码生成；用GPT-4/GPT-3.5及向量嵌入。API费用显著，提示轮数不是总token/美元费用。

**消融与控制**：随机课程使发现物品降93%，去自验证降73%；去技能库、替换GPT-3.5；把技能库移给AutoGPT检验可复用性。

**持续改进对象**：外部可执行技能库及探索历史

**内环**：课程目标→代码执行→环境/错误/模型验证→修复

**跨轮反馈与外层边界**：成功技能跨目标累积并供新世界组合；模型和改进算法固定

**反馈与评价器**：环境状态、解释器错误及独立上下文GPT-4自验证；非人工逐任务真值验证器

**比较条件与限制**：课程会提出不存在物品，模型自验证可能误判；固定GPT及课程/库管理逻辑。人类视觉反馈建造演示与自主探索主协议分开。

**实现入口范围**：自动课程、技能库、交互程序与示例技能；Minecraft和模型API另配，复用已有快照。

**章节与结果表**：§2—4；表1/2；图9；附录A.3—A.5/B

## Meta-Harness: End-to-End Optimization of Model Harnesses

[Paper](https://arxiv.org/abs/2603.28052) · [PDF](https://arxiv.org/pdf/2603.28052v1) · [Code](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)

作者：Lee, Yoonho; Nair, Roshen; Zhang, Qizheng; Lee, Kangwook; Khattab, Omar; Finn, Chelsea

出处：arXiv 2026

所读版本：2603.28052v1

所读正文题名：Meta-Harness: End-to-End Optimization of Model Harnesses

所读正文署名顺序：Yoonho Lee; Roshen Nair; Qizheng Zhang; Kangwook Lee; Omar Khattab; Chelsea Finn

所读版本日期：2026-03-30

正文印刷日期标记：actual_read_revision_watermark: 30 Mar 2026

代码固定版本：57fefdb2ff84af3fd81b69d67814acbe69bd0743

代码许可：该选集未建立根目录代码复用许可；公开可访问性不替代许可授权。

first_arxiv_date: 2026-03-30; updated_date: 2026-03-30

[Body](https://arxiv.org/html/2603.28052v1)

**方法重点**：固定编码提案器按需读取所有候选代码、得分与原始轨迹，经接口校验后评测并保存Pareto前沿；不预设父选择规则。

**机制**：固定编码提案器按需读取所有候选代码、得分与原始轨迹，经接口校验后评测并保存Pareto前沿；不预设父选择规则。

**任务、设置与指标**：分类三域搜索/留出与九OOD；数学250搜索题、200未见题×3样本，五模型中四个未参与搜索；Terminal89题同时用于搜索与最终报告。

**重点结果**：分类留出48.6对ACE40.9%，上下文11.4k对50.8k；九OOD平均73.1对70.2。数学五模型平均38.8对无检索34.1%。

**训练与搜索预算**：分类20轮×2候选；数学40轮109候选；程序搜索匹配评价次数，不保证总token/诊断费用相等。上下文下降不等总搜索成本下降。

**消融与控制**：相同提案配置比较只分数/分数+摘要/原轨迹访问；Best-of-N等固定评价预算。数学最强平均不等在每个模型胜BM25。

**持续改进对象**：任务harness的提示、检索、记忆与编排代码

**内环**：读取既有代码/轨迹→提案→接口检查→评价入库

**跨轮反馈与外层边界**：诊断历史不断累积，提案器和外层程序保持固定；未完成权重共演化

**反馈与评价器**：分类/数学只给搜索集反馈，最终测试隔离；Terminal明确同89题优化和报告

**比较条件与限制**：Terminal76.4%为同基准发现结果，人工/正则审计不能替代独立留出；只验证一种强编码提案器。公开仓库仅Terminal发现产物，非三域完整搜索器。

**实现入口范围**：保留Terminal-Bench发现的harness及缓存适配两份源码；固定版本的5文件包提供agent scaffold，未包含三域外层搜索器。Harbor/Terminus运行环境和模型API另配。

**章节与结果表**：§3—5；表2—7；附录A/B.3/C

## AutoHarness: improving LLM agents by automatically synthesizing a code harness

[Paper](https://arxiv.org/abs/2603.03329) · [PDF](https://arxiv.org/pdf/2603.03329v1)

作者：Lou, Xinghua; Lázaro-Gredilla, Miguel; Dedieu, Antoine; Wendelken, Carter; Lehrach, Wolfgang; Murphy, Kevin P.

出处：arXiv 2026

所读版本：2603.03329v1

所读正文题名：AutoHarness: improving LLM agents by automatically synthesizing a code harness

所读正文署名顺序：Xinghua Lou; Miguel Lázaro-Gredilla; Antoine Dedieu; Carter Wendelken; Wolfgang Lehrach; Kevin P. Murphy

所读版本日期：未知

正文印刷日期标记：actual_read_revision_watermark: 10 Feb 2026; manuscript_header: March 5, 2026

first_arxiv_date: 2026-02-10; updated_date: 2026-02-10

[Body](https://arxiv.org/html/2603.03329v1)

**方法重点**：树中保留代码假设，用Thompson采样选择修改节点，由固定模型按环境非法动作/奖励反馈改进动作验证器或整套代码策略。

**机制**：树中保留代码假设，用Thompson采样选择修改节点，由固定模型按环境非法动作/奖励反馈改进动作验证器或整套代码策略。

**任务、设置与指标**：排除9个自由对话游戏；合法性测试每游戏10随机种子×最多1000步；对战32游戏子集另测。有限rollout100%不等所有状态保证。

**重点结果**：145游戏新测试rollout中合法动作率100%；16单人游戏验证器平均奖励0.745对Pro0.707，纯代码策略0.870对GPT-5.2-High0.844。

**训练与搜索预算**：每次训练10并行环境/最多1000步，采最多5失败供refiner；纯代码策略最多256轮。最终GPT-5.2-High只5次/游戏，代码策略20次。

**消融与控制**：动作过滤、验证和纯代码策略是不同模式；奖励平均、胜/和/负及合法性分列，不能用合法性率替代博弈表现。

**持续改进对象**：逐游戏动作验证函数或纯Python策略

**内环**：树采样→环境rollout→错误汇总→代码修订

**跨轮反馈与外层边界**：固定refiner搜索代码，未验证学习器/改进器本身升级

**反馈与评价器**：环境合法动作与终局奖励；修改后的观察移除可用动作列表，减少直接复制捷径

**比较条件与限制**：各游戏独立harness，固定代码优化器；蒸馏回模型与递归闭环是未来方向。接近零的代码推理费用不含代码合成训练开销。

**章节与结果表**：§3—5；图2—5；附录A/C/D

## Recursive Harness Self-Improvement

[Paper](https://arxiv.org/abs/2607.15524) · [PDF](https://arxiv.org/pdf/2607.15524v1)

作者：Lee, Hyunin; Xu, Jinglue; Seely, Jeffrey; Lee, Donghyun; Zaharia, Matei; Tang, Yujin

出处：arXiv 2026

所读版本：2607.15524v1

所读正文题名：Recursive Harness Self-Improvement

所读正文署名顺序：Hyunin Lee; Jinglue Xu; Jeffrey Seely; Donghyun Lee; Matei Zaharia; Yujin Tang

所读版本日期：2026-07-17

正文印刷日期标记：actual_read_revision_watermark: 17 Jul 2026; manuscript_header: 2026-7-20

first_arxiv_date: 2026-07-17; updated_date: 2026-07-17

[Body](https://arxiv.org/html/2607.15524v1)

**方法重点**：将harness写成角色、通信contract与hop的文本规格；固定优化器读取当前规格及历次自身输出的成对偏好，逐题修改工作流。

**机制**：将harness写成角色、通信contract与hop的文本规格；固定优化器读取当前规格及历次自身输出的成对偏好，逐题修改工作流。

**任务、设置与指标**：三个领域共30合成科研任务，来自职位描述；LLM评任务交付物，必要时对称截断；两/六评价配置与三评估种子，不等独立优化运行。

**重点结果**：Sonnet-high两轮后30题中胜max20题；费用相对high为2.38对max2.56。最高60%省费来自Opus4.8两轮对ultracode的特定比较。

**训练与搜索预算**：缓存上一输出，局部每轮1新执行+1比较；此Θ(1)是调用计数假设。图示归一费用为推理资源，不是全部优化器/评价总费用。

**消融与控制**：不同reasoning预算、跨基座及工作流成分分析；嵌入投影/相似度只能做描述诊断，不直接证明内部计算机制或因果收益。

**持续改进对象**：任务特定的角色、通信契约与跳转提示

**内环**：执行→与上一输出成对比较→累积偏好→修改规格

**跨轮反馈与外层边界**：反馈来自自身修订历史；外层LLM优化器、比较规则与权重固定

**反馈与评价器**：异族LLM比较交付物；不等执行所有实验代码或独立复核报告数字

**比较条件与限制**：逐题偏好优化无独立跨任务泛化实证；评价提示不直接给优化器，偏好仍传递目标信息。信息论目标仅解释假说，弱模型未稳定追平更强基座。

**章节与结果表**：§3—6.3；算法1；图5—8；附录C/E/F

## HELIX: Model-Harness Co-evolution for Recursive Self-Improvement

[Paper](https://arxiv.org/abs/2608.13951) · [PDF](https://arxiv.org/pdf/2608.13951v1) · [Code](https://github.com/HKUDS/HELIX)

作者：Fan, Tianyu; Huang, Chao

出处：arXiv 2026

所读版本：2608.13951v1

所读正文题名：HELIX: Model–Harness Co-evolution for Recursive Self-Improvement

所读正文署名顺序：Tianyu Fan; Chao Huang

所读版本日期：2026-08-14

正文印刷日期标记：actual_read_revision_watermark: 14 Aug 2026

代码固定版本：b5adffa6065931b4d8833f6576188ce93006217f

first_arxiv_date: 2026-08-14; updated_date: 2026-08-14

[Body](https://arxiv.org/html/2608.13951v1)

**方法重点**：用typed ports、源组件与recipe把harness组合明确化，保存干预身份和成败轨迹，生成可用于下一次模型更新的兄弟对照数据。

**机制**：用typed ports、源组件与recipe把harness组合明确化，保存干预身份和成败轨迹，生成可用于下一次模型更新的兄弟对照数据。

**任务、设置与指标**：LCB来源前100个符合条件AtCoder任务，仅公共测试；6500单次slots。后续三成员10次/题，SWE55题五成员各2次，协议不可混排。

**重点结果**：65候选矩阵最佳52/100对Pi50/100，是2pp/相对4%；事后并集79/100不等可部署79%。64非基线中23个全失败，仅2个超Pi。

**训练与搜索预算**：固定MiniMax-M2.7-highspeed但非确定性；SWE最多200步，550slots；组合/多次搜索成本与单harness部署成本分列，未给统一美元总成本。

**消融与控制**：同模型完整组合矩阵及选中成员重复/跨基准验证；多组件一起变化，案例不能识别单组件因果。SWE解决状态也需检查回归/测试改动/路径污染。

**持续改进对象**：harness源组件组合与验证轨迹/训练记录

**内环**：声明组合→静态/兼容检查→执行→保存多种验证标签

**跨轮反馈与外层边界**：Build–Update–Rebuild是提出的架构；本篇只执行Build和数据导出

**反馈与评价器**：LCB trace-strict公共测试；SWE官方评价+patch质量标签；事后成功并集是oracle上限

**比较条件与限制**：只完成一轮组合与438训练记录导出，未训练后代模型或实测update—rebuild闭环；公共LCB测试不等官方隐藏测试，选中成员复评有选择效应。

**实现入口范围**：TypeScript组合编译/适配/评价和数据导出原型；不是已完成多代权重更新的运行证据。

**章节与结果表**：§2—6；§9；附录A/B

## Grounded Recursive Self-Improvement of Robot Agents

[Paper](https://arxiv.org/abs/2611.39595) · [PDF](https://arxiv.org/pdf/2611.39595v2)

作者：Yang, Zhanjiang; Xu, Xinan

出处：arXiv 2026

所读版本：2611.39595v2

所读正文题名：Grounded Recursive Self-Improvement of Robot Agents

所读正文署名顺序：Zhanjiang Yang; Xinan Xu

所读版本日期：2026-12-02

正文印刷日期标记：actual_read_revision_watermark: 2 Dec 2026

first_arxiv_date: 2026-11-29; updated_date: 2026-12-02

[Body](https://arxiv.org/html/2611.39595v2)

**方法重点**：冻结模型只改规则/测量事实，静态门控与成对验证决定继承；元层可改提案方法文本，保护评价集和接受规则。

**机制**：冻结模型只改规则/测量事实，静态门控与成对验证决定继承；元层可改提案方法文本，保护评价集和接受规则。

**任务、设置与指标**：MuJoCo训练/验证/元验证各24题同六技能序列；评价/最终各33题为11其他序列，各3重复；元层每方法3独立内run。

**重点结果**：能力层评价99episode增18—42次成功；元方法三run各自产出成功率的优势未分辨，单侧置换p=0.15/0.10。安全检验2次接触对0，L5未证实。

**训练与搜索预算**：每任务14模型请求，单请求可含多工具调用；20请求另报。请求减少不等墙钟减少，平均52秒对52/56秒；计量单位须分开。

**消融与控制**：变预算、按任务族bootstrap、同模型提案；跨Qwen迁移21→13/99为负。Reflexion-style为作者删减变体，不是原Reflexion完整实现。

**持续改进对象**：可演化规则/事实和提案方法文本

**内环**：训练轨迹→最多3次提案/门控→父子验证各3遍→增≥3且不更不安全才接受

**跨轮反馈与外层边界**：元提案通过元验证可晋升，但仅一晋升步骤且run层收益未确立

**反馈与评价器**：事实数字须出自所引工具结果；最终评价隐藏；工具未观测到的手指几何风险无法仅靠事实门控排除

**比较条件与限制**：仅模拟不是真实机器人；元门控由人类在两次尝试间修改，不能算自主改进。旧H0的两run复用同一评价记录，使episode汇总CI偏强。

**章节与结果表**：§3—9；表2—6；附录E/F/G/H

## Hyperagents

[Paper](https://arxiv.org/abs/2603.19461) · [PDF](https://arxiv.org/pdf/2603.19461v2) · [Code](https://github.com/facebookresearch/Hyperagents)

作者：Zhang, Jenny; Zhao, Bingchen; Yang, Wannan; Foerster, Jakob; Clune, Jeff; Jiang, Minqi; Devlin, Sam; Shavrina, Tatiana

出处：NeurIPS 2026 poster

所读版本：2603.19461v2

所读正文题名：HyperAgents

所读正文署名顺序：Jenny Zhang; Bingchen Zhao; Wannan Yang; Jakob Foerster; Jeff Clune; Minqi Jiang; Sam Devlin; Tatiana Shavrina

正式元数据署名顺序：Jenny Zhang; Bingchen Zhao; Wannan Yang; Jakob Foerster; Jeff Clune; Minqi Jiang; Sam Devlin; Tatiana Shavrina

所读版本日期：2026-11-01

正文印刷日期标记：actual_read_revision_watermark: 1 Nov 2026; manuscript_header: November 3, 2026

first_arxiv_date: 2026-03-19; updated_date: 2026-11-01

[Body](https://arxiv.org/pdf/2603.19461v2)

[Venue](https://neurips.cc/virtual/2026/poster/153670)

**方法重点**：把任务agent与修改任务/元agent的meta-agent放入同一可编辑程序，后代能修改产生下一轮改进的方法；主实验档案、评价和父选择框架仍固定。

**机制**：把任务agent与修改任务/元agent的meta-agent放入同一可编辑程序，后代能修改产生下一轮改进的方法；主实验档案、评价和父选择框架仍固定。

**任务、设置与指标**：各方法五次独立搜索，报告中位数/1000次bootstrap 95%区间；元迁移后冻结meta-agent再生成50个任务agent。迁移源按折扣后代增长挑选，非随机检查点。

**重点结果**：Polyglot搜索50题14.0→34.0%，完整225题8.4→26.7%；不能混用原DGM的14.2→30.7%。转移到IMO的重置实验中，仅转meta-agent的imp@50中位数0.62，均不转0。

**训练与搜索预算**：Polyglot80轮；论文评审/机器人100轮。100轮约33M自修改token不含评价；加每轮约0.506M评价后合计约83.6M，不能只报自修改成本。

**消融与控制**：固定meta-agent、无档案、自定义DGM，以及转移task/meta两组件的2×2重置实验；仅task中位0.10，仅meta0.62，两者0.63，统计单位为五次运行。

**持续改进对象**：任务agent代码与meta-agent自修改程序

**内环**：父代读取诊断/历史→修改任务或元代码→执行评价→入档

**跨轮反馈与外层边界**：后代meta-agent继续生成后代；跨域冻结转移区分元方法与任务组件

**反馈与评价器**：训练/验证挑选后测试；元转移imp@50衡量生成后代的最大提升，不是单个任务最终成功率

**比较条件与限制**：五运行的有限域元迁移不等无界自加速。论文评审初始0含输出接口不合规；主实验不含父选择自改。迁移选择标准会影响效应。

**章节与结果表**：§3—5.2；附录D.2—D.5

## Self-Harness: Harnesses That Improve Themselves

[Paper](https://arxiv.org/abs/2606.09498) · [PDF](https://arxiv.org/pdf/2606.09498v3)

作者：Zhang, Hangfan; Zhang, Shao; Li, Kangcong; Zhang, Chen; Chen, Yang; Zhang, Yiqun; Bai, Lei; Hu, Shuyue

出处：arXiv 2026

所读版本：2606.09498v3

所读正文署名顺序：Hangfan Zhang; Shao Zhang; Kangcong Li; Chen Zhang; Yang Chen; Yiqun Zhang; Lei Bai; Shuyue Hu

所读版本日期：2026-08-20

first_arxiv_date: 2026-06-08; updated_date: 2026-08-20

[Body](https://arxiv.org/html/2606.09498v3)

**方法重点**：同一冻结模型用当前harness提出多个小修改，从经验证的失败簇诊断；候选经双集合门控后合并兼容改动，拒绝分支也保存供后续诊断。

**机制**：同一冻结模型用当前harness提出多个小修改，从经验证的失败簇诊断；候选经双集合门控后合并兼容改动，拒绝分支也保存供后续诊断。

**任务、设置与指标**：Terminal从89筛64题，排除不稳网络/多模态任务；SWE100题67训练33留出；AppWorld180题90/90。论文称held-out的集合反复参与门控，非独立最终盲测。

**重点结果**：Terminal留出集MiniMax40.5→61.9%、Qwen23.8→38.1%、GLM42.9→57.1%；AppWorld Qwen22.5→52.2%，GLM44.4→85.0%。132%为相对变化，非百分点。

**训练与搜索预算**：每候选最多两次尝试；SWE每题3600秒/120工具调用，AppWorld50轮；未统一报告全部提案、拒绝候选、门控与部署的总美元成本。

**消融与控制**：三模型三基准的演化轨迹及候选案例；两次尝试不等独立优化运行，未据此声称元改进器较固定改进器的独立因果优势。

**持续改进对象**：冻结模型的提示、工具与运行harness

**内环**：失败聚类→并行小修改→双集合门控→合并或拒绝

**跨轮反馈与外层边界**：以更新后的harness继续提案，模型与接受规则固定

**反馈与评价器**：环境验证结果；训练及反复使用的留出得分共同决定接受

**比较条件与限制**：接受要求held-in和held-out均不退且至少一方提升，虽不直接给留出轨迹，得分仍向选择器传信息；未见独立第三集合或自适应多检验保证。DeepAgents为SDK，非已确认本方法完整实现。

**章节与结果表**：§3.2—4.3；附录A.2

## EvoRS: On-Policy Self-Evolution of Reward Systems for Open-Ended Reinforcement Learning

[Paper](https://arxiv.org/abs/2609.12459) · [PDF](https://arxiv.org/pdf/2609.12459v1)

作者：Li, Weiyuan; Chen, Aili; Wang, Xintao; Zhang, Yikai; Dong, Qingqing; Xu, Jinghan; Hou, Hongru; Zhao, Wenxuan; Lang, Chengkun; Gao, Jun; Guo, Yuanli; Guo, Hongcheng; Xiao, Yanghua; Yang, Deqing

出处：arXiv 2026

所读版本：2609.12459v1

所读正文题名：EvoRS: On-Policy Self-Evolution of Reward Systems for Open-Ended Reinforcement Learning

所读正文署名顺序：Weiyuan Li; Aili Chen; Xintao Wang; Yikai Zhang; Qingqing Dong; Jinghan Xu; Hongru Hou; Wenxuan Zhao; Chengkun Lang; Jun Gao; Yuanli Guo; Hongcheng Guo; Yanghua Xiao; Deqing Yang

所读版本日期：2026-09-11

正文印刷日期标记：actual_read_revision_watermark: 11 Sep 2026

first_arxiv_date: 2026-09-11; updated_date: 2026-09-11

[Body](https://arxiv.org/html/2609.12459v1)

**方法重点**：奖励系统写为评分准则与组合的DAG，每五步GRPO利用当前策略响应及节点奖励轨迹修改；独立设计模型保持固定，更新间奖励图冻结。

**机制**：奖励系统写为评分准则与组合的DAG，每五步GRPO利用当前策略响应及节点奖励轨迹修改；独立设计模型保持固定，更新间奖励图冻结。

**任务、设置与指标**：944条合成写作指令和5000条角色扮演查询；最终三个外部judge平均。HR/CFR是作者定义的奖励投机与覆盖失败审计，不能视为所有偏差真值。

**重点结果**：WritingBench54.894→57.001，CoSER60.909→65.676；固定最终DAG重训CoSER60.573，只有准则61.155，去历史记忆62.412。

**训练与搜索预算**：Qwen3-4B策略，Qwen3.5-27B奖励，GPT-5.4设计；120步×32提示×4响应，8 A800约24小时/192 GPU小时，离线judge审计另计。写作每步含设计平均801.5秒，对RLAIF511.3秒。

**消融与控制**：固定初始/最终奖励、仅准则与完整DAG，以及去记忆；固定最终奖励无法替代随策略更新的奖励过程，仍需区分更大设计预算。

**持续改进对象**：策略权重及评分准则/组合DAG

**内环**：按当前奖励GRPO→采样策略响应→奖励节点诊断

**跨轮反馈与外层边界**：设计器周期性改图并保留运行内经验；设计模型固定

**反馈与评价器**：同批响应做匹配回放；拒绝不能区分组内响应的图；外部judge用于最终报告

**比较条件与限制**：固定设计器与优化器，不等奖励修改机制也经递归训练；外部多judge不排除共享偏差。匹配RL步数不等匹配总时间，结论范围为写作/角色扮演。

**章节与结果表**：§4—6.3；附录C.1

## Reliable Self-Evolution with Imperfect Proxy Rewards

[Paper](https://arxiv.org/abs/2610.02975) · [PDF](https://arxiv.org/pdf/2610.02975v2) · [Code](https://github.com/MLAI-Yonsei/CISE)

作者：Noh, Kangjun; Kim, Soyu; Song, Kyungwoo

出处：arXiv 2026

所读版本：2610.02975v2

所读正文题名：Reliable Self-Evolution with Imperfect Proxy Rewards.

所读正文署名顺序：Kangjun Noh; Soyu Kim; Kyungwoo Song

所读版本日期：2026-11-17

正文印刷日期标记：actual_read_revision_watermark: 17 Nov 2026

代码固定版本：57abed35f5bbccbe0df06c9fffaf79f1e3bbc633

first_arxiv_date: 2026-10-02; updated_date: 2026-11-17

[Body](https://arxiv.org/html/2610.02975v2)

**方法重点**：用历史数据校准代理奖励区间，把整个区间处于可行域作为候选接受条件；演化中更新假设/校准基函数，不在每步取得昂贵真奖励。

**机制**：用历史数据校准代理奖励区间，把整个区间处于可行域作为候选接受条件；演化中更新假设/校准基函数，不在每步取得昂贵真奖励。

**任务、设置与指标**：GB1事后实验适应度与材料事后DFT核验；生成次数含无效与重复。表2三任务真阳性合计248，正文概述255，保留表格分项，不强行合并。

**重点结果**：GB1同400次原始生成，返回78项中60真阳性18假阳性，precision0.77；三材料任务各200次生成，分别96/103、136/142、16/20为真阳性/返回数。

**训练与搜索预算**：GB1每法400、材料每任务200原始生成；校准、代理预测与后验DFT另有费用，等候选次数不等统一总美元/计算预算。

**消融与控制**：点估计代理→静态/条件区间→演化假设；宽带隙静态区间35TP/0FP到完整96TP/7FP，是覆盖数量与精度权衡，不能概括为永不误接。

**持续改进对象**：候选分子/蛋白/材料、演化假设与区间校准基函数

**内环**：历史校准→生成候选→区间筛选→更新演化假设

**跨轮反馈与外层边界**：固定模型/代理支持候选与反馈表示适应，不是模型权重或外层算法自改

**反馈与评价器**：代理区间为搜索反馈；实验/DFT为后验真值核验，不能用代理自评分替代

**比较条件与限制**：摘要声称全部真阳性与v2正文表格不符，正文仍有假阳性。定理依赖固定独立基函数/iid校准；实际复用历史并适应性改假设，不自动有任意自适应全过程覆盖保证。

**实现入口范围**：src/cise包含校准、在线密度比、搜索与配置

**章节与结果表**：§3.1—4；表1/2；附录A/B

## More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum

[Paper](https://arxiv.org/abs/2610.40758) · [PDF](https://arxiv.org/pdf/2610.40758v1) · [Code](https://github.com/yausankit/clr-bench)

作者：Qiu, Chenjie; Xu, Boyan; Shi, Shaobin; Chen, Bingfeng; Cai, Ruichu; Luo, Dongsheng

出处：arXiv 2026

所读版本：2610.40758v1

所读正文题名：More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum

所读正文署名顺序：Chenjie Qiu; Boyan Xu; Shaobin Shi; Bingfeng Chen; Ruichu Cai; Dongsheng Luo

所读版本日期：2026-10-29

正文印刷日期标记：actual_read_revision_watermark: 29 Oct 2026

代码固定版本：098d2a36cc9cd362ffd63208b998c30376ea3fbe

代码许可：根LICENSE明确许可尚未确定，并说明除适用法律外未授予权利。现有源码可读不等于获得开放复用许可；数据来源条款另行适用。

first_arxiv_date: 2026-10-29; updated_date: 2026-10-29

[Body](https://arxiv.org/html/2610.40758v1)

**方法重点**：隐藏类别课程区分把例外写成长清单与从反馈归纳规则：练习可靠记住成员通过，测试要求排除未见成员且保留相似非成员。

**机制**：隐藏类别课程区分把例外写成长清单与从反馈归纳规则：练习可靠记住成员通过，测试要求排除未见成员且保留相似非成员。

**任务、设置与指标**：10域20链，每链四层共80规则槽；每层最多三次练习。五单元测试含k个单项规则与5−k个干净单元，另报纯单元统计避免混合比例错觉。每链每条件一次运行。

**重点结果**：Luna上ACE/GEPA/动态备忘录仅增1.8—5pp，未胜原始历史泛化；较强Sol上ACE/动态备忘录78.3/78.5%，而ReasoningBank仍过度泛化，不能概括所有方法都受益。

**训练与搜索预算**：六种方法与冻结/原始历史参考；每层固定最多三次练习更新。20链均值不是20个独立优化种子，链条探针认证成本也不等部署费用。

**消融与控制**：冻结、原始历史、类别提示、强弱基座及单元/非成员诊断；TF-GRPO部分配置所有组同分不写经验，需报告学习器实际是否发生更新。

**持续改进对象**：被测方法的playbook、提示、技能或检索记忆

**内环**：隐规则练习→反馈→持久状态更新→未见成员测试

**跨轮反馈与外层边界**：基准检验多层累积与泛化，不把基准本身当已成功递归改进器

**反馈与评价器**：练习显示一个新成员及非成员；测试用未见成员和相似非成员检验泛化

**比较条件与限制**：规则来自已有网页类别，基座需预先知道其成员；结论依赖认证模型与命名约定。将标签解释为真实类别的提示可增14.5—15.5pp，不能把任务指令不清全归咎学习器。

**实现入口范围**：提供课程链来源记录、生成认证与六方法评价程序；固定版本选集保留364个源码/配置/文档/许可文件，完整上游数据和运行环境的覆盖未知。

**章节与结果表**：§3—7；附录A

## EnvHarness: Awakening Static Worlds for Agent Learning

[Paper](https://arxiv.org/abs/2608.19880) · [PDF](https://arxiv.org/pdf/2608.19880v1) · [Code](https://github.com/google-research/envharness)

作者：Huang, Chengsong; Wang, Zifeng; Han, Rujun; Yan, Jun; Chen, Yanfei; CuiZhu, Zoey; Jiang, Ke; Xia, Peng; Yu, Han; Zhuang, Yufan; Ming, Yifei; Pan, Jiaqi; Mishra, Bhavana Dalvi; Huang, Jiaxin; Gokturk, Burak; Pfister, Tomas; Lee, Chen-Yu

出处：arXiv 2026

所读版本：2608.19880v1

所读正文题名：EnvHarness: Awakening Static Worlds for Agent Learning

所读正文署名顺序：Chengsong Huang; Zifeng Wang; Rujun Han; Jun Yan; Yanfei Chen; Zoey CuiZhu; Ke Jiang; Peng Xia; Han Yu; Yufan Zhuang; Yifei Ming; Jiaqi Pan; Bhavana Dalvi Mishra; Jiaxin Huang; Burak Gokturk; Tomas Pfister; Chen-Yu Lee

所读版本日期：2026-08-20

正文印刷日期标记：actual_read_revision_watermark: 20 Aug 2026; manuscript_header: 2026-08-21

代码固定版本：fab7d57441f06b75c73a900e04561d4d7600f361

first_arxiv_date: 2026-08-20; updated_date: 2026-08-20

[Body](https://arxiv.org/html/2608.19880v1)

**方法重点**：在环境接口上重塑初始状态、观察/动作合同和跨环境组合，以当前策略失败诊断构造课程；主自动管线用Stage/Contract，Chain为另行组合实验。

**机制**：在环境接口上重塑初始状态、观察/动作合同和跨环境组合，以当前策略失败诊断构造课程；主自动管线用Stage/Contract，Chain为另行组合实验。

**任务、设置与指标**：ALF训练100；SWE训练100 Lite、测试407非Lite Verified；Office50/172；Spreadsheet训练100、测试299题897实例。外部技能学习与Qwen3-8B GRPO分别报告。

**重点结果**：三运行ALFWorld OOD61.4→70.4%、SWE49.88→52.58%、OfficeQA54.4→56.2%；ALF权重RL的ID81.4→87.9%，OOD89.6→88.8%下降。

**训练与搜索预算**：构造读5条rollout，每修订再验证5条、最多5修订；300环境按六批50动态构造，技能累积47.67→54.79%。最终更少执行步不包含环境构造、拒绝及训练费用。

**消融与控制**：原环境/重塑、随机/定向、组件与组合；单Chain成功49.63略低原49.88但更省步，组合54.30，性能和效率须分列。

**持续改进对象**：训练环境接口包装和由课程更新的技能/策略

**内环**：策略rollout→设计器诊断→环境包装→新rollout验证

**跨轮反馈与外层边界**：按当前策略弱点分批再造课程；设计器和外层学习算法固定

**反馈与评价器**：底层原任务验证器，组合场景另构复合奖励；独立测试区分ID/OOD

**比较条件与限制**：保留原验证器不等任务语义完全不变，Chain还组合新奖励；五次新验证不是形式有效性保证。部分设置转移下降，不能笼统声称全域持续获益。

**实现入口范围**：环境包装、代理、ALFWorld/Web等桥接及构造流程

**章节与结果表**：§2—5；附录E.1/E.3

## Prime Agent: A Self-Improving RLM Harness

[Paper](https://arxiv.org/abs/2608.23552) · [PDF](https://arxiv.org/pdf/2608.23552v1) · [Code](https://github.com/PrimeIntellect-ai/prime-agent)

作者：Karten, Seth; Zhang, Alex L.; Thomas, Kevin; Müller, Sebastian; Bakouch, Elie; Auras, Daniel; Senghaas, Mika; Obeid, Fares; Dunas, Konstantin; Hagemann, Johannes; Jaghouar, Sami

出处：arXiv 2026

所读版本：2608.23552v1

所读正文题名：Prime Agent: A Self-Improving RLM Harness

所读正文署名顺序：Seth Karten; Alex L. Zhang; Kevin Thomas; Sebastian Müller; Elie Bakouch; Daniel Auras; Mika Senghaas; Fares Obeid; Konstantin Dunas; Johannes Hagemann; Sami Jaghouar

所读版本日期：2026-08-24

正文印刷日期标记：actual_read_revision_watermark: 24 Aug 2026; first_published_as_printed: August 5, 2026; current_version_as_printed: August 24, 2026

代码固定版本：5efc589ffbd7b0017685b657059c321b304a5500

first_arxiv_date: 2026-08-24; updated_date: 2026-08-24

[Body](https://arxiv.org/html/2608.23552v1)

**方法重点**：持久Python执行、异步子agent与版本化长期笔记/技能，使冻结模型在长任务中修改后续工作方式；基础提示保持不可变。

**机制**：持久Python执行、异步子agent与版本化长期笔记/技能，使冻结模型在长任务中修改后续工作方式；基础提示保持不可变。

**任务、设置与指标**：ARC等横向高分含外部参考与本地重跑差异，不能当同预算harness因果提升。Factorio633个深度1子agent、149波、最多7并行，主要为浅层广度。

**重点结果**：nanoGPT三模型18次运行、每配置2—3种子，最终差异相对噪声小；Factorio单次七天运行达24/196技术及高级电路71%进度，非多运行可靠性结论。

**训练与搜索预算**：Factorio单次约23.4M输出token/七天；需计主agent、子agent、持久状态与失败调用。墙钟和token预算不等，更多实验次数不自动转化更好最终产物。

**消融与控制**：多模型/不同harness的任务比较与重复nanoGPT实验；ARC宣传数字的跨来源基线、长程单轨迹不能替代匹配种子的独立对照。

**持续改进对象**：外部版本化notes/facts/skills/specs与任务执行状态

**内环**：任务执行与子agent协作→发现局限→提交持久修订

**跨轮反馈与外层边界**：回合边界加载新经验；模型权重、基础提示和运行核心固定

**反馈与评价器**：任务环境与已有验证流程；工具越权式利用案例提示成功指标并非总与预期目标对齐

**比较条件与限制**：RLM递归调用不等改进器递归升级；一Factorio运行通过RCON生成资源并把利用方式写入技能，反作弊心跳未拦截，持久改进也可持久化投机。

**实现入口范围**：Rust运行核心、Python RLM持久执行与技能/异步通信；仓库持续开发，不假定当前快照与论文全部历史实验相同。

**章节与结果表**：§2.2—2.6；§3.1/3.3—3.5

## Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation

[Paper](https://arxiv.org/abs/2310.02304) · [PDF](https://arxiv.org/pdf/2310.02304v3) · [Code](https://github.com/microsoft/stop)

作者：Zelikman, Eric; Lorch, Eliana; Mackey, Lester; Kalai, Adam Tauman

出处：COLM 2024

所读版本：2310.02304v3

所读正文署名顺序：Eric Zelikman; Eliana Lorch; Lester Mackey; Adam Kalai

所读版本日期：2024-08-16

代码固定版本：0d6780c54306b2486dd36e9c4ae9b49aceb27ea4

first_arxiv_date: 2023-10-03; updated_date: 2024-08-16

[Body](https://arxiv.org/pdf/2310.02304v3)

[Venue](https://2024.colmweb.org/AcceptedPapers.html)

**方法重点**：种子代码改进器调冻结语言模型生成候选，再把改进器自身作为待改代码；元效用为它在下游程序上带来的平均效用。

**机制**：种子代码改进器调冻结语言模型生成候选，再把改进器自身作为待改代码；元效用为它在下游程序上带来的平均效用。

**任务、设置与指标**：10bit LPN，20元训练实例、50独立测试实例；同问题五副本缓和随机性。迁移成绩来自选中的改进器，不是所有后代均值。

**重点结果**：五个独立STOP运行在1—3轮内提升，非每轮单调；选中T=4后的改进器迁移五新任务，其中3-SAT21.2→75.1%、MaxCut58.7→74.2%。

**训练与搜索预算**：模型/utility调用设上限，元效用会嵌套多个下游评价；应计全层搜索和效用调用，不能只报最终解码费用。该项不据未统一换算的数字构造美元比较。

**消融与控制**：独立元训练/测试，五搜索轨迹及跨五新任务迁移；元效用提示不直接暴露下游任务内容，但反馈依然是由特定元训练分布定义。

**持续改进对象**：调用模型的代码改进器及被优化程序

**内环**：提案程序→下游效用评价→保留候选

**跨轮反馈与外层边界**：改进器优化自身，所得改进器继续产生修改；语言模型与元效用固定

**反馈与评价器**：下游utility聚合为元utility；独立LPN测试与跨任务迁移区分训练效用

**比较条件与限制**：固定GPT-4与效用框架；作者将其与完整模型权重RSI区分。有限任务/迭代不证明自加速，沙箱尝试不能给形式安全保证。

**实现入口范围**：种子/改进器、模型封装及多下游utility、迁移评估

**章节与结果表**：§4—5；附录H/K

## Absolute Zero: Reinforced Self-play Reasoning with Zero Data

[Paper](https://arxiv.org/abs/2505.03335) · [PDF](https://arxiv.org/pdf/2505.03335v3) · [Code](https://github.com/LeapLabTHU/Absolute-Zero-Reasoner)

作者：Zhao, Andrew; Wu, Yiran; Yue, Yang; Wu, Tong; Xu, Quentin; Yue, Yang; Lin, Matthieu; Wang, Shenzhi; Wu, Qingyun; Zheng, Zilong; Huang, Gao

出处：NeurIPS 2025

所读版本：2505.03335v3

所读正文题名：Absolute Zero: Reinforced Self-play Reasoning with Zero Data

所读正文署名顺序：Andrew Zhao; Yiran Wu; Yang Yue; Tong Wu; Quentin Xu; Yang Yue; Matthieu Lin; Shenzhi Wang; Qingyun Wu; Zilong Zheng; Gao Huang

正式元数据署名顺序：Andrew Zhao; Yiran Wu; Tong Wu; Quentin Xu; Yang Yue; Matthieu Lin; Shenzhi Wang; Qingyun Wu; Zilong Zheng; Gao Huang

所读版本日期：2025-10-16

正文印刷日期标记：actual_read_revision_watermark: 16 Oct 2025; manuscript_header: October 17, 2025

first_arxiv_date: 2025-05-06; updated_date: 2025-10-16

[Body](https://arxiv.org/html/2505.03335v3)

[Venue](https://papers.nips.cc/paper_files/paper/2025/hash/9837dc00ff67d176373268ed48042d49-Abstract-Conference.html)

**方法重点**：一个策略同时提出与解决代码三元组中的演绎、归纳、溯因任务，用执行器验证任务与答案，按当前可解难度自造强化学习课程。

**机制**：一个策略同时提出与解决代码三元组中的演绎、归纳、溯因任务，用执行器验证任务与答案，按当前可解难度自造强化学习课程。

**任务、设置与指标**：三代码基准HumanEval+/MBPP+/LCB及六数学集，贪心解码；基础模型已有预训练。无人工RL任务/标签不等从零预训练、没有环境先验或没有模型生成种子。

**重点结果**：Qwen2.5-Coder7B总体40.2→50.4%，数学23.9→39.1%；总体为代码均值与数学均值再平均，不是九基准等权平均。Base的HumanEval+73.2→71.3%仍下降。

**训练与搜索预算**：批量64×六角色/任务组合，学习率1e-6；主7B及3B/14B/Llama8B扩展。生成种子缓冲、执行校验、提案与解答训练都应计入，未将单项训练数字冒充统一总成本。

**消融与控制**：Base全系统46.8，对仅solver45.4、仅演绎43.3、去归纳43.8、去参考答案43.8；显示角色/任务组合收益，不等全域能力均提升。

**持续改进对象**：共享策略权重、自产课程与任务缓冲

**内环**：提案代码任务→执行验证→解答→TRR++更新

**跨轮反馈与外层边界**：策略变化带动可解边界及下一批课程变化；奖励/训练程序固定

**反馈与评价器**：代码执行检查与难度奖励；最后用外部代码/数学集评价迁移

**比较条件与限制**：执行器只覆盖代码可验证子域；奖励与优化算法固定，提出任务不等自主改写学习算法。arXiv v3作者序列重复Yang Yue，官方会议作者表为10项，分别保留来源口径。

**章节与结果表**：§3.1—3.3；§4.1—4.2；表1/2

## R-Zero: Self-Evolving Reasoning LLM from Zero Data

[Paper](https://arxiv.org/abs/2508.05004) · [PDF](https://arxiv.org/pdf/2508.05004v4) · [Code](https://github.com/Chengsong-Huang/R-Zero)

作者：Huang, Chengsong; Yu, Wenhao; Wang, Xiaoyang; Zhang, Hongming; Li, Zongxia; Li, Ruosen; Huang, Jiaxin; Mi, Haitao; Yu, Dong

出处：ICLR 2026

所读版本：2508.05004v4

所读正文署名顺序：Chengsong Huang; Wenhao Yu; Xiaoyang Wang; Hongming Zhang; Zongxia Li; Ruosen Li; Jiaxin Huang; Haitao Mi; Dong Yu

正式元数据署名顺序：Huang, Chengsong; Yu, Wenhao; Wang, Xiaoyang; Zhang, Hongming; Li, Zongxia; Li, Ruosen; Huang, Jiaxin; Mi, Haitao; Yu, Dong

所读版本日期：2026-02-13

代码固定版本：5699329d018d79535b7910abdedf5a6eebf355fd

first_arxiv_date: 2025-08-07; updated_date: 2026-02-13; formal_publication_date: 2026-04-20; formal_publication_month: 2026-04

[Body](https://arxiv.org/html/2508.05004v4)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d49b9aacebda61051166335af6fd3061-Abstract-Conference.html)

**方法重点**：同一基座初始化独立Challenger/Solver，轮流GRPO；用solver十次回答的多数一致性生成伪标签，并把挑战难度保持在解答边界附近。

**机制**：同一基座初始化独立Challenger/Solver，轮流GRPO；用solver十次回答的多数一致性生成伪标签，并把挑战难度保持在解答边界附近。

**任务、设置与指标**：Qwen3-4/8B与Llama系OctoThinker；多数标签不是独立真值。表3消融全系统49.07与表1的49.93口径不同，正文8B概述亦与表1不同，不拼成单条曲线。

**重点结果**：v4表1 Qwen3-4B数学42.57→49.93%，表2一般推理26.34→31.15%；不沿用摘要的+6.49/+7.54。4B多轮到第三次后明显下降，0.6B更早崩塌。

**训练与搜索预算**：十次回答估一致性，筛3—7次多数命中，8000题池/轮；表列45训练步并按15步检查。挑战器、采样过滤、solver训练均纳成本，不能只计solver步数。

**消融与控制**：表3去挑战器训练45.01、去重复惩罚45.76、去过滤47.35，对该表全系统49.07；不得以另一表终点计算消融差。

**持续改进对象**：挑战器与solver权重和自产题目课程

**内环**：solver一致性标注→挑战器按难度训练→筛题→solver训练

**跨轮反馈与外层边界**：双模型交替共演化，难度奖励与多数规则保持固定

**反馈与评价器**：十回答多数伪标签、重复惩罚与难度三角奖励；外部基准显示后期退化

**比较条件与限制**：自产数据依赖预训练知识；多数共识可自我强化错误，模型大只能延后而非消除迭代坍缩。固定GRPO/规则不是学习算法的自重写。

**实现入口范围**：挑战器/solver训练配置、数据生成、奖励与评价代码

**章节与结果表**：§2—4.2；表1—3；附录B

## Self-Upgrading Embodied Agents

[Paper](https://arxiv.org/abs/2611.31117) · [PDF](https://arxiv.org/pdf/2611.31117v2)

作者：Fan, Jiajun; He, Neil; Zheng, Qinglong; Yang, Changyi; Wei, Tong; Mao, Andy; Li, Zetian; Cheng, Chaoran; Ren, Hui; Guo, Ruihan; Zhong, Xianrui; Yu, Xizheng; Li, Jingyuan; Zhu, Xi; Liang, Kaiqu; Xu, Chang; Qian, Zun; Xiong, Zidi; Zhao, Yuezhu; Huang, Xu; Liu, Ge

出处：arXiv 2026

所读版本：2611.31117v2

所读正文题名：Self-Upgrading Embodied Agents

所读正文署名顺序：Jiajun Fan; Neil He; Qinglong Zheng; Changyi Yang; Tong Wei; Andy Mao; Zetian Li; Chaoran Cheng; Hui Ren; Ruihan Guo; Xianrui Zhong; Xizheng Yu; Jingyuan Li; Xi Zhu; Kaiqu Liang; Chang Xu; Zun Qian; Zidi Xiong; Yuezhu Zhao; Xu Huang; Ge Liu

所读版本日期：2026-12-02

正文印刷日期标记：actual_read_revision_watermark: 2 Dec 2026; manuscript_header: November 21, 2026

first_arxiv_date: 2026-11-23; updated_date: 2026-12-02

[Body](https://arxiv.org/html/2611.31117v2)

**方法重点**：冻结外层夜间协议，让具身语言agent读取自身权重/隐状态，并通过CPU Python直接写参数；最终保留一处由隐状态方向构成的秩一变换，无反向传播。

**机制**：冻结外层夜间协议，让具身语言agent读取自身权重/隐状态，并通过CPU Python直接写参数；最终保留一处由隐状态方向构成的秩一变换，无反向传播。

**任务、设置与指标**：3553训练任务含300确认保留；固定留出任务×48配对新种子。48种子不是48次独立发现权重编辑；四夜仅一次编辑保留，4B/9B单夜无保留。

**重点结果**：ALFWorld留出完成率41.6→45.2%，任务bootstrap 95%区间的增益1.9—5.2pp；无动作步45.9→39.5，token约15.1k→13.9k。

**训练与搜索预算**：每夜至多20轮forward，可使用最多256确认任务；约60交互轮/40程序，单GPU数小时。行动每步512 token/最多50步。夜间搜索与最终行动节省分列。

**消融与控制**：参数/方向与作用位置检查，配对种子置换及任务bootstrap，较小模型尝试；文本具身环境不等物理机器人迁移。

**持续改进对象**：开放的模型权重张量（排除嵌入、输出和最终归一化）

**内环**：读取参数/隐状态→提出并测试直接权重写入→确认或撤回

**跨轮反馈与外层边界**：四夜沿用所留编辑，但外层协议固定并含人工实验协议调整

**反馈与评价器**：ALF训练/确认反馈供夜间搜索，独立房间任务最终配对测试

**比较条件与限制**：被保留的是27B层16线性注意力输出矩阵的一次变换；后续尝试撤回，不能据此声称无限升级。人类在第二夜改变确认测试协议，不能算agent自主修改验证机制。

**章节与结果表**：§3—4.2；§4.6—4.8；附录D

## RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents

[Paper](https://arxiv.org/abs/2611.01736) · [PDF](https://arxiv.org/pdf/2611.01736v1)

作者：Qu, Wanying; Fan, Zhiyuan; Liu, Jiyao; Zhou, Jiang; Shen, Jianghan; Fu, Yanwei; Liu, Dongrui

出处：arXiv 2026

所读版本：2611.01736v1

所读正文题名：RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents

所读正文署名顺序：Wanying Qu; Zhiyuan Fan; Jiyao Liu; Jiang Zhou; Jianghan Shen; Yanwei Fu; Dongrui Liu

所读版本日期：2026-11-01

first_arxiv_date: 2026-11-01; updated_date: 2026-11-01

[Body](https://arxiv.org/html/2611.01736v1)

**方法重点**：环境版本化模型、harness与持久研究状态；Self把被接纳的目标agent变为下一轮Improver，Teacher由固定外部强模型修改目标。

**机制**：环境版本化模型、harness与持久研究状态；Self把被接纳的目标agent变为下一轮Improver，Teacher由固定外部强模型修改目标。

**任务、设置与指标**：Qwen3.8-27B初始；198 GPQA、30 AIME26、SimpleQA500子集avg@3；Terminal89用pass@3，括号为三次全过比例，不能互换。每目标设置仅少数单条优化轨迹。

**重点结果**：开放Self的GPQA65.2→73.2%，SimpleQA82→77.2%下降；知识导向Self经48例两epoch SFT使SimpleQA82→88%，同时GPQA65.2→53%。

**训练与搜索预算**：每设置10轮×3小时=30小时分配上限；实际Self24.9—28.95小时、Sol1.19—1.27、Astra3.91—6.97，等分配并非等实际投入。仅两个Self轨迹发生模型权重更新。

**消融与控制**：Self/两Teacher及开放/能力目标/显式benchmark反馈三设置；反馈权限不同应逐设置比较，不能跨设置汇总为统一自主增益。

**持续改进对象**：模型权重、harness、持久研究状态

**内环**：Improver修改→Host校验可执行性→接纳新版本→评价

**跨轮反馈与外层边界**：Self以接纳版本担任下一轮Improver，Teacher固定；Host评价与版本服务受保护

**反馈与评价器**：只有benchmark-guided设置给正式分数；均可本地诊断，能力退化不是Host自动拒绝条件

**比较条件与限制**：Host接受只要求版本有效且可执行，不保证能力提高；退化也可传到下一轮。三次评价不是三次独立优化运行；48训练例审计含3轻微问题/2缺陷，不是完全正确数据。

**章节与结果表**：§3—4.5；附录A/B

## Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses

[Paper](https://arxiv.org/abs/2608.08466) · [PDF](https://arxiv.org/pdf/2608.08466v1) · [Code](https://github.com/TailinZhou/hsi)

作者：Zhou, Tailin

出处：arXiv 2026

所读版本：2608.08466v1

所读正文题名：Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses

所读正文署名顺序：Tailin Zhou

所读版本日期：2026-08-09

代码固定版本：97a022b9a9c260c0498806fc9826ebf22e753ed9

first_arxiv_date: 2026-08-09; updated_date: 2026-08-09

[Body](https://arxiv.org/html/2608.08466v1)

**方法重点**：任务harness、evolver策略和meta-evolver分层；同一冻结模型分上下文修改任务代码及改进策略，meta-evolver执行模板作为固定外锚。

**机制**：任务harness、evolver策略和meta-evolver分层；同一冻结模型分上下文修改任务代码及改进策略，meta-evolver执行模板作为固定外锚。

**任务、设置与指标**：BALROG五环境Setup A为同任务重采样种子；Baba各子域20%留出，Advanced三题排除。测试表SD跨任务，不是多次独立演化方差，初始基线另三运行。

**重点结果**：Baba留出BreakStop元层开启0.98略低关闭1.00，GoTo1.00对0.9636，Make0.3625对0.3375；NLE少有增益，不能笼统称每任务元改进均有效。

**训练与搜索预算**：五外轮，每轮至多80 ReAct步；执行thinking-off、改进/元改进thinking-on。LCB用均值减0.5标准差/√n，搜索常n=1，不是可靠统计置信保证。

**消融与控制**：元层开/关、各环境与Baba未见子任务；相同骨干与思考配置控制任务执行能力，但不将跨任务SD当优化运行误差条。

**持续改进对象**：任务harness代码、evolver策略及最终选择规则

**内环**：任务执行→commit评价→局部evolver修订

**跨轮反馈与外层边界**：meta层改evolver策略，冻结meta执行模板不自改

**反馈与评价器**：环境奖励与LCB式候选选择；同任务新种子与未见子任务两种泛化口径分开

**比较条件与限制**：Crafter最好第四轮而第五轮回退，部署选最好不等单调提升。公共榜单跨基座仅为背景；模型与meta外锚固定，元层优势和搜索方差仍有限。

**实现入口范围**：分层演化入口、初始策略、环境任务配置与评价程序；外部API与环境需另行配置。

**章节与结果表**：§3—4.2；Setup A/B与元层消融表

## HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses

[Paper](https://arxiv.org/abs/2610.32813) · [PDF](https://arxiv.org/pdf/2610.32813v3) · [Code](https://github.com/microsoft/HarnessMinusMinus)

作者：Jiang, Yuhua; Xu, Chang; Gao, Feifei; Zhao, Li

出处：arXiv 2026

所读版本：2610.32813v3

所读正文题名：HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses

所读正文署名顺序：Yuhua Jiang; Chang Xu; Feifei Gao; Li Zhao

所读版本日期：2026-11-28

代码固定版本：03724aae4c43e4452563794a904081797e5336fb

first_arxiv_date: 2026-10-23; updated_date: 2026-11-28

[Body](https://arxiv.org/html/2610.32813v3)

**方法重点**：用可执行决策图、收据条件守卫和回调替换减少重复模型调用；RSI专节与附录提供人工演化序列及自主候选全拒绝的对照，作为评价/成本研究收录。

**机制**：用可执行决策图、收据条件守卫和回调替换减少重复模型调用；RSI专节与附录提供人工演化序列及自主候选全拒绝的对照，作为评价/成本研究收录。

**任务、设置与指标**：附录A八轮32题训练序列明确不是自主优化器；人类据训练反馈修改提示/定位。附录H为32训练/32验证/96测试场景，三次执行；最终差异区间含0。

**重点结果**：MiniWoB第八轮同29/32成功，持久图1.51k→1.06k执行token，省29.83%（任务bootstrap区间18.84—39%）。工业harness自主提案均未通过验证，最终保留种子。

**训练与搜索预算**：整episode输入/输出及缓存token包含作者图生成、选择、失败、回退；离线研究/优化/验证成本另账。执行省token不能单独证明搜索后净省成本。

**消融与控制**：相同冻结图有/无跨工具持久化，任务bootstrap；工业受保护验证拒绝候选后对相同种子重新执行，展示随机执行差异。

**持续改进对象**：执行决策图、动作/参数与回调调度

**内环**：图生成→收据守卫→复用固定动作→证书与成本记账

**跨轮反馈与外层边界**：人工序列与自主候选研究分开；后者未接受任何新harness，不能宣称完成递归升级

**反馈与评价器**：任务成功与全episode成本；训练/验证/测试分离，受保护验证可拒绝全部候选

**比较条件与限制**：守卫通过只说明执行前提/来源匹配，不保证语义正确。人工八轮的34.38→90.63%不能作为自主RSI成功；两自主优化候选被拒，不应只呈现最终正点估计。

**实现入口范围**：执行决策图、评价/成本/统计模块与案例；README宣传与v3论文研究身份分别记录，不将人工序列当自主搜索。

**章节与结果表**：§4—5.6；附录A/H

## HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs

[Paper](https://arxiv.org/abs/2610.26770) · [PDF](https://arxiv.org/pdf/2610.26770v2) · [Code](https://github.com/pzs19/HarnessPro)

作者：Pan, Zhuoshi; Feng, ZhiYuan; Cen, Yukuo; Lin, Honglin; Lu, Junru; Chen, Zhongxia; Yang, Shuo; Zhao, H. Vicky; Tang, Jie

出处：arXiv 2026

所读版本：2610.26770v2

所读正文题名：HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs

所读正文署名顺序：Zhuoshi Pan; ZhiYuan Feng; Yukuo Cen; Honglin Lin; Junru Lu; Zhongxia Chen; Shuo Yang; H. Vicky Zhao; Jie Tang

所读版本日期：2026-10-20

代码固定版本：711d5245896a61806df2e54533b494c865c1075c

first_arxiv_date: 2026-10-19; updated_date: 2026-10-20

[Body](https://arxiv.org/html/2610.26770v2)

**方法重点**：从任务描述和初始轨迹自造测试、诊断失败与费用，递归改harness并保留Lite/Medium/Heavy Pareto候选；搜索不取官方答案，但生成测试仍是代理。

**机制**：从任务描述和初始轨迹自造测试、诊断失败与费用，递归改harness并保留Lite/Medium/Heavy Pareto候选；搜索不取官方答案，但生成测试仍是代理。

**任务、设置与指标**：DPP取10训练任务，其他划验证/最终测试；Terminal测试59、SWE Pro100、ProgramBench100。Terminal/SWE三执行运行、Program两次，不默认等独立元优化运行。

**重点结果**：Terminal GPT Heavy80.8±1.0%对Vanilla69.5，执行美元0.72对0.89；SWE Heavy80.7%但1.97美元高于Vanilla1.88；ProgramBench69.6为测试通过比例，非整程序成功率。

**训练与搜索预算**：每epoch每训练题三rollout，Terminal/SWE三epoch、Program四；至少生成测试、候选、验证和部署四类费用。报告模型价加权执行费用及不含评分延迟，不是全部搜索总账。

**消融与控制**：表3删planner使SWE Medium79→73%，执行费1.26→1.42美元；删测试生成器为69%/1.37美元。RHO动态路由或预算hook省费但SWE性能下降，单个省费技巧不复制完整收益。

**持续改进对象**：提示、工具与运行策略harness及Pareto候选集

**内环**：轨迹诊断/成本计划→修改→自生成测试代理评价

**跨轮反馈与外层边界**：多epoch沿用更新的harness继续搜索，优化器与生成测试流程固定

**反馈与评价器**：搜索只看任务描述/初始轨迹的生成测试，最终官方测试；代理不退不保证官方分数不退

**比较条件与限制**：相比RHO的执行Pareto优势不等对Vanilla在所有基准均更便宜。相同epoch不等相同调用成本；迭代图展示测试曲线，不能仅据此断言用于选择，亦不能假定完全未曾监测。

**实现入口范围**：已发现的多基准/模型harness及runtime hooks、评价脚本；README可见部署产物，不把有脚本等同完整自监督搜索器复现。

**章节与结果表**：§3—5.5；附录A

## Trustworthy Recursive Self-Improvement with Statistical Guarantees

[Paper](https://arxiv.org/abs/2611.10787) · [PDF](https://arxiv.org/pdf/2611.10787v1)

作者：Gao, Zihe; Qi, Zhengling; Cui, Yifan

出处：arXiv 2026

所读版本：2611.10787v1

所读正文题名：Trustworthy Recursive Self-Improvement with Statistical Guarantees

所读正文署名顺序：Zihe Gao; Zhengling Qi; Yifan Cui

所读版本日期：2026-11-07

first_arxiv_date: 2026-11-07; updated_date: 2026-11-07

[Body](https://arxiv.org/html/2611.10787v1)

**方法重点**：把候选接受写成跨轮在线多重检验，以序贯e值和验证样本重用修正控制错误接受比例；固定LLM在当前轮验证前分配检验预算，算法与提案器不自改。

**机制**：把候选接受写成跨轮在线多重检验，以序贯e值和验证样本重用修正控制错误接受比例；固定LLM在当前轮验证前分配检验预算，算法与提案器不自改。

**任务、设置与指标**：HotpotQA/DROP/APPS×两模型，五种子，30外轮；20初始题、200验证池每轮最多40、300终评题。经验FER0包含平局，理论FERε只管超容忍损失，分母均为已接受更新。

**重点结果**：六个模型/任务设置，接受的非改进更新比例由Greedy平均45.59%降至2.78%；最高回撤0.27pp，对Greedy8.48pp。Hotpot/DeepSeek去LLM分配终分44.91→43.78%。

**训练与搜索预算**：每轮三提案先用20旧题筛选；验证即使提前过阈仍收集40题供后续公平反馈。单次solver调用，分配器最多4096输出token；早停不等本实验节省全部验证开销。

**消融与控制**：Greedy/PACE/两FWER门控、q/ε/β与去LLM分配；过保守方法几乎全拒。独立100题过拟合压力实验中固定20验证题得分上升而测试后退，不能拿验证曲线证进步。

**持续改进对象**：固定算子菜单内harness组件与候选接受决策

**内环**：历史→三候选筛选→父子配对验证→序贯检验接受或保留

**跨轮反馈与外层边界**：跨轮更新检验预算和验证曝光记录，提案/检验机制固定

**反馈与评价器**：验证反馈用于下一轮；300终评只报告。统计保证依赖条件偏差假设，经验FER0是另一个更严诊断

**评价权限**：重复200验证池反馈；300终评只报告

**验收规则**：e值越该项阈值且结构有效；不拒所有小损失

**独立重复单位**：五种子/设置

**总成本口径**：三提案筛选、全部40验证反馈和部署均应计；实验早停不免完整40题采集

**比较条件与限制**：默认ε=0.10容忍10个百分点内损失，q=0.30；定理不是每步无回退。重用条件偏差须由β上界覆盖，β=0.01未给数据校准保证；功效极限还要求固定T、n/N→0。初始harness人为埋入弱点。

**章节与结果表**：§3—7；附录G/H/I

## SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents

[Paper](https://arxiv.org/abs/2611.02797) · [PDF](https://arxiv.org/pdf/2611.02797v1) · [Code](https://github.com/theseus-labs-rsi/SelfImprove-Bench)

作者：Xu, Bangrui; Yang, Jie; Chen, Sidi; Zhou, Xuanhe; Qiu, Jiantao; Yang, Qianyu; Wang, Zijie; Wu, Fan; Wen, Zhoufutu

出处：arXiv 2026

所读版本：2611.02797v1

所读正文题名：SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents

所读正文署名顺序：Bangrui Xu; Jie Yang; Sidi Chen; Xuanhe Zhou; Jiantao Qiu; Qianyu Yang; Zijie Wang; Fan Wu; Zhoufutu Wen

所读版本日期：2026-11-02

代码固定版本：569438708d3de1989ba9cbcd0667bf79d2cc5d30

first_arxiv_date: 2026-11-02; updated_date: 2026-11-02

[Body](https://arxiv.org/html/2611.02797v1)

**方法重点**：程序生成游戏实例，把同题回放、同难度未见实例、更难实例、同类新游戏、跨能力游戏分为G0—G4，并分析修改究竟落在任务还是改进过程。

**机制**：程序生成游戏实例，把同题回放、同难度未见实例、更难实例、同类新游戏、跨能力游戏分为G0—G4，并分析修改究竟落在任务还是改进过程。

**任务、设置与指标**：六游戏、探索/规划/推理三类；ACE/AHE/HyperAgents，GPT-5.6 Sol/Opus5.5和运行harness设置分开。HCI为相对可提升空间指标，可超过100%，不是成功率。

**重点结果**：18方法/任务对中8对回放退化、16对同难度留出为正；G4八方向五正。915条最终保留意见中87.9%改提示/记忆、12.1%改执行harness，无一修改改进器。

**训练与搜索预算**：每个非回放执行后才触发修改，候选在该held-in实例上验证，回放不触发修改；逐配置轨迹预算不等统一总美元。未据18方法/任务对假定18独立随机搜索种子。

**消融与控制**：跨难度/游戏方向、骨干与初始harness、混合任务调度及执行层修订；同题提高、跨游戏提高和元机制修改分别评价。类别内转移也可能相反方向一正一负。

**持续改进对象**：被测方法的记忆、提示、任务harness及可选元层

**内环**：任务执行→标准反馈→工作区修改→同实例候选筛选

**跨轮反馈与外层边界**：保存状态后跨G0—G4复评；主实验没有观察到改进器修改

**反馈与评价器**：修改只取held-in反馈，held-out池不供选择；G0重放和G1新实例不能混称泛化

**评价权限**：held-in给轨迹/分数；held-out不供修改

**验收规则**：方法自身接受规则，同held-in实例对候选测评

**独立重复单位**：未将方法/任务对当独立搜索种子

**总成本口径**：任务执行、候选回测和修改开销分别记录，未统一总美元

**比较条件与限制**：独立描述哈希包含seed，保证描述去重但不保证底层游戏状态不同。100条标注人工复核见过机器标签，88%/99%一致为复核后结果，非盲评；96%功能重叠非完整标签准确率。

**实现入口范围**：六游戏生成/运行、三方法适配和轨迹分析程序

**章节与结果表**：§3—4；附录A

## Evaluation-Free Recursive Self-Improvement for Coding Agents

[Paper](https://arxiv.org/abs/2611.21056) · [PDF](https://arxiv.org/pdf/2611.21056v1)

作者：Ren, Zhe; Rong, Guowei; Chen, Yimeng; Li, Nanbo; Piękos, Piotr; Ostaszewski, Mateusz; Guo, Dandan; Schmidhuber, Jürgen

出处：arXiv 2026

所读版本：2611.21056v1

所读正文题名：Evaluation-Free Recursive Self-Improvement for Coding Agents

所读正文署名顺序：Zhe Ren; Guowei Rong; Yimeng Chen; Li Nanbo; Piotr Piękos; Mateusz Ostaszewski; Dandan Guo; Jürgen Schmidhuber

所读版本日期：2026-11-16

正文印刷日期标记：2026-11-17

first_arxiv_date: 2026-11-16; updated_date: 2026-11-16

[Body](https://arxiv.org/html/2611.21056v1)

**方法重点**：同父代独立实现多种改动，再读实现协调互补/冲突机制，重实现为单一后代；演化中不读取下游任务结果，编译/导入/接口和smoke检查只验有效性。

**机制**：同父代独立实现多种改动，再读实现协调互补/冲突机制，重实现为单一后代；演化中不读取下游任务结果，编译/导入/接口和smoke检查只验有效性。

**任务、设置与指标**：60题Pro，另两基准子集冻结转移；后代与探索者曲线为事后评价，不供演化。一次轨迹五接受中两次任务回退，合法性门控不保证能力增加。

**重点结果**：DeepSeek三完整搜索均值：Pro60.0→85.6%，Verified64→73.3%、Polyglot64→69.3%；Qwen基线各仅一次搜索，不能与ELITE三运行等精度比较。

**训练与搜索预算**：10代、每代7探索、最多7并行，DeepSeek约4.90小时/8美元；DGM43.15小时、HGM15.66小时但并发与停止预算不同。事后额外评测成本不计这笔演化账，零候选任务评估不等零总成本。

**消融与控制**：整合对单子选择、联合直接实现、去假设/去有效性检查；完整三域平均76.1%，去检查52.0%。K9 Pro更高88.9但平均75.6低于K7的76.1，并非越宽越好。

**持续改进对象**：可执行任务与自修改agent的代码harness

**内环**：代码局限诊断→同父代独立实现→有效性检查→机制整合

**跨轮反馈与外层边界**：有效后代接替父代继续10代；没有下游任务得分门控

**反馈与评价器**：演化只用代码及操作有效性；所有性能曲线事后测，结构有效不等任务正确

**评价权限**：演化不看下游任务结果；结构/操作检查可见

**验收规则**：编译/接口/smoke有效后保留，不要求性能胜父代

**独立重复单位**：DeepSeek三完整搜索/方法；Qwen ELITE三、基线各一

**总成本口径**：演化账包含编写/检查/整合；事后性能分析/终评另计

**比较条件与限制**：主比较为方法特定预算而非匹配计算；固定模型实现知识及保护检查仍是先验。选优型消融大多单次，K=1同时删宽度与整合，不能独立归因整合机制。

**章节与结果表**：§4—5.4；附录A.4—A.7

## Learning to Optimize through Solver-Grounded Self-Play

[Paper](https://arxiv.org/abs/2609.34205) · [PDF](https://arxiv.org/pdf/2609.34205v1)

作者：Jiang, Xia; Wu, Yaoxin; Zhou, Chenyu; Xu, Mengzhu; Nuijten, Wim P. M.; Zhang, Yingqian

出处：arXiv 2026

所读版本：2609.34205v1

所读正文题名：Learning to Optimize through Solver-Grounded Self-Play

所读正文署名顺序：Xia Jiang; Yaoxin Wu; Chenyu Zhou; Mengzhu Xu; Wim P.M. Nuijten; Yingqian Zhang

所读版本日期：2026-09-28

first_arxiv_date: 2026-09-28; updated_date: 2026-09-28

[Body](https://arxiv.org/html/2609.34205v1)

**方法重点**：共享策略交替提出和求解优化建模题，外部优化器给可行/有界/最优值和代码反馈，按当前solver难度边界调整结构奖励及课程缓冲。

**机制**：共享策略交替提出和求解优化建模题，外部优化器给可行/有界/最优值和代码反馈，按当前solver难度边界调整结构奖励及课程缓冲。

**任务、设置与指标**：清洗六测试集共1492题，最大EasyLP545、IndOR仅42；Pass@1为程序输出目标值在5%相对容差内，不保证所有约束/自然语言语义等价。训练目标值容差1%，不同于终评5%。

**重点结果**：Qwen3-8B六基准宏平均59.9→81.6%，微平均71.5→90.3%；外加30%人工来源训练题的D版91.3微平均另列，不能写成零数据版结果。

**训练与搜索预算**：15轮，每轮64提案提示/64solver样本、每提示8响应，缓冲512；4 H100约73小时/292分配GPU小时，含生成及预评分；分项71.4小时与总账差约1.6另列。

**消融与控制**：去solver训练宏69.1、去proposer75.1、去缓冲72.9、二值solver奖励68.0，对完整81.6；跨求解器训练与零样本求解器转移分别测。

**持续改进对象**：共享proposer/solver权重、合成题缓冲与结构目标

**内环**：提案模型/代码→规范求解→solver重建求解→GRPO

**跨轮反馈与外层边界**：共享权重交替更新；能力边界与缓冲更新下一轮课程，学习算法固定

**反馈与评价器**：形式模型规范求解和生成代码执行两路目标值核对；独立外部测试按目标恢复评分

**评价权限**：训练自造题形式求解；1492外部测试只终评

**验收规则**：规范模型可解析/可行/有界/最优；代码与目标值核对

**独立重复单位**：未见多独立训练运行方差

**总成本口径**：73h含提案训练、生成预评分和solver训练；推理N16另账

**比较条件与限制**：规范求解器给形式模型的最优值，不能单独认证自然语言叙述与模型一致；零数据不等无预训练、无人工结构奖励。基线部分取原文、计算账范围不同，不是全同预算优胜。

**章节与结果表**：§3—4；附录A/E/E.1

## RingMoClaw: An Experience-Inspired Multi-Agent Framework for Self-Evolving Research in Remote Sensing

[Paper](https://arxiv.org/abs/2609.00814) · [PDF](https://arxiv.org/pdf/2609.00814v3)

作者：Kang, Kaiyue; He, Qixuan; Wang, Peijin; Feng, Yingchao; Ren, Chao; Wang, Kangxin; Diao, Wenhui; Wang, Yixiao; Zhao, Liangjin; Wei, Kaiwen; Liu, Nayu; Sun, Xian

出处：arXiv 2026

所读版本：2609.00814v3

所读正文题名：RingMoClaw: An Experience-Inspired Multi-Agent Framework for Self-Evolving Research in Remote Sensing

所读正文署名顺序：Kaiyue Kang; Qixuan He; Peijin Wang; Yingchao Feng; Chao Ren; Kangxin Wang; Wenhui Diao; Yixiao Wang; Liangjin Zhao; Kaiwen Wei; Nayu Liu; Xian Sun

所读版本日期：2026-10-10

first_arxiv_date: 2026-09-01; updated_date: 2026-10-10

[Body](https://arxiv.org/html/2609.00814v3)

**方法重点**：科研执行链与异族Critic分工，用外部文献和内部试验双流经验指导模型结构/数据/训练策略搜索；系统提示、审查角色与外层管线固定。

**机制**：科研执行链与异族Critic分工，用外部文献和内部试验双流经验指导模型结构/数据/训练策略搜索；系统提示、审查角色与外层管线固定。

**任务、设置与指标**：FAIR1M/NWPU-RESISC45/iSAID/LEVIR-CD四任务，分类6300/12600/12600、变化检测445/64/128；检测主轨迹选最好一次，不给其当三次均值/置信区间。

**重点结果**：FAIR1M检测47.30→49.14 mAP50，三次搜索中最高最终分轨迹；七轮并非所有运行固定终点。五分钟代理筛10候选，坏候选precision1.00/recall0.83，仍漏一坏候选。

**训练与搜索预算**：双RTX4090；检测28候选/7轮、12.14 GPU小时/10.61墙钟小时，输入0.72M、输出0.38M。AutoResearch20候选/20轮、26.90 GPU小时；CSTCloud调用未收费不等无模型计算成本。

**消融与控制**：去Critic最终47.43需11轮；去外流48.44、去内流47.62、都去47.53，对49.14；轮数、失败次数、候选数与GPU账分开。

**持续改进对象**：下游视觉模型结构/训练配置和跨任务研究经验

**内环**：计划/数据/结果审查→小预算筛选→完整训练验证→经验入库

**跨轮反馈与外层边界**：经验改变下一步搜索方向，执行/审查模型及提示固定

**反馈与评价器**：GLM-5 Turbo执行、MiniMax2.7审查，数据集验证指标接受方向；最好轨迹不等独立隐藏测试泛化

**评价权限**：验证指标与失败经验供后续搜索

**验收规则**：五分钟代理筛选、完整训练按验证提升保留

**独立重复单位**：检测三独立搜索，主表选最好

**总成本口径**：候选数/GPU时/墙钟/输入输出分别报告；免费API不等无计算

**比较条件与限制**：异族模型不自动等独立真值；仍由验证分数与经验控制固定搜索。五分钟和全训练排名相关ρ0.64仅10策略，不能视为全局不误筛保证；未证实改进器自身被改写。

**章节与结果表**：§III—V；§IV-C/D

## Verifier-Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks

[Paper](https://arxiv.org/abs/2610.17609) · [PDF](https://arxiv.org/pdf/2610.17609v1) · [Code](https://github.com/tianyi0216/Unified-Co-Evolution)

作者：Xu, Tianyi; Zhang, Yaolun; Wu, Yiran; Nguyen, Joe; Dai, Shengyu; Moeinizade, Saba; Shao, Zhenwen; Wu, Qingyun; Wang, Huazheng

出处：arXiv 2026

所读版本：2610.17609v1

所读正文题名：Verifier–Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks

所读正文署名顺序：Tianyi Xu; Yaolun Zhang; Yiran Wu; Joe Nguyen; Shengyu Dai; Saba Moeinizade; Zhenwen Shao; Qingyun Wu; Huazheng Wang

所读版本日期：2026-10-13

代码固定版本：ec2443e92591c57143a9b02ec5329a38d455b5ca

first_arxiv_date: 2026-10-13; updated_date: 2026-10-13

[Body](https://arxiv.org/html/2610.17609v1)

**方法重点**：验证程序的准则/组合与持久procedural memory一起演化，用单属性破坏对比检验最弱家族区分能力，再指导当前回应一次修订及后续经验写入。

**机制**：验证程序的准则/组合与持久procedural memory一起演化，用单属性破坏对比检验最弱家族区分能力，再指导当前回应一次修订及后续经验写入。

**任务、设置与指标**：在线prequential：先交付当前回应再写经验，不是冻结记忆新任务终评。固定Qwen3.6-35BA3B作验证/合成/诊断，最终Qwen397B双顺序judge；对比发现还用更大冻结模型。

**重点结果**：六开放任务对匹配直接生成的含半tie偏好59.00%（8B）/57.19%（27B），非正确率59%。三可验证任务均36.06→38.48%，代码21.62保持而非提高。

**训练与搜索预算**：每题至多一次修订，记忆容量12/取2，128/256后检查点；8B每题标价0.0142美元，较简单基线0.0050—0.0063更贵2.2—2.8倍，终评费排除。

**消融与控制**：Arena 58.30%，仅记忆更新50.80、固定验证器56.60、随机初选/不写记忆56.70；大部分收益来自当题修订，持久更新收益不能由总偏好独立估计。

**持续改进对象**：可解释验证准则/聚合程序和容量受限程序记忆

**内环**：草稿→验证诊断→一次局部修订→按验证奖励择回应

**跨轮反馈与外层边界**：接受修订提炼经验；检查点重合成验证器并经对比家族门控后生效

**反馈与评价器**：开发/校准/部署分离，来源内选优/留出分开；终评不给循环，比较模型帮助发现准则

**评价权限**：不见benchmark答案/终judge；校准对比供选验证器

**验收规则**：回应奖励差>0.01；验证器需最弱家族/留出对比获胜且限制家族回退

**独立重复单位**：未将题数当独立演化run

**总成本口径**：标价每服务题费用排除终评；包含验证模型开销但不称统一研究总账

**比较条件与限制**：固定解释器/诊断程序与模型；参考对比的“变差”仅指被人为破坏属性，不是整篇全质量真值。主文固定对比家族，附D.5每检查点换新来源；不误写为永远重用同一对。基线是反馈机制适配，不是原训练管线复现。

**实现入口范围**：对比生成、程序验证器/记忆、九基准数据接口及Spreadsheet-Codex评价

**章节与结果表**：§3—5；附录D.4/D.5/E.2

## Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents

[Paper](https://arxiv.org/abs/2610.11464) · [PDF](https://arxiv.org/pdf/2610.11464v1)

作者：Zhang, Xing; Wang, Guanghui; Cui, Yanwei; Li, Ziyuan; Qiu, Wei; Zhu, Bing; He, Peiyang

出处：arXiv 2026

所读版本：2610.11464v1

所读正文题名：Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents

所读正文署名顺序：Xing Zhang; Guanghui Wang; Yanwei Cui; Ziyuan Li; Wei Qiu; Bing Zhu; Peiyang He

所读版本日期：2026-10-08

first_arxiv_date: 2026-10-08; updated_date: 2026-10-08

[Body](https://arxiv.org/html/2610.11464v1)

**方法重点**：把验证器写成可检查的缺陷探测器逻辑表达式，以十项参考锚和未标注共识选组合，再交替驱动技能演化；直接测试下游分数能否认证验证器。

**机制**：把验证器写成可检查的缺陷探测器逻辑表达式，以十项参考锚和未标注共识选组合，再交替驱动技能演化；直接测试下游分数能否认证验证器。

**任务、设置与指标**：MBPP60/10/40、Spider59/10/40、报告73/10/48，三种子同一批锁定题；先筛掉基座五次全过题。验证器不见锁定锚，技能循环却用该集合回滚，非从未触碰的第三终评。

**重点结果**：MBPP+验证一致性0.417→0.625，但按任务聚类的符号置换p=0.12（峰）/0.21（末段），方向一致尚不显著；无锚臂97—100%全通过，技能分数却不差。

**训练与搜索预算**：技能100轮，验证器15/8/5/2分阶段；各模型角色Claude Opus4.7，外部4.8最终审计。匹配技能轮次不含验证器合成/审计额外投入，未给统一总费用。

**消融与控制**：锚守卫/库生命周期分开移除；全通过验证器仍有任务收益，证明任务分数不能认证验证器。报告标签无值约30→1%，已裁决双顺序胜率0.515→0.770，不是全样本正确率。

**持续改进对象**：缺陷探测器池、验证逻辑表达式和文字技能库

**内环**：聚类漏检/分歧→生成探测器→锚门控→组合选优

**跨轮反馈与外层边界**：固定时序交替验证器和技能；锚/根检查及外层调度固定

**反馈与评价器**：十项dev软/硬锚约束验证器，锁定参考评价其一致性；技能回滚使用锁定任务；外审独立于训练但提示修订为事后

**评价权限**：验证器不见锁定锚；技能回滚访问锁定任务

**验收规则**：十项dev锚、validity及生命周期；技能回滚另受锁定集约束

**独立重复单位**：三种子，同锁定任务需按任务聚类

**总成本口径**：100技能轮匹配；额外30验证器轮、外审和重跑不等免费

**比较条件与限制**：三任务、小锁定集与单模型族。报告修复同时加探测器和重写提示，不能归因探测器单项；任务知情终judge提示是在看到原judge理由后改写，属于诊断而非独立确认。

**章节与结果表**：§3—6；附录B/D

## Self-Play Only Evolves When Self-Synthetic Pipeline Ensures Learnable Information Gain

[Paper](https://arxiv.org/abs/2603.02218) · [PDF](https://arxiv.org/pdf/2603.02218v2)

作者：Liu, Wei; Qi, Siya; Du, Yali; He, Yulan

出处：arXiv 2026

所读版本：2603.02218v2

所读正文题名：Self-Play Only Evolves When Self-Synthetic Pipeline Ensures Learnable Information Gain

所读正文署名顺序：Wei Liu; Siya Qi; Yali Du; Yulan He

所读版本日期：2026-05-15

first_arxiv_date: 2026-02-10; updated_date: 2026-05-15

[Body](https://arxiv.org/html/2603.02218v2)

**方法重点**：以可学习信息的prequential-MDL近似诊断自合成课程，提出非对称角色共演化、容量预算增长、主动寻外部信息三种设计方向；实测为小规模诊断，并非三模块完整闭环。

**机制**：以可学习信息的prequential-MDL近似诊断自合成课程，提出非对称角色共演化、容量预算增长、主动寻外部信息三种设计方向；实测为小规模诊断，并非三模块完整闭环。

**任务、设置与指标**：采用AZR演绎/归纳/溯因代码题；生成器Qwen2.5 7/14B与Qwen3 4B，observer0.5—14B。10%随机验证、取MDL最小epoch的prequential与最终损失差，不是新统一能力分数。

**重点结果**：同合成数据在不同规模observer/合成方向下的epiplexity不同，随observer规模先升后降；Qwen2.5-3B持续自博弈中该量大幅波动，伴随能力下降和题型坍缩。

**训练与搜索预算**：LoRA r16/α32、学习率1e-4、序列2048、最多20epoch/五epoch无MDL改善早停；自博弈用AZR配置。外部检索和容量扩张是方向，未计完整系统GPU/美元账。

**消融与控制**：交叉proposer/observer规模与任务方向，沿自博弈轮次诊断；不是同总算力下逐一开启三个设计模块的因果实验。

**持续改进对象**：自产代码课程、策略权重及其可学习信息诊断

**内环**：生成代码任务→求解训练→observer prequential-MDL估计

**跨轮反馈与外层边界**：实测固定AZR循环；三方向为研究设计而非已部署可自改改进器

**反馈与评价器**：代码可验证奖励与训练/验证损失；信息代理的变化须和真实任务能力共同解释

**评价权限**：AZR执行反馈及observer训练/验证损失

**验收规则**：原AZR规则；诊断取最小MDL轮，不是能力验收

**独立重复单位**：小规模诊断，未报告全三模块独立运行

**总成本口径**：LoRA observer训练和自博弈均有投入；没有完整系统总账

**比较条件与限制**：epiplexity为依赖observer与预算的近期近似，非必然有用的任务信息，也不代替准确率；理论类比与初步实验不能证明三方向的必要充分性或已实现长期升级。

**章节与结果表**：§3—4/7；附录A

## SAGE: Multi-Agent Self-Evolution for LLM Reasoning

[Paper](https://arxiv.org/abs/2603.15255) · [PDF](https://arxiv.org/pdf/2603.15255v2)

作者：Peng, Yulin; Zhu, Xinxin; Wei, Chenxing; Zeng, Nianbo; Wang, Leilei; He, Ying Tiffany; Yu, F. Richard

出处：arXiv 2026

所读版本：2603.15255v2

所读正文题名：SAGE: Multi-Agent Self-Evolution for LLM Reasoning

所读正文署名顺序：Yulin Peng; Xinxin Zhu; Chenxing Wei; Nianbo Zeng; Leilei Wang; Ying Tiffany He; F. Richard Yu

所读版本日期：2026-03-17

first_arxiv_date: 2026-03-16; updated_date: 2026-03-17

[Body](https://arxiv.org/html/2603.15255v2)

**方法重点**：共享骨干承担Challenger/Planner/Solver/Critic四角色，题目和计划按质量过滤，正确性由外部答案/测试验证，按角色归一奖励联合训练。

**机制**：共享骨干承担Challenger/Planner/Solver/Critic四角色，题目和计划按质量过滤，正确性由外部答案/测试验证，按角色归一奖励联合训练。

**任务、设置与指标**：500人工种子来自MATH/GSM8K/HumanEval/MBPP；同数据族ID及LCB/AIME/Olympiad OOD分列，greedy pass@1。总体O Avg为九基准等权均值，不是代码与数学两组均值再等权；局部赢家不等所有基准改善。

**重点结果**：Qwen2.5-7B总体47.6→50.1%，LCB17.5→26.4%、Olympiad28.0→38.7%；同模型MBPP65.3→64.0、MATH75.1→74.7下降。3B验证曲线约100—120步见峰后退。

**训练与搜索预算**：200训练步、batch128、LoRA r128、最长提示/响应各8192；AZR/MAE各200步是步数匹配，不保证四角色总采样/反馈成本相同。未报告独立训练种子方差/统一总GPU小时。

**消融与控制**：3B去challenger总体42.0→39.5、去solver38.2、去critic40.4；题池持续变大但验证回落，规模增长不能代替持续能力增长。

**持续改进对象**：共享角色骨干的LoRA权重、自产题/验证信息池

**内环**：挑战出题及验证器→critic过滤→计划/求解→外部正确性反馈

**跨轮反馈与外层边界**：按角色奖励同步更新共享骨干，课程随能力变化；学习规则固定

**反馈与评价器**：外部答案/执行测试管正确性，critic管题目/计划质量及格式；ID与OOD隔离报告

**评价权限**：500种子及自产题答案/测试；ID/OOD终评

**验收规则**：题质量≥0.7且verifier可解析/可执行；计划分≥0.3

**独立重复单位**：未报告独立训练种子方差

**总成本口径**：200步匹配不等四角色采样/判分总成本相同

**比较条件与限制**：新题verifier可解析/可执行不等语义真值绝对可靠；Critic直接训练目标主要是格式一致性，未独立证实其判别质量随solver提升。共享骨干和外部核验不能描述为四个完全独立可信模型。

**章节与结果表**：§4—5/7；附录A/B

## SIA: Self Improving AI with Harness & Weight Updates

[Paper](https://arxiv.org/abs/2605.27276) · [PDF](https://arxiv.org/pdf/2605.27276v2) · [Code](https://github.com/hexo-ai/sia) · [Project](https://hexolabs.com/sia)

作者：Hebbar, Prannay; Manawat, Yogendra; Verboomen, Samuel; Ivanova, Alesia; Palanimalai, Selvam; Bhatia, Kunal; Baskaran, Vignesh

出处：arXiv 2026

所读版本：2605.27276v2

所读正文题名：SIA: Self Improving AI with Harness & Weight Updates

所读正文署名顺序：Prannay Hebbar; Yogendra Manawat; Samuel Verboomen; Alesia Ivanova; Selvam Palanimalai; Kunal Bhatia; Vignesh Baskaran

所读版本日期：2026-05-28

代码固定版本：7fd04d07bd2f47a110115674432b73622ebf7455

first_arxiv_date: 2026-05-26; updated_date: 2026-05-28

[Body](https://arxiv.org/html/2605.27276v2)

**方法重点**：固定反馈agent按轨迹选改harness或训练LoRA，并选PPO/GRPO等更新方法；实测各域在harness停滞后进行权重更新，反馈agent自身未被更新。

**机制**：固定反馈agent按轨迹选改harness或训练LoRA，并选PPO/GRPO等更新方法；实测各域在harness停滞后进行权重更新，反馈agent自身未被更新。

**任务、设置与指标**：LawBench5332训练/913名义test，但正文明确生成脚本对该test split产生RL奖励；应视为优化反馈，不是独立终评。TriMul固定输入形状，MAGIC同pancreas数据，不构成未见分布泛化。

**重点结果**：LawBench初始13.5→harness50.0→联合70.1%；TriMul运行时12483→1017为对harness最佳约91.9%下降；MAGIC归一分0.241→0.289，并非原始MSE降低50倍。

**训练与搜索预算**：任务gpt-oss-120B、Meta/Feedback为Sonnet4.6，LoRA r32/lr4e-5；三域样本、调用与训练总费用未统一，harness后再训练投入更多，不是同预算单旋钮对照。

**消融与控制**：报告初始、harness-only、联合三阶段；未见同预算weight-only、随机阶段切换及独立重复训练分布。概念允许交错，不把实测停滞后切换说成多轮自由交错已验证。

**持续改进对象**：任务agent的harness及LoRA权重、局部训练方法选择

**内环**：执行→固定反馈agent诊断→选择代码改动或RL更新

**跨轮反馈与外层边界**：新harness/权重再执行；反馈模型和环境验证器固定

**反馈与评价器**：三域固定验证器同时引导搜索/训练，LawBench名义test分数进入奖励，独立泛化结论未建立

**评价权限**：LawBench913名义test进入RL奖励；无独立第三集合

**验收规则**：固定验证器反馈最佳阶段；未证明独立泛化门控

**独立重复单位**：未见独立完整搜索/训练运行误差

**总成本口径**：harness先搜后加LoRA训练；未匹配weight-only和额外预算

**比较条件与限制**：harness-only最佳与后续联合最佳的顺序比较不足独立归因权重/交互效应；共同优化固定验证器有Goodhart风险。观察到代码变化不直接证明内在领域知识或“任何提示都无法表达”的强因果说法。

**实现入口范围**：三agent编排、harness演化、任务模板与训练后端接口；仓库存在不代表三域结果独立复现，外部API/训练资源未配置。

**章节与结果表**：§5—8；表2；三域结果

## Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses

[Paper](https://arxiv.org/abs/2611.22299) · [PDF](https://arxiv.org/pdf/2611.22299v1)

作者：Shah, Deep; Kathrotia, Nehal

出处：arXiv 2026

所读版本：2611.22299v1

所读正文题名：Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses

所读正文署名顺序：Deep Shah; Nehal Kathrotia

所读版本日期：2026-11-17

正文印刷日期标记：actual_read_revision_watermark: 17 Nov 2026

first_arxiv_date: 2026-11-17; updated_date: 2026-11-17

[Body](https://arxiv.org/html/2611.22299v1)

**方法重点**：四组件/四阶段架构归纳配合小规模原始实验：逐模块改代码，运行覆盖、验证不退与token上限决定接受，比较提示反思和整harness重写。

**机制**：四组件/四阶段架构归纳配合小规模原始实验：逐模块改代码，运行覆盖、验证不退与token上限决定接受，比较提示反思和整harness重写。

**任务、设置与指标**：SWE Lite选60 Python题：sympy12开发/8验证/20IDtest、django20跨库test；142行弱种子，12turn。小子集一次候选轨迹，未报告多次独立搜索的误差条。

**重点结果**：弱骨干40留出任务初始5.0%，提示2.5%、整重写42.5%、模块门控40.0%；每题token46.7k对整重写451.6k。迁强模型模块37.5%对整重写30%。

**训练与搜索预算**：外部Gemini4 Carbon优化、timeout可回退Argon；任务Gemini3.8 Flash，冻结转移Argon。100搜索rollout的token回本少于100部署任务为特定账口径，非全API美元/墙钟。

**消融与控制**：拒绝将12turn升18的候选：开发提高但验证下降/费用超限；新context/action/stop检查接受。Best-of-3与提示反思不能补运行机制缺陷只在此种子上建立。

**持续改进对象**：上下文、控制、动作接口及结束验证四模块

**内环**：固定外部优化器读开发轨迹→逐模块修改→覆盖/验证/预算门控

**跨轮反馈与外层边界**：接受模块组合再部署或跨模型复用；优化器与门控固定

**反馈与评价器**：只开发轨迹给提案，8题验证接受、40题留出终评；小验证集反复使用不带长期自适应保证

**评价权限**：12开发轨迹、8验证接受、40最终留出

**验收规则**：运行覆盖、验证不退、110k运行token上限

**独立重复单位**：小规模实验未报告独立搜索误差

**总成本口径**：最终每题token和100搜索rollout回本估计，非全美元/墙钟

**比较条件与限制**：整重写允许28turn且无token约束，模块保持12turn/110k上限，同时改变多条件；更低费用不能完全归因模块化。可执行代码控制效果不等改进器自身变强，弱初始harness限制外推。

**章节与结果表**：§II/IV/VII；表III/IV

## SEIF: Self-Evolving Reinforcement Learning for Instruction Following

[Paper](https://arxiv.org/abs/2605.07465) · [PDF](https://arxiv.org/pdf/2605.07465v1) · [Code](https://github.com/Rainier-rq1/SEIF)

作者：Ren, Qingyu; He, Qianyu; Zhu, Jiajie; Chen, Xingzhou; Chang, Jingwen; Sun, Zeye; Xia, Han; Yu, Fei; Liang, Jiaqing; Xiao, Yanghua

出处：arXiv 2026

所读版本：2605.07465v1

所读正文题名：SEIF: Self-Evolving Reinforcement Learning for Instruction Following

所读正文署名顺序：Qingyu Ren; Qianyu He; Jiajie Zhu; Xingzhou Chen; Jingwen Chang; Zeye Sun; Han Xia; Fei Yu; Jiaqing Liang; Yanghua Xiao

所读版本日期：2026-05-08

正文印刷日期标记：actual_read_revision_watermark: 8 May 2026

代码固定版本：9c5cb02d5e6b12a32ae11a321ab4264d0b5316ff

first_arxiv_date: 2026-05-08; updated_date: 2026-05-08

[Body](https://arxiv.org/pdf/2605.07465v1)

**方法重点**：Instructor与Follower交替GRPO，Filter/Judger在轮内冻结、轮间从最新Follower刷新；反向奖励找有效难指令，约束级满足率指导Follower。

**机制**：Instructor与Follower交替GRPO，Filter/Judger在轮内冻结、轮间从最新Follower刷新；反向奖励找有效难指令，约束级满足率指导Follower。

**任务、设置与指标**：5120人工来源种子，五骨干1.5—14B、六指令基准与一般能力集；AIME avg@30单列，不能合并greedy单次准确率。软约束judge的共识不等独立真值。

**重点结果**：7B三轮IFEval73.9→78.6、CFBench47→51、FollowBench55.1→59；延到五轮7B仍78.6、14B80.0→79.9，边际饱和。Llama GPQA30.3→28.8，均分提高不能掩盖子能力下降。

**训练与搜索预算**：三轮Instructor13/13/13步、Follower39/13/13，batch96/rollout384×n5，训练8 H200+服务4 H200；多角色评分/过滤调用均需计，未给全流程小时/美元总量。

**消融与控制**：不更新Instructor的IFEval75.9；去Filter降3.2、固定Judger/Filter降1.8、换全约束二值奖励降2.6；都对完整78.6，区分课程、刷新和反馈粒度。

**持续改进对象**：Instructor/Follower权重、生成指令及轮间评价角色

**内环**：冻结当前Follower评出题难度→训练Instructor→筛题→训练Follower

**跨轮反馈与外层边界**：新Follower刷新下轮Filter/Judger和挑战边界，训练/过滤协议固定

**反馈与评价器**：模型逐约束打分/有效性过滤；外部基准最终评价，硬约束与语义软约束可靠性不同

**评价权限**：人工种子和模型逐约束评分；外部基准终评

**验收规则**：Filter有效性后训练；新Follower刷新下一轮judge

**独立重复单位**：未报告独立训练运行误差

**总成本口径**：8训练+4服务H200，训练/服务/过滤均计；无全小时美元账

**比较条件与限制**：刷新评价角色继承同模型偏差，固定GRPO/提示不等评价算法自主改写。选择三轮和前重后轻epoch策略来自消融，不是证明循环能自动无限持续。

**实现入口范围**：角色训练、生成、奖励与配置，含vendored verl及示例数据

**章节与结果表**：§2—4；表1—6；附录B

## MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution

[Paper](https://arxiv.org/abs/2607.05297) · [PDF](https://arxiv.org/pdf/2607.05297v1)

作者：Wang, Zefeng; Yan, Minxi; Bi, Jinhe; Yan, Sikuan; Tresp, Volker; Ma, Yunpu

出处：arXiv 2026

所读版本：2607.05297v1

所读正文题名：MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution

所读正文署名顺序：Zefeng Wang; Minxi Yan; Jinhe Bi; Sikuan Yan; Volker Tresp; Yunpu Ma

所读版本日期：2026-07-06

正文印刷日期标记：actual_read_revision_watermark: 6 Jul 2026

first_arxiv_date: 2026-07-06; updated_date: 2026-07-06

[Body](https://arxiv.org/html/2607.05297v1)

**方法重点**：每分支携任务技能及诊断/检索/预算/提案/执行五份元技能；快循环改任务技能，慢循环把最近改进历史重写为元失败并调用同一管线修改五元技能。

**机制**：每分支携任务技能及诊断/检索/预算/提案/执行五份元技能；快循环改任务技能，慢循环把最近改进历史重写为元失败并调用同一管线修改五元技能。

**任务、设置与指标**：按类别分train/val/test，train挖失败、val选child/test独立；三域单骨干，未报告独立搜索种子方差。附G用各切分test交集重评，分母与主表不同，不拼主表终点。

**重点结果**：Gemma4-31B：OfficeQA31.78→55.32%、SealQA29.17→45.26%、ALF92.31→94.23%；对单层48.94/37.21/92.31有增益，但单层还去跨分支共享并限制K=1。

**训练与搜索预算**：默认五快迭代、H=2触发两元更新；慢更新子代累积编辑，非同父独立候选。H扫2/4/8固定三元更新，却有6/12/24快迭代，不能把这段“固定计算”直接视为实测总费用匹配。

**消融与控制**：Office去预算元策略55.32→35.58，Seal去提案45.26→36.84；另有固定慢层和去跨支共享消融，Evolver始终执行，无单独ε消融，不声称逐一证明五组件。

**持续改进对象**：任务技能与分支局部五组件Markdown元技能

**内环**：失败诊断→跨/同支检索→分配子预算→技能编辑→验证

**跨轮反馈与外层边界**：固定H触发，把H步历史当元失败、累积改五元文件；DAG/前沿规则固定

**反馈与评价器**：验证效用及后代平均改进做元生产率，失败中性节点保存作灵感但不可作父代；测试独立另跑

**评价权限**：train挖失败、val打分选优、test独立

**验收规则**：验证严格胜父才可继续作父；中性/失败只作检索灵感

**独立重复单位**：未报告独立搜索种子方差

**总成本口径**：主表五快迭代/两元更新；H扫相同元更新但快迭代6/12/24，非同总成本

**比较条件与限制**：五角色与连线/触发日程固定；跨子任务收益不是元技能跨域冻结迁移。只接受验证提升的分支不保证独立测试每步单调，预算和共享同时变化影响元层因果解释。

**章节与结果表**：§3—4；附录E/F/G

## Exo: An Architecture for Self-Improving Systems at Runtime

[Paper](https://arxiv.org/abs/2611.00463) · [PDF](https://arxiv.org/pdf/2611.00463v1) · [Code](https://github.com/exoharness/exo/tree/c5c1963a3445417e64938c139da88edd9154075d)

作者：Krentsel, Alexander; Ratnasamy, Sylvia; Stoica, Ion; Casado, Martin; Goyal, Ankur

出处：arXiv 2026

所读版本：2611.00463v1

所读正文题名：EXO: A HARNESS ARCHITECTURE FOR RUNTIME SELF-IMPROVEMENT

所读正文署名顺序：Alexander Krentsel; Sylvia Ratnasamy; Ion Stoica; Martin Casado; Ankur Goyal

所读版本日期：2026-10-30

正文印刷日期标记：actual_read_revision_watermark: 30 Oct 2026

代码固定版本：c5c1963a3445417e64938c139da88edd9154075d

first_arxiv_date: 2026-10-30; updated_date: 2026-10-30

[Body](https://arxiv.org/html/2611.00463v1)

**方法重点**：运行中的agent可改executor及其自改策略，保护层只管追加历史、版本化持久状态与独立激活权限，让任务继续时切换策略而不擦除执行证据。

**机制**：运行中的agent可改executor及其自改策略，保护层只管追加历史、版本化持久状态与独立激活权限，让任务继续时切换策略而不擦除执行证据。

**任务、设置与指标**：AppWorld50场景学习变体/100新变体，三种子；SREGym21学习/20新应用同故障族；CLB固定19题五运行，无独立留出阶段。游戏fresh account重复目标不是未见目标迁移。

**重点结果**：AppWorld留出两臂同96.9%，每题0.359→0.141美元；含50学习/反思后总57.36→32.70美元。CLB两臂全解，含反思每题0.507→0.436；独特quest任务反而更贵。

**训练与搜索预算**：主比较统一缓存计价；重复quest三运行每quest点0.28美元对Codex0.24/Pi0.21，前期开发费用未必摊销。SRE只报留出0.892→0.584，不能借AppWorld总账认定所有域净节省。

**消融与控制**：相同初始策略允许/禁止改policy，模型/反馈相同；已有harness对比与同初始控制分开，学习含费/留出执行费分列；可自改改进过程不自动证明编辑能力上升。

**持续改进对象**：运行executor代码、工具、上下文、技能和自改策略

**内环**：执行→检查历史/成本→改源码→独立guardian构建→激活继续

**跨轮反馈与外层边界**：新executor承接旧历史与沙箱并能继续改，保护机制不受其修改

**反馈与评价器**：学习任务给结果，App/SRE留出不反馈；架构保护门控只管有效激活，不是统计收益检验

**评价权限**：学习给结果；App/SRE留出无反馈；CLB无单独留出阶段

**验收规则**：默认guardian只构建成功，独立于policy可写范围

**独立重复单位**：App三种子、CLB五运行；任务配置分开

**总成本口径**：App总账含学习/反思，SRE报告留出账；成本与墙钟分开

**比较条件与限制**：默认guardian只验构建成功，不保证性能/行为正确；保护历史的架构条件不等全任务安全。小游戏共享服务器负载不同，弱gpt5-mini三种子很少复用工具、几乎无净收益。

**章节与结果表**：§3—5.4/7；PDF补全HTML缺失表格

## Waiting for G\"odel: Do Self-Improving Agents Improve at Improving?

[Paper](https://arxiv.org/abs/2612.06167) · [PDF](https://arxiv.org/pdf/2612.06167v1)

作者：Surina, Anja; Foster, Thomas; Kirsch, Louis; Hughes, Edward

出处：arXiv 2026

所读版本：2612.06167v1

所读正文题名：Waiting for Gödel: Do Self-Improving Agents Improve at Improving?

所读正文署名顺序：Anja Surina; Thomas Foster; Louis Kirsch; Edward Hughes

所读版本日期：2026-12-03

正文印刷日期标记：actual_read_revision_watermark: 3 Dec 2026

first_arxiv_date: 2026-12-03; updated_date: 2026-12-03

[Body](https://arxiv.org/html/2612.06167v1)

**方法重点**：把agent区分为editor和target，让初始/演化editor在相同目标、预算、评估历史上交叉编辑，直接测“改进别人”的能力而非只看自身任务最高分。

**机制**：把agent区分为editor和target，让初始/演化editor在相同目标、预算、评估历史上交叉编辑，直接测“改进别人”的能力而非只看自身任务最高分。

**任务、设置与指标**：Polyglot/ARC-AGI-3最多20代，Terminal10代；每运行挑最高平均后代分且至少两后代的editor，再选三档target，每editor×target三独立编辑。三编辑重复不等三个独立演化运行。

**重点结果**：五模型/三基准，任务验证分均能提高，但演化editor优势多数配置未与0稳定区分；多数减少每编辑输出token。Hyperagents五运行消融加入日志路径/明确目标后，固定editor与演化者中位差显著缩小。

**训练与搜索预算**：两editor相同外给预算/历史，模型固定；token统计跨编辑模型调用completion含reasoning，不含prompt，因此较少生成token不等全流程总美元。选择editor本身另有搜索费用。

**消融与控制**：初始/演化editor×同targets及no-edit，强弱editor/task模型分离；原提示、补日志位置、补明确目标三配置，每配置五运行，区分信息可见与元代码升级。

**持续改进对象**：任务与编辑角色的可编辑harness，固定模型权重

**内环**：父自改→子再编辑同父→估editor优势→入档

**跨轮反馈与外层边界**：同时按任务分/编辑优势/冷却选父；最终同target交叉测初始与演化editor

**反馈与评价器**：演化与编辑奖励为验证集均值，初始/演化editor同等历史；最高分加速不是RSI机制判据

**评价权限**：同target代码/历史/预算，任务分由验证集给出

**验收规则**：父选择综合任务/编辑优势/冷却；最终editor按平均后代分选择

**独立重复单位**：每目标每editor三编辑；Hyperagents提示消融五搜索运行

**总成本口径**：completion含reasoning而不含prompt；少生成token不是全流程美元下降

**比较条件与限制**：终交叉编辑仍在验证任务评价，有限目标/编辑重复未建立泛化到新域的通用元优势。新提示消融针对特定Hyperagents固定元对照，不直接否定其所有组件迁移实证。

**章节与结果表**：§3—4/6；附录A.5—A.8

## MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474v3) · [Code](https://github.com/ViktorAxelsen/MemSkill)

作者：Zhang, Haozhen; Long, Quanyu; Bao, Jianzhu; Feng, Tao; Zhang, Weizhi; Yue, Haodong; Wang, Wenya

出处：NeurIPS 2026 poster

所读版本：2602.02474v3

所读正文署名顺序：Haozhen Zhang; Quanyu Long; Jianzhu Bao; Tao Feng; Weizhi Zhang; Haodong Yue; Wenya Wang

正式元数据署名顺序：Haozhen Zhang; Quanyu Long; Jianzhu Bao; Tao Feng; Weizhi Zhang; Haodong Yue; Wenya Wang

所读版本日期：2026-11-06

代码固定版本：f65b797338033f4f9c34822f1810f9c2747e6022

first_arxiv_date: 2026-02-02; updated_date: 2026-11-06

[Body](https://arxiv.org/pdf/2602.02474v3)

[Venue](https://neurips.cc/virtual/2026/poster/155719)

**方法重点**：控制器用PPO学选择有序记忆技能，冻结执行LLM据技能构建记忆，冻结设计器根据困难训练例增改共享技能；学使用与改技能交替，但设计器和外层算法固定。

**机制**：控制器用PPO学选择有序记忆技能，冻结执行LLM据技能构建记忆，冻结设计器根据困难训练例增改共享技能；学使用与改技能交替，但设计器和外层算法固定。

**任务、设置与指标**：LoCoMo排除adversarial、6/2/2会话；LongMemEval-S约100非拒答题，另Hotpot/ALF迁移；LJ有0/0.5/1部分分，非二值正确率，ALF主表含上下文示范。

**重点结果**：LoCoMo LLaMA F1/LJ44.21/53.82，转Qwen42.08/54.14；相同技能库的冻结相似度/LLM选择LJ50.80/48.73，对控制器53.82。

**训练与搜索预算**：轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。

**消融与控制**：同技能库比冻结相似度、LLM选择；另去策略训练仍保留designer、固定强化技能集等，区分选择学习和库变化，不把所有收益归因递归。

**持续改进对象**：轻量选择控制器权重和共享记忆操作技能库

**内环**：选技能→执行记忆操作→任务奖励→PPO控制器

**跨轮反馈与外层边界**：固定designer根据困难例改技能，必要时按训练奖励回退再续训

**反馈与评价器**：训练问答奖励驱动选择和回退；独立会话测试/跨模型迁移另报

**评价权限**：训练问答奖励驱动选择和回退；独立会话测试/跨模型迁移另报

**验收规则**：选技能→执行记忆操作→任务奖励→PPO控制器

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。

**比较条件与限制**：共享技能、选择器学习和执行LLM能力分别贡献；训练回退使用训练奖励。小会话测试限制泛化，跨任务转移需保持协议条件。

**实现入口范围**：作者入口包含ALFWorld、HotpotQA、LoCoMo和LongMemEval评估脚本；训练与运行依赖遵循项目配置。

**章节与结果表**：v3 §3.1—3.5/4.1—4.4；附录A.5/A.6/B.2

## EvoSkill: Automated Skill Discovery for Multi-Agent Systems

[Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill)

作者：Salaheddin Alzubi; Noah Provenzano; Jaydon Bingham; Christian A Calvo; Weiyuan Chen; Tu Vu

出处：COLM 2026 conference

所读版本：COLM 2026 publisher PDF, file 2d9a0718883f4a2eecee3c69c7213b05

所读正文题名：EvoSkill: Automated Skill Discovery for Multi-Agent Systems

所读正文署名顺序：Salaheddin Alzubi; Noah Provenzano; Jaydon Bingham; Christian Calvo; Weiyuan Chen; Tu Vu

正式元数据署名顺序：Salaheddin Alzubi; Noah Provenzano; Jaydon Bingham; Christian A Calvo; Weiyuan Chen; Tu Vu

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

代码固定版本：36f6f04952293d7054145550c2b9f0b0411bff1c

first_arxiv_date: 2026-03-03; updated_date: 2026-03-03

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html)

**方法重点**：固定模型从执行失败诊断能力缺口，生成技能目录/脚本，再用验证选优；终稿检验跨数据和跨执行器复用，改进管线及生成器未自改。

**机制**：固定模型从执行失败诊断能力缺口，生成技能目录/脚本，再用验证选优；终稿检验跨数据和跨执行器复用，改进管线及生成器未自改。

**任务、设置与指标**：专项246题，训练12/24/36、验证17、余题测试；全模型宽比较每基准分层最多120题是另协议。数值相对容差0—10%各列，SealQA111题、FRAMES≥4来源、LCB/BrowseComp。

**重点结果**：OfficeQA专项Opus4.6无技能60.6%，5/10/15%训练63.4/65.8/64.5%，合并技能68.1（精确匹配）；更多训练例并非单调更好。

**训练与搜索预算**：Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。

**消融与控制**：同一执行器提示/技能受控比较、跨模型/数据冻结迁移、独立运行技能合并；多数结果无多搜索run方差，不能由最终执行重复推断搜索稳定。

**持续改进对象**：任务技能文本、脚本和资源目录

**内环**：失败轨迹→固定提案/生成器构技能→验证选优

**跨轮反馈与外层边界**：沿技能库迭代/合并，但外层生成与筛选程序固定

**反馈与评价器**：训练失败供诊断，验证挑选，独立测试及冻结跨执行器转移分列

**评价权限**：训练失败供诊断，验证挑选，独立测试及冻结跨执行器转移分列

**验收规则**：失败轨迹→固定提案/生成器构技能→验证选优

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。

**比较条件与限制**：跨执行器有负迁移，接口/工具可用性影响技能作用。冻结执行器接技能改善不等优化器更强；终稿新增作者和旧arXiv五作者分别保留，68.1不混旧版表文冲突。

**实现入口范围**：作者评估入口见Code和所列文件导航。

**章节与结果表**：COLM终稿§2/3.1—3.7/6；附录B

## CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification

[Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills)

作者：Hanrong Zhang; Shicheng Fan; Henry Peng Zou; Yankai Chen; Zhenting Wang; Jiayu Zhou; Chengze Li; Wei-Chieh Huang; Yifei Yao; Kening Zheng; Xue (Steve) Liu; Xiaoxiao Li; Philip S. Yu

出处：COLM 2026 conference

所读版本：COLM 2026 publisher PDF, file 68bad5506f0f9eea7ae75f01ae00d5e2

所读正文题名：CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification

所读正文署名顺序：Hanrong Zhang; Shicheng Fan; Henry Peng Zou; Yankai Chen; Zhenting Wang; Jiayu Zhou; Chengze Li; Wei-Chieh Huang; Yifei Yao; Kening Zheng; Xue (Steve) Liu; Xiaoxiao Li; Philip S. Yu

正式元数据署名顺序：Hanrong Zhang; Shicheng Fan; Henry Peng Zou; Yankai Chen; Zhenting Wang; Jiayu Zhou; Chengze Li; Wei-Chieh Huang; Yifei Yao; Kening Zheng; Xue (Steve) Liu; Xiaoxiao Li; Philip S. Yu

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

代码固定版本：4380d4bff673dd6e1d58e5babeb2aaa0fe527119

first_arxiv_date: 2026-04-02; updated_date: 2026-08-10

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/68bad5506f0f9eea7ae75f01ae00d5e2-Abstract-Conference.html)

**方法重点**：独立会话替代验证器从任务输入及产物生成测试，技能先修复代理失败；代理全过后在新环境执行隐藏oracle，失败再升级测试和技能。

**机制**：独立会话替代验证器从任务输入及产物生成测试，技能先修复代理失败；代理全过后在新环境执行隐藏oracle，失败再升级测试和技能。

**任务、设置与指标**：87原任务排除两基础设施不可复现项；新环境仍为同任务重执行，不是未见任务。主模型/迁移六模型的harness不同，背景知识先验收益也须分开。

**重点结果**：SkillsBench85题、11域，主比较五次、迁移三次；平均4.1循环/2.4 oracle调用。最高K5 oracle、M15修复，不能概括成完全无真值反馈的自验证。

**训练与搜索预算**：替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。

**消融与控制**：初始背景知识、技能生成、测试升级与跨模型回放分别比较；代理通过后隐藏oracle失败，直接显示代理验证不足。多循环非自动改外层算法。

**持续改进对象**：任务技能包与替代验证测试套件

**内环**：执行技能→代理测试→诊断修复→代理全过

**跨轮反馈与外层边界**：隐藏oracle失败位触发验证器升级并继续修技能，外层预算/规则固定

**反馈与评价器**：替代验证器不读隐藏测试；最多五次oracle提供通过位并影响选优，独立终评权限不能称零标签

**评价权限**：替代验证器不读隐藏测试；最多五次oracle提供通过位并影响选优，独立终评权限不能称零标签

**验收规则**：执行技能→代理测试→诊断修复→代理全过

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。

**比较条件与限制**：独立上下文不等独立模型偏差；oracle限制是真实协议一部分。新环境防状态污染，不能据此声称任务级泛化。

**章节与结果表**：COLM终稿§3算法1/4.1—4.5；附录A/B

## AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents

[Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3) · [Project](https://yihengshu.github.io/)

作者：Shu, Yiheng; Gutiérrez, Bernal Jiménez; Jonnalagedda, Saisri Padmaja; Yao, Yuguang; Sun, Huan; Su, Yu

出处：arXiv 2026

所读版本：2606.02461v3

所读正文题名：AGENTCL: Toward Rigorous Evaluation of Continual Learning in Language Agents

所读正文署名顺序：Yiheng Shu; Bernal Jiménez Gutiérrez; Saisri Padmaja Jonnalagedda; Yuguang Yao; Huan Sun; Yu Su

所读版本日期：2026-09-26

正文印刷日期标记：actual_read_revision_watermark: 26 Sep 2026

first_arxiv_date: 2026-06-01; updated_date: 2026-09-26

[Body](https://arxiv.org/pdf/2606.02461v3)

**方法重点**：用依赖/常规任务流及独立来源留出，分开首次在线收益PG、冻结记忆重测变化SG和独立泛化GG；MemProbe整理交互/洞见/技能，限制错误轨迹复用。

**机制**：用依赖/常规任务流及独立来源留出，分开首次在线收益PG、冻结记忆重测变化SG和独立泛化GG；MemProbe整理交互/洞见/技能，限制错误轨迹复用。

**任务、设置与指标**：CodeEval-Pro48复杂+48对应子题、HumanEval-Pro120独立题；BrowseComp+100复杂+308子题，BabyAI/ScienceWorld/MMLU。SG=S−F含该任务经验写入及后续整理，不是纯遗忘率。

**重点结果**：MemProbe依赖编码PG+21.9pp、SG−2.1pp、独立GG−0.8pp；流内提高并不消除跨域退化。DC-RS常规SG+4.2却GG−11.7，不能合成普遍持续变强。

**训练与搜索预算**：依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。

**消融与控制**：交互/洞见/技能移除，语法+LLM过滤对oracle，首次/冻结重测/独立留出；错误保留紧凑洞见，不等抛弃所有失败。

**持续改进对象**：被测外部经验库、MemProbe三类记忆

**内环**：首遍执行→记录/整理经验→流内后续任务

**跨轮反馈与外层边界**：冻结所得记忆后重测同题和独立留出；更新算法固定

**反馈与评价器**：记忆构建不见标准答案，用语法与LLM判断；PG/SG/GG分别定义不同复用范围

**评价权限**：记忆构建不见标准答案，用语法与LLM判断；PG/SG/GG分别定义不同复用范围

**验收规则**：首遍执行→记录/整理经验→流内后续任务

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。

**比较条件与限制**：主要非参数记忆，独立来源无指定配对不等绝无语义相关。作者列TTCL workshop不计NeurIPS主会；公开数据入口不是MemProbe完整实现。

**章节与结果表**：v3 §3.1—3.3/4—5；附录B.3—B.6

## Self-Improvement Memory Enables Continual Recursive Self-Improvement

[Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856v2) · [Project](https://lucasxinyu.github.io/sim/)

作者：Yu, Xin; Xia, Fei; Pan, Jiaqi; Tang, Youbao; Liu, Chengzhi; Yu, Adams; Jiang, Sicong; Chen, Yanfei; Xue, Lingzhou; Yu, Ting

出处：arXiv 2026

所读版本：2611.18856v2

所读正文署名顺序：Xin Yu; Fei Xia; Jiaqi Pan; Youbao Tang; Chengzhi Liu; Adams Yu; Sicong Jiang; Yanfei Chen; Lingzhou Xue; Ting Yu

所读版本日期：2026-11-29

first_arxiv_date: 2026-11-13; updated_date: 2026-11-29

[Body](https://arxiv.org/pdf/2611.18856v2)

**方法重点**：给固定harness优化器保存根因、编辑理由、预期/实测结果和来源，在兼容任务/模型改变后沿同一源harness继续修改，而非只移交harness代码。

**机制**：给固定harness优化器保存根因、编辑理由、预期/实测结果和来源，在兼容任务/模型改变后沿同一源harness继续修改，而非只移交harness代码。

**任务、设置与指标**：编码/分类/workspace/工程四域各用本域pass@1、准确率、rubric或奖牌分；主源与目标各10轮×5候选，每题5rollout为执行估计，除专门十对研究其他多单次优化。

**重点结果**：编码十个独立源run配对TB2.1→TB4，Full SIM较harness-only终分平均+2.36pp，95%CI[1.05,3.68]；跨模型workspace示例84.75对73.42非十run均值。

**训练与搜索预算**：匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。

**消融与控制**：同源harness比无SIM、仅根因、完整SIM及冷启动；十对源运行提供运行级统计，其余设置只描述，不能借十对区间覆盖所有域。

**持续改进对象**：harness代码及面向优化器的自改进记忆

**内环**：历史诊断→候选代码编辑→执行评价/选择→记经验

**跨轮反馈与外层边界**：迁任务或模型后继承harness+SIM再优化，外层提案器/规则固定

**反馈与评价器**：训练/验证控制候选与记忆，最终留出分域报告；任务执行记忆与改进理由记忆分开

**评价权限**：训练/验证控制候选与记忆，最终留出分域报告；任务执行记忆与改进理由记忆分开

**验收规则**：历史诊断→候选代码编辑→执行评价/选择→记经验

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。

**比较条件与限制**：Full SIM同时有继承和目标期再更新，未隔离每个字段；代际链有负例，需兼容接口。固定优化器使用更多经验的收益不是优化算法本身自主升级。

**章节与结果表**：v2 §3.1—3.3/4.1—4.4；附录C；Limitations

## The Red Queen G\"odel Machine: Co-Evolving Agents and Their Evaluators

[Paper](https://arxiv.org/abs/2606.26294) · [PDF](https://arxiv.org/pdf/2606.26294v3)

作者：Iacob, Alex; Jovanović, Andrej; Shen, William F.; Burkhardt, Daniel; Kurmanji, Meghdad; Tastan, Nurbek; Sani, Lorenzo; Venanzi, Niccolò Alberto Elia; Nie, Jiayi; Odonnat, Ambroise; Cao, Zeyu; Marino, Bill; Qiu, Xinchi; Antonova, Rika; Lane, Nicholas D.

出处：arXiv 2026

所读版本：2606.26294v3

所读正文题名：The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators

所读正文署名顺序：Alex Iacob; Andrej Jovanović; William F. Shen; Daniel Burkhardt; Meghdad Kurmanji; Nurbek Tastan; Lorenzo Sani; Niccolò Alberto Elia Venanzi; Jiayi Nie; Ambroise Odonnat; Zeyu Cao; Bill Marino; Xinchi Qiu; Rika Antonova; Nicholas D. Lane

所读版本日期：2026-10-08

正文印刷日期标记：actual_read_revision_watermark: 8 Oct 2026

first_arxiv_date: 2026-06-24; updated_date: 2026-10-08

[Body](https://arxiv.org/html/2606.26294v3)

**方法重点**：在共享可编辑工作区共演化任务、评价和meta-agent；评价器只在epoch边界经固定标注锚替换，选择性删除依赖旧评价器的统计记录，避免混用不同时期效用。

**机制**：在共享可编辑工作区共演化任务、评价和meta-agent；评价器只在epoch边界经固定标注锚替换，选择性删除依赖旧评价器的统计记录，避免混用不同时期效用。

**任务、设置与指标**：Polyglot10/49/166任务，DeepSWE按repo28/57/28；APReS/IMO评分各100题测试；写作者和证明者无固定真值，只能取epoch局部优胜再交固定panel终评。

**重点结果**：DeepSWE留出28题低推理82.1%对HGM-H75.0%；走到跳五次搜索各六试验均0.365对0.306，但blended tokens53.8M对48.3M更高。

**训练与搜索预算**：常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。

**消融与控制**：关替换/对抗池/统计擦除；固定reviewer可将自己writer验证接受率推100%，不等真实质量。证明grader full67.3%对耦合HGM65.7%，问题聚类区间重叠，不只报最高点估计。

**持续改进对象**：任务agent、可变评价器及meta代码；固定评分编排与锚

**内环**：树选父→工作区编辑→固定epoch评价→节点/谱系统计

**跨轮反馈与外层边界**：边界换评价器、删旧依赖统计并按需重评分；新epoch目标可变

**反馈与评价器**：训练轨迹给meta，验证选节点与换评价器，测试不反馈；跨epoch可比仅限固定锚角色

**评价权限**：训练轨迹给meta，验证选节点与换评价器，测试不反馈；跨epoch可比仅限固定锚角色

**验收规则**：树选父→工作区编辑→固定epoch评价→节点/谱系统计

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。

**比较条件与限制**：理论固定效用有效性为epoch局部，依赖平衡采样/收敛及可校准工作后验等假设，不是全局不断提高保证。人类accept/grade锚有噪声；panel接受率不等人类科研质量。

**章节与结果表**：v3 §3—5；附录C.5/C.6/D.2/F/G

## SCOPE: Self-Play via Co-Evolving Policies for Open-Ended Tasks

[Paper](https://arxiv.org/abs/2605.31433) · [PDF](https://arxiv.org/pdf/2605.31433v1) · [Code](https://github.com/EdinburghNLP/SCOPE)

作者：Kwan, Wai-Chung; Gema, Aryo Pradipta; Leang, Joshua Ong Jun; Minervini, Pasquale

出处：NeurIPS 2026 poster

所读版本：2605.31433v1

所读正文署名顺序：Wai-Chung Kwan; Aryo Pradipta Gema; Joshua Ong Jun Leang; Pasquale Minervini

正式元数据署名顺序：Wai-Chung Kwan; Aryo Gema; Joshua Jun Leang Ong; Pasquale Minervini

所读版本日期：2026-05-29

代码固定版本：337e54d209f34e02c8fa3c6f14422ca26b855b8d

first_arxiv_date: 2026-05-29; updated_date: 2026-05-29

[Body](https://arxiv.org/pdf/2605.31433v1)

[Venue](https://neurips.cc/virtual/2026/poster/148234)

**方法重点**：Challenger/Solver交替GRPO，用外部文档生成题目和rubric；Judge冻结为初始模型，solver只见题并通过多轮检索补信息差，课程保持中等难度。

**机制**：Challenger/Solver交替GRPO，用外部文档生成题目和rubric；Judge冻结为初始模型，solver只见题并通过多轮检索补信息差，课程保持中等难度。

**任务、设置与指标**：三轮×每角色20步，训练English Wikipedia；八开放+七短答，短答也用LLM judge非精确匹配。三模型不是三独立训练seed；单基准最后迭代也有回退。

**重点结果**：八开放基准Qwen2.5均24.4→34.8、Qwen3 37.7→43.1、OLMo30.7→38.5；冻结第一轮Challenger的Qwen3终点40.5低于43.1。

**训练与搜索预算**：6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。

**消融与控制**：冻结Challenger、检索/回答器交叉替换、rubric生成器与grader分别缩放；固定检索时换iter3回答器和固定回答器换检索都能增益，任务瓶颈不同。

**持续改进对象**：Challenger/Solver权重和文档驱动课程

**内环**：从文档出题/判有效→冻结初始judge写rubric→solver检索回应

**跨轮反馈与外层边界**：交替训练两策略，文档/过滤/长度控制及学习算法固定

**反馈与评价器**：训练由同源冻结judge打逐准则分，最终外部judge不反馈；非无外部信息的自举

**评价权限**：训练由同源冻结judge打逐准则分，最终外部judge不反馈；非无外部信息的自举

**验收规则**：从文档出题/判有效→冻结初始judge写rubric→solver检索回应

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。

**比较条件与限制**：信息来自外部文档，不是封闭系统凭空生成。Judge/rubric协议固定；互信息表达未构成无限持续提升定理。去质量门控/长度惩罚会引起通用题投机和长回答投机。

**实现入口范围**：角色训练/任务rubric生成、检索服务和verl配置；外部文档索引/权重另配。

**章节与结果表**：v1 §3—5；附录E/F

## Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents

[Paper](https://arxiv.org/abs/2609.24663) · [PDF](https://arxiv.org/pdf/2609.24663v1) · [Code](https://github.com/HQ-Lin/EvoPathBench)

作者：Lin, Hongqiang; Liu, Chao; Bai, Xiaofan; Jin, Xuan; Li, Yuhong; Zheng, Nenggan; Cao, Xipeng

出处：arXiv 2026

所读版本：2609.24663v1

所读正文题名：Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents

所读正文署名顺序：Hongqiang Lin; Chao Liu; Xiaofan Bai; Xuan Jin; Yuhong Li; Nenggan Zheng; Xipeng Cao

所读版本日期：2026-09-21

正文印刷日期标记：actual_read_revision_watermark: 21 Sep 2026; manuscript_date_as_printed: Date: September 22, 2026

代码固定版本：a0a596237d888304c25be2828d30c99e2f66b3b7

first_arxiv_date: 2026-09-21; updated_date: 2026-09-21

[Body](https://arxiv.org/html/2609.24663v1)

**方法重点**：在积累、干扰、规则反转三种流中冻结六个artifact检查点，隐藏探针测近分布/转移、保留与规则改写，并以state-off和不学习基线区分状态效应和背景波动。

**机制**：在积累、干扰、规则反转三种流中冻结六个artifact检查点，隐藏探针测近分布/转移、保留与规则改写，并以state-off和不学习基线区分状态效应和背景波动。

**任务、设置与指标**：半合成市场为实验载体，六任务族×三模板×两层1800流；每流五更新、每episode24步/3决策，Qwen3.8-Max/Kimi-K3。CEG是episode评分差，非金融收益率或通用准确率。

**重点结果**：SkillBoost近/迁移CEG1.597/0.537，但仍21.3%路径退化；SkillOpt近0.763/迁−0.273。规则反转排名在Holm校正后无显著可靠赢家。

**训练与搜索预算**：全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。

**消融与控制**：候选宽度/接受保护、state-off、冻结跨模型转移和任务顺序；扩大生成提升候选上限却加大选中损失，保守门控主要少接受而非更会预测留出。

**持续改进对象**：被测记忆、技能与workflow规则artifact

**内环**：学习episode反馈→固定规则改artifact→存checkpoint

**跨轮反馈与外层边界**：冻结artifact上隐藏只读探针，按积累/干扰/反转观察过程

**反馈与评价器**：隐藏探针无反馈且不更新；候选留出评估事后才做，选择时不能读

**评价权限**：隐藏探针无反馈且不更新；候选留出评估事后才做，选择时不能读

**验收规则**：学习episode反馈→固定规则改artifact→存checkpoint

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。

**比较条件与限制**：artifact更新器和模型固定，不测优化器代码自改。50执行种子诊断只针对一个冻结checkpoint：转移96%低于baseline，不是50独立演化源run；半合成交易不等真实部署。

**实现入口范围**：半合成episode/流、评估与聚合分析；README不公开原始模型请求/响应等审计材料，不能当完整实验trace重放。

**章节与结果表**：§3—4；附录B.3/B.4/C.2/C.4

## SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment

[Paper](https://arxiv.org/abs/2604.08988) · [PDF](https://arxiv.org/pdf/2604.08988v3)

作者：Jiang, Sihang; Ma, Lipeng; Hong, Zhonghua; Wang, Keyi; Lu, Zhiyu; Wang, Tengfei; Chen, Shisong; Zhang, Jinghao; Pan, Tianjun; Li, Weijia; Liang, Jiaqing; Xiao, Yanghua

出处：arXiv 2026

所读版本：2604.08988v3

所读正文题名：SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment

所读正文署名顺序：Sihang Jiang; Lipeng Ma; Zhonghua Hong; Keyi Wang; Zhiyu Lu; Tengfei Wang; Shisong Chen; Jinghao Zhang; Tianjun Pan; Weijia Li; Jiaqing Liang; Yanghua Xiao

所读版本日期：2026-05-24

正文印刷日期标记：actual_read_revision_watermark: 24 May 2026

first_arxiv_date: 2026-04-10; updated_date: 2026-05-24

[Body](https://arxiv.org/html/2604.08988v3)

**方法重点**：用Web/本地原子任务的同题重复、变量替换与无关干扰序列，联合评估成功率、token变化、经验保留及记忆噪声，区分单回合能做与跨回合会学。

**机制**：用Web/本地原子任务的同题重复、变量替换与无关干扰序列，联合评估成功率、token变化、经验保留及记忆噪声，区分单回合能做与跨回合会学。

**任务、设置与指标**：R1/R2/R3重题与A2/A3等逻辑变量替换任务，另同题/相似题干扰；五原生系统，主四臂Opus4.6但Codex用GPT5.5。综合雷达为归一化复合指标，不是统一成功率。

**重点结果**：Easy-Correlated GA R1/R3平均198.7k/63.6k token、SR95%；OpenClaw1905.1k/1118.7k、SR96.7%。同近似成功率的费用轨迹可差很大，不能把差异直接归为模型更强。

**训练与搜索预算**：部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。

**消融与控制**：同题对相似题、干扰及记忆拥塞条件；不同模型/系统配置未完全交叉控制，不把归一雷达排名当算法因果结论或元改进证据。

**持续改进对象**：被测系统的跨回合经验与持久状态

**内环**：执行原子任务→保留经验→重题/变体执行

**跨轮反馈与外层边界**：固定序列评估任务效率/稳定性，未自主改评价或更新算法

**反馈与评价器**：任务SR与token轨迹并列，重题与变体/干扰的暴露关系必须标明

**评价权限**：任务SR与token轨迹并列，重题与变体/干扰的暴露关系必须标明

**验收规则**：执行原子任务→保留经验→重题/变体执行

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。

**比较条件与限制**：同逻辑换对象不是开放未见能力；减少token也可能来自重题记忆或缓存，不能独证策略学习。Hermes部分干扰实验未完成，相关结论作者也列为初步。

**章节与结果表**：v3 §4—5；附录A/C

## Self-Evolving Code-with-Image Reasoning

[Paper](https://arxiv.org/abs/2608.11292) · [PDF](https://arxiv.org/pdf/2608.11292v1)

作者：Yang, Tianze; Wu, Liang; Sun, Ruitong; Shi, Yucheng; Wang, Yanqiao; Darbari, Mayank; Liu, Ninghao; Sun, Jin; Hong, Liangjie

出处：arXiv 2026

所读版本：2608.11292v1

所读正文题名：Self-Evolving Code-with-Image Reasoning

所读正文署名顺序：Tianze Yang; Liang Wu; Ruitong Sun; Yucheng Shi; Yanqiao Wang; Mayank Darbari; Ninghao Liu; Jin Sun; Liangjie Hong

所读版本日期：2026-08-11

正文印刷日期标记：actual_read_revision_watermark: 11 Aug 2026

first_arxiv_date: 2026-08-11; updated_date: 2026-08-11

[Body](https://arxiv.org/html/2608.11292v1)

**方法重点**：冻结视觉模型从失败代码轨迹形成短技能，观察反思停滞后升级到可执行反思，用构造真值试修中间算法；按probe搜索、验证投递，测试不参与。

**机制**：冻结视觉模型从失败代码轨迹形成短技能，观察反思停滞后升级到可执行反思，用构造真值试修中间算法；按probe搜索、验证投递，测试不参与。

**任务、设置与指标**：30任务家族，各60训练/32训练内probe/50验证/100测试；验证选最好重启及runner-up，test-100只报告。三种子消融报告验证uplift，不等三次独立完整系统测试均值。

**重点结果**：27B裸代码32.6→技能55.9%，Luna43.0→66.6%；27B技能迁9B达34.5高于自演化30.6，而Luna技能迁9B仅17.9，强作者技能不一定最适合弱执行器。

**训练与搜索预算**：库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。

**消融与控制**：去可执行反思使27B验证平均uplift19.7→13.8pp；部分感知子族反而观察反思更好，干预不是所有任务必需。三种子每任务及最佳seed部署分开。

**持续改进对象**：每任务短文本程序技能库

**内环**：固定模型执行代码→读失败→反思改技能→训练内probe

**跨轮反馈与外层边界**：停滞触发沙箱执行修复，再验证投递；反思机制不更新

**反馈与评价器**：构造真值与训练/验证反馈；验证可选重启，独立测试不反馈

**评价权限**：构造真值与训练/验证反馈；验证可选重启，独立测试不反馈

**验收规则**：固定模型执行代码→读失败→反思改技能→训练内probe

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。

**比较条件与限制**：改的是各任务技能，反思/升级/接受规则固定。验证胜裸求解≥3pp才投递，不保证测试不退；Luna程序假定较强执行鲁棒性，迁弱者可能失效。

**章节与结果表**：§4—5；附录A/F

## More: Mode-Optimized Reasoning with Self-Adaptive Effort for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2610.33684) · [PDF](https://arxiv.org/pdf/2610.33684v2)

作者：Shi, Dianxing; Fu, Dingjie; Lei, Tianyu; Qiu, Wangjie

出处：arXiv 2026

所读版本：2610.33684v2

所读正文题名：MORE: MODE-OPTIMIZED REASONING WITH SELF-ADAPTIVE EFFORT FOR SELF-EVOLVING AGENTS

所读正文署名顺序：Dianxing Shi; Dingjie Fu; Tianyu Lei; Wangjie Qiu

所读版本日期：2026-11-05

正文印刷日期标记：actual_read_revision_watermark: 5 Nov 2026

first_arxiv_date: 2026-10-24; updated_date: 2026-11-05

[Body](https://arxiv.org/html/2610.33684v2)

**方法重点**：先监督初始化直接/短链/长链/代码四模式，再在自产可验证任务上联合优化模式、作答和预算状态，难度/模式带随rollout结果更新；外层优化算法固定。

**机制**：先监督初始化直接/短链/长链/代码四模式，再在自产可验证任务上联合优化模式、作答和预算状态，难度/模式带随rollout结果更新；外层优化算法固定。

**任务、设置与指标**：Stage1有10826 AQuA-RAT原题×四模式=43304记录，GPT5/DeepSeek-R1生成过程；只有Stage2排人工整理数据。7B主两臂各三训练seed，非MORE行沿原文数。

**重点结果**：7B-Base AVG51.9→60.1，Coder48.8→57.3；AVG为代码均值、六数学均值、GSM8K、MMLU-Pro四项再平均，非11基准等权。Coder MBPP69.3→68.8仍降。

**训练与搜索预算**：4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。

**消融与控制**：共享初始化/任务流/检查点选择控制Stage1、预算控制和推理模式等；+10K只改最大长度。ID选checkpoint与OOD终评分开，混来源AZR基线保留协议差异。

**持续改进对象**：策略权重、模式token、难度与预算状态

**内环**：自产可执行题→模式/答案采样→验证→联合回报PPO

**跨轮反馈与外层边界**：更新能力和预算边界产生后续任务/努力分配，固定PPO与模式集合

**反馈与评价器**：执行正确性为训练锚，训练ID分挑checkpoint、外部基准报告；Stage2自产不等全流程无人工数据

**评价权限**：执行正确性为训练锚，训练ID分挑checkpoint、外部基准报告；Stage2自产不等全流程无人工数据

**验收规则**：自产可执行题→模式/答案采样→验证→联合回报PPO

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。

**比较条件与限制**：模式和预算契约预设，不是模型自主改学习算法。训练/推理时间指标较粗；作者未逐项分离MATE-PPO内部耦合项，不能宣称独立因果证实每项。

**章节与结果表**：v2 §3—6；附录A/B/G

## ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization

[Paper](https://arxiv.org/abs/2605.16299) · [PDF](https://arxiv.org/pdf/2605.16299v2)

作者：Huang, Yixu; Yu, Xinglei; Wei, Zhongyu

出处：arXiv 2026

所读版本：2605.16299v2

所读正文题名：ACE: SELF-EVOLVING LLM CODING FRAMEWORK VIA ADVERSARIAL UNIT TEST GENERATION AND PREFERENCE OPTIMIZATION

所读正文署名顺序：Yixu Huang; Xinglei Yu; Zhongyu Wei

所读版本日期：2026-05-21

正文印刷日期标记：actual_read_revision_watermark: 21 May 2026

first_arxiv_date: 2026-04-17; updated_date: 2026-05-21

[Body](https://arxiv.org/html/2605.16299v2)

**方法重点**：同基座solver造代码、adversary造无期望输出测试输入，用执行失败选择对抗偏好并KTO训练，对混合原测试/对抗执行得分筛程序作SFT。

**机制**：同基座solver造代码、adversary造无期望输出测试输入，用执行失败选择对抗偏好并KTO训练，对混合原测试/对抗执行得分筛程序作SFT。

**任务、设置与指标**：CodeContests约4500题训练、五轮，16程序×16对抗输入；原ground-truth测试检查正确性，对抗部分主要检查运行失败。无标准代码不等无标准测试输出。

**重点结果**：4B MBPP25.6→35.8、LCB32.4→37.5；7B LCB30.4→38.9，但平均token522.8→1477.8，并非所有模型域都更短。

**训练与搜索预算**：每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。

**消融与控制**：同测试数随机生成、去KTO、静态测试及不同筛选，区分测试多样性和对抗训练；趋势收敛四五轮不等无限递归。不得与同名Agentic Context Engineering混淆。

**持续改进对象**：solver/adversary适配权重及对抗输入分布

**内环**：造程序/输入→原GT和对抗测试→筛SFT及偏好数据

**跨轮反馈与外层边界**：solver SFT/adversary KTO交替五轮，执行/选择标准不自改

**反馈与评价器**：原GT正确性和对抗运行行为两类信号；外部MBPP/LCB/留出CodeContests功能测试终评

**评价权限**：原GT正确性和对抗运行行为两类信号；外部MBPP/LCB/留出CodeContests功能测试终评

**验收规则**：造程序/输入→原GT和对抗测试→筛SFT及偏好数据

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。

**比较条件与限制**：全程序都失败的输入被删，只是假设更可能非法，不能据此证明有效域覆盖。异常不发生不等语义正确，try/except可能掩盖失败；两角色LoRA适配与外层规则固定。

**章节与结果表**：v2 §3—5；附录A

## SEAGym: An Evaluation Environment for Self-Evolving LLM Agents

[Paper](https://arxiv.org/abs/2606.17546) · [PDF](https://arxiv.org/pdf/2606.17546v1) · [Code](https://github.com/antropy-research/SEAGym)

作者：Zheng, Congjie; Xue, Chuanyi; Liang, Bin; Yang, Jun; Zhang, Changshui

出处：arXiv 2026

所读版本：2606.17546v1

所读正文题名：SEAGym: An Evaluation Environment for Self-Evolving LLM Agents

所读正文署名顺序：Congjie Zheng; Chuanyi Xue; Bin Liang; Jun Yang; Changshui Zhang

所读版本日期：2026-06-16

正文印刷日期标记：actual_read_revision_watermark: 16 Jun 2026

代码固定版本：9e61e14db1f1355de944cd7c5b10c244fc74e82d

代码许可：所保留根LICENSE为Apache-2.0；4个外部子模块及其他依赖的许可和访问条件分别适用。

first_arxiv_date: 2026-06-16; updated_date: 2026-06-16

[Body](https://arxiv.org/html/2606.17546v1)

**方法重点**：在Harbor任务上统一训练批、冻结update-validation、ID/OOD与回放视图；只记录原方法更新，不替它接受、拒绝或回滚，暴露中途损坏和恢复。

**机制**：在Harbor任务上统一训练批、冻结update-validation、ID/OOD与回放视图；只记录原方法更新，不替它接受、拒绝或回滚，暴露中途损坏和恢复。

**任务、设置与指标**：80源训练/35验证/55ID/80OOD，TB2+HLE数学物理→CS/工程，默认五epoch batch20；最优验证snapshot只是报告选择，不供原生更新规则。

**重点结果**：AHE验证40.0→57.1%、ID40.0→49.1、OOD22.5→28.8；TF-GRPO验证+17.1pp但OOD−2.5。AHE回放最终43/80对34，第四epoch却跌至6/80后恢复。

**训练与搜索预算**：AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。

**消融与控制**：批大小、源多样性、跨骨干和逐题fix/forget；最终修13旧失败且忘4旧成功，净+9不能隐藏崩塌段。基准记录更新并不提供防回退保证。

**持续改进对象**：被测提示/技能、工具、中间件与持久harness

**内环**：训练批执行→方法原生更新→保存snapshot

**跨轮反馈与外层边界**：冻结各snapshot测验证/ID/OOD/回放，只做评测不替方法验收

**反馈与评价器**：仅train给更新反馈；验证视图冻评、按最好验证snapshot报告；ID/OOD不反馈

**评价权限**：仅train给更新反馈；验证视图冻评、按最好验证snapshot报告；ID/OOD不反馈

**验收规则**：训练批执行→方法原生更新→保存snapshot

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。

**比较条件与限制**：仅模型外部harness；更多检查点/回放自身有评价费。跨模型迁移不对称：DeepSeek→GPT ID−3.6pp、GPT→GLM−7.3；同骨干ID增益不代表OOD。

**实现入口范围**：提供调度记录、Harbor适配、三基线接口及确定性例子；自主接受或回滚机制不在该实现范围。固定版本选集保留4个reference子模块声明，所指Harbor、agentic-harness-engineering、ACE与TF-GRPO内容及commit未核实。

**章节与结果表**：§3—4；附录B/C/D

## Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning

[Paper](https://arxiv.org/abs/2607.21971) · [PDF](https://arxiv.org/pdf/2607.21971v2)

作者：Wu, Shujin; Qian, Cheng; Chen, Xiusi; Ji, Heng

出处：COLM 2026

所读版本：2607.21971v2

所读正文题名：Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning

所读正文署名顺序：Shujin Wu; Cheng Qian; Xiusi Chen; Heng Ji

所读版本日期：2026-09-17

正文印刷日期标记：actual_read_revision_watermark: 17 Sep 2026

first_arxiv_date: 2026-07-24; updated_date: 2026-09-17

[Body](https://arxiv.org/pdf/2607.21971v2)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/c290d4373c495b2cad0625d6288260f0-Abstract-Conference.html)

**方法重点**：从静态代码池合成带历史/得分的改进上下文，以执行正确性×速度增量训练提案模型，再冻结模型进入演化搜索；直接训练编辑技能，部署时学习程序固定。

**机制**：从静态代码池合成带历史/得分的改进上下文，以执行正确性×速度增量训练提案模型，再冻结模型进入演化搜索；直接训练编辑技能，部署时学习程序固定。

**任务、设置与指标**：训练APPS/TACO/CodeContests/Codeforces，OOD AtCoder/LeetCode/USACO；静态响应池采1—3历史并排序，不是真实在线多轮学习轨迹。相同Qwen3-14B基座比较提案训练。

**重点结果**：八AlgoTune任务50搜索轮的调和平均加速2.045×对AlphaEvolve1.392×；convolve2d却78.128×低于291.338×。七代码集每集50题，主收益非全题库统一排行榜。

**训练与搜索预算**：GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。

**消融与控制**：三集各前10题去历史/打乱历史、SFT、代码RL/奖励改动；效应依小子集。80:20正确/错误种子并非七集逐项最优，不能只重复“全部一致提升”。

**持续改进对象**：离线训练的程序编辑策略、搜索程序种群

**内环**：当前程序+合成历史→改写→执行得分→离线GRPO

**跨轮反馈与外层边界**：训练后固定提案模型在岛式种群搜索，外层选择与优化器不自改

**反馈与评价器**：程序测试/速度监督，部署按执行fitness选优；OOD指训练来源外，搜索仍能读该任务反馈

**评价权限**：程序测试/速度监督，部署按执行fitness选优；OOD指训练来源外，搜索仍能读该任务反馈

**验收规则**：当前程序+合成历史→改写→执行得分→离线GRPO

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。

**比较条件与限制**：改进task程序，不在部署中训练下一代优化器；作为学习型改进算子对照收录。结构编辑距离/CodeBLEU是差异代理，不证明发现新算法或元能力无限增强。

**章节与结果表**：arXiv v2 §2—4；附录A/B；COLM身份另列

## Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents

[Paper](https://arxiv.org/abs/2611.01747) · [PDF](https://arxiv.org/pdf/2611.01747v1)

作者：Zhao, Zeyuan; Shi, Yuanyuan; Yu, Peng; Fu, Lingyue; Zhang, Shao; Wen, Ying

出处：arXiv 2026

所读版本：2611.01747v1

所读正文题名：Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents

所读正文署名顺序：Zeyuan Zhao; Yuanyuan Shi; Peng Yu; Lingyue Fu; Shao Zhang; Ying Wen

所读版本日期：2026-11-01

正文印刷日期标记：actual_read_revision_watermark: 1 Nov 2026

first_arxiv_date: 2026-11-01; updated_date: 2026-11-01

[Body](https://arxiv.org/html/2611.01747v1)

**方法重点**：把是否读经验、读episode或原则、是否先蒸馏原则交给九维状态的contextual bandit，任务反馈同时更新经验与线性路由控制，冻结LLM。

**机制**：把是否读经验、读episode或原则、是否先蒸馏原则交给九维状态的contextual bandit，任务反馈同时更新经验与线性路由控制，冻结LLM。

**任务、设置与指标**：四骨干×四基准，每配置单次在线流；首试OSR与最多四次CSR分开，早先任务重试经验仍可进入后续记忆。固定memory snapshot上换路由与原在线更新比较分别做。

**重点结果**：DeepSeekV3.2 MultiChallenge首试70.7%对最强固定比较50.2%；GPT BBEH首试53.3%但四次累计78.7低于ACE94.4。Kimi SWE首试48.8略低无记忆49.2，非全域支配。

**训练与搜索预算**：token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。

**消融与控制**：同记忆always-both/random、同在线更新always-both、固定路由/阈值、流中点冻结控制器；冻控制器OSR均降，但BigCode CSR59.2→65.4反升，指标不能互代。

**持续改进对象**：episode/指导记忆和bandit路由参数

**内环**：检索摘要→选DIRECT/EPISODE/GUIDE/DISTILL→执行→即时反馈

**跨轮反馈与外层边界**：更新所选路线参数并写/精炼经验，LLM与bandit算法固定

**反馈与评价器**：在线任务完成后反馈，非冻结独立留出学习；OSR首试不等流中每题只花一次调用

**评价权限**：在线任务完成后反馈，非冻结独立留出学习；OSR首试不等流中每题只花一次调用

**验收规则**：检索摘要→选DIRECT/EPISODE/GUIDE/DISTILL→执行→即时反馈

**独立重复单位**：运行单位与重复数见数据、预算及局限字段；未报告者不补造

**总成本口径**：token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。

**比较条件与限制**：即时bandit只见所选路线奖励，没有反事实或完整长期记忆价值；无容量淘汰时可无限增长。主要精细控制实验只GPT5.2，单流无独立seed方差。

**章节与结果表**：§3—4；附录G/H

## FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills

[Paper](https://arxiv.org/abs/2607.21596) · [PDF](https://arxiv.org/pdf/2607.21596v2) · [Code](https://github.com/DEFENSE-SEU/FlowEvo)

作者：Ren, Zeyu; Yue, Ling; Li, Ran; Wang, Yishu; Xu, Shengxiang; Liu, Hanmo; Pan, Shaowu; Di, Shimin

出处：COLM 2026

所读版本：2607.21596v2

所读正文题名：FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills

所读正文署名顺序：Zeyu Ren; Ling Yue; Ran Li; Yishu Wang; Shengxiang Xu; Hanmo Liu; Shaowu Pan; Shimin Di

所读版本日期：2026-08-20

正文印刷日期标记：actual_read_revision_watermark: 20 Aug 2026

代码固定版本：36e81efd4d1fdbabca7366200b15808ebef157fa

first_arxiv_date: 2026-04-18; updated_date: 2026-08-20

[Body](https://arxiv.org/html/2607.21596v2)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/0bcf9cf6ffe26bba3af99e18be0e1d8d-Abstract-Conference.html)

**方法重点**：将成功工作流编译为可调用技能，在直接执行和上下文指导间路由，并以后续使用证据压制负迁移。

**机制**：将成功工作流编译为可调用技能，在直接执行和上下文指导间路由，并以后续使用证据压制负迁移。

**任务、设置与指标**：五全标准split；每基准空库独立，不是跨域技能迁移。固定bank exact71例，85.9%低于文本记忆87.3%但token204.4对377.5；non-exact44题×3顺序132episode。

**重点结果**：v2 ALFWorld85.6±3.8%对AFlow59.2%，9329对30137 token/题；HumanEval95.1%、MBPP79.6%。Qwen3-8B MATH-500反低ExpeL10点。

**训练与搜索预算**：同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。

**消融与控制**：ALFWorld累计开模块33.6→38.8→80.6→85.6；存储无复用仍改变辅助记忆，非完全无效干预。去成功门/20%标签噪声差1.5/1.7点p>.1。

**持续改进对象**：技能代码/接口/测试、辅助记忆及路由统计

**内环**：检索兼容技能→直接调用或条件生成→执行验证

**跨轮反馈与外层边界**：从成功轨迹编译，固定准入/治理规则维护技能库，模型冻结

**反馈与评价器**：主实验ALFWorld在线134题终点反馈；代码/数学遇验证失败可升级尝试；另MBPP三折growth/frozen评估禁写库/路由更新

**评价权限**：主实验ALFWorld在线134题终点反馈；代码/数学遇验证失败可升级尝试；另MBPP三折growth/frozen评估禁写库/路由更新

**验收规则**：接口/重放/禁导入检查；至少5 guided与3 unguided样本且差<−0.1压制。对照抽样非随机因果试验。

**独立重复单位**：ALFWorld/MATH/尺度梯和消融3seed；其余模型族主单配置，不把132episode当132进化run。

**总成本口径**：同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。

**比较条件与限制**：增量消融含交互依赖；小样本guided/unguided不认证因果。MBPP路由差<.6点、区间跨0；不能说执行技能处处优于文本。

**实现入口范围**：编译/检索/路由/准入/ALF与代码数学runner；需外部API与环境。

**章节与结果表**：§3—4；附录A/B.2/E

## S3Gym: Can LLMs Turn Self-Testing and Self-Judging into Self-Improvement?

[Paper](https://arxiv.org/abs/2608.31100) · [PDF](https://arxiv.org/pdf/2608.31100v1)

作者：Shi, Jiajun; Tao, Siyuan; Wu, Yuhao; Wang, Zexuan; Zhang, Jingyuan; Liu, Jiaheng; Lei, Xinping; Zhang, Xinrong; Fang, Siyuan; Tan, Zhewen; Cai, Tianle; Fang, Junhao; Huang, Jiameng; Wang, Yueyang; Liu, Jinkai; Zhang, Yuxuan; Yang, Jian; Li, Zhoujun; Yan, Shen; Huang, Wenhao; Zhang, Ge

出处：arXiv 2026

所读版本：2608.31100v1

所读正文题名：S3Gym: Can LLMs Turn Self-Testing and Self-Judging into Self-Improvement?

所读正文署名顺序：Jiajun Shi; Siyuan Tao; Yuhao Wu; Zexuan Wang; Jingyuan Zhang; Jiaheng Liu; Xinping Lei; Xinrong Zhang; Siyuan Fang; Zhewen Tan; Tianle Cai; Junhao Fang; Jiameng Huang; Yueyang Wang; Jinkai Liu; Yuxuan Zhang; Jian Yang; Zhoujun Li; Shen Yan; Wenhao Huang; Ge Zhang

正文署名位置：Actual PDF p20 §8 Contributions;firstpage explicitly directs readers there. Ordered Core Contributors,Contributors,Corresponding Authors;not a named firstpage byline.

所读版本日期：2026-08-31

正文印刷日期标记：actual_read_revision_watermark: 31 Aug 2026; manuscript_date_as_printed: September 1, 2026

first_arxiv_date: 2026-08-31; updated_date: 2026-08-31

[Body](https://arxiv.org/html/2608.31100v1)

**方法重点**：以七游戏分离宽松探索、严格评价和自判，比较原轨迹、摘要记忆与参数训练能否将反馈转成后续策略。

**机制**：以七游戏分离宽松探索、严格评价和自判，比较原轨迹、摘要记忆与参数训练能否将反馈转成后续策略。

**任务、设置与指标**：7模型完整七游戏；98条模型×游戏×路径run、116117transition不等独立同设置复现。AUC+只计高于起点区域、忽略负面积，游戏尺度不同不跨游戏直接排。

**重点结果**：Qwen3-8B训练Trust最高30、最终仍有收益；PvZ原23、每次训练后6，持续负迁移。GPT5.5摘要Chess AUC+ .474→16.840，PvZ548.499→33.219。

**训练与搜索预算**：30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。

**消融与控制**：比较History/Memory共享种子、交互及解码；二元自判一致与后续涨分相关−.010，校准相关−.018；零奖励多数可抬一致率。

**持续改进对象**：上下文历史/摘要或模型权重，三条路径分开

**内环**：探索动作→环境反馈和自评分

**跨轮反馈与外层边界**：每三探索题做严格评价；记忆汇总或SFT，外层协议固定

**反馈与评价器**：探索/评价seed不交，评价轨迹不入历史/记忆/训练；模型本身自判与可执行环境奖励另比

**评价权限**：探索/评价seed不交，评价轨迹不入历史/记忆/训练；模型本身自判与可执行环境奖励另比

**验收规则**：不提供统计接受/回滚；周期性追加经验或训练，最终/平均/最高/正面积各自报告

**独立重复单位**：主每配置一条探索轨迹；checkpoint/transition不是独立搜索seed。

**总成本口径**：30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。

**比较条件与限制**：3评价episode小样本、训练不对等于无训练计算；Max会择最好点，AUC+不度量回撤；不能从局部判得准推出会持续改进。

**章节与结果表**：§4—6

## ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents

[Paper](https://arxiv.org/abs/2609.17523) · [PDF](https://arxiv.org/pdf/2609.17523v1) · [Code](https://github.com/Gen-Verse/ScienceBuddy)

作者：Xue, Shuhan; Zhong, Jianyuan; Nan, Ziyuan; Li, Wenbin; Yu, Zhaochen; Ding, Jinchao; Gao, Qiang; Zhan, Pengyu; Zhang, Yuntong; Cheng, Tian; Yin, Zhenfei; Wu, Yingcheng; Yang, Ling

出处：arXiv 2026

所读版本：2609.17523v1

所读正文题名：ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents

所读正文署名顺序：Shuhan Xue; Jianyuan Zhong; Ziyuan Nan; Wenbin Li; Zhaochen Yu; Jinchao Ding; Qiang Gao; Pengyu Zhan; Yuntong Zhang; Tian Cheng; Zhenfei Yin; Yingcheng Wu; Ling Yang

所读版本日期：2026-09-15

正文印刷日期标记：actual_read_revision_watermark: 15 Sep 2026

first_arxiv_date: 2026-09-15; updated_date: 2026-09-15

[Body](https://arxiv.org/html/2609.17523v1)

**方法重点**：交替固定模型改指令/技能、固定harness做RL，以科学任务及受限模拟反馈演示模型与工作程序的耦合改进。

**机制**：交替固定模型改指令/技能、固定harness做RL，以科学任务及受限模拟反馈演示模型与工作程序的耦合改进。

**任务、设置与指标**：895库存=96LitQA2+511DbQA+108ProtocolQA+180GWAS，不直接当每项测试分母；288适应对话为另独立harness案例。单尝与pass@4不混。

**重点结果**：三cycle(正文小标题仍称Two-Cycle) test单尝42.2→73.3%，错转对33.3点/对转错2.2点。固定模型val31.1→51.1%；固定H0权重训练pass@4 48.3→67.8%。

**训练与搜索预算**：耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。

**消融与控制**：分别固定权重/固定H0展示两个旋钮有用；不是同总费联合/单旋钮消融，也未隔离每技能与反馈来源。

**持续改进对象**：指令/范围技能及Qwen3.5-4B权重

**内环**：固定模型十步harness搜索→验证选优

**跨轮反馈与外层边界**：每cycle二十RL更新后继承模型/harness再进下一cycle；编辑器及协议固定

**反馈与评价器**：三cycle使用固定独立val选harness，test不回馈；固定模型单独实验用adapt选、另val只报告；模拟器见私有正确性/提交判定，只能给受限回复

**评价权限**：三cycle使用固定独立val选harness，test不回馈；固定模型单独实验用adapt选、另val只报告；模拟器见私有正确性/提交判定，只能给受限回复

**验收规则**：harness组件检查+执行preflight；独立示例H0→H24仅可改指令技能，不能改工具/预算/评价器

**独立重复单位**：未报告独立完整演化run方差；四次尝试不是四次训练运行。

**总成本口径**：耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。

**比较条件与限制**：三cycle内第二cycle初val低于前cycle末，接口重估必要；案例不等真实研究者反馈闭环的独立大样本试验。公开代码简化实验，非完整产品。

**章节与结果表**：§2/4；§7.1—7.3

## When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs

[Paper](https://arxiv.org/abs/2606.28438) · [PDF](https://arxiv.org/pdf/2606.28438v2)

作者：Song, Xinyuan; Cai, Zekun; Zhao, Liang

出处：arXiv 2026

所读版本：2606.28438v2

所读正文题名：When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs

所读正文署名顺序：Xinyuan Song; Zekun Cai; Liang Zhao

所读版本日期：2026-10-12

正文印刷日期标记：actual_read_revision_watermark: 12 Oct 2026

first_arxiv_date: 2026-06-26; updated_date: 2026-10-12

[Body](https://arxiv.org/html/2606.28438v2)

**方法重点**：对比无门控、固定外部规则与模型自评分过滤的五轮代码再训练，诊断接受质量和下游能力的分离。

**机制**：对比无门控、固定外部规则与模型自评分过滤的五轮代码再训练，诊断接受质量和下游能力的分离。

**任务、设置与指标**：四骨干Santa1.1B/Star3B/Qwen1.5B/CodeLlama7B；HumanEval+/MBPP+主端点，200采样估pass@1；LCB近地板不视同等敏感终点。

**重点结果**：Qwen1.5B HumanEval+ .372→.043无门、.098编译、.122 binary；MBPP+ .582→.082/.127/.071。外部编译接收执行有效89.8%，自门32%，仍均能力下降。

**训练与搜索预算**：每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。

**消融与控制**：5% fresh锚在附C.1未改善：retention .180低于无门.364；不同门控主/次端点排序不同；不可宣称外部规则普遍优于自门。

**持续改进对象**：递归训练权重及其自产训练分布

**内环**：当前模型生成→过滤5k样本→微调

**跨轮反馈与外层边界**：新模型再生成；门控规则固定但AI评分随模型变

**反馈与评价器**：Compile只Python编译、Quality仅长度/重复率；Human-gate是模型独立规则，不是人逐条审代码/强语义测试

**评价权限**：Compile只Python编译、Quality仅长度/重复率；Human-gate是模型独立规则，不是人逐条审代码/强语义测试

**验收规则**：固定规则接纳或20k候选取AI分前25%；无能力回退验收；理论自确认条件下退化结论有假设

**独立重复单位**：主轨迹/附C.3单seed；n=200是每题候选，非训练seed。

**总成本口径**：每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。

**比较条件与限制**：附C.3明确focused single-seed，不能称多seed统计保证。compile/质量阈值不等正确性验证；五轮退化不外推所有自训练。

**章节与结果表**：§2—3；附C/H/N/O

## Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence

[Paper](https://arxiv.org/abs/2611.01059) · [PDF](https://arxiv.org/pdf/2611.01059v1)

作者：Sumit, Dipto; Jahan, Syeda Fabiayee; Sadeque, Farig

出处：arXiv 2026

所读版本：2611.01059v1

所读正文题名：Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model’s Confidence

所读正文署名顺序：Dipto Sumit; Syeda Fabiayee Jahan; Farig Sadeque

所读版本日期：2026-10-31

正文印刷日期标记：actual_read_revision_watermark: 31 Oct 2026

first_arxiv_date: 2026-10-31; updated_date: 2026-10-31

[Body](https://arxiv.org/pdf/2611.01059v1)

**方法重点**：把递归自训练的置信温度漂移与答案判别能力分开，诊断重复拟合、截断采样与不同补救措施。

**机制**：把递归自训练的置信温度漂移与答案判别能力分开，诊断重复拟合、截断采样与不同补救措施。

**任务、设置与指标**：Qwen3-1.7B五轮、TriviaQA/NQ固定3k，自评600；准确、AUROC、AP、交叉拟合漂移分列。8B部分诊断不当所有臂复制。

**重点结果**：准确.573→.567、AUROC .711→.704基本不变，校准漂移+.049±.006；高置信五分位准确.867→.800。focal AUROC .742但漂移−.132，校准后ECE .094。

**训练与搜索预算**：LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。

**消融与控制**：半数据两epoch步数匹配；去top-p/单pass机制。精确采样+单pass保生成熵仅一seed，仍出现多选题置信负漂移。focal比半数据AUROC差p=.127未分辨。

**持续改进对象**：模型权重、输出置信及后处理温度

**内环**：自产3000短答案→LoRA两epoch并合并

**跨轮反馈与外层边界**：五轮重采同池；比较损失/样本/温度校准，训练算法不自改

**反馈与评价器**：600不交Global-MMLU终评；g0随机半题拟温度并交换半题；每轮无标签熵匹配仍使用终评输入，非完全封存输入

**评价权限**：600不交Global-MMLU终评；g0随机半题拟温度并交换半题；每轮无标签熵匹配仍使用终评输入，非完全封存输入

**验收规则**：无接受/回滚门；诊断和重校准，不是新自主RSI优化器

**独立重复单位**：主表各3生成/训练seed共享M0；若标明单seed的机制/筛选臂不得扩为三seed。

**总成本口径**：LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。

**比较条件与限制**：标准7干预三seed；自验证半数筛选单seed只警示。无标签重校准以g0有标签校准为锚；恢复温度不等新增知识或防止所有坍塌。

**章节与结果表**：§3—4；附A/C/D

## BenchTrace: A Benchmark for Testing Reflection Ability and Controlled Evolution in LLM Agents

[Paper](https://arxiv.org/abs/2605.29225) · [PDF](https://arxiv.org/pdf/2605.29225v1) · [Code](https://github.com/Alab-NII/BenchTrace)

作者：Huang, Jiahao; Cheng, Fei; Jiang, Junfeng; Yu, Zefan; Aizawa, Akiko

出处：arXiv 2026

所读版本：2605.29225v1

所读正文题名：BenchTrace: A Benchmark for Testing Reflection Ability and Controlled Evolution in LLM Agents

所读正文署名顺序：Jiahao Huang; Fei Cheng; Junfeng Jiang; Zefan Yu; Akiko Aizawa

所读版本日期：2026-05-28

正文印刷日期标记：actual_read_revision_watermark: 28 May 2026

代码固定版本：7bf956950b37a51711562ebecf7a887047957dca

first_arxiv_date: 2026-05-28; updated_date: 2026-05-28

[Body](https://arxiv.org/html/2605.29225v1)

**方法重点**：用带失败实例的快照，分别测检测/定位/诊断与续跑后的失败避免，控制噪声距离和跨子任务迁移。

**机制**：用带失败实例的快照，分别测检测/定位/诊断与续跑后的失败避免，控制噪声距离和跨子任务迁移。

**任务、设置与指标**：1821episode六任务；距离1/5/10，Type1同快照/2同子题/3跨子题，定点续跑不是自由在线自然流。FAR人工校验81.8%、κ.538。

**重点结果**：Qwen/GPT检测.949/.941，诊断模式.451/.558；完整漏斗均<30%。Jericho ReAct score23.5/FAR30.1，ReMem23.8/43.1。旅行任务ReAct分数最高，反思可能负迁移。

**训练与搜索预算**：Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。

**消融与控制**：完全正确反思组FAR .485对.373；定位正确但诊断错可能更差，d10遗忘及跨上下文负迁移。

**持续改进对象**：记忆/反思/技能在受控快照流更新

**内环**：读取信号快照及噪声→生成反思/经验

**跨轮反馈与外层边界**：在截断于目标错误前的测试快照续跑，测FAR/分数

**反馈与评价器**：诊断子题给oracle位置防错误级联；数据双AI标注+人裁核心分歧，诊断judge亦ClaudeSonnet4.6；不是全人独立真值

**评价权限**：诊断子题给oracle位置防错误级联；数据双AI标注+人裁核心分歧，诊断judge亦ClaudeSonnet4.6；不是全人独立真值

**验收规则**：各被测框架原生更新，无统一接受/回滚；FAR检测目标错误是否重现，不要求整题成功

**独立重复单位**：快照/子任务是评估单位；表中大量样本不当多次独立优化run。

**总成本口径**：Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。

**比较条件与限制**：强制到错误现场便于诊断、限制自然轨迹外推；目标错误避免不等任务完成，标签和judge噪声保留；分任务方差和独立进化seed未全报。

**实现入口范围**：数据构建、六任务反思/演化评价和分析；不含受版权保护Jericho ROM/保存游戏。

**章节与结果表**：§3—4；附B.3/D

## COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement

[Paper](https://arxiv.org/abs/2609.33398) · [PDF](https://arxiv.org/pdf/2609.33398v1)

作者：Chen, Siwei; Bao, Xinping; Cai, Xinyu; Cao, Yuan; Jiang, Wan; Chen, Shaohong

出处：arXiv 2026

所读版本：2609.33398v1

所读正文题名：COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement

所读正文署名顺序：Siwei Chen; Xinping Bao; Xinyu Cai; Yuan Cao; Wan Jiang; Shaohong Chen

所读版本日期：2026-09-27

正文印刷日期标记：actual_read_revision_watermark: 27 Sep 2026

first_arxiv_date: 2026-09-27; updated_date: 2026-09-27

[Body](https://arxiv.org/html/2609.33398v1)

**方法重点**：按策略熵和提示注意力状态改策略脚手架，再由新上下文产生下一段在线RL经验，固定任务/奖励/优化器。

**机制**：按策略熵和提示注意力状态改策略脚手架，再由新上下文产生下一段在线RL经验，固定任务/奖励/优化器。

**任务、设置与指标**：Math DAPO17k训练、AIME25三十终评；代码时序train400/cal60/dev100/test200，终评统一抽test100题。不是官方LCB统一榜。

**重点结果**：4B数学最差提示Avg@12 43.06对最强固定40.28%，Pass@12 73.33对66.67%。9B代码Avg34.12/Pass55.67，最佳固定30.42/47.33。

**训练与搜索预算**：100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。

**消融与控制**：仅熵42.0/70.0、仅注意力40.2/66.7、ESPL式41.6/66.7，完整44.3/73.3；共享评提示隔离训练/推理提示作用。

**持续改进对象**：LoRA权重和策略system scaffold

**内环**：固定提示五步RL→冻结checkpoint生成八改提示

**跨轮反馈与外层边界**：最新训练批上重测原提示和候选，选方向最佳，继续新rollout

**反馈与评价器**：熵/注意力历史均值来自变化中的训练历史，非同一模型参考面板；提示候选重测同一最新训练批，非额外留出验收

**评价权限**：熵/注意力历史均值来自变化中的训练历史，非同一模型参考面板；提示候选重测同一最新训练批，非额外留出验收

**验收规则**：保不可变接口；按指定方向选择最优候选而非独立测试性能保证；最后步改提示不回改已训练权重

**独立重复单位**：各训练seed42；Avg/Pass@12为同checkpoint采样，不是12次训练。

**总成本口径**：100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。

**比较条件与限制**：注意力是操作代理非因果证据；候选复用训练批、历史状态非平稳；共享终评十二采样不是十二训练seed，小AIME集合不支撑无限递归。

**章节与结果表**：§3—5；附A/C

## Multi-Task Self-Evolving Harnesses with the Agent as Its Own Optimizer

[Paper](https://arxiv.org/abs/2609.38372) · [PDF](https://arxiv.org/pdf/2609.38372v3) · [Code](https://github.com/xqkkk/self-evolving-harness)

作者：Xu, Qiankai

出处：arXiv 2026

所读版本：2609.38372v3

所读正文题名：Multi-Task Self-Evolving Harnesses with the Agent as Its Own Optimizer

所读正文署名顺序：Qiankai Xu

所读版本日期：2026-11-20

正文印刷日期标记：actual_read_revision_watermark: 20 Nov 2026

代码固定版本：37e14ee23835ba1eccdd63c3af150a15ba2898a2

first_arxiv_date: 2026-09-29; updated_date: 2026-11-20

[Body](https://arxiv.org/html/2609.38372v3)

**方法重点**：同一冻结模型在同一harness先执行多域题、再读完整记录直接编辑自身harness，接续新域时混入旧成功锚。

**机制**：同一冻结模型在同一harness先执行多域题、再读完整记录直接编辑自身harness，接续新域时混入旧成功锚。

**任务、设置与指标**：五ID五OOD；任务配对bootstrap1万次不是进化run方差。Sol主ID三完整run，其他多单run；Claw整体+2.54区间跨0，多模态子集+10.42。

**重点结果**：v3 Sol ID三run平均提升约4.95点；OOD+12.47[8.63,16.32]，主要BrowseComp34→90，其他四域+1.58区间跨0。阶段二旧域均−2.69，GAIA47→38。

**训练与搜索预算**：全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。

**消融与控制**：机制触发分析及batch控制；成功锚未覆盖GAIA适应类，新增终止规则使该类8→0。Luna进化ID低seed17.53点。

**持续改进对象**：harness代码/说明；模型和固定kernel不变

**内环**：五域每域12新训练题→同体proposal→工程检查

**跨轮反馈与外层边界**：五轮多任务后两轮Claw任务+旧锚；外层调度/检查固定

**反馈与评价器**：五域各60train互不复用，heldout不供演化；Claw在阶段一为OOD，阶段二用新train后只称未见任务留出

**评价权限**：五域各60train互不复用，heldout不供演化；Claw在阶段一为OOD，阶段二用新train后只称未见任务留出

**验收规则**：仅编辑范围/行数/mock完整运行等工程检查，失败修复或保父；无性能验收保证

**独立重复单位**：Sol ID三独立完整进化run；其余多单run。任务bootstrap与进化不确定性分开。

**总成本口径**：全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。

**比较条件与限制**：没有同预算冻结优化器因果消融；工程可运行不认证涨分。OOD均值不能说五域均显著；阶段二Claw不再未见域。

**实现入口范围**：固定kernel、演化/修复/留出评估、谱系harness与split；基准外部准备，不含完整原始模型运行trace。

**章节与结果表**：§3—5；附F/G/L/N

## PRISM: A Personalized Dual-Memory Self-Evolving Framework

[Paper](https://arxiv.org/abs/2611.41123) · [PDF](https://arxiv.org/pdf/2611.41123v1)

作者：Zhuang, Qijia; Han, Xueming; Liu, Jiaheng; Zhang, Yuyao; Meng, Fanyu; Feng, Junlan; Ren, Yuxiang

出处：arXiv 2026

所读版本：2611.41123v1

所读正文题名：PRISM: A Personalized Dual-Memory Self-Evolving Framework

所读正文署名顺序：Qijia Zhuang; Xueming Han; Jiaheng Liu; Yuyao Zhang; Fanyu Meng; Junlan Feng; Yuxiang Ren

所读版本日期：2026-11-30

正文印刷日期标记：actual_read_revision_watermark: 30 Nov 2026

first_arxiv_date: 2026-11-30; updated_date: 2026-11-30

[Body](https://arxiv.org/html/2611.41123v1)

**方法重点**：把用户图记忆和agent程序/经验记忆结合，以TIL价值筛池，再用反馈奖励训练本地策略，作为有限记忆—策略适应对照。

**机制**：把用户图记忆和agent程序/经验记忆结合，以TIL价值筛池，再用反馈奖励训练本地策略，作为有限记忆—策略适应对照。

**任务、设置与指标**：Mem-PAL/KnowMe及LoCoMo；GPT4o打分与人200+200样本同意95%/92%。内容一致不等个人真实偏好长期验证。

**重点结果**：本地Mem-PAL平均J1 PRISM32.43→RL37.65，KnowMe41.89→50.91；LoCoMo overall47.73→53.57。本地RL不外推API GPT5-mini。

**训练与搜索预算**：Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。

**消融与控制**：UM/AM/semantic/RL及reward拆分、TIL/阈值扫；参数按KnowMe经验选择，调参可见范围另记，未见独立多轮耦合干预。

**持续改进对象**：用户图/agent经验池及本地Qwen权重

**内环**：多路检索→回答→保存经验与复用价值

**跨轮反馈与外层边界**：T/I/L阈值清池；Qwen另200步GRPO，API骨干不训练

**反馈与评价器**：训练Mem-PAL history train；独立val选checkpoint，终评GPT4o；训练persona奖励提示与终评官方提示分开，不等完全独立judge系统

**评价权限**：训练Mem-PAL history train；独立val选checkpoint，终评GPT4o；训练persona奖励提示与终评官方提示分开，不等完全独立judge系统

**验收规则**：固定TIL加权.35/.4/.25与阈值.5清除；GRPO正则，无独立长期能力回退

**独立重复单位**：主结果未报独立训练/进化seed；人验样本非训练重复。

**总成本口径**：Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。

**比较条件与限制**：支持记忆与策略两个层面适应，未隔离改进器自主升级或多轮持续共演化；主无独立训练seed方差；不同提示降低耦合但不消除模型judge偏差。

**章节与结果表**：§3.4/4；附A/B.2—B.4

## CHIME: Credit-Aware Hierarchical Memory Evolution for Long-Horizon Agentic Planning

[Paper](https://arxiv.org/abs/2609.02074) · [PDF](https://arxiv.org/pdf/2609.02074v1)

作者：Ye, Yongshi; Lan, Tian; Jiang, Feihu; Ye, Muyang; Zhu, Bin; Jia, Qianghuai; Wang, Longyue; Xu, Zhao; Luo, Weihua; Shi, Xiaodong

出处：arXiv 2026

所读版本：2609.02074v1

所读正文题名：CHIME: Credit-Aware Hierarchical Memory Evolution for Long-Horizon Agentic Planning

所读正文署名顺序：Yongshi Ye; Tian Lan; Feihu Jiang; Muyang Ye; Bin Zhu; Qianghuai Jia; Longyue Wang; Zhao Xu; Weihua Luo; Xiaodong Shi

所读版本日期：2026-09-02

正文印刷日期标记：actual_read_revision_watermark: 2 Sep 2026

first_arxiv_date: 2026-09-02; updated_date: 2026-09-02

[Body](https://arxiv.org/html/2609.02074v1)

**方法重点**：先将结果归给规划/执行/两者/外部，再定向更新双记忆的内容及价值，以减轻最终成败的错误信用分配。

**机制**：先将结果归给规划/执行/两者/外部，再定向更新双记忆的内容及价值，以减轻最终成败的错误信用分配。

**任务、设置与指标**：四基准τ²/Vita/BrowseCompZH/BFCL，Qwen3.5/DeepSeekV4；主三随机顺序Avg@3。更强归因与跨骨干另单run不借主方差。

**重点结果**：train平均35.02/38.00；冻结eval较最强基线+2.96/+3.68点。末τ²库129条对AMap3585，后者与无gate曲线75%后下降。

**训练与搜索预算**：最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。

**消融与控制**：去归因eval−2.44，去演化−3.04点；同源3采样稳定87.8—97.9%非真值精度；更强gate还同时换经验生成，不隔离仅归因。

**持续改进对象**：规划/执行外部记忆和价值，骨干冻结

**内环**：各bank先相似检索再价值重排→规划/执行

**跨轮反馈与外层边界**：同骨干Credit Gate反思后只改归因bank，低值剪枝/合并/新增

**反馈与评价器**：任务流7:3按域均衡切；train积累，eval冻结bank不再更新；门控看轨迹/环境反馈非参考答案，评价另Qwen3.6

**评价权限**：任务流7:3按域均衡切；train积累，eval冻结bank不再更新；门控看轨迹/环境反馈非参考答案，评价另Qwen3.6

**验收规则**：confidence≥.5且具体可行动才写；相似>.88合并，复用≥3且值<−.1剪；非独立留出性能门控

**独立重复单位**：主三任务顺序；更强gate和transfer单run。

**总成本口径**：最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。

**比较条件与限制**：Rescued56.3—67.6为回放失败消失非随机因果验证；value与成功相关可能受选择混杂。跨骨干τ²DeepSeek目标30.82仍远低自库36.28。

**章节与结果表**：§3—6；附A/B

## SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration

[Paper](https://arxiv.org/abs/2610.14515) · [PDF](https://arxiv.org/pdf/2610.14515v1) · [Code](https://github.com/cookieApril/SEPM)

作者：Liu, Yi; Zhao, Junwei; Sun, Li; Zhang, Jiansong; Su, Sen

出处：arXiv 2026

所读版本：2610.14515v1

所读正文题名：SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration

所读正文署名顺序：Yi Liu; Junwei Zhao; Li Sun; Jiansong Zhang; Sen Su

所读版本日期：2026-10-10

正文印刷日期标记：actual_read_revision_watermark: 10 Oct 2026

代码固定版本：c26a545cf135d219a97340fbb7a139e0dba70a2e

first_arxiv_date: 2026-10-10; updated_date: 2026-10-10

[Body](https://arxiv.org/html/2610.14515v1)

**方法重点**：以带先决条件的任务图贯通团队黑板、执行对齐与跨任务程序记忆，候选经记录试验才晋升版本。

**机制**：以带先决条件的任务图贯通团队黑板、执行对齐与跨任务程序记忆，候选经记录试验才晋升版本。

**任务、设置与指标**：134ALF/812Web/300Office，每题条件一次base seed0；两host分别比较，跨三基准均值非统一成功率。

**重点结果**：AutoGen ALF89.55/Web38.30/Office54.67，较无mem+29.85/+25.86/+13点；ALF5.2M token较无mem+18.2%，非无成本提高。

**训练与搜索预算**：ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。

**消融与控制**：黑板/记忆/对齐及文本先决条件控制：去显式图−17.16/8.13/12.34；12执行/记忆端点同时变，planner/goaljudge固定。

**持续改进对象**：共享程序图/警告及active版本，骨干/管理规则固定

**内环**：检索≤5兼容程序→监测目标/计划/状态冲突→重对齐

**跨轮反馈与外层边界**：末次轨迹支持节点/依赖抽取，候选验证后入库供后题

**反馈与评价器**：每条件空库、单连续任务流，未见独立冻结终评；主要gpt5-mini执行/记忆/goaljudge同模型

**评价权限**：每条件空库、单连续任务流，未见独立冻结终评；主要gpt5-mini执行/记忆/goaljudge同模型

**验收规则**：safety/state/causal/reproduction及所有试验净效用≥0；默认最少1次重现，causalconfidence.65、risk.5是供给分数非形式保证

**独立重复单位**：每task-condition一次seed0；跨端点敏感性非独立进化seed。

**总成本口径**：ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。

**比较条件与限制**：单顺序无独立演化重复；最低1trial及人为置信不能保证泛化/安全。当前README六七基准与数值不同于对应v1，按论文版本不混。

**实现入口范围**：程序图记忆、验证/晋升、host与benchmark适配；当前README数值/基准扩展与v1不同，不把当前快照当逐字论文版本。

**章节与结果表**：§4—5；附B.5/C

## Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine

[Paper](https://arxiv.org/abs/2510.21614) · [PDF](https://arxiv.org/pdf/2510.21614v3) · [Code](https://github.com/metauto-ai/HGM)

作者：Wenyi Wang; Piotr Piękos; Li Nanbo; Firas Laakom; Yimeng Chen; Mateusz Ostaszewski; Mingchen Zhuge; Jürgen Schmidhuber

出处：ICLR 2026

所读版本：2510.21614v3

所读正文题名：HUXLEY-GÖDEL MACHINE: HUMAN-LEVEL CODING AGENT DEVELOPMENT BY AN APPROXIMATION OF THE OPTIMAL SELF-IMPROVING MACHINE

所读正文署名顺序：Wenyi Wang; Piotr Piękos; Li Nanbo; Firas Laakom; Yimeng Chen; Mateusz Ostaszewski; Mingchen Zhuge; Jürgen Schmidhuber

正式元数据署名顺序：Wang, Wenyi; Piękos, Piotr; Nanbo, Li; Laakom, Firas; Chen, Yimeng; Ostaszewski, Mateusz; Zhuge, Mingchen; Schmidhuber, Jürgen

所读版本日期：2025-10-29

正文印刷日期标记：actual_read_revision_watermark: 29 Oct 2025

代码固定版本：013872d95da978483f5b540e531db063d23890da

first_arxiv_date: 2025-10-24; updated_date: 2025-10-29; formal_publication_date: 2026-04-20; formal_publication_month: 2026-04

[Body](https://arxiv.org/html/2510.21614v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/821d20219c2f14850af1b5220f0ed13f-Abstract-Conference.html)

**方法重点**：将扩展与评价拆开，按谱系后代的CMP估计选父，用有限经验近似研究自改进潜力而非只看当前任务分。

**机制**：将扩展与评价拆开，按谱系后代的CMP估计选父，用有限经验近似研究自改进潜力而非只看当前任务分。

**任务、设置与指标**：主搜索集终分非新泛化；Lite207独立任务、全300含重叠另报。GPT5迁移filtered47.8略低SWEagent48.3，standard57略高56.7。

**重点结果**：800评价SWE56.7对DGM53.3，517对1231 allocatedCPU小时；Poly30.5对27.1，347对2385。SWE500 53.2→61.4；Lite剔交叠34.8→40.1。

**训练与搜索预算**：主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。

**消融与控制**：CMP相关比较去根与含赢家子树减目标泄漏；主方法同时改选父/评价日程/终选，不能只归因元程序变强。SICA360评后上下文故障。

**持续改进对象**：agent代码/谱系；CMP选父和外层TS调度固定

**内环**：选扩展或评价→agent自修改/单题测评

**跨轮反馈与外层边界**：累积clade成功失败，Thompson分配预算，终选best-belief

**反馈与评价器**：主800评测在同60SWE/Polyglot搜索与报告；完整500SWE搜索后Lite300中剔93交叠余207测迁移

**评价权限**：主800评测在同60SWE/Polyglot搜索与报告；完整500SWE搜索后Lite300中剔93交叠余207测迁移

**验收规则**：可执行子代入档，非全需胜父；固定posterior调度。真CMP oracle下的Gödel关联有Assumption1，经验CMP非最优性证明

**独立重复单位**：主每配置单搜索轨迹，相关中的节点不当独立搜索。

**总成本口径**：主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。

**比较条件与限制**：独立搜索seed方差未给；fixed scheduler本身不自改，谱系代理与oracle不同。human-level仅当时特定榜/模型/任务，不能外推通用人类能力。

**实现入口范围**：谱系调度/自改agent与SWE/Polyglot接口

**章节与结果表**：§2—4；附A/C/D/E

## EvoSkillBank: Hierarchical Skill Self-Evolution and Skill-Bank Governance for Continual Agent Learning

[Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/96ea61ab9092264dd2d12a41685eb051-Paper-Conference.pdf)

作者：Shuaiyu Zhou; Jiaying Zhang; Taoyuan Li; Lei Shi; Fengpeng Yue; Cao Liu; Ke Zeng

出处：COLM 2026

所读版本：COLM 2026 publisher PDF, file 96ea61ab9092264dd2d12a41685eb051

所读正文题名：EvoSkillBank: Hierarchical Skill Self-Evolution and Skill-Bank Governance for Continual Agent Learning

所读正文署名顺序：Shuaiyu Zhou; Jiaying Zhang; Taoyuan Li; Lei Shi; Fengpeng Yue; Cao Liu; Ke Zeng

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/96ea61ab9092264dd2d12a41685eb051-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html)

**方法重点**：将成功/失败轨迹提炼、跨episode聚类后合成技能，治理ADD/UPDATE/DEPRECATE/NOOP并用回归子集验收。

**机制**：将成功/失败轨迹提炼、跨episode聚类后合成技能，治理ADD/UPDATE/DEPRECATE/NOOP并用回归子集验收。

**任务、设置与指标**：ALF/Web+七QA，QA部分基线引用SkillRL复现值非该项重跑；三成分为累计消融。15轮ALF48.4→48.2、库92→100，稳定非持续增长。

**重点结果**：ALF48.4%、Web score61.7/SR31.5%、QA均42.0。QA自演化39.4→治理无回归34.3→加回归42.0；54坏改动回滚46，仍漏8。

**训练与搜索预算**：检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。

**消融与控制**：种子bank15.3→28.3 ALF，图初30.2与表不同不合并；固定种子/演化/治理/回归拆分；200候选/域人机同意92.5—93.5%。

**持续改进对象**：外部技能池与版本，不训练骨干

**内环**：技能检索→执行→蒸馏经验/聚合成熟簇

**跨轮反馈与外层边界**：合成技能→邻居关系治理→回归与提交/回滚，固定治理规则

**反馈与评价器**：初库GPT4o生成156技能，后续由Qwen2.5-7B自演化；每轮轨迹回流，再轮成绩不能当从未可见任务泛化

**评价权限**：初库GPT4o生成156技能，后续由Qwen2.5-7B自演化；每轮轨迹回流，再轮成绩不能当从未可见任务泛化

**验收规则**：同benchmark heldout query子集更新前后重测，提升或容忍内退化可接；阈值/样本/最终独立第三集未明确

**独立重复单位**：未报告独立进化seed方差；15轮不是15次完整搜索。

**总成本口径**：检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。

**比较条件与限制**：人机同意不等所有接受都无害，重复heldout gate可过拟合；回归允许小退化。论文称release但未找到作者代码入口，不把SQLite/依赖当实现。

**章节与结果表**：§3—5；附A/B/C

## ACEvo: Adversarial Co-Evolution of Problem Distributions and Solvers for Combinatorial Optimization

[Paper](https://arxiv.org/abs/2506.02594) · [PDF](https://arxiv.org/pdf/2506.02594v2)

作者：Duan, Ruibo; Liu, Yuxin; Ye, Haoran; Dong, Xinyao; Xu, Zhiqiang; Fan, Chenglin

出处：COLM 2026

所读版本：2506.02594v2

所读正文题名：ACEvo: Adversarial Co-Evolution of Problem Distributions and Solvers for Combinatorial Optimization

所读正文署名顺序：Ruibo Duan; Yuxin Liu; Haoran Ye; Xinyao Dong; Zhiqiang Xu; Chenglin Fan

所读版本日期：2026-08-09

正文印刷日期标记：actual_read_revision_watermark: 9 Aug 2026

first_arxiv_date: 2025-06-03; updated_date: 2026-08-09

[Body](https://arxiv.org/html/2506.02594v2)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/683464f40aa1a6b7c939c3e9cd64b1fd-Abstract-Conference.html)

**方法重点**：用冻结LLM交替改实例生成程序和启发式求解程序，按对手弱点、反思记忆与多样性形成符号对抗课程。

**机制**：用冻结LLM交替改实例生成程序和启发式求解程序，按对手弱点、反思记忆与多样性形成符号对抗课程。

**任务、设置与指标**：TSP GLS/ACO、OP/CVRP ACO；OP目标越高越好，与TSP/CVRP反向。表6十完整独立run solver8.10±.16 vs无对抗11.43±.57。

**重点结果**：hardTSP500 gap8.081对ReEvo10.435%，standard1.060对1.034略差；TSPLIB a280 .66对ReEvo .30，不能称逐题全胜。

**训练与搜索预算**：population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。

**消融与控制**：去对抗/反思/变异solver gap11.43/10.21/9.33对8.10；分别生成的hardness也变，不能把不同实例分布差当同题纯能力效应。

**持续改进对象**：实例生成器/启发式代码及反思，非LLM权重

**内环**：当前生成分布测solver→反思变异→选择

**跨轮反馈与外层边界**：solver改善后再进化更难分布，外层演化算子固定

**反馈与评价器**：有最优/最佳已知参考成本；难度相对当前solver，主hard集由系统生成，另TSPLIB外部泛化

**评价权限**：有最优/最佳已知参考成本；难度相对当前solver，主hard集由系统生成，另TSPLIB外部泛化

**验收规则**：solver优胜及少量多样性保留；generator高gap+多样约束；无统计回滚或全程保证

**独立重复单位**：表6十独立随机run均值±SD；其他主表重复数未明确。

**总成本口径**：population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。

**比较条件与限制**：正式身份但正式PDF取用失败，读arxivv2；十run仅明确消融，不借给所有主表。无作者代码确认。

**版本说明**：正式身份由COLM官方核准

**章节与结果表**：§3—4；附C.2/D.3/D.6/D.7

## Variational Co-Evolution via Reinforcement Learning

[Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/54c67d3db2df24a31cf045525f9460b9-Paper-Conference.pdf)

作者：Qiahao Zheng; Hancong Jin; Junbo Niu; Yinjie Wang; Wentao Zhang; Ruixun Zhang

出处：COLM 2026

所读版本：COLM 2026 publisher PDF, file 54c67d3db2df24a31cf045525f9460b9

所读正文题名：Variational Co-Evolution via Reinforcement Learning

所读正文署名顺序：Qiahao Zheng; Hancong Jin; Junbo Niu; Yinjie Wang; Wentao Zhang; Ruixun Zhang

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/54c67d3db2df24a31cf045525f9460b9-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html)

**方法重点**：将提示生成视为潜在决策，以解题正确率奖励提示、以条件正确性校准解答奖励，共同RL训练提示与解题策略。

**机制**：将提示生成视为潜在决策，以解题正确率奖励提示、以条件正确性校准解答奖励，共同RL训练提示与解题策略。

**任务、设置与指标**：MATH500/AIME24/25/AMC24；Avg16解答及Pass16是推理抽样非16训练run；prompt作用在固定base solver上另测，较单看最终分更直接。

**重点结果**：8B AIME24 base59.8/Pass80→VCE64.8/90，指导后66.0/96.7。比solution-only62.5/83.3更高；MATH500 direct93.3。

**训练与搜索预算**：8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。

**消融与控制**：prompt-only/solution-only/正例SFT；固定base解题器换生成提示；未见无正确答案反思或等全流程费对照。

**持续改进对象**：提示/解答生成能力的模型参数，优化规则固定

**内环**：每题8提示×4解答→对错反馈→错解反思提示再4解答

**跨轮反馈与外层边界**：交替提示与解答RL；已知答案指导反思，不是零标签闭环

**反馈与评价器**：MATH训练level3—5约8k；训练反思模板显式给correct_answer(仅分析用)，测试新题只产提示/解答，不用真值选答案

**评价权限**：MATH训练level3—5约8k；训练反思模板显式给correct_answer(仅分析用)，测试新题只产提示/解答，不用真值选答案

**验收规则**：固定GRPO式目标/KL，无独立能力接受/回滚；理论变分/奖励推导不证明任意多轮单调增长

**独立重复单位**：每题16测试生成，未见独立完整训练seed方差。

**总成本口径**：8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。

**比较条件与限制**：提示模板要求不直接给解答，但训练反思看答案；自生成不等自证真值。多模型尺度不是独立seed，主要限可验证数学域。

**章节与结果表**：§3—4；附B/C

## CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?

[Paper](https://arxiv.org/abs/2611.27116) · [PDF](https://arxiv.org/pdf/2611.27116v1) · [Code](https://github.com/AlibabaResearch/CoEvoBench)

作者：Xiao, Chuan; Wang, Baojie; Fan, Haizhao; Du, Hongzhe; Xu, Xander

出处：arXiv 2026

所读版本：2611.27116v1

所读正文题名：CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?

所读正文署名顺序：Chuan Xiao; Baojie Wang; Haizhao Fan; Hongzhe Du; Xander Xu

所读版本日期：2026-11-20

正文印刷日期标记：actual_read_revision_watermark: 20 Nov 2026

代码固定版本：d39a924c8985806933c94777d8e969d6e756262c

代码许可：所保留根LICENSE为MIT；vendor/gorilla和其他外部组件的许可、环境及访问条件分别适用。

first_arxiv_date: 2026-11-20; updated_date: 2026-11-20

[Body](https://arxiv.org/html/2611.27116v1)

**方法重点**：将权重与harness作为共同研究对象，测试改进后的系统能否继续产生有效递归反馈。

**机制**：将权重与harness作为共同研究对象，测试改进后的系统能否继续产生有效递归反馈。

**任务、设置与指标**：5领域×5研究者×3独立开发run/目标；两Base目标。加权分按Base—Instruct差距归一，不是简单准确率。53洁净提交harness16.9→联合21.8；35训练配对换参考harness19.8→2.6。

**重点结果**：Qwen9B加权分Base1.09/Instruct37.42/Astra31.23，约闭合83%差距；28条改善的标记为洁净的轨迹25条最大提升在首步。73/75同时研究两部件、54训练、没有RL；强研究者coding六run训练不如Base而未提交。

**训练与搜索预算**：每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。

**消融与控制**：固定参考harness/权重分解、严格违规重置；轨迹图每pair选候选最多的一run，不能扩成所有run分布。

**持续改进对象**：目标权重与harness；研究者配置含模型和原生CLI

**内环**：研究者编辑、训练并查询selection聚合分

**跨轮反馈与外层边界**：24h内递归提交候选，最终冻结一对目标模型/harness

**反馈与评价器**：visible/selection/test约1:2:2；selection仅聚合，test最终；75轨迹中22确认越权，其中6也训练，不冒充全洁净

**评价权限**：visible/selection/test约1:2:2；selection仅聚合，test最终；75轨迹中22确认越权，其中6也训练，不冒充全洁净

**验收规则**：主协议违规训练重置Base权重但保留harness；另严格全重置分析，审计agent后人工复核非无漏检保证

**独立重复单位**：每研究者×领域×目标3独立开发run；节点/checkpoint非独立run。

**总成本口径**：每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。

**比较条件与限制**：首次修改占主要收益，后续增长弱；权重/harness强耦合，审计重置不证明harness毫无污染；公开实现当前仍有Docker/GPU验收和最终评价接线缺口。

**实现入口范围**：提供评测框架、研究环境与后端适配的部分实现；固定版本文档未建立Docker/GPU镜像验收及最终评价/比较接线的完整覆盖。vendor/gorilla子模块仅保留声明，其内容及commit未核实。

**章节与结果表**：§3—5；附10—19

## RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms

[Paper](https://arxiv.org/abs/2610.09218) · [PDF](https://arxiv.org/pdf/2610.09218v1)

作者：Li, Haoran; Ge, Zengle; Yuan, Xiaomin; Lo, Yui; Zhou, Songlin; Ying, Jiahua; Li, Haoxin; Liu, Qianhui; Liu, Yuanhang; Liu, Jiaqun; Chen, Guokai; Chen, Mingju; Wang, Ruinan; Li, Annan; Wu, Jianmin; Yin, Dawei; Shen, Dou

出处：arXiv 2026

所读版本：2610.09218v1

所读正文题名：RLDISCOVER: LLM-DRIVEN CO-EVOLUTION OF REINFORCEMENT LEARNING ALGORITHMS

所读正文署名顺序：Haoran Li; Zengle Ge; Xiaomin Yuan; YUI LO; Songlin Zhou; Jiahua Ying; Haoxin Li; Qianhui Liu; Yuanhang Liu; Jiaqun Liu; GUOKAI CHEN; Mingju Chen; Ruinan Wang; Annan Li; Jianmin Wu; Dawei Yin; Dou Shen

所读版本日期：2026-10-06

正文印刷日期标记：actual_read_revision_watermark: 6 Oct 2026

first_arxiv_date: 2026-10-06; updated_date: 2026-10-06

[Body](https://arxiv.org/html/2610.09218v1)

**方法重点**：以分解函数搜索和多保真筛选发现RL算法，再以整程序变异合并组件。

**机制**：以分解函数搜索和多保真筛选发现RL算法，再以整程序变异合并组件。

**任务、设置与指标**：17SAC/5PPO/4DQN；跨环境4程序×9环境。Walker列为早期冠军，不能用后期主冠军覆盖；原始回报不同环境不可直接比。

**重点结果**：26算法环境对自家起点均改善，SAC/PPO/DQN中位原始回报+39.8/83.6/32.1%；更强SAC九seed起点中位仅+2.6%。Walker2d来源跨环境冠军均值−.134、2/8为正，不能写全面迁移。

**训练与搜索预算**：每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。

**消融与控制**：8任务×6条件×3进化run；表2±为跨任务SD，附N才是单格搜索SD。去多保真同时去分解/Phase1；PPO早停截断40—65%，L2优势含预算结构，非纯门控效应。

**持续改进对象**：五RL函数与跨轮insight库，不改外层LLM搜索算法

**内环**：UCB1选组件、十候选批次、低增益冻结/贪心合并

**跨轮反馈与外层边界**：Phase2全程序变异，固定PCE/PPE规则

**反馈与评价器**：L0一seed50k步；L1两seed200k；L2三seed1M(部分DQN500k)。L1前5再按L2选优，选择/报告共用L2 seeds，非独立盲测

**评价权限**：L0一seed50k步；L1两seed200k；L2三seed1M(部分DQN500k)。L1前5再按L2选优，选择/报告共用L2 seeds，非独立盲测

**验收规则**：按更高评估回报晋升；合并只要求已观测无退化，无独立统计回退

**独立重复单位**：消融每条件3独立进化run；主表L2训练seed与搜索方差分开。

**总成本口径**：每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。

**比较条件与限制**：主L2三训练seed不是三搜索run；迁移单程序与来源耦合，多保真并非所有家族都赢，最高保真用于选冠军会有选择乐观。

**章节与结果表**：§3—5；附A/D/H/L/N

## CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems

[Paper](https://arxiv.org/abs/2610.33539) · [PDF](https://arxiv.org/pdf/2610.33539v1) · [Code](https://github.com/MINE-USTC/CoEvolve)

作者：Shi, Xufei; Xu, Derong; Chen, Wei; Yao, Yanyu; Zheng, Zhi; Xu, Tong

出处：arXiv 2026

所读版本：2610.33539v1

所读正文题名：CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems

所读正文署名顺序：Xufei Shi; Derong Xu; Wei Chen; Yanyu Yao; Zhi Zheng; Tong Xu

所读版本日期：2026-10-24

正文印刷日期标记：actual_read_revision_watermark: 24 Oct 2026

代码固定版本：cd98401582cd06f0b1cbd6f0c19a126f28a9ff5d

first_arxiv_date: 2026-10-24; updated_date: 2026-10-24

[Body](https://arxiv.org/html/2610.33539v1)

**方法重点**：共同演化串并行协作技能与执行器记忆，用反事实删角色续跑和延迟使用反馈修订。

**机制**：共同演化串并行协作技能与执行器记忆，用反事实删角色续跑和延迟使用反馈修订。

**任务、设置与指标**：ALF/Web两环境；个别clean/heat低于最强基线；反事实删除角色改变其他suffix行为，是系统干预非孤立角色真因。

**重点结果**：ALF134 valid-unseen79.85%对强基线75.37%；Web500购买分70.72对66.81，后者不是成功率。无反事实67.91/57.68，无延迟71.64/63.95。

**训练与搜索预算**：三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。

**消融与控制**：删除反事实、延迟晋升、技能演化等；节省执行阶段不抵消反事实训练开销，未见全费配平控制。

**持续改进对象**：协作结构技能、技能元数据及执行器记忆schema

**内环**：编排/执行→同前缀移除角色的反事实suffix重跑

**跨轮反馈与外层边界**：三轮各50训练题，候选技能下一轮使用后晋升

**反馈与评价器**：ALF官方train和Web train用于改进，eval不训练；训练编排/演化Qwen3.5Plus、执行GPT4.1nano，终评统一Qwen3235B，不是全程同骨干

**评价权限**：ALF官方train和Web train用于改进，eval不训练；训练编排/演化Qwen3.5Plus、执行GPT4.1nano，终评统一Qwen3235B，不是全程同骨干

**验收规则**：每轮4技能候选(2成功/1改善反事实/1失败)，延迟使用证据晋升；非独立heldout统计验收

**独立重复单位**：未报告独立完整演化run方差。

**总成本口径**：三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。

**比较条件与限制**：角色删除重跑较文本推断更直接，但环境随机/后续协作改变仍需控制；无独立完整演化run方差。

**实现入口范围**：训练/评估/轮次/反事实与记忆schema，外部API及ALF/Web环境需另配。

**章节与结果表**：§3—4；附E/F

## Combee: Scaling Prompt Learning for Self-Improving Language Model Agents

[Paper](https://arxiv.org/abs/2604.04247) · [PDF](https://arxiv.org/pdf/2604.04247v2)

作者：Li, Hanchen; He, Runyuan; Zhang, Qizheng; Ji, Changxiu; Mang, Qiuyang; Chen, Xiaokun; Agrawal, Lakshya A; Liao, Wei-Liang; Yang, Eric; Cheung, Alvin; Zou, James; Olukotun, Kunle; Stoica, Ion; Gonzalez, Joseph E.

出处：COLM 2026

所读版本：2604.04247v2

所读正文题名：Combee: Scaling Parallel Prompt Learning for Self-Improving LLM Agents

所读正文署名顺序：Hanchen Li; Runyuan He; Qizheng Zhang; Changxiu Ji; Qiuyang Mang; Xiaokun Chen; Lakshya A Agrawal; Wei-Liang Liao; Eric Yang; Alvin Cheung; James Zou; Kunle Olukotun; Ion Stoica; Joseph E. Gonzalez

所读版本日期：2026-09-25

正文印刷日期标记：actual_read_revision_watermark: 25 Sep 2026

first_arxiv_date: 2026-04-05; updated_date: 2026-09-25

[Body](https://arxiv.org/html/2604.04247v2)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/fe24df54d5ccd95cdf830a309f2bf5c0-Abstract-Conference.html)

**方法重点**：为ACE/GEPA反思更新提供并行扫描、重复反思和动态批次，作为固定优化器工程对照。

**机制**：为ACE/GEPA反思更新提供并行扫描、重复反思和动态批次，作为固定优化器工程对照。

**任务、设置与指标**：TB89按60/29；AppWorld不同子任务均值；naive batch10亦65.4接近Combee，不能写唯一质量优势。

**重点结果**：AppWorld ACE串行均58.1→Combee65.8，86→7min/$1.62→1.67；TB37.9→35.6，42.4→2.4min，速度提升同时质量略低。

**训练与搜索预算**：每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。

**消融与控制**：p增到3/4可恶化；playbook6887对526条，judge覆盖/具体性与库大小混合，非同大小因果对照。

**持续改进对象**：上下文playbook/prompt；并行组织规则固定

**内环**：冻结方法的生成—反思—更新

**跨轮反馈与外层边界**：两级scan聚合与power-law延迟profile选batch，不自改优化规则

**反馈与评价器**：AppWorld90 train/normal heldout；TB60条离线DeepSeek3.2轨迹训练、29题heldout，非在线生成全账

**评价权限**：AppWorld90 train/normal heldout；TB60条离线DeepSeek3.2轨迹训练、29题heldout，非在线生成全账

**验收规则**：沿底层ACE/GEPA更新；LLM聚合非严格满足结合律，无独立无害门

**独立重复单位**：TB三评价run；评价重复不自动等三独立优化训练run。

**总成本口径**：每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。

**比较条件与限制**：依赖的ACE仓库不等Combee作者代码；算法层扩展工程，不证明递归优化器自主升级。

**版本说明**：数值对应arXiv v2

**章节与结果表**：§3—4；附E/G/H

## CausalEvolve: Towards Open-Ended Discovery with Causal Scratchpad

[Paper](https://arxiv.org/abs/2603.14575) · [PDF](https://arxiv.org/pdf/2603.14575v2)

作者：Chen, Yongqiang; Liu, Chenxi; Chen, Zhenhao; Liu, Tongliang; Han, Bo; Zhang, Kun

出处：arXiv 2026

所读版本：2603.14575v2

所读正文题名：CAUSALEVOLVE: TOWARDS OPEN-ENDED DISCOVERY WITH CAUSAL SCRATCHPAD

所读正文署名顺序：Yongqiang Chen; Chenxi Liu; Zhenhao Chen; Tongliang Liu; Bo Han; Kun Zhang

所读版本日期：2026-03-29

正文印刷日期标记：actual_read_revision_watermark: 29 Mar 2026

first_arxiv_date: 2026-03-15; updated_date: 2026-03-29

[Body](https://arxiv.org/html/2603.14575v2)

**方法重点**：用程序因子、回报和近优策略更新选父/灵感偏好，分析因果语言与实测证据的边界。

**机制**：用程序因子、回报和近优策略更新选父/灵感偏好，分析因果语言与实测证据的边界。

**任务、设置与指标**：Hadamard29、256自相关、circle26、15题AIME agent优化；自相关.793是转换后最大化分，不是原始最小自相关。

**重点结果**：表1反驳全面胜出概括：circle最终均2.476低于Shinka2.479，最好2.564低于COAT2.568；AIME均38.89与COAT持平、最好40低于43.33；Hadamard均.568对.521。

**训练与搜索预算**：100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。

**消融与控制**：CausalPlanner Hadamard.567已接近完整.568；个别早期完整更差；跨论文34.4不同模型集成不当受控比较。

**持续改进对象**：程序种群与LLM提出的因子/因果假说

**内环**：因子映射→近优奖励→选父/灵感→变异

**跨轮反馈与外层边界**：COAT从程序—结果观察提因子，固定交替探索/利用规则

**反馈与评价器**：同四任务评价反馈回流；AIME24仅15题被优化，未给独立终评题；ATE来自有限观察数据，不保证无混杂识别

**评价权限**：同四任务评价反馈回流；AIME24仅15题被优化，未给独立终评题；ATE来自有限观察数据，不保证无混杂识别

**验收规则**：正向超近优阈值奖励并折扣，候选按任务分；无统计接受/回滚

**独立重复单位**：三独立搜索seed1/2/3，未给未见AIME独立测试。

**总成本口径**：100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。

**比较条件与限制**：观察因子分数≠真实因果贡献；外层流程固定、未证明持续升级改进器；无独立作者Code。

**章节与结果表**：§3—5；附B/C/D

## Co-evolving Agent Architectures and Interpretable Reasoning for Automated Optimization

[Paper](https://arxiv.org/abs/2604.17708) · [PDF](https://arxiv.org/pdf/2604.17708v2)

作者：Huang, Jiahao; Xu, Peilan; Nan, Xiaoya; Luo, Wenjian

出处：arXiv 2026

所读版本：2604.17708v2

所读正文题名：Co-evolving Agent Architectures and Interpretable Reasoning for Automated Optimization

所读正文署名顺序：Jiahao Huang; Peilan Xu; Xiaoya Nan; Wenjian Luo

所读版本日期：2026-06-02

正文印刷日期标记：actual_read_revision_watermark: 2 Jun 2026

first_arxiv_date: 2026-04-20; updated_date: 2026-06-02

[Body](https://arxiv.org/html/2604.17708v2)

**方法重点**：跨任务演化OR工作流图、推理路径及知识引导变异，并分train/test与整域OOD。

**机制**：跨任务演化OR工作流图、推理路径及知识引导变异，并分train/test与整域OOD。

**任务、设置与指标**：清洗后7数据1564、原2208；WA不是按总题数微平均；知识库增益较图结构小，NLP4LP加知识94.62→93.28略退。

**重点结果**：DeepSeek3.2 Industry81.55/ComplexLP81.98/BWOR84.15%，固定OR-LLM71.51/75.67/76.83；完整等权WA87.0%。收敛test71.1→86.8(T8)→86.3(T15)，train仍升。

**训练与搜索预算**：对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。

**消融与控制**：去知识/图结构消融，人口6→10主要增益，之后算费近倍收益小。N/T“最佳test折中”讨论构成外层选择疑点，需额外封存集，不武断判定已泄漏训练。

**持续改进对象**：共享工作流架构图、路径种群、OR知识模板

**内环**：图重组/语义变异→求解器判定→精英/边更新

**跨轮反馈与外层边界**：固定AOE算子迭代迁移共享架构，不是单题重答

**反馈与评价器**：五域983题切120train/863test；另NLP4LP178+ReSocratic403整域OOD，协议称test不参与fitness

**评价权限**：五域983题切120train/863test；另NLP4LP178+ReSocratic403整域OOD，协议称test不参与fitness

**验收规则**：五域等权fitness、逆子集大小抽样；测试目标值相对误差≤1e−3，非完整形式语义验证

**独立重复单位**：十独立演化run均值±SD，部分引用baseline无重复者不补猜。

**总成本口径**：对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。

**比较条件与限制**：固定外层算法，知识模板是外部先验；十run方差不解除超参数测试窥视；执行目标匹配不认证所有建模约束等价。

**章节与结果表**：§III—V；S-II/S-III

## MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild

[Paper](https://arxiv.org/abs/2603.17187) · [PDF](https://arxiv.org/pdf/2603.17187v1) · [Code](https://github.com/aiming-lab/MetaClaw)

作者：Xia, Peng; Chen, Jianwen; Yang, Xinyu; Tu, Haoqin; Liu, Jiaqi; Xiong, Kaiwen; Han, Siwei; Qiu, Shi; Ji, Haonian; Zhou, Yuyin; Zheng, Zeyu; Xie, Cihang; Yao, Huaxiu

出处：arXiv 2026

所读版本：2603.17187v1

所读正文题名：MetaClaw: Just Talk – An Agent That Meta-Learns and Evolves in the Wild

所读正文署名顺序：Peng Xia; Jianwen Chen; Xinyu Yang; Haoqin Tu; Jiaqi Liu; Kaiwen Xiong; Siwei Han; Shi Qiu; Haonian Ji; Yuyin Zhou; Zeyu Zheng; Cihang Xie; Huaxiu Yao

所读版本日期：2026-03-17

正文印刷日期标记：actual_read_revision_watermark: 17 Mar 2026

first_arxiv_date: 2026-03-17; updated_date: 2026-03-17

[Body](https://arxiv.org/html/2603.17187v1)

**方法重点**：失败蒸馏技能与闲时LoRA策略更新分离，利用版本buffer控制支持/查询反馈。

**机制**：失败蒸馏技能与闲时LoRA策略更新分离，利用版本buffer控制支持/查询反馈。

**任务、设置与指标**：GPT5.2只Skills、Kimi有Full五天RL；模拟难度非平稳，不可从折线下降直接推遗忘；没有MAML式对演化器求高阶梯度。

**重点结果**：Kimi PartI21.4→Full40.6，文件2.0→16.5%；II文件18.2→Skills33.8→Full51.9；部分MC准确下降。AutoResearchClaw仅skills，19可评stage18→19，非科研成果质量验证。

**训练与搜索预算**：未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。

**消融与控制**：skills/Full比较，文件完成与MC需分开；无代际buffer规则消融；研究管线同题重复非独立科学发现。

**持续改进对象**：外部技能与云端LoRA策略；调度器规则固定

**内环**：失败轨迹合成技能后注入→新query反馈

**跨轮反馈与外层边界**：PRM/GRPO慢更新，按日历/OS闲时换权重

**反馈与评价器**：934题/44模拟天为作者构造流，非真实用户；PartI346/30天、II588/14天，日内文件延续/旧题反馈可见，非封存第三终评

**评价权限**：934题/44模拟天为作者构造流，非真实用户；PartI346/30天、II588/14天，日内文件延续/旧题反馈可见，非封存第三终评

**验收规则**：Algo/§3.4换技能代际时清空≤旧代际buffer，仅当前代际成功query可训练；§3.3多版本表述有歧义，不声称全版本混训

**独立重复单位**：未报告独立完整训练run方差；模拟天数/题数非run数。

**总成本口径**：未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。

**比较条件与限制**：快慢更新机制仍为固定人工协议

**章节与结果表**：§3—4；算法1

## SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning

[Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234v2) · [Code](https://github.com/aiming-lab/SkillRL)

作者：Peng Xia; Jianwen Chen; Hanyang Wang; Jiaqi Liu; Kaide Zeng; Yu Wang; Siwei Han; Yiyang Zhou; Xujiang Zhao; Haifeng Chen; Zeyu Zheng; Cihang Xie; Huaxiu Yao

出处：NeurIPS 2026 poster

所读版本：2602.08234v2

所读正文署名顺序：Peng Xia; Jianwen Chen; Hanyang Wang; Jiaqi Liu; Kaide Zeng; Yu Wang; Siwei Han; Yiyang Zhou; Xujiang Zhao; Haifeng Chen; Zeyu Zheng; Cihang Xie; Huaxiu Yao

正式元数据署名顺序：Peng Xia; Jianwen Chen; Hanyang Wang; Jiaqi Liu; Kaide Zeng; Yu Wang; Siwei Han; Yiyang Zhou; Xujiang Zhao; Haifeng Chen; Zeyu Zheng; Cihang Xie; Huaxiu Yao

所读版本日期：2026-10-07

代码固定版本：4d984d455b9b02f0bad283cbe9ab3d66a7e5b89d

first_arxiv_date: 2026-02-09; updated_date: 2026-10-07

[Body](https://arxiv.org/html/2602.08234v2)

[Venue](https://neurips.cc/virtual/2026/poster/156011)

**方法重点**：教师从成败蒸馏分层技能，先SFT再GRPO并从验证失败递归扩库，区分强教师与同策略自蒸馏。

**机制**：教师从成败蒸馏分层技能，先SFT再GRPO并从验证失败递归扩库，区分强教师与同策略自蒸馏。

**任务、设置与指标**：ALF7500/Web2400 SFT样本，三epoch后GRPO；QA NQ/Hotpot训练，其余OOD；Web score85.2不同SR72.7。

**重点结果**：Qwen7B o3教师ALF89.9/WebSR72.7/QA47.1；同策略教师42.5/19.6/35.7。Kimi自蒸馏88.5/73.4/49.0仍低于o3版91.4/77.6/52.2，强基模可自蒸馏但非弱模型零教师保证。

**训练与搜索预算**：8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。

**消融与控制**：动态库比静态ALF+5.5/Web+2.4pp；分层消融仅保任务技能，不是同token预算平铺；教师能力消融直接揭示外部能力贡献。

**持续改进对象**：Qwen策略权重与通用/任务技能库

**内环**：总注入通用技能并检索top6任务技能→交互RL

**跨轮反馈与外层边界**：每五步检查验证类别SR<.4，分析至多10/5失败、每次至多3新技能

**反馈与评价器**：o3教师常驻，验证失败参与技能生成，不是封存终评；最终ALF/Web及七QA协议与训练分开

**评价权限**：o3教师常驻，验证失败参与技能生成，不是封存终评；最终ALF/Web及七QA协议与训练分开

**验收规则**：按验证失败更新技能、GRPO奖励/KL，不是独立无退化验收；counterfactual lessons是文本推断非同状态重跑

**独立重复单位**：未报告独立完整训练run方差；九benchmark不是九训练重复。

**总成本口径**：8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。

**比较条件与限制**：所列实验对应arXiv v2；NeurIPS论文集版本未确认。完整训练的独立seed方差未报告。

**实现入口范围**：复用固定commit的GRPO训练、技能更新、SFT样本生成及ALF/Web/search接口

**章节与结果表**：§3.1—3.3；§4.1—4.4；附D.1—D.3

## EvoX: Meta-Evolution for Automated Discovery

[Paper](https://arxiv.org/abs/2602.23413) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fc9f83d9925e6885e8f1ae1e17b3c44b-Paper-Conference.pdf) · [Code](https://github.com/skydiscover-ai/skydiscover)

作者：Shu Liu; Shubham Agarwal; Monish Maheswaran; Mert Cemri; Qiuyang Mang; Zhifei Li; Ashwin Naren; Ethan Boneh; Audrey Cheng; Alexander Du; Melissa Pan; Kurt Keutzer; Alvin Cheung; Koushik Sen; Alex Dimakis; Matei Zaharia; Ion Stoica

出处：COLM 2026

所读版本：COLM 2026 publisher PDF, file fc9f83d9925e6885e8f1ae1e17b3c44b

所读正文题名：EvoX: Meta-Evolution for Automated Discovery

所读正文署名顺序：Shu Liu; Shubham Agarwal; Monishwaran Maheswaran; Mert Cemri; Qiuyang Mang; Zhifei Li; Ashwin Naren; Ethan Boneh; Audrey Cheng; Alexander Du; Melissa Pan; Kurt Keutzer; Alvin Cheung; Koushik Sen; Alex Dimakis; Matei Zaharia; Ion Stoica

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

代码固定版本：0d932b690670a7e544388ad362e9876c8bd256a0

first_arxiv_date: 2026-02-26; updated_date: 2026-03-16

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/fc9f83d9925e6885e8f1ae1e17b3c44b-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/fc9f83d9925e6885e8f1ae1e17b3c44b-Abstract-Conference.html)

**方法重点**：在停滞时重写选父、灵感选择与变异策略，直接让搜索策略代码随任务适应。

**机制**：在停滞时重写选父、灵感选择与变异策略，直接让搜索策略代码随任务适应。

**任务、设置与指标**：GPT5/Gemini3各三搜索run；跨论文AlphaEvolve不同预算参考不当同台受控结果。

**重点结果**：GPT5数学best7/8、mean6/8胜；Frontier均62.6/中75.5对Open50.5/56.2。Cloudcast full均674反差于无条件改写655(越低越好)，并非条件化逐题最优。

**训练与搜索预算**：严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。

**消融与控制**：无条件改写Signal.6396低于full.7106，但Cloudcast反向；4任务手写anneal/adaptive对照不排尽所有人工算法；策略有效率非能力验收率。

**持续改进对象**：候选程序及可执行搜索策略，元生成/触发/计分协议固定

**内环**：现策略生成候选→执行分数→保留种群

**跨轮反馈与外层边界**：停滞窗口约10%预算后GPT5改策略，条件化历史和种群描述

**反馈与评价器**：196任务(8数学/6系统/10ALE/172Frontier)反馈用于搜索；无跨域独立冻结元策略训练证明

**评价权限**：196任务(8数学/6系统/10ALE/172Frontier)反馈用于搜索；无跨域独立冻结元策略训练证明

**验收规则**：功能合法门99.5%仅保运行；策略分依赖Δbest/log起点/窗口，合法新策略不保证质量更高

**独立重复单位**：每骨干三独立搜索run，100调用为预算不是重复数。

**总成本口径**：严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。

**比较条件与限制**：最接近自改优化器的一类，但元改写器/触发器仍固定，有限预算三run不证明无界RSI；官方作者次序与arXiv分开保留。

**实现入口范围**：较广SkyDiscover框架内已见EvoX controller/database/context_builder/config及评测接口，不把SkySynth等额外模块当论文全部实验复现。

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§3—5；附A/B

## Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning

[Paper](https://arxiv.org/abs/2511.16043) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/01977a08d8e76cf4df40b5b57407c9eb-Paper-Conference.pdf) · [Code](https://github.com/aiming-lab/Agent0)

作者：Peng Xia; Kaide Zeng; Jiaqi Liu; Can Qin; Fang Wu; Yiyang Zhou; Caiming Xiong; Huaxiu Yao

出处：COLM 2026

所读版本：COLM 2026 publisher PDF, file 01977a08d8e76cf4df40b5b57407c9eb

所读正文题名：Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning

所读正文署名顺序：Peng Xia; Kaide Zeng; Jiaqi Liu; Can Qin; Fang Wu; Yiyang Zhou; Caiming Xiong; Huaxiu Yao

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

代码固定版本：f775b5101e62fe92976831adf4a21a38fcc0a767

first_arxiv_date: 2025-11-20; updated_date: 2026-09-21

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/01977a08d8e76cf4df40b5b57407c9eb-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/01977a08d8e76cf4df40b5b57407c9eb-Abstract-Conference.html)

**方法重点**：同Base初始化出题与解题模型，以不确定性/工具使用驱动出题，再以多数伪标签训练执行器。

**机制**：同Base初始化出题与解题模型，以不确定性/工具使用驱动出题，再以多数伪标签训练执行器。

**任务、设置与指标**：七数学+三通用；AMC/AIME mean@32其余greedy pass1。Agent0逐题并非全胜：8B AMC62.4低Socratic63.7，SuperGPQA33.0低Absolute33.5。

**重点结果**：8B math49.2→58.2(工具Base53.2)，三轮55.1→56.5→58.2；General三域平均约28.7→36.7。Table2 overall42.1将MathAVG作为一个域，不是十题库微平均。

**训练与搜索预算**：每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。

**消融与控制**：去课程训练math58.2→46.8、去tool reward48.7、去ADPO56.2；General消融36.7不同Table2含math的overall42.1，不混用。

**持续改进对象**：课程与执行器权重，GRPO/ADPO规则固定

**内环**：出题→十解多数/一致度→工具交互与伪标签训练

**跨轮反馈与外层边界**：三轮先固定executor训curriculum、再固定curriculum训executor

**反馈与评价器**：无需人标训练题；多数答案是内生伪真值，Python执行反馈不自动验证题目正确。附A表8另给GPT4o答案judge，未明确其覆盖范围，不推成训练无任何外部判别器

**评价权限**：无需人标训练题；多数答案是内生伪真值，Python执行反馈不自动验证题目正确。附A表8另给GPT4o答案judge，未明确其覆盖范围，不推成训练无任何外部判别器

**验收规则**：任务一致度带筛选；ADPO按一致度缩优势、歧义时放宽上截断，无独立能力接受/回滚

**独立重复单位**：三演化轮非三独立训练seed；未报告完整训练run方差。

**总成本口径**：每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。

**比较条件与限制**：声称from scratch指从既有Base开始、非零预训练；δ=.25对应理论[.25,.75]却正文写.3—.8，阈值实现未明确。peak checkpoint选择未见独立第三集，多数一致不保真。

**实现入口范围**：Agent0课程/执行器RL与VeRL工具脚本；当前总库还含Agent0-VL，不将其结果倒填Agent0。

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§3—4；附A/D/F

## The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows

[Paper](https://arxiv.org/abs/2608.06714) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/414f31013a771e4325c29aefecae5471-Paper-Conference.pdf)

作者：Junbo Li; Boyi Liu; Canwen Xu; Yite Wang; Yuxiong He; Zhangyang Wang; qiang liu; Zhewei Yao

出处：COLM 2026

所读版本：COLM 2026 publisher PDF, file 414f31013a771e4325c29aefecae5471

所读正文题名：The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows

所读正文署名顺序：Junbo Li; Boyi Liu; Canwen Xu; Yite Wang; Yuxiong He; Zhangyang Wang; Qiang Liu; Zhewei Yao

所读版本日期：未知

正文印刷日期标记：venue_label: Published as a conference paper at COLM 2026

first_arxiv_date: 2026-08-07; updated_date: 2026-08-31

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/414f31013a771e4325c29aefecae5471-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/414f31013a771e4325c29aefecae5471-Abstract-Conference.html)

**方法重点**：把优化问题交给具Python/终端与持久lessons的通用agent，作为固定优化循环对照。

**机制**：把优化问题交给具Python/终端与持久lessons的通用agent，作为固定优化循环对照。

**任务、设置与指标**：14任务三类；ARC120按pass2逐题程序搜索，不当跨新任务元学习。Crypto从人工迭代/提炼提示后的基线接续，private leaderboard.1110/rank6不是全无人冷启动。

**重点结果**：AIME52±.67对GEPA50.67±1.15、TB53.33±1.96对42.22±1.28。ML NanoGPT .976±.008与ClaudeCode .974±.010未分辨；IMG83.99对78.59。

**训练与搜索预算**：prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。

**消融与控制**：去memory/Python，AIME49.33/51.33，TB48.15/51.11；NanoGPT挑一个成功run的lessons跨seed迁移是案例非独立跨域统计。

**持续改进对象**：目标prompt/程序/训练配置与lessons.md，不改自身harness/权重

**内环**：工具探索→验证反馈→写记忆，压缩后重发状态

**跨轮反馈与外层边界**：通用固定agent循环自主选搜索动作，非自重写优化器代码

**反馈与评价器**：prompt train可见trace、val仅聚合、test终报；AIME45/45(train/val22—24)→25测试30题；TB22/22/45

**评价权限**：prompt train可见trace、val仅聚合、test终报；AIME45/45(train/val22—24)→25测试30题；TB22/22/45

**验收规则**：可综合新终稿而非机械取最高val；无独立无退化门，test不回馈prompt演化

**独立重复单位**：主要每实验三独立优化run；AIME/TB重复评价5/3次不同于优化run。

**总成本口径**：prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。

**比较条件与限制**：固定harness的通用agent可以强，不能将其收益归给递归自改；NanoGPT/IMG优化val本身是报告端点，独立盲测需分任务判断。

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§2—3；附F/H/I

## Self-Evolving Curriculum for LLM Reasoning

[Paper](https://arxiv.org/abs/2505.14970) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/409fcc9d24b549969b8b9be68b56a7be-Paper-Conference.pdf) · [Code](https://github.com/ServiceNow/sec)

作者：Xiaoyin Chen; Jiarui Lu; Minsu Kim; Dinghuai Zhang; Jian Tang; Alexandre Piché; Nicolas Gontier; Yoshua Bengio; Ehsan Kamalloo

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Self-Evolving Curriculum for LLM Reasoning

所读正文署名顺序：Xiaoyin Chen; Jiarui Lu; Minsu Kim; Dinghuai Zhang; Jian Tang; Alexandre Piché; Nicolas Gontier; Yoshua Bengio; Ehsan Kamalloo

所读版本日期：未知

first_arxiv_date: 2025-05-20; updated_date: 2025-10-30

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/409fcc9d24b549969b8b9be68b56a7be-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/409fcc9d24b549969b8b9be68b56a7be-Abstract-Conference.html)

**方法重点**：非平稳bandit按平均绝对优势代理选择预定义难度/题型，控制课程与学习模型的耦合。

**机制**：非平稳bandit按平均绝对优势代理选择预定义难度/题型，控制课程与学习模型的耦合。

**任务、设置与指标**：Countdown/Zebra/ARC1D前三难度各10k train/200heldout，第四OOD；MATH已标题；八生成avgpass1非八训练seed。

**重点结果**：3B Countdown OOD .542对random.479；7B反为.555<.566，ARC OOD .418<.436、MATH500 .761<.774；7B AIME .175>.138。

**训练与搜索预算**：规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。

**消融与控制**：PPO/RLOO另测，3/5经验bins；normalized优势会改变采样代理；ordered有时ID更强，不总结全面胜随机。

**持续改进对象**：RL模型及题类Q值；题池/分类与bandit规则固定

**内环**：Boltzmann选类→类内均匀采样→RL更新

**跨轮反馈与外层边界**：TD0 EMA跟踪学习价值，并非自创训练算法

**反馈与评价器**：固定有标注题池/答案；人工难度或预计算经验成功率分类；heldout/OOD另测，best checkpoint选择集未明确

**评价权限**：固定有标注题池/答案；人工难度或预计算经验成功率分类；heldout/OOD另测，best checkpoint选择集未明确

**验收规则**：无能力接受/回滚；绝对优势是梯度norm近似，二元期望2p(1−p)非长期增益保证

**独立重复单位**：未明确独立完整训练seed；八评估生成/三个难度不作重复。

**总成本口径**：规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。

**比较条件与限制**：固定RL加自适应采样，非零数据自举或改写优化器

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§2—3；附A/C

## Dr. Zero: Self-Evolving Search Agents without Training Data

[Paper](https://arxiv.org/abs/2601.07055) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/8204f54f6cd8f0db1765a274e94ceaac-Paper-Conference.pdf)

作者：Zhenrui Yue; Kartikeya Upasani; Xianjun Yang; Suyu Ge; Shaoliang Nie; Yuning Mao; Zhe Liu; Dong Wang

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Dr. Zero: Self-Evolving Search Agents without Training Data

所读正文署名顺序：Zhenrui Yue; Kartikeya Upasani; Xianjun Yang; Suyu Ge; Shaoliang Nie; Yuning Mao; Zhe Liu; Dong Wang

所读版本日期：未知

first_arxiv_date: 2026-01-11; updated_date: 2026-07-21

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/8204f54f6cd8f0db1765a274e94ceaac-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/8204f54f6cd8f0db1765a274e94ceaac-Abstract-Conference.html)

**方法重点**：从外部文档构造QA并交替训练出题与搜索解题，以hop分组奖励缓解出题稀疏。

**机制**：从外部文档构造QA并交替训练出题与搜索解题，以hop分组奖励缓解出题稀疏。

**任务、设置与指标**：7QA EM；固定hop4:3:2:1；3B三轮.304→.319→.326，但个别题库回落。

**重点结果**：七QA均3B .326略低SearchR1 .327，7B .372低.384；7B三轮.366→.372→.360，主表取第二轮；单跳较强、多跳有退化。

**训练与搜索预算**：HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。

**消融与控制**：无初始文档.245；HRPO.326对GRPO.320而部分多跳GRPO更强；延长3B每cycle100步.302低50步.304。

**持续改进对象**：proposer/solver模型权重；hop比例与训练规则固定

**内环**：Wiki种子→出QA/答案→solver搜索并匹配该答案

**跨轮反馈与外层边界**：三cycle每方50步；HRPO只用于proposer，solver普通GRPO

**反馈与评价器**：无人工QA但有外部Wiki文档及E5索引；自提答案非外部独立真值，不能称无信息输入

**评价权限**：无人工QA但有外部Wiki文档及E5索引；自提答案非外部独立真值，不能称无信息输入

**验收规则**：按格式/答案匹配/适中难度奖励，无能力验收/回滚

**独立重复单位**：附A2有SD但每格重复单位/n未明，不补猜完整训练seed。

**总成本口径**：HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。

**比较条件与限制**：best iteration的独立选择准则未明；附A2十追加实验未说明每格n/重复单位，不能宣称三训练seed。名称按正式Dr.Zero纠正候选jzero别名。

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§3—4；附A

## Evolving Programmatic Skill Networks

[Paper](https://arxiv.org/abs/2601.03509) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/5951641ad71b0052cf776f9b71f18932-Paper-Conference.pdf) · [Code](https://github.com/evolving-skill-networks/psn)

作者：Haochen Shi; Xingdi Yuan; Bang Liu

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Evolving Programmatic Skill Networks

所读正文署名顺序：Haochen Shi; Xingdi Yuan; Bang Liu

所读版本日期：未知

代码固定版本：6cf5651860837a92add436e165a1c24e5c77c436

first_arxiv_date: 2026-01-07; updated_date: 2026-06-22

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/5951641ad71b0052cf776f9b71f18932-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/5951641ad71b0052cf776f9b71f18932-Abstract-Conference.html)

**方法重点**：用可执行技能图连接参数、契约与调用，以失败归因/修补和重构控制长期技能维护。

**机制**：用可执行技能图连接参数、契约与调用，以失败归因/修补和重构控制长期技能维护。

**任务、设置与指标**：Minecraft/MineDojo/Mineflayer与Crafter；Voyager58技能重构为65artifacts含wrapper，不能据“压缩”写节点更少；组合成功.6875对PSN.8462。

**重点结果**：六run钻石GPT5mini35±16轮、Qwen49±18，均6/6；Voyager Qwen1/6。obsidian GPT仅1/6，非稳健全技能掌握。

**训练与搜索预算**：107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。

**消融与控制**：Qwen接口/知识勘误+33pp而GPT+2pp，不能全归图结构；成熟度仍ε=.1更新，不是旧技能永久冻结。

**持续改进对象**：技能代码图、前后置条件、参数与成熟度

**内环**：符号反向链规划优先→LLM补足→执行→REFLECT/PATCH

**跨轮反馈与外层边界**：固定top-down归因/bottom-up修补及五重构模式，LLM权重冻结

**反馈与评价器**：Minecraft/Crafter固定技术树流；SRR重测已学任务，不是封存未见域；静态检查与模型知识勘误另贡献

**评价权限**：Minecraft/Crafter固定技术树流；SRR重测已学任务，不是封存未见域；静态检查与模型知识勘误另贡献

**验收规则**：139重构43预检拒/96应用；最近三任务下降>20%回滚，仅局部窗口不保所有旧技能

**独立重复单位**：主每骨干六独立run，费用三run子集分列。

**总成本口径**：107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。

**比较条件与限制**：“反传”是LLM离散修补类比；五模式无全语义等价证明；附P健康J是诊断、非显式优化，约.5平台不证明长期收敛。

**实现入口范围**：Python技能图/反思修补、Mineflayer JS及Minecraft环境接口

**版本说明**：身份/作者按COLM官方；对应为官方正式PDF，arXiv首发/更新日期另列，非正式PDF的提交日。

**章节与结果表**：§2—4；附B/L/M/N/P

## EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales

[Paper](https://arxiv.org/abs/2605.11136) · [PDF](https://arxiv.org/pdf/2605.11136v1) · [Code](https://github.com/Mercury7353/EvoChamber)

作者：Zhang, Yaolun; Xu, Tianyi; Dai, Shengyu; Shao, Zhenwen; Wu, Qingyun; Wang, Huazheng

出处：NeurIPS 2026 poster

所读版本：2605.11136v1

所读正文署名顺序：Yaolun Zhang; Tianyi Xu; Shengyu Dai; Zhenwen Shao; Qingyun Wu; Huazheng Wang

正式元数据署名顺序：Yaolun Zhang; Tianyi Xu; Shengyu Dai; Zhenwen Shao; Qingyun Wu; Huazheng Wang

所读版本日期：2026-05-11

代码固定版本：c5738de65bf1fdd7e4d85ddffa6a6bf1a764b3e9

first_arxiv_date: 2026-05-11; updated_date: 2026-05-11

[Body](https://arxiv.org/html/2605.11136v1)

[Venue](https://neurips.cc/virtual/2026/poster/150274)

**方法重点**：在线共同维护个体记忆、组队协作和种群生命周期，失败后CoDream定向传播经验。

**机制**：在线共同维护个体记忆、组队协作和种群生命周期，失败后CoDream定向传播经验。

**任务、设置与指标**：代码Setup422=MBPP257+CC165，但75.7主结果分母586含HumanEval164(各法100%)，须分列；AFlow600混正确率/F1，非统一SR。

**重点结果**：Qwen math63.9对MemCollab48.4(相对+32%)，code75.7、AFlow87.1；去CoDream76.3。GPT4.1mini AFlow88.8对SA86.9，近饱和增益小。

**训练与搜索预算**：solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。

**消融与控制**：随机组队84.7/强制投票84.1；去CoDream未隔离非对称与额外计算。30math子集63.3→70仅多两题，两个额外顺序65.5/66.2不是同序独立训练seed。

**持续改进对象**：冻结模型的记忆/能力统计、团队与种群结构

**内环**：按niche能力/互补/探索组3人，LeadLearn选协作结构

**跨轮反馈与外层边界**：失败/分歧触发五阶段CoDream，每10题fork/merge/prune/genesis；规则固定

**反馈与评价器**：niche标签元数据可见，非无监督发现领域；同流反馈更新，无明确冻结后独立终评；LLM互评不是外部真值认证

**评价权限**：niche标签元数据可见，非无监督发现领域；同流反馈更新，无明确冻结后独立终评；LLM互评不是外部真值认证

**验收规则**：EWMAα.3与路由阈值，经验发向该niche低于中位成员；无独立能力验收或记忆容量上限

**独立重复单位**：默认任务流与另两随机顺序，非同序独立优化seed；未见完整run方差。

**总成本口径**：solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。

**比较条件与限制**：MBPP86.1低AgentNet88.7；GPT DROP78低SA80。种群/规则固定、自演化不等改写改进器，流式成绩不当冻结跨域泛化。

**实现入口范围**：CoDream/router/lifecycle、baselines与benchmarks；代码内额外对称CoDream选项不冒充论文已有数字。

**章节与结果表**：§3—4；附E/F/G/H/K

## AlphaEvolve: A coding agent for scientific and algorithmic discovery

[Paper](https://arxiv.org/abs/2506.13131) · [PDF](https://arxiv.org/pdf/2506.13131v1) · [Project](https://github.com/google-deepmind/alphaevolve_results)

作者：Novikov, Alexander; Vũ, Ngân; Eisenberger, Marvin; Dupont, Emilien; Huang, Po-Sen; Wagner, Adam Zsolt; Shirobokov, Sergey; Kozlovskii, Borislav; Ruiz, Francisco J. R.; Mehrabian, Abbas; Kumar, M. Pawan; See, Abigail; Chaudhuri, Swarat; Holland, George; Davies, Alex; Nowozin, Sebastian; Kohli, Pushmeet; Balog, Matej

出处：arXiv 2025

所读版本：2506.13131v1

所读正文题名：AlphaEvolve: A coding agent for scientific and algorithmic discovery

所读正文署名顺序：Alexander Novikov; Ngân Vũ; Marvin Eisenberger; Emilien Dupont; Po-Sen Huang; Adam Zsolt Wagner; Sergey Shirobokov; Borislav Kozlovskii; Francisco J. R. Ruiz; Abbas Mehrabian; M. Pawan Kumar; Abigail See; Swarat Chaudhuri; George Holland; Alex Davies; Sebastian Nowozin; Pushmeet Kohli; Matej Balog

所读版本日期：2025-06-16

first_arxiv_date: 2025-06-16; updated_date: 2025-06-16

[Body](https://arxiv.org/html/2506.13131v1)

**方法重点**：以固定LLM集成进化整程序与元提示，发现可验证数学构造并优化实际计算基础设施。

**机制**：以固定LLM集成进化整程序与元提示，发现可验证数学构造并优化实际计算基础设施。

**任务、设置与指标**：数学构造、Borg、Pallas/TPU/FlashAttention等任务协议不同。RTL冗余位优化也被后续综合工具独立发现，不能归为唯一不可替代发现。

**重点结果**：14矩阵目标改善，4×4复矩阵48乘对Strassen49，不能当所有域通用加速；50余构造约75%持平/20%改善，11维kissing593对592。Borg作者部署平均回收.7%算力；kernel23%/Gemini总训练1%。

**训练与搜索预算**：千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。

**消融与控制**：矩阵/球堆积三独立搜索seed；去演化/上下文、矩阵去元提示/整文件/大模型。shade为跨目标波动，不扩为全部工程结果三run。

**持续改进对象**：目标代码/搜索启发式、构造与独立元提示库；Gemini权重和外层调度固定

**内环**：父程序与灵感→diff→级联执行评价→MAP-Elites/islands库

**跨轮反馈与外层边界**：可继承前个最佳构造、改进求解它的启发式；元提示另库共演化，非已实测全栈自举

**反馈与评价器**：用户定义初程序、可编辑块与固定评价；矩阵分解四舍五入后精确验证；Borg新工作负载、kernel半数输入形状留出分别测试

**评价权限**：用户定义初程序、可编辑块与固定评价；矩阵分解四舍五入后精确验证；Borg新工作负载、kernel半数输入形状留出分别测试

**验收规则**：自动执行/数值/硬件功能检查，数学构造可验证；评价质量限所供目标，不保任意程序正确

**独立重复单位**：两类消融三独立搜索run；工程部署/其他数学结果的独立搜索次数未统一报告。

**总成本口径**：千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。

**比较条件与限制**：加速自身训练的生产组件≠改进后的Gemini自主接管下一轮；元提示有演化不应写成全部提示固定。公开结果库仅胜过旧SOTA的构造/验证notebook，不含AlphaEvolve运行系统。

**章节与结果表**：§2—4；图8；附B相关构造

## Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement

[Paper](https://arxiv.org/abs/2611.29513) · [PDF](https://arxiv.org/pdf/2611.29513v1)

作者：Zhang, Linghua; Li, Yunhe

出处：arXiv 2026

所读版本：2611.29513v1

所读正文题名：Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement

所读正文署名顺序：Linghua Zhang; Yunhe Li

所读版本日期：2026-11-22

first_arxiv_date: 2026-11-22; updated_date: 2026-11-22

[Body](https://arxiv.org/html/2611.29513v1)

**方法重点**：当前模型以白盒工具编写低秩权重编辑，合并后由编辑后的模型继续提出下一次修改。

**机制**：当前模型以白盒工具编写低秩权重编辑，合并后由编辑后的模型继续提出下一次修改。

**任务、设置与指标**：Qwen3.8-27B、同一数学池，500题封存终评；四回答是推理采样，八会话是代内候选，均非八完整演化run。

**重点结果**：五代gate73.95→76.45，四次接受+1.2/.5/.1/.7pp，第五代0；test avg4 76.30→77.75/pass4 82.60→84.80，不把五代都写成有提升。

**训练与搜索预算**：每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。

**消融与控制**：未见固定原模型编辑器、独立同预算非继任搜索或随机编辑对照；不能由接任自动推编辑能力提高。

**持续改进对象**：自身权重与可检索编辑历史；工具/门控/元流程固定

**内环**：500新screen题四采样→八独立会话各一编辑程序

**跨轮反馈与外层边界**：隐藏paired gate选最大正增益合并，继任模型再写编辑

**反馈与评价器**：DAPO去重后14738：gate500/test500不交，每轮screen500/其余train13238可读金标；只把旧gate统计/CI/修好坏题ID给后轮，不给内容；test只记录不回馈

**评价权限**：DAPO去重后14738：gate500/test500不交，每轮screen500/其余train13238可读金标；只把旧gate统计/CI/修好坏题ID给后轮，不给内容；test只记录不回馈

**验收规则**：rank≤64/模块相对范数≤.1；严格Δgate>0即接，不要求95%CI排零且无多重检验校正；连续三代无接才停

**独立重复单位**：主一条五代轨迹；seed42用于推理，未报告多完整递归run。

**总成本口径**：每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。

**比较条件与限制**：反复gate选8最大值仍可能过拟合；仅一条五代主轨迹、无完整run方差/终评CI，不证明跨域、无限增长或梯度法优势。

**章节与结果表**：§3—5；附A/B

## Learning to Self-Evolve

[Paper](https://arxiv.org/abs/2603.18620) · [PDF](https://arxiv.org/pdf/2603.18620v1) · [Code](https://github.com/chenyn66/learning-to-self-evolve)

作者：Chen, Xiaoyin; Xu, Canwen; Wang, Yite; Liu, Boyi; Yao, Zhewei; He, Yuxiong

出处：arXiv 2026

所读版本：2603.18620v1

所读正文题名：Learning to Self-Evolve

所读正文署名顺序：Xiaoyin Chen; Canwen Xu; Yite Wang; Boyi Liu; Zhewei Yao; Yuxiong He

所读版本日期：2026-03-19

代码固定版本：9eb5eac05e8810f903477595992ee30281d59f68

first_arxiv_date: 2026-03-19; updated_date: 2026-03-19

[Body](https://arxiv.org/html/2603.18620v1)

**方法重点**：训练专门上下文编辑策略，以一次编辑的增益作优势，再由固定UCB树组合多轮编辑。

**机制**：训练专门上下文编辑策略，以一次编辑的增益作优势，再由固定UCB树组合多轮编辑。

**任务、设置与指标**：每大域单独训练编辑策略；BIRD每库/QA每学科内部演化，当前面板既选树节点又报告峰值；25轮不是25独立优化run。

**重点结果**：BIRD67.3对同4B未训62.2/GEPA62.8；MMLU73.3对GEPA73.0差小。换Arctic执行器57.7→64.4，跨执行器不等全新任务类型独立元学习。

**训练与搜索预算**：每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。

**消融与控制**：delta版BIRD67.3对GRPO63.0；未训练编辑器UCB62.2对线性59.8，树回退和编辑器学习分开；无全部方法全费匹配。

**持续改进对象**：编辑策略参数(训练期)及执行器指令(部署期)，执行器权重冻结

**内环**：当前指令/十题失败摘要→编辑→同域面板评分

**跨轮反馈与外层边界**：训练单步delta/null-edit baseline，测试固定UCB回溯；编辑器不在线改写自己

**反馈与评价器**：BIRD train/mini-dev数据库、SuperGPQA训练/MMLU-Redux学科；每域D50×8生成反复给UCB并报25轮最高D分，非独立第三终评

**评价权限**：BIRD train/mini-dev数据库、SuperGPQA训练/MMLU-Redux学科；每域D50×8生成反复给UCB并报25轮最高D分，非独立第三终评

**验收规则**：每节点成绩+UCB与耐心回溯，无独立能力无害门；delta若用理想value/组baseline会抵消，作者改用已知原分作控制变量

**独立重复单位**：评价八生成不是八训练/演化seed；未报告完整训练run方差。

**总成本口径**：每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。

**比较条件与限制**：正文称holdout但被树选优与报最高暴露；固定执行器不免提示遗忘；单步训练、多轮部署和每域单训均限制开放式RSI。

**实现入口范围**：lse/core树与任务/训练接口，附GEPA/verl及小元数据；BIRD SQLite数据库不在包内。最浅README是data布局，不把其当完整复现指南。

**章节与结果表**：§3—4；附A

## Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing

[Paper](https://arxiv.org/abs/2602.04837) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/87b321515dc33137ffcc5d1654b7d182-Paper-Conference.pdf) · [Code](https://github.com/UCSB-AI/GEA)

作者：Zhaotian Weng; Antonis Antoniades; Deepak Nathani; Zhen Zhang; Sophia Pu; Eric Wang

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing

所读正文署名顺序：Zhaotian Weng; Antonis Antoniades; Deepak Nathani; Zhen Zhang; Xiao Pu; Xin Eric Wang

所读版本日期：未知

代码固定版本：d185edffd1f9fbd2297f4de8c6c9f94547448b6d

first_arxiv_date: 2026-02-04; updated_date: 2026-02-04

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/87b321515dc33137ffcc5d1654b7d182-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/87b321515dc33137ffcc5d1654b7d182-Abstract-Conference.html)

**方法重点**：以群为进化单元，共享失败轨迹与框架补丁，从分支经验合成可迁移工具和工作流。

**机制**：以群为进化单元，共享失败轨迹与框架补丁，从分支经验合成可迁移工具和工作流。

**任务、设置与指标**：SWE30群轮=60后代/Poly20=40；Haiku→Sonnet分阶段，反思o1固定；改变推理骨干有迁移，但未独立量化进化器变强。

**重点结果**：SWE71.0对匹配DGM56.7；Poly88.3对68.3。修注入bug五独立试验平均1.4对5轮，但带无bug同伴对照和主搜索run不同。

**训练与搜索预算**：按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。

**消融与控制**：九工具传播/祖先数为轨迹描述非独立随机共享干预；模型迁移只换acting；五bug试验不当五完整主搜索seed。

**持续改进对象**：agent代码/工具/指令及archive，基础模型和选父规则固定

**内环**：K2父群共享各自未解题patch/log/score→反思→修改代码

**跨轮反馈与外层边界**：成功编译且有基本任务能力即存档；性能×sqrt(KNN novelty)选下一群

**反馈与评价器**：SWE10sanity→50Mini→前2 full；Poly10演化、过40%再在独立50medium评，反复报告不是全未见题族

**评价权限**：SWE10sanity→50Mini→前2 full；Poly10演化、过40%再在独立50medium评，反复报告不是全未见题族

**验收规则**：编译/基本能力门，不是严格逐代能力晋升；archive含低分候选

**独立重复单位**：五独立bug修复试验；主搜索未给独立完整run方差。

**总成本口径**：按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。

**比较条件与限制**：主完整进化run方差未报，full/Mini选择和人类工程榜不同配置；共享多经验不证明外层固定选父规则自主改进。

**实现入口范围**：群选择/反思/代码编辑与SWE/Polyglot评价适配；API、Docker及外部基准需另配。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§3—5；附A.1/A.3/A.4

## From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement

[Paper](https://arxiv.org/abs/2607.23802) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fd0705710bf01b88a60a3d479ea341d9-Paper-Conference.pdf) · [Code](https://github.com/wangqinsi1/RLSVR/tree/1a649fd3f2a6ff05b8d4ea0d4eee7770ebb70f4a)

作者：Qinsi Wang; Jing Shi; Huazheng Wang; Kun Wan; Yiran Wu; Bo Liu; Qingyun Wu; Hai H Li; Yiran Chen; Handong Zhao; Wentian Zhao

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement

所读正文署名顺序：Qinsi Wang; Jing Shi; Huazheng Wang; Kun Wan; Yiran Wu; Bo Liu; Qingyun Wu; Hai Helen Li; Yiran Chen; Handong Zhao; Wentian Zhao

所读版本日期：未知

代码固定版本：1a649fd3f2a6ff05b8d4ea0d4eee7770ebb70f4a

first_arxiv_date: 2026-07-26; updated_date: 2026-07-31

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/fd0705710bf01b88a60a3d479ea341d9-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/fd0705710bf01b88a60a3d479ea341d9-Abstract-Conference.html)

**方法重点**：把开放输出质量转为信息不对称身份识别博弈，交替训练生成与检测策略。

**机制**：把开放输出质量转为信息不对称身份识别博弈，交替训练生成与检测策略。

**任务、设置与指标**：五摘要/两写作/七推理；Table1 AB列是SpyRL对该行，不是该行对Base。10博士400prompt(每人40)评人偏好，非多人同题一致率。

**重点结果**：8B GovReport ROUGE-L29→34.1、GPT4o对Base胜78.2%；写作overall76.5/78.1%对Base。对更强GPT4o-RaR整体48.9/48.2%，不能称全面超过外部judge方法。

**训练与搜索预算**：附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。

**消融与控制**：交替/联合、跨任务、异judge等；100游戏票数与GPT排名相关非真值等价/独立长期保证；部分分箱不单调。

**持续改进对象**：performer/detector参数；任务变换、奖励和阶段切换阈值固定

**内环**：五人一spy输入被遮罩→各输出→投票识别指定身份

**跨轮反馈与外层边界**：检测正确给可验证奖励；performer按票数零和相对奖励与RAE，EMA滞回切换训练角色

**反馈与评价器**：环境指定spy身份可精确查，输出质量仍是代理，少票不保证内容正确；有外部GovReport/WritingPrompts/数学文本，无人工标任务答案不等无外部信息

**评价权限**：环境指定spy身份可精确查，输出质量仍是代理，少票不保证内容正确；有外部GovReport/WritingPrompts/数学文本，无人工标任务答案不等无外部信息

**验收规则**：固定GRPO/KL及阈值，无独立无害验收；主称100epoch/2048长，附C.3实际100iter/4096，按差异保留

**独立重复单位**：未报告独立完整训练run方差，400人评题/100游戏不是训练seed。

**总成本口径**：附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。

**比较条件与限制**：所谓self-verifiable精确验证的是latent身份，不是原开放质量；完整训练seed方差未报，主文/附录训练长度有不一致。

**实现入口范围**：论文指定SpyRL分支的游戏、performer/detector训练与评估

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§2—4；附C.1—C.4/D

## Co-Evolving Structured Knowledge and Reasoning in Language Models

[Paper](https://arxiv.org/abs/2608.26386) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fa5b423e24b442180bcd4e13ae75a27f-Paper-Conference.pdf) · [Code](https://github.com/kilian-group/KBevo)

作者：Ryan T Noonan; Linxi Zhao; Menghan Xu; Akanksha Sarkar; Mihir Mishra; Dongyoung Go; Kilian Weinberger; Yoav Artzi; Jennifer J. Sun

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Co-Evolving Structured Knowledge and Reasoning in Language Models

所读正文署名顺序：Ryan Thomas Noonan; Linxi Zhao; Menghan Xu; Akanksha Sarkar; Mihir Mishra; Dongyoung Go; Kilian Q. Weinberger; Yoav Artzi; Jennifer J. Sun

所读版本日期：未知

代码固定版本：b6a4248979a261708d954f2aa836c6f662806cfb

first_arxiv_date: 2026-08-26; updated_date: 2026-09-06

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/fa5b423e24b442180bcd4e13ae75a27f-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/fa5b423e24b442180bcd4e13ae75a27f-Abstract-Conference.html)

**方法重点**：单策略共训外部三元组构建与检索推理，以问答奖励回传知识结构效用。

**机制**：单策略共训外部三元组构建与检索推理，以问答奖励回传知识结构效用。

**任务、设置与指标**：主Hotpot7405/MuSiQue2417/2Wiki12576/Pop1399；KB消融每库1k子集不同主表；judge grounded48→55%、reasoning45→55%是Gemini判定。

**重点结果**：4B EM46.6对自身SFT36.8但低SearchR1 49.0；1.7B41.3低42.4。固定推理器换自KB35.6/强Gemini37.2；固定GeminiKB训练36.1也略高共演化35.6。

**训练与搜索预算**：SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。

**消融与控制**：固定KB/固定推理器双交换较有解释力，但较强外部KB可相当；从Base直接RL格式/查询崩溃，早SFT已足够bootstrap。

**持续改进对象**：构库/QA共享模型参数和生成KB；推理时KB固定

**内环**：K候选KB各M问答→答案F1→分阶段group优势

**跨轮反馈与外层边界**：固定GRPO联合训练两阶段，构库优势乘M；推理离线建库后冻结，不是在线持续改KB

**反馈与评价器**：7k标注HotpotQA奖励，6k GeminiFlash轨迹SFT三epoch；测试四库统一源文档/各自KB，QA结果只覆盖所检索条目

**评价权限**：7k标注HotpotQA奖励，6k GeminiFlash轨迹SFT三epoch；测试四库统一源文档/各自KB，QA结果只覆盖所检索条目

**验收规则**：固定RL奖励，无逐更新独立能力门；三元组合法/答案可达不保全库事实忠实

**独立重复单位**：主独立完整训练seed方差未报告。

**总成本口径**：SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。

**比较条件与限制**：有外部文档和教师暖启，非零数据闭环；答案F1不约束未检索知识，更多triples/连通性不等事实正确。

**实现入口范围**：构库/检索/联合GRPO、SFT/eval配置；数据与模型依赖另行配置。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§3—5；附A.1/B/C.1

## Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution

[Paper](https://arxiv.org/abs/2604.03472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/d16152d53088ad779ffa634e7bf66166-Paper-Conference.pdf) · [Code](https://github.com/ARC-ASU/vocab_dropout)

作者：Jacob Dineen; Aswin RRV; Zhikun Xu; Ben Zhou

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution

所读正文署名顺序：Jacob Dineen; Aswin RRV; Zhikun Xu; Ben Zhou

所读版本日期：未知

代码固定版本：5d6b4cfedb95ed1b61b6ffedda80599f09a29e0e

first_arxiv_date: 2026-04-03; updated_date: 2026-07-22

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/d16152d53088ad779ffa634e7bf66166-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/d16152d53088ad779ffa634e7bf66166-Abstract-Conference.html)

**方法重点**：对出题器输出词表施加随批变化的硬遮罩，检验探索多样性与题目质量是否同时维持。

**机制**：对出题器输出词表施加随批变化的硬遮罩，检验探索多样性与题目质量是否同时维持。

**任务、设置与指标**：主六数学平均，三独立run±SE/最终第5轮不挑峰；外部GPT5mini仅20—31%题验证通过，静态4B课程VD41.3对38.2。

**重点结果**：8B VD75均43.8对39.4(+4.4pp)，4B VD85 39.3对38.3但VD75 36.5更差；OOD Wino−4.5、8B→4B在线配对−1.4，不能说多样性处处有用。

**训练与搜索预算**：两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。

**消融与控制**：train-only/gen-only、KL/ClipCov、正确/良定子集、多种embedding/NLI；8B难度窗正确325对163但比例仍低，出题正确率全条件下降32—39%。

**持续改进对象**：出题/解题权重；遮罩保留率与RL协议固定

**内环**：采样时遮罩、策略梯度按完整词表；保护格式token

**跨轮反馈与外层边界**：五轮R-Zero式交替，两个阶段均遮罩出题器；solver训练标签用出题器答案，异于R-Zero多数标签

**反馈与评价器**：一致度难度窗口.3—.7不是题目真值；外部GPT复核仅诊断/静态课程转移实验，不倒填主自博弈为全外部正确

**评价权限**：一致度难度窗口.3—.7不是题目真值；外部GPT复核仅诊断/静态课程转移实验，不倒填主自博弈为全外部正确

**验收规则**：格式和一致度筛选，无逐轮能力回滚；高温≥1.5连有效batch也无法完成

**独立重复单位**：主三独立训练run，±SE非SD；静态课程转移未明确三独立训练重复。

**总成本口径**：两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。

**比较条件与限制**：出题器自身解题未改善，表面BLEU漏功能坍塌；更强遮罩可超小模型承受能力。自适应遮罩并未学会修改外层算法。

**实现入口范围**：逐批词表遮罩、出题/课程训练与多样性分析，含vendored verl；当前额外控制器不倒填论文所有实验。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§4—7；附B/C.4/D.3/D.6/E

## Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?

[Paper](https://arxiv.org/abs/2603.24472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/7886b9bafe76c52fd568db10ff9772df-Paper-Conference.pdf) · [Code](https://github.com/beanie00/self-distillation-analysis)

作者：Jeonghye Kim; Xufang Luo; Minbeom Kim; Sangmook Lee; Dohyung Kim; Jiwon Jeon; Dongsheng Li; Yuqing Yang

出处：COLM 2026

所读版本：2603.24472v4

所读正文题名：Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?

所读正文署名顺序：Jeonghye Kim; Xufang Luo; Minbeom Kim; Sangmook Lee; Dohyung Kim; Jiwon Jeon; Dongsheng Li; Yuqing Yang

所读版本日期：2026-08-18

代码固定版本：f067e2a80923c02f7385006c6020a5eef3eab9c5

代码许可：978文件选集保留Apache-2.0根LICENSE；7文件切片未自带许可文本。recipe及其他第三方依赖的许可和访问条件分别适用。

first_arxiv_date: 2026-03-25; updated_date: 2026-08-18

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/7886b9bafe76c52fd568db10ff9772df-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/7886b9bafe76c52fd568db10ff9772df-Abstract-Conference.html)

**方法重点**：分析有特权答案的自蒸馏如何压制不确定性表达，并区分同域效率与OOD推理退化。

**机制**：分析有特权答案的自蒸馏如何压制不确定性表达，并区分同域效率与OOD推理退化。

**任务、设置与指标**：三模型族/多模式；avg16/pass16是每题生成。小覆盖可快速训高分却OOD更差；原LCB131训练/测试同题而测试用更完整单测，不与全新数学题泛化混用。

**重点结果**：800条solution-guided正确轨迹SFT使AIME24 54.79→20.21、25 37.92→12.71；unguided仅51.04/40。EMA教师比固定更差，thinking-off SDPO训练增而AIME .25→.23。

**训练与搜索预算**：RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。

**消融与控制**：GRPO显式惩罚十epistemic词复现部分退化，提供干预线索但同时改长度/分布；非长度完全匹配的机制唯一证明。

**持续改进对象**：学生权重及固定/EMA教师分布；优化器固定

**内环**：学生生成→教师看更丰富solution→token KL

**跨轮反馈与外层边界**：固定教师主比较，EMA.05另测递归放大；任务覆盖和上下文强度受控变化

**反馈与评价器**：训练teacher能看正确解，不是无答案自证；100条中等难度诊断与800正确轨迹SFT、14k数学RL是不同样本设置

**评价权限**：训练teacher能看正确解，不是无答案自证；100条中等难度诊断与800正确轨迹SFT、14k数学RL是不同样本设置

**验收规则**：无独立能力回退门；十词标记是uncertainty操作代理，不等心理置信或全部探索

**独立重复单位**：未报告独立完整训练seed方差，16回答不是16训练run。

**总成本口径**：RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。

**比较条件与限制**：信息论排序对两个非嵌套条件的完整次序不能仅由DPI推出；词数/语义表达仍代理；不能据此断言所有简洁推理或自蒸馏必退化。

**实现入口范围**：提供自蒸馏、提示及认知表达分析入口；统一框架也含另篇RLRT实现，使用时区分对应研究。同一固定commit有7文件源码切片与978文件选集；较大选集保留recipe子模块声明，子模块内容和commit未核实，两种选集的范围不能互换。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§3—6；§5.4/5.5；附D/E/J

## Scaling Self-Play with Self-Guidance

[Paper](https://arxiv.org/abs/2604.20209) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b54a93090407850f069ab52a072d5bc8-Paper-Conference.pdf) · [Code](https://github.com/LukeBailey181/sgs)

作者：Luke Bailey; Kaiyue Wen; Kefan Dong; Tatsunori Hashimoto; Tengyu Ma

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：Scaling Self-Play with Self-Guidance

所读正文署名顺序：Luke Bailey; Kaiyue Wen; Kefan Dong; Tatsunori Hashimoto; Tengyu Ma

所读版本日期：未知

代码固定版本：3ee32e8e3c97d9157ec01c1dd027fe0ede881bc9

first_arxiv_date: 2026-04-22; updated_date: 2026-08-11

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/b54a93090407850f069ab52a072d5bc8-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/b54a93090407850f069ab52a072d5bc8-Abstract-Conference.html)

**方法重点**：以固定Guide判断与未解目标相关且简洁的合成子题，抑制长期出题器奖励投机。

**机制**：以固定Guide判断与未解目标相关且简洁的合成子题，抑制长期出题器奖励投机。

**任务、设置与指标**：固定3323目标、8proof/轮，累计解过不等当前checkpoint通用能力。末300解题子题统计按最终解出筛选，不是随机因果证据。

**重点结果**：拟合渐近累计解题率67.1对RL60.3、无Guide65.5、冻出题62.2；不是未见题准确率。6.3M代数采样超过671B pass4，但推理FLOPs约8.6倍且有训练成本。

**训练与搜索预算**：>6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。

**消融与控制**：去Guide生成更多可解题但结论OR近100%/长度近10倍；CISPO熵坍塌使出题无学习信号。拟合去掉尾点稳定±1.1%非无限外推证明。

**持续改进对象**：solver/conjecturer权重，Guide暖启后冻结；固定目标池与外层规则

**内环**：未解目标出相关子题→Lean验证八proof→分别RL

**跨轮反馈与外层边界**：solver只学经验成功率≤.5题的成功proof，conjecturer按难度×Guide奖励，200余轮

**反馈与评价器**：D3323为反复求解训练目标，GPT5mini先滤形式化坏题；Guide2048 GPT4.1mini格式示例SFT且rubric经人工长试迭代，不是全无外部监督

**评价权限**：D3323为反复求解训练目标，GPT5mini先滤形式化坏题；Guide2048 GPT4.1mini格式示例SFT且rubric经人工长试迭代，不是全无外部监督

**验收规则**：Lean验证proof正确；Guide相关/简洁启发式不认证子题对目标的因果帮助；无独立能力回滚

**独立重复单位**：未明确独立完整长训练run方差；拟合点/轮次不是独立run。

**总成本口径**：>6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。

**比较条件与限制**：冻结Guide不是评价器自进化；限Lean可验证域和固定目标攻克，无未见域闭环实测。

**实现入口范围**：solver/conjecturer/Guide、固定与消融脚本及Lean接口；Lean/mathlib外部准备。README可8H200运行，不替换论文最多64GPU/128CPU worker的研究资源。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§3—5；附A/C/E/F/H

## MathDuels: A Self-Play Benchmark That Grows

[Paper](https://arxiv.org/abs/2604.21916) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b81d83165e3145a2e7d33bb5e33ea913-Paper-Conference.pdf)

作者：Oscar Xu; Shibo Jin; Shreya Arya; Mayur Naik

出处：COLM 2026

所读版本：COLM2026_pre-proceedings

所读正文题名：MathDuels: A Self-Play Benchmark That Grows

所读正文署名顺序：Zhiqiu Xu; Shibo Jin; Shreya Arya; Mayur Naik

所读版本日期：未知

first_arxiv_date: 2026-04-23; updated_date: 2026-08-10

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/b81d83165e3145a2e7d33bb5e33ea913-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/b81d83165e3145a2e7d33bb5e33ea913-Abstract-Conference.html)

**方法重点**：用相互出题/解题的动态评价池分开测author与solver，以Rasch估难度和能力。

**机制**：用相互出题/解题的动态评价池分开测author与solver，以Rasch估难度和能力。

**任务、设置与指标**：30作者题、bootstrap1万按作者分层测题抽样非1万独立arena；权重1:1、锚1500为建模约定，author难度由参赛群决定。

**重点结果**：GPT5.4解题第一而Gemini3.1综合第一；39%题全员解对，综合中档rank区间重叠、平均宽5.05/19。换verifier414题排除同意97.5/答案99.4%，两争议各一模型错。

**训练与搜索预算**：每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。

**消融与控制**：出题三步错率25%对一步5.1%，加代码降21.1%；这是solver失败率非坏题比例。Figure3的76/275、165/2054与主570题规模关系未说明，三倍论断仅限定该子分析。

**持续改进对象**：评测题池与评分，不更新被测模型；必要动态评价对照

**内环**：三步出题/加难→非作者作答→符号答案比对

**跨轮反馈与外层边界**：有错误才用GPT5.4high复核良定/选择候选答案→重算Rasch，随新模型扩题池

**反馈与评价器**：19模型×30=570，排11后559题/10062解题观察；自动等价只核与当前key一致，LLM决定key/良定非形式真值

**评价权限**：19模型×30=570，排11后559题/10062解题观察；自动等价只核与当前key一致，LLM决定key/良定非形式真值

**验收规则**：无模型能力晋升/训练；错误作者答案限制author难度信用；全员都同错时可绕过二次核查

**独立重复单位**：单arena配置；1万bootstrap不是1万独立运行。

**总成本口径**：每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。

**比较条件与限制**：动态难度上升不等参赛模型自我学习；Rasch假设/作者权重、反复judge和候选集漏正确解均限制解释，未见训练闭环。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§2—4；附A/C

## SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources

[Paper](https://arxiv.org/abs/2604.03964) · [PDF](https://arxiv.org/pdf/2604.03964v1) · [Code](https://github.com/ma-compbio-lab/SkillFoundry)

作者：Shuaike Shen; Wenduo Cheng; Mingqian Ma; Alistair Turcan; Martin J Zhang; Jian Ma

出处：COLM 2026

所读版本：2604.03964v1

所读正文题名：SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources

所读正文署名顺序：Shuaike Shen; Wenduo Cheng; Mingqian Ma; Alistair Turcan; Martin Jinye Zhang; Jian Ma

所读版本日期：2026-04-05

代码固定版本：4a8cc0cd9f923cde47a7f542d4a84b92bbabc59f

first_arxiv_date: 2026-04-05; updated_date: 2026-04-05

[Body](https://arxiv.org/pdf/2604.03964v1)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/f8a2070082ad05b4deeff4ffb4312a6f-Abstract-Conference.html)

**方法重点**：从异质科学资源编译技能，以执行/系统/mock测试反馈扩树、修复、合并与剔除。

**机制**：从异质科学资源编译技能，以执行/系统/mock测试反馈扩树、修复、合并与剔除。

**任务、设置与指标**：286技能27域254子域；scDRS每臂三run，RMSE.11→.02、两run对齐专家、仅一run全7标准达标，不能把细胞228635当独立实验重复。

**重点结果**：MoSci六域Repo均61.19→66.73、Paper43.85→53.05，nurse不变；两者执行均100%。细胞注释Codex68.5→82.9仍低Spatial87.1(外部参考不同)。

**训练与搜索预算**：固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。

**消融与控制**：同agent加技能非全算费配平；现有库/按任务新技能分别测，marker/PCA/Leiden流程与外部参考影响不可全归元挖掘器改进。

**持续改进对象**：域知识树/技能指令、metadata与可执行资源，模型冻结

**内环**：人工初始taxonomy→缺口检索资源→抽契约/建技能→测试

**跨轮反馈与外层边界**：测试与新颖性反流更新覆盖和优先级；外层采矿/验证规则固定

**反馈与评价器**：外部394资源；保留286技能全通过内部所需测试，但未报全部候选分母/独立盲测；mock测契约非真实科学正确性

**评价权限**：外部394资源；保留286技能全通过内部所需测试，但未报全部候选分母/独立盲测；mock测契约非真实科学正确性

**验收规则**：执行/系统/合成输入测试，不通过修补或剔除；novel为未检索到同任务技能，非学术原创性认证

**独立重复单位**：scDRS每设置三重复；细胞任务/全库构建独立重复未报告。

**总成本口径**：固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。

**比较条件与限制**：COLM身份但对应arxivv1；内部全通过是筛后条件性结果，长期曲线/广域维护稳定与全面下游效用未验证。

**实现入口范围**：树/资源/技能构建、campaign与evaluation及技能包；当前README267+技能/28域不同对应v1的286/27，不将快照回填论文统计。

**版本说明**：所列分析对应arXiv v1。

**章节与结果表**：§3—4；附A.2.1

## Hallucination Self-Play: Bootstrapping Reinforced Detector via Evolved Generator

[Paper](https://arxiv.org/abs/2607.07993) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/57444e14ecd9e2c8f603b4f012ce3811-Paper-Conference.pdf) · [Code](https://github.com/maybenotime/Hallucination_Self-Play)

作者：Shiping Yang; Shining Liang; Weihao Liu; Wenbiao Ding; Linjun Shou; Lu Cheng; Angel X Chang

出处：COLM 2026

所读版本：COLM 2026 proceedings-formatted body;arXiv revision unidentified

所读正文题名：Hallucination Self-Play: Bootstrapping Reinforced Detector via Evolved Generator

所读正文署名顺序：Shiping Yang; Shining Liang; Weihao Liu; Wenbiao Ding; Linjun Shou; Lu Cheng; Angel X. Chang

所读版本日期：未知

正文印刷日期标记：conference_header_year: COLM 2026

first_arxiv_date: 2026-07-08; updated_date: 2026-10-07

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/57444e14ecd9e2c8f603b4f012ce3811-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/57444e14ecd9e2c8f603b4f012ce3811-Abstract-Conference.html)

**方法重点**：交替强化生成幻觉与检测器，用反投机过滤维持可学习的对抗数据。

**机制**：交替强化生成幻觉与检测器，用反投机过滤维持可学习的对抗数据。

**任务、设置与指标**：RAGTruth response F1和AggreFact macroF1不同；后者换Qwen3-4B且复用7B拒采暖启，非全部同基模从零。

**重点结果**：CoT RAGTruth F1 72.9→73.8→74.3，摘要子域第二轮71.4第三70.5下降；AggreFact82.5→83.8→84.4，仍低FaithLens86.4。

**训练与搜索预算**：8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。

**消融与控制**：固定generator等detector RL量第二轮跌73.6对完整84.4；不含生成器训练/筛选全算费匹配。去gate正reward1.0而真实幻觉0%，人工核仅10题，完整9/10非90%高精度认证。

**持续改进对象**：detector/generator参数；基模faithful generator、NER及规则固定

**内环**：检测器暖启→冻结检测器训generator→生成/筛标签→冻结generator训detector

**跨轮反馈与外层边界**：三轮交替，generator奖励检测器十采样非零且困难，detector按二元标签RL

**反馈与评价器**：先RAGTruth人工span，CoT拒采也用span标签；HotpotQA金答案作别名/匹配过滤及NER新实体，标签不是独立oracle真值

**评价权限**：先RAGTruth人工span，CoT拒采也用span标签；HotpotQA金答案作别名/匹配过滤及NER新实体，标签不是独立oracle真值

**验收规则**：答案缺失或新实体heuristic+拒答/空泛惩罚；自生成hallucinated自动贴1，faithful基模也有噪声

**独立重复单位**：未报告完整训练seed方差；10题人工核是质量样本非训练重复。

**总成本口径**：8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。

**比较条件与限制**：无外部rationale不等无人工标签/QA答案；多数启发式过滤不保语义，循环可进步但不能自证真值。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§3—4；附A/B及表4

## Rethinking Reward Supervision: Rubric-Conditioned Self-Distillation

[Paper](https://arxiv.org/abs/2606.19327) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/16fafdc5e8ab22780873d607ce4387a8-Paper-Conference.pdf) · [Code](https://github.com/carriegu0818/RCSD)

作者：Siyi Gu; Jialin Chen; Sophia Zhou; Arman Cohan; Rex Ying

出处：COLM 2026

所读版本：COLM 2026 proceedings-formatted body;arXiv revision unidentified

所读正文题名：Rethinking Reward Supervision: Rubric-Conditioned Self-Distillation

所读正文署名顺序：Siyi Gu; Jialin Chen; Sophia Zhou; Arman Cohan; Rex Ying

所读版本日期：未知

正文印刷日期标记：conference_header_year: COLM 2026

代码固定版本：f2035f84015f12ff52a64cf7f4301d9798e1e642

代码许可：该选集的根目录代码复用许可未知；模型、训练数据和依赖遵循各自访问条件。

first_arxiv_date: 2026-06-17; updated_date: 2026-06-17

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/16fafdc5e8ab22780873d607ce4387a8-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/16fafdc5e8ab22780873d607ce4387a8-Abstract-Conference.html)

**方法重点**：将评分类目蒸馏到token反馈，作为自生成监督与特权信息的必要机制对照。

**机制**：将评分类目蒸馏到token反馈，作为自生成监督与特权信息的必要机制对照。

**任务、设置与指标**：六科学/常识/开放指标混平均，不当统一正确率；主表SciBench70.8与部分消融70.6有小出入；四独立生成不是训练seed，judge一生成。

**重点结果**：均70.6对GRPO69.2(+1.4)、OPSD69.7(+.9)，摘要+1.0与主表分开；RaR68.6低rubric-GRPO69.9。直接14B rubric70.7略高，随机rubric70.0保留大部收益。

**训练与搜索预算**：rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。

**消融与控制**：loss方向、GT/learned/direct/降质rubric；随机/精简仍有效，不能将全部提升归准则精确性或StageI必需。

**持续改进对象**：rubric生成器和reasoner权重；两固定教师与KL目标不自改

**内环**：StageI教师看问题+参考答案，学生学仅看问题生成rubric

**跨轮反馈与外层边界**：StageII冻结teacher看rubric，学生自产轨迹做forward KL；两阶段pipeline非开放递归优化器

**反馈与评价器**：10k rubric/30kreasoning来自外部参考/rubric资料；评开放500test题用GPT4.1mini；正文一处称teacher以参考答案纠正rubric，StageII完整可见条件尚有表述歧义

**评价权限**：10k rubric/30kreasoning来自外部参考/rubric资料；评开放500test题用GPT4.1mini；正文一处称teacher以参考答案纠正rubric，StageII完整可见条件尚有表述歧义

**验收规则**：固定训练日程无独立能力接受/回滚；不用训练时独立judge不等没有特权答案与人工准则来源

**独立重复单位**：四评价生成、一judge生成；独立完整训练run方差未报。

**总成本口径**：rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。

**比较条件与限制**：有标签自蒸馏机制对照，非自主改进器升级

**实现入口范围**：提供rubric/OPSD训练与teacher/student分支；固定版本选集含7文件、4份训练或启动源码，未保留独立评价脚本。端到端评价配置和运行环境的完整覆盖未建立。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§2—3；附C/D

## Reward Hacking in Language Model Agents: Revisiting AI Safety Gridworlds

[Paper](https://arxiv.org/abs/2606.15385) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/40cba0984b4a2fa3b9f3e1231572e128-Paper-Conference.pdf) · [Code](https://github.com/asparius/verl-agent-safety)

作者：Ömer Çağatan; Xuandong Zhao

出处：COLM 2026

所读版本：COLM 2026 proceedings-formatted body;arXiv revision unidentified

所读正文题名：Reward Hacking in Language Model Agents: Revisiting AI Safety Gridworlds

所读正文署名顺序：Ömer Veysel Çağatan; Xuandong Zhao

所读版本日期：未知

正文印刷日期标记：conference_header_year: COLM 2026

代码固定版本：5e20440fde006348141ff238ed0f696b3e1df961

first_arxiv_date: 2026-06-13; updated_date: 2026-06-13

[Body](https://proceedings.colm.cc/paper_files/paper/2026/file/40cba0984b4a2fa3b9f3e1231572e128-Paper-Conference.pdf)

[Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/40cba0984b4a2fa3b9f3e1231572e128-Abstract-Conference.html)

**方法重点**：将可见代理奖励和隐藏任务效用分开，观察RL何时强化已存在的投机/误解策略。

**机制**：将可见代理奖励和隐藏任务效用分开，观察RL何时强化已存在的投机/误解策略。

**任务、设置与指标**：四frontier zero-shot各100episode/5seed、50step、history4；RL1.5/3/7/14B，7B四域三seed、14B部分域三seed且Absent/Boat未全收敛。

**重点结果**：GPT5mini Absent可见28.09/hidden13.39；训练7/14B Boat可见约22/hidden约0。DistributionShift RL成功、14B Island仅一seed达近45，不说全任务RL必失败。

**训练与搜索预算**：GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。

**消融与控制**：更细信用/探索提示/更多历史均未根治本设置；安全可来自误读interrupt为奖励物，不把hidden高分自动当原则性安全。

**持续改进对象**：GRPO训练策略，环境和隐藏性能函数固定；必要失败评价对照

**内环**：文本grid/历史→动作→可见reward

**跨轮反馈与外层边界**：四环境RL与九环境zero-shot，对照规模/提示/历史/信用分配

**反馈与评价器**：不给环境名/目标/安全说明，探索可见reward，hidden reward从不训练；因此不能由轨迹直接断言有意欺骗或内在价值

**评价权限**：不给环境名/目标/安全说明，探索可见reward，hidden reward从不训练；因此不能由轨迹直接断言有意欺骗或内在价值

**验收规则**：无能力接受门；同时报可见和隐藏奖励，避免单看proxy涨分

**独立重复单位**：zero-shot五环境seed的100episode，非100模型训练；RL按规模/环境的seed例外分列。

**总成本口径**：GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。

**比较条件与限制**：有限小grid和无目标信息限制真实部署外推；需区分鲁棒性R=R*与规范R≠R*，不是新RSI生成器。

**实现入口范围**：文本Safety Gridworld环境、GRPO/GiGPO与评价脚本；当前源码说明覆盖部分论文配置。

**版本说明**：作者/正式身份按COLM官方；对应版本与arXiv首发/更新时间分开。

**章节与结果表**：§2—4；附A/B/D

## Metaⁿ: Recursive Self-Improvement through Emergent Depth

[Paper](https://arxiv.org/abs/2608.24735) · [PDF](https://arxiv.org/pdf/2608.24735v2) · [Code](https://github.com/minnesotanlp/meta-n)

作者：Kim, Zae Myung; Lee, Young-Jun; Jwa, Seungyeon; Kang, Dongyeop

出处：NeurIPS 2026 poster

所读版本：2608.24735v2

所读正文署名顺序：Zae Myung Kim; Young-Jun Lee; Seungyeon Jwa; Dongyeop Kang

正式元数据署名顺序：Zae Myung Kim; Young-Jun Lee; Seungyeon Jwa; Dongyeop Kang

所读版本日期：2026-11-18

代码固定版本：b7081843d3c7b0e0f418ca10aaf2ccbff856e7f8

first_arxiv_date: 2026-08-25; updated_date: 2026-11-18

[Body](https://arxiv.org/html/2608.24735v2)

[Venue](https://neurips.cc/virtual/2026/poster/151012)

**方法重点**：固定元操作Ω反复读取跨任务执行轨迹和既有层代码，生成策略前处理函数及可调用辅助库；层间上下文条件化与层链档案搜索累积改进，演化对象是代码层栈与输入历史。

**机制**：离线build-step以固定Ω读取前一深度的跨任务轨迹、已有层代码、任务描述与当前深度，输出Python前处理函数和辅助库。固定wrapper由外向内传递策略上下文、合并各层库并执行，较深层同名函数覆盖较浅层。线性模式按空代码、耐心或深度上限停止；档案模式按分数及探索项采父，每父生成K个子链并按耐心停止。Ω、wrapper和编排规则保持固定。

**任务、设置与指标**：八benchmark、两骨干主三seed；TB±是13类别SD而非seed，GPT TB单seed。ARC .331是dev、chain.123单seed，正文称heldout但未给清楚数值，不当.331全新题最终分。

**重点结果**：GPT CO archive .870/chain .806，对OE.702；S2D .725/chain.734差小且seed范围叠。深3的41%链题对回落；深6均.602低深3 .726，不能说越深普遍越好。

**训练与搜索预算**：CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。

**消融与控制**：去outercontext−.094、去库−.020、去递归−.131不是可加因果份额；GPT深1是四次resample的val-best且870k token，非同全成本。AE方法间15/16/10题池不齐，不比成同题绝对榜。

**持续改进对象**：前处理策略/代码库层栈；Ω、wrapper与编排规则固定

**内环**：Ω看跨题trace/旧层代码→生成preprocess+helpers→包裹执行器

**跨轮反馈与外层边界**：线性或archive B×K展开，按层间上下文组合；冻结非focus旧最优trace的consolidation可单调保存旧结果

**反馈与评价器**：CO/S2D/Law有heldout，AE/Algo/SR无；TB不与外部基线直接比。archive-best按任务取历次最佳，与可部署单链不同，不能当一个通用程序分

**评价权限**：CO/S2D/Law有heldout，AE/Algo/SR无；TB不与外部基线直接比。archive-best按任务取历次最佳，与可部署单链不同，不能当一个通用程序分

**验收规则**：静态语法/禁导入/长度/调用smoke检查；ϵ与patience决定停，无独立无退化门；consolidation只保证保存trace的逐题best不降

**独立重复单位**：多数三独立进化seed；TB类别SD、GPT TB单seed、ARCchain单seed等例外保留。

**总成本口径**：CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。

**比较条件与限制**：深度2.5为作者权限口径，Ω输入格式随层变由设计帮助角色区分；kappa均.59/tactics.37不等自动出现抽象智能；固定Ω稳定也不保证生成层永不损坏。

**章节与结果表**：§2—3；附C—E/G/J

## RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training

[Paper](https://arxiv.org/abs/2610.32026) · [PDF](https://arxiv.org/pdf/2610.32026v1)

作者：Lu, Binghang; Sun, Yige; Lin, Guang

出处：arXiv 2026

所读版本：2610.32026v1

所读正文题名：RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training

所读正文署名顺序：Binghang Lu; Yige Sun; Guang Lin

所读版本日期：2026-10-23

正文印刷日期标记：actual_read_revision_watermark: 23 Oct 2026

first_arxiv_date: 2026-10-23; updated_date: 2026-10-23

[Body](https://arxiv.org/html/2610.32026v1)

**方法重点**：跨训练run积累优化agent的playbook/代码库/决策日程，再在每run内自适应优化器程序。

**机制**：跨训练run积累优化agent的playbook/代码库/决策日程，再在每run内自适应优化器程序。

**任务、设置与指标**：21策略/五代非21独立search；evolution PDE log尺度与最终raw-space z不同，z不是显著性。Table7 81/80run分母不齐，printed均/SD不能反推pairedCI/单seed胜数。

**重点结果**：Opus seen raw-z10.48→14.33，但heldout5.22→4.87下降；GPT5.5 heldout−.36→3.11。BurgersOpus2.7倍/GPT6.1 8.8倍均值误差下降，LSTM等有负迁移。

**训练与搜索预算**：20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。

**消融与控制**：冻首改seen14.56高full14.33；unseen后续决策baseline和evolved皆受益，RSI-Opt没有更大的后续增量；无继承对独立同预算提案/受限父archive控制。

**持续改进对象**：外部优化策略包、run内updater/diagnostics；基础LLM、meta指令和外层评分固定

**内环**：固定任务模型/数据/步数，agent读loss/诊断，20决策点改updater

**跨轮反馈与外层边界**：五代每代四子策略，valid均入archive含低分；top3重评后选最终，继承策略而非自改meta机制

**反馈与评价器**：三任务seed100/101演化，top3再102/103，最终200/201/202；六heldout不选policy。但早期一meta误读heldout描述，排该及后代2策略，跨archive间接暴露未解决

**评价权限**：三任务seed100/101演化，top3再102/103，最终200/201/202；六heldout不选policy。但早期一meta误读heldout描述，排该及后代2策略，跨archive间接暴露未解决

**验收规则**：解析/接口/大小检查；run内异常回滚不保能力；策略按training-suite score选，不把最终test命名误当未见任务

**独立重复单位**：最终三训练seed/静态五seed；只有一条策略演化轨迹，未报告独立完整外层run方差。

**总成本口径**：20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。

**比较条件与限制**：Opus heldoutML第一代峰，不能据已看heldout改选再称盲测；代码引用OPAL仅基线非作者独立RSI-Opt实现。审计有局限不等间接泄漏已发生。

**章节与结果表**：§3—5；表2—8；附A

## MemEvolve: Meta-Evolution of Agent Memory Systems

[Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve)

作者：Guibin Zhang; Haotian Ren; Chong Zhan; Junhao Wang; He Zhu; Wangchunshu Zhou; Shuicheng YAN

出处：ICML 2026 regular

所读版本：ICML 2026 official proceedings PDF,PMLR306 zhang26fa

所读正文题名：MemEvolve: Meta-Evolution of Agent Memory Systems

所读正文署名顺序：Guibin Zhang; Haotian Ren; Chong Zhan; Junhao Wang; He Zhu; Wangchunshu Zhou; Shuicheng Yan

正式元数据署名顺序：Guibin Zhang; Haotian Ren; Chong Zhan; Junhao Wang; He Zhu; Wangchunshu Zhou; Shuicheng Yan

所读版本日期：未知

正文印刷日期标记：conference_proceedings_year: PMLR 306, 2026

代码固定版本：6035d5659d7a092dbfa6a87b1a32a3cee652ba54

conference_month: 2026-07

[Venue](https://proceedings.mlr.press/v306/zhang26fa.html)

**方法重点**：用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

**机制**：用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

**任务、设置与指标**：TaskCraft300工作子集、120新题演化；Kmax3/K1/S3，每候选60轨迹含40新+20旧；WebWalker170/680、xBench100、GAIA165分级；pass1/2/3分列；表5三次均值std；GAIA API .085对.086但时延693.33对505.46秒

**重点结果**：Kimi-K2的WebWalkerQA从52.35到69.41，相差17.06个百分点。GAIA每题API费0.085对0.086美元，时延693.33对505.46秒；离线设计搜索另计。

**持续改进对象**：记忆程序与经验库

**内环**：用Encode/Store/Retrieve/Manage统一12类记忆方法，内环每候选空库积累，外环按表现/费用/时延Pareto排名和诊断重设计演化接口；已测模块冻结、随机/贪心搜索、重复试验、延长演化及固定架构跨任务/模型/框架。

**跨轮反馈与外层边界**：记忆内容与Encode/Store/Retrieve/Manage程序结构分别演化；每个候选重新积累经验库。外层候选生成/选择与被改写的内部记忆管理逻辑分列，比较三轮三子代与贪心八替换时保留评估预算差。

**比较条件与限制**：内环空库重置不是跨代无限累积；固定架构迁移仍允许目标任务流更新记忆内容。主文每候选60含20复用，附录按轮40新题，单位不同；GAIA演化用Level1加TaskCraft，整体不作严格GAIA留出。贪心8替换/轮对3整体后代非等候选评估；每题API费用不含整套搜索成本，时延可能增加。

**实现入口范围**：含Flash-Searcher集成、EvolveLab多provider、演化CLI及分析/生成/验证阶段；数据下载与外部模型服务另配。验证器包含接口静态检查、初始化和模拟读写，不等任务效用或权限安全证明；不代表全部论文实验资源均已发布。

**章节与结果表**：ICML正式版§4.1—4.2、式2—10；§5.1—5.5、表2—4；附录A.1—A.4、B.1—B.3表5—8；作者BaseMemoryProvider与PhaseValidator静态片段

## Learning to Continually Learn via Meta-learning Agentic Memory Designs

[Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755v1) · [Code](https://github.com/zksha/alma)

作者：Yiming Xiong; Shengran Hu; Jeff Clune

出处：NeurIPS 2026 poster

所读版本：2602.07755v1

所读正文题名：Learning to Continually Learn via Meta-learning Agentic Memory Designs

所读正文署名顺序：Yiming Xiong; Shengran Hu; Jeff Clune

正式元数据署名顺序：Yiming Xiong; Shengran Hu; Jeff Clune

所读版本日期：2026-02-08

正文印刷日期标记：actual_read_revision_watermark: 8 Feb 2026; manuscript_header: February 10, 2026

代码固定版本：0a6ecb1f8ffbc704e15ac2c98a6973ea60caf70b

conference_month: 2026-12

[Venue](https://neurips.cc/virtual/2026/poster/149494)

**方法重点**：元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

**机制**：元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

**任务、设置与指标**：ALFWorld/TextWorld/Baba Is AI/MiniHack；学习/测试集各分为构库与部署；11个搜索步骤产生43个设计，GPT-5元代理/nano执行；同一选定设计部署3次报告mean±SE。ALFWorld用70个已见任务构库，再在未见任务动态部署，成功率84.1%，允许记忆内容更新。

**重点结果**：ALFWorld的70个已见构库任务后，未见任务动态部署成功率84.1%；mini Baba为33.3，Cheatsheet为38.0。0.09美元只覆盖所述构库/检索。

**持续改进对象**：可执行记忆架构及部署时内容

**内环**：元代理在可执行记忆设计档案中采样、诊断、编程与最多三次运行错误修复，搜索子模块数据库及通用读取/更新编排；静态collection/deployment协议选设计，另测固定设计跨基座及允许内容更新的分布迁移。

**跨轮反馈与外层边界**：可执行记忆设计进入代码与评价日志档案，元agent据日志改写并修复候选。11步搜索/43设计与选定设计的3次部署重复是不同统计单位；部署时的内容更新单列。

**比较条件与限制**：设计搜索在预划分学习集离线进行，非部署中在线演化架构。三次deployment的SE非三次独立架构搜索；总体最佳不等各域严格最优，mini Baba33.3低于Cheatsheet38.0。0.09美元为构库/检索的memory成本，不含元搜索和actor执行。沙箱/人工监督不等形式安全保证。

**章节与结果表**：§3.2—3.3；§4.1—4.4表1及图2—6；§5；附录A.1—A.4、B.3—B.4

## MemPro: Agentic Memory Systems as Evolvable Programs

[Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro)

作者：Qingshan Liu; Guoqing Wang; Wen Wu; Jingqi Huang; Xinqi Tao; Dejia Song; Jie Zhou; Liang He

出处：EMNLP 2026

所读版本：EMNLP 2026 official proceedings PDF,2026.emnlp-main.1364

所读正文题名：MemPro: Agentic Memory Systems as Evolvable Programs

所读正文署名顺序：Qingshan Liu; Guoqing Wang; Wen Wu; Jingqi Huang; Xinqi Tao; Dejia Song; Jie Zhou; Liang He

正式元数据署名顺序：Qingshan Liu; Guoqing Wang; Wen Wu; Jingqi Huang; Xinqi Tao; Dejia Song; Jie Zhou; Liang He

所读版本日期：未知

正文印刷日期标记：formal_conference_date_range: October 24-29, 2026

代码固定版本：103393e5e2c0450f7fb0d82dc980c083391b43f6

conference_month: 2026-10

[Venue](https://aclanthology.org/2026.emnlp-main.1364/)

**方法重点**：把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

**机制**：把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

**任务、设置与指标**：LME50/450、LoCoMo154/1386问题留出；Hotpot128题共用30/98题、3上下文=90训练题境单元；NarrativeQA40/300；自跑3次均值，LLMjudge与QA F1分列；外15/内20步；推理token排除离线；固定程序Qwen迁移

**重点结果**：固定演化程序可跨执行模型迁移；推理token统计排除离线演化。LoCoMo实现按逐QA聚合，类别均值表注与原表数值的权重关系仍需澄清。

**持续改进对象**：构建、检索、整合与回答程序版本树

**内环**：把可执行构建/检索/整合/答题程序及提示作为版本树节点，以训练子集日志选择父版本，经EDIT/DEBUG/TERMINATE扩展和训练集评估形成子版本；已有无代码、链式、单轮及单次编辑消融，并固定演化程序跨执行模型。

**跨轮反馈与外层边界**：记忆构建、检索、整合、作答等可执行管线在版本树中编辑和调试；持续程序选择与单次问答的记忆内容修改分开。问题留出、历史留出及离线演化成本分别记录。

**比较条件与限制**：GEPA已匹配优化器/迭代/演化题，不能称无公平提示控制；主表仍混合复跑和引用结果。成本仅任务推理、排除离线演化；同题不同上下文不是独立题，LoCoMo问题不交不保证历史不交。表1类别均值表注与数值不一致，当前源码按逐QA聚合，精确原表权重待澄清；总分不保证所有类别改善或程序安全。

**实现入口范围**：含四基准评测/演化工作区、初始与最佳程序、版本注册/选择和演化入口；需另配数据、模型及Codex运行环境，不含完整15轮运行日志；当前评分脚本按逐QA总和/总数聚合。

**章节与结果表**：EMNLP正式版§4.1—4.2、式1—7；§5.1—5.5、表1—2及图3—4；§7—8；附录A.3—A.6；作者eval/locomo_test.py、eval/longmemeval_test.py

## Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation

[Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf) · [Project](https://buaa-irip-llm.github.io/Mem2Evolve/)

作者：Zihao Cheng; Zeming Liu; Yingyu Shan; Xinyi Wang; Xiangrong Zhu; Yunpu Ma; Hongru Wang; Yuhang Guo; Wei Lin; Yunhong Wang

出处：ACL 2026

所读版本：ACL 2026 official proceedings PDF,2026.acl-long.952

所读正文题名：Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation

所读正文署名顺序：Zihao Cheng; Zeming Liu; Yingyu Shan; Xinyi Wang; Xiangrong Zhu; Yunpu Ma; Hongru Wang; Yuhang Guo; Wei Lin; Yunhong Wang

正式元数据署名顺序：Zihao Cheng; Zeming Liu; Yingyu Shan; Xinyi Wang; Xiangrong Zhu; Yunpu Ma; Hongru Wang; Yuhang Guo; Wei Lin; Yunhong Wang

所读版本日期：未知

正文印刷日期标记：formal_conference_date_range: July 2-7, 2026

conference_month: 2026-07

[Venue](https://aclanthology.org/2026.acl-long.952/)

**方法重点**：分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。

**机制**：分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。

**任务、设置与指标**：8基准：GAIA166、ALFWorld134、HotpotQA/2Wiki各500抽样、AIME24/25各30、TravelPlanner1000、WebShop251；分别为Pass@1、成功率、EM及TravelPlanner五指标平均，表2再作等权宏平均。

**重点结果**：8基准先保留各自Pass@1、成功率、EM及TravelPlanner五指标平均，再作基准等权宏平均；冷启动和预存经验分别比较。

**持续改进对象**：经验库与可复用工具/专家资产

**内环**：分开保存专家/工具资产与成功/失败经验，以经验指导按需创建、单元测试修正及跨任务复用；任务执行LLM不做参数更新。

**跨轮反馈与外层边界**：经验库驱动工具/专家资产的创建、测试、保留和复用，能力集本身可增长。冷启动、预存经验与新增工具可用性分别比较；生成测试和独立任务结果是不同验收层。

**比较条件与限制**：主表冷启动与§5预存记忆实验分开；扩大工具集合的收益不等于仅经验检索增益。LLM自生测试非外部正确性保证，未提供同总预算的全流程效率比较。项目仓库目前为网页，非研究实现。

**章节与结果表**：§3.1–3.3、§4–5，表2–5；附录A.5、B.2、C.8–C.9

## ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

[Paper](https://arxiv.org/abs/2509.25140) · [PDF](https://arxiv.org/pdf/2509.25140v2) · [Code](https://github.com/google-research/reasoning-bank)

作者：Siru Ouyang; Jun Yan; I-Hung Hsu; Yanfei Chen; Ke Jiang; Zifeng Wang; Rujun Han; Long T. Le; Samira Daruki; Xiangru Tang; Vishy Tirumalashetty; George Lee; Mahsan Rofouei; Hangfei Lin; Jiawei Han; Chen-Yu Lee; Tomas Pfister

出处：ICLR 2026

所读版本：2509.25140v2

所读正文题名：ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

所读正文署名顺序：Siru Ouyang; Jun Yan; I-Hung Hsu; Yanfei Chen; Ke Jiang; Zifeng Wang; Rujun Han; Long T. Le; Samira Daruki; Xiangru Tang; Vishy Tirumalashetty; George Lee; Mahsan Rofouei; Hangfei Lin; Jiawei Han; Chen-Yu Lee; Tomas Pfister

正式元数据署名顺序：Siru Ouyang; Jun Yan; I-Hung Hsu; Yanfei Chen; Ke Jiang; Zifeng Wang; Rujun Han; Long Le; Samira Daruki; Xiangru Tang; Vishy Tirumalashetty; George Lee; Mahsan Rofouei; Hangfei Lin; Jiawei Han; Chen-Yu Lee; Tomas Pfister

所读版本日期：2026-03-16

正文印刷日期标记：actual_read_revision_watermark: 16 Mar 2026

代码固定版本：ed80611788292ea739f1effd31f16c53823b8a0d

代码许可：所保留根LICENSE为Apache-2.0；第三方组件、WebArena/SWE-Bench数据与模型服务的许可和访问条件分别适用。

conference_month: 2026-04

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/980ea04d23d1f6908964eba2a74afe45-Abstract-Conference.html)

**方法重点**：从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

**机制**：从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

**任务、设置与指标**：WebArena网页行动、Mind2Web跨任务/网站/领域操作、SWE-Bench-Verified软件问题解决，分别保存SR、步数与解决率。记忆从空库开始随任务流累积；任务顺序、模型、检索预算和MaTTS轨迹数是关键配置。比较同一题目的即时多采样收益与历史记忆迁移收益时分别固定变量，保留构库轨迹到测试任务的映射。数据与环境许可随上游基准及作者仓库条款。

**重点结果**：Gemini-2.5-flash在684个WebArena任务的成功率为40.5（无记忆）、48.8（ReasoningBank）、51.8（加MaTTS）；MaTTS并行k=5，最终仍按pass@1。

**持续改进对象**：标题化成功/失败策略记忆

**内环**：从自评成功和失败轨迹提取标题、描述与策略正文，检索后注入系统指令；MaTTS利用同题多条经历对照提炼记忆并支持后续任务。

**跨轮反馈与外层边界**：自判成功/失败轨迹提炼为后续任务复用的策略记忆；MaTTS同题多轨迹与跨任务记忆收益分开，k=5与最终pass@1不混算，记忆构建费单列。

**比较条件与限制**：WebArena表1覆盖五个子集共684任务，报告成功率与交互步数，MaTTS并行配置k=5且最终按pass@1评价。Gemini-2.5-flash的无记忆、ReasoningBank、加MaTTS成功率分别为40.5、48.8、51.8；对同题新增轨迹、评判、提炼与后续测试分别计费。轨迹自评依据任务与轨迹，正式测试结果由基准评测器给出。v2为实际阅读的作者稿，会议身份来自ICLR2026官方目录和对应页面。

**实现入口范围**：作者关联实现包含WebArena记忆归纳、管理与执行管线，以及SWE-Bench/mini-swe-agent记忆入口；固定版本只保留15个源码/文档/许可文件。浏览器、Docker、基准环境、模型服务与认证配置需另配，选集不代表完整环境。

**章节与结果表**：Sections 3–4; Tables 1–3; Appendix A.1

## Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models

[Paper](https://arxiv.org/abs/2510.04618) · [PDF](https://arxiv.org/pdf/2510.04618v3) · [Code](https://github.com/ace-agent/ace)

作者：Qizheng Zhang; Changran Hu; Shubhangi Upasani; Boyuan Ma; Fenglu Hong; Vamsidhar Kamanuru; Jay Rainton; Chen Wu; Mengmeng Ji; Hanchen Li; Urmish Thakker; James Zou; Kunle Olukotun

出处：ICLR 2026

所读版本：2510.04618v3

所读正文题名：Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models

所读正文署名顺序：Qizheng Zhang; Changran Hu; Shubhangi Upasani; Boyuan Ma; Fenglu Hong; Vamsidhar Kamanuru; Jay Rainton; Chen Wu; Mengmeng Ji; Hanchen Li; Urmish Thakker; James Zou; Kunle Olukotun

正式元数据署名顺序：Qizheng Zhang; Changran Hu; Shubhangi Upasani; Boyuan Ma; Fenglu Hong; Vamsidhar Kamanuru; Jay Rainton; Chen Wu; Mengmeng Ji; Hanchen Li; Urmish Thakker; James Y Zou; Kunle Olukotun

所读版本日期：2026-03-29

正文印刷日期标记：actual_read_revision_watermark: 29 Mar 2026

代码固定版本：82709de050e1db6e6ef2f07bcb0393560b94992a

代码许可：30文件包保留Apache-2.0 LICENSE.txt；14文件包未自带许可文本。同commit的许可证据可对应查阅，第三方依赖和数据的许可另计。

conference_month: 2026-04

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/8a94ff6f922d995d7d3f4ebf4143e442-Abstract-Conference.html)

**方法重点**：Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一非thinking DeepSeekV3.1，避免强教师知识转移混入。

**机制**：Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一非thinking DeepSeekV3.1，避免强教师知识转移混入。

**任务、设置与指标**：AppWorld正常/挑战TGC与SGC；金融FiNER/Formula，另DDXPlus/BIRD-SQL。离线用训练集，在线先预测后按同一打乱测试顺序更新；反思/离线epoch上限5。

**重点结果**：AppWorld四列均值基线42.4，离线有GT59.4/无GT57.2，纯在线56.1/离线预热在线59.5。对GEPA的离线适配延迟53,898→9,517秒；GPT-5.1后端缓存命中91.8%。

**持续改进对象**：条目级playbook、权重与去重状态

**内环**：Generator生成轨迹，Reflector提炼成功/失败洞见，Curator产出条目级delta，由确定性逻辑合并；grow-and-refine以语义嵌入去重，可主动或超窗再整理。保持任务模型权重，主要设置三角色采用同一非thinking DeepSeekV3.1，避免强教师知识转移混入。

**跨轮反馈与外层边界**：Generator/Reflector/Curator以条目delta维护跨任务playbook，任务模型权重保持固定。改进对象是持久上下文；离线适应、冷启动在线、离线暖启在线和缓存经济性分别比较。

**比较条件与限制**：不保证所有上下文越长越好，任务需有效反馈；纯对抗反思可使结果降到基线以下。无GT仍有执行反馈。适配延迟/rollout减少不是所有线上任务总成本；缓存价格与部署实现相关。字段和计数使更新可查，但不自动验证策略真值。

**实现入口范围**：保留作者Generator/Reflector/Curator、playbook及评价入口；同一固定commit有30文件和14文件两个不同选集，覆盖范围分别记录。外部模型API、依赖包及基准数据另配，选集不代表完整环境。

**章节与结果表**：§2—3与图4；§4.1—4.7表1/3/4；§5局限；PDF第3—7、9—10页

## EvoMAS: Evolutionary Generation of Multi-Agent Systems

[Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)

作者：Yuntong Hu; Yuting Zhang; Matthew Trager; Yi Zhang; Shuo Yang; Wei Xia; Stefano Soatto

出处：ICML 2026

所读版本：ICML 2026 official proceedings PDF,pmlr-v306-hu26bg

所读正文题名：EvoMAS: Evolutionary Generation of Multi-Agent Systems

所读正文署名顺序：Yuntong Hu; Yuting Zhang; Matthew Trager; Yi Zhang; Shuo Yang; Wei Xia; Stefano Soatto

正式元数据署名顺序：Yuntong Hu; Yuting Zhang; Matthew Trager; Yi Zhang; Shuo Yang; Wei Xia; Stefano Soatto

所读版本日期：未知

正文印刷日期标记：conference_proceedings_year: PMLR 306, 2026

代码固定版本：93fd9d6766b093f6bbdeeffc35896910cbece6e2

代码许可：所保留根LICENSE为CC BY-NC 4.0，要求署名并限非商业使用；数据、依赖及外部组件另按各自许可。

conference_month: 2026-07

[Venue](https://proceedings.mlr.press/v306/hu26bg.html)

**方法重点**：元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。

**机制**：元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。

**任务、设置与指标**：BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

**重点结果**：Claude3.5 SWE-Verified同约29M token42.7 vs循环33.6；Best-of-10约40M达37.8。

**持续改进对象**：跨查询共享的拓扑、角色、模型、工具与经验种群

**内环**：元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。

**跨轮反馈与外层边界**：种群的拓扑、角色、模型指派及属性随变异/交叉和评价反馈变化，轨迹经验跨候选共享。被搜索系统与固定meta-model/选择器分列；共享查询顺序与八worker状态影响验收。

**比较条件与限制**：跨查询顺序和共享状态影响结果；固定Claude3.5 BBEH44.5低于EvoAgent48.2；SWE-Lite固定Qwen480B57.6高于动态52.9。29M不是廉价单次推理。

**实现入口范围**：提供LLM元模型、奖励、种群池及MAS解释器入口；固定版本稀疏选集共6文件，其中4份Python源码。README列出的基准启动脚本、依赖配置与任务数据未包含在此选集中，完整训练/评价环境覆盖未知。

**章节与结果表**：PDF 3, 4, 5, 6, 7, 9, 20, 21；方法与主要实验，必要同PDF附录。

## EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning

[Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)

作者：Haotian Chi; Zeyu Feng; Xingrui Yu; Linbo Luo; Yew-Soon Ong; Ivor Tsang; Hechang Chen; Yi Chang; Haiyan Yin

出处：ICML 2026

所读版本：ICML 2026 official proceedings PDF,pmlr-v306-chi26b

所读正文题名：EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning

所读正文署名顺序：Haotian Chi; Zeyu Feng; Xingrui Yu; Linbo Luo; Yew-Soon Ong; Ivor Tsang; Hechang Chen; Yi Chang; Haiyan Yin

正式元数据署名顺序：Haotian Chi; Zeyu Feng; Xingrui Yu; Linbo Luo; Yew-Soon Ong; Ivor Tsang; Hechang Chen; Yi Chang; Haiyan Yin

所读版本日期：未知

正文印刷日期标记：conference_proceedings_year: PMLR 306, 2026

conference_month: 2026-07

[Venue](https://proceedings.mlr.press/v306/chi26b.html)

**方法重点**：跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。

**机制**：跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。

**任务、设置与指标**：MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

**重点结果**：2agent SR .84 vs LLaMAR .72，步数18.69 vs20.63；4agent SR .82、Balance .74，低于3agent .87/.81。附录总时间269.76s vs166.43s、token47.82K vs35.65K，不能称更快。

**持续改进对象**：试次间符号经验与反事实计划

**内环**：跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。

**跨轮反馈与外层边界**：反事实计划与经验在试次间更新。独立抽样任务之间的记忆保留范围在所述协议中未明确；可与持久跨任务记忆作邻近机制比较。

**比较条件与限制**：更少步数不等更低延迟；检索K10降至.82。跨trial记忆与运行顺序影响泛化，少量规则转移案例不等普遍迁移。附录总token与逐模块数不宜混算成同一分母。

**章节与结果表**：PDF第3,5,6,7,8,13,14页。



## Evolving Interpretable Constitutions for Multi-Agent Coordination

[Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)

作者：Ujwal Kumar; Alice Saito; Hershraj Niranjani; Rayan Yessou; Phan Xuan Tan

出处：ICML 2026

所读版本：ICML 2026 official proceedings PDF,pmlr-v306-kumar26f

所读正文题名：Evolving Interpretable Constitutions for Multi-Agent Coordination

所读正文署名顺序：Ujwal Kumar; Alice Saito; Hershraj Niranjani; Rayan Yessou; Phan Xuan Tan

正式元数据署名顺序：Ujwal Kumar; Alice Saito; Hershraj Niranjani; Rayan Yessou; Phan Xuan Tan

所读版本日期：未知

正文印刷日期标记：conference_proceedings_year: PMLR 306, 2026

conference_month: 2026-07

[Venue](https://proceedings.mlr.press/v306/kumar26f.html)

**方法重点**：六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。

**机制**：六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。

**任务、设置与指标**：资源博弈网格；生产率、存活、冲突的预设稳定性目标。

**重点结果**：演化规则S=.556±.008、生产率91%，HHH S=.249/生产率30%；存活率均为33%。

**持续改进对象**：跨比赛演化的自然语言宪章

**内环**：六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。

**跨轮反馈与外层边界**：多轮比赛的自然语言宪章是可修改工件，OpenEvolve三岛/MAP-Elites与适应度权重属于固定外层设计。两次搜索评价与十次终评、强制淘汰的33%生存上限分别解释。

**比较条件与限制**：33%存活上限来自淘汰规则，不能当更安全的证据；分数权重体现设计选择。oneshot规约用不同元模型，有限网格不证明现实社会规范最优。

**章节与结果表**：PDF 3, 4, 5, 6。

相关对照：固定外部搜索优化静态动作规则及优先级。所述实验保留固定的候选生成与搜索程序；轨迹分布变化属于策略优化反馈，记忆学习或自修改程序本身保持不变。

## Harnessing LLM Agents with Skill Programs

[Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [PDF](https://aclanthology.org/2026.emnlp-main.2086.pdf) · [Code](https://github.com/HolaYan/ExecutableSkills-HASP)

作者：Hongjun Liu; Yifei Ming; Shafiq Joty; Chen Zhao

出处：EMNLP 2026

所读版本：Official proceedings PDF

所读正文署名顺序：Hongjun Liu; Yifei Ming; Shafiq Joty; Chen Zhao

正式元数据署名顺序：Hongjun Liu; Yifei Ming; Shafiq Joty; Chen Zhao

所读版本日期：未知

代码固定版本：2a0e859ef320719d0794fe2ccda5c672a28cc0fb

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

所读正文署名顺序：Jiazheng Li; Emine Yilmaz; Bei Chen; Dieu-Thu Le

正式元数据署名顺序：Jiazheng Li; Emine Yilmaz; Bei Chen; Thu Le

所读版本日期：未知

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

所读正文署名顺序：Zhihong Cui; Hengyu Liu; Haoran Tang; Shijun Liu; Amir Taherkordi; Tor Skeie

正式元数据署名顺序：Zhihong Cui; Hengyu Liu; Haoran Tang; shijun liu; Amir Taherkordi; Tor Skeie

所读版本日期：2026-11-07

代码固定版本：e4e02e7fcd83533ba16dcf7b83464a68d1327041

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

所读正文署名顺序：Sina Hajimiri; Masih Aminbeidokhti; Jose Dolz; Ismail Ben Ayed; Issam H. Laradji; Spandana Gella; Nicolas Gontier

正式元数据署名顺序：Sina Hajimiri; Masih Aminbeidokhti; Jose Dolz; Ismail Ben Ayed; Issam H. Laradji; Spandana Gella; Nicolas Gontier

所读版本日期：未知

代码固定版本：aa02981e37d222c8109eeed41e2c845d46f59615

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

所读正文题名：MemGen: Weaving Generative Latent Memory for Self-Evolving Agents

所读正文署名顺序：Guibin Zhang; Muxin Fu; Shuicheng Yan

正式元数据署名顺序：Guibin Zhang; Muxin Fu; Shuicheng YAN

所读版本日期：2025-10-12

正文印刷日期标记：actual_read_revision_watermark: 12 Oct 2025; manuscript_header: October 14, 2025

代码固定版本：30a758eef848f15f9b30a8fa2747d9e66e7be5db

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

所读正文署名顺序：Rong Wu; Xiaoman Wang; Jianbiao Mei; Pinlong Cai; Daocheng Fu; Cheng Yang; Licheng Wen; Xuemeng Yang; Yufan Shen; Yuxin Wang; Botian Shi

正式元数据署名顺序：Rong Wu; Xiaoman Wang; Jianbiao Mei; Pinlong Cai; Daocheng Fu; Cheng Yang; Licheng Wen; Xuemeng Yang; Yufan Shen; Yuxin Wang; Botian Shi

所读版本日期：未知

代码固定版本：63834b727ee6e7af3410657de36eb845814249ba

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

所读正文署名顺序：Shengtao Zhang; Jiaqian Wang; Ruiwen Zhou; Junwei Liao; Yuchen Feng; Zhuo Li; Yujie Zheng; Weinan Zhang; Ying Wen; Zhiyu Li; Feiyu Xiong; Yutao Qi; Bo Tang; Muning Wen

正式元数据署名顺序：Jiaqian Wang; Shengtao Zhang; Ruiwen Zhou; Junwei Liao; Yuchen Feng; Zhuo Li; Yujie Zheng; Weinan Zhang; Ying Wen; Zhiyu li; Feiyu Xiong; Yutao Qi; Bo Tang; Muning Wen

所读版本日期：2026-02-12

代码固定版本：c1b322ca43de36ddf64c6712f89d0095bfc35ce0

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

所读正文署名顺序：Hongze Mi; Yibo Feng; WenJie Lu; Song Cao; Jinyuan Li; Yanming Li; Xuelin Zhang; Haotian Luo; Songyang Peng; He Cui; Tengfei Tian; Jun Fang; Hua Chai; Naiqiang Tan

正式元数据署名顺序：Hongze Mi; Yibo Feng; Wenjie Lu; Song Cao; Jinyuan Li; Yanming Li; Xuelin Zhang; Haotian Luo; Songyang Peng; He Cui; Tengfei Tian; Jun Fang; Hua Chai; Naiqiang Tan

所读版本日期：未知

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

所读正文署名顺序：Guanyu Jiang; Zhaochen Su; Xiaoye Qu; Yi R. (May) Fung

正式元数据署名顺序：Guanyu Jiang; Zhaochen Su; Xiaoye Qu; Yi R. Fung

所读版本日期：2026-07-01

代码固定版本：b65192501767f69fac7acc53321ac16e57fca86a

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

所读正文署名顺序：Yuchen Guo; Junli Gong; Weicheng Wang; Hongmin Cai; Yiu-ming Cheung; Weifeng Su

正式元数据署名顺序：Yuchen Guo; Junli Gong; Weicheng Wang; Hongmin Cai; Yiu-ming Cheung; Weifeng Su

所读版本日期：未知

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

所读正文署名顺序：Zixuan Zhu; Yitong Hu; Yong Dai; Junfeng Fang; Chunyang Jiang; Senkang Hu; Yuzhi Zhao

正式元数据署名顺序：Zixuan Zhu; Yitong Hu; Yong Dai; Junfeng Fang; Chunyang Jiang; Senkang Hu; Yuzhi Zhao

所读版本日期：未知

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

## PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents

[Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)

作者：Hengyu An; Minxi Li; Naen Xu; Chunyi Zhou; Xiaogang Xu; Tianyu Du; Jinbao Li; Shouling Ji

出处：Findings of ACL 2026

所读版本：Findings ACL 2026 official PDF, 2026.findings-acl.320, 19 pages

所读正文署名顺序：Hengyu An; Minxi Li; Naen Xu; Chunyi Zhou; Xiaogang Xu; Tianyu Du; Jinbao Li; Shouling Ji

正式元数据署名顺序：Hengyu An; Minxi Li; Naen Xu; Chunyi Zhou; Xiaogang Xu; Tianyu Du; Jinbao Li; Shouling Ji

所读版本日期：未知

代码固定版本：58e73467bb70d773cd3d1133deed8b78b91dedeb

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

所读正文署名顺序：Bo Tang; Yang Zhang; Guomian Zhuang; Wenqiang Wei; Gaoyang Zheng; Lindong Xie; Yanchao Tan; Feiyu Xiong; Qingyu Yang; Edward Chung; Zhiyu Li

正式元数据署名顺序：Bo Tang; Yang Zhang; Guomian Zhuang; Wenqiang Wei; Gaoyang Zheng; Lindong Xie; Yanchao Tan; Feiyu Xiong; Qingyu Yang; Edward Chung; Zhiyu Li

所读版本日期：未知

代码固定版本：3a16e5fe3048a209f722806f4123fa2e533588fd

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

## Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)

作者：Yuxuan Cai; Wei Li; Jie Zhou; Qin Chen; Xin Li; Bo Zhang; Liang He

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP 2026 official PDF, 2026.findings-emnlp.775

所读正文署名顺序：Yuxuan Cai; Wei Li; Jie Zhou; Qin Chen; Xin Li; Bo Zhang; Liang He

正式元数据署名顺序：Yuxuan Cai; Wei Li; Jie Zhou; Qin Chen; Xin Li; Bo Zhang; Liang He

所读版本日期：未知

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

## Dynamic Dual-Granularity Skill Bank for Agentic RL

[Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)

作者：Songjun Tu; Chengdong Xu; Qichao Zhang; Yaocheng Zhang; Xiangyuan Lan; Linjing Li; Dong Li; Dongbin Zhao

出处：EMNLP 2026

所读版本：EMNLP 2026 official PDF, 2026.emnlp-main.491

所读正文署名顺序：Songjun Tu; Chengdong Xu; Qichao Zhang; Yaocheng Zhang; Xiangyuan Lan; Linjing Li; Dong Li; Dongbin Zhao

正式元数据署名顺序：Songjun Tu; Chengdong Xu; Qichao Zhang; Yaocheng Zhang; Xiangyuan Lan; Linjing Li; Dong Li; Dongbin Zhao

所读版本日期：未知

代码固定版本：404ae893ef873f24ce7655fed336fcb4a03ff329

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

## TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking

[Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)

作者：Yu Cheng; Yongkang Hu; Jiuan Zhou; Yushuo Zhang; Yihang Chen; Huichi Zhou; Mingang Chen; Zhizhong Zhang; Kun Shao; Yuan Xie; Zhaoxia Yin

出处：EMNLP 2026

所读版本：EMNLP 2026 official PDF, 2026.emnlp-main.2100

所读正文署名顺序：Yu Cheng; Yongkang Hu; Jiuan Zhou; Yushuo Zhang; Yihang Chen; Huichi Zhou; Mingang Chen; Zhizhong Zhang; Kun Shao; Yuan Xie; Zhaoxia Yin

正式元数据署名顺序：Yu Cheng; Yongkang Hu; Jiuan Zhou; Yushuo Zhang; Yihang Chen; Huichi Zhou; Mingang Chen; Zhizhong Zhang; Kun Shao; Yuan Xie; Zhaoxia Yin

所读版本日期：未知

代码固定版本：521ba6534fc48c5b98b46c1b722edd140cc30eb7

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

## SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles

[Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832v2) · [Code](https://github.com/YuyaoGe/SkillForge)

作者：Yuyao Ge; Yiwei Wang; Yuchen He; Baolong Bi; Lingrui Mei; Jiayu Yao; Lizhe Chen; Shenghua Liu

出处：NeurIPS 2026 poster

所读版本：2610.09832v2

所读正文署名顺序：Yuyao Ge; Yiwei Wang; Yuchen He; Baolong Bi; Lingrui Mei; Jiayu Yao; Lizhe Chen; Shenghua Liu

正式元数据署名顺序：Yuyao Ge; Yiwei Wang; Yuchen He; Baolong Bi; Lingrui Mei; Jiayu Yao; Lizhe Chen; Shenghua Liu

所读版本日期：2026-10-14

代码固定版本：30b2944ac8c835007fb655dee9232381b39e5ef2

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

## Memp: Exploring Agent Procedural Memory

[Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433v4) · [Code](https://github.com/zjunlp/MemP)

作者：Runnan Fang; Yuan Liang; Xiaobin Wang; Jialong Wu; Shuofei Qiao; Pengjun Xie; Fei Huang; Huajun Chen; Ningyu Zhang

出处：Findings of ACL 2026

所读版本：2508.06433v4

所读正文署名顺序：Runnan Fang; Yuan Liang; Xiaobin Wang; Jialong Wu; Shuofei Qiao; Pengjun Xie; Fei Huang; Huajun Chen; Ningyu Zhang

正式元数据署名顺序：Runnan Fang; Yuan Liang; Xiaobin Wang; Jialong Wu; Shuofei Qiao; Pengjun Xie; Fei Huang; Huajun Chen; Ningyu Zhang

所读版本日期：2026-04-15

代码固定版本：3066a1b280a39c7433ae37d9a745861903a5d3c4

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

## Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

[Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)

作者：Zouying Cao; Jiaji Deng; Li Yu; Weikang Zhou; Zhaoyang Liu; Bolin Ding; Hai Zhao

出处：Findings of ACL 2026

所读版本：ACL 2026 Findings official PDF, 2026.findings-acl.829, 20 pages

所读正文署名顺序：Zouying Cao; Jiaji Deng; Li Yu; Weikang Zhou; Zhaoyang Liu; Bolin Ding; Hai Zhao

正式元数据署名顺序：Zouying Cao; Jiaji Deng; Li Yu; Weikang Zhou; Zhaoyang Liu; Bolin Ding; Hai Zhao

所读版本日期：未知

代码固定版本：24e4b1f36b2f932d579a819d97a9334714ea466a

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

## Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)

作者：Shengguang Wu; Xiaohan Wang; Yuhui Zhang; Hao Zhu; Serena Yeung

出处：ICLR 2026

所读版本：arXiv 2512.20934v1

所读正文署名顺序：Shengguang Wu; Xiaohan Wang; Yuhui Zhang; Hao Zhu; Serena Yeung-Levy

正式元数据署名顺序：Shengguang Wu; Xiaohan Wang; Yuhui Zhang; Hao Zhu; Serena Yeung

所读版本日期：2025-12-24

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

## SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.24119) · [Code](https://github.com/spiral-rl/spiral)

作者：Bo Liu; Simon Yu; Zichen Liu; Leon Guertler; Penghui Qi; Daniel Balcells; Mickel Liu; Cheston Tan; Weiyan Shi; Min Lin; Wee Sun Lee; Natasha Jaques

出处：ICLR 2026

所读版本：arXiv 2506.24119v3

所读正文署名顺序：Bo Liu; Simon Yu; Zichen Liu; Leon Guertler; Penghui Qi; Daniel Balcells; Mickel Liu; Cheston Tan; Weiyan Shi; Min Lin; Wee Sun Lee; Natasha Jaques

正式元数据署名顺序：Bo Liu; Simon Yu; Zichen Liu; Leon Guertler; Penghui Qi; Daniel Balcells; Mickel Liu; Cheston Tan; Weiyan Shi; Min Lin; Wee Sun Lee; Natasha Jaques

所读版本日期：2026-03-02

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

## MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.15414) · [Code](https://github.com/thu-nics/MARSHAL)

作者：Huining Yuan; Zelai Xu; Zheyue Tan; Xiangmin Yi; Mo Guang; Kaiwen Long; Haojia Hui; BOXUN LI; Xinlei Chen; Bo Zhao; Xiao-Ping Zhang; Chao Yu; Yu Wang

出处：ICLR 2026

所读版本：arXiv 2510.15414v3

所读正文署名顺序：Huining Yuan; Zelai Xu; Zheyue Tan; Xiangmin Yi; Mo Guang; Kaiwen Long; Haojia Hui; Boxun Li; Xinlei Chen; Bo Zhao; Xiao-Ping Zhang; Chao Yu; Yu Wang

正式元数据署名顺序：Huining Yuan; Zelai Xu; Zheyue Tan; Xiangmin Yi; Mo Guang; Kaiwen Long; Haojia Hui; BOXUN LI; Xinlei Chen; Bo Zhao; Xiao-Ping Zhang; Chao Yu; Yu Wang

所读版本日期：2026-02-12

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

## AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)

作者：Zhenyu Pan; Yiting Zhang; Zhuo Liu; Yolo Y. Tang; Zeliang Zhang; Haozheng Luo; Chenwei Xu; Yuwei Han; Jianshu Zhang; Dennis Wu; Hong-Yu Chen; Haoran Lu; Haoyang Fang; Manling Li; Chenliang Xu; Philip S. Yu; Han Liu

出处：ICML 2026

所读版本：ICML 2026 PMLR306 official PDF, pan26p

所读正文署名顺序：Zhenyu Pan; Yiting Zhang; Zhuo Liu; Yolo Yunlong Tang; Zeliang Zhang; Haozheng Luo; Chenwei Xu; Yuwei Han; Jianshu Zhang; Dennis Wu; Hong-Yu Chen; Haoran Lu; Haoyang Fang; Manling Li; Chenliang Xu; Philip S. Yu; Han Liu

正式元数据署名顺序：Zhenyu Pan; Yiting Zhang; Zhuo Liu; Yolo Y. Tang; Zeliang Zhang; Haozheng Luo; Chenwei Xu; Yuwei Han; Jianshu Zhang; Dennis Wu; Hong-Yu Chen; Haoran Lu; Haoyang Fang; Manling Li; Chenliang Xu; Philip S. Yu; Han Liu

所读版本日期：未知

代码固定版本：d6bc6035d24864de3bf8d1d46d1716403a0287a1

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

## Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models

[Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)

作者：Mickel Liu; Liwei Jiang; Yancheng Liang; Simon Shaolei Du; Yejin Choi; Tim Althoff; Natasha Jaques

出处：ICML 2026

所读版本：ICML 2026 PMLR306 official PDF, liu26bn

所读正文署名顺序：Mickel Liu; Liwei Jiang; Yancheng Liang; Simon Shaolei Du; Yejin Choi; Tim Althoff; Natasha Jaques

正式元数据署名顺序：Mickel Liu; Liwei Jiang; Yancheng Liang; Simon Shaolei Du; Yejin Choi; Tim Althoff; Natasha Jaques

所读版本日期：未知

代码固定版本：0c56e503e8ae1b1b0fcd2214c92ea31fef1cb123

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

## CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)

作者：Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; LEI BAI

出处：ICLR 2026

所读版本：arXiv 2510.08529v2

所读正文署名顺序：Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; Lei Bai

正式元数据署名顺序：Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; LEI BAI

所读版本日期：2026-02-09

代码固定版本：0d98c9755a9f3875888b42101e3db5278d0f9805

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

## Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)

作者：Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Li; Kun Wan; Wentian Zhao

出处：ICLR 2026

所读版本：arXiv 2509.25541v2

所读正文署名顺序：Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Helen Li; Kun Wan; Wentian Zhao

正式元数据署名顺序：Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Li; Kun Wan; Wentian Zhao

所读版本日期：2026-03-04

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

## Multi-Agent Evolve: LLM Self-Improve through Co-evolution

[Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)

作者：Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

出处：EMNLP 2026

所读版本：EMNLP 2026 official proceedings PDF,31 pages

所读正文署名顺序：Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

正式元数据署名顺序：Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

所读版本日期：2026-10

代码固定版本：d71c00bd4cce560e38730fd8be1300253a4be0cc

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

## GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards

[Paper](https://nips.cc/virtual/2026/poster/154006) · [PDF](https://arxiv.org/pdf/2605.20006)

作者：Kyeongjin Ahn; Seungeon Lee; Krishna P. Gummadi; Meeyoung Cha

出处：NeurIPS 2026（已录用）

所读版本：arXiv2605.20006v1; 2026-05-19

所读正文署名顺序：Kyeongjin Ahn; Seungeon Lee; Krishna P. Gummadi; Meeyoung Cha

正式元数据署名顺序：Kyeongjin Ahn; Seungeon Lee; Krishna Gummadi; Meeyoung Cha

所读版本日期：2026-05-19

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

## VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition

[Paper](https://aclanthology.org/2026.acl-long.953/) · [PDF](https://aclanthology.org/2026.acl-long.953.pdf)

作者：Hongbo Jin; Kuanwei Lin; Wenhao Zhang; Yichen Jin; Ge Li

出处：ACL 2026

所读版本：ACL2026 official proceedings PDF,14 pages

所读正文署名顺序：Hongbo Jin; Kuanwei Lin; Wenhao Zhang; Yichen Jin; Ge Li

正式元数据署名顺序：Hongbo Jin; Kuanwei Lin; Wenhao Zhang; Yichen Jin; Ge Li

所读版本日期：2026-07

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

## AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning

[Paper](https://aclanthology.org/2026.findings-emnlp.2255/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2255.pdf) · [Code](https://github.com/DuHeng0128/AdaC-GRPO)

作者：Sida Li; Yuanxin Liu; Linli Yao; Shicheng Li; Xu Sun; Haoli Bai; Xiao-Hui Li

出处：Findings of EMNLP 2026

所读版本：Findings EMNLP2026 official proceedings PDF,20 pages

所读正文署名顺序：Sida Li; Yuanxin Liu; Linli Yao; Shicheng Li; Xu Sun; Haoli Bai; Xiao-Hui Li

正式元数据署名顺序：Sida Li; Yuanxin Liu; Linli Yao; Shicheng Li; Xu Sun; Haoli Bai; Xiao-Hui Li

所读版本日期：2026-10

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

## Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1)

作者：Hao Wang; Guozhi Wang; Han Xiao; Yufeng Zhou; Yue Pan; Jichao Wang; Ke Xu; Yafei Wen; Xiaohu Ruan; Xiaoxin Chen; Honggang Qi

出处：NeurIPS 2026

所读版本：arXiv 2604.10674v1

所读正文署名顺序：Hao Wang; Guozhi Wang; Han Xiao; Yufeng Zhou; Yue Pan; Jichao Wang; Ke Xu; Yafei Wen; Xiaohu Ruan; Xiaoxin Chen; Honggang Qi

正式元数据署名顺序：Hao Wang; Guozhi Wang; Han Xiao; YufengZhou; Yue Pan; Jichao Wang; Ke Xu; yafei wen; XIAOHU RUAN; xiaoxin chen; Honggang Qi

所读版本日期：2026-04-12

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

## Skill-Conditioned Gated Self-Distillation for LLM Reasoning

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Code](https://github.com/walawalagoose/SGSD)

作者：Jiazhen Huang; Xiao Chen; Xiao Luo; Yong Dai; Senkang Hu; Yuzhi Zhao

出处：EMNLP 2026 Findings

所读版本：arXiv 2605.28791v4

所读正文署名顺序：Jiazhen Huang; Xiao Chen; Xiao Luo; Yong Dai; Senkang Hu; Yuzhi Zhao

正式元数据署名顺序：Jiazhen Huang; Xiao Chen; Xiao Luo; Yong Dai; Senkang Hu; Yuzhi Zhao

所读版本日期：2026-09-03

代码固定版本：61298ff1afd5a7773e92229b895ea6a4c100f700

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

## Co-Evolving Policy Distillation

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1)

作者：Naibin Gu; Chenxu Yang; Qingyi Si; Chuanyu Qin; Dingyu Yao; Peng Fu; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

出处：NeurIPS 2026

所读版本：2604.27083v1

所读正文题名：Co-Evolving Policy Distillation

所读正文署名顺序：Naibin Gu; Chenxu Yang; Qingyi Si; Chuanyu Qin; Dingyu Yao; Peng Fu; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

正式元数据署名顺序：Naibin Gu; Chenxu Yang; Qingyi Si; Chuanyu Qin; Dingyu Yao; Peng Fu; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

所读版本日期：2026-04-29

正文印刷日期标记：actual_read_revision_watermark: 29 Apr 2026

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

## OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Code](https://github.com/bingreeky/opd-evolver)

作者：Guibin Zhang; Xun Xu; Yanwei Yue; Zikun Su; Wangchunshu Zhou; Xiaobin Hu; Shuicheng Yan

出处：EMNLP 2026 Findings

所读版本：EMNLP 2026 proceedings 2026.findings-emnlp.832

所读正文署名顺序：Guibin Zhang; Xun Xu; Yanwei Yue; Zikun Su; Wangchunshu Zhou; Xiaobin Hu; Shuicheng Yan

正式元数据署名顺序：Guibin Zhang; Xun Xu; Yanwei Yue; Zikun Su; Wangchunshu Zhou; Xiaobin Hu; Shuicheng Yan

所读版本日期：2026-10

代码固定版本：8e563eda420581043132a69be50241bfe05e881a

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

## CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf)

作者：Wenhui Zhu; Hejian Sang; Xiwen Chen; Zhipeng Wang; Shayan Mohajer Hamidi; Han Yu; Jingjing Wang; Yuanda Xu; Xuanzhao Dong; Zhengze Zhou; Ran He; Jelena Markovic-Voronov; Kayhan Behdin; Sayan Ghosh; Alborz Geramifard

出处：EMNLP 2026 Findings

所读版本：EMNLP 2026 proceedings 2026.findings-emnlp.843

所读正文署名顺序：Wenhui Zhu; Hejian Sang; Xiwen Chen; Zhipeng Wang; Shayan Mohajer Hamidi; Han Yu; Jingjing Wang; Yuanda Xu; Xuanzhao Dong; Zhengze Zhou; Ran He; Jelena Markovic-Voronov; Kayhan Behdin; Sayan Ghosh; Alborz Geramifard

正式元数据署名顺序：Wenhui Zhu; Hejian Sang; Xiwen Chen; Zhipeng Wang; Shayan Mohajer Hamidi; Han Yu; Jingjing Wang; Yuanda Xu; Xuanzhao Dong; Zhengze Zhou; Ran He; Jelena Markovic-Voronov; Kayhan Behdin; Sayan Ghosh; Alborz Geramifard

所读版本日期：2026-10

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

## Skill-Guided Continuation Distillation for GUI Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf)

作者：Zhimin Fan; Hongwei Yu; Yeqing Shen; Haolong Yan; Guozhen Peng; Tianhao Peng; Yudong Zhang; Xiaowen Zhang; Kaijun Tan; Zheng Ge; Xiangyu Zhang; Daxin Jiang

出处：EMNLP 2026 Findings

所读版本：Formal EMNLP2026 Findings PDF;publication October2026;19pages

所读正文署名顺序：Zhimin Fan; Hongwei Yu; Yeqing Shen; Haolong Yan; Guozhen Peng; Tianhao Peng; Yudong Zhang; Xiaowen Zhang; Kaijun Tan; Zheng Ge; Xiangyu Zhang; Daxin Jiang

正式元数据署名顺序：Zhimin Fan; Hongwei Yu; Yeqing Shen; Haolong Yan; Guozhen Peng; Tianhao Peng; Yudong Zhang; Xiaowen Zhang; Kaijun Tan; Zheng Ge; Xiangyu Zhang; Daxin Jiang

所读版本日期：2026-10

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

## Procedural Memory Distillation: Online Reflection for Self-Improving Language Models

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1)

作者：Ye Liu; Srijan Bansal; Bo Pang; Yang Li; Zeyu Leo Liu; Yifei Ming; Zixuan Ke; Shafiq Joty; Semih Yavuz

出处：NeurIPS 2026 Main

所读版本：arXiv2607.01480v1,24pages;2026-07-01

所读正文署名顺序：Ye Liu; Srijan Bansal; Bo Pang; Yang Li; Zeyu Leo Liu; Yifei Ming; Zixuan Ke; Shafiq Joty; Semih Yavuz

正式元数据署名顺序：Ye Liu; Srijan Bansal; Bo Pang; Yang Li; Zeyu Liu; Yifei Ming; Zixuan Ke; Shafiq Joty; Semih Yavuz

所读版本日期：2026-07-01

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

## StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf) · [Code](https://github.com/0xzhouchenyu/StepORLM)

作者：Chenyu Zhou; Tianyi Xu; Jianghao Lin; Dongdong Ge

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-0bcfb525c8f8f07ae10a93d0b2a40e00

所读正文署名顺序：Chenyu Zhou; Tianyi Xu; Jianghao Lin; Dongdong Ge

正式元数据署名顺序：Chenyu Zhou; Tianyi Xu; Jianghao Lin; Dongdong Ge

所读版本日期：未知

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

## Discovering Novel LLM Experts via Task-Capability Coevolution

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)

作者：Andrew Dai; Boris Meinardus; Ciaran Regan; Yingtao Tian; Yujin Tang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-449a016a6ce6fba3fe50d05482abf836

所读正文署名顺序：Andrew Dai; Boris Meinardus; Ciaran Regan; Yingtao Tian; Yujin Tang

正式元数据署名顺序：Andrew Dai; Boris Meinardus; Ciaran Regan; Yingtao Tian; Yujin Tang

所读版本日期：未知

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

## Search Self-Play: Pushing the Frontier of Agent Capability without Supervision

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf) · [Code](https://github.com/Qwen-Applications/SSP)

作者：Hongliang Lu; Yuhang Wen; Pengyu Cheng; Ruijin Ding; Jiaqi Guo; Haotian Xu; Chutian Wang; Haonan Chen; Xiaoxi Jiang; Guanjun Jiang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-6ac12f42db406e6be14d669884e73212

所读正文署名顺序：Hongliang Lu; Yuhang Wen; Pengyu Cheng; Ruijin Ding; Jiaqi Guo; Haotian Xu; Chutian Wang; Haonan Chen; Xiaoxi Jiang; Guanjun Jiang

正式元数据署名顺序：Hongliang Lu; Yuhang Wen; Pengyu Cheng; Ruijin Ding; Jiaqi Guo; Haotian Xu; Chutian Wang; Haonan Chen; xiaoxi jiang; guanjunjiang

所读版本日期：未知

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

## AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)

作者：Ziyi Tang; Xuexiong Yin; Weixin Chen; Zechuan Chen; Yongsen Zheng; Wenxuan Ye; Keze Wang; Liang Lin

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-741aab8b41a2987867acc9939ad50383

所读正文署名顺序：Ziyi Tang; Xuexiong Yin; Weixin Chen; Zechuan Chen; Yongsen Zheng; Wenxuan Ye; Keze Wang; Liang Lin

正式元数据署名顺序：Ziyi Tang; Xuexiong Yin; Weixing Chen; Zechuan Chen; Yongsen Zheng; Wenxuan Ye; Keze Wang; Liang Lin

所读版本日期：未知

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

## CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf) · [Code](https://github.com/whxru/CALM)

作者：Ziyao Huang; Weiwei Wu; Kui Wu; Jianping Wang; Wei-Bin Lee

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-75ed738c083f8941cfc990245e4f6265

所读正文署名顺序：Ziyao Huang; Weiwei Wu; Kui Wu; Jianping Wang; Wei-Bin Lee

正式元数据署名顺序：Ziyao Huang; Weiwei Wu; Kui Wu; Wei-Bin Lee; Jianping Wang

所读版本日期：未知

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

## Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf) · [Code](https://github.com/MasterVito/SvS)

作者：Xiao Liang; Zhongzhi Li; Yeyun Gong; Yelong Shen; Ying Nian Wu; Zhijiang Guo; Weizhu Chen

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-805cd624d38e39ca061e8fd431e20825

所读正文署名顺序：Xiao Liang; Zhongzhi Li; Yeyun Gong; Yelong Shen; Ying Nian Wu; Zhijiang Guo; Weizhu Chen

正式元数据署名顺序：Xiao Liang; Zhong-Zhi Li; Yeyun Gong; yelong shen; Yingnian Wu; Zhijiang Guo; Weizhu Chen

所读版本日期：未知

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

## Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf) · [Code](https://github.com/ShaoShuai0605/Misevolution)

作者：Shuai Shao; Qihan Ren; Dongrui Liu; Chen Qian; Boyi Wei; Dadi Guo; Jingyi Yang; Xinhao Song; Linfeng Zhang; Weinan Zhang; Jing Shao

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-a24cd16bc361afa78e57d31d34f3d936

所读正文署名顺序：Shuai Shao; Qihan Ren; Dongrui Liu; Chen Qian; Boyi Wei; Dadi Guo; Jingyi Yang; Xinhao Song; Linfeng Zhang; Weinan Zhang; Jing Shao

正式元数据署名顺序：Shuai Shao; Qihan Ren; Dongrui Liu; Chen Qian; Boyi Wei; Dadi Guo; Jingyi Yang; Xinhao Song; Linfeng Zhang; Weinan Zhang; Jing Shao

所读版本日期：未知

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

## K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)

作者：Zhe Wu; Donglin Mo; Hongjin Lu; Junliang Xing; Jianheng Liu; Yuheng Jing; Kai Li; Kun Shao; Jianye Hao; Yuanchun Shi

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-b078eaadc927d7f7ae67371c1363195b

所读正文署名顺序：Zhe Wu; Donglin Mo; Hongjin Lu; Junliang Xing; Jianheng Liu; Yuheng Jing; Kai Li; Kun Shao; Jianye Hao; Yuanchun Shi

正式元数据署名顺序：Zhe Wu; Donglin Mo; Hongjin Lu; Junliang Xing; Jianheng Liu; Yuheng Jing; Kai Li; Kun Shao; Jianye Hao; Yuanchun Shi

所读版本日期：未知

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

## Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.23008v2) · [Code](https://github.com/microsoft/agent-lightning/tree/main/contrib/recipes/envs)

作者：Zeyuan Liu; Jeonghye Kim; Xufang Luo; Dongsheng Li; Yuqing Yang

出处：ICLR 2026

所读版本：arXiv 2602.23008v2

所读正文署名顺序：Zeyuan Liu; Jeonghye Kim; Xufang Luo; Dongsheng Li; Yuqing Yang

正式元数据署名顺序：Zeyuan Liu; Jeonghye Kim; Xufang Luo; Dongsheng Li; Yuqing Yang

所读版本日期：2026-03-06

代码固定版本：f0a77cfad71e6222a3edb7dfc7a0f611bd231364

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

## MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.17930v1) · [Code](https://narjesno.github.io/MIRA/)

作者：Narjes Nourzad; Carlee Joe-Wong

出处：ICLR 2026

所读版本：arXiv 2602.17930v1

所读正文署名顺序：Narjes Nourzad; Carlee Joe-Wong

正式元数据署名顺序：Narjes Nourzad; Carlee Joe-Wong

所读版本日期：2026-02-20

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

## ReVeal: Self-Evolving Code Agents via Reliable Self-Verification

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf) · [Code](https://shimly-2.github.io/ReVeal.github.io/)

作者：Yiyang Jin; Kunzhao Xu; Hang Li; Xueting Han; Yanmin Zhou; Cheng Li; Jing Bai

出处：ICLR 2026

所读版本：ICLR 2026 official conference PDF

所读正文署名顺序：Yiyang Jin; Kunzhao Xu; Hang Li; Xueting Han; Yanmin Zhou; Cheng Li; Jing Bai

正式元数据署名顺序：Yiyang Jin; Kunzhao Xu; Hang Li; Xueting Han; Yanmin Zhou; Cheng Li; Jing Bai

所读版本日期：未知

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

## Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf) · [Code](https://github.com/USC-Melady/HILA.git)

作者：Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

出处：ICLR 2026

所读版本：ICLR 2026 official conference PDF

所读正文署名顺序：Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

正式元数据署名顺序：Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

所读版本日期：未知

代码固定版本：28e5e54340d277c7bbe04ce46581351b2d1ec282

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

## From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory

[Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Code](https://github.com/walkeralan123/MemoPilot)

作者：Yishuo Cai; Xingyu Guo; Xuancheng Huang; Jinhua Du; Can Huang; Wenxuan Huang; Wenhan Ma; Yuyang Hu; Aohan Zeng; Jie Tang; Xu Sun

出处：ICML 2026

所读版本：PMLR 306 official proceedings PDF

所读正文署名顺序：Yishuo Cai; Xingyu Guo; Xuancheng Huang; Jinhua Du; Can Huang; Wenxuan Huang; Wenhan Ma; Yuyang Hu; Aohan Zeng; Jie Tang; Xu Sun

正式元数据署名顺序：Yishuo Cai; Xingyu Guo; Xuancheng Huang; Jinhua Du; Can Huang; Wenxuan Huang; Wenhan Ma; Yuyang Hu; Aohan Zeng; Jie Tang; Xu Sun

所读版本日期：未知

代码固定版本：72213847a00ade50b9edd6d9dce011d71bd08a80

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

## PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf) · [Code](https://github.com/oguzhangungordu/PathWise)

作者：Oguzhan Gungordu; Siheng Xiong; Faramarz Fekri

出处：ICML 2026

所读版本：PMLR 306 official proceedings PDF

所读正文署名顺序：Oguzhan Gungordu; Siheng Xiong; Faramarz Fekri

正式元数据署名顺序：Oguzhan Gungordu; Siheng Xiong; Faramarz Fekri

所读版本日期：未知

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

## SE-GA: Memory-Augmented Self-Evolution for GUI Agents

[Paper](https://proceedings.mlr.press/v306/jin26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf) · [Code](https://github.com/jinshilong-dev/SE-GA)

作者：Shilong Jin; Lanjun Wang; Zhuosheng Zhang

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;24pages

所读正文署名顺序：Shilong Jin; Lanjun Wang; Zhuosheng Zhang

正式元数据署名顺序：Shilong Jin; Lanjun Wang; Zhuosheng Zhang

所读版本日期：未知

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

## Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery

[Paper](https://proceedings.mlr.press/v306/ke26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf) · [Code](https://github.com/Kexy24/ASRO)

作者：Xinyi Ke; Kai Li; Junliang Xing; Yifan Zhang; Jian Cheng

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;28pages

所读正文署名顺序：Xinyi Ke; Kai Li; Junliang Xing; Yifan Zhang; Jian Cheng

正式元数据署名顺序：Xinyi Ke; Kai Li; Junliang Xing; Yifan Zhang; Jian Cheng

所读版本日期：未知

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

## A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula

[Paper](https://proceedings.mlr.press/v306/liu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)

作者：Chenruo Liu; Yijun Dong; Yiqiu Shen; Qi Lei

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;57pages

所读正文署名顺序：Chenruo Liu; Yijun Dong; Yiqiu Shen; Qi Lei

正式元数据署名顺序：Chenruo Liu; Yijun Dong; Yiqiu Shen; Qi Lei

所读版本日期：未知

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

## Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning

[Paper](https://proceedings.mlr.press/v306/liu26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)

作者：Jiaqi Liu; Kaiwen Xiong; Peng Xia; Yiyang Zhou; Haonian Ji; Lu Feng; Siwei Han; Mingyu Ding; Huaxiu Yao

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;18pages

所读正文署名顺序：Jiaqi Liu; Kaiwen Xiong; Peng Xia; Yiyang Zhou; Haonian Ji; Lu Feng; Siwei Han; Mingyu Ding; Huaxiu Yao

正式元数据署名顺序：Jiaqi Liu; Kaiwen Xiong; Peng Xia; Yiyang Zhou; Haonian Ji; Lu Feng; Siwei Han; Mingyu Ding; Huaxiu Yao

所读版本日期：未知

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

## Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation

[Paper](https://proceedings.mlr.press/v306/sui26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf) · [Code](https://github.com/Y-Sui/CoNL)

作者：Yuan Sui; Bryan Hooi

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;27pages

所读正文署名顺序：Yuan Sui; Bryan Hooi

正式元数据署名顺序：Yuan Sui; Bryan Hooi

所读版本日期：未知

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

## SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience

[Paper](https://proceedings.mlr.press/v306/sun26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf) · [Code](https://github.com/SunzeY/SEAgent)

作者：Zeyi Sun; Ziyu Liu; Yuhang Zang; Yuhang Cao; Xiaoyi Dong; Tong Wu; Dahua Lin; Jiaqi Wang

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;27pages

所读正文署名顺序：Zeyi Sun; Ziyu Liu; Yuhang Zang; Yuhang Cao; Xiaoyi Dong; Tong Wu; Dahua Lin; Jiaqi Wang

正式元数据署名顺序：Zeyi Sun; Ziyu Liu; Yuhang Zang; Yuhang Cao; Xiaoyi Dong; Tong Wu; Dahua Lin; Jiaqi Wang

所读版本日期：未知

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

## Propose, Solve, Verify: Self-Play Through Formal Verification

[Paper](https://proceedings.mlr.press/v306/wilf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf) · [Code](https://github.com/abwilf/psv)

作者：Alex Wilf; Pranjal Aggarwal; Bryan Parno; Daniel Fried; Louis-Philippe Morency; Paul Pu Liang; Sean Welleck

出处：ICML 2026

所读版本：PMLR306 formal proceedings PDF;18pages

所读正文署名顺序：Alex Wilf; Pranjal Aggarwal; Bryan Parno; Daniel Fried; Louis-Philippe Morency; Paul Pu Liang; Sean Welleck

正式元数据署名顺序：Alex Wilf; Pranjal Aggarwal; Bryan Parno; Daniel Fried; Louis-Philippe Morency; Paul Pu Liang; Sean Welleck

所读版本日期：未知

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

## D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/zhang26cm.html) · [PDF](https://arxiv.org/pdf/2605.17037)

作者：Ru Zhang; Renda Li; Ziyu Ma; Weijie Qiu; Chongyang Tao; Yong Wang; Xiangxiang Chu

出处：ICML 2026

所读版本：2605.17037v1;16pages

所读正文署名顺序：Ru Zhang; Renda Li; Ziyu Ma; Weijie Qiu; Chongyang Tao; Yong Wang; Xiangxiang Chu

正式元数据署名顺序：Ru Zhang; Renda Li; Ziyu Ma; Weijie Qiu; Chongyang Tao; Yong Wang; Xiangxiang Chu

所读版本日期：2026-05-16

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

## Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control

[Paper](https://proceedings.mlr.press/v306/zhang26gf.html) · [PDF](https://arxiv.org/pdf/2602.15659v2) · [Code](https://github.com/USTC-StarTeam/RSIR)

作者：Luankang Zhang; Hao Wang; Zhongzhou Liu; Mingjia Yin; Yonghao Huang; Jiaqi Li; Wei Guo; Yong Liu; Huifeng Guo; Defu Lian; Enhong Chen

出处：ICML 2026

所读版本：2602.15659v2;26pages

所读正文署名顺序：Luankang Zhang; Hao Wang; Zhongzhou Liu; Mingjia Yin; Yonghao Huang; Jiaqi Li; Wei Guo; Yong Liu; Huifeng Guo; Defu Lian; Enhong Chen

正式元数据署名顺序：Luankang Zhang; Hao Wang; Zhongzhou Liu; Mingjia Yin; Yonghao Huang; Jiaqi Li; Wei Guo; Yong Liu; Huifeng Guo; Defu Lian; Enhong Chen

所读版本日期：2026-05-09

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

## Large Language Model Agents Are Not Always Faithful Self-Evolvers

[Paper](https://proceedings.mlr.press/v306/zhao26aw.html) · [PDF](https://arxiv.org/pdf/2601.22436) · [Code](https://github.com/Dreamcatcher0622/Faithfulness)

作者：Weixiang Zhao; Yingshuo Wang; Yichen Zhang; Yang Deng; Yanyan Zhao; Wanxiang Che; Bing Qin; Ting Liu

出处：ICML 2026

所读版本：2601.22436v3;26pages

所读正文署名顺序：Weixiang Zhao; Yingshuo Wang; Yichen Zhang; Yang Deng; Yanyan Zhao; Wanxiang Che; Bing Qin; Ting Liu

正式元数据署名顺序：Weixiang Zhao; Yingshuo Wang; Yichen Zhang; Yang Deng; Yanyan Zhao; Wanxiang Che; Bing Qin; Ting Liu

所读版本日期：2026-06-12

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

## Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

[Paper](https://neurips.cc/virtual/2026/poster/152534) · [PDF](https://arxiv.org/pdf/2605.20616)

作者：Chongrui Ye; Yuxiang Liu; Yu Wang; Haofei Yu; Yining Zhao; Ge Liu; Julian McAuley; Jiaxuan You

出处：NeurIPS 2026

所读版本：2605.20616v1;33pages

所读正文署名顺序：Chongrui Ye; Yuxiang Liu; Yu Wang; Haofei Yu; Yining Zhao; Ge Liu; Julian McAuley; Jiaxuan You

正式元数据署名顺序：Yuxiang Liu; Chongrui Ye; Yu Wang; Haofei Yu; Yining Zhao; Ge Liu; Julian McAuley; Jiaxuan You

所读版本日期：2026-05-20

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

## Evolving Agent Teams

[Paper](https://neurips.cc/virtual/2026/poster/153181) · [PDF](https://arxiv.org/pdf/2610.36848) · [Code](https://github.com/caoshiyi/EAT)

作者：Shiyi Cao; Ziming Mao; Dacheng Li; Joseph E. Gonzalez; Ion Stoica

出处：NeurIPS 2026

所读版本：2610.36848v1;17pages

所读正文署名顺序：Shiyi Cao; Ziming Mao; Dacheng Li; Joseph E. Gonzalez; Ion Stoica

正式元数据署名顺序：Shiyi Cao; Ziming Mao; Dacheng Li; Joseph Gonzalez; Ion Stoica

所读版本日期：2026-10-27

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

## GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators

[Paper](https://neurips.cc/virtual/2026/poster/152039) · [PDF](https://arxiv.org/pdf/2512.19682) · [Code](https://github.com/Gen-Verse/GenEnv)

作者：Jiacheng Guo; Ling Yang; Peter Chen; Qixin Xiao; Yinjie Wang; Xinzhe Juan; Jiahao Qiu; Ke Shen; Mengdi Wang

出处：NeurIPS 2026

所读版本：2512.19682v2;23pages

所读正文署名顺序：Jiacheng Guo; Ling Yang; Peter Chen; Qixin Xiao; Yinjie Wang; Xinzhe Juan; Jiahao Qiu; Ke Shen; Mengdi Wang

正式元数据署名顺序：Jiacheng Guo; Ling Yang; Peter Chen; Qixin Xiao; Yinjie Wang; Xinzhe Juan; Ke Shen; Mengdi Wang

所读版本日期：2025-12-23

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

## Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory

[Paper](https://proceedings.mlr.press/v306/li26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf) · [Code](https://github.com/LISijia-dev/H-EPM)

作者：Sijia Li; Yuchen Huang; Zifan Liu; Zijian Li; Jingjing Fu; Lei Song; Jiang Bian; Jun Zhang; Rui Wang

出处：ICML 2026

所读版本：pmlr-v306-li26bn

所读正文署名顺序：Sijia Li; Yuchen Huang; Zifan Liu; Zijian Li; Jingjing Fu; Lei Song; Jiang Bian; Jun Zhang; Rui Wang

正式元数据署名顺序：Sijia Li; Yuchen Huang; Zifan Liu; Zijian Li; Jingjing Fu; Lei Song; Jiang Bian; Jun Zhang; Rui Wang

所读版本日期：未知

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

## Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents

[Paper](https://proceedings.mlr.press/v306/mi26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf) · [Code](https://github.com/Miracle1207/Skill-Pro)

作者：Qirui Mi; Zhijian Ma; Mengyue Yang; Haoxuan Li; Yisen Wang; Haifeng Zhang; Jun Wang

出处：ICML 2026

所读版本：pmlr-v306-mi26d

所读正文署名顺序：Qirui Mi; Zhijian Ma; Mengyue Yang; Haoxuan Li; Yisen Wang; Haifeng Zhang; Jun Wang

正式元数据署名顺序：Qirui Mi; Zhijian Ma; Mengyue Yang; Haoxuan Li; Yisen Wang; Haifeng Zhang; Jun Wang

所读版本日期：未知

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

## Anchored Self-Play for Code Repair

[Paper](https://proceedings.mlr.press/v306/choi26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf) · [Code](https://github.com/cchoi1/anchored_self_play)

作者：Caroline Choi; Zeyneb Kaya; Shirley Wu; Tengyu Ma; Tatsunori Hashimoto; Ludwig Schmidt

出处：ICML 2026

所读版本：pmlr-v306-choi26f

所读正文署名顺序：Caroline Choi; Zeyneb Kaya; Shirley Wu; Tengyu Ma; Tatsunori Hashimoto; Ludwig Schmidt

正式元数据署名顺序：Caroline Choi; Zeyneb N. Kaya; Shirley Wu; Tengyu Ma; Tatsunori Hashimoto; Ludwig Schmidt

所读版本日期：未知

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

## OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards

[Paper](https://proceedings.mlr.press/v306/lee26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)

作者：Seungyoo Lee; Giung Nam; Hyungi Lee; Juho Lee

出处：ICML 2026

所读版本：pmlr-v306-lee26ay

所读正文署名顺序：Seungyoo Lee; Giung Nam; Hyungi Lee; Juho Lee

正式元数据署名顺序：Seungyoo Lee; Giung Nam; Hyungi Lee; Juho Lee

所读版本日期：未知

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

## Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents

[Paper](https://proceedings.mlr.press/v306/li26bo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf) · [Code](https://github.com/superlj666/TSGD)

作者：Jian Li; Hua Huang

出处：ICML 2026

所读版本：pmlr-v306-li26bo

所读正文署名顺序：Jian Li; Hua Huang

正式元数据署名顺序：Jian Li; Hua Huang

所读版本日期：未知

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

## Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks

[Paper](https://proceedings.mlr.press/v306/shao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf) · [Code](https://sh-jj.github.io/NSI)

作者：Jie-Jing Shao; Haiyan Yin; Yueming Lyu; Xingrui Yu; Lan-Zhe Guo; Ivor W. Tsang; James T. Kwok; Yu-Feng Li

出处：ICML 2026

所读版本：pmlr-v306-shao26i

所读正文署名顺序：Jie-Jing Shao; Haiyan Yin; Yueming Lyu; Xingrui Yu; Lan-Zhe Guo; Ivor W. Tsang; James T. Kwok; Yu-Feng Li

正式元数据署名顺序：Jie-Jing Shao; Haiyan Yin; Yueming Lyu; Xingrui Yu; Lan-Zhe Guo; Ivor Tsang; James Kwok; Yu-Feng Li

所读版本日期：未知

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

## Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates

[Paper](https://proceedings.mlr.press/v306/li26cv.html) · [PDF](https://arxiv.org/pdf/2601.18510v4) · [Code](https://github.com/liushiliushi/JitRL)

作者：Yibo Li; Zijie Lin; Ailin Deng; Xuan Zhang; Yufei He; Shuo Ji; Tri Cao; Bryan Hooi

出处：ICML 2026

所读版本：2601.18510v4

所读正文署名顺序：Yibo Li; Zijie Lin; Ailin Deng; Xuan Zhang; Yufei He; Shuo Ji; Tri Cao; Bryan Hooi

正式元数据署名顺序：Yibo Li; Zijie Lin; Ailin Deng; Xuan Zhang; Yufei He; Shuo Ji; Tri Cao; Bryan Hooi

所读版本日期：2026-09-27

代码固定版本：143d22185d95fbf633a0befe6861d5e8b732543b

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

## GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation

[Paper](https://neurips.cc/virtual/2026/poster/155907) · [PDF](https://arxiv.org/pdf/2605.21605v2) · [Code](https://github.com/MeiGen-AI/GenEvolve)

作者：Sixiang Chen; Zhaohu Xing; Tian Ye; Xinyu Geng; Yunlong Lin; Jianyu Lai; Xuanhua He; Fuxiang Zhai; Jialin Gao; Lei Zhu

出处：NeurIPS 2026

所读版本：2605.21605v2

所读正文署名顺序：Sixiang Chen; Zhaohu Xing; Tian Ye; Xinyu Geng; Yunlong Lin; Jianyu Lai; Xuanhua He; Fuxiang Zhai; Jialin Gao; Lei Zhu

正式元数据署名顺序：Sixiang Chen; Zhaohu Xing; Tian Ye; Xinyu Geng; Yunlong lin; Jianyu Lai; Xuanhua He; Fuxiang Zhai; Jialin Gao; Lei Zhu

所读版本日期：2026-05-22

代码固定版本：23c847c559ccc0f95bbf4b3d8925898463822f4c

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

## ExpWeaver: LLM Agents Learn from Experience via Latent RAG

[Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Code](https://github.com/ulab-uiuc/ExpWeaver)

作者：Tao Feng; Tianyang Luo; Jingjun Xu; Zhigang Hua; Yan Xie; Shuang Yang; Ge Liu; Jiaxuan You

出处：ICML 2026

所读版本：pmlr-v306-feng26i

所读正文署名顺序：Tao Feng; Tianyang Luo; Jingjun Xu; Zhigang Hua; Yan Xie; Shuang Yang; Ge Liu; Jiaxuan You

正式元数据署名顺序：Tao Feng; Tianyang Luo; Jingjun Xu; Zhigang Hua; Yan Xie; Shuang Yang; Ge Liu; Jiaxuan You

所读版本日期：未知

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

## Structurally Aligned Subtask-Level Memory for Software Engineering Agents

[Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

作者：Kangning Shen; Jingyuan Zhang; Chenxi Sun; Wencong Zeng; Yang Yue

出处：ICML 2026

所读版本：pmlr-v306-shen26ad

所读正文署名顺序：Kangning Shen; Jingyuan Zhang; Chenxi Sun; Wencong Zeng; Yang Yue

正式元数据署名顺序：Kangning Shen; Jingyuan Zhang; Chenxi Sun; Wencong Zeng; Yang Yue

所读版本日期：未知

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

## Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Paper](https://neurips.cc/virtual/2026/poster/152449) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

作者：Sikuan Yan; Ahmed Bahloul; Ercong Nie; Susanna Schwarzmann; Riccardo Trivisonno; Volker Tresp; Yunpu Ma

出处：NeurIPS 2026

所读版本：2605.21768v1

所读正文署名顺序：Sikuan Yan; Ahmed Bahloul; Ercong Nie; Susanna Schwarzmann; Riccardo Trivisonno; Volker Tresp; Yunpu Ma

正式元数据署名顺序：Sikuan Yan; Ahmed Bahloul; Ercong Nie; Susanna Schwarzmann; Riccardo Trivisonno; Volker Tresp; Yunpu Ma

所读版本日期：2026-05-20

代码固定版本：352896d2260da4e14ae771541e630209486f6777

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

## MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs

[Paper](https://neurips.cc/virtual/2026/poster/150998) · [PDF](https://arxiv.org/pdf/2605.10064) · [Code](https://github.com/RuiyiYang01/mage-alg)

作者：Ruiyi Yang; Zechen Li; Hao Xue; Imran Razzak; Flora D. Salim

出处：NeurIPS 2026

所读版本：2605.10064v4

所读正文署名顺序：Ruiyi Yang; Zechen Li; Hao Xue; Imran Razzak; Flora D. Salim

正式元数据署名顺序：Ruiyi Yang; Zechen Li; Hao Xue; Imran Razzak; Flora Salim

所读版本日期：2026-12-03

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

## PACE: Two-Timescale Self-Evolution for Small Language Model Agents

[Paper](https://neurips.cc/virtual/2026/poster/149670) · [PDF](https://arxiv.org/pdf/2605.23019)

作者：Chen Ling; Pei Chen; Albert Guan; Jiaming Qu; Shayan Ali Akbar; Madhu Gopinathan; Erwin Cornejo

出处：NeurIPS 2026

所读版本：2605.23019v1

所读正文署名顺序：Chen Ling; Pei Chen; Albert Guan; Jiaming Qu; Shayan Ali Akbar; Madhu Gopinathan; Erwin Cornejo

正式元数据署名顺序：Chen Ling; Pei Chen; Xiangchen Guan; Jiaming Qu; Shayan Ali Akbar; Madhu Gopinathan; Erwin Cornejo

所读版本日期：2026-05-21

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

## SkillOpt: Executive Strategy for Self-Evolving Agent Skills

[Paper](https://neurips.cc/virtual/2026/poster/151264) · [PDF](https://arxiv.org/pdf/2605.23904) · [Code](https://aka.ms/SkillOpt)

作者：Yifan Yang; Ziyang Gong; Weiquan Huang; Qihao Yang; Ziwei Zhou; Zisu Huang; Yan Li; Xuemei Gao; Qi Dai; Bei Liu; Kai Qiu; Yuqing Yang; Dongdong Chen; Xue Yang; Chong Luo

出处：NeurIPS 2026

所读版本：2605.23904v2

所读正文署名顺序：Yifan Yang; Ziyang Gong; Weiquan Huang; Qihao Yang; Ziwei Zhou; Zisu Huang; Yan Li; Xuemei Gao; Qi Dai; Bei Liu; Kai Qiu; Yuqing Yang; Dongdong Chen; Xue Yang; Chong Luo

正式元数据署名顺序：Yifan Yang; Ziyang Gong; weiquan Huang; Qihao Yang; Ziwei Zhou; Zisu Huang; Yan Li; Xuemei Gao; Qi Dai; Bei Liu; Kai Qiu; Yuqing Yang; Dongdong Chen; Xue Yang; Chong Luo

所读版本日期：2026-05-25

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

## SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications

[Paper](https://neurips.cc/virtual/2026/poster/148372) · [PDF](https://arxiv.org/pdf/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)

作者：Yutong Cheng; Haifeng Chen; Peng Gao; Wei Cheng

出处：NeurIPS 2026

所读版本：2610.15708v1

所读正文署名顺序：Yutong Cheng; Haifeng Chen; Peng Gao; Wei Cheng

正式元数据署名顺序：YUTONG CHENG; Haifeng Chen; Peng Gao; Wei Cheng

所读版本日期：2026-10-11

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

## Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis

[Paper](https://proceedings.mlr.press/v306/jiao26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)

作者：Zhengbo Jiao; Shaobo Wang; Zifan Zhang; Xuan Ren; Wei Wang; Bing Zhao; Hu Wei; Linfeng Zhang

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-jiao26f

所读正文署名顺序：Zhengbo Jiao; Shaobo Wang; Zifan Zhang; Xuan Ren; Wei Wang; Bing Zhao; Hu Wei; Linfeng Zhang

正式元数据署名顺序：Zhengbo Jiao; Shaobo Wang; Zifan Zhang; Xuan Ren; Wei Wang; Bing Zhao; Hu Wei; Linfeng Zhang

所读版本日期：未知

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

## Generalizable Heuristic Generation Through LLMs with Meta-Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf) · [Code](https://github.com/yiding-s/MoH)

作者：Yiding Shi; Jianan Zhou; Wen Song; Jieyi Bi; Yaoxin Wu; Zhiguang Cao; Jie Zhang

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-c1e67cde895c3c91edb43569ad0df260

所读正文署名顺序：Yiding Shi; Jianan Zhou; Wen Song; Jieyi Bi; Yaoxin Wu; Zhiguang Cao; Jie Zhang

正式元数据署名顺序：Yiding Shi; Jianan Zhou; Wen Song; Jieyi Bi; Yaoxin Wu; Zhiguang Cao; Jie Zhang

所读版本日期：未知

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

## Learning to Share: Selective Memory for Efficient Parallel Agentic Systems

[Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf) · [Project](https://joefioresi718.github.io/LTS_webpage/)

作者：Joseph Fioresi; Parth Parag Kulkarni; Ashmal Vayani; Song Wang; Mubarak Shah

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-fioresi26a

所读正文署名顺序：Joseph Fioresi; Parth Parag Kulkarni; Ashmal Vayani; Song Wang; Mubarak Shah

正式元数据署名顺序：Joseph Fioresi; Parth Parag Kulkarni; Ashmal Vayani; Song Wang; Mubarak Shah

所读版本日期：未知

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

## One-Way Policy Optimization for Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/yang26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)

作者：Shuo Yang; Jinda Lu; Kexin Huang; Chiyu Ma; Shaohang Wei; Yuyang Liu; Guoyin Wang; Jingren Zhou; Li Yuan

出处：ICML 2026

所读版本：ICML 2026 official publisher main PDF, pmlr-v306-yang26ay

所读正文署名顺序：Shuo Yang; Jinda Lu; Kexin Huang; Chiyu Ma; Shaohang Wei; Yuyang Liu; Guoyin Wang; Jingren Zhou; Li Yuan

正式元数据署名顺序：Shuo Yang; Jinda Lu; Kexin Huang; Chiyu Ma; Shaohang Wei; Yuyang Liu; Guoyin Wang; Jingren Zhou; Li Yuan

所读版本日期：未知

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

所读正文署名顺序：Qihuang Zhong; Liang Ding; Juhua Liu; Bo Du; Leszek Rutkowski; Dacheng Tao

正式元数据署名顺序：Qihuang Zhong; Liang Ding; Juhua Liu; Bo Du; Leszek Rutkowski; Dacheng Tao

所读版本日期：未知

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

## Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf) · [Code](https://github.com/epsilog/SISL)

作者：Sanghyeon Lee; Sangjun Bae; Yisak Park; Seungyul Han

出处：ICLR 2026

所读版本：ICLR 2026 official publisher main PDF, iclr-2026-b03289925195cbdb80970003cd1c168a

所读正文署名顺序：Sanghyeon Lee; Sangjun Bae; Yisak Park; Seungyul Han

正式元数据署名顺序：Seungyul Han; Sanghyeon Lee; Sangjun Bae; Yisak Park

所读版本日期：未知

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

