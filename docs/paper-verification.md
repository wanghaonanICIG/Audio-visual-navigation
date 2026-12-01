# 论文增补核验记录

本页记录 **2026-12-01** 本轮新增条目的主要依据，方便后续维护题名、发表版本与资源状态。依据采用作者或机构仓库、作者项目页源码，以及出版机构公开元数据。本文列出的代码状态指仓库提供的内容，模型权重与全部数据的下载可用性需要分别核对。

当前网络对 arXiv 和部分出版、项目域名的直接访问有限制。论文链接从已读取的一手资源取得，核验过程使用可访问的同一作者或出版机构 GitHub 内容。本轮没有据此声称已通读全部论文全文或重新验证论文报告的定量结果。

## 直接导航、主动声学与持续学习

| 工作 | 本轮采用的版本 | 已读取的依据 | 资源与引用说明 |
| --- | --- | --- | --- |
| Frequency-Adaptive Acoustic Field Prediction | arXiv 2024，作者另列 CVPR Embodied AI Workshop 2024 | [作者主页源码](https://github.com/jordi1215/jordi1215.github.io/blob/main/index.html) | 确认完整题名、四名作者和 2405.02821，未确认官方代码，引用由作者页元数据整理 |
| Multi-Sense-Rescuer | IROS Learning Robot Super Autonomy Workshop 2023 | [作者项目源码](https://github.com/kksinghal/kksinghal.github.io/blob/main/multi-sense-rescuer/index.html) · [代码 README](https://github.com/softsys4ai/Multi-Sense-Rescuer/blob/main/README.md) | 使用项目页完整题名，首页题名较短，ICRA 2024 under review 表示投稿状态，引用由实际作者与项目记录整理 |
| FSAAVN | BMVC 2022 | [项目源码](https://github.com/yyf17/yyf17.github.io/blob/main/FSAAVN/index.html) · [原始 BibTeX](https://github.com/yyf17/yyf17.github.io/blob/main/FSAAVN/files/bib.txt) · [仓库说明](https://github.com/yyf17/FSAAVN) | 明确研究移动音频目标，完整代码仍标 coming soon，原引用作者字段混入机构名，已按项目作者列表纠正 |
| E3VN | Neural Computation 2023 | [项目源码](https://github.com/yyf17/yyf17.github.io/blob/main/E3VN/index.html) · [原始 BibTeX](https://github.com/yyf17/yyf17.github.io/blob/main/E3VN/files/bib.txt) | PointGoal 与主动回声感知，机器人和 echoer 是两个策略角色，未核实官方代码 |
| MACMA | IJCAI 2023 | [项目源码](https://github.com/yyf17/yyf17.github.io/blob/main/MACMA/index.html) · [原始 BibTeX](https://github.com/yyf17/yyf17.github.io/blob/main/MACMA/files/bib.txt) · [仓库](https://github.com/yyf17/MACMA) | 主动声学测量与双机器人协作，采用官方 BibTeX 六位作者记录，仓库尚无算法实现 |
| SPARK-AVN / C-AVN | 研究代码项目，论文元数据待补 | [官方 README](https://github.com/SheldonWongww/SPARK-AVN/blob/main/README.md) | 已有数据、预训练与持续训练评测入口，未见论文链接、年份、venue 或作者引用，不按提交日期推断论文年份 |

## 强化学习、世界模型与探索

| 工作 | 本轮采用的版本 | 已读取的依据 | 资源与引用说明 |
| --- | --- | --- | --- |
| DD-PPO | ICLR 2020 | [官方实现 README](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-baselines/habitat_baselines/rl/ddppo/README.md) | 提供正式题名、会议引用与分布式 PPO 实现 |
| DreamerV3 | Nature 2025 | [固定版本 README](https://github.com/danijar/dreamerv3/blob/e01491fad6434b2245a3b8ca201dd7faedcc458c/README.md) | Citation 为 *Mastering diverse control tasks through world models*，顶部仍保留早期题名，代码注明为作者重实现 |
| Dreamer4 | arXiv 2025 | [共同作者主页源码](https://github.com/wilson1yan/wilson1yan.github.io/blob/4da0093b0945edbad46d6743ecf71a0e597bd902/index.html) | 确认题名、作者、2509.24527 及离线世界模型定位，尚未确认官方代码或取得作者 BibTeX |
| TD-MPC2 | ICLR 2024 | [固定版本 README](https://github.com/nicklashansen/tdmpc2/blob/332f19e4aba4bffe2dc736f45ea7f7bdc585903a/README.md) · [规划与学习实现](https://github.com/nicklashansen/tdmpc2/blob/332f19e4aba4bffe2dc736f45ea7f7bdc585903a/tdmpc2/tdmpc2.py) | 确认潜在规划、状态与像素观测支持，后续代码更新与论文原实验分别理解 |
| DayDreamer | CoRL 2022 / PMLR 2023 | [作者 README](https://github.com/danijar/daydreamer/blob/709016ce11c32dad1f24c4cc77afdf980d2a92a8/README.md) · [出版机构元数据](https://github.com/mlresearch/v205/blob/gh-pages/_posts/2023-03-06-wu23c.md) | 会议届次为 2022，论文集发布于 2023，参考文献采用出版方作者顺序、卷号及页码 |
| Director | NeurIPS 2022 | [固定版本 README](https://github.com/danijar/director/blob/a6a649efedc25a9d194155682bf39163fba4b5a2/README.md) | 高层管理策略、低层执行策略与世界模型想象训练均有官方说明 |
| Plan2Explore | ICML 2020 | [固定版本 README](https://github.com/ramanans1/plan2explore/blob/f8ba930bf7d1c6b2a6aa7685d26e5f8335c129da/README.md) · [出版机构记录](https://github.com/mlresearch/v119/blob/gh-pages/_posts/2020-11-21-sekar20a.md) | 官方原实现与后续 TF2 实现入口分开标注，潜空间集成分歧属于原文探索机制 |

## 相邻具身导航与空间表示

| 工作 | 本轮采用的版本 | 已读取的依据 | 资源与引用说明 |
| --- | --- | --- | --- |
| VLMaps | ICRA 2023 | [作者 README](https://github.com/vlmaps/vlmaps/blob/master/README.md) | RGB-D、位姿与语言查询，和已有 AVLMaps 分别收录 |
| ConceptGraphs | ICRA 2024 | [项目页源码](https://github.com/concept-graphs/concept-graphs.github.io/blob/main/index.html) · [代码说明](https://github.com/concept-graphs/concept-graphs/blob/main/README.md) | 以带位姿 RGB-D 构图，AI2Thor 补充代码没有对应的已报告定量评测 |
| VLFM | ICRA 2024 | [作者 README](https://github.com/bdaiinstitute/vlfm/blob/main/README.md) | 深度占据地图、RGB 与语言相关价值地图，用于对象目标导航 |
| GOAT-Bench | CVPR 2024 | [官方代码 README](https://github.com/Ram81/goat-bench/blob/main/README.md) · [作者项目源码](https://github.com/mukulkhanna/goat-bench/blob/main/index.html) | 目标模态是类别名、语言描述、图像，输入未包含音频，采用更新后的代码仓库会议引用 |
| NaVILA | RSS 2025 | [官方代码 README](https://github.com/AnjieCheng/NaVILA/blob/main/README.md) · [作者项目源码](https://github.com/navila-bot/navila-bot.github.io/blob/main/index.html) | 采用代码仓库较完整的作者列表，Human Touring 原始视频与图像未发布，提供 IDs 与标注 |
| Uni-NaVid | RSS 2025 | [代码 README](https://github.com/jzhzhang/Uni-NaVid/blob/main/README.md) · [项目源码](https://github.com/PKU-EPIC/Uni-NaVid/blob/main/index.html) | 代码仓库给出 RSS 2025 引用，开源数据是子集，部分实现因许可证与论文版本不同 |

## 语言模型智能体与 VLA 后训练

| 工作 | 本轮采用的版本 | 已读取的依据 | 资源与引用说明 |
| --- | --- | --- | --- |
| ReAct | ICLR 2023 | [作者 README](https://github.com/ysymyth/ReAct/blob/master/README.md) · [项目源码](https://github.com/react-lm/react-lm.github.io/blob/master/index.html) | 作者提供提示代码和实验 Notebook，原任务包含问答与交互环境 |
| Reflexion | NeurIPS 2023 | [作者 README](https://github.com/noahshinn/reflexion/blob/main/README.md) | README 确认会议，作者提供的引用保留 arXiv 2023 形式，语言反馈与参数更新分别说明 |
| Voyager | arXiv 2023 | [作者 README](https://github.com/MineDojo/Voyager/blob/main/README.md) | 按作者当前引用记录保留预印本版本，包含自动课程、技能库与迭代提示 |
| OpenVLA-OFT | arXiv 2025 | [作者 README](https://github.com/moojink/openvla-oft/blob/main/README.md) · [项目源码](https://github.com/openvla-oft/openvla-oft.github.io/blob/main/index.html) | 监督微调与模仿学习，代码提供 LIBERO 与 ALOHA 相关入口 |
| RL4VLA | NeurIPS 2025 | [作者代码说明](https://github.com/gen-robot/RL4VLA/blob/main/README.md) · [官方项目源码](https://github.com/rlvla/rlvla.github.io/blob/master/index.html) | 项目明确写有 Accepted by NeurIPS 2025，未取得作者 BibTeX，暂不自行补写完整引用 |
| SimpleVLA-RL | arXiv 2025，作者仓库标 ICLR 2026 | [作者 README](https://github.com/PRIME-RL/SimpleVLA-RL/blob/main/README.md) · [仓库说明](https://github.com/PRIME-RL/SimpleVLA-RL) | 正式出版信息待核实，引用保持作者的 arXiv 2025 记录，训练从 SFT 模型初始化 |

## 引用文件的处理

- `references.bib` 保留所采用来源的引用版本，正文的会议年份与作者提供的预印本引用可能不同，差异在本页注明。
- DayDreamer 使用出版机构公开元数据转换为正式论文集条目，作者末两位依次为 Pieter Abbeel、Ken Goldberg。
- DreamerV3 作者 README 的 `pages={1--7}` 尚未确认最终分页，本仓库省略该字段，保留已核实的题名、作者、期刊与年份。
- GOAT-Bench 作者姓名后的共同贡献星号属于注释，本仓库在 BibTeX 姓名字段中去除这些标记。
- AFP 与 Multi-Sense-Rescuer 的引用根据作者网站明确列出的题名、作者和版本整理，文件注释说明它们并非直接复制的 BibTeX 块。
- FSAAVN 的原始作者字段混入 `Xinjiang University`，已按同一项目页的五位作者列表纠正。MACMA 的网页作者行与 BibTeX 不完全一致，采用作者提供的六人 BibTeX 记录。
- 缺少作者或出版方完整引用元数据的条目仍可提供论文入口，取得元数据后再补入 BibTeX。

返回专题或核对原始引用。[强化学习与智能体选读](rl-and-agents.md) · [参考文献](../references.bib) · [资料首页](../README.md)
