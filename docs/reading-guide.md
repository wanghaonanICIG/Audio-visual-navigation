# 视听导航阅读指南

视听导航研究智能体如何结合声音、视觉和行动，在三维环境中定位目标、选择路径并决定何时停止。声音提供空间和语义线索，视觉提供障碍物、可通行区域和物体信息，历史观测帮助处理遮挡与声音中断。SoundSpaces 和 Semantic Audio-Visual Navigation 是理解任务设置的两个起点。[SoundSpaces](https://github.com/facebookresearch/sound-spaces) · [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)

## 任务与方法框架

下面展示常见的信息流。具体模型可能采用端到端策略、显式地图或分层规划。

```mermaid
flowchart LR
    E[三维环境] --> A[双耳声音]
    E --> V[RGB 或深度观测]
    A --> F[空间与语义表征]
    V --> F
    F --> M[融合与历史记忆]
    G[任务目标或语言提示] --> M
    M --> P[定位与路径决策]
    P --> X[移动、转向或停止]
    X --> E
```

| 任务设置 | 智能体需要解决的问题 | 阅读入口 |
| --- | --- | --- |
| AudioGoal | 根据声音和视觉定位声源并导航到目标 | SoundSpaces / AV-Nav |
| Semantic AudioGoal | 将声音语义、目标类别和位置估计用于寻找发声对象，处理声音间歇或停止后的搜索 | SAVi、SAVN-CE |
| 带干扰声的导航 | 在多个声音或背景噪声中识别目标并保持导航能力 | SAAVN、ENMuS |
| 移动声源导航 | 随声源位置变化持续更新目标估计和追踪策略 | DAV-Nav |
| 语言辅助与多模态目标导航 | 使用语言交互、地图或多模态提示消除目标歧义 | AVLEN、AVLMaps、RILA |
| 主动视听感知 | 利用移动改善声源分离，或利用主动回声学习空间表征 | Move2Hear、VisualEchoes |

论文题名、发表信息和作者资源入口集中列于主页。[论文索引](../README.md#papers) · [相关感知工作](../README.md#related)

## 容易混淆的实验条件

**声音是否持续和声源是否移动是两个独立维度。** 前者涉及波形随时间变化、间歇发声与停止发声，后者涉及目标空间坐标变化。整理动态任务时，应同时记录声音播放机制和目标运动机制。DAV-Nav 提供 static_source / dynamic_source 配置，SoundSpaces 则通过声音持续时间和静音状态管理播放。[DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav) · [SoundSpaces 仿真实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py)

**场景泛化与声音泛化分别记录。** seen / unseen scenes 描述环境划分，heard / unheard sounds 描述声音划分。unheard 的具体单位可能是声音样本、发声对象或类别，阅读时需要核对原论文和数据配置。AVLEN 提供 heard、unheard 与 distractor 配置，SA2GVAN 关注未见环境与未听声音的泛化。[AVLEN](https://github.com/merlresearch/avlen) · [SA2GVAN](https://github.com/wwwwwyyyyyxxxxx/SA2GVAN)

**连续导航与连续声学渲染分别记录。** 需要核对智能体的位置与动作空间，以及声音渲染的采样方式。SoundSpaces 2.0 支持连续可配置声学仿真，SAVN-CE 进一步给出连续环境下的语义视听导航任务与方法。[SoundSpaces 2.0](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md) · [SAVN-CE](https://github.com/yichenzeng24/SAVN-CE)

**主动声源分离关注音频恢复质量。** Move2Hear 与 Active Audio-Visual Separation of Dynamic Sound Sources 利用智能体移动改善分离结果，阅读时关注 STFT loss、SI-SDR 等音频指标及其移动预算。[Move2Hear](https://github.com/SAGNIKMJR/move2hear-active-AV-separation) · [动态主动分离](https://github.com/SAGNIKMJR/active-av-dynamic-separation)

## 常见指标

以下定义对应常见的静态目标导航评测。移动目标、多目标和语言交互任务需要进一步记录论文采用的目标距离、交互预算与成功条件。Habitat 的具体实现是核对指标的一个入口。[指标实现](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)

| 指标 | 含义 | 阅读时需要记录 |
| --- | --- | --- |
| SR / Success Rate | 成功 episode 占全部评测 episode 的比例 | 距离阈值、是否要求 STOP、是否限制朝向或目标类别 |
| SPL | 将成功率按实际路径相对最短路径的效率加权 | 最短路径定义、路径单位、成功条件 |
| Distance to Goal | 结束时到目标的距离 | 测地距离或欧氏距离、目标点或任务定义的观察点集合（view points） |
| SoftSPL | 用朝目标前进的程度替代二值成功，再按路径效率加权 | 实现采用的初始距离、终止距离及边界处理 |
| 交互与计算成本 | 动作数、语言查询次数、模型推理调用等成本 | 每回合预算、查询策略、计算平台和计时口径 |

对包含 $N$ 个 episode 的静态目标任务，设 $S_i$ 为第 $i$ 个 episode 的成功标记，$l_i$ 为起点到目标的最短路径长度，$p_i$ 为实际路径长度，则常见定义为

$$
\mathrm{SR}=\frac{1}{N}\sum_{i=1}^{N}S_i,
\qquad
\mathrm{SPL}=\frac{1}{N}\sum_{i=1}^{N}S_i\frac{l_i}{\max(p_i,l_i)}.
$$

上述表达式假定最短路径长度为正。任务实现应明确处理起点已处于目标区域等边界情况。Habitat 的常见成功条件要求调用 STOP 且目标距离低于阈值，具体实验仍以其任务配置为准。[SPL 评测参考](https://arxiv.org/abs/1807.06757) · [Habitat Success 与 SPL 实现](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)

## 如何整理可比较的结果

提取论文结果时，建议同时记录以下信息，使表格中的数值具备足够的实验上下文。

| 维度 | 建议记录的内容 |
| --- | --- |
| 场景 | Replica / Matterport3D / 其他场景，训练与测试划分 |
| 声音 | 声音样本或类别划分，持续时间，干扰声数量和噪声设置 |
| 目标 | 静态或移动声源，单目标或多目标，语义提示的提供方式 |
| 观测 | RGB、深度、双耳音频、位姿、里程计、目标类别或语言 |
| 动作 | 离散或连续动作，步长、转角、碰撞处理和回合预算 |
| 仿真 | Habitat / SoundSpaces 版本，声学渲染方式和配置 |
| 训练 | 训练场景、预训练数据、外部模型与训练步数 |
| 评测 | 成功阈值、STOP 条件、评测 episode 数、随机种子与方差 |

SoundSpaces 1.0 和 2.0 产生的脉冲响应存在差异，SAVi 官方也记录了 Habitat 版本变化带来的评测差异。这些信息应随结果一同保存。[SoundSpaces](https://github.com/facebookresearch/sound-spaces#soundspaces-20) · [SAVi 版本说明](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)

## 建议阅读顺序

1. **建立任务概念。** 阅读 SoundSpaces，了解 AudioGoal、双耳观测、场景与声学渲染之间的关系。[2020 年论文](../README.md#2020)
2. **理解规划、语义与记忆。** 对照 AV-WaN 的路点决策和 SAVi 的目标表征与外部记忆。[2021 年论文](../README.md#2021)
3. **阅读鲁棒性与泛化。** 从 SAAVN、AV-GeN、SA2GVAN 到 ENMuS，逐项记录干扰声、未听声音及多声源条件。[2022 年论文](../README.md#2022) · [2023 年论文](../README.md#2023) · [2025 年论文](../README.md#2025)
4. **按目标选择拓展。** 语言与多模态提示可读 AVLEN、AVLMaps、RILA，动态目标可读 DAV-Nav，连续空间任务可读 SoundSpaces 2.0 和 SAVN-CE。[论文索引](../README.md#papers)

## 综述笔记模板

每篇论文可记录以下项目，形成后续综述写作的证据。

- 完整题名、作者、发表版本和官方链接。
- 任务目标、输入模态、目标移动与声音播放条件。
- 核心表示、模态融合方式、记忆结构、定位或规划方法。
- 场景、声音划分、训练资源、对比基线和评测指标。
- 论文报告的结果、对应表格或章节，以及消融实验支持的结论。
- 作者讨论的局限，以及阅读者有证据支持的疑问。
- 代码、数据、权重各自的公开状态和核对日期。

回到资料首页。[Awesome Audio-Visual Navigation](../README.md)
