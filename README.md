# Awesome Audio-Visual Navigation

**视听导航论文、数据集与开源资源索引**

本仓库面向视听具身导航（Audio-Visual Embodied Navigation），收集利用声音、视觉与行动完成目标搜索和导航的研究。采用中文导读、英文论文原题、年份索引和主题标签，帮助开展文献阅读与综述写作。

当前收录文献覆盖 **2019–2026**，最近增补日期为 **2026-12-01**。条目以作者和机构公开的论文信息、代码仓库及项目资料为依据，后续可通过 Issue 或 Pull Request 补充。

目前索引 **44 篇论文**，包括 19 篇直接视听导航研究、6 篇主动感知相关工作和 19 篇强化学习与智能体选读，另收录持续学习研究项目。参考文献文件提供 **37 条 BibTeX**。[论文索引](#papers) · [强化学习与智能体](#rl-agents) · [引用文件](references.bib)

**第一次接触这个方向，可以从零基础入门开始。** 先看一个完整导航回合，再理解传感器、记忆与规划，最后按精读卡阅读原始论文。入门材料更新于 **2026-12-01**，可以在不运行代码的情况下完成阅读与自测。[零基础入门](docs/beginner-guide.md) · [术语速查](docs/glossary.md) · [六篇核心论文精读](docs/paper-reading-path.md)

## 目录

- [新手从这里开始](#start-here) · [完整导航回合](docs/beginner-guide.md#first-episode) · [术语与问答](docs/glossary.md)
- [研究范围与主题](#scope)
- [原理图解](#principles) · [感知与行动](#perception-loop) · [双耳声音](#binaural) · [任务条件](#task-conditions)
- [重要方法细节](#method-details) · [11 张详细图解](docs/method-details.md)
- [入门与综述阅读](#reading)
- [论文索引](#papers) · [2026](#2026) · [2025](#2025) · [2024](#2024) · [2023](#2023) · [2022](#2022) · [2021](#2021) · [2020](#2020) · [2019](#2019)
- [主动感知与相关方向](#related)
- [强化学习与智能体](#rl-agents) · [19 篇专题选读](docs/rl-and-agents.md)
- [仿真平台、数据集与基准](#resources)
- [核验说明与引用](#verification)
- [参与贡献](#contributing)

<a id="start-here"></a>
## 新手从这里开始

### 先用一次导航理解整个问题

![智能体在四个阶段绕过墙壁寻找固定声源，声音停止后利用记忆继续导航，最终到达目标并调用STOP](assets/figures/first-navigation-episode.png)

从左上到右下阅读。声音提供目标线索，视觉帮助寻找通道，历史信息支持静音后的搜索，最后由策略决定何时停止。图中每格为 1 m，路线长 $3+4+3=10$ m。完整地图与红星用于解释场景，策略能读取什么信息由任务配置决定。入门教程会逐阶段说明这个例子，并据此手算 SR 与 SPL。[完整回合解读](docs/beginner-guide.md#first-episode) · [计分练习](docs/beginner-guide.md#evaluation)

### 再分清资源和算法各自的作用

![场景、仿真与声学、任务回合、导航方法和评测的职责，以及声音样本与RIR卷积生成双耳观测的关系](assets/figures/ecosystem-layers.png)

Replica 和 Matterport3D 提供场景，Habitat 与 SoundSpaces 提供仿真及任务支持，AV-Nav、AV-WaN、SAVi 等方法根据观测选择行动。声音文件描述发声内容，RIR 描述相应位置的传播响应，两者共同生成接收声音。先了解这些职责，再阅读模型结构和实验配置。[资源分工解读](docs/beginner-guide.md#ecosystem) · [四类任务的目标提示](docs/beginner-guide.md#task-map) · [策略实际知道什么](docs/beginner-guide.md#observations)

### 按需要选择阅读材料

| 阅读顺序 | 材料 | 你能学到什么 |
| --- | --- | --- |
| 1 | [零基础入门](docs/beginner-guide.md) | 六个基本词、完整回合、四张基础图、训练奖励与指标算例，以及六道自测 |
| 随时查阅 | [术语与新手问答](docs/glossary.md) | 42 个术语、10 组常见符号和八个常见疑问 |
| 2 | [关键方法图解](docs/method-details.md) | 用 11 张图理解频谱、注意力、记忆、规划、追踪和交互 |
| 3 | [核心论文精读路线](docs/paper-reading-path.md) | 六篇精读卡、18 个阅读问题、一份定性笔记和消融结果练习 |
| 4 | [实验与指标阅读指南](docs/reading-guide.md) | 核对任务条件、SR / SPL、泛化划分与可比较的实验设置 |

建议先按 SoundSpaces → AV-WaN → SAVi 理解任务、路点和记忆，再阅读 SoundSpaces 2.0、AVLEN 与 AVLMaps。精读路线提供每篇需要寻找的输入定义、模块关系和实验证据。[分单元阅读安排](docs/beginner-guide.md#study-plan) · [六篇精读卡](docs/paper-reading-path.md#core-papers)

<a id="scope"></a>
## 研究范围与主题

视听导航中的声音可以帮助估计声源方向、距离和语义，视觉有助于识别可通行区域、障碍物与候选目标。智能体需要将这些观测与历史信息结合，决定移动、探索或停止。SoundSpaces、SAVi 和 AVLMaps 分别提供声源导航、语义导航以及多模态地图等研究入口。[SoundSpaces](https://github.com/facebookresearch/sound-spaces) · [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi) · [AVLMaps](https://github.com/avlmaps/AVLMaps)

| 主题 | 关注问题 | 代表工作 |
| --- | --- | --- |
| 基础任务与声学仿真 | 双耳观测、声音传播、三维场景与导航任务 | Look, Listen, and Act、SoundSpaces、SoundSpaces 2.0 |
| 路点与规划 | 局部行动、目标位置估计和长程路径决策 | AV-WaN、DAV-Nav |
| 语义目标与记忆 | 发声对象语义、历史观测与静音后的搜索 | SAVi、SAVN-CE |
| 噪声、干扰与泛化 | 未听声音、未见场景和多声源条件 | SAAVN、AV-GeN、SA2GVAN、ENMuS |
| 语言与多模态决策 | 语言辅助、跨模态地图、零样本推理 | AVLEN、AVLMaps、RILA、RAO-Nav |
| 主动感知与声学行为 | 移动策略、主动回声与噪声感知规划 | VisualEchoes、Move2Hear、ANAVI |
| 强化学习与世界模型 | 交互预算、动作预测、探索与分层策略 | DD-PPO、DreamerV3 / V4、TD-MPC2、Plan2Explore、Director |
| 具身智能体与策略适配 | 视觉语言导航、经验记忆、技能与后训练 | NaVILA、Uni-NaVid、GOAT-Bench、ReAct、RL4VLA |

<a id="principles"></a>
## 原理图解

<a id="perception-loop"></a>
### 从感知到行动

![视听导航闭环，声音与视觉经编码和记忆进入决策，移动改变下一时刻的观测，STOP 结束回合](assets/figures/navigation-loop.png)

**读图顺序从左到右，再沿反馈箭头返回。** 声音编码器提取空间与声音语义线索，视觉编码器提取场景、物体和可通行区域信息。融合模块结合当前观测与历史状态，支持目标估计、路点选择或动作决策。移动和转向会改变下一时刻的观测，STOP 则结束当前回合。

图中展示概念性信息流，具体实现可以合并模块。AV-Nav 学习导航策略，AV-WaN 显式选择中间路点，SAVi 引入目标表征与外部记忆。语言或目标提示是否可用，由任务定义决定。[AV-Nav](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav) · [AV-WaN](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan) · [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)

<a id="binaural"></a>
### 声音如何提供空间线索

![声源经直达与反射路径到达左右耳，接收信号存在时间与幅度差，底部给出双耳卷积模型](assets/figures/binaural-acoustics.png)

- **看两路信号的相对到达时间。** 图中声源位于接收者左侧，直达声较早到达左通道。定义时间差为 $\Delta t=t_R-t_L$，该示例中时间差为正。
- **看幅度与反射尾部。** 双耳声级差能够提供方向线索，场景中的遮挡、材料和混响也会改变接收信号。定位通常还需要结合视觉与移动产生的新观测。
- **看底部的卷积关系。** $s$ 是声源波形，$h_L,h_R$ 是给定声源与接收者姿态下的左右通道房间脉冲响应，$n_L,n_R$ 表示附加噪声，星号表示卷积。声源或接收者移动后，相应声学响应需要更新。

图中的传播路径与波形为教学构造示例。SoundSpaces 的声学传感器和卷积实现提供对应的仿真原理，阅读指南进一步展示官方教程保存的 RIR 波形。[SoundSpaces 2.0](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md) · [声音生成实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py) · [RIR 图解](docs/reading-guide.md#rir)

<a id="task-conditions"></a>
### 如何阅读不同任务条件

![四种典型条件，分别为持续声音、间歇声音、移动声源和带干扰声的指定目标导航](assets/figures/task-conditions.png)

**先看目标位置，再看声音时间轴。** 上排保持目标位置固定，红色时间格表示发声，空白格表示静音。下排左图展示目标从 S1 移动到 S2、S3，智能体需要持续更新估计。下排右图中的 S 是任务指定目标，D1、D2 为同时发声的干扰源。

这些条件可以组合，例如移动目标也可能间歇发声。图中星形标记用于解释实验中的声源位置，策略可获得的观测由任务协议规定。图示的反复发声与静音是一种一般设定，具体论文还可能采用一次发声结束后持续静音的设置。[DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav) · [SoundSpaces 任务实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/tasks/semantic_audionav_task.py)

更多图解介绍静音后的记忆与规划，以及成功率和路径效率如何计分。[记忆与地图](docs/reading-guide.md#memory-map) · [SR / SPL 路径示例](docs/reading-guide.md#metric-example)

<a id="method-details"></a>
## 重要方法细节

从下面四张图进一步理解模型输入、融合计算、局部规划和地图检索。完整指南包含 **11 张细节图**，逐图介绍信号与坐标定义、信息流、数值示例及对应研究。本仓库目前共收录 **22 张入门、原理与方法图片**。[关键方法图解](docs/method-details.md) · [图像来源](assets/figures/SOURCES.md)

### 双耳波形怎样变成模型输入

![双耳构造波形经过STFT形成共用色标的幅度谱，右侧列出对数幅度、双耳声级差与相位差](assets/figures/audio-representations.png)

左侧比较左右通道的时间与幅度变化，中间展示由波形实际计算得到的 STFT，右侧列出可供模型使用的表示。示例使用 25 ms 窗口、10 ms 帧移和 512 点 FFT。阅读时注意区分窗口长度、变换长度与帧移，并核对模型是否保留相位信息。[频谱参数与公式](docs/method-details.md#audio-representations) · [SoundSpaces 音频观测](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/soundspaces/tasks/nav.py)

### 跨模态注意力如何选择视觉信息

![音频查询与四个视觉区域的键计算相似度，经softmax归一化后对视觉值向量加权汇总](assets/figures/cross-modal-attention.png)

沿“音频查询 → 与视觉区域匹配 → softmax → 加权汇总”阅读。图中四个权重约为 0.044、0.120、0.242、0.594，总和为 1。该图解释通用的注意力计算，具体模型的查询来源、历史输入和多头结构需要继续对照论文。[注意力公式与读图说明](docs/method-details.md#cross-modal-attention) · [PyTorch 注意力实现](https://github.com/pytorch/pytorch/blob/main/torch/nn/modules/activation.py)

### 为什么在目标与动作之间设置路点

![地图上用中间路点引导避障路径，右侧给出高层路点选择、局部控制、观测与地图更新循环](assets/figures/hierarchical-waypoints.png)

先关注当前路点 $w_1$ 及其蓝色局部路径，再看后续路点 $w_2$。高层选择阶段性目的地，局部规划器据此执行动作，并利用新观测更新地图。AV-WaN 的局部循环还会检查路点是否到达、是否可达及回合是否结束。[路点执行细节](docs/method-details.md#hierarchical-waypoints) · [AV-WaN 实现](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_wan/mapnav_env.py)

### 多模态查询怎样变成导航目标

![视听信息写入空间地图，查询与兼容特征计算相似度，选择候选位置后沿可通行路径导航](assets/figures/multimodal-map-query.png)

左侧建立带位置的多模态表示，中间将查询与兼容的地图特征匹配，右侧把候选位置交给路径规划。0.92、0.60、0.18 是教学构造的相似度，绿色路线展示目标检索后仍需处理障碍。俯视网格帮助理解 AVLMaps 三维地图中的空间关系。[地图与检索公式](docs/method-details.md#multimodal-map-query) · [AVLMaps](https://github.com/avlmaps/AVLMaps)

### 全部细节图索引

| 图解主题 | 重点观察的细节 |
| --- | --- |
| [双耳波形与时频特征](docs/method-details.md#audio-representations) | 窗口、帧移、幅度谱、ILD 与 IPD |
| [跨模态注意力](docs/method-details.md#cross-modal-attention) | Q / K / V、相似度、归一化与加权汇总 |
| [语义目标与历史记忆](docs/method-details.md#semantic-goal-memory) | 类别、位置、自运动对齐与静音后的决策 |
| [分层路点规划](docs/method-details.md#hierarchical-waypoints) | 当前路点、局部避障与重新决策 |
| [多声源目标判断](docs/method-details.md#multi-source-grounding) | 声音混合、目标提示与候选区域 |
| [连续声学渲染](docs/method-details.md#continuous-acoustics) | 预计算节点索引、连续位姿与 RIR 更新 |
| [移动声源追踪](docs/method-details.md#moving-source-tracking) | 坐标系、位置预测与新观测修正 |
| [多模态地图检索](docs/method-details.md#multimodal-map-query) | 兼容特征、候选评分与可达路径 |
| [语言询问策略](docs/method-details.md#language-query-policy) | 询问时机、外部答复与交互预算 |
| [策略训练与独立评测](docs/method-details.md#embodied-learning-loop) | 交互轨迹、奖励、PPO 与固定参数评测 |
| [场景与声音泛化](docs/method-details.md#generalization-protocol) | 四种测试组合、声音样本与类别划分 |

<a id="reading"></a>
## 入门与综述阅读

- **从基础到原始论文。** 零基础教程串起完整回合与模型模块，术语表提供快速查询，六篇精读卡帮助组织问题和笔记。[零基础入门](docs/beginner-guide.md) · [术语表](docs/glossary.md) · [精读路线](docs/paper-reading-path.md)
- **任务、方法与指标。** 本仓库的阅读指南介绍任务设置、方法框架、SR / SPL、实验条件和论文笔记模板。[阅读指南](docs/reading-guide.md)
- **重要方法细节。** 用 11 张图进一步理解时频特征、模态融合、目标记忆、规划与交互，配有公式、构造示例和实现入口。[详细图解](docs/method-details.md)
- **声学仿真概念。** 官方 SoundSpaces 2.0 教程展示音频传感器、声源位置与房间脉冲响应的关系。[官方 Notebook](https://github.com/facebookresearch/sound-spaces/blob/main/examples/soundspaces2_quick_tutorial.ipynb) · [API 说明](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)
- **数据组织。** SoundSpaces 官方说明介绍 RIR、场景 metadata、导航 episode 与声音文件的组织方式。[数据说明](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md)
- **引用管理。** 已取得作者公开引用元数据的条目提供 BibTeX，可用于组织阅读笔记与写作引用。[references.bib](references.bib)
- **强化学习与智能体进展。** 从导航策略训练延伸到世界模型、主动探索、语言智能体和 VLA 后训练，每篇说明原任务与视听导航的联系。[专题选读](docs/rl-and-agents.md) · [本轮论文核验记录](docs/paper-verification.md)

<a id="papers"></a>
## 论文索引

条目优先采用已核实的正式发表年份。只核实到预印本信息的工作标注 arXiv，Workshop 单独注明。链接中的“代码”“数据与脚本”“项目”分别描述其实际资源类型。

### 2026

- **RAO-Nav: Probing Omni-Language Models for Zero-shot Semantic Audio-Visual Navigation**（arXiv 2026）。`零样本` `全模态模型`
  研究全模态语言模型的零样本语义视听导航，并用测试时隐空间导航推理增强决策。作者仓库标注 NeurIPS 2026，当前引用信息仍为 arXiv，会议出版信息待补充核对。[论文](https://arxiv.org/abs/2609.32224) · [代码](https://github.com/rikeilong/OmniAV_Nav)

- **Semantic Audio-Visual Navigation in Continuous Environments**（CVPR 2026）。`连续导航` `语义目标` `记忆`
  提出 SAVN-CE 任务与 MAGNet，将目标的空间及语义表征、历史信息和自运动线索用于连续环境中的导航，处理间歇或停止发声的目标。[论文](https://arxiv.org/abs/2603.19660) · [代码](https://github.com/yichenzeng24/SAVN-CE)

### 2025

- **Towards Audio-Visual Navigation in Noisy Environments: A Large-Scale Benchmark Dataset and an Architecture Considering Multiple Sound-Sources**（AAAI 2025）。`多声源` `噪声鲁棒性` `基准`
  提供 BeDAViN 基准与 ENMuS³ 方法，研究背景噪声和多个声源共同存在时的视听导航。[论文](https://ojs.aaai.org/index.php/AAAI/article/view/33608) · [代码与数据说明](https://github.com/ZhanboShiAI/ENMuS)

### 2024

- **CAVEN: An Embodied Conversational Agent for Efficient Audio-Visual Navigation in Noisy Environments**（AAAI 2024）。`对话交互` `噪声鲁棒性`
  通过预算感知策略决定何时向人类或 Oracle 求助，利用双向语言问答应对噪声与间歇声音，并提出 AVN-Instruct 数据。当前收录论文及作者引用记录。[论文](https://ojs.aaai.org/index.php/AAAI/article/view/28167) · [作者引用记录](https://github.com/DragonLiu1995/DragonLiu1995.github.io/blob/master/_bibliography/papers.bib)

- **RILA: Reflective and Imaginative Language Agent for Zero-Shot Semantic Audio-Visual Navigation**（CVPR 2024）。`语言模型` `零样本` `语义导航`
  让语言规划器反思感知误差，并借助房间布局推断与探索建议进行零样本导航。作者项目资源提供方法介绍和网页源码。[论文](https://openaccess.thecvf.com/content/CVPR2024/papers/Yang_RILA_Reflective_and_Imaginative_Language_Agent_for_Zero-Shot_Semantic_Audio-Visual_CVPR_2024_paper.pdf) · [项目](https://rila-savn.github.io/RILA/) · [作者发表记录](https://github.com/MiicheYang/MiicheYang.github.io/blob/main/index.html)

- **Sim2Real Transfer for Audio-Visual Navigation with Frequency-Adaptive Acoustic Field Prediction**（arXiv 2024，作者主页另列 CVPR Embodied AI Workshop 2024）。`Sim2Real` `声场预测`
  研究通过频率自适应声场预测改善视听导航的仿真到真实迁移。当前核实到论文与项目入口，代码公开状态待确认。[论文](https://arxiv.org/abs/2405.02821) · [官方项目](https://vision.cs.utexas.edu/projects/sim2real/) · [作者记录](https://github.com/jordi1215/jordi1215.github.io/blob/main/index.html)

### 2023

- **Audio Visual Language Maps for Robot Navigation**（ISER 2023）。`多模态地图` `开放词汇`
  AVLMaps 将音频、视觉和语言信息写入开放词汇三维地图，通过多模态目标提示实现零样本空间目标导航。[论文](https://arxiv.org/abs/2303.07522) · [代码](https://github.com/avlmaps/AVLMaps)

- **Learning Semantic-Agnostic and Spatial-Aware Representation for Generalizable Visual-Audio Navigation**（IEEE RA-L 2023）。`声音泛化` `空间表征`
  SA2GVAN 通过辅助任务学习语义无关、空间感知的表示，提升在未见场景和未听声音条件下的迁移能力。[论文](https://arxiv.org/abs/2304.10773) · [代码](https://github.com/wwwwwyyyyyxxxxx/SA2GVAN)

- **Catch Me If You Hear Me: Audio-Visual Navigation in Complex Unmapped Environments with Moving Sounds**（IEEE RA-L 2023）。`移动声源` `复杂环境`
  DAV-Nav 研究未知环境中移动声源的追踪与导航，官方实现提供固定或移动声源、不同复杂场景的配置。[论文](https://arxiv.org/abs/2111.14843) · [代码](https://github.com/robot-learning-freiburg/Dav-Nav)

- **Multi-Sense-Rescuer: Multi-Target Audio-Visual Learning and Navigation in Search and Rescue Scenarios**（IROS Learning Robot Super Autonomy Workshop 2023）。`多声源` `多目标访问` `迁移学习`
  将单目标预训练策略迁移到多个发声目的地的访问与路径规划。多个声源是需要访问的目标，任务与单目标加干扰声的设置不同。作者项目页提供论文入口，保留的 ICRA 2024 投稿声明不作为录用依据。[论文入口与项目](https://kksinghal.github.io/multi-sense-rescuer/) · [代码](https://github.com/softsys4ai/Multi-Sense-Rescuer)

### 2022

- **SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning**（NeurIPS 2022 Datasets and Benchmarks Track）。`仿真平台` `连续声学`
  提供连续、可配置的视听声学仿真，支持在空间中设置声源和接收者位置，并模拟相应声学响应。[论文](https://arxiv.org/abs/2206.08312) · [代码](https://github.com/facebookresearch/sound-spaces) · [2.0 文档](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)

- **AVLEN: Audio-Visual-Language Embodied Navigation in 3D Environments**（NeurIPS 2022）。`语言辅助` `查询决策`
  在视听导航过程中引入语言辅助及查询决策，研究视觉、声音与语言如何共同支持具身导航。[论文](https://arxiv.org/abs/2210.07940) · [代码](https://github.com/merlresearch/avlen)

- **Sound Adversarial Audio-Visual Navigation**（ICLR 2022）。`干扰声` `鲁棒性`
  SAAVN 将非目标声源作为对抗干扰，研究存在干扰声音时的稳健视听导航。[论文](https://openreview.net/forum?id=NkZq4OEYN-) · [代码](https://github.com/yyf17/SAAVN)

- **Towards Generalisable Audio Representations for Audio-Visual Navigation**（CVPR 2022 Embodied AI Workshop）。`声音泛化` `音频表征`
  AV-GeN 关注未听声音条件下的表征泛化，并提供用于 AV-Nav 和 AV-WaN 的 AFSO 实现。[论文](https://arxiv.org/abs/2206.00393) · [代码](https://github.com/ShunqiM/AV-GeN)

- **Pay Self-Attention to Audio-Visual Navigation**（BMVC 2022）。`移动声源` `视听融合` `自注意力`
  FSAAVN 通过上下文相关的视听自注意力融合学习追逐移动声源，并研究视觉输入、编码器和融合方式的影响。官方仓库仍标注完整代码待发布。[论文](https://arxiv.org/abs/2210.01353) · [项目](https://yyf17.github.io/FSAAVN/) · [仓库状态](https://github.com/yyf17/FSAAVN)

### 2021

- **Semantic Audio-Visual Navigation**（CVPR 2021）。`语义目标` `外部记忆`
  SAVi 结合声音语义、目标位置预测与外部记忆，支持对发声对象的导航及声音停止后的搜索。[论文](https://arxiv.org/abs/2012.11583) · [代码](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)

- **Learning to Set Waypoints for Audio-Visual Navigation**（ICLR 2021）。`路点` `分层规划`
  AV-WaN 学习视听导航的中间路点，以分层行动组织前往声源的导航过程。[论文](https://arxiv.org/abs/2008.09622) · [代码](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)

### 2020

- **SoundSpaces: Audio-Visual Navigation in 3D Environments**（ECCV 2020）。`AudioGoal` `基础平台`
  在 Matterport3D 与 Replica 三维场景中引入声学模拟和 AudioGoal 任务，提供声学数据及视听导航基线。预印本于 2019 年公开。[论文](https://arxiv.org/abs/1912.11474) · [代码](https://github.com/facebookresearch/sound-spaces) · [AV-Nav](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav)

### 2019

- **Look, Listen, and Act: Towards Audio-Visual Embodied Navigation**（arXiv 2019，按官方仓库引用信息）。`视觉建图` `声源定位`
  结合视觉空间记忆、声源相对位置推断与动态路径规划，并提供 Visual-Audio-Room 数据集与基于 AI2-THOR 的实现。正式会议版本信息待补充核对。[论文](https://arxiv.org/abs/1912.11684) · [代码与数据](https://github.com/zhang-yw/avn)

<a id="related"></a>
## 主动感知与相关方向

以下工作提供移动决策、空间表征和声学行为的相关研究背景，条目注明其优化目标。

![VisualEchoes 官方示意图，机器人发出 3 毫秒扫频，房间中的传播形成左右耳回声，黄色点为场景采样位置](assets/figures/visualechoes-teaser.png)

**VisualEchoes 图解。** 从左下角的 3 ms 扫频信号开始看，主动发出的声音与房间几何结构相互作用，在左上角形成 L、R 两个通道的回声。中央黄色点表示场景采样位置。回声提供与空间结构相关的信息，研究利用这些信息学习视觉空间表征。图源为 Gao 等人的 VisualEchoes 官方项目，采用 CC BY 4.0 许可。[原图与项目说明](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/README.md) · [图像来源记录](assets/figures/SOURCES.md)

- **ANAVI: Audio Noise Awareness using Visuals of Indoor environments for NAVIgation**（CoRL 2024）。`噪声感知` `路径规划`
  从室内视觉估计机器人行动在听者位置产生的噪声，为降低噪声影响的路径规划提供支持。[论文](https://arxiv.org/abs/2410.18932) · [代码](https://github.com/vidhiJain/anavi)

- **Echo-Enhanced Embodied Visual Navigation**（Neural Computation 2023）。`主动回声` `PointGoal` `协作强化学习`
  E3VN 将导航机器人与主动回声探测器的策略放入双流 actor–critic 框架联合优化，利用声学感知辅助到达给定点目标。两个策略分别对应机器人和回声探测器，任务目标是 PointGoal。[论文](https://doi.org/10.1162/neco_a_01579) · [官方项目](https://yyf17.github.io/E3VN/)

- **Measuring Acoustics with Collaborative Multiple Agents**（IJCAI 2023）。`多智能体` `主动探索` `RIR 预测`
  MACMA 让两个机器人协作移动并发射、接收声音，以声学预测精度和空间覆盖引导探索。该工作研究主动声学测量，评价对象包括房间脉冲响应预测。官方仓库目前为占位内容。[论文](https://www.ijcai.org/proceedings/2023/0038.pdf) · [项目](https://yyf17.github.io/MACMA/) · [仓库状态](https://github.com/yyf17/MACMA)

- **Active Audio-Visual Separation of Dynamic Sound Sources**（ECCV 2022）。`主动声源分离` `记忆`
  通过带记忆的移动策略分离随时间变化的目标声音，并改善历史时间步的分离估计，重点评测音频分离质量。[论文](https://arxiv.org/abs/2202.00850) · [代码](https://github.com/SAGNIKMJR/active-av-dynamic-separation)

- **Move2Hear: Active Audio-Visual Source Separation**（ICCV 2021）。`主动感知` `声源分离`
  学习相机与麦克风的移动策略，在有限移动预算内改善目标声源的分离质量。[论文](https://arxiv.org/abs/2105.07142) · [代码](https://github.com/SAGNIKMJR/move2hear-active-AV-separation)

- **VisualEchoes: Spatial Image Representation Learning through Echolocation**（ECCV 2020）。`回声定位` `空间表征`
  利用主动发声产生的回声学习视觉空间表征，官方资源提供 RGB、深度、回声数据与回声生成脚本。[论文](https://arxiv.org/abs/2005.01616) · [数据与脚本](https://github.com/facebookresearch/VisualEchoes)

<a id="rl-agents"></a>
## 强化学习与智能体

专题新增 **19 篇论文**，覆盖基础强化学习与近期智能体研究。每篇给出准确题名、发表版本、论文与官方资源，以及可以连接到视听导航的具体问题。相邻领域的结果按原任务解释，迁移思路注明仍需视听实验验证。[完整专题](docs/rl-and-agents.md) · [版本与资源核验](docs/paper-verification.md)

| 方向 | 代表工作与版本 | 可以带着什么问题阅读 |
| --- | --- | --- |
| 规模化导航强化学习 | DD-PPO，ICLR 2020 | 交互数据量、并行环境与 PPO 训练怎样影响导航策略 |
| 世界模型与探索 | DreamerV3（Nature 2025）、Dreamer4（arXiv 2025）、TD-MPC2（ICLR 2024）、DayDreamer、Director、Plan2Explore | 如何预测行动结果，利用想象轨迹、子目标或新信息学习策略 |
| 视觉语言导航与地图 | NaVILA、Uni-NaVid（RSS 2025），VLFM、GOAT-Bench、ConceptGraphs（2024），VLMaps（2023） | 如何组织语义地图、探索前沿、跨目标记忆和高低层控制 |
| 语言模型智能体 | ReAct、Reflexion、Voyager，2023 | 如何利用新观测、语言反馈与可复用技能更新行动 |
| 机器人策略后训练 | OpenVLA-OFT、RL4VLA、SimpleVLA-RL，2025 起 | 监督初始化与强化学习分别贡献什么，泛化与交互成本怎样评测 |

**建议阅读路径。** 已读 SoundSpaces 的读者可以先看 DD-PPO，再选择世界模型或主动探索。关注语义地图可从 VLMaps、VLFM 读到已有的 AVLMaps，关注长程决策可读 ReAct、Reflexion 与 GOAT-Bench。NaVILA、Uni-NaVid 连接视觉语言模型与导航行动，VLA 后训练部分则介绍操作任务中的监督适配与 RL 思路。[世界模型](docs/rl-and-agents.md#world-models) · [具身导航](docs/rl-and-agents.md#embodied-navigation) · [语言智能体](docs/rl-and-agents.md#language-agents) · [机器人策略学习](docs/rl-and-agents.md#robot-policy-learning)

专题还提供六个可继续研究的问题，例如预测移动后的双耳观测、用信息驱动探索寻找间歇声源、把失败轨迹整理为经验记忆，以及用有限交互适配预训练策略。[研究问题与比较条件](docs/rl-and-agents.md#research-questions)

**持续学习研究项目。** SPARK-AVN 提供 C-AVN 基准及无预先划分任务的持续视听导航实现，包含单声源、多声源设置和持续训练、评测入口。当前未核实到作者列表、论文链接、年份或发表场所，因此作为研究代码项目收录，暂不生成论文引用。持续学习中的分布变化与单个回合内的声源运动需要分别定义。[SPARK-AVN 项目](https://github.com/SheldonWongww/SPARK-AVN)

<a id="resources"></a>
## 仿真平台、数据集与基准

| 资源 | 类型 | 用途与获取入口 |
| --- | --- | --- |
| SoundSpaces 1.0 | 声学仿真数据与导航任务 | 为 Replica、Matterport3D 提供预计算 RIR 和导航基线。[官方仓库](https://github.com/facebookresearch/sound-spaces) |
| SoundSpaces 2.0 | 连续声学仿真平台 | 支持配置源与接收者位置、场景声学参数并渲染声音。[官方说明](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md) |
| Habitat-Sim / Habitat-Lab | 仿真引擎与具身任务框架 | 分别提供环境仿真，以及任务定义、策略训练和评测等能力。[Sim](https://github.com/facebookresearch/habitat-sim) · [Lab](https://github.com/facebookresearch/habitat-lab) |
| SoundSpaces 任务数据 | RIR、metadata、episode、声音文件 | 阅读场景、声源位置、目标和训练/测试划分之间的对应关系。[数据说明](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md) |
| Replica | 高质量室内三维场景 | 提供几何、纹理、语义与 Habitat 资产，是 SoundSpaces 使用的场景来源之一。[场景与许可说明](https://github.com/facebookresearch/Replica-Dataset) |
| Matterport3D | 真实室内扫描场景 | 提供 RGB-D、相机姿态、网格和语义标注，获取需按官方 Terms of Use 申请。[数据获取说明](https://github.com/niessner/Matterport) |
| HM3D | 大规模三维环境资产 | 提供更多室内场景的网格与纹理，SoundSpaces 安装文档列有相应场景支持。[官方资源](https://github.com/matterport/habitat-matterport-3dresearch) · [场景支持说明](https://github.com/facebookresearch/sound-spaces/blob/main/INSTALLATION.md) |
| Visual-Audio-Room | 视听导航数据 | Look, Listen, and Act 提供的数据集与下载说明。[官方资源](https://github.com/zhang-yw/avn) |
| BeDAViN | 噪声与多声源导航基准 | ENMuS 工作发布的音频基准及对应导航配置。[代码与数据说明](https://github.com/ZhanboShiAI/ENMuS) |
| AVLMaps 数据 | 多模态地图构建数据 | 提供采集姿态、数据生成与音视频地图组织说明。[官方数据说明](https://github.com/avlmaps/AVLMaps) |
| C-AVN / SPARK-AVN | 持续视听导航研究代码与基准 | 提供单声源、多声源、持续训练与评测入口，论文元数据待补。[官方项目](https://github.com/SheldonWongww/SPARK-AVN) |
| GOAT-Bench | 相邻具身导航基准 | 类别名、语言描述与图像目标下的连续多子任务导航，用于研究记忆复用，未包含音频目标。[官方资源](https://github.com/Ram81/goat-bench) |

使用场景、声音、任务数据和模型时，可从各原始资源页面查阅对应许可和获取要求。SoundSpaces 的衍生任务数据许可随其场景来源而异。[SoundSpaces 许可说明](https://github.com/facebookresearch/sound-spaces#license)

<a id="verification"></a>
## 核验说明与引用

本次已读取作者或机构仓库的 README、引用信息、项目网页源码和部分任务定义。arXiv、CVF 等部分外部站点受到当前网络访问限制，对应论文链接依据这些一手资源保留，正文与出版页面的实时访问状态仍待后续核验。

资料整理过程中记录了以下资源状态，便于继续维护。

- DAV-Nav 使用官方仓库明确标注的 IEEE RA-L **2023** 年份。[官方说明](https://github.com/robot-learning-freiburg/Dav-Nav)
- RAO-Nav 保留 arXiv 2026 引用，并注明作者仓库的 NeurIPS 2026 声明。Look, Listen, and Act 保留当前核实到的 arXiv 2019 引用。[RAO-Nav](https://github.com/rikeilong/OmniAV_Nav) · [Look, Listen, and Act](https://github.com/zhang-yw/avn)
- RILA 的会议与题名依据第一作者的公开发表记录，项目链接提供方法介绍与网页源码。[作者记录](https://github.com/MiicheYang/MiicheYang.github.io/blob/main/index.html) · [项目源码](https://github.com/rila-savn/RILA)
- AVLEN README 中部分预训练权重链接仍为占位地址，权重可获取性有待补充确认。[官方仓库](https://github.com/merlresearch/avlen)

引用研究工作时，请使用各论文的正式引用信息。`references.bib` 汇总了当前取得的作者或出版方元数据，其覆盖范围随核实进度更新。[BibTeX](references.bib)

2026-12-01 的增补另附核验记录，说明正式版本与预印本差异、代码公开范围及尚待补充的出版信息。DayDreamer 的引用采用出版方元数据，DreamerV3 使用作者更新后的 Nature 题名，SimpleVLA-RL 保留作者预印本引用并注明仓库的 ICLR 2026 声明。[本轮核验记录](docs/paper-verification.md)

本仓库绘制的原理图使用构造示例解释概念，复用的官方图片在图注中标明作者、出处与许可。完整记录见图像来源说明。[图片来源与许可](assets/figures/SOURCES.md)

<a id="contributing"></a>
## 参与贡献

欢迎补充论文、数据集、教程与作者开源实现，也欢迎修正标题、年份和链接。投稿格式与核验方法见贡献指南。[贡献指南](CONTRIBUTING.md) · [提交 Issue](https://github.com/wanghaonanICIG/Audio-visual-navigation/issues)

仓库组织方式参考 Awesome Causal Reinforcement Learning 的领域导读、年份索引和主题标签结构。[参考仓库](https://github.com/libo-huang/Awesome-Causal-Reinforcement-Learning)
