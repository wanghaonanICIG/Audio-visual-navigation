# Awesome Audio-Visual Navigation

**视听导航论文、数据集与开源资源索引**

本仓库面向视听具身导航（Audio-Visual Embodied Navigation），收集利用声音、视觉与行动完成目标搜索和导航的研究。采用中文导读、英文论文原题、年份索引和主题标签，帮助开展文献阅读与综述写作。

当前收录文献覆盖 **2019–2026**，资料核对日期为 **2026-11-30**。首版以作者和机构公开的论文信息、代码仓库及项目资料为依据，后续可通过 Issue 或 Pull Request 补充。

## 目录

- [研究范围与主题](#scope)
- [入门与综述阅读](#reading)
- [论文索引](#papers) · [2026](#2026) · [2025](#2025) · [2024](#2024) · [2023](#2023) · [2022](#2022) · [2021](#2021) · [2020](#2020) · [2019](#2019)
- [主动感知与相关方向](#related)
- [仿真平台、数据集与基准](#resources)
- [核验说明与引用](#verification)
- [参与贡献](#contributing)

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

<a id="reading"></a>
## 入门与综述阅读

- **任务、方法与指标。** 本仓库的阅读指南介绍任务设置、方法框架、SR / SPL、实验条件和论文笔记模板。[阅读指南](docs/reading-guide.md)
- **声学仿真概念。** 官方 SoundSpaces 2.0 教程展示音频传感器、声源位置与房间脉冲响应的关系。[官方 Notebook](https://github.com/facebookresearch/sound-spaces/blob/main/examples/soundspaces2_quick_tutorial.ipynb) · [API 说明](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)
- **数据组织。** SoundSpaces 官方说明介绍 RIR、场景 metadata、导航 episode 与声音文件的组织方式。[数据说明](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md)
- **引用管理。** 已取得作者公开引用元数据的条目提供 BibTeX，可用于组织阅读笔记与写作引用。[references.bib](references.bib)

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

### 2023

- **Audio Visual Language Maps for Robot Navigation**（ISER 2023）。`多模态地图` `开放词汇`
  AVLMaps 将音频、视觉和语言信息写入开放词汇三维地图，通过多模态目标提示实现零样本空间目标导航。[论文](https://arxiv.org/abs/2303.07522) · [代码](https://github.com/avlmaps/AVLMaps)

- **Learning Semantic-Agnostic and Spatial-Aware Representation for Generalizable Visual-Audio Navigation**（IEEE RA-L 2023）。`声音泛化` `空间表征`
  SA2GVAN 通过辅助任务学习语义无关、空间感知的表示，提升在未见场景和未听声音条件下的迁移能力。[论文](https://arxiv.org/abs/2304.10773) · [代码](https://github.com/wwwwwyyyyyxxxxx/SA2GVAN)

- **Catch Me If You Hear Me: Audio-Visual Navigation in Complex Unmapped Environments with Moving Sounds**（IEEE RA-L 2023）。`移动声源` `复杂环境`
  DAV-Nav 研究未知环境中移动声源的追踪与导航，官方实现提供固定或移动声源、不同复杂场景的配置。[论文](https://arxiv.org/abs/2111.14843) · [代码](https://github.com/robot-learning-freiburg/Dav-Nav)

### 2022

- **SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning**（NeurIPS 2022 Datasets and Benchmarks Track）。`仿真平台` `连续声学`
  提供连续、可配置的视听声学仿真，支持在空间中设置声源和接收者位置，并模拟相应声学响应。[论文](https://arxiv.org/abs/2206.08312) · [代码](https://github.com/facebookresearch/sound-spaces) · [2.0 文档](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)

- **AVLEN: Audio-Visual-Language Embodied Navigation in 3D Environments**（NeurIPS 2022）。`语言辅助` `查询决策`
  在视听导航过程中引入语言辅助及查询决策，研究视觉、声音与语言如何共同支持具身导航。[论文](https://arxiv.org/abs/2210.07940) · [代码](https://github.com/merlresearch/avlen)

- **Sound Adversarial Audio-Visual Navigation**（ICLR 2022）。`干扰声` `鲁棒性`
  SAAVN 将非目标声源作为对抗干扰，研究存在干扰声音时的稳健视听导航。[论文](https://openreview.net/forum?id=NkZq4OEYN-) · [代码](https://github.com/yyf17/SAAVN)

- **Towards Generalisable Audio Representations for Audio-Visual Navigation**（CVPR 2022 Embodied AI Workshop）。`声音泛化` `音频表征`
  AV-GeN 关注未听声音条件下的表征泛化，并提供用于 AV-Nav 和 AV-WaN 的 AFSO 实现。[论文](https://arxiv.org/abs/2206.00393) · [代码](https://github.com/ShunqiM/AV-GeN)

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

- **ANAVI: Audio Noise Awareness using Visuals of Indoor environments for NAVIgation**（CoRL 2024）。`噪声感知` `路径规划`
  从室内视觉估计机器人行动在听者位置产生的噪声，为降低噪声影响的路径规划提供支持。[论文](https://arxiv.org/abs/2410.18932) · [代码](https://github.com/vidhiJain/anavi)

- **Active Audio-Visual Separation of Dynamic Sound Sources**（ECCV 2022）。`主动声源分离` `记忆`
  通过带记忆的移动策略分离随时间变化的目标声音，并改善历史时间步的分离估计，重点评测音频分离质量。[论文](https://arxiv.org/abs/2202.00850) · [代码](https://github.com/SAGNIKMJR/active-av-dynamic-separation)

- **Move2Hear: Active Audio-Visual Source Separation**（ICCV 2021）。`主动感知` `声源分离`
  学习相机与麦克风的移动策略，在有限移动预算内改善目标声源的分离质量。[论文](https://arxiv.org/abs/2105.07142) · [代码](https://github.com/SAGNIKMJR/move2hear-active-AV-separation)

- **VisualEchoes: Spatial Image Representation Learning through Echolocation**（ECCV 2020）。`回声定位` `空间表征`
  利用主动发声产生的回声学习视觉空间表征，官方资源提供 RGB、深度、回声数据与回声生成脚本。[论文](https://arxiv.org/abs/2005.01616) · [数据与脚本](https://github.com/facebookresearch/VisualEchoes)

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

使用场景、声音、任务数据和模型时，可从各原始资源页面查阅对应许可和获取要求。SoundSpaces 的衍生任务数据许可随其场景来源而异。[SoundSpaces 许可说明](https://github.com/facebookresearch/sound-spaces#license)

<a id="verification"></a>
## 核验说明与引用

本次已读取作者或机构仓库的 README、引用信息、项目网页源码和部分任务定义。arXiv、CVF 等部分外部站点受到当前网络访问限制，对应论文链接依据这些一手资源保留，正文与出版页面的实时访问状态仍待后续核验。

资料整理过程中记录了以下资源状态，便于继续维护。

- DAV-Nav 使用官方仓库明确标注的 IEEE RA-L **2023** 年份。[官方说明](https://github.com/robot-learning-freiburg/Dav-Nav)
- RAO-Nav 保留 arXiv 2026 引用，并注明作者仓库的 NeurIPS 2026 声明。Look, Listen, and Act 保留当前核实到的 arXiv 2019 引用。[RAO-Nav](https://github.com/rikeilong/OmniAV_Nav) · [Look, Listen, and Act](https://github.com/zhang-yw/avn)
- RILA 的会议与题名依据第一作者的公开发表记录，项目链接提供方法介绍与网页源码。[作者记录](https://github.com/MiicheYang/MiicheYang.github.io/blob/main/index.html) · [项目源码](https://github.com/rila-savn/RILA)
- AVLEN README 中部分预训练权重链接仍为占位地址，权重可获取性有待补充确认。[官方仓库](https://github.com/merlresearch/avlen)

引用研究工作时，请使用各论文的正式引用信息。`references.bib` 汇总了当前取得的作者公开元数据，其覆盖范围随核实进度更新。[BibTeX](references.bib)

<a id="contributing"></a>
## 参与贡献

欢迎补充论文、数据集、教程与作者开源实现，也欢迎修正标题、年份和链接。投稿格式与核验方法见贡献指南。[贡献指南](CONTRIBUTING.md) · [提交 Issue](https://github.com/wanghaonanICIG/Audio-visual-navigation/issues)

仓库组织方式参考 Awesome Causal Reinforcement Learning 的领域导读、年份索引和主题标签结构。[参考仓库](https://github.com/libo-huang/Awesome-Causal-Reinforcement-Learning)
