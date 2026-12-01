# 图像来源与说明

图片整理更新于 2026-12-01。原理示意图配有中文标注，官方图配有出处与许可信息。README、入门教程、阅读指南和关键方法图解中的图片均保存在本仓库的 `assets/figures/` 目录。

## 本仓库绘制的教学示意图

以下原理图使用 Matplotlib 绘制。传播波形、空间候选区域、评分、网格与路径均为教学构造示例，用于解释概念与计算流程。`audio-representations.png` 的双耳信号为合成波形，频谱按图注参数进行 STFT 实算。`cross-modal-attention.png` 的注意力权重由构造的相似度经过 softmax 计算。各图对应的论文和官方实现列于下表，正文进一步说明模型关系与示例条件。

| 文件 | 说明 | 原理参考 |
| --- | --- | --- |
| [first-navigation-episode.png](first-navigation-episode.png) | 四邻接网格中的完整教学回合，展示发声、绕障、静音后的搜索和 STOP，构造路线长 10 m | [SoundSpaces 任务与数据](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md)、[SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)、[Habitat 成功与 SPL](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py) |
| [navigation-task-map.png](navigation-task-map.png) | PointGoal、ObjectGoal、AudioGoal 与 Semantic AudioGoal 的目标提示和任务需求，场景与路线为教学构造 | [点目标定义](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py)、[对象目标定义](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/object_nav_task.py)、[SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi) |
| [ecosystem-layers.png](ecosystem-layers.png) | 场景资产、仿真、任务、策略和评测的概念分工，以及独立声音文件与 RIR 卷积形成观测 | [Habitat-Sim](https://github.com/facebookresearch/habitat-sim)、[Habitat-Lab](https://github.com/facebookresearch/habitat-lab)、[SoundSpaces 数据组织](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md) |
| [observation-vs-truth.png](observation-vs-truth.png) | 策略观测、仿真真值、训练奖励和评测信息的分工，注明可用输入与 Oracle 条件 | [SoundSpaces 传感器](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/soundspaces/tasks/nav.py)、[奖励与成功条件](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/common/environments.py) |
| [navigation-loop.png](navigation-loop.png) | 感知编码、融合记忆、决策与行动反馈的概念性信息流 | [AV-Nav](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav)、[AV-WaN](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)、[SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi) |
| [binaural-acoustics.png](binaural-acoustics.png) | 左右通道的到达时间、幅度、反射与 RIR 卷积关系 | [SoundSpaces 2.0](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)、[声音生成实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py) |
| [task-conditions.png](task-conditions.png) | 持续或间歇发声、目标运动与干扰声等可组合条件 | [DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav)、[语义导航任务](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/tasks/semantic_audionav_task.py) |
| [memory-and-map.png](memory-and-map.png) | 积累历史线索、更新候选区域并在静音后规划的概念示例 | [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)、[AVLMaps](https://github.com/avlmaps/AVLMaps) |
| [sr-spl-explained.png](sr-spl-explained.png) | 相同尺度下直接到达、绕行到达和提前停止的计分示例 | [Habitat 指标实现](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py) |
| [audio-representations.png](audio-representations.png) | 合成双耳波形、实算 STFT，以及对数幅度、ILD 和 IPD 等可选特征 | [SoundSpaces 音频观测实现](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/soundspaces/tasks/nav.py)、[AV-Nav](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav) |
| [cross-modal-attention.png](cross-modal-attention.png) | 音频查询视觉的通用单头注意力示意，包含相似度、softmax 与加权汇总 | [PyTorch 多头注意力实现](https://github.com/pytorch/pytorch/blob/main/torch/nn/modules/activation.py)、[SAVi 模型](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi/models) |
| [semantic-goal-memory.png](semantic-goal-memory.png) | 声音语义、空间估计、历史信息与固定目标下的自运动坐标更新 | [SAVi 目标表征](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/ppo/policy.py)、[SAVi 记忆编码](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/models/smt_state_encoder.py)、[SAVN-CE](https://github.com/yichenzeng24/SAVN-CE) |
| [hierarchical-waypoints.png](hierarchical-waypoints.png) | 高层路点选择、局部避障动作与观测更新，地图和路线为构造示例 | [AV-WaN](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)、[路点执行实现](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_wan/mapnav_env.py) |
| [multi-source-grounding.png](multi-source-grounding.png) | 多声源传播结果相加形成双耳混合信号，结合目标提示与视听线索评价候选位置 | [SoundSpaces 声音混合实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py)、[SAAVN](https://github.com/yyf17/SAAVN)、[ENMuS](https://github.com/ZhanboShiAI/ENMuS) |
| [continuous-acoustics.png](continuous-acoustics.png) | 预计算节点 RIR 与连续位姿声学渲染，并分别说明声学采样和动作空间 | [SoundSpaces 1.0 数据结构](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md)、[SoundSpaces 2.0 API](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md) |
| [moving-source-tracking.png](moving-source-tracking.png) | 移动声源的观测、当前估计与后续预测，采用构造轨迹和恒速近似解释更新过程 | [DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav) |
| [multimodal-map-query.png](multimodal-map-query.png) | 将多模态特征关联到空间单元，通过查询相似度获得候选目标并规划路径 | [AVLMaps](https://github.com/avlmaps/AVLMaps) |
| [language-query-policy.png](language-query-policy.png) | 导航状态与交互预算支持询问决策，外部答复参与后续观测融合和路线更新 | [AVLEN](https://github.com/merlresearch/avlen)、[CAVEN 作者引用与摘要](https://github.com/DragonLiu1995/DragonLiu1995.github.io/blob/master/_bibliography/papers.bib) |
| [embodied-learning-loop.png](embodied-learning-loop.png) | 视听交互、任务奖励、回报与优势估计、PPO 参数更新及独立评测流程 | [AV-Nav PPO](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_nav/ppo/ppo.py)、[奖励与成功条件](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/common/environments.py) |
| [generalization-protocol.png](generalization-protocol.png) | 以训练集为参照组织场景和声音的四种测试组合，并说明样本与类别划分 | [AV-WaN 评测配置](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)、[SA2GVAN](https://github.com/wwwwwyyyyyxxxxx/SA2GVAN)、[SoundSpaces 数据组织](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md) |

## VisualEchoes 主动回声图

本地文件为 [visualechoes-teaser.png](visualechoes-teaser.png)，尺寸为 525 × 250 像素。

作品为 **VisualEchoes: Spatial Image Representation Learning through Echolocation**，作者为 Ruohan Gao、Changan Chen、Ziad Al-Halah、Carl Schissler、Kristen Grauman，发表于 ECCV 2020。图片以官方 PNG 原图收录，展示主动发声、室内场景与双耳回声。原始资源采用 **Creative Commons Attribution 4.0 International（CC BY 4.0）** 许可。[固定版本原图](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/visualEchoes_teaser.png) · [项目说明](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/README.md) · [原始许可](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## SoundSpaces 2.0 房间脉冲响应

本地文件为 [soundspaces2-rir-waveform.png](soundspaces2-rir-waveform.png)，尺寸为 380 × 262 像素。

图片来自 **SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning** 项目的官方教程，由 SoundSpaces 项目作者提供，采用 **CC BY 4.0** 许可。该 PNG 从 Notebook 中保存的首个 `image/png` 输出直接提取，对应 `waveshow(ir[0, :10000], 48000)`。图中展示单通道 RIR 的前 10,000 个采样点，约 0.208 秒。[固定版本 Notebook](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/examples/soundspaces2_quick_tutorial.ipynb) · [项目作者与论文](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/README.md) · [原始许可](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

回到图解入口。[零基础入门](../../docs/beginner-guide.md) · [原理图解](../../README.md#principles) · [阅读指南](../../docs/reading-guide.md) · [关键方法图解](../../docs/method-details.md)
