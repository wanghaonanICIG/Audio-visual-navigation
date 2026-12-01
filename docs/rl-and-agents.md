# 强化学习与智能体研究选读

本专题连接视听导航与世界模型、主动探索、视觉语言导航、语言模型智能体及机器人策略学习。重点是理解这些工作分别解决了什么问题，以及哪些机制值得在视听任务中进一步研究。资料核对日期为 **2026-12-01**。

## 先分清三个概念

| 概念 | 关注的问题 | 在视听导航中怎样理解 |
| --- | --- | --- |
| 强化学习 Reinforcement Learning | 怎样利用行动结果和奖励改进策略 | 在回合中学习探索、转向、接近目标与停止的决策 |
| 智能体 Agent | 怎样组织感知、记忆、规划、行动与反馈 | 可以由学习策略、地图、规则、语言模型或多个组件组成 |
| 世界模型 World Model | 怎样预测动作带来的状态、观测或回报变化 | 可以研究移动后可能听到什么、看到什么，以及哪些行动有利于定位 |

一个系统采用语言模型，不足以确定它使用了强化学习。推理时生成行动、保存语言反馈、监督微调，以及通过环境奖励更新策略参数，分别对应不同过程。阅读时可从训练信号和参数更新位置辨认方法。[训练与评测图解](method-details.md#embodied-learning-loop) · [术语速查](glossary.md#model)

本文所列相邻工作主要在视觉导航、控制、操作、游戏或语言交互环境中评测。每个条目的迁移说明都是阅读和实验设计的切入点，视听导航效果仍需在相应声音、场景与动作协议下验证。直接研究视听导航的论文集中在首页年份索引。[视听导航论文](../README.md#papers)

希望先从声学任务进入协作学习，可以阅读 E3VN 的机器人与主动回声探测策略，以及 MACMA 的双机器人声学测量。持续学习方向则可关注已公开代码的 SPARK-AVN，论文元数据尚待补齐。[主动声学与多智能体研究](../README.md#related) · [持续学习项目](https://github.com/SheldonWongww/SPARK-AVN)

## 阅读目录

- [规模化导航强化学习基础](#navigation-rl)
- [世界模型与主动探索](#world-models)
- [视觉语言导航与空间记忆](#embodied-navigation)
- [语言模型智能体的行动与反馈](#language-agents)
- [机器人策略的监督适配与强化学习](#robot-policy-learning)
- [怎样设计与视听导航相关的研究问题](#research-questions)
- [读论文时要记录哪些条件](#comparison)

<a id="navigation-rl"></a>
## 规模化导航强化学习基础

### DD-PPO · ICLR 2020

**DD-PPO: Learning Near-Perfect PointGoal Navigators from 2.5 Billion Frames**。通过去中心化的分布式训练扩展 PPO，使导航策略能够利用大规模交互经验学习。官方仓库提供算法实现和模型资源，是理解具身强化学习训练规模、并行环境与策略优化的基础入口。[论文](https://arxiv.org/abs/1911.00357) · [官方实现与引用](https://github.com/facebookresearch/habitat-lab/tree/main/habitat-baselines/habitat_baselines/rl/ddppo)

**与视听导航的联系。** 它帮助理解如何训练需要大量回合的导航策略，也提示比较模型时记录交互帧数、并行规模与训练预算。原论文研究 PointGoal，目标提示与 AudioGoal 的声音推断不同，迁移时要重新定义观测、任务和奖励。[任务提示对照](beginner-guide.md#task-map)

<a id="world-models"></a>
## 世界模型与主动探索

### DreamerV3 · Nature 2025

**Mastering diverse control tasks through world models**。从交互经验学习世界模型，再利用模型想象的轨迹训练 actor–critic 策略。作者仓库已将引用更新为 Nature 2025，顶部仍保留早期题名 *Mastering Diverse Domains through World Models*。该仓库明确说明其为作者维护的重实现。[论文](https://arxiv.org/abs/2301.04104) · [作者实现与正式引用](https://github.com/danijar/dreamerv3)

**与视听导航的联系。** 可以研究由同步双耳声音、视觉与历史构建潜在状态，在相同交互预算下比较模型想象训练与直接策略学习。声音暂停、源信号变化和自运动需要进入状态设计，预测观测的质量与导航结果应分别评测。

### Dreamer4 · arXiv 2025

**Training Agents Inside of Scalable World Models**。共同作者主页将其介绍为使用完全离线的世界模型方法学习 Minecraft 智能体。当前核实到题名、作者、预印本编号和研究定位，官方实现尚未确认。[论文](https://arxiv.org/abs/2509.24527) · [作者项目](https://danijar.com/project/dreamer4/) · [共同作者发表记录](https://github.com/wilson1yan/wilson1yan.github.io/blob/4da0093b0945edbad46d6743ecf71a0e597bd902/index.html)

**与视听导航的联系。** 可以研究如何从带动作的视听轨迹学习环境变化，并在模型预测中训练策略。数据需覆盖转向、绕障和声音中断，评测还应检查离线数据覆盖不足与模型预测偏差。原工作在 Minecraft 中的结果提供离线智能体学习的参考。

### TD-MPC2 · ICLR 2024

**TD-MPC2: Scalable, Robust World Models for Continuous Control**。学习潜在状态、奖励与价值，并在潜空间中对连续动作序列进行模型预测控制。官方实现支持状态和像素观测，规划中的有限时域预测由价值估计补充。[论文](https://arxiv.org/abs/2310.16828) · [官方实现](https://github.com/nicklashansen/tdmpc2)

**与视听导航的联系。** 可以把听觉历史与视觉编码为任务相关状态，研究连续转向或移动后的位置线索、碰撞代价与目标接近奖励。它的连续动作规划需要与任务控制接口匹配，离散图节点导航应另外设计动作表示。

### DayDreamer · CoRL 2022 / PMLR 2023

**DayDreamer: World Models for Physical Robot Learning**。将世界模型学习用于真实机器人的在线交互，交互进程收集经验，学习进程训练模型并用想象轨迹学习行为。正式摘要包含从相机图像学习轮式机器人目标位置导航的实验。会议届次为 CoRL 2022，正式 PMLR 论文集发表于 2023。[正式论文](https://proceedings.mlr.press/v205/wu23c.html) · [预印本](https://arxiv.org/abs/2206.14176) · [作者代码](https://github.com/danijar/daydreamer)

**与视听导航的联系。** 可参考真实机器人交互与学习的数据流程，在统一时间戳下处理声音、图像、动作和允许的里程计。实际声学适配还需处理运动噪声、麦克风差异与历史定位误差，原文的视觉导航实验没有验证音频目标搜索。

### Director · NeurIPS 2022

**Deep Hierarchical Planning from Pixels**。在世界模型想象的轨迹中联合训练高层管理策略和低层执行策略。管理策略选择内部子目标，执行策略学习通过动作实现这些目标，子目标表示通过压缩与量化组织。[论文](https://arxiv.org/abs/2206.04114) · [作者实现](https://github.com/danijar/director)

**与视听导航的联系。** 可研究将长期找声源任务拆成获取更可靠线索与接近候选位置等阶段。Director 的潜在子目标和 AV-WaN 的几何路点采用不同定义，迁移时需要明确它们如何对应可达位置、如何更新与如何验证。

### Plan2Explore · ICML 2020

**Planning to Explore via Self-Supervised World Models**。在尚不知道下游任务时自主探索，使用世界模型潜空间中的预测器集成分歧估计新颖性，并规划未来探索行为，再利用探索经验适配后续控制任务。[正式论文](https://proceedings.mlr.press/v119/sekar20a.html) · [作者原实现](https://github.com/ramanans1/plan2explore)

**与视听导航的联系。** 可用于研究哪些转头或移动能带来更多定位信息，并与随机探索、任务奖励探索比较。声音的随机变化可能引起高预测误差，实验需要检查探索是否改善目标定位，模型分歧的数值含义也应与声源信息增益分别验证。

<a id="embodied-navigation"></a>
## 视觉语言导航与空间记忆

### NaVILA · RSS 2025

**NaVILA: Legged Robot Vision-Language-Action Model for Navigation**。采用两层结构，高层 VLA 生成语言形式的动作命令，低层实时运动策略负责腿式移动与避障。官方提供导航训练与评测代码，并链接低层运动控制实现。[论文](https://arxiv.org/abs/2412.04453) · [作者导航代码](https://github.com/AnjieCheng/NaVILA) · [低层运动控制](https://github.com/yang-zj1026/legged-loco)

**与视听导航的联系。** 可以研究如何将声源语义或位置估计转为高层目标，再交由局部运动策略执行。原工作主要研究视觉语言指令导航，高层语言命令与双耳声学感知各自需要不同接口。原始 Human Touring 视频与图像未发布，公开资源包括视频 IDs 与标注。

### Uni-NaVid · RSS 2025

**Uni-NaVid: A Video-based Vision-Language-Action Model for Unifying Embodied Navigation Tasks**。使用单视角 RGB 帧与自然语言指令统一视觉语言导航、对象导航、具身问答和人类跟随。模型把视觉及指令表示转成导航动作或回答。[论文](https://arxiv.org/abs/2412.06224) · [作者微调与评测代码](https://github.com/jzhzhang/Uni-NaVid)

**与视听导航的联系。** 可以参考统一任务接口和视频历史的组织方式，再研究音频编码、时间同步与声源状态如何接入。该模型所述输入没有音频。作者发布部分训练数据，开源版部分功能因许可证限制与论文实现存在差异，应结合 README 阅读。

### VLFM · ICRA 2024

**VLFM: Vision-Language Frontier Maps for Zero-Shot Semantic Navigation**。利用深度构建占据地图并找出探索前沿，再结合 RGB 与预训练视觉语言模型形成目标相关的价值地图，选择更有希望找到目标对象的探索方向。[论文](https://arxiv.org/abs/2312.03275) · [官方实现](https://github.com/bdaiinstitute/vlfm)

**与视听导航的联系。** 可以研究怎样将声音方向、目标位置估计或声学信息增益加入前沿评分。原工作以类别指定对象目标，所述输入不含音频，其 ObjectNav 指标需要在转换任务后重新评测。

### GOAT-Bench · CVPR 2024

**GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation**。在同一回合中连续完成多个导航子任务，目标通过对象类别名、语言描述或实例图像提供，支持研究跨子任务的记忆与地图复用。官方提供基准数据、基线训练和评测资源。[论文](https://arxiv.org/abs/2404.06609) · [官方基准与实现](https://github.com/Ram81/goat-bench)

**与视听导航的联系。** 可参考多目标回合与记忆保留协议，进一步设计包含声源目标的持续导航任务。GOAT-Bench 的三类目标模态为类别、语言和图像，传感器包括 RGB、深度与位姿，未定义音频目标或音频观测。

### ConceptGraphs · ICRA 2024

**ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning**。从带位姿的 RGB-D 序列构建开放词汇对象及关系图，将三维感知与语言指定的规划联系起来。官方提供场景图构建代码，并链接真实机器人建图与导航实现。[论文](https://arxiv.org/abs/2309.16650) · [作者实现](https://github.com/concept-graphs/concept-graphs) · [官方方法说明](https://github.com/concept-graphs/concept-graphs.github.io/blob/main/index.html)

**与视听导航的联系。** 可以研究将声音事件、时间与不确定性关联到对象或房间节点，帮助解释“声音可能来自哪个对象”。声源定位和声学传播需要额外设计，原有场景图所述输入是 RGB-D 与位姿。

### VLMaps · ICRA 2023

**Visual Language Maps for Robot Navigation**。将视觉语言特征与三维空间位置关联，使自然语言可以查询地标与具有空间关系的导航目标。官方提供构图、查询以及对象和空间目标评测代码。[论文](https://arxiv.org/abs/2210.05714) · [作者实现](https://github.com/vlmaps/vlmaps)

**与视听导航的联系。** 适合先理解可查询的空间语义记忆，再阅读仓库已收录的 AVLMaps。VLMaps 使用 RGB-D、位姿与语言查询，加入声音后仍需定义声源关联和时间更新机制。[AVLMaps 与多模态地图](method-details.md#multimodal-map-query)

<a id="language-agents"></a>
## 语言模型智能体的行动与反馈

### ReAct · ICLR 2023

**ReAct: Synergizing Reasoning and Acting in Language Models**。将语言推理、可执行行动与外部观测交错组织，使模型根据新信息更新后续计划。作者公开实现涉及问答、事实核验，以及 ALFWorld、WebShop 等交互任务。[论文](https://arxiv.org/abs/2210.03629) · [作者代码与实验 Notebook](https://github.com/ysymyth/ReAct)

**与视听导航的联系。** 可以借鉴其闭环组织方式，让高层决策调用声音感知、地图检索与路径规划工具，再依据新的观测修正目标判断。原工作没有直接验证双耳定位或 AudioGoal，其推理行动框架需要接入实际导航观测和动作接口。

### Reflexion · NeurIPS 2023

**Reflexion: Language Agents with Verbal Reinforcement Learning**。将尝试结果整理为语言反思并保存到记忆，在后续尝试中使用。官方实现包含 HotPotQA、ALFWorld 与编程任务，作者提供的 BibTeX 仍采用 arXiv 2023 形式。[论文](https://arxiv.org/abs/2303.11366) · [作者实验代码与日志](https://github.com/noahshinn/reflexion)

**与视听导航的联系。** 可以研究如何记录“已经搜索过的房间”“与新观测冲突的声源判断”等经验，并将其用于后续搜索。文中的 verbal reinforcement learning 主要通过语言反馈与上下文记忆改善行为，需单独核对是否更新模型参数，以及是否允许跨回合保留信息。

### Voyager · arXiv 2023

**Voyager: An Open-Ended Embodied Agent with Large Language Models**。在 Minecraft 中结合自动课程、可执行技能库与迭代提示，使用环境反馈、执行错误和自我检验改进技能程序。作者说明通过黑盒查询 GPT-4 完成该过程，当前引用采用 arXiv 2023 版本。[论文](https://arxiv.org/abs/2305.16291) · [作者实现与技能库](https://github.com/MineDojo/Voyager)

**与视听导航的联系。** 可用于理解如何组织探索房间、返回已知地点等可复用技能。原环境的程序化动作、状态接口与视听导航中的传感器和控制条件不同，技能的输入、执行与验证方式需要重新设计。

<a id="robot-policy-learning"></a>
## 机器人策略的监督适配与强化学习

VLA 是 Vision-Language-Action 的缩写，表示将视觉、语言与行动联系起来的模型。下面三篇形成“监督初始化 → 强化学习与监督学习对照 → 强化学习训练框架”的阅读顺序，主要评测机器人操作任务。

### OpenVLA-OFT · arXiv 2025

**Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success**。研究 VLA 的监督微调配方，组合并行解码、动作分块、连续动作表示与 L1 回归目标。作者提供 LIBERO 仿真操作和 ALOHA 双臂操作的训练与评测入口。[论文](https://arxiv.org/abs/2502.19645) · [作者代码](https://github.com/moojink/openvla-oft) · [官方方法说明](https://github.com/openvla-oft/openvla-oft.github.io/blob/main/index.html)

**与视听导航的联系。** 可以参考动作表示和一次预测多步动作的效率设计，再研究动作块长度与新视听观测之间的反馈延迟。OFT 属于监督微调与模仿学习，也被后续工作用作 RL 的起始模型。它的操作成功率与导航 SR / SPL 采用不同任务定义。

### RL4VLA / VLA-RL-Study · NeurIPS 2025

**What Can RL Bring to VLA Generalization? An Empirical Study**。基于 OpenVLA 比较强化学习微调与监督微调，分别考察视觉、语义和执行条件等泛化维度。官方实现提供模型预热、RL、SFT 和评测流程，项目源码明确标注 NeurIPS 2025 接收信息。[论文](https://arxiv.org/abs/2505.19789) · [作者代码](https://github.com/gen-robot/RL4VLA) · [作者项目与会议说明](https://github.com/rlvla/rlvla.github.io/blob/master/index.html)

**与视听导航的联系。** 可以借鉴其分维度评测方式，把场景外观、声音样本或类别、初始位姿与目标位置分别控制。该论文研究视觉语言操作任务，向视听导航迁移时还需增加声音接口，并对齐示范数据、交互预算与导航成功条件。

### SimpleVLA-RL · arXiv 2025，作者仓库标 ICLR 2026

**SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning**。基于 veRL 扩展 VLA 的轨迹采样、策略更新与评测，支持 OpenVLA 和 OpenVLA-OFT，在 LIBERO 与 RoboTwin 上采用二值结果奖励等设置。训练流程以监督模型初始化，再进行 RL 后训练。作者 BibTeX 使用 arXiv 2025，仓库标注 ICLR 2026，正式出版信息待进一步核实。[论文](https://arxiv.org/abs/2509.09674) · [作者训练与评测代码](https://github.com/PRIME-RL/SimpleVLA-RL)

**与视听导航的联系。** 可以研究稀疏奖励下的有效轨迹采样、并行环境与监督初始化。迁移时需替换观测、动作、奖励及终止条件，并另外评测声音噪声、目标中断和路径效率。公开的操作训练流程与后续真实机器人扩展公告应分别核对。

<a id="research-questions"></a>
## 怎样设计与视听导航相关的研究问题

下面是结合这些方向形成的研究问题。它们用于帮助选题，具体收益需要通过实验确定。

| 问题 | 可以尝试连接的机制 | 必须验证的条件与结果 |
| --- | --- | --- |
| 声音即将停止时，什么行动最有价值 | 预测未来观测的世界模型、信息驱动的探索 | 观察预算是否相同，是否更早获得可靠定位，静音后的 SR / SPL 是否改善 |
| 怎样预测移动后的双耳观测 | 动作条件下的潜在状态模型，结合自运动与场景信息 | 固定与移动声源、朝向、混响、多声源条件分别如何影响误差与导航效果 |
| 如何在未见声音类别下搜索发声对象 | 开放词汇视觉语言表示、声音语义与空间地图 | 录音样本与类别划分是否清楚，预训练资源是否涉及相关类别 |
| 怎样让语言规划落到可执行动作 | 高层语言决策、局部规划器、观测反馈 | 语言指令是否可执行，碰撞与路径代价如何处理，推理调用预算是否一致 |
| 怎样从失败的导航回合中改善行为 | 结构化轨迹记忆、语言反思、基于奖励的策略更新 | 改变的是回合内状态、跨回合记忆还是模型参数，测试信息是否用于后续训练 |
| 预训练策略能否用少量视听交互适配 | 监督初始化、策略强化学习、动作与奖励设计 | 适配的交互成本、原技能保留、声音噪声鲁棒性与独立测试表现 |

涉及世界模型时，可以先明确预测对象是图像、声音、潜在状态、回报还是任务成功概率。较小的预测误差并不自动说明导航效果更好，需要继续检查规划或策略是否有效利用了预测。涉及语言反馈时，则需要检查反馈是否有观测依据，以及它如何改变后续行动。

<a id="comparison"></a>
## 读论文时要记录哪些条件

| 维度 | 建议记录 |
| --- | --- |
| 原始任务 | 点目标导航、对象导航、语言导航、机器人操作、游戏或其他交互任务 |
| 感知与目标 | 是否输入音频，RGB / 深度 / 位姿是否提供，目标由类别、语言、图像、声音还是坐标指定 |
| 训练过程 | 监督学习、模仿学习、在线或离线 RL、世界模型训练、仅推理时规划，各模块分别如何学习 |
| 外部资源 | 预训练模型、专家演示、真实机器人数据、仿真器、额外地图或 Oracle 信息 |
| 记忆与交互 | 回合内记忆与跨回合记忆是否区分，是否允许询问或工具调用，预算如何计算 |
| 实验公平性 | 输入、交互帧数、训练资源、测试划分、随机种子和停止条件是否可比 |
| 迁移范围 | 原论文直接验证了哪些任务，迁移到视听导航还需要哪些模块、数据和实验 |

第一次阅读可以先选 DD-PPO 理解导航策略训练，再选世界模型、地图或语言智能体中的一个主题。已经了解基础任务的读者，可以围绕一个具体问题比较两到三篇工作，记录它们改变的输入、训练方式与评测条件。[六篇基础论文精读](paper-reading-path.md) · [实验与指标指南](reading-guide.md) · [资料首页](../README.md)
