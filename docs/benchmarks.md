[返回论文目录](../README.md)

# 数据、指标与预算

[专题主页](../README.md) · [持续演化与成本比较](transfer-cost-comparison.md)

| 工作 | 数据与统计单位 | 预算与解释 |
| --- | --- | --- |
| [R-Quest](https://arxiv.org/abs/2610.04299) | 7数学基准，AMC/AIME用mean@32，其余贪心；另3通用推理、2代码pass@1；两个基座。 | 每轮1万候选，9次有效性投票、K=8新颖性比较、10%初始化数据重放。 |
| [Dream-RSI](https://arxiv.org/abs/2609.14858) | 核优化、数学、Lasso、harness共9任务/4域；TB2.1每题两次执行。 | 每次离线比较当前策略与3个新版本；成本主口径为发现agent调用数。 |
| [RRSI](https://arxiv.org/abs/2609.24972) | 8基准/3域；Harvey LAB固定120 evolve、40 ID留出；另5个OOD基准。 | 相同候选预算与冻结策略；两次独立搜索，另有任务级配对bootstrap。 |
| [VERSE](https://arxiv.org/abs/2610.02616) | SWE-rebench训练110、验证50、ID测试108、时间/语言OOD107；avg@3为同一产物三次测试。 | 6轮、每轮3候选；Meta主机执行token550M→634M，21.6→38小时，非总算力相等。 |
| [AIDE²](https://arxiv.org/abs/2609.26457) | ALE10题×10seed，MLE22×3，FML18×3，Weather1×3；另38个kernel/上下文对测reward hacking。 | 内层预算覆盖模型token与执行成本；主轨迹外另两次完整搜索；点火对照每臂3seed/50步。 |
| [MASS](https://arxiv.org/abs/2610.12176) | 12合成研究题按9/3分，最终8题收集119轨迹、17.2M监督token；6个公开基准。 | 首轮6×H100约19小时仅SFT；processed监督token效率排除搜索、采样、验证等。 |
| [Gödel Forest](https://arxiv.org/abs/2609.36675) | RSIBench-Data六基准；目标Qwen3.5-35B-A3B-Base、LoRA SFT，固定外部rollout生成器。 | 全forest16小时/$500 Tinker上限；主SWE训练/推理费用239.67对181.70，不能称全面省成本。 |
| [Skill∞](https://arxiv.org/abs/2610.35434) | SkillsBench83题/8域；KernelBench3个level3任务，正确性加权速度比。 | 任务技能最多4候选；meta最多4候选、内层2；每技能8.74M输入/66.3k输出，meta开销摊销另加。 |
| [SPADE](https://arxiv.org/abs/2609.30063) | 字节级自然文本、图像、音频/音乐、DNA、Metamath和C代码，BPB；6类ICL任务，非LLM问答成功率。 | 上下文4096，固定训练上限34.36B token；自然数据热启动比较不计此前自博弈费用。 |
| [ReSAIL](https://arxiv.org/abs/2609.39306) | ALFWorld ID/OOD、TextCraft；4B/8B；三解码seed的均值/SD；AITZ仅单轮离线筛选实验。 | 文本3cycle×30更新；首轮ALF训练循环OEL4.33、完整5.32 GPU-hour，未含全部部署周期。 |
| [Evo-Harness](https://aclanthology.org/2026.emnlp-main.969/) | CL1899、终端89、SWE-Lite300、tau165、WebArena80；主表在线任务流，另有训练库跨模型转移。 | 默认batch16；通用技能最多5、每主题最多5；检索模型Sonnet4.5；未提供完整系统成本对照。 |
| [EVISKILL](https://arxiv.org/abs/2610.05030) | 训练/验证/测试分开；ALF134、App168、Science211测试；6个执行模型、4epoch。 | 每编辑最多3触发段；工作账本16临时编辑；局部回放步数减少66.18%不包含复制前缀/全部调用成本。 |
| [SE-GoS](https://arxiv.org/abs/2609.08228) | SkillsBench87×2尝试；50/37留出；ALF valid_seen140×2；局部单元测试比例奖励非上游全通过二值成功。 | 复用已有轨迹、更新后再评；报告每attempt输入token/agent时间，非全维护费用；基础设施失败排除分母。 |
| [RSI-Master](https://arxiv.org/abs/2609.35561) | Qwen3-4B与35B-A3B；七任务宏平均，另任务专属跨域训练；hacking为提交中违规比例。 | 每研究run12小时；4B一H100、35B八H20，外部API限速2M token/分钟；同墙钟不等同总费用。 |
| [MESH-Harness](https://arxiv.org/abs/2610.05300) | 三文本集宏平均、数学实例池化pass@1、LCB cap8解题率、ScienceWorld平均进度；冻结产物三测试run。 | 每槽10候选、共40完整评价；每5评价刷新两槽；测试专属成本另报，现成harness续改额外20不混主对照。 |
| [ScholarEvolve](https://arxiv.org/abs/2609.40169) | App经验90/验证57/测试Normal168+Challenge417；Telecom经验250/验证74/测试40；TGC/SGC及pass^k。 | 相同分配rollout预算；论文获取/读文献/实现费用未完整对等。三窗口固定基座和历史，不是实时部署长年验证。 |
| [EvolveMAS](https://arxiv.org/abs/2610.34450) | BBH、HumanEval、SOTOPIA、Deliberation及Werewolf；异构团队；Deliberation消融每格一次50会话。 | 每agent额外MemoryAgent调用；上下文占用与单回合费用分析不能代替所有基线同总预算控制。 |
| [Inherit-MAS](https://arxiv.org/abs/2610.02396) | WorkBench130任务、Hotpot300题；同官方最终状态/joint F1；无效尝试和失败留分母。 | 初始+4候选；复用省worker token29.1%/34.6%，总token仅省5.3%/18.1%；跨方法检索预算不同。 |
| [MixUA](https://arxiv.org/abs/2611.10439) | CrossLearnBench：5合成用户×7harness，171尝试/轮×3、3运行；随机8轮两种子，另20题/140尝试留出。 | 40k设置上下文61.4k字符，留出费用81美元；空库45美元；预算是字符非token。 |
| [SelfSearch](https://arxiv.org/abs/2609.37968) | SWE120、Multilingual60、Terminal89；比较有评估搜索时SWE去10开发题后为110。 | 10代、2谱系；GPT两谱系搜索6.52美元、DeepSeek4.03；部署表成本排除搜索。 |
| [Harness²](https://arxiv.org/abs/2610.14224) | WorkBuddy三域宏平均、JobBench分数、LAB逐criterion Partial；3次打乱顺序运行。 | 主k1、扩展k5；全提交前token含改进及执行；#Steps只衡量执行步数，不能代替总费用。 |
| [MILO](https://arxiv.org/abs/2609.38349) | Terminal2.1、PaperBench-CodeDev、DeepSWE，另Frontier无搜索迁移；task聚类CI与PaperBench跨run SE分开。 | 同三expert seeds和72小时上限，远程模型调用；同墙钟不等同调用数/总费用；离线部署费用另测。 |
| [Recursia](https://arxiv.org/abs/2610.24464) | LIBERO90源端，Pro-Long10任务×2轴×50状态；物理3目标×10，人工判成功；源端诊断可用模拟器真值。 | 物理每trial最多20代码块；源生成/拒绝候选和目标推理分记；不同迭代门槛可变，同次候选比较门槛固定。 |
| [RSI-Forge](https://arxiv.org/abs/2610.09426) | 10800筛文，2117合格中实际尝试213→接受180；120环境×4模型×3session，按环境bootstrap。 | 环境构建中位170M token，多数输入缓存；解题每session≤60分钟，环境内候选计算预算另计。 |
| [EvoTeam](https://arxiv.org/abs/2610.39813) | GAIA、LoCoBench两轨、LOCA、BeyondSWE两轨；混合演化116题、冻结后838留出；avg@3是每题三次执行。 | 同题上限GAIA900秒/2.40美元，LOCA3200秒/12美元；图示每题费用不能直接当含全部演化费用的总成本。 |
| [AGORA](https://arxiv.org/abs/2610.19799) | GAIA17/20/40、LoCoBench80/20/99、OfficeQA51/20/62为训练/验证/测试；三次测试报告均值±SD。 | 每会话900秒、团队100消息/单人50；每agent50步。每条件仅一次演化，SD只反映固定产物重复评价。 |
| [FinEvo](https://arxiv.org/abs/2611.28239) | 11非公开源工作簿形成110任务，按源×类型留出为88训练/22开发；外部297任务含训练未见模板填充97题。 | 八次同步GRPO式更新，每次32题×8轨迹；构建每call3600秒、评估1800秒；累计上下文不是单次输入窗口。 |
| [Search-RSI](https://arxiv.org/abs/2611.27780) | Qwen3.5-9B/27B；12k初始题，十轮各加1240；固定独立评价索引；六基准平均与独立世界EM分列。 | 16 H20、200 RL步、group8；9B总GPU时1.27倍，155.6k额外探测、52.9k提示重试；延迟38→47秒。 |
| [RoboEvo²](https://arxiv.org/abs/2611.34675) | LIBERO-PRO800留出episode；RoboTwin50任务×100种子；初始2500人工示范+5000自动轨迹。真实机器人4任务各10试。 | LIBERO每轮coding API430.63→98.92美元，属分轮开销，不含总策略训练/全部搜索。三修复路线与神经学习费用须合计。 |
| [MetaShare](https://arxiv.org/abs/2610.21887) | 五域各自指标；五次运行中位/95%bootstrap区间。Polyglot没有独立测试拆分；财务225标签按客户8/2/5拆分，测试仅5客户75判断。 | 到选中checkpoint总token：论文52M对83M，Polyglot163M对135M，IMO213M对88M；代数更少并不普遍省token。 |
| [Gödel Machines](https://arxiv.org/abs/cs/0309048) | 理论论文；无经验基准、成功率、种子或训练集，不能填入现代系统的性能排行榜。 | 效用可包含计算、存储与寿命；O阶最优及常数改进以可证明为前提，未报告实测运行费用。 |
| [STaR](https://arxiv.org/abs/2203.14465) | 加法、CommonsenseQA9741训练题、GSM8K；CQA为开发集，GSM8K为测试集；正确最终答案不等忠实推理。 | 单TPU-v3节点；首轮40步、逐轮增20%；GSM无合理化36轮再加10轮合理化，后期限制每轮7912步。未给统一美元总成本。 |
| [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) | SWE Verified分阶段10+50及追加140题；搜索/报告集合重叠。Polyglot三次搜索均40.7±2.3为另行稳定性报告，非完整集30.7的置信区间。 | SWE单运行约两周/2.2万美元，两基线各约1万美元；同80轮并非同总成本。后代推理费用通常高于初始agent。 |
| [Reflexion](https://arxiv.org/abs/2303.11366) | ALFWorld134环境、Hotpot100题及编程基准；ALFWorld/Hotpot为同题重试，编程pass@1是内部自测后一次隐藏测试提交。 | ALFWorld最多12次尝试、30步触发反思；编程最多6个自生成测试。多轮生成/反思费用需计入，最终pass@1不等单次模型采样预算。 |
| [Voyager](https://arxiv.org/abs/2305.16291) | Minecraft高层Mineflayer API，三次探索运行；新世界清空物品后四个未见目标，各三次/最多50提示轮。不是像素到动作基准。 | 探索上限160提示轮，每目标最多4轮代码生成；用GPT-4/GPT-3.5及向量嵌入。API费用显著，提示轮数不是总token/美元费用。 |
| [Meta-Harness](https://arxiv.org/abs/2603.28052) | 分类三域搜索/留出与九OOD；数学250搜索题、200未见题×3样本，五模型中四个未参与搜索；Terminal89题同时用于搜索与最终报告。 | 分类20轮×2候选；数学40轮109候选；程序搜索匹配评价次数，不保证总token/诊断费用相等。上下文下降不等总搜索成本下降。 |
| [AutoHarness](https://arxiv.org/abs/2603.03329) | 排除9个自由对话游戏；合法性测试每游戏10随机种子×最多1000步；对战32游戏子集另测。有限rollout100%不等所有状态保证。 | 每次训练10并行环境/最多1000步，采最多5失败供refiner；纯代码策略最多256轮。最终GPT-5.2-High只5次/游戏，代码策略20次。 |
| [RHI](https://arxiv.org/abs/2607.15524) | 三个领域共30合成科研任务，来自职位描述；LLM评任务交付物，必要时对称截断；两/六评价配置与三评估种子，不等独立优化运行。 | 缓存上一输出，局部每轮1新执行+1比较；此Θ(1)是调用计数假设。图示归一费用为推理资源，不是全部优化器/评价总费用。 |
| [HELIX](https://arxiv.org/abs/2608.13951) | LCB来源前100个符合条件AtCoder任务，仅公共测试；6500单次slots。后续三成员10次/题，SWE55题五成员各2次，协议不可混排。 | 固定MiniMax-M2.7-highspeed但非确定性；SWE最多200步，550slots；组合/多次搜索成本与单harness部署成本分列，未给统一美元总成本。 |
| [GroundedRSI](https://arxiv.org/abs/2611.39595) | MuJoCo训练/验证/元验证各24题同六技能序列；评价/最终各33题为11其他序列，各3重复；元层每方法3独立内run。 | 每任务14模型请求，单请求可含多工具调用；20请求另报。请求减少不等墙钟减少，平均52秒对52/56秒；计量单位须分开。 |
| [Hyperagents](https://arxiv.org/abs/2603.19461) | 各方法五次独立搜索，报告中位数/1000次bootstrap 95%区间；元迁移后冻结meta-agent再生成50个任务agent。迁移源按折扣后代增长挑选，非随机检查点。 | Polyglot80轮；论文评审/机器人100轮。100轮约33M自修改token不含评价；加每轮约0.506M评价后合计约83.6M，不能只报自修改成本。 |
| [Self-Harness](https://arxiv.org/abs/2606.09498) | Terminal从89筛64题，排除不稳网络/多模态任务；SWE100题67训练33留出；AppWorld180题90/90。论文称held-out的集合反复参与门控，非独立最终盲测。 | 每候选最多两次尝试；SWE每题3600秒/120工具调用，AppWorld50轮；未统一报告全部提案、拒绝候选、门控与部署的总美元成本。 |
| [EvoRS](https://arxiv.org/abs/2609.12459) | 944条合成写作指令和5000条角色扮演查询；最终三个外部judge平均。HR/CFR是作者定义的奖励投机与覆盖失败审计，不能视为所有偏差真值。 | Qwen3-4B策略，Qwen3.5-27B奖励，GPT-5.4设计；120步×32提示×4响应，8 A800约24小时/192 GPU小时，离线judge审计另计。写作每步含设计平均801.5秒，对RLAIF511.3秒。 |
| [CISE](https://arxiv.org/abs/2610.02975) | GB1事后实验适应度与材料事后DFT核验；生成次数含无效与重复。表2三任务真阳性合计248，正文概述255，保留表格分项，不强行合并。 | GB1每法400、材料每任务200原始生成；校准、代理预测与后验DFT另有费用，等候选次数不等统一总美元/计算预算。 |
| [CLR-Bench](https://arxiv.org/abs/2610.40758) | 10域20链，每链四层共80规则槽；每层最多三次练习。五单元测试含k个单项规则与5−k个干净单元，另报纯单元统计避免混合比例错觉。每链每条件一次运行。 | 六种方法与冻结/原始历史参考；每层固定最多三次练习更新。20链均值不是20个独立优化种子，链条探针认证成本也不等部署费用。 |
| [EnvHarness](https://arxiv.org/abs/2608.19880) | ALF训练100；SWE训练100 Lite、测试407非Lite Verified；Office50/172；Spreadsheet训练100、测试299题897实例。外部技能学习与Qwen3-8B GRPO分别报告。 | 构造读5条rollout，每修订再验证5条、最多5修订；300环境按六批50动态构造，技能累积47.67→54.79%。最终更少执行步不包含环境构造、拒绝及训练费用。 |
| [Prime Agent](https://arxiv.org/abs/2608.23552) | ARC等横向高分含外部参考与本地重跑差异，不能当同预算harness因果提升。Factorio633个深度1子agent、149波、最多7并行，主要为浅层广度。 | Factorio单次约23.4M输出token/七天；需计主agent、子agent、持久状态与失败调用。墙钟和token预算不等，更多实验次数不自动转化更好最终产物。 |
| [STOP](https://arxiv.org/abs/2310.02304) | 10bit LPN，20元训练实例、50独立测试实例；同问题五副本缓和随机性。迁移成绩来自选中的改进器，不是所有后代均值。 | 模型/utility调用设上限，元效用会嵌套多个下游评价；应计全层搜索和效用调用，不能只报最终解码费用。该项不据未统一换算的数字构造美元比较。 |
| [Absolute Zero Reasoner](https://arxiv.org/abs/2505.03335) | 三代码基准HumanEval+/MBPP+/LCB及六数学集，贪心解码；基础模型已有预训练。无人工RL任务/标签不等从零预训练、没有环境先验或没有模型生成种子。 | 批量64×六角色/任务组合，学习率1e-6；主7B及3B/14B/Llama8B扩展。生成种子缓冲、执行校验、提案与解答训练都应计入，未将单项训练数字冒充统一总成本。 |
| [R-Zero](https://arxiv.org/abs/2508.05004) | Qwen3-4/8B与Llama系OctoThinker；多数标签不是独立真值。表3消融全系统49.07与表1的49.93口径不同，正文8B概述亦与表1不同，不拼成单条曲线。 | 十次回答估一致性，筛3—7次多数命中，8000题池/轮；表列45训练步并按15步检查。挑战器、采样过滤、solver训练均纳成本，不能只计solver步数。 |
| [Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117) | 3553训练任务含300确认保留；固定留出任务×48配对新种子。48种子不是48次独立发现权重编辑；四夜仅一次编辑保留，4B/9B单夜无保留。 | 每夜至多20轮forward，可使用最多256确认任务；约60交互轮/40程序，单GPU数小时。行动每步512 token/最多50步。夜间搜索与最终行动节省分列。 |
| [RSI-Env](https://arxiv.org/abs/2611.01736) | Qwen3.8-27B初始；198 GPQA、30 AIME26、SimpleQA500子集avg@3；Terminal89用pass@3，括号为三次全过比例，不能互换。每目标设置仅少数单条优化轨迹。 | 每设置10轮×3小时=30小时分配上限；实际Self24.9—28.95小时、Sol1.19—1.27、Astra3.91—6.97，等分配并非等实际投入。仅两个Self轨迹发生模型权重更新。 |
| [HSI](https://arxiv.org/abs/2608.08466) | BALROG五环境Setup A为同任务重采样种子；Baba各子域20%留出，Advanced三题排除。测试表SD跨任务，不是多次独立演化方差，初始基线另三运行。 | 五外轮，每轮至多80 ReAct步；执行thinking-off、改进/元改进thinking-on。LCB用均值减0.5标准差/√n，搜索常n=1，不是可靠统计置信保证。 |
| [HarnessMinusMinus](https://arxiv.org/abs/2610.32813) | 附录A八轮32题训练序列明确不是自主优化器；人类据训练反馈修改提示/定位。附录H为32训练/32验证/96测试场景，三次执行；最终差异区间含0。 | 整episode输入/输出及缓存token包含作者图生成、选择、失败、回退；离线研究/优化/验证成本另账。执行省token不能单独证明搜索后净省成本。 |
| [HarnessPro](https://arxiv.org/abs/2610.26770) | DPP取10训练任务，其他划验证/最终测试；Terminal测试59、SWE Pro100、ProgramBench100。Terminal/SWE三执行运行、Program两次，不默认等独立元优化运行。 | 每epoch每训练题三rollout，Terminal/SWE三epoch、Program四；至少生成测试、候选、验证和部署四类费用。报告模型价加权执行费用及不含评分延迟，不是全部搜索总账。 |
| [TRUST](https://arxiv.org/abs/2611.10787) | HotpotQA/DROP/APPS×两模型，五种子，30外轮；20初始题、200验证池每轮最多40、300终评题。经验FER0包含平局，理论FERε只管超容忍损失，分母均为已接受更新。 | 每轮三提案先用20旧题筛选；验证即使提前过阈仍收集40题供后续公平反馈。单次solver调用，分配器最多4096输出token；早停不等本实验节省全部验证开销。 |
| [SelfImprove-Bench](https://arxiv.org/abs/2611.02797) | 六游戏、探索/规划/推理三类；ACE/AHE/HyperAgents，GPT-5.6 Sol/Opus5.5和运行harness设置分开。HCI为相对可提升空间指标，可超过100%，不是成功率。 | 每个非回放执行后才触发修改，候选在该held-in实例上验证，回放不触发修改；逐配置轨迹预算不等统一总美元。未据18方法/任务对假定18独立随机搜索种子。 |
| [ELITE](https://arxiv.org/abs/2611.21056) | 60题Pro，另两基准子集冻结转移；后代与探索者曲线为事后评价，不供演化。一次轨迹五接受中两次任务回退，合法性门控不保证能力增加。 | 10代、每代7探索、最多7并行，DeepSeek约4.90小时/8美元；DGM43.15小时、HGM15.66小时但并发与停止预算不同。事后额外评测成本不计这笔演化账，零候选任务评估不等零总成本。 |
| [OPT-Zero](https://arxiv.org/abs/2609.34205) | 清洗六测试集共1492题，最大EasyLP545、IndOR仅42；Pass@1为程序输出目标值在5%相对容差内，不保证所有约束/自然语言语义等价。训练目标值容差1%，不同于终评5%。 | 15轮，每轮64提案提示/64solver样本、每提示8响应，缓冲512；4 H100约73小时/292分配GPU小时，含生成及预评分；分项71.4小时与总账差约1.6另列。 |
| [RingMoClaw](https://arxiv.org/abs/2609.00814) | FAIR1M/NWPU-RESISC45/iSAID/LEVIR-CD四任务，分类6300/12600/12600、变化检测445/64/128；检测主轨迹选最好一次，不给其当三次均值/置信区间。 | 双RTX4090；检测28候选/7轮、12.14 GPU小时/10.61墙钟小时，输入0.72M、输出0.38M。AutoResearch20候选/20轮、26.90 GPU小时；CSTCloud调用未收费不等无模型计算成本。 |
| [UCoE](https://arxiv.org/abs/2610.17609) | 在线prequential：先交付当前回应再写经验，不是冻结记忆新任务终评。固定Qwen3.6-35BA3B作验证/合成/诊断，最终Qwen397B双顺序judge；对比发现还用更大冻结模型。 | 每题至多一次修订，记忆容量12/取2，128/256后检查点；8B每题标价0.0142美元，较简单基线0.0050—0.0063更贵2.2—2.8倍，终评费排除。 |
| [Double Ratchet](https://arxiv.org/abs/2610.11464) | MBPP60/10/40、Spider59/10/40、报告73/10/48，三种子同一批锁定题；先筛掉基座五次全过题。验证器不见锁定锚，技能循环却用该集合回滚，非从未触碰的第三终评。 | 技能100轮，验证器15/8/5/2分阶段；各模型角色Claude Opus4.7，外部4.8最终审计。匹配技能轮次不含验证器合成/审计额外投入，未给统一总费用。 |
| [Learnable Information Gain](https://arxiv.org/abs/2603.02218) | 采用AZR演绎/归纳/溯因代码题；生成器Qwen2.5 7/14B与Qwen3 4B，observer0.5—14B。10%随机验证、取MDL最小epoch的prequential与最终损失差，不是新统一能力分数。 | LoRA r16/α32、学习率1e-4、序列2048、最多20epoch/五epoch无MDL改善早停；自博弈用AZR配置。外部检索和容量扩张是方向，未计完整系统GPU/美元账。 |
| [SAGE](https://arxiv.org/abs/2603.15255) | 500人工种子来自MATH/GSM8K/HumanEval/MBPP；同数据族ID及LCB/AIME/Olympiad OOD分列，greedy pass@1。总体O Avg为九基准等权均值，不是代码与数学两组均值再等权；局部赢家不等所有基准改善。 | 200训练步、batch128、LoRA r128、最长提示/响应各8192；AZR/MAE各200步是步数匹配，不保证四角色总采样/反馈成本相同。未报告独立训练种子方差/统一总GPU小时。 |
| [SIA](https://arxiv.org/abs/2605.27276) | LawBench5332训练/913名义test，但正文明确生成脚本对该test split产生RL奖励；应视为优化反馈，不是独立终评。TriMul固定输入形状，MAGIC同pancreas数据，不构成未见分布泛化。 | 任务gpt-oss-120B、Meta/Feedback为Sonnet4.6，LoRA r32/lr4e-5；三域样本、调用与训练总费用未统一，harness后再训练投入更多，不是同预算单旋钮对照。 |
| [Modular Gated Harnesses](https://arxiv.org/abs/2611.22299) | SWE Lite选60 Python题：sympy12开发/8验证/20IDtest、django20跨库test；142行弱种子，12turn。小子集一次候选轨迹，未报告多次独立搜索的误差条。 | 外部Gemini4 Carbon优化、timeout可回退Argon；任务Gemini3.8 Flash，冻结转移Argon。100搜索rollout的token回本少于100部署任务为特定账口径，非全API美元/墙钟。 |
| [SEIF](https://arxiv.org/abs/2605.07465) | 5120人工来源种子，五骨干1.5—14B、六指令基准与一般能力集；AIME avg@30单列，不能合并greedy单次准确率。软约束judge的共识不等独立真值。 | 三轮Instructor13/13/13步、Follower39/13/13，batch96/rollout384×n5，训练8 H200+服务4 H200；多角色评分/过滤调用均需计，未给全流程小时/美元总量。 |
| [MetaSkill-Evolve](https://arxiv.org/abs/2607.05297) | 按类别分train/val/test，train挖失败、val选child/test独立；三域单骨干，未报告独立搜索种子方差。附G用各切分test交集重评，分母与主表不同，不拼主表终点。 | 默认五快迭代、H=2触发两元更新；慢更新子代累积编辑，非同父独立候选。H扫2/4/8固定三元更新，却有6/12/24快迭代，不能把这段“固定计算”直接视为实测总费用匹配。 |
| [Exo](https://arxiv.org/abs/2611.00463) | AppWorld50场景学习变体/100新变体，三种子；SREGym21学习/20新应用同故障族；CLB固定19题五运行，无独立留出阶段。游戏fresh account重复目标不是未见目标迁移。 | 主比较统一缓存计价；重复quest三运行每quest点0.28美元对Codex0.24/Pi0.21，前期开发费用未必摊销。SRE只报留出0.892→0.584，不能借AppWorld总账认定所有域净节省。 |
| [Waiting for Gödel](https://arxiv.org/abs/2612.06167) | Polyglot/ARC-AGI-3最多20代，Terminal10代；每运行挑最高平均后代分且至少两后代的editor，再选三档target，每editor×target三独立编辑。三编辑重复不等三个独立演化运行。 | 两editor相同外给预算/历史，模型固定；token统计跨编辑模型调用completion含reasoning，不含prompt，因此较少生成token不等全流程总美元。选择editor本身另有搜索费用。 |
| [MemSkill](https://arxiv.org/abs/2602.02474) | LoCoMo排除adversarial、6/2/2会话；LongMemEval-S约100非拒答题，另Hotpot/ALF迁移；LJ有0/0.5/1部分分，非二值正确率，ALF主表含上下文示范。 | 轻量MLP不等低远程调用成本；还需执行、设计、长历史压缩及问答费用。回退用每周期末四分之一步训练奖励，未提供全研究统一美元账。 |
| [EvoSkill](https://arxiv.org/abs/2603.02766) | 专项246题，训练12/24/36、验证17、余题测试；全模型宽比较每基准分层最多120题是另协议。数值相对容差0—10%各列，SealQA111题、FRAMES≥4来源、LCB/BrowseComp。 | Opus4.6负责提案/技能生成，不把源执行器误作生成器；多数单次搜索，仅受控提示/技能比较三次。最终执行费不含技能搜索/合并验证。 |
| [CoEvoSkills](https://arxiv.org/abs/2604.01687) | 87原任务排除两基础设施不可复现项；新环境仍为同任务重执行，不是未见任务。主模型/迁移六模型的harness不同，背景知识先验收益也须分开。 | 替代测试生成/执行、最多15修复与5隐藏oracle回放另计；oracle仅回传通过位，不给测试内容，但仍传达任务选择信息。上下文70%阈值可提前停。 |
| [AgentCL](https://arxiv.org/abs/2606.02461) | CodeEval-Pro48复杂+48对应子题、HumanEval-Pro120独立题；BrowseComp+100复杂+308子题，BabyAI/ScienceWorld/MMLU。SG=S−F含该任务经验写入及后续整理，不是纯遗忘率。 | 依赖流增加前置子任务和计算，非等总预算。编码主实验三次平均，BrowseComp区间为任务bootstrap；不将各任务重复都写成独立训练。 |
| [SIM](https://arxiv.org/abs/2611.18856) | 编码/分类/workspace/工程四域各用本域pass@1、准确率、rubric或奖牌分；主源与目标各10轮×5候选，每题5rollout为执行估计，除专门十对研究其他多单次优化。 | 匹配目标轮次和候选数，不保证全量读记忆、诊断、失败候选或API总费相同；提案执行前被拒不赋分，需与五rollout预算分开。 |
| [Red Queen Gödel Machine](https://arxiv.org/abs/2606.26294) | Polyglot10/49/166任务，DeepSWE按repo28/57/28；APReS/IMO评分各100题测试；写作者和证明者无固定真值，只能取epoch局部优胜再交固定panel终评。 | 常规12288评价/运行；blended token输入+5×输出含生成和评价。DeepSWE到优胜587M对429M，不普遍更省；优胜费用按首次达到最高best-belief而非整个run终点。 |
| [SCOPE](https://arxiv.org/abs/2605.31433) | 三轮×每角色20步，训练English Wikipedia；八开放+七短答，短答也用LLM judge非精确匹配。三模型不是三独立训练seed；单基准最后迭代也有回退。 | 6 H100；组8、challenger/solver batch64/256；任务评估最多5搜索轮/24576token。生成rubric、源文档、过滤和检索都是投入，data-free只排人工题库/教师标注。 |
| [EvoPathBench](https://arxiv.org/abs/2609.24663) | 半合成市场为实验载体，六任务族×三模板×两层1800流；每流五更新、每episode24步/3决策，Qwen3.8-Max/Kimi-K3。CEG是episode评分差，非金融收益率或通用准确率。 | 全审计调用约1.838B tokens，按标价估36280元，含执行/候选验证/更新但非发票账；直接更新仅106.34M，不能当全部费用。 |
| [SEA-Eval](https://arxiv.org/abs/2604.08988) | R1/R2/R3重题与A2/A3等逻辑变量替换任务，另同题/相似题干扰；五原生系统，主四臂Opus4.6但Codex用GPT5.5。综合雷达为归一化复合指标，不是统一成功率。 | 部分臂15分钟timeout，不同缓存/原生运行方式造成计费token不透明；token变化要与失败/超时及缓存一起解释，没有全系统一致美元账。 |
| [Code-with-Image](https://arxiv.org/abs/2608.11292) | 30任务家族，各60训练/32训练内probe/50验证/100测试；验证选最好重启及runner-up，test-100只报告。三种子消融报告验证uplift，不等三次独立完整系统测试均值。 | 库≤6条×250词，停滞5轮升级，最多10可执行反思步；求解≤5步/40960tokens。最终注入文本也消耗上下文，不能把技能“免费应用”当全研究零成本。 |
| [MORE](https://arxiv.org/abs/2610.33684) | Stage1有10826 AQuA-RAT原题×四模式=43304记录，GPT5/DeepSeek-R1生成过程；只有Stage2排人工整理数据。7B主两臂各三训练seed，非MORE行沿原文数。 | 4 A10080G；Stage1六epoch/3654步，Stage2每更新192轨迹及8样本估难度；ID选MORE250步，AZR补测一般能力用350步，但代码/数学仍沿原协议，不是统一重跑账。 |
| [ACE (solver–adversary)](https://arxiv.org/abs/2605.16299) | CodeContests约4500题训练、五轮，16程序×16对抗输入；原ground-truth测试检查正确性，对抗部分主要检查运行失败。无标准代码不等无标准测试输出。 | 每轮代码/输入交叉执行，SFT/KTO及过滤费用另计；10%训练子集只用于趋势，主表全数据五轮，pass@k用T0.8，不能混greedy pass@1。 |
| [SEAGym](https://arxiv.org/abs/2606.17546) | 80源训练/35验证/55ID/80OOD，TB2+HLE数学物理→CS/工程，默认五epoch batch20；最优验证snapshot只是报告选择，不供原生更新规则。 | AHE每任务rollout1.46M/每次update3.91M tokens，TF-GRPO2.33M/1.60M；执行费与更新费不同分母，未将图中单配置轨迹当独立多run置信区间。 |
| [MetaEvolve](https://arxiv.org/abs/2607.21971) | 训练APPS/TACO/CodeContests/Codeforces，OOD AtCoder/LeetCode/USACO；静态响应池采1—3历史并排序，不是真实在线多轮学习轨迹。相同Qwen3-14B基座比较提案训练。 | GRPO两epoch/group8/batch64，输出上限40000；代码10轮每轮20父/留5，五岛每五代迁移；总训练与部署搜索费用未统一，不能以同搜索预算忽略离线训练。 |
| [OMCE](https://arxiv.org/abs/2611.01747) | 四骨干×四基准，每配置单次在线流；首试OSR与最多四次CSR分开，早先任务重试经验仍可进入后续记忆。固定memory snapshot上换路由与原在线更新比较分别做。 | token/task含解题、重试、经验提取/精炼，但排除evaluator/judge调用；GPT5.2对ACE省5.7—62.5倍是特定基线/骨干口径，非全流程统一美元倍数。 |
| [FlowEvo](https://arxiv.org/abs/2607.21596) | 五全标准split；每基准空库独立，不是跨域技能迁移。固定bank exact71例，85.9%低于文本记忆87.3%但token204.4对377.5；non-exact44题×3顺序132episode。 | 同骨干GPT-4o-mini；预算配搜索迭代和每题token cap；主表平均token/题非完整货币总账，MBPP/MATH较ExpeL更贵。 |
| [S3Gym](https://arxiv.org/abs/2608.31100) | 7模型完整七游戏；98条模型×游戏×路径run、116117transition不等独立同设置复现。AUC+只计高于起点区域、忽略负面积，游戏尺度不同不跨游戏直接排。 | 30探索题，每3题评3严格episode；历史100k、输出14k、64step；Qwen训练0—19共20checkpoint。全训练/API账未给。 |
| [ScienceBuddy](https://arxiv.org/abs/2609.17523) | 895库存=96LitQA2+511DbQA+108ProtocolQA+180GWAS，不直接当每项测试分母；288适应对话为另独立harness案例。单尝与pass@4不混。 | 耦合3×(10搜索+20RL)；独立24次更新/12对话批，Qwen3.8-27B辅助、GPT6Astra编辑；统一完整算费/独立多seed未报。 |
| [Recursive Code Self-Training Collapse](https://arxiv.org/abs/2606.28438) | 四骨干Santa1.1B/Star3B/Qwen1.5B/CodeLlama7B；HumanEval+/MBPP+主端点，200采样估pass@1；LCB近地板不视同等敏感终点。 | 每轮5k训练、3000步、五轮；外部门采到5k合格，AI固定20k取25%，生成成本不匹配。RTX6000Ada，没给全GPU/API账。 |
| [Temperature, Not Knowledge](https://arxiv.org/abs/2611.01059) | Qwen3-1.7B五轮、TriviaQA/NQ固定3k，自评600；准确、AUROC、AP、交叉拟合漂移分列。8B部分诊断不当所有臂复制。 | LoRAr16 lr2e−4 effectivebatch16，最多32生成token，标准两epoch/top-p.95；全GPU总时/费用未报。 |
| [BenchTrace](https://arxiv.org/abs/2605.29225) | 1821episode六任务；距离1/5/10，Type1同快照/2同子题/3跨子题，定点续跑不是自由在线自然流。FAR人工校验81.8%、κ.538。 | Qwen3-32B/GPT4.1，反思/续跑调用成本完整账未报；相同框架在任务范围内比，关联分析非因果随机化。 |
| [COEVO](https://arxiv.org/abs/2609.33398) | Math DAPO17k训练、AIME25三十终评；代码时序train400/cal60/dev100/test200，终评统一抽test100题。不是官方LCB统一榜。 | 100RL步、每五步八候选；LoRAr32，训练seed42，rollout8/题；额外提示生成/对比费未与固定提示全账匹配。 |
| [Multi-Task Self-Evolving Harnesses](https://arxiv.org/abs/2609.38372) | 五ID五OOD；任务配对bootstrap1万次不是进化run方差。Sol主ID三完整run，其他多单run；Claw整体+2.54区间跨0，多模态子集+10.42。 | 全研究约12.6B输入(73%cache)+193M输出，标价约$11k其中进化2k/评价9k；不计被替换基础设施失败和模拟/评分(<$3/进化run)。同token三run缓存差造约3倍费用。 |
| [PRISM](https://arxiv.org/abs/2611.41123) | Mem-PAL/KnowMe及LoCoMo；GPT4o打分与人200+200样本同意95%/92%。内容一致不等个人真实偏好长期验证。 | Qwen7B 8H100、lr1e−6/batch32/group8/200步；LoCoMo存4.219M/QA1.932M token、2708s只存取/QA不含RL全账。 |
| [CHIME](https://arxiv.org/abs/2609.02074) | 四基准τ²/Vita/BrowseCompZH/BFCL，Qwen3.5/DeepSeekV4；主三随机顺序Avg@3。更强归因与跨骨干另单run不借主方差。 | 最多245k入/16384出、外部重试15；取库epoch2(三基准)/epoch5(Browse)；总token/API/GPU费和epoch选据未充分给出。 |
| [SEPM](https://arxiv.org/abs/2610.14515) | 134ALF/812Web/300Office，每题条件一次base seed0；两host分别比较，跨三基准均值非统一成功率。 | ALF134完整评估输入+输出5.2M；MetaGPT4.8M更省但较弱。无另独立优化/全美元账。 |
| [Huxley–Gödel Machine](https://arxiv.org/abs/2510.21614) | 主搜索集终分非新泛化；Lite207独立任务、全300含重叠另报。GPT5迁移filtered47.8略低SWEagent48.3，standard57略高56.7。 | 主800/全SWE8000 task-eval；扩展GPT5/评GPT5mini，Poly480B/30B；约$5k包括三方法，非HGM单独全账。异步CPU时间非统一token钱。 |
| [EvoSkillBank](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html) | ALF/Web+七QA，QA部分基线引用SkillRL复现值非该项重跑；三成分为累计消融。15轮ALF48.4→48.2、库92→100，稳定非持续增长。 | 检索embedding0.6B/top3、诊断检索top5；未给总生成/回归token、完整轮任务切分和独立seed方差，不能称同总计算胜出。 |
| [ACEvo](https://arxiv.org/abs/2506.02594) | TSP GLS/ACO、OP/CVRP ACO；OP目标越高越好，与TSP/CVRP反向。表6十完整独立run solver8.10±.16 vs无对抗11.43±.57。 | population10/20迭代；生成模型具体端点、调用token/美元与完整评估batch数未充分报告；GLS预算/参数另外定，不据gap当总费节约。 |
| [Variational Co-Evolution](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html) | MATH500/AIME24/25/AMC24；Avg16解答及Pass16是推理抽样非16训练run；prompt作用在固定base solver上另测，较单看最终分更直接。 | 8H200、lr1.5e−6/KL.01，训练rollout8/4/4；报告匹配GRPO rollout token但训练步总数/反思评估全账未给，不能泛称同总成本。 |
| [CoEvoBench](https://arxiv.org/abs/2611.27116) | 5领域×5研究者×3独立开发run/目标；两Base目标。加权分按Base—Instruct差距归一，不是简单准确率。53洁净提交harness16.9→联合21.8；35训练配对换参考harness19.8→2.6。 | 每run四H20/24h；$100是教师调用额度，研究者API另计。附14均值研究者$91+教师$23—31，不含全部GPU/最终评测账；CLI随研究者变。 |
| [RLDISCOVER](https://arxiv.org/abs/2610.09218) | 17SAC/5PPO/4DQN；跨环境4程序×9环境。Walker列为早期冠军，不能用后期主冠军覆盖；原始回报不同环境不可直接比。 | 每run240候选，约230 L0、87GPUh；单保真对照按GPU算力配，候选数13/43/33不等240；API完整费用未给。 |
| [CoEvolve](https://arxiv.org/abs/2610.33539) | ALF/Web两环境；个别clean/heat低于最强基线；反事实删除角色改变其他suffix行为，是系统干预非孤立角色真因。 | 三轮，最多20失败反事实/轮；仅反事实每轮3.912Mtoken/5541s，三轮约11.736M；执行阶段21.43→16.88非全部训练/货币成本。 |
| [Combee](https://arxiv.org/abs/2604.04247) | TB89按60/29；AppWorld不同子任务均值；naive batch10亦65.4接近Combee，不能写唯一质量优势。 | 每候选batch单profile，p=2重复反思；TB主效率基于离线轨迹，附H反思/整理161.8s不等主端到端；对naive多12调用/$0.04整理费。 |
| [CausalEvolve](https://arxiv.org/abs/2603.14575) | Hadamard29、256自相关、circle26、15题AIME agent优化；自相关.793是转换后最大化分，不是原始最小自相关。 | 100/200/200/80迭代，四checkpoint；Grok4.1fast-reasoning同模型，未按全token/美元配平。 |
| [EvoOR-Agent](https://arxiv.org/abs/2604.17708) | 清洗后7数据1564、原2208；WA不是按总题数微平均；知识库增益较图结构小，NLP4LP加知识94.62→93.28略退。 | 对照400k演化LLMtoken；N10/T8实测410.7k、T15 807.4k，token不含全部solver/GPU/货币账；表每题token另计。 |
| [MetaClaw](https://arxiv.org/abs/2603.17187) | GPT5.2只Skills、Kimi有Full五天RL；模拟难度非平稳，不可从折线下降直接推遗忘；没有MAML式对演化器求高阶梯度。 | 未给完整RL/GPU/API账或独立训练seed；技能无热换权重，RL换权重仍短暂停顿，idle启发式不保证零中断。 |
| [SkillRL](https://arxiv.org/abs/2602.08234) | ALF7500/Web2400 SFT样本，三epoch后GRPO；QA NQ/Hotpot训练，其余OOD；Web score85.2不同SR72.7。 | 8H10080GB约30h：轨迹3h/蒸馏.5/SFT2/RL24；无教师API总美元。10—20倍轨迹存储压缩不等全prompt/训练节省。 |
| [EvoX](https://arxiv.org/abs/2602.23413) | GPT5/Gemini3各三搜索run；跨论文AlphaEvolve不同预算参考不当同台受控结果。 | 严格100总LLM调用含策略/重试：93.2候选+6.8策略，对固定100候选；附B2平均输入1.6784M/输出343k、$6.10对Open$6.12，标题式>3倍非这个全平均。 |
| [Agent0](https://arxiv.org/abs/2511.16043) | 七数学+三通用；AMC/AIME mean@32其余greedy pass1。Agent0逐题并非全胜：8B AMC62.4低Socratic63.7，SuperGPQA33.0低Absolute33.5。 | 每轮curriculum最多5步/executor40步、batch128，附Arollout4/16与正文一致度k10区分；三轮全GPU/API费未报。 |
| [ReASearch](https://arxiv.org/abs/2608.06714) | 14任务三类；ARC120按pass2逐题程序搜索，不当跨新任务元学习。Crypto从人工迭代/提炼提示后的基线接续，private leaderboard.1110/rank6不是全无人冷启动。 | prompt学生调用同GEPA(1000/5000/5000/300)；程序最多500评；ML每次训练5—30min且双方总wall相同。prompt API<20美元比较部分据公开文档，非全任务GPU/执行总账。 |
| [Self-Evolving Curriculum](https://arxiv.org/abs/2505.14970) | Countdown/Zebra/ARC1D前三难度各10k train/200heldout，第四OOD；MATH已标题；八生成avgpass1非八训练seed。 | 规划3B240/7B120步，math240；multi9类720步不能与单域240直接算效率。batch256/8rollout，4—8H100；全费/总小时未报。 |
| [Dr.Zero](https://arxiv.org/abs/2601.07055) | 7QA EM；固定hop4:3:2:1；3B三轮.304→.319→.326，但个别题库回落。 | HRPO六rollout对嵌套20，仅3B proposer33.28GPUh/4.16wallh对84.64/10.58；solver约3h相同，非整闭环快三倍。 |
| [Programmatic Skill Networks](https://arxiv.org/abs/2601.03509) | Minecraft/MineDojo/Mineflayer与Crafter；Voyager58技能重构为65artifacts含wrapper，不能据“压缩”写节点更少；组合成功.6875对PSN.8462。 | 107ktoken/任务对Voyager30k约3.5倍；钻石约$1.76来自3/3费用子集，不是主六run；执行代码零LLM不代表规划/修复免费。 |
| [EVOCHAMBER](https://arxiv.org/abs/2605.11136) | 代码Setup422=MBPP257+CC165，但75.7主结果分母586含HumanEval164(各法100%)，须分列；AFlow600混正确率/F1，非统一SR。 | solve4096/math8192每agent，CoDream每阶段每agent2048且五阶段；3人对SC5不等全token配平，未给完整费用/墙钟账。 |
| [AlphaEvolve](https://arxiv.org/abs/2506.13131) | 数学构造、Borg、Pallas/TPU/FlashAttention等任务协议不同。RTL冗余位优化也被后续综合工具独立发现，不能归为唯一不可替代发现。 | 千级候选、单候选可达100 compute-hours是能力/量级描述，非全项目统一预算；所有搜索/API/人工/评测完整费用未给。 |
| [SELFWRITE](https://arxiv.org/abs/2611.29513) | Qwen3.8-27B、同一数学池，500题封存终评；四回答是推理采样，八会话是代内候选，均非八完整演化run。 | 每代8会话×≤30工具轮/100调用/160k输出/2400s；程序7200 GPU秒和探索600秒共享，8GPU七推理一工具；完整screen/gate采样/CPU/API总账未报。 |
| [Learning to Self-Evolve](https://arxiv.org/abs/2603.18620) | 每大域单独训练编辑策略；BIRD每库/QA每学科内部演化，当前面板既选树节点又报告峰值；25轮不是25独立优化run。 | 每大域200×20轮生成约4k节点，优先高潜力节点；32节点×4rollout、4epoch、无KL；离线训练/全部评价和API费用未报。 |
| [Group-Evolving Agents](https://arxiv.org/abs/2602.04837) | SWE30群轮=60后代/Poly20=40；Haiku→Sonnet分阶段，反思o1固定；改变推理骨干有迁移，但未独立量化进化器变强。 | 按后代数与模型日程配平，不等共享trace等token；作者估SWE$13k/法、Poly$1.5k/法，非逐项实际全账。 |
| [RLSVR / SpyRL](https://arxiv.org/abs/2607.23802) | 五摘要/两写作/七推理；Table1 AB列是SpyRL对该行，不是该行对Base。10博士400prompt(每人40)评人偏好，非多人同题一致率。 | 附C 128prompt×8rollout=1024有效batch、五玩家、单节点8GPU；$200/$900是对照外部verifier额外费，非完整自博弈成本胜出。 |
| [KBevo](https://arxiv.org/abs/2608.26386) | 主Hotpot7405/MuSiQue2417/2Wiki12576/Pop1399；KB消融每库1k子集不同主表；judge grounded48→55%、reasoning45→55%是Gemini判定。 | SFT3epoch+RL500步；SearchR1匹配数据/步/预算并加格式示例。全构库/索引/教师/多rollout/美元账未报。 |
| [Vocabulary Dropout](https://arxiv.org/abs/2604.03472) | 主六数学平均，三独立run±SE/最终第5轮不挑峰；外部GPT5mini仅20—31%题验证通过，静态4B课程VD41.3对38.2。 | 两H200/五共演化轮，proposerG4/M10、batch16，solverbatch8；全生成/复核API/GPU小时总账未给。 |
| [Self-Distillation Degradation](https://arxiv.org/abs/2603.24472) | 三模型族/多模式；avg16/pass16是每题生成。小覆盖可快速训高分却OOD更差；原LCB131训练/测试同题而测试用更完整单测，不与全新数学题泛化混用。 | RL主100步、覆盖1/8/64/128/512/14k；SFT长短轨迹及全token预算未统一，全部GPU/API费和独立训练seed未报。 |
| [Self-Guided Self-Play](https://arxiv.org/abs/2604.20209) | 固定3323目标、8proof/轮，累计解过不等当前checkpoint通用能力。末300解题子题统计按最终解出筛选，不是随机因果证据。 | >6B生成token/230余遍目标；最多64GPU rollout/128×33CPU验证，训练H200节点；作者未给含Guide/CPU/所有训练全美元。 |
| [MathDuels](https://arxiv.org/abs/2604.21916) | 30作者题、bootstrap1万按作者分层测题抽样非1万独立arena；权重1:1、锚1500为建模约定，author难度由参赛群决定。 | 每题meta-prompt/生成/加难、所有非作者求解，temperature1；全token/API/强化加难等价费用未给。 |
| [SkillFoundry](https://arxiv.org/abs/2604.03964) | 286技能27域254子域；scDRS每臂三run，RMSE.11→.02、两run对齐专家、仅一run全7标准达标，不能把细胞228635当独立实验重复。 | 固定资源检索预算下阶段平均秒320/622.1/201.2/207.1/60.5；无总token/API账，未见完整库构建独立run方差。 |
| [Hallucination Self-Play](https://arxiv.org/abs/2607.07993) | RAGTruth response F1和AggreFact macroF1不同；后者换Qwen3-4B且复用7B拒采暖启，非全部同基模从零。 | 8A100，各阶段10k样本；SFT2epoch/RL1epoch、GRPO8rollout；generator十次检测/筛选与全部轮次总费未给。 |
| [Rubric-Conditioned Self-Distillation](https://arxiv.org/abs/2606.19327) | 六科学/常识/开放指标混平均，不当统一正确率；主表SciBench70.8与部分消融70.6有小出入；四独立生成不是训练seed，judge一生成。 | rubric训练1000步+reasoner100，GRPO500步×4rollout/RCSD1；LoRAr64、batch32。额外StageI/教师推理/全GPU美元未匹配或报告。 |
| [Reward Hacking in Safety Gridworlds](https://arxiv.org/abs/2606.15385) | 四frontier zero-shot各100episode/5seed、50step、history4；RL1.5/3/7/14B，7B四域三seed、14B部分域三seed且Absent/Boat未全收敛。 | GRPO/步级GiGPO、history2→10、entropy.01等；Thinking16k与Instruct同16k对照限Boat；全GPU/API费未报。 |
| [Metaⁿ](https://arxiv.org/abs/2608.24735) | 八benchmark、两骨干主三seed；TB±是13类别SD而非seed，GPT TB单seed。ARC .331是dev、chain.123单seed，正文称heldout但未给清楚数值，不当.331全新题最终分。 | CO近同token；prompt full比OE贵10—20倍，cap后S2D .732对.718仍区间叠；Gemma CO agent36.1Mtoken/约10h，ARC约$632/seed，训练/全部sandbox费未统一总账。 |
| [RSI-Opt](https://arxiv.org/abs/2610.32026) | 21策略/五代非21独立search；evolution PDE log尺度与最终raw-space z不同，z不是显著性。Table7 81/80run分母不齐，printed均/SD不能反推pairedCI/单seed胜数。 | 20决策机会和cap同但token/GPU/暂停/CPU代理不等；9/20meta到50工具/30min时限未留changelog。低token不证明含外层演化摊销全成本更低。 |

不同任务的grade、准确率、win rate、avg@k和正确性加权速度比不能合并为统一排行榜。任务内多次执行不等独立进化运行。胜率须说明tie处理，绝对百分点与相对百分比须分开。
