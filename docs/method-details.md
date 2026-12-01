# 视听导航关键方法图解

本页用 11 张细节图展开声音表示、视听融合、目标记忆、规划、交互和评测。图片中的信号、权重、空间布局与路径是教学构造示例，图注给出相应论文或官方实现的阅读入口。各方法采用的具体模块、输入与训练方式，可继续对照所链接的原始资料。

初次阅读时，可先通过完整导航回合理解这些模块为何需要，再按目录查看细节。遇到术语或准备阅读原始论文时，可使用对应的速查与精读材料。[零基础入门](beginner-guide.md) · [术语与符号](glossary.md) · [论文精读路线](paper-reading-path.md)

## 图解目录

- [从双耳波形到时频特征](#audio-representations)
- [跨模态注意力如何融合信息](#cross-modal-attention)
- [语义目标、空间线索与历史记忆](#semantic-goal-memory)
- [中间路点如何连接长期目标与局部动作](#hierarchical-waypoints)
- [多声源混合中的目标相关证据](#multi-source-grounding)
- [预计算节点与连续声学渲染](#continuous-acoustics)
- [移动声源的观测、预测与更新](#moving-source-tracking)
- [多模态地图与目标检索](#multimodal-map-query)
- [何时向人类或 Oracle 询问](#language-query-policy)
- [策略学习与独立评测](#embodied-learning-loop)
- [场景与声音泛化如何分别评测](#generalization-protocol)

<a id="audio-representations"></a>
## 从双耳波形到时频特征

![左右声道波形经过短时傅里叶变换形成时频表示，进一步提取幅度和相位相关特征](../assets/figures/audio-representations.png)

**从波形看时间变化，从频谱看频率成分。** 双耳波形保留两个接收通道的声音。短时傅里叶变换（STFT）在滑动窗口内分析频率成分，形成随时间变化的复数频谱。图中使用 16 kHz 采样率构造 700 Hz 和 2100 Hz 的两个短音，右通道相对左通道延迟 6 个采样点，即 0.375 ms，并缩放到 0.65 倍幅度。

对于通道 $e\in\{L,R\}$，一种 STFT 记号为

$$
X_e(m,k)=\sum_{n=0}^{W-1}x_e[mH+n]w[n]\exp\!\left(-j\frac{2\pi kn}{N}\right).
$$

其中 $W$ 是窗口长度，$N$ 是 FFT 长度，$H$ 是相邻窗口的采样间隔，$m$ 为时间帧，$k$ 为频率索引。图中实际计算使用周期 Hann 窗，$W=400$、$N=512$、$H=160$，分别对应 25 ms 窗口和 10 ms 帧移。左右频谱共用幅度参考值与色标，便于观察相对强弱。

幅度 $|X_e|$ 描述各时频单元的幅度强弱。图右侧列出对数幅度、双耳声级差（ILD）和双耳相位差（IPD）等可选表示，$\varepsilon$ 用于稳定除法。SoundSpaces 的 `SpectrogramSensor` 使用双通道幅度谱，经过 $4\times4$ 均值降采样和 `log1p`，再堆叠左右通道。图中的 ILD、IPD 用于介绍一般空间特征，模型是否采用它们应核对具体输入配置。[SoundSpaces 音频观测实现](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/soundspaces/tasks/nav.py) · [AV-Nav 编码与策略](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_nav)

<a id="cross-modal-attention"></a>
## 跨模态注意力如何融合信息

![音频特征形成查询Q，视觉特征形成键K和值V，通过相似度和softmax生成注意力权重，再加权汇总视觉信息](../assets/figures/cross-modal-attention.png)

**先匹配，再汇总。** 以音频查询视觉区域为例，音频表示投影为查询 $Q$，视觉 tokens 投影为键 $K$ 与值 $V$。查询与键的相似度决定当前更关注哪些视觉位置，再根据这些权重汇总视觉信息。一个常见表达式为

$$
\operatorname{Attention}(Q,K,V)=
\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.
$$

softmax 沿被查询的视觉 tokens 维度计算，每个查询对应的一行权重之和为 1。图中一个音频查询对应四个视觉区域，缩放后的相似度为 $[-1.0,0,0.7,1.6]$，归一化后约为 $[0.044,0.120,0.242,0.594]$。最后一项权重最大，表示本次汇总更侧重该区域的值向量，权重本身还需要结合定位结果和消融实验解释。[PyTorch 多头注意力实现与公式](https://github.com/pytorch/pytorch/blob/main/torch/nn/modules/activation.py)

图中展示通用的单头跨模态注意力机制。多个查询可以关注不同位置或语义，实际网络也可以使用视觉查询音频、双向注意力或多头结构。阅读具体视听导航模型时，应核对查询来自当前观测还是目标表征、键和值是否包含历史信息，以及采用什么位置编码。[SAVi 模型实现](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/savi/models) · [SAVN-CE 官方实现](https://github.com/yichenzeng24/SAVN-CE)

<a id="semantic-goal-memory"></a>
## 语义目标、空间线索与历史记忆

![声音语义和位置线索与历史观测共同形成目标表征，自运动信息帮助更新空间关系，静音后仍可利用历史信息导航](../assets/figures/semantic-goal-memory.png)

**分别理解“是什么”和“在哪里”。** 声音语义帮助判断可能的发声对象，双耳线索与视觉观测帮助估计目标的空间关系。历史状态则保存先前观测，使决策可以利用过去的信息。图中展示这些信息在目标估计与行动选择中的作用。

智能体转向或移动后，目标相对于智能体的方向会改变。图中的坐标更新以固定目标为例，$R_t$ 将接收者坐标转换到固定参考系，$t_t$ 为接收者在该参考系中的位置。历史相对位置可先转换到固定参考系，再转换到新一时刻的接收者坐标系

$$
p_g^{\mathrm{world}}=R_t\Delta p_t^{\mathrm{ego}}+t_t,
\qquad
\Delta p_{t+1}^{\mathrm{ego}}=R_{t+1}^{\top}\bigl(p_g^{\mathrm{world}}-t_{t+1}\bigr).
$$

这里的显式坐标计算用于解释自运动对齐，位姿可由任务提供或通过估计获得。声音停止后，新的可靠听觉证据可能减少，模型可继续结合历史线索和当前视觉搜索目标。

SAVi 的官方实现包含声音类别预测、目标位置预测与外部记忆，Scene Memory Transformer 使用相对位姿和时间编码处理历史观测。SAVN-CE 的 MAGNet 进一步强调空间及语义目标表示、历史上下文与自运动线索。图中的信息关系用于帮助对照这类设计。[SAVi 策略与目标表征](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/ppo/policy.py) · [SAVi 记忆编码](https://github.com/facebookresearch/sound-spaces/blob/287184fd7067a0385558492716355c54875500ee/ss_baselines/savi/models/smt_state_encoder.py) · [SAVN-CE](https://github.com/yichenzeng24/SAVN-CE)

<a id="hierarchical-waypoints"></a>
## 中间路点如何连接长期目标与局部动作

![智能体绕开障碍先到达路点w1，再选择后续路点w2，右侧展示任务、路点、局部控制和观测更新的闭环](../assets/figures/hierarchical-waypoints.png)

**先看当前要到达的路点，再看长期目标。** 蓝色实线是当前局部路径，紫色圆圈是中间路点，绿色虚线表示后续可能采用的路线。局部控制负责转向、前进和避障，高层决策在后续观测基础上更新路点。

AV-WaN 的实现将高层选出的路点交给局部规划器。在达到预测间隔前，局部循环可以因到达路点、路点不可达或回合结束而退出，然后更新供下一次决策使用的观测和地图。图中的红星用于说明任务目标，策略能够获得的真实目标信息由任务协议规定。[AV-WaN](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan) · [路点执行与地图更新](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_wan/mapnav_env.py)

<a id="multi-source-grounding"></a>
## 多声源混合中的目标相关证据

![指定门铃目标与其他声源共同形成左右通道混合声音，目标提示和视听空间线索用于评价候选区域](../assets/figures/multi-source-grounding.png)

**环境里有多个声音，接收通道里也会包含多个来源。** 图中红星是指定的门铃目标，菱形是其他发声源。本例提供“门铃”目标语义，真实任务中还应核对目标通过声音、类别、语言或其他方式指定。

在给定位置和姿态的声学近似下，第 $e$ 个接收通道可表示为各声源传播结果之和

$$
x_e(t)=\sum_k(s_k*h_{k,e})(t)+n_e(t),\qquad e\in\{L,R\}.
$$

相同接收位置对不同声源具有不同的响应 $h_{k,e}$。模型可以结合目标相关的声音语义、双耳空间线索和视觉对应关系，决定下一步搜索的候选区域。右侧 0.65、0.22、0.13 为构造的候选评分，波形也是合成示例。

SAAVN 研究对抗干扰声条件下的鲁棒性，ENMuS 研究背景噪声和多声源导航。阅读这类工作时，可进一步记录干扰声的类别、位置、强度、数量，以及目标提示如何进入模型。[SAAVN](https://github.com/yyf17/SAAVN) · [ENMuS](https://github.com/ZhanboShiAI/ENMuS) · [SoundSpaces 声音混合实现](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/simulator.py)

<a id="continuous-acoustics"></a>
## 预计算节点与连续声学渲染

![SoundSpaces 1.0通过源节点、接收节点和朝向索引查找RIR，SoundSpaces 2.0按连续位置与朝向请求声学响应，底部说明声学与动作空间两个维度](../assets/figures/continuous-acoustics.png)

**左图从索引理解数据，右图从位姿理解渲染。** SoundSpaces 1.0 的接收者节点 $p_i$、源节点 $p_j$ 与朝向索引 $k$ 对应一组预计算 RIR。取得 $h_{i,j,k}(\tau)$ 后，与声源波形卷积，得到该位置的声音观测。[SoundSpaces 1.0 数据结构](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md)

SoundSpaces 2.0 的接收者从 $(p_t,\theta_t)$ 移动到 $(p_{t+1},\theta_{t+1})$ 后，可以请求相应位姿下的声学响应。图中的 $h(\tau;p_A,\theta_A,p_S)$ 突出接收者位置、朝向及声源位置，$\tau$ 是响应的时间延迟轴，场景与材料等其他条件在该记号中固定。[SoundSpaces 2.0 配置](https://github.com/facebookresearch/sound-spaces/blob/main/SoundSpaces2.md)

声学采样方式和动作空间分别描述两个问题。前者规定响应如何获得、何时更新，后者规定智能体执行离散步进与转向还是连续控制。整理实验时，应同时记录这两个维度及其版本设置。[SoundSpaces 版本说明](https://github.com/facebookresearch/sound-spaces#soundspaces-20)

<a id="moving-source-tracking"></a>
## 移动声源的观测、预测与更新

![统一坐标系下声源位置随时间变化，智能体根据观测更新当前估计，并利用运动预测调整后续追踪方向](../assets/figures/moving-source-tracking.png)

**按时间顺序追踪目标位置与智能体位置。** 当目标发生位移时，新一时刻的声音来自更新后的源位置，智能体也可能已经移动或转向。整理位置估计时，需要把观测转换到一致的坐标系，或者明确它们各自对应的相对位姿。

图中的简单运动预测用于解释“观测 → 当前估计 → 预测 → 新观测更新”的过程。若采用恒速近似，可以写成 $\widetilde s_{t+1}=\hat s_t+\hat v_t\Delta t$，其中 $\hat v_t=(\hat s_t-\hat s_{t-1})/\Delta t$。再用下一时刻的观测修正预测。运动方向改变、遮挡或声音中断，都可能影响这种预测的可靠性。

图中时间间隔为 1 个示意时间单位。由 $(1.5,3.5)$ 到 $(2.5,3.5)$ 的两次估计，得到下一步预测 $(3.5,3.5)$。新观测将当前位置修正为 $(3.5,3.0)$ 后，更新的运动方向得到预测 $(4.5,2.5)$。金色空心圆和红色星形分别表示预测与当前估计，绿色箭头显示智能体据此调整的跟随方向。

DAV-Nav 提供移动声源与复杂环境的研究入口。图中的轨迹、恒速近似和更新过程为教学构造，阅读具体实现时还需核对目标运动模型、输入信息和追踪成功条件。[DAV-Nav](https://github.com/robot-learning-freiburg/Dav-Nav)

<a id="multimodal-map-query"></a>
## 多模态地图与目标检索

![视觉、音频和语言相关特征进入空间地图，查询与地图特征匹配形成候选分数，选取目标区域后规划路径](../assets/figures/multimodal-map-query.png)

**先建立带空间位置的表示，再根据查询寻找目标区域。** 多模态地图将视觉、音频或语义信息与空间位置关联。查询可以由文本、声音或图像形成，地图检索得到候选位置后，导航系统再结合可达性确定路径。

图中用特征相似度解释查询如何关联到空间单元。一个常见的相似度记号为 $s_i=(q^\top f_i)/(\|q\|\|f_i\|)$，其中 $q$ 是查询表示，$f_i$ 是第 $i$ 个空间单元的兼容特征。两个向量非零且属于兼容的嵌入空间时，可比较其余弦相似度，取值范围为 $[-1,1]$。图中 0.92、0.60、0.18 为构造的余弦相似度。评分较高的区域确定候选目标后，绿色路线仍需绕开障碍物。数值和网格为教学示例，候选分数的尺度与解释取决于采用的编码器和归一化方式。

AVLMaps 结合音频、视觉、语言信息构建开放词汇三维地图，并支持多模态提示下的目标导航。图中的二维俯视网格用于展示三维地图中的空间检索关系。对照代码时，可以检查特征如何投影到地图、不同模态如何对齐，以及查询结果如何转换为导航目标。[AVLMaps](https://github.com/avlmaps/AVLMaps)

<a id="language-query-policy"></a>
## 何时向人类或 Oracle 询问

![策略结合导航状态和剩余预算决定继续移动或发起询问，人工Oracle提供答复，智能体将答复与观测融合后更新路线](../assets/figures/language-query-policy.png)

**将“是否询问”和“如何利用答复”分别看清。** 智能体先依据当前状态与剩余交互预算选择继续导航或发起询问。问题可以涉及目标方向或局部路径，外部人类或 Oracle 提供答案，智能体将答复与自己的观测结合，再更新后续行动。

这种设置还需要说明 Oracle 能获得哪些信息、一次询问的成本、答复是否可能含噪声，以及可交互的次数。图中一次询问使剩余预算从 2 减少到 1，答复提供新的方向信息，智能体据此调整候选路线。问题、回答和预算都是教学示例。

AVLEN 引入语言辅助与查询决策，CAVEN 通过预算感知的部分可观测半马尔可夫决策过程，学习何时及如何与 Oracle 进行双向语言交互。阅读时可以关注交互带来的信息增益，以及成功率、路径效率和查询成本之间的关系。[AVLEN](https://github.com/merlresearch/avlen) · [CAVEN 作者引用与摘要](https://github.com/DragonLiu1995/DragonLiu1995.github.io/blob/master/_bibliography/papers.bib)

<a id="embodied-learning-loop"></a>
## 策略学习与独立评测

![训练中策略与环境交互形成轨迹和奖励，通过PPO更新网络，评测中载入模型、使用独立划分并汇总指标](../assets/figures/embodied-learning-loop.png)

**训练图沿反馈回路阅读。** 策略根据视听观测与历史状态选择动作，环境返回新观测和奖励。交互轨迹用于计算回报与优势估计，再更新策略和价值网络。图中以 PPO 为例，更新涉及策略目标、价值预测误差和熵项。[AV-Nav PPO 实现](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/av_nav/ppo/ppo.py)

在 SoundSpaces 的静态目标训练配置中，奖励可包括步数代价、前后目标距离差和成功奖励，各项是否启用及其权重由配置决定。距离奖励可以使用仿真器中的目标距离，策略实际可获得的观测则应单独核对。[奖励与成功条件](https://github.com/facebookresearch/sound-spaces/blob/main/ss_baselines/common/environments.py)

**评测图从选定模型开始。** 模型选择依据验证协议完成，随后在独立测试划分上执行策略并汇总指标。通常评测阶段固定网络参数，智能体在回合内仍会更新历史状态。记录结果时，应同时保留评测划分、episode 数、随机种子与成功判据。[SoundSpaces 训练与评测入口](https://github.com/facebookresearch/sound-spaces)

<a id="generalization-protocol"></a>
## 场景与声音泛化如何分别评测

![以训练场景集与训练声音集为参照，二维矩阵给出四种测试组合，并说明声音样本划分与类别划分](../assets/figures/generalization-protocol.png)

**先确定训练集合，再解释 seen、unseen、heard 和 unheard。** 以训练场景集 $E_{\mathrm{train}}$ 和训练声音集 $A_{\mathrm{train}}$ 为参照，矩阵的纵轴描述场景是否在训练中出现，横轴描述声音是否属于训练集合。四格均为可采用的测试组合，具体论文可能只采用其中一部分。

按声音样本划分时，同一类别中的不同录音可以分属训练与测试集合。按类别划分时，测试关注训练中未出现的声音类别。因此，整理 heard / unheard 结果时应同时记录声音集合的单位。[AV-WaN 评测配置](https://github.com/facebookresearch/sound-spaces/tree/main/ss_baselines/av_wan) · [SA2GVAN](https://github.com/wwwwwyyyyyxxxxx/SA2GVAN)

结果表还应记录每种场景与声音组合下的 episode 定义、目标条件和样本量。图中的矩阵说明评测协议的组织方式，各项性能值需要从对应论文的实验中提取。[SoundSpaces 数据结构](https://github.com/facebookresearch/sound-spaces/blob/main/soundspaces/README.md) · [AV-GeN](https://github.com/ShunqiM/AV-GeN)

回到基础内容或核对图片来源。[资料首页](../README.md) · [基础阅读指南](reading-guide.md) · [图像来源](../assets/figures/SOURCES.md)
