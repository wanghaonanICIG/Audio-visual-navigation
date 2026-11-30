# 图像来源与说明

图片整理日期为 2026-11-30。原理示意图配有中文标注，官方图配有出处与许可信息。README 和阅读指南中的图片均保存在本仓库的 `assets/figures/` 目录。

## 本仓库绘制的教学示意图

以下五张图使用 Matplotlib 绘制。传播波形、空间候选区域与轨迹均为构造示例，用于解释概念。图解中的方法对应关系在正文中引用原始研究。

| 文件 | 说明 | 原理参考 |
| --- | --- | --- |
| [navigation-loop.png](navigation-loop.png) | 感知编码、融合记忆、决策与行动反馈的概念性信息流 | [AV-Nav](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav)、[AV-WaN](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan)、[SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi) |
| [binaural-acoustics.png](binaural-acoustics.png) | 左右通道的到达时间、幅度、反射与 RIR 卷积关系 | [SoundSpaces 2.0](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)、[声音生成实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py) |
| [task-conditions.png](task-conditions.png) | 持续或间歇发声、目标运动与干扰声等可组合条件 | [DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav)、[语义导航任务](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/tasks/semantic_audionav_task.py) |
| [memory-and-map.png](memory-and-map.png) | 积累历史线索、更新候选区域并在静音后规划的概念示例 | [SAVi](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi)、[AVLMaps](https://github.com/avlmaps/AVLMaps) |
| [sr-spl-explained.png](sr-spl-explained.png) | 相同尺度下直接到达、绕行到达和提前停止的计分示例 | [Habitat 指标实现](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py) |

## VisualEchoes 主动回声图

本地文件为 [visualechoes-teaser.png](visualechoes-teaser.png)，尺寸为 525 × 250 像素。

作品为 **VisualEchoes: Spatial Image Representation Learning through Echolocation**，作者为 Ruohan Gao、Changan Chen、Ziad Al-Halah、Carl Schissler、Kristen Grauman，发表于 ECCV 2020。图片以官方 PNG 原图收录，展示主动发声、室内场景与双耳回声。原始资源采用 **Creative Commons Attribution 4.0 International（CC BY 4.0）** 许可。[固定版本原图](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/visualEchoes_teaser.png) · [项目说明](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/README.md) · [原始许可](https://github.com/facebookresearch/VisualEchoes/blob/1c2dbf4300fe4f8294b7435e510dd5e2d56ff7d2/LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## SoundSpaces 2.0 房间脉冲响应

本地文件为 [soundspaces2-rir-waveform.png](soundspaces2-rir-waveform.png)，尺寸为 380 × 262 像素。

图片来自 **SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning** 项目的官方教程，由 SoundSpaces 项目作者提供，采用 **CC BY 4.0** 许可。该 PNG 从 Notebook 中保存的首个 `image/png` 输出直接提取，对应 `waveshow(ir[0, :10000], 48000)`。图中展示单通道 RIR 的前 10,000 个采样点，约 0.208 秒。[固定版本 Notebook](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/examples/soundspaces2_quick_tutorial.ipynb) · [项目作者与论文](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/README.md) · [原始许可](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

回到图解入口。[原理图解](../../README.md#principles) · [阅读指南](../../docs/reading-guide.md)
