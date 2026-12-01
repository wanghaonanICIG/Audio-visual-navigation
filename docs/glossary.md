# 视听导航术语与新手问答

本页整理 42 个常用术语，帮助阅读论文中的任务设置、模型图和实验表。初次接触这个方向，可以先通读入门教程，再回来按主题查词。已有基本概念后，可继续对照任务指标与方法公式。[从零入门](beginner-guide.md) · [阅读指南](reading-guide.md) · [关键方法图解](method-details.md)

下面的解释采用常见用法。阅读具体论文时，把“模型获得什么输入、目标怎样指定、成功怎样判定”与术语一起记录，才能对应到实际实验。

- [任务与交互](#task)
- [声音与声学表示](#audio)
- [视觉与空间表示](#spatial)
- [模型与学习](#model)
- [评测与泛化](#evaluation)
- [常见数学符号](#symbols)
- [新手问答](#faq)

<a id="task"></a>
## 任务与交互

| 中文术语 | 英文或缩写 | 白话解释 | 容易混淆的边界 |
| --- | --- | --- | --- |
| 视听导航 | Audio-Visual Navigation，AVN | 智能体一边看、一边听，通过移动寻找目标并决定何时停止。 | 是否提供目标类别、语言、深度或位姿，需要查看任务的输入定义。 |
| 声音目标导航 | AudioGoal Navigation | 智能体利用目标发出的声音与视觉观测，寻找发声位置。 | 听到声音、估计位置、到达成功区域是不同阶段，最终按导航条件计分。 |
| 语义声音目标导航 | Semantic AudioGoal Navigation | 模型结合“声音来自什么对象”和“对象在哪里”等线索寻找发声对象。 | 类别可以由模型从声音中预测，类别标签是否直接作为输入由协议决定。 |
| 回合 | Episode | 从一个起始状态出发，经历一串行动，直到停止、达到步数限制或其他终止条件。 | 一个场景可以生成许多不同起点与目标的回合，场景数与回合数应分别记录。 |
| 观测 | Observation | 智能体在当前时刻获准读取的声音、图像及其他传感器信息。 | 仿真器保存的完整地图、真实目标坐标与训练奖励所用信息，应与策略观测分别核对。 |
| 停止动作 | STOP | 智能体主动声明本次导航结束。 | 常见成功条件还要求停止位置满足距离阈值，实际阈值和其他要求由任务定义。 |
| 干扰声源 | Distractor Sound Source | 与目标同时或交替发声、会干扰目标判断的其他声音来源。 | 指定哪个声源为目标依赖任务线索，声源是否移动与声音是否持续需要分别描述。 |
| 连续导航 | Continuous Navigation | 智能体在连续空间中移动，任务记录相应位置、碰撞与行动。 | 位置空间、动作参数和声学渲染方式是三个需要分别确认的设计维度。 |

这些任务名称可结合 SoundSpaces、SAVi 和 SAVN-CE 的官方定义阅读。[SoundSpaces 任务与基线](https://github.com/facebookresearch/sound-spaces) · [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi) · [SAVN-CE](https://github.com/yichenzeng24/SAVN-CE)

<a id="audio"></a>
## 声音与声学表示

| 中文术语 | 英文或缩写 | 白话解释 | 容易混淆的边界 |
| --- | --- | --- | --- |
| 双耳音频 | Binaural Audio | 用左右两个接收通道表示从不同方向到达接收者的声音。 | 左右通道的空间差异来自传播和接收模型，复制同一个波形会丢失这些差异。 |
| 采样率 | Sampling Rate，$f_s$ | 每秒用多少个离散数值记录声音，例如 16 kHz 表示每秒 16,000 个采样点。 | 音频采样点与导航行动步分别计数，一次观测可能包含一整段声音。 |
| 房间脉冲响应 | Room Impulse Response，RIR | 描述一次短促激励从声源传到接收位置时，怎样被环境延迟、反射和改变。 | RIR 同时依赖声源、接收者和场景条件，同一房间的不同位置会有不同响应。 |
| 混响 | Reverberation | 声音在环境中多次反射，形成原始发声之后持续衰减的尾部。 | 目标停止发声后仍可能短暂存在混响，其他声源和背景噪声也可能继续出现。 |
| 短时傅里叶变换 | Short-Time Fourier Transform，STFT | 把声音切成重叠的短窗口，逐窗查看包含哪些频率成分。 | 窗口长度、FFT 长度和帧移分别决定截取长度、变换点数和滑动间隔。 |
| 频谱图 | Spectrogram | 用二维图展示声音的频率成分如何随时间变化。 | 色彩可以表示幅度、幅度平方或对数值，阅读图例与预处理才能确认数值含义。 |
| 双耳时间差 | Interaural Time Difference，ITD | 同一声音到达左右接收通道的时间存在差别，可帮助判断来向。 | 时间差的正负依赖左右相减顺序，使用公式前应确认约定和单位。 |
| 双耳声级差 | Interaural Level Difference，ILD | 用左右通道的强度差异提供方向相关线索。 | 基于幅度比常用 $20\log_{10}$，基于功率比常用 $10\log_{10}$，两者需与量的定义一致。 |
| 双耳相位差 | Interaural Phase Difference，IPD | 比较同一个时频单元中，左右复数频谱的相位。 | 相位差按 $2\pi$ 周期取值，单频相位线索可能有歧义，低能量单元通常更不稳定。 |

先看声音与 RIR 的卷积关系，再把波形与 STFT 图对应起来。SoundSpaces 的官方频谱传感器使用双通道幅度谱、均值降采样和 `log1p`，其他差分特征的使用取决于模型设计。[房间响应图解](reading-guide.md#rir) · [声音表示图解](method-details.md#audio-representations) · [官方频谱计算](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/soundspaces/tasks/nav.py)

<a id="spatial"></a>
## 视觉与空间表示

| 中文术语 | 英文或缩写 | 白话解释 | 容易混淆的边界 |
| --- | --- | --- | --- |
| 彩色图像 | RGB Image | 以红、绿、蓝三个通道记录智能体当前看到的外观。 | RGB 的像素值记录颜色，几何距离需要其他传感器或模型估计。 |
| 深度图 | Depth Map | 给图像中的像素附上相应的几何距离信息。 | 深度可能由仿真器、深度传感器或估计模型产生，距离定义与可用性需按协议核对。 |
| 位姿 | Pose | 同时描述智能体处于哪里，以及面向哪个方向。 | 位姿可由仿真器提供或通过里程计估计，精度、坐标约定与输入权限需要说明。 |
| 自身与固定坐标系 | Egocentric / World Frame | 前者以当前智能体为参考，后者在一个固定空间参考下表示位置。 | 固定目标在自身坐标下也会随智能体转向而改变位置，跨时刻比较前需对齐参考系。 |
| 占据地图 | Occupancy Map | 把空间划成小区域，记录其中哪里可能被障碍物占据。 | 占据值、已观测自由区域和未知区域的含义应按地图定义区分。 |
| 路点 | Waypoint | 为实现长期目标而暂时选择的中间目的地。 | 路点的可达性与局部路径由规划器检查，路点位置可以由模型预测。 |
| 测地距离 | Geodesic Distance | 在可通行空间内，考虑障碍后两处之间最短路径的长度。 | 两点间的欧氏距离只由几何坐标决定，隔墙等情况会改变可通行路径长度。 |
| 多模态地图 | Multimodal Map | 将视觉、声音或语言相关特征关联到空间位置，供后续查询与导航使用。 | 查询评分要结合编码器、空间投影和可达性解释，地图特征通常带有估计误差。 |

AV-WaN 提供路点执行与地图更新的实现入口，AVLMaps 展示多模态信息如何写入空间地图。[路点规划图解](method-details.md#hierarchical-waypoints) · [AV-WaN 执行逻辑](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_wan/mapnav_env.py) · [AVLMaps](https://github.com/avlmaps/AVLMaps)

<a id="model"></a>
## 模型与学习

| 中文术语 | 英文或缩写 | 白话解释 | 容易混淆的边界 |
| --- | --- | --- | --- |
| 编码器 | Encoder | 把原始声音、图像等观测转换成模型便于处理的特征。 | 编码器输出的维度与特征含义由模型决定，通常需要后续模块完成目标判断或动作选择。 |
| 嵌入表示 | Embedding | 用一组数值表示声音、图像区域或其他输入的内容。 | 将输入拆成多个 token 时，每个 token 都可对应一个嵌入，token 的单位需看模型定义。 |
| 跨模态注意力 | Cross-Modal Attention | 用一种模态的查询去匹配另一种模态的特征，再按权重汇总信息。 | softmax 得到的是归一化汇聚权重，目标位置概率需要具有相应任务定义的预测输出。 |
| 目标信念 | Goal Belief | 用当前证据表示模型对目标类别、位置等信息的估计。 | belief 可以是分类分数或位置向量，是否归一化及如何解释不确定性需看具体实现。 |
| 历史记忆 | Memory | 保存先前的观测特征或状态，使当前决策能利用过去发生的事情。 | 记忆可用隐状态、外部特征序列或显式地图表示，读取范围和更新方式需要说明。 |
| 策略 | Policy，$\pi$ | 根据观测和历史状态，决定下一步采取哪个行动。 | 策略可以输出动作分布或确定性行动，评测时采用采样还是最大分数选择应记录。 |
| 部分可观测马尔可夫决策过程 | Partially Observable Markov Decision Process，POMDP | 描述环境状态无法直接完整观察、需要依据观测与历史选择行动的问题。 | 当前观测与完整状态各自表示不同信息，实际模型可用记忆近似汇总历史证据。 |
| 强化学习 | Reinforcement Learning，RL | 通过与环境交互得到的奖励，学习能提高累计回报的行动方式。 | 奖励函数定义训练目标，成功率、SPL 等指标定义评测口径，两者分别核对。 |
| 近端策略优化 | Proximal Policy Optimization，PPO | 利用采集的行动轨迹更新策略，通过裁剪等机制抑制过大的策略变化。 | PPO 描述优化方法，奖励、网络结构、观测输入与训练预算仍由具体方案选择。 |

SAVi 的实现有助于对照目标 belief、记忆与位姿编码。理解优化流程时，可再查看 SoundSpaces 的 PPO 训练基线。[SAVi 目标表征](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/ppo/policy.py) · [SAVi 场景记忆](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/models/smt_state_encoder.py) · [策略学习图解](method-details.md#embodied-learning-loop)

<a id="evaluation"></a>
## 评测与泛化

| 中文术语 | 英文或缩写 | 白话解释 | 容易混淆的边界 |
| --- | --- | --- | --- |
| 成功率 | Success Rate，SR | 在全部评测回合中，有多少比例满足成功条件。 | 成功条件可能包含 STOP、距离阈值或其他任务要求，比较数值前需统一这些条件。 |
| 路径效率加权成功率 | Success weighted by Path Length，SPL | 对成功回合按实际路径相对最短路径的效率计分，再对全部回合求平均。 | 失败回合贡献零分，SPL 同时受成功比例与成功路径效率影响。 |
| 软路径效率分数 | SoftSPL | 用朝目标取得的距离进展替代二值成功，再结合路径效率计分。 | 不同实现的进展项和边界处理需核对，解释结果时应同时查看 SR 和 SPL。 |
| 目标距离 | Distance to Goal，DTG | 记录智能体当前或结束时距离目标还有多远。 | 测地距离、欧氏距离以及到目标点或观察点集合的距离，需要写清具体定义。 |
| 已见与未见场景 | Seen / Unseen Scenes | 描述某个环境是否出现在训练场景集合中。 | 同一场景中的新起点仍可能属于已见场景，新回合与新场景的概念分别记录。 |
| 已听与未听声音 | Heard / Unheard Sounds | 描述测试声音是否属于训练时使用的声音集合。 | 声音集合可以按录音样本或类别划分，未听样本与未见类别需要分别确认。 |
| 训练、验证与测试划分 | Train / Validation / Test Split | 分别用于学习参数、选择方案和评价选定模型的数据划分。 | 每个集合的场景、声音与回合重叠规则要看协议，模型选择依据应与最终测试结果分开记录。 |
| 消融实验 | Ablation Study | 在控制其他条件的情况下移除或替换某个部分，观察结果如何变化。 | 同时改变网络、数据或预算会影响结论归因，需要比较具体改动和重复实验的波动。 |

指标的数学定义应与评测代码核对。仓库的路径示例解释了 SR 与 SPL 的关系，泛化图解说明了场景划分与声音划分的组合方式。[SR / SPL 示例](reading-guide.md#metric-example) · [泛化协议图解](method-details.md#generalization-protocol) · [Habitat 指标实现](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)

<a id="symbols"></a>
## 常见数学符号

下表按本仓库的公式整理为 10 组。不同论文可能复用同一个字母，阅读时先确认当前公式的定义，再对照变量的形状和单位。

| 符号 | 常见含义 | 读公式时怎样理解 |
| --- | --- | --- |
| $s[n],x_L[n],x_R[n]$ | 声源波形与左右接收波形 | $n$ 是离散采样点索引，接收波形包含传播产生的变化。 |
| $h_L,h_R,\ast$ | 左右 RIR 与卷积运算 | $s\ast h_L$ 表示用传播响应改变声源信号，卷积会综合多个时间延迟的贡献。 |
| $X_e(m,k)$ | 通道 $e$ 的复数 STFT | $m$ 对应声音窗口，$k$ 对应频率格，$e$ 通常取 $L$ 或 $R$。 |
| $W,N,H$ | 窗口长度、FFT 长度与帧移 | 本仓库频谱示例为 $400,512,160$ 个采样点，16 kHz 下窗口为 25 ms、帧移为 10 ms。 |
| $Q,K,V,d_k$ | 注意力的查询、键、值及键向量维度 | $QK^\top$ 产生匹配分数，沿键所在的序列维度归一化，再对 $V$ 加权。 |
| $m_t$ | 第 $t$ 次交互时的记忆状态 | 下标 $t$ 表示交互步，STFT 中的 $m$ 则表示音频窗口索引。 |
| $R_t,t_t$ | 坐标旋转与平移 | 在本仓库的对齐示例中，$R_t$ 将接收者坐标转换到固定参考系，$t_t$ 是其在该参考系中的位置。 |
| $p_g^{\mathrm{world}},\Delta p_t^{\mathrm{ego}}$ | 固定参考系中的目标位置与自身坐标下的目标相对位移 | 固定目标满足 $p_g^{\mathrm{world}}=R_t\Delta p_t^{\mathrm{ego}}+t_t$，运动后需要使用新的位姿。 |
| $\pi(a\mid o,m)$ | 给定观测和记忆的动作分布 | $a$ 为候选行动、$o$ 为观测、$m$ 为记忆，具体实现也可能采用其他状态表示。 |
| $S_i,l_i,p_i$ | 第 $i$ 回合的成功标记、最短路径长度与实际路径长度 | 当 $l_i>0$ 时，常见单回合 SPL 为 $S_i l_i/\max(p_i,l_i)$，然后对评测回合取平均。 |

同一符号在不同章节可能承担不同角色。例如 SPL 公式中的 $N$ 是回合数量，STFT 公式中的 $N$ 是变换点数。类似地，注意力图里的 $a_t$ 表示音频嵌入，策略公式中的 $a$ 表示动作。公式附近的定义决定其含义。[STFT 与注意力](method-details.md#audio-representations) · [坐标对齐](method-details.md#semantic-goal-memory) · [指标计算](reading-guide.md#metric-example)

<a id="faq"></a>
## 新手问答

### 声音更大，就说明目标更近吗？

接收幅度同时受发声强度、传播距离、墙壁遮挡、反射和接收者朝向影响。一台较远但音量很高的设备，也可能比近处轻声发出的声音更响。判断空间关系时，可以结合双耳差异、混响结构、视觉和移动后的多次观测，同时查看论文是否对源音量做了归一化。[双耳声音与 RIR](../README.md#binaural) · [声学配置](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)

### 语义导航里的目标类别，是提前告诉模型的吗？

先查论文的观测定义与代码配置。有些设置由模型从声音预测类别，有些设置提供类别、语言或其他目标提示。SAVi 的官方代码同时涉及类别输入配置与 `CategoryBelief` 等预测表示，实际实验启用哪一项需要结合对应配置判断。整理笔记时，可把“目标如何指定”和“策略实际读取什么”各写一行。[SAVi 策略实现](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/ppo/policy.py)

### 做视听导航时，深度、位姿和完整地图都能直接使用吗？

这些信息的可用性由任务协议决定。阅读模型输入时，逐项记录 RGB、深度、位置、朝向、里程计和地图的来源。仿真器可能使用真实目标距离计算奖励，同时只向策略提供规定的传感器观测，训练辅助信息与决策输入需要分别查看。[SoundSpaces 配置与基线](https://github.com/facebookresearch/sound-spaces) · [奖励与任务环境](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/common/environments.py)

### 目标已经不发声，模型还能继续找吗？

如果此前已经获得位置或语义线索，模型可以保留它们，并结合当前视觉与自运动更新搜索方向。固定目标下，已估计的目标位置还能转换到新的自身坐标系。能否最终找到目标取决于先前信息的可靠性、位姿误差、障碍与目标是否移动，需查看论文的声音持续时间和成功率实验。[语义目标与记忆](method-details.md#semantic-goal-memory) · [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)

### “未听过的声音”是否意味着一种从未学过的声音类别？

需要先确定声音集合的划分单位。训练使用电话铃声录音 A，测试使用电话铃声录音 B，可以构成未听录音样本，类别仍然是电话铃声。若测试关注训练中完全未出现的发声类别，则涉及类别层面的泛化。论文中的 heard / unheard 标签应与它的数据划分说明一起阅读。[声音与场景泛化](method-details.md#generalization-protocol) · [AV-WaN 测试配置入口](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)

### 注意力图中一个区域权重为 0.594，可以当作目标在那里有 59.4% 的概率吗？

图中的 0.594 是视觉值向量参与本次加权汇总的系数，来自查询与键的匹配分数经 softmax 归一化。把数值解释为目标位置概率，需要定义对应的位置预测任务及概率输出，并检查模型的训练与校准方式。注意力图的作用可以结合目标定位结果和消融实验进一步分析。[跨模态注意力图解](method-details.md#cross-modal-attention)

### 两个方法成功率一样，为什么 SPL 还会相差很多？

因为成功到达时走过的路也参与 SPL 计分。假设最短路径为 4 m，一次成功回合走 4 m，其 SPL 为 1，另一次成功回合走 8 m，其 SPL 为 0.5。两个回合都计入成功，路径效率不同。比较模型时，还需确保成功条件、场景、目标与评测回合协议一致。[三条路径的计分示例](reading-guide.md#metric-example)

### 现在只想读懂综述，应该先读哪里、记什么？

先用入门教程理解一次完整回合，再看 SoundSpaces 的任务与声音生成，随后选择 AV-WaN 的路点规划或 SAVi 的语义记忆。每篇先写下五项内容——目标如何指定、策略收到哪些观测、采取什么动作、怎样判定成功、实验采用什么场景与声音划分。完成这五项后，再看模型的新模块和实验表中的改进，遇到公式可返回本页符号表。[从零入门](beginner-guide.md) · [阅读指南](reading-guide.md) · [论文入口](../README.md#papers)

回到资料首页，或继续按图解检查模型内部的信息流。[资料首页](../README.md) · [关键方法图解](method-details.md)
