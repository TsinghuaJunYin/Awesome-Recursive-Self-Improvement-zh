[返回论文目录](../README.md)

# 评价权限与接受规则

[专题主页](../README.md) · [评价比较](verification-comparison.md) · [方法证据](paper-notes.md)

“验证器不变”“没有标签”“通过门控”和“独立终评”分别描述不同条件。下表按对应版本的实际权限解释，不构成统一可靠性排名。评价器可能固定但被反复查询，验证器也可能可变但由受保护参考集约束。

| 工作与版本 | 修改和可见信息 | 什么决定继承/保留 | 独立评价与边界 |
| --- | --- | --- | --- |
| [STOP v3](https://arxiv.org/abs/2310.02304v3)，§4—5 | 改调用固定模型的代码优化器，收到下游聚合meta-utility | 下游程序效用指导候选选择 | 20元训练/50测试LPN及五新任务；选中改进器迁移不等所有后代平均 |
| [Hyperagents v2](https://arxiv.org/abs/2603.19461v2)，§3—5/附录D | 任务与meta代码可写，主父选择/档案规则固定 | 分阶段评价与档案；验证挑选任务agent | 五搜索运行，元组件迁移另有重置；未将80轮搜索集得分冒充完整225题 |
| [Self-Harness v3](https://arxiv.org/abs/2606.09498v3)，§3.2/4 | 从held-in失败诊断，门控可看两集合分数 | held-in/held-out均不退且一方提升 | 反复使用的held-out也是选择器反馈，未见第三盲测 |
| [CISE v2](https://arxiv.org/abs/2610.02975v2)，§3—4 | 固定代理与历史奖励，适应性改假设及校准表示 | 整个预测区间落在可行域 | 实验/DFT事后真值仍有FP；定理校准前提不等任意适应性保证 |
| [AZR v3](https://arxiv.org/abs/2505.03335v3)，§3/4 | 共享策略提出/解答程序任务，执行器反馈 | 格式、代码任务有效性与可解难度奖励 | 外部代码/数学基准；zero仅排除人工RL题库/标签 |
| [R-Zero v4](https://arxiv.org/abs/2508.05004v4)，§2—4 | 双模型互供课程，十次回答多数伪标签 | 一致性/难度过滤与固定RL | 多数不是真值，独立基准见后期崩塌，表1/3不同终点分别引用 |
| [EvoRS v1](https://arxiv.org/abs/2609.12459v1)，§4—6 | 固定设计模型读取on-policy响应/奖励图轨迹 | 匹配响应回放、组内可区分等条件 | 外部三judge终评；共享偏差与额外设计费用仍在 |
| [EnvHarness v1](https://arxiv.org/abs/2608.19880v1)，§2—5 | 改环境接口，设计器看训练rollout | 新rollout检验包装有效性；课程供技能或RL | 底层原验证器不等复合任务语义不变；ALF权重RL的OOD下降 |
| [Self-Upgrading v2](https://arxiv.org/abs/2611.31117v2)，§3/4 | 可直接写开放权重，读训练和确认任务 | 夜间确认后留下一处秩一编辑 | 48配对执行种子非48独立编辑搜索；人类调整确认协议须注明 |
| [RSI-Env v1](https://arxiv.org/abs/2611.01736v1)，§3/4 | 模型、harness、研究状态可写；正式分数权限分设置 | Host仅验版本有效和可执行，不保证性能增益 | 目标增益及其他能力损失并存；保护Host不等统计改进门控 |
| [HarnessPro v2](https://arxiv.org/abs/2610.26770v2)，§3—5 | 从任务描述与初始轨迹生成测试，不用官方答案搜索 | 代理测试不低初始且非Pareto劣势 | 最终官方测试；执行费账不含完整优化/验证投入，部分模式更贵 |
| [HarnessMinusMinus v3](https://arxiv.org/abs/2610.32813v3)，§5.6/附录A/H | 人工八轮与工业自主提案分开；执行图守卫核收据 | 工业受保护验证拒绝两个提案，保留种子 | 负结果保留；同种子再次执行差异不等改进；守卫证书不保证语义正确 |
| [TRUST v1](https://arxiv.org/abs/2611.10787v1)，§3—7/附录G | 重复验证反馈可供下轮，当前轮预算须验证前分配 | e值过阈，容忍ε内损失；q管超损失接受比例 | 300终评只报告；β须覆盖条件重用偏差，ε不是0 |
| [UCoE v1](https://arxiv.org/abs/2610.17609v1)，§3/附录D.5 | 固定模型合成准则/修订；更大冻结模型参与发现，终judge不反馈 | 单修订按奖励差接受；验证器按最弱家族和来源分离对比门控 | 附D.5每检查点新来源；相对偏好不是正确率，在线状态与冻结产物转移分开 |
| [Double Ratchet v1](https://arxiv.org/abs/2610.11464v1)，§3—5 | 验证器可变，十项dev锚固定；验证器不见锁定锚 | 锚/validity门控与技能回滚；技能回滚访问锁定测试 | 不是从未触碰的第三测试；技能涨分不能认证验证器，外审提示事后改动需标明 |
| [SIA v2](https://arxiv.org/abs/2605.27276v2)，§5—8 | 固定反馈agent看同一验证器成绩并选择代码/LoRA | 最佳阶段对比，LawBench名义test提供RL奖励 | 不把913题当独立终评；未见同预算weight-only/随机切换的完整因果对照 |
| [MetaSkill-Evolve v1](https://arxiv.org/abs/2607.05297v1)，§3/4 | 可写任务/元技能，角色连线/日程固定 | 验证严格提升才可作父，失败节点仅检索灵感 | test独立但无多搜索方差；H扫与单层基线改变其他预算因素 |
| [Waiting for Gödel v1](https://arxiv.org/abs/2612.06167v1)，§3/4 | 初始/演化editor同target和外给历史/预算 | 演化按任务与editor优势选父，最终按后代分选editor | 最终交叉仍用验证任务，三次编辑非三次搜索；补起点信息可改变消融结论 |
| [RQGM v3](https://arxiv.org/abs/2606.26294v3)，§3—5/附录C/D/G | 多角色可改，固定锚或无锚分别设定，train可见/val选择/test不回馈 | epoch切换清旧效用统计并重评分；同分保留旧者 | 跨epoch最优仅在固定锚角色可比；grader点估计与真实独立质量分开 |
| [SCOPE v1](https://arxiv.org/abs/2605.31433v1)，§3—5/附录E/F | Challenger/Solver训练，初始self-judge冻结，外部文档落地 | 问题质量和难度过滤、长度惩罚；三轮角色训练 | 冻结同族judge非独立真值；最终轮不必每项最优，无独立训练方差 |
| [SIM v2](https://arxiv.org/abs/2611.18856v2)，§3/4/附录C | 固定优化流程继承源任务经验，同harness做记忆对照 | 候选反馈更新经验；后续任务相同搜索日程 | 编码十源run配对可重复，其他域不能借该区间；记忆token另计 |
| [EvoPathBench v1](https://arxiv.org/abs/2609.24663v1)，§3/4/附录B/C | mem/skills/rules可写，独立探针只读不供更新器 | 六冻结产物检查点，baseline与state-off控制 | 半合成流；平均收益不消除路径损失，规则反转需多重校正 |
| [SEAGym v1](https://arxiv.org/abs/2606.17546v1)，§3/4/附录B—D | 80train、35val、55ID、80OOD；更新器原生不读val | 框架不执行接受/回滚；报告可选最佳val检查点 | val非从未看过的终评；训练坍塌/跨后端负迁移同报，单轨迹非方差 |
| [OMCE v1](https://arxiv.org/abs/2611.01747v1)，§3/4/附录G/H | 固定LLM，bandit选记忆动作，任务后含失败也写入 | 当前动作反馈学习；无容量/淘汰上限，最多四尝试 | OSR与CSR分开；同记忆换路由、冻结控制器有边界，费用排除评测judge |
| [VCE COLM终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html)，§3/4及附B/C | prompt/solution同模型训练，反思看正确答案；终评不以答案选解 | 固定RL奖励/KL，无独立能力接受/回滚 | 自生成非无标签；固定base换提示可诊断提示能力，推理采样非训练重复 |
| [COEVO v1](https://arxiv.org/abs/2609.33398v1)，§3/附A.4/C | 五步权重RL后冻checkpoint，候选与原提示都在最新训练批重测 | 八提示候选按方向最佳，接口/奖励不改 | 历史均值混策略版本；非独立验证，dev选checkpoint与test分开 |
| [ScienceBuddy v1](https://arxiv.org/abs/2609.17523v1)，§4/7 | 模拟器见私有verdict给受限回复，解释器不见答案；编辑器看公开trace/摘要 | 三cycle独立val选harness；单独固定模型案例adapt选/val只报告 | 诊断三值不代RL trajectory reward；源码3步/30RL不同论文10步/20RL |
| [EvoSkillBank终稿](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html)，§3—5/附B | 初库GPT4o后Qwen演化；同基准heldout query子集重复验更新 | 提升或容忍内退化接受，否则回滚 | 容忍/样本数不明，无明确独立第三终评；15轮趋稳非无限成长 |
| [SEPM v1](https://arxiv.org/abs/2610.14515v1)，§4/附B.5/C | 同gpt5-mini管理/执行/judge；空库后按任务序列持续更新 | 所有记录trial含失败，净效用非负且多个门控；最低1trial | 因果置信/风险为供给分数，连续流单seed非冻结外推；当前README另版本 |
| [多任务自改harness v3](https://arxiv.org/abs/2609.38372v3)，§3/4/附F/G/L | 五域train提供完整运行记录，heldout不演化；阶段二Claw变训练域 | 只做范围/行数/mock运行工程检查，失败修复；无能力门控 | 旧锚覆盖不足会遗忘；任务bootstrap与独立进化run分列，全研究费含评价 |
| [EvoX](https://arxiv.org/abs/2602.23413)，§3—5/附B | 策略见历史分数/种群描述，GPT5元生成固定；100次含策略及重试 | 功能合法门，不是独立质量验收 | 条件化有负例；三独立搜索run，平均美元不支持全任务三倍节约 |
| [CoEvoBench](https://arxiv.org/abs/2611.27116v1)，§3—5/附10—19 | selection仅聚合，test最后；22/75确认越权 | 主协议违规训练重置权重保harness，严格全重置另报 | 不能称全洁净；$100教师额度另加研究者API与GPU |
| [MetaClaw](https://arxiv.org/abs/2603.17187v1)，§3—4/算法1 | 支持失败出技能，后续当前代际成功query可训练 | 换代清空旧buffer，无独立无害门 | 多版本正文歧义按算法分列；934模拟题非自然用户封存测试 |
| [SkillRL](https://arxiv.org/abs/2602.08234v2)，§3—4/附D | o3出技能、验证失败扩库；同策略教师另消融 | 固定技能/GRPO更新，验证非封存终评 | 弱基模教师贡献大；复用既有阅读不算新首次精读 |
| [CoEvolve](https://arxiv.org/abs/2610.33539v1)，§3—4/附E/F | 同前缀删角色后续跑，训练与终评骨干不同 | 四技能候选下一轮延迟使用后晋升 | 非独立统计门，整体后缀干预与反事实额外费分列 |
| [PSN](https://arxiv.org/abs/2601.03509)，§3—4/附L—P | 失败trace修补/旧任务回归，LLM权重固定 | 重构预检，最近三任务下降超20%回滚 | 局部容忍非保全旧任务；健康量仅诊断，知识勘误需单独归因 |
| [SELFWRITE](https://arxiv.org/abs/2611.29513v1)，§3—5/附B | 可读screen/train金标，gate只见旧统计/ID，test不回流 | 每代八候选选最高严格正paired gain，rank/norm限 | CI不参与通过阈值，反复门控未做多重校正；无冻结编辑器对照 |
| [LSE](https://arxiv.org/abs/2603.18620v1)，§3—4/附A | 每域50题D×8生成反复用UCB，报25轮最高 | 固定树搜索回溯，不是独立第三终评验收 | 编辑器可学习不等部署时自改；200数据生成run不同最终训练seed |
| [Metaⁿ](https://arxiv.org/abs/2608.24735v2)，§2—3/附C/G | 固定Ω看跨题旧trace/层代码；archive按题取最好 | 工程检查、patience；冻结旧trace使consolidation单调 | 保存历史best不保新任务无退化；ARCdev、AE不同题池与seed例外分列 |
| [RSI-Opt](https://arxiv.org/abs/2610.32026v1)，§3—5/附A | 100/101演化，102/103选择，200—202终报；heldout直接误读排两策略 | syntax/接口门、run内异常回滚，无能力门 | archive摘要间接暴露未排；同机会不等全费，同seed新run不等新任务 |
| [HSP](https://arxiv.org/abs/2607.07993)，§3—4/附A | span暖启、Hotpot金答案别名/NER过滤，自动贴合成标签 | 规则gate与空泛惩罚，不是独立语义真值 | 人工质量只10题；同detector RL量未含生成与筛选全账，第三轮分域可退 |
可执行性检查针对接口有效；预测区间和统计检验依赖数据/适应性假设；独立最终测试针对特定分布泛化；元组件重置针对收益归因。以上条件可以互补，但不能用一个“verified”标签替代。
