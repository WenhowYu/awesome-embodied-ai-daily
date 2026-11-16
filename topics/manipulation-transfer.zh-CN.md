# 操作与真实机器人迁移

[English](manipulation-transfer.md) | [简体中文](manipulation-transfer.zh-CN.md) | [所有主题](README.zh-CN.md)

546 篇独立论文。以下为导航摘要；完整数值、实验限制与代码状态见每日归档。

## Training Reasoning Models in Simulation to Natively Use Real Robots

- [arXiv 2611.18562](https://arxiv.org/abs/2611.18562) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18562)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18562)

PEAR是训练引擎，利用仿真机器人交互训练Qwen3.8-27B-PEAR，在无示范数据条件下原生输出机器人动作。

## When Will You Hand It Over? A Hidden Start Delay Makes Self-Play Handover Robust to Unfamiliar Partners

- [arXiv 2611.18491](https://arxiv.org/abs/2611.18491) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18491)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18491)

自博弈中加入随机隐藏启动延迟，降低交接策略对伙伴同步行为的依赖。

## Heavy Metal Acrobatics: Learning Dynamic Control for Skid-Steer Loaders

- [arXiv 2611.18365](https://arxiv.org/abs/2611.18365) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18365)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18365)

将仿真训练的强化学习迁移至五吨液压滑移装载机动态控制。

## PROOF: Perceptive Robustness via Out-of-Distribution Fallback for Legged Locomotion

- [arXiv 2611.18305](https://arxiv.org/abs/2611.18305) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18305)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18305)

PROOF学习抑制不可靠外部感知，并在腿式运动中退回本体感知控制。

## Objectives as Policies: Vision-Language Model Cost Programs for Contact-Rich Manipulation

- [arXiv 2611.18298](https://arxiv.org/abs/2611.18298) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18298)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18298)

Objectives as Policies将VLM生成的分阶段代价程序，经共享物理MPC转为接触丰富控制。

## Reusing Locomotion Training Recipes Across Humanoids via Body-Aligned Virtual Joints

- [arXiv 2611.18003](https://arxiv.org/abs/2611.18003) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.18003)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.18003)

以身体对齐虚拟关节作为共享接口，跨人形机器人复用运动训练配方。

## When Does Cross-View Consistency Matter in Multi-View Appearance Augmentation? A Controlled Study for Visuomotor Policies

- [arXiv 2611.17751](https://arxiv.org/abs/2611.17751) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.17751)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.17751)

固定增强边缘分布，单独检验跨视角一致性本身是否改善视觉运动学习。

## Imitation Policies Learn a Proprioceptive Anchor: A Predictive Law for Perception Noise and Its Closed Loop Cost

- [arXiv 2611.17658](https://arxiv.org/abs/2611.17658) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.17658)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.17658)

建模视觉噪声如何使模仿策略依赖本体感知，并分析闭环代价。

## On the Utility of Pre-Trained Visual Representations for Policy Learning of Contact-Rich Insertion Tasks

- [arXiv 2611.17631](https://arxiv.org/abs/2611.17631) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.17631)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.17631)

比较预训练视觉表示与接触中心表示在接触丰富插入策略学习中的作用。

## Joint World Action Models through Differentiable Trajectory Optimization

- [arXiv 2611.17626](https://arxiv.org/abs/2611.17626) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.17626)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.17626)

WATO 对生成动作与未来状态进行动力学约束轨迹优化，并将任务损失通过优化过程反传给联合世界—动作生成器；部署时生成候选并用世界模型排序，无需迭代轨迹优化。

## TouchTwin: Scaling Human Touch Data via Real-to-Sim-to-Real

- [arXiv 2611.17619](https://arxiv.org/abs/2611.17619) · v1 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2611.17619)
- 收录历史: [2026-11-16 (v1, new)](../daily/2026-11-16.zh-CN.md#arxiv-2611.17619)

TouchTwin将密集人类触觉记录映射到仿真，并生成增强触觉轨迹。

## Self-Building Labs

- [arXiv 2610.23826](https://arxiv.org/abs/2610.23826) · v3 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2610.23826)
- 收录历史: [2026-11-02 (v2, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2610.23826) · [2026-11-16 (v3, revised)](../daily/2026-11-16.zh-CN.md#arxiv-2610.23826)

Self-Building Labs结合代理生成数字孪生、设备接口和操作流程构建自动实验室。

## The Missing Touch: Sensing and Displaying Localized Contact Geometry Brings Teleoperation Closer to Human Dexterity

- [arXiv 2608.19372](https://arxiv.org/abs/2608.19372) · v2 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2608.19372)
- 收录历史: [2026-11-16 (v2, revised)](../daily/2026-11-16.zh-CN.md#arxiv-2608.19372)

空间分布指尖触觉反馈改善遥操作示教，并研究其对学习策略的影响。

## Robots that Collaborate: Sequential Asymmetric Imitation for Learning Coupled Robot Policies

- [arXiv 2606.16490](https://arxiv.org/abs/2606.16490) · v3 · [最新归档](../daily/2026-11-16.zh-CN.md#arxiv-2606.16490)
- 收录历史: [2026-11-16 (v3, revised)](../daily/2026-11-16.zh-CN.md#arxiv-2606.16490)

SAI通过分阶段非对称模仿学习训练物理耦合双机器人协作。

## HEIR: Harness Egocentric Intent for Human-Robot Interactions

- [arXiv 2611.17238](https://arxiv.org/abs/2611.17238) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.17238)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.17238)

将第一视角视频、注视与语言同连续机器人导航操作示教配对。

## Inner Product Regularization for Imitation Learning

- [arXiv 2611.17159](https://arxiv.org/abs/2611.17159) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.17159)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.17159)

InneR 使邻近状态的策略雅可比共享不敏感方向，而非惩罚所有扰动。

## FORGE: Force-Aware Multi-Granularity Control for Efficient Humanoid Loco-Manipulation

- [arXiv 2611.17142](https://arxiv.org/abs/2611.17142) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.17142)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.17142)

以仿真监督校正本体感觉力估计，支持柔顺腕部控制及残差全身稳定。

## SALA: Semantically Aligned Latent Actions Enable Dual-Axis Scaling of Embodied Foundation Models

- [arXiv 2611.17110](https://arxiv.org/abs/2611.17110) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.17110)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.17110)

通过语言构造语义邻域，对齐非配对人类和机器人视频的动作潜变量，并用机器人动作重建锚定控制。

## Ropedia Xperience 2: A Gold Standard for Scaling Physical AI Environments and Behaviors

- [arXiv 2611.17060](https://arxiv.org/abs/2611.17060) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.17060)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.17060)

发布尺度可度量的环境扫描与人类行为记录，支撑真实到仿真转换、运动重定向、虚拟遥操作及长时程合成轨迹生成。

## ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience

- [arXiv 2611.16872](https://arxiv.org/abs/2611.16872) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16872)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16872)

编码代理在修订真机程序时按需请求示教、选择性调用仿真，随后每个任务冻结一个程序。

## EgoX: Egocentric Cross-Embodiment Manipulation with Embodiment Dreaming

- [arXiv 2611.16728](https://arxiv.org/abs/2611.16728) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16728)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16728)

本体专用分词器与动作专家围绕共享主干，训练时预测未来观测潜变量。

## Rethinking Actions: Continuity-Aware Priors for World-Model Planning

- [arXiv 2611.16645](https://arxiv.org/abs/2611.16645) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16645)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16645)

以局部门控高斯过程学习符合示教动作时序的延续，为冻结视觉世界模型提出候选轨迹。

## Reins: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot

- [arXiv 2611.16632](https://arxiv.org/abs/2611.16632) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16632)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16632)

前沿模型串联带条件检查的机械臂动作并接收接触、抓持反馈；并行叙述器追踪场景变化。

## HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse

- [arXiv 2611.16487](https://arxiv.org/abs/2611.16487) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16487)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16487)

区分陈述性、程序性与工作记忆，复用兼容 KV 状态，仅重算发生变化的记忆块及其依赖；连接经验记忆更新与具身代理推理效率。

## HALO: Human-Aligned Data Collection for WhoLe-body MObile Manipulation

- [arXiv 2611.16439](https://arxiv.org/abs/2611.16439) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16439)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16439)

HALO 采用末端拖动示教与低阻移动平台，并对齐底座运动、移除训练图像中的示教者手部。

## VOKE: Visual Object Kinematics Estimator for Dexterous In-Hand Manipulation

- [arXiv 2611.16423](https://arxiv.org/abs/2611.16423) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16423)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16423)

VOKE 在视觉位姿估计上加入运动及加速度估计，并将其输入灵巧操作强化学习策略。

## I See What You Want: Decoding Hierarchical Operator Intent from Visual Teleoperation History

- [arXiv 2611.16419](https://arxiv.org/abs/2611.16419) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16419)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16419)

VI AMO/VIM 从短期遥操作历史推断动作和任务意图，使 VLA 可在任务中途接手。

## Remember What Changes the Odds: Critic-Gated Event Memory for Long-Horizon Manipulation

- [arXiv 2611.16386](https://arxiv.org/abs/2611.16386) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16386)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16386)

CGEM 在 critic 预测最终成功概率明显改变时写入进展或失败记忆，并在对应子任务完成后删除失败记录。

## ManiLadder: Benchmarking Robot Manipulation Through a Categorized and Multi-Difficulty Level Task Ladder

- [arXiv 2611.16374](https://arxiv.org/abs/2611.16374) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16374)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16374)

ManiLadder 以统一数据预算及 flow matching 策略校准 112 个操作任务，分为四档难度。

## Alloy: A Multi-Material Physics Engine for Robot Learning

- [arXiv 2611.16312](https://arxiv.org/abs/2611.16312) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16312)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16312)

Alloy 将刚体、布料、线缆、液体、颗粒及软体耦合仿真并行化，并为编码代理提供训练接口。

## Visibility-Aware Task and Motion Planning with Task-Centric Perception

- [arXiv 2611.16213](https://arxiv.org/abs/2611.16213) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16213)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16213)

为确定性任务与运动规划加入交错感知，以及保存物体网格假设和占据状态的持久记忆。

## Imitating the Imperfect: Offline-to-Online Robust Imitation Learning from Heterogeneous Demonstrators

- [arXiv 2611.16020](https://arxiv.org/abs/2611.16020) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16020)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16020)

LEOS-IL 从混合离线示教估计示教者水平及状态–动作优度，并随在线策略优化更新评分模型。

## JustRUA: A Controlled Study of GPT-6 Robot-Use Agents

- [arXiv 2611.16009](https://arxiv.org/abs/2611.16009) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.16009)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.16009)

JustRUA 在同一 GPT-6 Astra 机器人代理框架内对照 Harness、动作接口、经验复用和几何信息。最终方案保留完整回合历史、短步执行、夹持读数、RGB 预测深度及代码解算三维坐标。

## DexRemo: A Force-Sensing Hand Platform and Task Suite for Contact-Rich Removal Manipulation

- [arXiv 2611.15981](https://arxiv.org/abs/2611.15981) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15981)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15981)

DexRemo 结合三指测力灵巧手、真机移除任务集及 ACT 模仿策略。

## Video-Action Models for Data-Efficient Industrial Manipulation

- [arXiv 2611.15974](https://arxiv.org/abs/2611.15974) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15974)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15974)

FLUX-mimic 使用经网页及工业视频预训练的骨干，联合学习视频预测与动作生成。

## MOSAIC: Modular Obstacle and Spatial-Aware Framework for Manipulation In Cluttered Scenes

- [arXiv 2611.15937](https://arxiv.org/abs/2611.15937) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15937)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15937)

MOSAIC 将角色掩码、估计的三维几何及障碍注意力引入预训练 VLA 动作专家。

## RUMI: A Robotiq-Matched Universal Manipulation Interface for Robot Learning with Augmented Reality and Haptic Feedback

- [arXiv 2611.15802](https://arxiv.org/abs/2611.15802) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15802)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15802)

RUMI 匹配 Robotiq 2F-85 夹爪，结合可换传感器、增强现实可达性反馈和触觉遥操作。

## GraSLA: A Lightweight Spatial-Language-Action Model with Grasp Hypotheses as Geometric Priors

- [arXiv 2611.15659](https://arxiv.org/abs/2611.15659) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15659)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15659)

GraSLA 将空间与语言表征通过双向融合与候选抓姿结合，生成连续控制动作。

## Embedded Sim-to-Real Visual Servoing: Learned Reaching and Force-Guided Placement

- [arXiv 2611.15658](https://arxiv.org/abs/2611.15658) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15658)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15658)

在嵌入式硬件上运行分割与学习式接近，并以显式力反馈完成接触纠偏。

## Marginal-Preserving Coupled Diffusion Composition for Long-Horizon Planning

- [arXiv 2611.15585](https://arxiv.org/abs/2611.15585) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15585)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15585)

MCDC 对轨迹块初始高斯噪声施加相关性并保留各自边缘分布，对齐重叠模式；无需改变预训练去噪器、逆过程或拼接规则。

## Interactive Perception of Granular Materials via Robotic Scooping and Force-Torque Sensing

- [arXiv 2611.15339](https://arxiv.org/abs/2611.15339) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15339)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15339)

Latent Filter++从铲取力矩历史估计颗粒材料性质，并以少量样本适配属性映射。

## PolyMorphWBC: Whole-Body Control from End-Effector Trajectories for Quadrupedal Mobile Manipulation across Arm Morphologies with Extended Reach

- [arXiv 2611.15117](https://arxiv.org/abs/2611.15117) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15117)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15117)

以形态条件底座协调、机械臂IK与冻结行走后端，在不同臂族执行末端轨迹。

## CrowdMAPS: Crowdsourcing Multiple Actions per State for Real-World Imitation Learning

- [arXiv 2611.15078](https://arxiv.org/abs/2611.15078) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.15078)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.15078)

CrowdMAPS让远程标注者为已访问机器人状态提供多个有效目标姿态。

## From a Single RGB Image to Robot Execution: Metric Scene Alignment and Contact-Guided Retargeting

- [arXiv 2611.14981](https://arxiv.org/abs/2611.14981) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.14981)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.14981)

结合单图场景公制对齐与接触引导重定向，生成可执行人形交互参考。

## Robust Task-Aware State Estimation from Pre-trained Perception

- [arXiv 2611.14781](https://arxiv.org/abs/2611.14781) · v1 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2611.14781)
- 收录历史: [2026-11-13 (v1, new)](../daily/2026-11-13.zh-CN.md#arxiv-2611.14781)

PRaVaSS 结合校准的感知特征概率与任务约束，枚举紧凑的可信状态集合，以鲁棒规划代替单点状态估计。

## TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents

- [arXiv 2610.41216](https://arxiv.org/abs/2610.41216) · v2 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2610.41216)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41216) · [2026-11-13 (v2, revised)](../daily/2026-11-13.zh-CN.md#arxiv-2610.41216)

TinyAstral先演化冻结教师的Harness，再将交互轨迹蒸馏到4B代理。

## BiGym 2.0: Benchmarking Learned and Agent-Developed Policies for Humanoid Household Manipulation

- [arXiv 2610.07594](https://arxiv.org/abs/2610.07594) · v3 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2610.07594)
- 收录历史: [2026-11-13 (v3, revised)](../daily/2026-11-13.zh-CN.md#arxiv-2610.07594)

BiGym 2.0在冻结全身控制器上比较学习策略和代理编写程序的人形家务操作。

## Diffusion Guidance Is a Controllable Policy Improvement Operator

- [arXiv 2505.23458](https://arxiv.org/abs/2505.23458) · v2 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2505.23458)
- 收录历史: [2026-11-13 (v2, revised)](../daily/2026-11-13.zh-CN.md#arxiv-2505.23458)

CFGRL把分类器自由引导用于离线策略提取，可在测试时调节改进与数据约束。

## OPA-Pack: Object-Property-Aware Robotic Bin Packing

- [arXiv 2505.13339](https://arxiv.org/abs/2505.13339) · v2 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2505.13339)
- 收录历史: [2026-11-13 (v2, revised)](../daily/2026-11-13.zh-CN.md#arxiv-2505.13339)

OPA-Pack用语义属性与深度Q学习共同优化包装紧凑度、易碎品负载和不相容物体隔离。

## A Tactile-Informed Bi-Level Framework with Complementary Motion-Contact Planning and Tracking for Robust Model-Based In-Hand Manipulation

- [arXiv 2505.04978](https://arxiv.org/abs/2505.04978) · v2 · [最新归档](../daily/2026-11-13.zh-CN.md#arxiv-2505.04978)
- 收录历史: [2026-11-13 (v2, revised)](../daily/2026-11-13.zh-CN.md#arxiv-2505.04978)

触觉反馈低层跟踪与接触隐式MPC高层结合，支持多指手内操作。

## OnlyAct: Extracting Action Representations from Foundation Models for World Models

- [arXiv 2611.14420](https://arxiv.org/abs/2611.14420) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14420)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14420)

OnlyAct 对 V-JEPA 2 帧对表征进行对比适配，以光流引导的场景替换正样本和同视频负样本保留运动、减少场景信息，为视频世界模型提供潜在动作接口。

## From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models

- [arXiv 2611.14365](https://arxiv.org/abs/2611.14365) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14365)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14365)

MetaWAM 将本体状态、动作和价值编码到单个机器人 meta-frame 的互斥 DCT 频带，无需额外学习式信号编码器或修改视频模型架构。

## From Prediction to Action: Learning Physical Context for Deformable Linear Object Manipulation

- [arXiv 2611.14274](https://arxiv.org/abs/2611.14274) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14274)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14274)

Geometry-Pointer-Flow 将抓取位置选择与条件动作生成分离，在平面线状柔性物操作中对比显式物性参数和交互历史，检验预测价值与控制价值是否一致。

## Elastic-WAM: Adaptive Spatiotemporal Imagination for Efficient Robot Control

- [arXiv 2611.14257](https://arxiv.org/abs/2611.14257) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14257)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14257)

Elastic-WAM 学习时空细化需求场，联合决定视频细化何时停止、去噪步幅及哪些未来 token 要刷新，并复用缓存。

## Koopman Model-Based Reinforcement Learning

- [arXiv 2611.14186](https://arxiv.org/abs/2611.14186) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14186)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14186)

K-MBRL 结合 Koopman 线性表示、单步动力学传播与 critic，以降低策略梯度计算和长滚动误差，部署时无需在线优化。

## DexSeed: Expanding Human Hand-Object Interactions into Robot Demonstrations for Dexterous Policy Learning

- [arXiv 2611.14092](https://arxiv.org/abs/2611.14092) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14092)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14092)

DexSeed 以保留交互关系的重定向和手臂轨迹增强扩展人手物体序列，再用 RL 手指控制产生可执行仿真示教，微调灵巧 VLA。

## LaST0.5: A Generalist World Action Model with Interaction-Centric Latent Reasoning

- [arXiv 2611.14048](https://arxiv.org/abs/2611.14048) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.14048)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.14048)

LaST0.5 在世界专家与动作专家间加入交互监督的潜在专家，并以预测任务进度调整执行、触发未来重采样。

## Game-Enhanced Embodied Learning with Event and Foresight Pretraining

- [arXiv 2611.13819](https://arxiv.org/abs/2611.13819) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13819)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13819)

在 InternVLA-A1.5 机器人微调前增加游戏事件预测与冻结视频模型的前瞻监督，不将游戏指令直接转换为机器人动作。

## WAM is capable in BEHAVIOR-1K: the 2nd-place solution to the 2026 BEHAVIOR Challenge

- [arXiv 2611.13818](https://arxiv.org/abs/2611.13818) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13818)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13818)

BEHAVIOR 挑战技术报告在 Cosmos 3 上加入视觉历史、进度条件、任务/技能 LoRA 路由及执行启发式，不使用 agentic harness 或递归自改进。

## Camera equalisation of an 11.5x drop in environmental illuminance: four imitation-learning policies on an SO-101 arm

- [arXiv 2611.13810](https://arxiv.org/abs/2611.13810) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13810)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13810)

真机光照审计指出：相机自动曝光时，房间照度 lux 不能单独描述视觉运动策略承受的图像分布变化。

## CIALLO: Learning Shared Intent Representations for Cross-Embodiment Manipulation

- [arXiv 2611.13732](https://arxiv.org/abs/2611.13732) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13732)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13732)

CIALLO 对齐动作、视觉变化与落地语言的意图，以本体条件参数解码动作；先为新机器人校准编码器，再训练 VLM 策略选择意图。

## Joint-State Inference for Autonomous Excavators Using Cab-View Vision-Control Fusion

- [arXiv 2611.13690](https://arxiv.org/abs/2611.13690) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13690)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13690)

从驾驶舱图像、操纵杆历史及推断状态缓存估计挖掘机关节状态，再接入 ACT 策略闭环挖掘。

## Ego Guidance: Enhancing Robot Policy Learning with Action-Free Human Egocentric Videos

- [arXiv 2611.13685](https://arxiv.org/abs/2611.13685) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13685)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13685)

SPAR 以 MoT 联合动作预测和未来视觉表征预测，将无动作标签的第一视角视频用作辅助监督，考察目标表征、视频筛选与规模。

## From Egocentric Human Video to Robot Manipulation in the Era of Embodied Intelligence

- [arXiv 2611.13610](https://arxiv.org/abs/2611.13610) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13610)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13610)

综述将第一视角人类视频到机器人学习分为本体迁移、显式动作/任务监督、表征预训练、潜在动作/动力学建模四条路线。

## Few-Shot Residual Adaptation of Pretrained Latent World Models

- [arXiv 2611.13592](https://arxiv.org/abs/2611.13592) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13592)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13592)

冻结预训练 DUET-DINO 世界模型，从潜在预测误差学习内部与输出两处残差适配器，以少量交互适应推物动力学变化。

## ExRL: Sample-Efficient Online Adaptation of Long-Chunk Policies via Execution Length Control

- [arXiv 2611.13482](https://arxiv.org/abs/2611.13482) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13482)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13482)

ExRL 用离策略RL学习每个预测动作块执行多长，将适配化为依赖状态和候选动作块的标量/离散决策；可选的仿真在线BC将成功拼接行为蒸馏回基础策略。

## Curie's Jarvis: Autonomous Robotic Chemistry Experiments from Printed Protocols

- [arXiv 2611.13251](https://arxiv.org/abs/2611.13251) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13251)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13251)

Curie’s Jarvis 将拍摄的纸质实验协议转为机器人技能执行，通过四视角标签投票区分相似容器，并在每步动作前重新定位。

## Latent Barrier Steering: Hierarchical Safety for Generative Planning

- [arXiv 2611.13227](https://arxiv.org/abs/2611.13227) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13227)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13227)

Latent Barrier Steering 先调整流匹配规划器的行为潜变量以增加安全裕量，再用轨迹空间控制障碍函数 QP 修复残余违规。

## Robo-MLT: Dual-System Robotic Manipulation for Long-Horizon Medical Laboratory Tasks

- [arXiv 2611.13039](https://arxiv.org/abs/2611.13039) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.13039)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.13039)

Robo-MLT 将协议生成的技能计划、显式技能指针、学习式多帧完成/恢复监控与技能条件 VLA 结合为异步实验室控制器。

## CAFE: Closed-Loop Autonomous Task Formulation and Execution without Instance-Specific Instructions

- [arXiv 2611.12983](https://arxiv.org/abs/2611.12983) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.12983)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.12983)

CAFE 以对象、功能区域和执行状态的共享记忆触发任务发现，通过补全、审核及执行反馈持续调整后续目标。

## Embodied Science Agents: Making Embodied Experimental Design Learnable

- [arXiv 2611.12958](https://arxiv.org/abs/2611.12958) · v1 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.12958)
- 收录历史: [2026-11-11 (v1, new)](../daily/2026-11-11.zh-CN.md#arxiv-2611.12958)

ESA 将基于记忆的数字代理、贝叶斯实验设计与 ACT 视觉运动策略相结合，通过统一接口协调 API、GUI 和物理仪器，展示实验室具身闭环。

## Seeing What Matters: Benchmarking Task-Conditioned Actionable Spatial Belief for Manipulation

- [arXiv 2611.09794](https://arxiv.org/abs/2611.09794) · v2 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2611.09794)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09794) · [2026-11-11 (v2, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2611.09794)

修订任务条件可执行空间信念评估的跨域评估器和观测预算。

## Learning Dexterous Manipulation Using Contact Wrench Guidance From Human Demonstration

- [arXiv 2607.00033](https://arxiv.org/abs/2607.00033) · v3 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2607.00033)
- 收录历史: [2026-11-11 (v3, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2607.00033)

澄清CHORD接触力旋量模仿在跨本体灵巧操作中的评估与基线适配。

## HABIT: Human-Aware Behavior and Interaction Training Dataset for Robot Manipulation

- [arXiv 2606.31682](https://arxiv.org/abs/2606.31682) · v2 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2606.31682)
- 收录历史: [2026-11-11 (v2, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2606.31682)

为HABIT人类在场机器人示教补充可复现性与泛化检验，包括事件级行为指标及在人脸匿名化发布数据上的复训。

## Safe Approximate Nonlinear Model Predictive Control Without Expert Demonstrations

- [arXiv 2603.24503](https://arxiv.org/abs/2603.24503) · v2 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2603.24503)
- 收录历史: [2026-11-11 (v2, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2603.24503)

扩展安全无标签序列近似MPC，加入与接受条件对齐的训练及次优可行初始计划测试。

## Self-supervised Physics-Informed Manipulation of Deformable Linear Objects with Non-negligible Dynamics

- [arXiv 2602.03623](https://arxiv.org/abs/2602.03623) · v2 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2602.03623)
- 收录历史: [2026-11-11 (v2, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2602.03623)

澄清SPiD可微物理自监督绳索控制及离线自校正的模型、感知与泛化边界。

## Learning Beyond Rigid Manipulation with Hybrid Soft-Rigid Robots

- [arXiv 2410.07787](https://arxiv.org/abs/2410.07787) · v4 · [最新归档](../daily/2026-11-11.zh-CN.md#arxiv-2410.07787)
- 收录历史: [2026-11-11 (v4, revised)](../daily/2026-11-11.zh-CN.md#arxiv-2410.07787)

重新组织单示教软硬混合操作研究，并加入与刚性及软性替代方案的感知噪声对照。

## World In-Context Learning for Agentic Robot Manipulation

- [arXiv 2611.12885](https://arxiv.org/abs/2611.12885) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12885)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12885)

RoboScript实现World In-Context Learning：冻结模型在仿真排练单示范任务、编辑Task Memory，再以冻结记忆部署新场景。

## Grasping the Future: Joint 3D Hand-Object Forecasting From Internet Videos

- [arXiv 2611.12879](https://arxiv.org/abs/2611.12879) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12879)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12879)

通过掩码补全和流匹配联合学习手腕、手指与物体运动，结合互联网视频恢复轨迹和标注数据。

## SWAM: Scaling World Action Models with Cross-Modal Alignment

- [arXiv 2611.12870](https://arxiv.org/abs/2611.12870) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12870)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12870)

SWAM利用通用视频、第一人称视频、UMI与机器人监督混合，研究动作学习中保持语言视频对齐。

## Learning Heterogeneous Tactile Representation for General Dexterous Manipulation

- [arXiv 2611.12806](https://arxiv.org/abs/2611.12806) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12806)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12806)

LingBot-Touch将压阻、磁性与视觉触觉统一成可接入Diffusion Policy及pi0.5/LingBot-VLA的触觉token。

## Benchmarking Real-World Robotic Manipulation through Stochastic Challenges

- [arXiv 2611.12804](https://arxiv.org/abs/2611.12804) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12804)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12804)

以共同任务分布生成随机真实挑战，而非固定同一场景，实现跨实验室机器人系统比较。

## VLA Adaptation with Real and Simulated Data: A Case Study on Robotic Chess

- [arXiv 2611.12676](https://arxiv.org/abs/2611.12676) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12676)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12676)

使用真实示范与脚本仿真数据，研究pi0.5在SO-101象棋移动任务上的适配。

## Simulation-aided Reinforcement Learning with Control Variates

- [arXiv 2611.12643](https://arxiv.org/abs/2611.12643) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12643)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12643)

将仿真经验作为控制变量减少RL估计方差，而非直接混合仿真数据改变学习目标。

## Bridging Task Planning and Execution for Language-Conditioned Bimanual Manipulation

- [arXiv 2611.12409](https://arxiv.org/abs/2611.12409) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12409)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12409)

执行约束场景图及分层前后条件检查支持双臂规划和局部恢复。

## PCTac: Mechanochromic Photonic-Crystal Tactile Sensor for Dexterous Manipulation

- [arXiv 2611.12383](https://arxiv.org/abs/2611.12383) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12383)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12383)

PCTac将载荷编码为光子晶体色相场，并直接输入Diffusion Policy。

## Be My Eye: Learning to See Beyond a Robot's Own Perspective

- [arXiv 2611.12295](https://arxiv.org/abs/2611.12295) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12295)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12295)

以任务条件压缩表征交换另一机器人的互补观测，接入预训练VLA。

## RAIL: Representation-Aligned Imitation Learning for Student-Compatible Teacher Policies

- [arXiv 2611.12251](https://arxiv.org/abs/2611.12251) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12251)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12251)

RAIL在师生对比对齐表征上训练特权教师，使动作可由学生传感器观测复现。

## Same Physics, Different Gradients: A State-of-the-Art Report on Differentiable Physics Simulation

- [arXiv 2611.12162](https://arxiv.org/abs/2611.12162) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12162)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12162)

可微仿真综述区分导数所针对对象与反向传播实现，并梳理接触引发的梯度失效。

## LHNav: Long-Horizon Humanoid Navigation via Multirate Coordination and Physics-Grounded Action Data

- [arXiv 2611.12136](https://arxiv.org/abs/2611.12136) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12136)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12136)

LHNav以不同时间尺度协调任务推理、VLA运动token生成和全身执行。

## Motion Belief Action: From a Visual Scene Map to Physical Decisions

- [arXiv 2611.12113](https://arxiv.org/abs/2611.12113) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12113)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12113)

Motion Belief Action在场景地图加入持续性和力学信念，支持成本敏感的感知及操作决策。

## GAP: Generalized Adaptation Prior for Dexterous Piano Playing

- [arXiv 2611.12111](https://arxiv.org/abs/2611.12111) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12111)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12111)

GAP在仿真学习动作调整先验，利用钢琴演奏回合间反馈进行适应。

## SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control

- [arXiv 2611.12102](https://arxiv.org/abs/2611.12102) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12102)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12102)

SPARK通过时间抽象后训练视觉基础模型，同时保留预训练的patch级语义。

## Learning Contextual Motion Constraints for Object Rearrangement Exploration

- [arXiv 2611.12072](https://arxiv.org/abs/2611.12072) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12072)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12072)

MoCo-Net从局部点云联合预测关节部件运动范围及障碍约束，用于重排规划。

## Grasp-Taxonomy Conditioning as a Mode Switch for Dexterous Grasping of Climbing Holds

- [arXiv 2611.12017](https://arxiv.org/abs/2611.12017) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.12017)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.12017)

BetaGrasp用显式四分类抓型条件控制点云扩散策略。

## Thermo-VLA: A Thermal-Aware Vision-Language-Action Model with Gated Residual Modulation for Robotic Manipulation

- [arXiv 2611.11981](https://arxiv.org/abs/2611.11981) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11981)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11981)

Thermo-VLA以语言条件残差调制注入冷/热属性，实现热感知操作。

## The Relative Value of Demonstration Data: Execution Time Limits and Operator Mixtures in Behavior Cloning

- [arXiv 2611.11947](https://arxiv.org/abs/2611.11947) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11947)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11947)

量化不同遥操作员示范的数据等价倍数，揭示评测时限及混合数据的影响。

## Flip Anything with Agentic Robotics Self-Learning

- [arXiv 2611.11941](https://arxiv.org/abs/2611.11941) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11941)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11941)

编码代理在物理仿真中迭代开发图结构的双臂翻转策略。

## Decoupled Asynchronous System for Humanoids (DASH): Latency-Agnostic Scaling of Vision-Language-Action Models for Humanoid Manipulation

- [arXiv 2611.11854](https://arxiv.org/abs/2611.11854) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11854)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11854)

DASH以新鲜视觉和陈旧信息感知训练，将慢语义推理与快动作头异步解耦。

## PAIR: Proprioception-Aligned Image-Ray Representations for Viewpoint-Robust Manipulation

- [arXiv 2611.11798](https://arxiv.org/abs/2611.11798) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11798)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11798)

PAIR以本体感知对比监督，跨视角对齐图像-射线表征。

## HolidayFactory 1.0: Simulating, Generating, and Evaluating Industrial Robot Tasks

- [arXiv 2611.11789](https://arxiv.org/abs/2611.11789) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11789)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11789)

HolidayFactory结合接触/执行器仿真、验证式场景生成及七项持久工业作业任务。

## Particle Filtering with Generative Trajectory Models for State Estimation and Control

- [arXiv 2611.11732](https://arxiv.org/abs/2611.11732) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11732)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11732)

粒子滤波对固定联合扩散轨迹模型的状态假设与动作候选重新加权。

## Accelerated Reinforcement Learning for Soft Robotics: Hours Instead of Years

- [arXiv 2611.11718](https://arxiv.org/abs/2611.11718) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11718)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11718)

以数据学习的低维aSSM动力学作为软体机器人RL的高效训练环境。

## Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation

- [arXiv 2611.11554](https://arxiv.org/abs/2611.11554) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11554)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11554)

Kimodo-Policy以冻结文本到运动主干及轻量视觉ControlNet学习人形移动操作。

## ForeAct: Geometry-Guided Action Learning from World Representations

- [arXiv 2611.11500](https://arxiv.org/abs/2611.11500) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11500)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11500)

ForeAct单次前向复用视频世界模型骨干，仅训练时用下一帧相对深度监督几何token。

## DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight

- [arXiv 2611.11166](https://arxiv.org/abs/2611.11166) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11166)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11166)

将离线动作条件空间动力学蒸馏到策略隐表示，部署时不保留世界模型。

## HARP-Bench: Benchmarking Robot Manipulation Around Active Humans

- [arXiv 2611.11123](https://arxiv.org/abs/2611.11123) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11123)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11123)

HARP-Bench评测活跃人类的提示、贡献、打断和共处。

## Control-Aware Command Generation for Asynchronous Control and Action Inference with Vision-Based Policies towards Fast Execution

- [arXiv 2611.11089](https://arxiv.org/abs/2611.11089) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11089)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11089)

控制感知目标插值与自适应动作跳过支持异步视觉策略。

## SoftPAT3D: Physics-Augmented Text-to-3D Scene Generation with Deformables

- [arXiv 2611.11087](https://arxiv.org/abs/2611.11087) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11087)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11087)

SoftPAT3D通过静止形状、材质构造与接触平衡，将生成的可变形场景转为可仿真资产。

## ObjectWorld: Scaling Object-Centric World Models with A Large-Scale 3D Full-Object Flow Dataset

- [arXiv 2611.11085](https://arxiv.org/abs/2611.11085) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.11085)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.11085)

从图像与任务描述预测含遮挡表面的完整物体三维流。

## RoboMoCap: A Large-Scale Whole-Body Motion Capture Dataset with Egocentric Vision for Robot Learning

- [arXiv 2611.10994](https://arxiv.org/abs/2611.10994) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10994)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10994)

RoboMoCap对齐第一视角视频与光学全身动作以支持人形学习。

## BAT-WAM: Bridging Action and Touch in World-Action Models for Dexterous Hands

- [arXiv 2611.10967](https://arxiv.org/abs/2611.10967) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10967)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10967)

BAT-WAM以RGB条件连续表示连接触觉和手状态流。

## Sampling-based Model Predictive Control as Sequential Monte Carlo Inference

- [arXiv 2611.10877](https://arxiv.org/abs/2611.10877) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10877)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10877)

以序贯蒙特卡洛的提议、更新规则和重采样统一采样式MPC。

## MoE-DAgger: Transition-Aware Router-Entropy Gating for Selective Human Correction in Phase-Structured Manipulation

- [arXiv 2611.10825](https://arxiv.org/abs/2611.10825) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10825)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10825)

利用路由历史区分正常阶段过渡与持续不确定性，以选择人工纠正。

## Look Ahead: Search-Driven Reasoning in Embodied AI

- [arXiv 2611.10769](https://arxiv.org/abs/2611.10769) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10769)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10769)

在 PushT 对冻结 ACT 动作块进行选择性束搜索；One Step Ahead 先检查名义动作块，只在预测覆盖率恶化时触发更大搜索。

## Task-Critical Part Alignment Improves Imitation of Object Interactions

- [arXiv 2611.10664](https://arxiv.org/abs/2611.10664) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10664)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10664)

任务相关部件匹配和RANSAC改善DINOBot交互模仿。

## Which Taxels, Not How Many: Tactile Sensor Placement for Dexterous Policies

- [arXiv 2611.10647](https://arxiv.org/abs/2611.10647) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10647)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10647)

受控触觉布置研究分离传感器数量、接触相关性与编码布局。

## ReSkill: Selective Self-Improvement for Robot Manipulation

- [arXiv 2611.10510](https://arxiv.org/abs/2611.10510) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10510)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10510)

开发时编码代理定位能力缺口、验证局部技能修订，并部署无需运行时代理调用的冻结程序。

## Tactile Sensors Are an Effective Substitute for Wrist Cameras in Contact-Rich or Occluded Manipulation

- [arXiv 2611.10490](https://arxiv.org/abs/2611.10490) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10490)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10490)

受控视触觉ACT比较检验触觉阵列能否替代腕相机。

## Grip, Trace, Write: Force-Aware Imitation and Reinforcement Learning for High-DoF Robotic Handwriting

- [arXiv 2611.10451](https://arxiv.org/abs/2611.10451) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10451)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10451)

通过力感知模仿与强化学习分离保笔抓握和手臂书写控制。

## SimDuoReal: Object-Centric Bimanual Policy for Emergent Dexterity

- [arXiv 2611.10410](https://arxiv.org/abs/2611.10410) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10410)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10410)

将物体中心强化学习专家蒸馏为统一双臂灵巧策略。

## GUARD: Anomaly-Informed Q-Steering for Generative Robot Policies in Dexterous Manipulation

- [arXiv 2611.10343](https://arxiv.org/abs/2611.10343) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10343)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10343)

异常信号训练的Q梯度在推理时引导冻结生成策略。

## BATCH: Behavior Alignment for Cross-Embodiment Learning from Humans

- [arXiv 2611.10148](https://arxiv.org/abs/2611.10148) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10148)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10148)

循环一致时序对齐支持人类与机器人视频动作联合训练及风格迁移。

## UniLatent: Cross-Embodiment Transfer via Latent Observation Alignment

- [arXiv 2611.10061](https://arxiv.org/abs/2611.10061) · v1 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2611.10061)
- 收录历史: [2026-11-10 (v1, new)](../daily/2026-11-10.zh-CN.md#arxiv-2611.10061)

以仿真配对观测对齐跨本体隐编码。

## Lights, Camera, Malfunction: When Illumination Robustness Leaves VLA Models Blind to Color

- [arXiv 2607.14698](https://arxiv.org/abs/2607.14698) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2607.14698)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2607.14698)

扩展到显式依赖颜色的真机任务，并增加跨模型评估和渲染协议说明。

## RoboLineage: Agent-Native Data Lifecycle Governance Across Robot Policy Iterations

- [arXiv 2606.22142](https://arxiv.org/abs/2606.22142) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2606.22142)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2606.22142)

澄清跨轮再采集统计口径、修正中间轮次数值，并增加机器人数据谱系代理的存储/本地模型成本核算。

## Frequency-Aware Flow Matching for Continuous and Consistent Robotic Action Generation

- [arXiv 2606.20135](https://arxiv.org/abs/2606.20135) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2606.20135)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2606.20135)

为频率感知流匹配动作新增带宽匹配低通滤波对照及系数/损失权重消融。

## Tac-DINO: Learning Tactile Features with Patch Alignment

- [arXiv 2606.12069](https://arxiv.org/abs/2606.12069) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2606.12069)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2606.12069)

将Tac-DINO重构为Touch3D/CoMT-Bench与GeoTAC体系，并增加表征检索之外的下游视觉触觉操作评估。

## RoboWits: Unexpected Challenges for Robotic Creative Problem Solving

- [arXiv 2605.30326](https://arxiv.org/abs/2605.30326) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2605.30326)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2605.30326)

增加重复评估、全任务分析、示范规模实验及匹配仿真/真机的种子任务到变体比较；变体数量由208修正为200。

## OASIS: Observation-Action Space Alignment via SE(3) Trajectory Prediction for Robotic Manipulation

- [arXiv 2605.25829](https://arxiv.org/abs/2605.25829) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2605.25829)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2605.25829)

新增随机种子波动与解码器注意力分析，并澄清哪些OASIS比较具有匹配训练/评估协议。

## Beyond Action Residuals: Real-World Robot Policy Steering via Bottleneck Latent Reinforcement Learning

- [arXiv 2605.19919](https://arxiv.org/abs/2605.19919) · v2 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2605.19919)
- 收录历史: [2026-11-10 (v2, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2605.19919)

补充与平滑动作残差基线的成功率—平滑度比较，明确冻结策略瓶颈RL是在离线训练已支持的行为范围内进行引导。

## MolmoB0T: Large-Scale Simulation Enables Zero-Shot Manipulation

- [arXiv 2603.16861](https://arxiv.org/abs/2603.16861) · v3 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2603.16861)
- 收录历史: [2026-11-10 (v3, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2603.16861)

为纯仿真训练操作策略补充等训练预算的历史帧对照与外部零样本基准分析。

## HuMI: Humanoid Whole-Body Manipulation from Humanoid-Free Demonstrations

- [arXiv 2602.06643](https://arxiv.org/abs/2602.06643) · v3 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2602.06643)
- 收录历史: [2026-11-10 (v3, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2602.06643)

为无需人形机器人在场的全身操作数据采集补充等示范时间比较及更多TWIST2任务对照。

## SyncTwin: Fast Digital Twin Construction and Synchronization for Safe Robotic Manipulation

- [arXiv 2601.09920](https://arxiv.org/abs/2601.09920) · v3 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2601.09920)
- 收录历史: [2026-11-10 (v3, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2601.09920)

为real-to-sim-to-real数字孪生增加位姿跟踪、内存/延迟比较，并澄清避障评分。

## Tactile MNIST: Benchmarking Active Tactile Perception

- [arXiv 2506.06361](https://arxiv.org/abs/2506.06361) · v4 · [最新归档](../daily/2026-11-10.zh-CN.md#arxiv-2506.06361)
- 收录历史: [2026-11-03 (v3, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2506.06361) · [2026-11-10 (v4, revised)](../daily/2026-11-10.zh-CN.md#arxiv-2506.06361)

新增从仿真到真实触觉数据的概念验证及四组件迁移消融。

## On Agentic Manipulation Policies

- [arXiv 2611.09892](https://arxiv.org/abs/2611.09892) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09892)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09892)

AMP1 让通用模型编写并执行机器人控制代码，并可加入跨回合持久记忆。

## Grasp-TAGS: Task-Aware Grasp Selection via Critic Distillation for Prehensile Loco-Manipulation

- [arXiv 2611.09864](https://arxiv.org/abs/2611.09864) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09864)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09864)

将多抓取 PPO critic 蒸馏为效用网络，按后续重排目标选择抓取点。

## SURE:Spatiotemporal Uncertainty Representation for Efficient Vision-Language-Action Learning

- [arXiv 2611.09684](https://arxiv.org/abs/2611.09684) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09684)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09684)

以概率动作解码器和 Soft-DTW 对齐建模空间与时间不确定性，降低对示范姿态及速度的敏感性。

## Autonomous Particle Image Velocimetry Using Zero-Shot Sim-to-Real Reinforcement Learning

- [arXiv 2611.09679](https://arxiv.org/abs/2611.09679) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09679)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09679)

强化学习策略控制六自由度机械臂相机，通过流场估计与不确定性定位和解析水翼尾流。

## ODEAction: From Predicting Chunks to Evolving Actions

- [arXiv 2611.09672](https://arxiv.org/abs/2611.09672) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09672)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09672)

通过学习动作转移场并积分ODE，连续递推动作，替代独立动作块预测。

## DKWBC: Decoupling Motion Tracking and Balancing for Humanoid Whole-Body Control

- [arXiv 2611.09605](https://arxiv.org/abs/2611.09605) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09605)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09605)

将逆动力学与 PD 跟踪结合，并用学习残差专门处理平衡。

## DexDICE: Reconciling Safety and Performance via Dual-Expert Offline Imitation Learning

- [arXiv 2611.09433](https://arxiv.org/abs/2611.09433) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09433)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09433)

DexDICE 将遵守安全规范但可能次优的示范与高性能但可能不安全的示范分开建模，通过分布校正和安全支持集约束学习策略。论文评估了重新整理的 38 个 DSRL 任务及使用遥操作数据训练的实体移动机器人；实体实验 10 次均到达目标，未观察到安全违规。适用于混合质量示范下的机器人策略学习。

## HiMEM: Hippocampus-Inspired Memory Consolidation, Pruning, and Composition for Vision-Language-Action Models in 3D Scenes

- [arXiv 2611.09355](https://arxiv.org/abs/2611.09355) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09355)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09355)

HiMEM 将机器人执行经历整合为语义操作规则，剪除冗余情节记忆，并组合检索到的记忆以辅助 VLA 动作生成。

## Probably Safe Sim-to-Real Transfer with Lifetime Validity

- [arXiv 2611.09344](https://arxiv.org/abs/2611.09344) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09344)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09344)

Dejavu 仅利用已部署安全基线策略收集的轨迹，在候选仿真策略部署前进行认证。方法结合逐决策重要性采样、投注置信序列及可求和失败概率预算，使无界次数的策略升级仍具有统计有效性。其目标是持续更新策略过程中的安全认证，而不只是一次性的仿真到现实迁移。

## Horizon-Coupled Obstacle Guidance for Relative-Action Diffusion Policies

- [arXiv 2611.09340](https://arxiv.org/abs/2611.09340) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09340)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09340)

将相对动作累积成轨迹，并在去噪时把SDF障碍反馈传播到整个动作时域，无需重训。

## MDF++: Visuo-Tactile World Action Model with End-to-end Representation Learning

- [arXiv 2611.09293](https://arxiv.org/abs/2611.09293) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09293)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09293)

视觉触觉世界动作模型端到端学习控制表征，以多任务跨模态训练避免特征坍塌。

## SUGARv2: Learning Diverse Visual Humanoid Loco-Manipulation Skills from Synthesized Interaction References

- [arXiv 2611.09266](https://arxiv.org/abs/2611.09266) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09266)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09266)

用可复用模板合成交互参考，再以特权教师、视觉蒸馏与强化学习获得全身移动操作技能。

## Augmentron: Scalable Multi-View Visual Augmentation for Robot Learning

- [arXiv 2611.09145](https://arxiv.org/abs/2611.09145) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09145)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09145)

建立可复用场景表征并按记录相机位姿渲染，生成时序与多视角一致增强。

## Auditing Grasp Feasibility Predictors with Planner-Verified Counterfactuals

- [arXiv 2611.09130](https://arxiv.org/abs/2611.09130) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09130)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09130)

保持抓取姿态不变、向接近路径加入障碍，并由规划器重标可行性，审计预测器是否真正理解碰撞几何。

## TouchAnnotator: Multi-Source Tactile Supervision with Privileged-View Distillation

- [arXiv 2611.09129](https://arxiv.org/abs/2611.09129) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09129)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09129)

TouchAnnotator 将手套压力、几何推导的人手接触和机器人指尖形变统一为双手触觉场。训练教师使用第一视角与腕部视角，推理仅需第一视角视频和估计手姿。评估涵盖 EgoTouch、零样本 FPHA 及 860 段同步手套记录；在实测记录上，时间准确率和体积 IoU 分别提升 5.38 和 5.02 个百分点。

## Toward the Era of Agentic Embodied Intelligence

- [arXiv 2611.09124](https://arxiv.org/abs/2611.09124) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09124)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09124)

A2-MEAS 结合纠错代码、执行历史、MetaBrain 引导，以及包含潜在世界模型的 A2-WLA 策略。

## ToolDex: An Ego-Exo Human Demonstration Dataset for Creative Physical Tool Use

- [arXiv 2611.09036](https://arxiv.org/abs/2611.09036) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.09036)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.09036)

以同步第一/第三人称多视角记录人类创造性工具使用，并提供推理、重建与机器人策略学习基准。

## RevoSim: Scalable Multimodal Tactile Simulation for Dexterous Manipulation

- [arXiv 2611.08939](https://arxiv.org/abs/2611.08939) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08939)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08939)

面向 Revo3 灵巧手的同步多模态触觉仿真，用于操作策略训练。

## HOC2R: Hand-Object Contact Trajectories for Human-to-Robot Motion Transfer

- [arXiv 2611.08920](https://arxiv.org/abs/2611.08920) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08920)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08920)

结合冻结视觉特征与学习头，从人类视频提取可供机器人使用的接触轨迹。

## FATHOM: World-Model-Guided Diffusion Action-Trajectory Selection for Sparse-Marker AUV Tracking

- [arXiv 2611.08898](https://arxiv.org/abs/2611.08898) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08898)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08898)

循环状态空间模型融合稀疏光标记、惯性与动作历史，再用预测结果选择扩散生成的推进器轨迹。

## Lodos: A Lightweight Simulator Designed for Contact-Rich Interactions with Detailed Meshes

- [arXiv 2611.08872](https://arxiv.org/abs/2611.08872) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08872)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08872)

面向 GPU 的仿真器为机器人学习与控制中的精细网格接触加速。

## Lodos-v2: An Efficient Primal Formulation of the Exact Frictional Contact Problem

- [arXiv 2611.08868](https://arxiv.org/abs/2611.08868) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08868)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08868)

加入精确摩擦接触求解器，并支持关节限位与焊接约束的整合。

## STRIDE: Learning Humanoid Locomotion in Minutes with Acceleration-Based Rewards

- [arXiv 2611.08857](https://arxiv.org/abs/2611.08857) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08857)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08857)

采用只需 IMU 的加速度奖励，结合离策略 RL、高增益控制与左右对称增强。

## It Takes Two to Tangram: Multi-Agent Object Centric Reinforcement Learning for Assembly

- [arXiv 2611.08814](https://arxiv.org/abs/2611.08814) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08814)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08814)

将每个拼块视为协作智能体，用图网络策略协调平面装配。

## VICTR: Value-Informed In-Context Learning for Vision-Language-Action Models

- [arXiv 2611.08698](https://arxiv.org/abs/2611.08698) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08698)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08698)

按示范条件下估计的任务进度检索动作上下文，而非只依赖视觉相似性。

## ForPC: Force-Aware Whole-Body Control for Precise Humanoid Cart Pushing

- [arXiv 2611.08664](https://arxiv.org/abs/2611.08664) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08664)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08664)

两阶段强化学习从机载观测推断力与状态潜变量，协调全身残差控制。

## CS-Pi: Constraint-Satisfying Flow Policy Sampling

- [arXiv 2611.08654](https://arxiv.org/abs/2611.08654) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08654)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08654)

通过采样、投影、重新加噪，在不重训流策略的情况下施加部署时约束。

## Q-OIL: Optimistic Exploration in Learning from Human Interventions

- [arXiv 2611.08576](https://arxiv.org/abs/2611.08576) · v1 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2611.08576)
- 收录历史: [2026-11-09 (v1, new)](../daily/2026-11-09.zh-CN.md#arxiv-2611.08576)

利用进度感知的人工干预模型和解耦 critic，将不完美纠错用作探索指引。

## WorldBridge: Bridging Video and Action for Task Generalization in World Action Models

- [arXiv 2610.40748](https://arxiv.org/abs/2610.40748) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2610.40748)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.40748) · [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2610.40748)

通过结构化注意力、联合流匹配与双尺度视觉记忆连接视频和动作专家。

## CompVLA: A Variable Compliance Vision-Language-Action Model for Contact-rich Manipulation

- [arXiv 2609.23614](https://arxiv.org/abs/2609.23614) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2609.23614)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2609.23614)

在运动输出之外增加柔顺专家预测刚度与虚拟位移，以几何阻抗控制执行，推理阶段无需力/力矩传感。

## Improving Imitation Learning Efficiency for Manipulation through Geometric Prior Pretraining

- [arXiv 2609.12721](https://arxiv.org/abs/2609.12721) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2609.12721)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2609.12721)

先用简化几何抓取/放置/推动轨迹预训练 ACT，再进行任务微调。

## MATE: Asynchronous Multi-Rate Diffusion Policy Composition

- [arXiv 2607.17257](https://arxiv.org/abs/2607.17257) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2607.17257)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2607.17257)

以不同频率组合独立训练的扩散策略，将延迟的去噪引导重映射到共同动作坐标系。

## DexTeleop-0: Force-Aware Bimanual Dexterous Teleoperation with Ego-Centric Perception towards Shared Autonomy

- [arXiv 2606.23431](https://arxiv.org/abs/2606.23431) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2606.23431)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2606.23431)

在双手灵巧遥操作中，以机器人端触觉残差控制修正人手重定向指令，结合接触力跟踪与预测力矩正则。

## Real-Time Execution with Autoregressive Policies

- [arXiv 2606.13355](https://arxiv.org/abs/2606.13355) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2606.13355)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2606.13355)

π0-REALFAST 通过前缀条件、约束令牌解码及多候选轨迹，实现自回归动作策略的异步执行。

## CLAW: Continuous Latent Action World Models via Adversarial Regularization

- [arXiv 2606.04130](https://arxiv.org/abs/2606.04130) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2606.04130)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2606.04130)

从无动作标注视频联合学习连续潜动作和扩散世界模型，通过对抗正则抑制未来画面泄漏，支持模仿与潜空间规划。

## ObjView-Bench: Rethinking Difficulty and Deployment for Object-Centric View Planning

- [arXiv 2605.10707](https://arxiv.org/abs/2605.10707) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2605.10707)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2605.10707)

在几何难度和物理部署约束下，评估物体中心的下一最佳视角规划。

## Learning-augmented robotic automation for real-world manufacturing

- [arXiv 2604.22235](https://arxiv.org/abs/2604.22235) · v2 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2604.22235)
- 收录历史: [2026-11-09 (v2, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2604.22235)

将学习式线缆插入、焊接控制器及三维安全监测整合到传统制造流程中。

## BLaFA: Bridging Language to 3D Functional Affordances for Dexterous Robotic Grasping in Tool Use

- [arXiv 2604.08410](https://arxiv.org/abs/2604.08410) · v3 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2604.08410)
- 收录历史: [2026-11-09 (v3, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2604.08410)

将语言落到 3D 高斯场景的工具接触关键点，再映射为灵巧抓取约束。

## VLD: Visual Learned Distance as an Interface for Reinforcement Learning Navigation

- [arXiv 2512.07976](https://arxiv.org/abs/2512.07976) · v3 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2512.07976)
- 收录历史: [2026-11-09 (v3, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2512.07976)

将视频训练的视觉目标距离预测器与基于几何条件噪声训练的强化学习导航器解耦。

## Predictive Representation Learning for Manipulation via Streaming Egocentric 3D Hand Forecasting

- [arXiv 2511.18127](https://arxiv.org/abs/2511.18127) · v3 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2511.18127)
- 收录历史: [2026-11-09 (v3, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2511.18127)

以第一视角视频、语言及 ROI 增强记忆自回归预测三维手部状态，预训练可迁移的操作表征。

## ManiTaskGen: A Comprehensive Task Generator for Benchmarking and Improving Vision-Language Agents on Embodied Decision-Making

- [arXiv 2505.20726](https://arxiv.org/abs/2505.20726) · v3 · [最新归档](../daily/2026-11-09.zh-CN.md#arxiv-2505.20726)
- 收录历史: [2026-11-09 (v3, revised)](../daily/2026-11-09.zh-CN.md#arxiv-2505.20726)

从包含可放置区域的场景图生成导航—抓取—放置任务，并用任务反馈支持代理反思。

## Latent RL Priors for Data-Efficient Dexterous Manipulation

- [arXiv 2611.08458](https://arxiv.org/abs/2611.08458) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08458)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08458)

Latent RL Prior冻结由特权状态强化学习得来的动作解码器，再由示范学习图像到潜在接口。

## Social Humanoid: Socially Responsive Human-Humanoid Interaction

- [arXiv 2611.08407](https://arxiv.org/abs/2611.08407) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08407)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08407)

Social Humanoid联合建模人—机器人运动，并以保接触的自适应重定向构建数据。

## SLA: Scaling Spatial-Language-Action Model via Continual Pre-training

- [arXiv 2611.08373](https://arxiv.org/abs/2611.08373) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08373)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08373)

SLA在pi0.5持续预训练及下游适配期间维持三维教师对齐。

## MOMASPLAT: Dynamic Novel-View Demonstration Augmentation for Mobile Manipulation

- [arXiv 2611.08372](https://arxiv.org/abs/2611.08372) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08372)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08372)

MOMASPLAT分别重建静态场景与运动物体，从新底座位姿合成完整示范。

## SHORE: Stability-Hybrid On-Policy Reinforcement Learning for Online Bin Packing

- [arXiv 2611.08364](https://arxiv.org/abs/2611.08364) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08364)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08364)

SHORE将稳定性概率与稳定条件收益结合，用于在线装箱。

## GPWM: Modeling the World as 3D Particle Motion

- [arXiv 2611.08338](https://arxiv.org/abs/2611.08338) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08338)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08338)

GPWM在三维空间预测粒子与刚体运动，并搜索潜在噪声生成接触密集计划。

## RM-VLM: From Natural-Language Task Descriptions to Vision-Grounded Reward Machines

- [arXiv 2611.08308](https://arxiv.org/abs/2611.08308) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08308)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08308)

RM-VLM把语言任务分解为奖励机命题，用冻结VLM落地视觉状态，并以概率自动机状态处理非马尔可夫奖励学习。

## Aligning Policy Encoders with a Shape Teacher

- [arXiv 2611.08275](https://arxiv.org/abs/2611.08275) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08275)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08275)

训练时以Point-MAE物体几何指导图像策略编码器，部署仍只用图像。

## STEP: Spatiotemporal Training with Explicit Prediction for Perceptive Humanoid Locomotion

- [arXiv 2611.08097](https://arxiv.org/abs/2611.08097) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08097)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08097)

STEP 结合跨模态掩码预测及动作条件潜在下一状态预测，训练人形控制表示。

## Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour

- [arXiv 2611.08056](https://arxiv.org/abs/2611.08056) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08056)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08056)

渐进模仿先学习跑酷技能，再减弱动作先验以适配手膝支撑。

## HITCH: Teaching a Vision-Language Model to Operate a Humanoid through a Whole-Body Harness

- [arXiv 2611.08039](https://arxiv.org/abs/2611.08039) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.08039)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.08039)

HITCH 提供三维点感知及全身指令接口，再训练 VLM 学习可复用的人形操作能力。

## Structure from Collision via Hypothesis-Space Reasoning

- [arXiv 2611.07900](https://arxiv.org/abs/2611.07900) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07900)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07900)

假设空间碰撞结构推断通过变形识别隐藏空腔，再用可微粒子仿真优化。

## TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- [arXiv 2611.07881](https://arxiv.org/abs/2611.07881) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07881)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07881)

TactileLab 以刚体仿真的触觉流近似剪切，并将真实传感图像转换到仿真表示。

## AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction

- [arXiv 2611.07712](https://arxiv.org/abs/2611.07712) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07712)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07712)

AffectiveVLA 为人形社交接触加入意图门控、柔顺控制和语音停止。

## ArtCrafter: Feed-Forward Generation of Articulated 3D Object with Analytic Joint Derivation

- [arXiv 2611.07658](https://arxiv.org/abs/2611.07658) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07658)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07658)

ArtCrafter从静止与开启状态的两张图联合生成配对可动网格，再根据刚体变换解析计算URDF关节参数。

## GraspBench: Execution-Aware Cross-Robot Evaluation of 6-DoF Grasp Generation in MuJoCo

- [arXiv 2611.07651](https://arxiv.org/abs/2611.07651) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07651)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07651)

GraspBench 跨机器人形态评估从抓取候选到实际执行的完整流程。

## Semantics-to-Contact: A Stagewise Framework for Robust Contact-Rich Manipulation

- [arXiv 2611.07532](https://arxiv.org/abs/2611.07532) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07532)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07532)

S2C 将 VLM 语义定位与带力反馈的人在环残差强化学习分开。

## Concertina: Embodying Manipulation and Cognition in One Diffusion Vision-Language Model

- [arXiv 2611.07513](https://arxiv.org/abs/2611.07513) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07513)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07513)

Concertina将连续动作令牌和物理坐标监督直接放入共享扩散VLM，不另设动作生成Transformer。

## IMUDINO: Self-distilled Foundation Model for Inertial Sensing

- [arXiv 2611.07437](https://arxiv.org/abs/2611.07437) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07437)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07437)

IMUDINO以保留运动语义的增强和频率感知位置编码，将DINO式自蒸馏用于惯性信号，并将可穿戴IMU特征迁移到机器人里程计。

## MessyNav: Zero-Shot Navigation via Manipulation in Messy Environments

- [arXiv 2611.07417](https://arxiv.org/abs/2611.07417) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07417)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07417)

MessyNav 在 VLM 规划前显式判断可供性，决定移动或绕开障碍物。

## VREgo: Consumer VR Headsets for Learning Robot Manipulation from Egocentric Demonstrations

- [arXiv 2611.07272](https://arxiv.org/abs/2611.07272) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07272)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07272)

用消费级 VR 头手跟踪采集第一视角示范，训练仿真操作策略。

## An Empirical Study of Reinforcement Learning for Keypoint Positioning of Deformable Linear Objects

- [arXiv 2611.07261](https://arxiv.org/abs/2611.07261) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07261)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07261)

研究可变形线状物操作的强化学习训练栈、相对关键点观测与随机化。

## MAC-v2: Long-horizon model-based value expansion from pixels

- [arXiv 2611.07245](https://arxiv.org/abs/2611.07245) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07245)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07245)

MAC-v2结合无需图像重建的潜在动力学与动作分块，在像素输入的离线强化学习中进行长时域模型价值扩展。

## Spatial-UMI-Dream: Scaling World Action Models with Metric Geometry for UMI Manipulation

- [arXiv 2611.07229](https://arxiv.org/abs/2611.07229) · v1 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.07229)
- 收录历史: [2026-11-06 (v1, new)](../daily/2026-11-06.zh-CN.md#arxiv-2611.07229)

以 5B RGB-D 世界动作模型显式学习腕部相机 UMI 示范中的度量几何。

## Vision-Language Models Are Joint Denoisers in Robotic Action Generation

- [arXiv 2611.01215](https://arxiv.org/abs/2611.01215) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.01215)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01215) · [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2611.01215)

JADE 曾提出 VLM 与动作专家联合去噪；当前 arXiv 记录已撤稿。

## Why Koopman Structure Does Not Help Differentiable World Models for Humanoid Whole-Body Tracking

- [arXiv 2611.00951](https://arxiv.org/abs/2611.00951) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2611.00951)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00951) · [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2611.00951)

在仿真 G1 动作跟踪中，对比用想象轨迹梯度训练的双线性 Koopman 与 MLP 世界模型。

## SONIC-K1: Porting a Universal Humanoid Motion Tracker to a Small Humanoid on a Single GPU

- [arXiv 2610.39327](https://arxiv.org/abs/2610.39327) · v3 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2610.39327)
- 收录历史: [2026-11-06 (v3, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2610.39327)

新增面向真实机器人的后训练配方，以及同设置下新旧检查点对比。从 v0.1 跟踪器出发，v1.0 再训练 4,000 轮，加入部署扭矩限制、0–40 ms 执行延迟、增益随机化及接近扭矩上限的惩罚；单张 RTX PRO 6000 约需 9.2 GPU 小时。

## OpenTac: An Open Ecosystem for Customizable, Scalable, and Transferable 3D Tactile Sensing

- [arXiv 2610.31661](https://arxiv.org/abs/2610.31661) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2610.31661)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2610.31661)

新增高动态范围（HDR）触觉读出方法与硬件实验：在同一帧内以更低的放大器增益重读饱和触觉单元。原有真实机器人操作策略结果与跨传感器迁移实验不变。

## Evo-DexBench: Benchmarking Generalization across Related Tasks for Dexterous Manipulation

- [arXiv 2610.21180](https://arxiv.org/abs/2610.21180) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2610.21180)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2610.21180)

Core-Gen 功能相关任务迁移基准：30 tasks、6 families、1,248 模拟双灵巧手多模态示范与 tactile。

## PFM-HR: Pose Flow Matching for Humanoid Robots

- [arXiv 2608.03227](https://arxiv.org/abs/2608.03227) · v4 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2608.03227)
- 收录历史: [2026-11-06 (v4, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2608.03227)

PFM-HR从无序姿态学习冻结流匹配先验，用雅可比响应塑造人形机器人跟踪奖励。

## DenseReward: Dense Reward Learning via Failure Synthesis for Robotic Manipulation

- [arXiv 2607.13033](https://arxiv.org/abs/2607.13033) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2607.13033)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2607.13033)

DenseReward用2.7万成功/失败轨迹学习视觉语言进度评分，为机器人策略强化学习补充稀疏完成奖励。

## AnyDexRT: Calibration-Efficient Dexterous Hand Retargeting with Few-Shot Human Guidance

- [arXiv 2607.08341](https://arxiv.org/abs/2607.08341) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2607.08341)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2607.08341)

少量人体引导 anchor、自监督手指对应与接触分类器用于多种灵巧手遥操作。

## ActQuant: Sub-4-bit Action-Guided Backbone Weight-Only Quantization for Vision-Language-Action Models

- [arXiv 2605.24011](https://arxiv.org/abs/2605.24011) · v4 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2605.24011)
- 收录历史: [2026-11-06 (v4, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2605.24011)

动作感知低比特 VLA 量化：HSIC 分配张量位宽，Action-Mixed Fisher 优化缩放，并以 OmniModel.cpp 部署。

## Event-Grounded Sparse Autoencoders for Vision-Language-Action Policies

- [arXiv 2605.17204](https://arxiv.org/abs/2605.17204) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2605.17204)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2605.17204)

事件对齐SAE特征排序与保留残差的干预，用于研究VLA闭环行为的因果敏感性。

## EgoKit: Towards Unified Low-Cost Egocentric Data Collection with Heterogeneous Devices

- [arXiv 2605.16797](https://arxiv.org/abs/2605.16797) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2605.16797)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2605.16797)

跨六类设备统一自我视角与腕部视频/追踪采集工具；XR 提供头部和 26-joint 手追踪。

## VTAM: Efficient Visuo-Tactile World-Action Models for Contact-Rich Manipulation without Tactile Pretraining

- [arXiv 2603.23481](https://arxiv.org/abs/2603.23481) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2603.23481)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2603.23481)

以共享视频主干学习视觉与触觉预测，并用光流接触代理量监督动作专家；推理无需完整视频去噪。

## RoboCurate: Harnessing Diversity with Action-Verified Synthetic Data for Robot Learning

- [arXiv 2602.18742](https://arxiv.org/abs/2602.18742) · v2 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2602.18742)
- 收录历史: [2026-11-06 (v2, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2602.18742)

将逆动力学模型预测的动作在仿真器中回放，验证其与生成视频的运动一致性，再用于策略训练。

## When Vision Overrides Language: Evaluating and Mitigating Counterfactual Failures in VLAs

- [arXiv 2602.17659](https://arxiv.org/abs/2602.17659) · v3 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2602.17659)
- 收录历史: [2026-11-06 (v3, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2602.17659)

LIBERO-CF在相同场景下测试替代指令；CAG对比有语言与无语言分支动作以抑制视觉捷径。

## WoVR: World Models as Reliable Simulators for Post-Training VLA Policies with RL

- [arXiv 2602.13977](https://arxiv.org/abs/2602.13977) · v3 · [最新归档](../daily/2026-11-06.zh-CN.md#arxiv-2602.13977)
- 收录历史: [2026-11-06 (v3, revised)](../daily/2026-11-06.zh-CN.md#arxiv-2602.13977)

此记录为内容或状态修正，不代表新的研究进展。

## From Pixels to Actions - Towards Native Vision-Language-Action Policies

- [arXiv 2611.06918](https://arxiv.org/abs/2611.06918) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06918)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06918)

NEO-VLA采用轻量图像分块和视觉语言联合计算，让流匹配动作专家读取多个深度的特征，而非固定视觉编码器的最终输出。

## Perceptive Humanoid Motion from Simulation

- [arXiv 2611.06908](https://arxiv.org/abs/2611.06908) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06908)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06908)

HALO在1000个程序生成住宅中合成视觉—语言—动作数据，并组合人形技能。

## Open-HumanScale: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models

- [arXiv 2611.06817](https://arxiv.org/abs/2611.06817) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06817)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06817)

Open-HumanScale以整理后的5万小时人类第一视角语料研究数据规模效应，并将HumanWAM从纯人类预训练扩展到人机联合训练和视觉目标条件控制。

## Dexterous Robotic Hands in the Foundation-Model Era: A Full-Stack Survey of Hardware, Data, Cross-Embodiment Transfer, Learning, and Evaluation

- [arXiv 2611.06724](https://arxiv.org/abs/2611.06724) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06724)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06724)

全栈叙述性综述串联灵巧手硬件、人类数据、迁移、基础模型及评测。

## Which Physical Tactile Cues Matter for Contact-Rich Imitation Learning? A Controlled Real-Robot Study

- [arXiv 2611.06673](https://arxiv.org/abs/2611.06673) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06673)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06673)

在相同数据及策略下分离触觉RGB、几何和标记流信号。

## STARE: Scene Text-Aware multimodal Retrieval for Everyday objects

- [arXiv 2611.06089](https://arxiv.org/abs/2611.06089) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.06089)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.06089)

STARE结合场景文字与视觉语义进行自由文本物体检索，采用跨语言视觉提示和命名实体重排序。

## Learning Object-Centric Motion Priors from Human for Robotic Dexterous Manipulation

- [arXiv 2611.05979](https://arxiv.org/abs/2611.05979) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.05979)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.05979)

利用人手与物体未来状态预测构造物体中心RL奖励，并跨机器人手迁移。

## GRASP: Gradient-Guided Sampling for Contact-Rich Physics-Based Motion Retargeting

- [arXiv 2611.05754](https://arxiv.org/abs/2611.05754) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.05754)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.05754)

GRASP从存档仿真轨迹估计局部梯度，实现无需可微仿真的接触密集重定向。

## ELA: End-to-End Latent Action Policy Learning from Video Demonstrations

- [arXiv 2611.05571](https://arxiv.org/abs/2611.05571) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.05571)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.05571)

联合优化隐动作、策略与解码器，结合视频及少量带动作标注的机器人示范。

## Ctrl-F: Force as an Interface for Humanoid Loco-Manipulation

- [arXiv 2611.05507](https://arxiv.org/abs/2611.05507) · v1 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.05507)
- 收录历史: [2026-11-05 (v1, new)](../daily/2026-11-05.zh-CN.md#arxiv-2611.05507)

以显式接触力指令连接动作模仿与物体交互。

## Learning to Live: A Step Toward Lifelong Embodied Intelligence

- [arXiv 2611.00180](https://arxiv.org/abs/2611.00180) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.00180)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00180) · [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2611.00180)

LIFE整合持续机器人感知、记忆和行动；本次修订更新RoboBeats记忆评测与基线来源。

## AuroraWorld: Structured 4D World Modeling for Exo-to-Ego Video Generation in Robot Manipulation

- [arXiv 2611.00177](https://arxiv.org/abs/2611.00177) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2611.00177)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00177) · [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2611.00177)

AuroraWorld用结构化4D建模将外视角机器人视频转换为第一视角训练数据；v2实质修改评测呈现与基线协议。

## HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World

- [arXiv 2610.23479](https://arxiv.org/abs/2610.23479) · v3 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2610.23479)
- 收录历史: [2026-10-21 (v2, substantive-revision)](../daily/2026-10-21.zh-CN.md#arxiv-2610.23479) · [2026-11-05 (v3, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2610.23479)

共享14工具机器人框架，将SAM3分割与几何定位、可选短文本任务技能和薄本体适配器分开。

## Reverse to Advance: Teleoperation-Cost Effective Hard Policy Learning from Reversed Easy Tasks

- [arXiv 2607.13455](https://arxiv.org/abs/2607.13455) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2607.13455)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2607.13455)

Auto-E2H 利用简单任务的反向轨迹及迭代过滤数据学习困难操作。新增附录显著增强可审查性，覆盖价值评估器对照、训练种子波动、人工成本及方向相关接触阻力下的失效边界。

## Warp: Structured Output-Space Adaptation for Frozen Robot Policies

- [arXiv 2606.31043](https://arxiv.org/abs/2606.31043) · v4 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2606.31043)
- 收录历史: [2026-11-05 (v4, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2606.31043)

用结构化单调样条适配冻结机器人策略；本次新增匹配SplineRes对照和诊断，区分参数化优势与非线性动作重塑。

## AutoDex: An Automated Real-World System for Dexterous Grasping Data Collection

- [arXiv 2606.23689](https://arxiv.org/abs/2606.23689) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2606.23689)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2606.23689)

AutoDex 执行并标注生成的灵巧抓取，同时重置物体。本次修订将原先单纯强调吞吐量的叙述改为明确区分人工注意时间、总耗时及数据质量，并承认仍需间歇性干预。

## Provably Safe, Yet Scalable Reinforcement Learning

- [arXiv 2606.14536](https://arxiv.org/abs/2606.14536) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2606.14536)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2606.14536)

PS2-RL结合学习备用策略与可微控制不变投影；v2新增多约束机器人控制测试并分析安全与性能来源。

## Bridging the Morphology Gap: Adapting VLA Models to Dexterous Manipulation via Intent-Conditioned Fine-Tuning

- [arXiv 2606.12109](https://arxiv.org/abs/2606.12109) · v3 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2606.12109)
- 收录历史: [2026-11-05 (v3, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2606.12109)

InDex 将同步的末端执行器/抓取意图预测与扩散式灵巧手解码器结合。更名后的修订版新增留出物体实例评估，并实质性修改训练预算及意图时序干预的试验说明。

## FLAG: Flow Policy MaxEnt-RL by Latent Augmented Guidance

- [arXiv 2605.30749](https://arxiv.org/abs/2605.30749) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2605.30749)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2605.30749)

FLAG用局部重要性采样训练最大熵强化学习流策略；v2新增理论近似的实证检查并收窄性能主张。

## AcroRL: Learning Aggressive Quadrotor Inversion using Bidirectional Thrust

- [arXiv 2605.24301](https://arxiv.org/abs/2605.24301) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2605.24301)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2605.24301)

AcroRL学习双向推力四旋翼翻转的参考轨迹调制；v2扩展仿真可靠性报告并明确小规模真机证据。

## Learning Soft Robotic Dynamics with Active Exploration

- [arXiv 2510.27428](https://arxiv.org/abs/2510.27428) · v2 · [最新归档](../daily/2026-11-05.zh-CN.md#arxiv-2510.27428)
- 收录历史: [2026-11-05 (v2, revised)](../daily/2026-11-05.zh-CN.md#arxiv-2510.27428)

SoftAE 通过不确定性驱动的乐观探索学习可复用的软体机器人动力学。本次修订新增软体与刚体接触实验及更强的探索/控制对照；原有跨平台验证和真机 2 毫米到达误差并非新增结果。

## DreamX: Video Diffusion Model is a Universal Latent Action Learner

- [arXiv 2611.05377](https://arxiv.org/abs/2611.05377) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.05377)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.05377)

从预训练视频扩散模型中为每个潜在帧提取四个动作标记，构建人类与机器人视频共享的运动接口。

## PolicyIK: High-Precision Inverse Kinematics for Robot Arms with Reinforcement Learning

- [arXiv 2611.05372](https://arxiv.org/abs/2611.05372) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.05372)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.05372)

目标条件强化学习学习精确到达和持续保持。

## GUILD: Guided Iterative Data Collection for Imitation Learning

- [arXiv 2611.05368](https://arxiv.org/abs/2611.05368) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.05368)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.05368)

结合VLM采集建议和预测性数据归因，迭代指导后续示范。

## PyRUA-DataFarm: LLM Agent as a Cost-Efficient Teleoperator for Real-Ready Robot Data

- [arXiv 2611.05320](https://arxiv.org/abs/2611.05320) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.05320)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.05320)

代码智能体依据一次校准轨迹构建场景、控制器和判定器，再渲染多视角动作标注数据。

## RoboTryOn: Synthesizing Dexterous Robot Demonstrations from Human Videos via Virtual Try-On

- [arXiv 2611.05163](https://arxiv.org/abs/2611.05163) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.05163)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.05163)

将人类视频转换成目标机器人视频，再用深度感知逆动力学标注动作。

## Coordinating Humanoid Loco-Manipulation through Action-Conditioned Latent Foresight

- [arXiv 2611.04839](https://arxiv.org/abs/2611.04839) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04839)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04839)

执行前以终点进度和时间一致性评价候选指令序列。

## Future Representation Distillation for Imagination-Free World Action Models

- [arXiv 2611.04527](https://arxiv.org/abs/2611.04527) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04527)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04527)

DreamFree把视频预测表征蒸馏到当前观测编码器，控制时无需生成未来视频。

## Action Intent as a Bridge: Transferring Manipulation Knowledge from Human-Centric Videos to Robots

- [arXiv 2611.04522](https://arxiv.org/abs/2611.04522) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04522)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04522)

通过显式与隐式动作意图对齐人类和机器人域。

## Human-to-Robot Transfer via Bridging Representation and Action Space in VLAs

- [arXiv 2611.04391](https://arxiv.org/abs/2611.04391) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04391)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04391)

H2RB 结合几何约束观测、共享动作潜变量和独立人机解码器，实现非配对迁移。

## RAFT: Reasoning-Aligned Fine-Tuning Improves Robustness of VLA Post-Training

- [arXiv 2611.04368](https://arxiv.org/abs/2611.04368) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04368)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04368)

先用推理标注训练LoRA，再冻结适配器进行动作微调。

## FEIJOA: Task-Driven Grounding and Execution for Mobile Manipulation

- [arXiv 2611.04080](https://arxiv.org/abs/2611.04080) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04080)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04080)

在RGB-D上按任务进行测试时指代落地，并检查技能前提与执行结果。

## Controlling Action-Head Co-Adaptation to VLM Representation Anisotropy

- [arXiv 2611.04006](https://arxiv.org/abs/2611.04006) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.04006)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.04006)

AdaIE 根据在线估计的动作头敏感度重加权 VLM 通道，不增加可训练参数，推理时冻结统计量。

## AIRoA-0: Long-Horizon, Precise, Cross-Embodiment Manipulation from Handheld Data

- [arXiv 2611.03815](https://arxiv.org/abs/2611.03815) · v1 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.03815)
- 收录历史: [2026-11-04 (v1, new)](../daily/2026-11-04.zh-CN.md#arxiv-2611.03815)

用16,151小时手持夹爪示范学习双臂操作，训练数据采集不需要机器人。

## Democratizing Robot-Use Agents: A Unified Harness with Open Models

- [arXiv 2611.01560](https://arxiv.org/abs/2611.01560) · v2 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2611.01560)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01560) · [2026-11-04 (v2, revised)](../daily/2026-11-04.zh-CN.md#arxiv-2611.01560)

开放模型机器人使用框架支持工具式操控，并分析有效机器人使用所需的能力。

## Fine-Tuning VLAs with Self-Demonstrated Generative Control for Multi-Task Manipulation

- [arXiv 2608.19490](https://arxiv.org/abs/2608.19490) · v2 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2608.19490)
- 收录历史: [2026-11-04 (v2, revised)](../daily/2026-11-04.zh-CN.md#arxiv-2608.19490)

将VLA在目标机器人上的自身交互轨迹与专家示范联合微调，以保留预训练技能。

## DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World

- [arXiv 2606.11901](https://arxiv.org/abs/2606.11901) · v2 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2606.11901)
- 收录历史: [2026-11-04 (v2, revised)](../daily/2026-11-04.zh-CN.md#arxiv-2606.11901)

DuoBench通过11个任务和分阶段仿真/实机协议评估双臂协作。

## DynaFLIP: Rethinking Robotics Perception via Tri-Modal-Dynamics Guided Representation

- [arXiv 2605.30350](https://arxiv.org/abs/2605.30350) · v2 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2605.30350)
- 收录历史: [2026-11-04 (v2, revised)](../daily/2026-11-04.zh-CN.md#arxiv-2605.30350)

DynaFLIP对齐图像变化、语言和三维流，预训练与动作相关的视觉表征。

## DexCanvas: Bridging Human Demonstrations and Robot Learning for Dexterous Manipulation

- [arXiv 2510.15786](https://arxiv.org/abs/2510.15786) · v3 · [最新归档](../daily/2026-11-04.zh-CN.md#arxiv-2510.15786)
- 收录历史: [2026-11-04 (v3, revised)](../daily/2026-11-04.zh-CN.md#arxiv-2510.15786)

DexCanvas新增统一策略以重建带力标注的人类示范，并加入未见物体评测、接触感知下游学习和仿真机器人手重定向。

## Pixel: A Co-Designed Full-Stack Robot System for Learning General-Purpose Mobile Manipulation

- [arXiv 2611.03648](https://arxiv.org/abs/2611.03648) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03648)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03648)

Pixel联合设计轮式人形硬件、示范接口、全身控制与分层策略学习。

## Pixel-UMI: Learning Environment-Aware Whole-Body Manipulation from Sensorized Human Demonstrations

- [arXiv 2611.03647](https://arxiv.org/abs/2611.03647) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03647)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03647)

Pixel-UMI结合几何感知人类示范重定向、视角掩码与在线DAgger纠正。

## EgoActionBench: Benchmarking Dense Action Captioning for Egocentric Human Videos

- [arXiv 2611.03646](https://arxiv.org/abs/2611.03646) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03646)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03646)

评估第一视角操作视频的密集原子动作描述，结合时间定位、左右/双手归属及语义与时序评分。

## TAMPAgent: Agentic Belief-Space Planning for Mobile Manipulation

- [arXiv 2611.03584](https://arxiv.org/abs/2611.03584) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03584)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03584)

TAMPAgent把LVLM与信念空间任务运动约束结合，在部分可观测条件下交替观察与行动。

## PanoTac: A Dense Three-Axis Tactile Sensor for Robust Touch-Centric Manipulation

- [arXiv 2611.03520](https://arxiv.org/abs/2611.03520) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03520)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03520)

PanoTac为学习型接触操作提供稠密法向及剪切感知。

## When Robots Outweigh Objects: How Inertia Mismatch Shapes Robot Policy Learning

- [arXiv 2611.03501](https://arxiv.org/abs/2611.03501) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03501)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03501)

受控质量与反射惯量实验研究机器人—物体惯量失配对策略学习的影响。

## ForceLDM: A Force-aware Latent Dynamics Model for Contact-Rich Manipulation

- [arXiv 2611.03294](https://arxiv.org/abs/2611.03294) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03294)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03294)

ForceLDM将特权未来力/力矩及光流动力学蒸馏到只读当前观测的学生。

## VerifLM: Physically Verified Image-Edit-Guided Goal Pose Generation for Robotic Manipulation

- [arXiv 2611.03268](https://arxiv.org/abs/2611.03268) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03268)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03268)

VerifLM把编辑图像目标转为经多种假设几何—物理世界检验的六自由度物体位姿。

## Rollout then Recycle: 3,718 Labelled Real-Robot Episodes from Benchmarking 7 Policies on 12 Tasks

- [arXiv 2611.03168](https://arxiv.org/abs/2611.03168) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03168)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03168)

公开真机数据集，汇集遥操作演示和七种模仿学习/VLA 策略在共同任务上的标注执行轨迹。

## FineCraft: Enhancing VLA Models for Fine-Grained Manipulation

- [arXiv 2611.03163](https://arxiv.org/abs/2611.03163) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03163)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03163)

FineCraft在独立适配DINOv2-DiT与π0.5策略间路由任务，结合局部视觉及专家延续示范。

## KlaskTron: An Open-Source Platform for Physical Adversarial Multi-Agent RL

- [arXiv 2611.03138](https://arxiv.org/abs/2611.03138) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03138)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03138)

开源桌面对抗机器人平台，提供 Isaac Lab 数字孪生和学习式执行器模型。

## KlaskTron-IL: A Contact-Rich Adversarial Imitation Learning Benchmark with a Validated Sim-to-Real Bridge

- [arXiv 2611.03091](https://arxiv.org/abs/2611.03091) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03091)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03091)

为双人对抗真机平台提供分层模仿学习数据集与诊断基线。

## BeyondContact: A Reinforcement Learning Framework for Airflow-Based Non-Contact Manipulation

- [arXiv 2611.03059](https://arxiv.org/abs/2611.03059) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.03059)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.03059)

BeyondContact向Isaac Lab加入辨识气流物理，学习推吹混合及纯气流转向策略。

## ReContact: Reconstruct and Retarget Human Contacts from Video for Contact-Rich Humanoid Manipulation

- [arXiv 2611.02968](https://arxiv.org/abs/2611.02968) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02968)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02968)

物体中心接触计划稳定遮挡下重建，并以锚点和力方向一致性奖励残差控制。

## PointPilot: Unified Robotic Manipulation via Object-Centric 3D Point Flow Prediction

- [arXiv 2611.02930](https://arxiv.org/abs/2611.02930) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02930)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02930)

PointPilot预测物体中心三维点流，联合定位、子任务规划与执行，无需单独训练动作专家。

## ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction

- [arXiv 2611.02871](https://arxiv.org/abs/2611.02871) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02871)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02871)

ReGATE通过循环门融合深度与本体感知，控制人形抓取—搬运—释放。

## SomaAlign: Reliability-Aware Multimodal Representation Learning for Soft Robotic Grasping

- [arXiv 2611.02794](https://arxiv.org/abs/2611.02794) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02794)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02794)

SomaAlign从软抓取多模态传感学习可靠性感知表征，并测试冻结编码器迁移。

## Beyond Policy Patches: Distilling RL Specialists into Vision-Language-Action Policies

- [arXiv 2611.02777](https://arxiv.org/abs/2611.02777) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02777)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02777)

REPAIR用价值加权专家动作分布与在线策略状态覆盖，将RL专家蒸馏进单一流匹配VLA。

## Closing the Dynamics Gap through Self-Directed Robotic Interaction

- [arXiv 2611.02691](https://arxiv.org/abs/2611.02691) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02691)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02691)

CUE自主重建台球场景、构建跟踪工具，并在无重置条件下选择交互辨识薄弱动力学。

## Visuo-tactile Diffusion Policy for Robotic Manipulation with Auxiliary Tactile Dynamics Prediction

- [arXiv 2611.02677](https://arxiv.org/abs/2611.02677) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02677)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02677)

视触觉扩散策略在四步多模态历史上加入仅训练时使用的触觉动力学预测。

## HeLM: Hierarchical Explicit Language Memory for Non-Markovian Manipulation

- [arXiv 2611.02660](https://arxiv.org/abs/2611.02660) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02660)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02660)

HeLM在共享π0动作策略之上维护事件触发语言记忆，贯穿子任务与回合。

## DexArena: A Unified Benchmark for Long-Horizon Dexterous Manipulation

- [arXiv 2611.02629](https://arxiv.org/abs/2611.02629) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02629)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02629)

DexArena统一分阶段长程双臂灵巧操作任务与示范。

## MAPO: Mixture of Experts with Alternating Policy Optimization for Universal Humanoid Motion Tracking

- [arXiv 2611.02613](https://arxiv.org/abs/2611.02613) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02613)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02613)

MAPO交替优化路由与专家，改善混合专家策略梯度中的散度估计。

## W2A: Distilling World Priors into Action Models for Real-Time Robotic Control

- [arXiv 2611.02600](https://arxiv.org/abs/2611.02600) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02600)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02600)

W2A把压缩视频去噪特征蒸馏进动作策略，推理时移除视频模型。

## Energy-Based Policy Orchestration

- [arXiv 2611.02546](https://arxiv.org/abs/2611.02546) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02546)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02546)

EPO用策略专属可行性与跟踪能量选择并细化策略—目标对；添加专家只需训练其能量模型。

## Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety

- [arXiv 2611.02516](https://arxiv.org/abs/2611.02516) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02516)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02516)

EVOLVE累积可执行安全检查工具，审计继承规则，并随新风险出现修订。

## RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild

- [arXiv 2611.02497](https://arxiv.org/abs/2611.02497) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02497)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02497)

RoboColosseum结合分布式盲测真机比较与固定数据微调，覆盖四种本体。

## Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling

- [arXiv 2611.02474](https://arxiv.org/abs/2611.02474) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02474)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02474)

联合预测视频、动作与 GeoDelta 几何运动；以交互区域注意力和状态转折聚合，将物体与本体运动关系用于控制。

## ANCHOR: KL-Anchored Adaptation for Stable Offline-to-Online RL

- [arXiv 2611.02177](https://arxiv.org/abs/2611.02177) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02177)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02177)

ANCHOR在不回放离线数据的离线转在线RL中，先以KL约束将actor锚定预训练策略，再逐步退火。

## GoalDex: Learning Image-Goal-Conditioned Policies for Dexterous In-Hand Manipulation

- [arXiv 2611.02171](https://arxiv.org/abs/2611.02171) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02171)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02171)

GoalDex把特权教师蒸馏为RGB/本体感知、图像目标条件灵巧重定向策略，无显式姿态估计。

## Back to the Future: Predicting Long-Horizon Dynamics with Retrospective Correction for Disturbance-Aware Retrieval

- [arXiv 2611.02073](https://arxiv.org/abs/2611.02073) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.02073)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.02073)

DARE追溯修正先前预测物体状态、重跑关系动力学，规划低扰动取物。

## CompliantBot: Learning Whole-Body Compliance across Task Interfaces for Humanoid Control

- [arXiv 2611.01748](https://arxiv.org/abs/2611.01748) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01748)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01748)

CompliantBot通过交互力场与负载相关奖励权重训练全身顺应与任务恢复。

## ODE Policy: Robot Learning via Action Dynamics, Not Actions

- [arXiv 2611.01729](https://arxiv.org/abs/2611.01729) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01729)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01729)

ODE Policy学习动作导数并从上一动作积分，面向模仿学习和RL连续控制。

## Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence

- [arXiv 2611.01677](https://arxiv.org/abs/2611.01677) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01677)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01677)

流式多视角世界模型结合视图-时间注意力、显式3D高斯场景上下文及门控线性注意力；机器人WAM复用视频DiT并引入共享注意力的独立动作专家。

## HuG: Learning Humanoid Whole-Body Affordance-Aware Grasping with Active Perception

- [arXiv 2611.01659](https://arxiv.org/abs/2611.01659) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01659)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01659)

HuG耦合主动视点选择、全身抓取可供性与控制器在环可行性过滤。

## UA-Depth: Uncertainty-Aware Depth Restoration for Material-Agnostic Object Manipulation

- [arXiv 2611.01645](https://arxiv.org/abs/2611.01645) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01645)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01645)

UA-Depth联合恢复困难透明/反光材质的度量深度及不确定性。

## SCOUT: Planning under Occlusion via Object-Centric World Model Rollouts

- [arXiv 2611.01600](https://arxiv.org/abs/2611.01600) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01600)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01600)

SCOUT结合物体中心遮挡重建、LLM提案与世界模型指导MCTS完成杂乱操作。

## $TF^2$-Steering: Action Refinement with Tactile Forecasts and Feedback via Velocity-Field Steering

- [arXiv 2611.01483](https://arxiv.org/abs/2611.01483) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01483)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01483)

TF²-Steering以预测及观测触觉通过残差专家混合调整flow-matching动作专家。

## Shades of Success: Evaluating Manipulation Quality from Object-Centric Constraints

- [arXiv 2611.01250](https://arxiv.org/abs/2611.01250) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01250)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01250)

SPECTRA从oracle示范学习物体中心位姿约束，评价二元成功之外的操作质量。

## Learning Agile Humanoid Dodgeball with Onboard Monocular Vision

- [arXiv 2611.01197](https://arxiv.org/abs/2611.01197) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01197)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01197)

单目人形躲避球系统将时序威胁估计与学习的躲避、恢复、目标重捕获策略组合。

## ClothDojo: Learned Data Generation and Benchmarking for Bimanual Garment Flattening and Folding

- [arXiv 2611.01190](https://arxiv.org/abs/2611.01190) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01190)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01190)

ClothDojo利用NOCS辅助VLA生成数据并重渲染外观，训练纯RGB服装操作策略。

## Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation

- [arXiv 2611.01112](https://arxiv.org/abs/2611.01112) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01112)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01112)

Auriga提供标定3D、双臂Agent harness，含轨迹预览、阶段检查和原地恢复。

## Ripple: Deadline-Aware CPU-GPU Sharing for Embodied Inference

- [arXiv 2611.01067](https://arxiv.org/abs/2611.01067) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01067)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01067)

Ripple在统一内存边缘设备上以模型推算流量与完成反馈协调可暂停GPU推理和CPU截止期。

## Leap-VLA: High-Rate Robot Control from a Low-Rate VLM Backbone

- [arXiv 2611.01011](https://arxiv.org/abs/2611.01011) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.01011)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.01011)

Leap-VLA将低频语义VLM与高频视觉动作专家解耦，并显式以语义缓存年龄作为条件与训练变量。

## Generalizable robotic manipulation through compositional skill reuse

- [arXiv 2611.00978](https://arxiv.org/abs/2611.00978) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00978)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00978)

SHARE在感知、规划和控制上组合可复用闭环技能，每次试验仅调用一次语言模型生成任务说明。

## Evaluating Tactile Foundation Models for End-to-End Imitation Learning in Contact-Rich Manipulation

- [arXiv 2611.00957](https://arxiv.org/abs/2611.00957) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00957)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00957)

在共同设置下将多种预训练触觉编码器集成到Diffusion Policy，比较微调和任务中训练。

## Task-Specialized Language-Conditioned Models for Fine-Grained Robotic Manipulation

- [arXiv 2611.00955](https://arxiv.org/abs/2611.00955) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00955)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00955)

MetaFine方案结合冻结DINOv2/CLIP、任务专用语言条件动作头及示范纠正。

## MOST: Memory of Object States and Task Progress for Long-Horizon Mobile Manipulation

- [arXiv 2611.00734](https://arxiv.org/abs/2611.00734) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00734)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00734)

MOST以物体状态变化与子任务进度监督内部历史和预测token。

## Learning from an Imitable Teacher: Competition Solution for the MetaFine Challenge

- [arXiv 2611.00615](https://arxiv.org/abs/2611.00615) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00615)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00615)

MetaFine方案通过失败纠正和任务专用策略，让特权教师更适于无记忆学生模仿。

## Faster Imitation by Re-timing Demonstrations Within the Controller Limit

- [arXiv 2611.00539](https://arxiv.org/abs/2611.00539) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00539)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00539)

控制器约束示范重定时仅在合并位移可实现时合并指令。

## WorldSketch: Sketching World Models for Zero-Shot Mobile Manipulation

- [arXiv 2611.00513](https://arxiv.org/abs/2611.00513) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00513)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00513)

WorldSketch让VLM构造并验证最小运动学世界模型，再在其上规划接触与全身运动。

## TacMind: Benchmarking and Modeling Tactile Interaction States for Robotic Manipulation

- [arXiv 2611.00455](https://arxiv.org/abs/2611.00455) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00455)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00455)

TacMind学习动作条件触觉潜在动力学，并用预测触觉状态修正操作动作。

## Does Validation Loss Predict Real-Robot Success? Evidence from Four Imitation-Learning Policies on a Low-Cost Arm

- [arXiv 2611.00283](https://arxiv.org/abs/2611.00283) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00283)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00283)

SO-101研究检查模仿学习离线损失能否预测真机成功。

## OmniPiano: Diverse Dexterous Piano-Playing Challenges for Standard, Robust, Safe, and Multi-Agent RL

- [arXiv 2611.00243](https://arxiv.org/abs/2611.00243) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00243)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00243)

OmniPiano用1至5只Shadow Hand统一灵巧钢琴演奏的标准、鲁棒、安全及协作强化学习。

## Anchor 1: Precise and Stable Humanoid Control for Whole-Body Manipulation

- [arXiv 2611.00193](https://arxiv.org/abs/2611.00193) · v1 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2611.00193)
- 收录历史: [2026-11-03 (v1, new)](../daily/2026-11-03.zh-CN.md#arxiv-2611.00193)

Anchor 1用标定稀疏参考、筛选运动与显式误差反馈提升人形机器人操作稳定性。

## TurboWAM: Learning What Matters for Fast World Action Models

- [arXiv 2610.33941](https://arxiv.org/abs/2610.33941) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2610.33941)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33941) · [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2610.33941)

TurboWAM限制世界模型层聚合范围并调制训练梯度，以降低动作预测延迟。

## WasserMan: Benchmark for Underwater Manipulation Policy Learning

- [arXiv 2610.04536](https://arxiv.org/abs/2610.04536) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2610.04536)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2610.04536)

WasserMan以配对物理诊断评估水下接触操作，而非只看完成率。

## Pose accuracy is not grasp reliability: residual pose posteriors improve simulated robotic grasp planning

- [arXiv 2609.13235](https://arxiv.org/abs/2609.13235) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2609.13235)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2609.13235)

残差位姿后验用于提升仿真抓取规划，说明位姿精度不足以代表抓取可靠性。

## Robot-Factored World Models via Robot Rendering

- [arXiv 2607.22535](https://arxiv.org/abs/2607.22535) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2607.22535)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2607.22535)

机器人渲染将指令机器人运动与学习的场景动态分开用于视频预测。

## Dynamics-Aware Meta-Imitation for Generalization to Unseen Robotic Manipulation

- [arXiv 2607.15880](https://arxiv.org/abs/2607.15880) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2607.15880)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2607.15880)

DAMI基于参考交互进行元模仿学习，适配新操作任务。

## RoboSnap: One-Shot Real-to-Sim Scene Generation for Generalizable Robot Learning and Evaluation

- [arXiv 2607.06699](https://arxiv.org/abs/2607.06699) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2607.06699)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2607.06699)

RoboSnap构建可仿真场景，支持轨迹回放、数据生成和策略评估。

## Sequential Planning via Anchored Robotic Keypoints

- [arXiv 2606.30613](https://arxiv.org/abs/2606.30613) · v5 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2606.30613)
- 收录历史: [2026-11-02 (v4, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2606.30613) · [2026-11-03 (v5, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2606.30613)

锚定关键点支持具有明确执行接口的顺序机器人规划。

## OpenHLM: An Empirical Recipe for Whole-Body Humanoid Loco-Manipulation

- [arXiv 2606.22174](https://arxiv.org/abs/2606.22174) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2606.22174)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2606.22174)

OpenHLM研究全身人形VLA的接口设计与异构训练数据。

## Any-ttach: Quick End-effector Swapping Enables Manipulation Dexterity with Simplicity

- [arXiv 2605.30569](https://arxiv.org/abs/2605.30569) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2605.30569)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2605.30569)

Any-ttach将标准化机械换工具接口与异构工具使用技能结合。

## GazeVLA: Learning Human Intention for Robotic Manipulation

- [arXiv 2604.22615](https://arxiv.org/abs/2604.22615) · v3 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2604.22615)
- 收录历史: [2026-11-03 (v3, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2604.22615)

GazeVLA通过凝视导出的中间表示和意图-动作推理迁移人类意图。

## CoEnv: Code-Driven Exploration in Real-to-Sim Digital Twins for Multi-Arm Manipulation

- [arXiv 2604.05484](https://arxiv.org/abs/2604.05484) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2604.05484)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2604.05484)

CoEx在部署场景数字孪生中探索完整机器人程序，再将经验证程序转移至真机。

## OmniGuide: Universal Spatial Guidance Fields for Enhancing Generalist Robot Policies

- [arXiv 2603.10052](https://arxiv.org/abs/2603.10052) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2603.10052)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2603.10052)

OmniGuide通过来自几何、语义与示范的空间能量场引导通用机器人策略。

## How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference

- [arXiv 2603.03280](https://arxiv.org/abs/2603.03280) · v2 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2603.03280)
- 收录历史: [2026-11-03 (v2, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2603.03280)

力感知模仿策略通过结合削皮厚度标签与专家偏好的奖励进一步优化。

## MAESTRO: Orchestrating Robotics Modules with Coding Agents for Zero-Shot Generalist Robots

- [arXiv 2511.00917](https://arxiv.org/abs/2511.00917) · v3 · [最新归档](../daily/2026-11-03.zh-CN.md#arxiv-2511.00917)
- 收录历史: [2026-11-03 (v3, revised)](../daily/2026-11-03.zh-CN.md#arxiv-2511.00917)

编码Agent通过harness组织感知、规划和控制工具，并验证结果、修复程序。

## Nexus-VLA: Bridging Human and Robot Experiences via a Shared Hierarchical Semantic Latent Space

- [arXiv 2610.42021](https://arxiv.org/abs/2610.42021) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.42021)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.42021)

人机联合训练对齐意图、细交互与动作潜变量。

## Online Learning of Heterogeneous Locomotion Dynamics under Reinforcement Learning Policies for Precise Loco-Manipulation

- [arXiv 2610.41892](https://arxiv.org/abs/2610.41892) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41892)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41892)

污染高斯与随机特征GP学习冻结行走策略动力学。

## META-Robot: Self-Cognition and Capability Scaling in Agentic Robots

- [arXiv 2610.41868](https://arxiv.org/abs/2610.41868) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41868)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41868)

关联技能与验证谓词，通过修复和本体感受扩展。

## SketchMate: Agentic Geometric Reasoning for Zero-Shot Precision Insertion

- [arXiv 2610.41844](https://arxiv.org/abs/2610.41844) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41844)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41844)

存储几何草图进行配准复用和近距离修正。

## ResMerge: Residual Policy Learning and Merging for Continual Adaptation of Pre-trained Robot Policies

- [arXiv 2610.41663](https://arxiv.org/abs/2610.41663) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41663)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41663)

残差RL适应冻结基座，一致性筛选可合并LoRA专家。

## Direct Action-Manifold Modeling for Efficient and Robust Bimanual Manipulation

- [arXiv 2610.41643](https://arxiv.org/abs/2610.41643) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41643)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41643)

DMAT以局部三维与频谱修正预测动作块。

## RTPolicy: Real-Time (32.9 Hz) Multi-View Visuomotor Policy for Robotic Manipulation on Edge Devices

- [arXiv 2610.41625](https://arxiv.org/abs/2610.41625) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41625)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41625)

视角融合、压缩token支持流匹配动作。

## BioAgent: Self-Directed Skill Acquisition and Capability Growth for Long-Horizon Laboratory Protocols

- [arXiv 2610.41383](https://arxiv.org/abs/2610.41383) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41383)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41383)

结合技能包验证、工具选择、人工教学与实验状态检查，支持长流程实验操作。

## HandMimicX: Learning Human-Like Dexterous Manipulation via an Object-Centric Policy from Egocentric Videos

- [arXiv 2610.41336](https://arxiv.org/abs/2610.41336) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41336)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41336)

利用对应特征与手物交互先验，从RGB-D示范学习物体中心灵巧技能。

## Learning from Physical Experience:Context-Space Adaptation for Robotic Manipulation

- [arXiv 2610.41320](https://arxiv.org/abs/2610.41320) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41320)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41320)

LEXP通过规划及带适用条件的交互经验调整冻结模型上下文，并非更新权重的强化学习。

## Contact Imitation Interface: Transferring Dexterous Skills by Showing How Contact Unfolds

- [arXiv 2610.41028](https://arxiv.org/abs/2610.41028) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.41028)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.41028)

CIMI通过匹配接触几何、指尖视角及分层接触面规划控制迁移示范。

## EgoHSI3R: Online 4D Hand-Scene Interaction Reconstruction from Egocentric Video

- [arXiv 2610.40832](https://arxiv.org/abs/2610.40832) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.40832)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.40832)

利用循环共享场景表示，从因果单目视频联合重建相机、场景、双手及稠密接触。

## From Teleoperation to Long-Horizon Dexterity: Evaluating Visuomotor Skills and Offline Proxies for Dexterous Manipulation

- [arXiv 2610.40828](https://arxiv.org/abs/2610.40828) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.40828)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.40828)

通过真机消融研究表示选择，以及离线指标能否预测灵巧插接效果。

## CaPtain: A Pipeline for Post-Training Code-as-Policy Robot Agents

- [arXiv 2610.40799](https://arxiv.org/abs/2610.40799) · v1 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.40799)
- 收录历史: [2026-11-02 (v1, new)](../daily/2026-11-02.zh-CN.md#arxiv-2610.40799)

通过合成SFT与多轮RL训练4B代码策略机器人，利用特权物理状态评论家分配信用。

## Learning from Fleet Experience: Collective Experience Learning Across 96 Robots

- [arXiv 2610.25736](https://arxiv.org/abs/2610.25736) · v3 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2610.25736)
- 收录历史: [2026-11-02 (v3, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2610.25736)

v3修正机器人群数据通路：在本地积累完整、经操作员标注的回合，再一次性传输；不再沿用v2所述的轨迹字段流式上传与云端复用推理观测。

## HOPE: Hand-Object Pressure Estimation from Monocular Videos

- [arXiv 2608.06192](https://arxiv.org/abs/2608.06192) · v2 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2608.06192)
- 收录历史: [2026-11-02 (v2, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2608.06192)

从视频预测手部顶点法向压力与接触。v2实质新增近裸手传感器迁移评测及顶点/参数token对比。

## UniCross: Unified Cross-Skill Dexterous Manipulation Synthesis

- [arXiv 2607.28198](https://arxiv.org/abs/2607.28198) · v3 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2607.28198)
- 收录历史: [2026-11-02 (v3, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2607.28198)

实质修订新增更困难的未见物体和未见目标定量测试，并以专家切换对照区分统一任务表述的技能兼容性与单策略蒸馏本身的收益。

## Decompose and Reorganize: Planning with Primitives and Visuomotor Policies Learned from Demonstrations

- [arXiv 2607.25397](https://arxiv.org/abs/2607.25397) · v2 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2607.25397)
- 收录历史: [2026-11-02 (v2, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2607.25397)

v2扩展DR-LfD评测，新增第四项端到端真机任务、置信区间、数据规模比较，以及替换为通用TAMP抓取模块的直接测试。

## NDPP-Grasp: Non-Differentiable Physical Plausibility Constraint-Guided Task-Oriented Dexterous Grasp Generation

- [arXiv 2606.02432](https://arxiv.org/abs/2606.02432) · v2 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2606.02432)
- 收录历史: [2026-11-02 (v2, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2606.02432)

v2加入v1 PDF中没有的大量补充评测，包括真机灵巧抓取、流匹配模型集成，以及控制与前瞻策略的进一步消融。

## TacO: Benchmarking Tactile Sensors for Object Manipulation

- [arXiv 2605.21976](https://arxiv.org/abs/2605.21976) · v2 · [最新归档](../daily/2026-11-02.zh-CN.md#arxiv-2605.21976)
- 收录历史: [2026-11-02 (v2, revised)](../daily/2026-11-02.zh-CN.md#arxiv-2605.21976)

实质修订新增力分量消融和扩展传感器重复性测试，更明确区分任务相关触觉信息与传感器规格或材料优势。

## SwapBot: Tool-Centric Robot Manipulation via Interchangeable End-Effectors and Tactile Sensing

- [arXiv 2610.40646](https://arxiv.org/abs/2610.40646) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40646)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40646)

SwapBot 以固定机器人连接接口和低成本触觉工具适配器支持自主换工具及示范采集，再训练使用触觉数据的模仿策略。

## Gym-Anything for Robotics: Scaling physical simulations with digital agents

- [arXiv 2610.40565](https://arxiv.org/abs/2610.40565) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40565)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40565)

Gym-Anything 通过编码代理和对抗审计生成物理仿真与任务，用 Markdown 经验积累改进后续构建。RoboWorld 包含 25 仿真、25 测试任务和 175 训练环境，覆盖液体、布料和化学。

## PhysVLMM: Interaction-Conditioned Physical Belief Maps for Articulated Objects in Robot Scene Maps

- [arXiv 2610.40539](https://arxiv.org/abs/2610.40539) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40539)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40539)

PhysVLMM 为场景图中关节部件维护不确定物理信念，用实测拉动更新，将证据传给相似未测部件，并对风险约束动作查询作答或弃权。

## DAWN: Diffusion-based Alignment and unfastening Workflow Network

- [arXiv 2610.40537](https://arxiv.org/abs/2610.40537) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40537)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40537)

DAWN 将机器人拆螺丝分为扩散策略对齐插入、多模态阶段切换检测和力控拆卸。

## Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors

- [arXiv 2610.40401](https://arxiv.org/abs/2610.40401) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40401)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40401)

CoAWM 跨本体和采样率预训练共享潜在动作函数空间，再由世界模型骨干条件化该函数；查询任意时间获得末端动作。

## TouchBridge: Tactile-Conditioned Human-to-Robot Transfer for Dexterous Manipulation

- [arXiv 2610.40349](https://arxiv.org/abs/2610.40349) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40349)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40349)

TouchBridge 协同设计人类与机器人视觉/触觉接口，无需物体网格、位姿或仿真即可重定向指尖接触区域，再以转换的人类示范微调 VLA。

## RFW-A: Agentic Procedural Generation of 400K Articulated Assets over 500 Categories

- [arXiv 2610.40333](https://arxiv.org/abs/2610.40333) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40333)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40333)

以智能体构建可复用类别生成器，避免逐资产重复推理。

## LLM-guided Planar Loco-Manipulation for Quadruped Robots

- [arXiv 2610.40248](https://arxiv.org/abs/2610.40248) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40248)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40248)

LoRA 语言规划器根据结构化场景选择技能、物体和几何目标，由 RL 控制器执行四足推物和移动。

## AcrossDEX 1.0: From Human Motion Pretraining to Bimanual Dexterous Manipulation across Hand Embodiments

- [arXiv 2610.40210](https://arxiv.org/abs/2610.40210) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40210)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40210)

AcrossDEX 以共享手腕、独立手指表示和有效性掩码，将人类双手运动预训练适配至 Inspire 与 Allegro 机器人手，并比较回归与生成解码的滚动执行。

## Coupled Guidance for Flow Matching

- [arXiv 2610.40109](https://arxiv.org/abs/2610.40109) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40109)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40109)

Coupled Guidance 从训练耦合结构推导流匹配专用采样引导，而非直接移植扩散引导，避免破坏耦合稳定性。

## Learning Safe Flow Matching Robot Policies from Binary Feasibility Oracles

- [arXiv 2610.40075](https://arxiv.org/abs/2610.40075) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.40075)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.40075)

基于二值可行性 oracle 修正不安全流更新，并估计局部边界梯度，无需解析约束即可让训练和推理使用同一防护机制。

## PhysAg3D: Bridging 3D Generative and Agentic Models for High-Fidelity and Physically-Interactive Assets

- [arXiv 2610.39924](https://arxiv.org/abs/2610.39924) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39924)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39924)

结合生成网格与智能体构建，在固定预算内修正关节、柔顺区域和表面绑定。

## TactoHand: Learning Geometry-Based Dense Hand-Surface Interaction Fields from Video

- [arXiv 2610.39585](https://arxiv.org/abs/2610.39585) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39585)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39585)

从单目视频预测手表面接触、距离与力，监督来自几何和运动推导。

## Kinematic-Tactile Aligned Dexterous Retargeting with Contact Wrench Space Alignment

- [arXiv 2610.39582](https://arxiv.org/abs/2610.39582) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39582)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39582)

三阶段重定向同时保留人手运动学和触觉接触力旋量支撑，再将机器人目标指尖力转为可执行关节修正。

## Smooth Action Chunking Via Movement-Primitive Representations for Imitation Learning

- [arXiv 2610.39451](https://arxiv.org/abs/2610.39451) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39451)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39451)

以平滑运动基元系数替代原始动作段，并用推理时经过点修正将新段接上上一条执行动作，无需重新训练。

## ScheduleGen: Demonstration Generation via Skill Scheduling for Multi-Arm Imitation Learning

- [arXiv 2610.39429](https://arxiv.org/abs/2610.39429) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39429)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39429)

ScheduleGen 将任务规划与技能调度结合，合成符合多臂约束的示范，而非独立重放单臂轨迹。

## Decoding Geometry, Not Tokens: Efficient VLMs for Robot Affordance and Trajectory Prediction

- [arXiv 2610.39416](https://arxiv.org/abs/2610.39416) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39416)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39416)

轻量连续几何头读取冻结VLM中间特征，直接预测可供性框与路径点，避免自回归坐标token。

## UMI-Live for In-The-Wild Bimanual Robotics Data Collection

- [arXiv 2610.39385](https://arxiv.org/abs/2610.39385) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39385)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39385)

UMI-Live把双臂野外示范采集、机载感知、异步SLAM和VLA训练部署串成完整流程。

## Language-Grounded Force/Torque Pretraining for Extrinsic Contact Perception

- [arXiv 2610.39314](https://arxiv.org/abs/2610.39314) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39314)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39314)

力/力矩预训练把双侧历史与冻结语言嵌入对齐，使接触物理状态可跨物体任务复用。

## Cross-Controller Transfer via In-Context Behavior Adaptation

- [arXiv 2610.39280](https://arxiv.org/abs/2610.39280) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39280)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39280)

跨控制器迁移把命令—实际运动历史作为π0.5上下文，使其改变策略而非仅重映射电机命令。

## EgoContact: Evaluating Physical Intelligence with Egocentric Video

- [arXiv 2610.39167](https://arxiv.org/abs/2610.39167) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39167)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39167)

EgoContact评测第一视角操作先验能否定位精确未来接触点，再将实例作为可供性记忆库。

## Generating Critic-Guided Synthetic Experience in Latent World Models

- [arXiv 2610.39100](https://arxiv.org/abs/2610.39100) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39100)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39100)

用 critic 改进的合成动作微调离线 flow actor，冻结 LeWM 动力学与 critic。存储单步转移，但生成可串联至 40 个模型步。

## Robotic Data Inoculation

- [arXiv 2610.39054](https://arxiv.org/abs/2610.39054) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39054)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39054)

Data Inoculation在人类遥操作中学习残差扰动，使人类纠正覆盖未来策略可能访问的偏离状态。

## Catch It All!: Generalizable Dynamic Catching with a Dexterous Hand

- [arXiv 2610.39044](https://arxiv.org/abs/2610.39044) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.39044)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.39044)

Catch It All通过抓取奖励及安全课程在仿真学习视觉灵巧接物，免真机策略微调部署。

## Quantize by Doing: Task-Guided Mixed-Precision Quantization of Vision-Language-Action Models

- [arXiv 2610.38661](https://arxiv.org/abs/2610.38661) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38661)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38661)

QbD-VLA用短闭环任务试验分配混合精度，优化机器人实际成功而非仅校准误差。

## Force-Driven Hook Disassembly via Constraint-Aware Object-Centric Reinforcement Learning

- [arXiv 2610.38513](https://arxiv.org/abs/2610.38513) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38513)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38513)

与机器人无关的物体中心RL策略结合力历史及粒子滤波信念，推断隐藏卡钩约束的可行拔出方向。

## ELEVATE: Agentic Controller Acquisition from Task Failure for Quadrupedal Manipulation

- [arXiv 2610.38388](https://arxiv.org/abs/2610.38388) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38388)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38388)

ELEVATE在任务程序持续失败后让编码智能体训练缺失控制器、验证并加入技能库，扩展动作能力而非在固定工具上反复规划。

## CSO: Refining Robotic Policies via Skill Distribution Alignment and Skill-Grained Optimization

- [arXiv 2610.38357](https://arxiv.org/abs/2610.38357) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38357)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38357)

CSO两阶段后训练离散技能策略：先用成功在线轨迹对齐技能分布，再冻结观察编码器进行技能粒度裁剪比率优化。

## SimRetract: Zero-Shot Sim-to-Real Robotic Assistance for Retractor Take-Over in Open Surgery

- [arXiv 2610.38234](https://arxiv.org/abs/2610.38234) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38234)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38234)

SimRetract通过器械掩码、抓取几何与恢复导向仿真数据学习牵开器交接。

## CuraEval: Evaluating Demonstration Curation on Mixed-Skill Robot Data

- [arXiv 2610.38221](https://arxiv.org/abs/2610.38221) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38221)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38221)

CuraEval用等量随机子集与全数据训练检验示范筛选，揭示评分指标及报告协议可能制造误导。

## Embodied at Sea: Imitation Learning for Multi-Task Underwater Manipulation

- [arXiv 2610.38199](https://arxiv.org/abs/2610.38199) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38199)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38199)

水下模仿学习揭示泳池与海洋实地部署之间的巨大差距，为通用VLA能力判断提供现实校准。

## Same Label, Different Interface: Beyond Action-Space Labels in Robot Learning

- [arXiv 2610.38104](https://arxiv.org/abs/2610.38104) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38104)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38104)

动作空间标签掩盖实际执行接口；滤波、物理尺度、反馈与时序可能主导位置/速度控制差异。

## Learning from Relative Action Credit for Escaping Local Minima

- [arXiv 2610.38034](https://arxiv.org/abs/2610.38034) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38034)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38034)

相对动作信用在 PPO 中加入动作条件 critic，比较同一状态下执行动作与替代动作，以突破局部解平台。

## METATRON: A Promptable Whole-Body Execution Layer for Humanoids

- [arXiv 2610.38027](https://arxiv.org/abs/2610.38027) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38027)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38027)

METATRON将冻结的生成式全身控制器与表达任务目标的有状态程序分离；编码智能体改进程序，而非重训运动策略。

## Self-Labeled Preference Transfer for Steerable Robot Manipulation

- [arXiv 2610.38000](https://arxiv.org/abs/2610.38000) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.38000)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.38000)

SPT联合学习偏好识别与条件动作，冻结识别器，为新任务示范补伪标签再适配策略，保留普通微调易遗失的执行偏好。

## Echo: Scaling Visual Reinforcement Learning with Off-policy Experience

- [arXiv 2610.37865](https://arxiv.org/abs/2610.37865) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.37865)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.37865)

Echo 让状态辅助策略模仿视觉策略并采集无需渲染的离策略经验，共享特权critic以降低视觉RL成本。

## DexSuite: An All-in-One Framework for Dexterous Manipulation Across Arms, Hands, and Tasks

- [arXiv 2610.37799](https://arxiv.org/abs/2610.37799) · v1 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2610.37799)
- 收录历史: [2026-10-30 (v1, new)](../daily/2026-10-30.zh-CN.md#arxiv-2610.37799)

DexSuite 将灵巧操作仿真、遥操作、触觉及策略评估整合到可组合机械臂与手的平台；贡献是研究基础设施而非新策略。

## Learning and Transferring Closed-Loop Robot Software

- [arXiv 2609.19906](https://arxiv.org/abs/2609.19906) · v2 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2609.19906)
- 收录历史: [2026-10-30 (v2, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2609.19906)

把经过执行反馈改进的闭环策略代码保存为档案，供新任务学习参考。本次修订新增 Unitree G1 实机验证，保留此前的 RoboCasa 跨任务迁移实验。

## Evidence-Gated Task and Motion Planning with Vision-Language Models

- [arXiv 2608.20084](https://arxiv.org/abs/2608.20084) · v2 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2608.20084)
- 收录历史: [2026-10-30 (v2, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2608.20084)

EAFG 在任务规划前主动获取视觉证据，并决定继续探索、开始规划或停止。本次修订新增带探索与停止提示的基线，更新评价口径及实验结果。

## Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment

- [arXiv 2607.13429](https://arxiv.org/abs/2607.13429) · v3 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2607.13429)
- 收录历史: [2026-10-30 (v3, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2607.13429)

Anchor-Align 在 VLA 微调中约束 VLM 表征漂移，并对齐运动与语言。本次修订新增语义标签对照，扩展不同架构与机器人形态的实机证据。

## Detector Confidence Signals Presence Rather Than Occlusion in Cluttered Manipulation

- [arXiv 2607.13361](https://arxiv.org/abs/2607.13361) · v3 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2607.13361)
- 收录历史: [2026-10-30 (v3, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2607.13361)

区分类别检测置信度与指定物理实例的可见性、定位可靠性。 v3 收窄此前跨检测器和单视角不可能性的表述；5%→100% 明确是 40 场景的额外视角选择加融合效果，并非单次相机移动或端到端操作；增加成本与范围限制。

## Mixture of Frames Policy: Multi-Frame Action Denoising for Bimanual Mobile Manipulation

- [arXiv 2607.11884](https://arxiv.org/abs/2607.11884) · v2 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2607.11884)
- 收录历史: [2026-10-30 (v2, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2607.11884)

Mixture of Frames 在统一动作表示中融合坐标系专属扩散预测。v2 新增坐标系集合扩展实验，以及更强的容量与几何感知对照。

## RE4: Transformation-aware Imitation of Object Interactions Using Manipulation Modes

- [arXiv 2606.24403](https://arxiv.org/abs/2606.24403) · v2 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2606.24403)
- 收录历史: [2026-10-30 (v2, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2606.24403)

RE4 按操作模式检索、变换、重规划和回放示范。v2 新增位姿估计变体、真实杯子任务、干扰物与障碍物实验，以及 VINN 基线。

## AffordSim: A Scalable Data Generator and Benchmark for Affordance-Aware Robotic Manipulation

- [arXiv 2604.11674](https://arxiv.org/abs/2604.11674) · v4 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2604.11674)
- 收录历史: [2026-10-27 (v3, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2604.11674) · [2026-10-30 (v4, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2604.11674)

AffordSim 将开放词汇三维可供性与仿真数据生成结合。本次修订将两处协议描述的偏航随机化范围从 180 度改为 60 度。

## Combining Constrained Sampling and Reinforcement Learning for Manipulation

- [arXiv 2602.08557](https://arxiv.org/abs/2602.08557) · v3 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2602.08557)
- 收录历史: [2026-10-30 (v3, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2602.08557)

用约束采样提供接触可行的重置与目标状态，辅助目标条件 RL。v3 扩展到 Allegro 手内及倒置操作，并更新训练设置及方块任务结果。

## OmniVIC: A Self-Improving Variable Impedance Controller with Vision-Language In-Context Learning for Safe Robotic Manipulation

- [arXiv 2510.17150](https://arxiv.org/abs/2510.17150) · v3 · [最新归档](../daily/2026-10-30.zh-CN.md#arxiv-2510.17150)
- 收录历史: [2026-10-30 (v3, revised)](../daily/2026-10-30.zh-CN.md#arxiv-2510.17150)

OmniVIC 检索过去交互记录，以提示 VLM 生成可变阻抗参数。本次修订明确安全终止规则、控制频率与基线增益，并补充五次实机试验的成功率陈述；主要仿真结果并非新增。

## ThinkWorld: World Imagination Reinforces Chain-of-Dynamics Reasoning

- [arXiv 2610.37666](https://arxiv.org/abs/2610.37666) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37666)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37666)

世界想象奖励使人机视频共享运动token推理。

## Pushing Dexterity and Safety for In-Hand Object Pose Reaching That Works Remarkably Well

- [arXiv 2610.37652](https://arxiv.org/abs/2610.37652) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37652)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37652)

仿真训练LEAP手内位姿到达策略，采用多样抓取重置与摩擦课程，并叠加可调学习式残差安全滤波器。

## Kinematic Constraint-Referenced Evaluation for Articulated Object Manipulation

- [arXiv 2610.37550](https://arxiv.org/abs/2610.37550) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37550)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37550)

Constraint-Referenced Strategy将指令末端twist投影到已知关节轴，区分沿约束进展与离轴浪费。

## When, Where, and What to Correct: Human-Guided Adaptive Residual Correction for Robot Policies

- [arXiv 2610.37547](https://arxiv.org/abs/2610.37547) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37547)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37547)

人工时机与纠正几何约束冻结ACT外围残差RL，针对局部精度修复。

## Predict the Swing, Match the Speed: Robotic Pipe Stabbing With Learned Stereo Vision and Residual Reinforcement Learning

- [arXiv 2610.37535](https://arxiv.org/abs/2610.37535) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37535)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37535)

StabBot结合双目摆动估计、速度匹配截获与残差RL处理悬挂管件插入。

## Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use

- [arXiv 2610.37533](https://arxiv.org/abs/2610.37533) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37533)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37533)

承认诊断歧义并升级修复，可优于强制单一故障标签。

## World Dreamer v5-lite: A Multi-Robot World Action Model with One Dreamer

- [arXiv 2610.37518](https://arxiv.org/abs/2610.37518) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37518)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37518)

工作空间共享世界状态协调多机器人动作流。

## Ego-CEVR: Learning Cross-Embodiment Visual Representations from Human Egocentric Videos

- [arXiv 2610.37509](https://arxiv.org/abs/2610.37509) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37509)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37509)

分离全局未来预测与局部动作监督改善迁移，但真机对照中等量机器人视频仍强于人类视频。

## Learning Quality-Controllable Robot Policies with Iterative Hindsight Relabeling

- [arXiv 2610.37393](https://arxiv.org/abs/2610.37393) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37393)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37393)

迭代质量重标注改善成功轨迹质量与真机吞吐量，但须保留在线数据成本与条件指标限制。

## VLA-Stem: A Lightweight Safety Mechanism for Vision-Language-Action Models via Reinforcement Learning

- [arXiv 2610.37378](https://arxiv.org/abs/2610.37378) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37378)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37378)

仿真训练RL执行层改善冻结VLA避障，但依赖结构化感知且真机仍有碰撞。

## Tokens of Motion: Primitive Motion Learning for Human-Humanoid Skill Transfer

- [arXiv 2610.37330](https://arxiv.org/abs/2610.37330) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37330)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37330)

M-PACT将可复用动作原语代码与本体专属解码器分离，并由上下文模型预测下一原语。

## Retrieve to Act: Motion Primitive Graph Retrieval for Robust VLA Execution

- [arXiv 2610.37215](https://arxiv.org/abs/2610.37215) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37215)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37215)

示范图检索增强冻结VLA执行，但另训修正模块且初始化校正贡献重要。

## From 12 to 200 Demonstrations: How ACT, Diffusion Policy, SmolVLA and $π_{0.5}$ Scale on a Low-Cost Arm

- [arXiv 2610.37170](https://arxiv.org/abs/2610.37170) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.37170)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.37170)

低成本臂扩展实验揭示适配配方与评测波动的重要影响，而非通用策略排名。

## Keeping Contact: Task-Adaptive Friction Margins for Bimanual Non-Prehensile Manipulation

- [arXiv 2610.36961](https://arxiv.org/abs/2610.36961) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36961)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36961)

以有符号摩擦距离构造随任务力矩变化的裕度，用于双臂倾斜接触力规划。

## ActiveAlign: Aligning Egocentric Manipulation via Active Perception

- [arXiv 2610.36859](https://arxiv.org/abs/2610.36859) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36859)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36859)

主动视觉与触觉校准支持真机精细操作，但任务对照含感知与规划同时变化的混杂因素。

## Trace-WAM: Learning to Act via 3D Motion Prediction for World Action Models

- [arXiv 2610.36840](https://arxiv.org/abs/2610.36840) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36840)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36840)

未来三维运动辅助监督改善WAM表示，不增加在线运动预测。

## TAPESTRY: A Single Backbone for Video Generation and Robot Control

- [arXiv 2610.36823](https://arxiv.org/abs/2610.36823) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36823)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36823)

共享视频patch动作token实现单步纯动作部署。

## RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions

- [arXiv 2610.36791](https://arxiv.org/abs/2610.36791) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36791)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36791)

统一latent-action视频模型为策略训练提供合成数据。

## Evaluation-Guided Demonstration Refinement for Vision-Language-Action Policies: The Winning Entry in the MetaFine Open Competition

- [arXiv 2610.36765](https://arxiv.org/abs/2610.36765) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36765)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36765)

任务专用 pi0.5 策略结合常规示范、策略状态上的专家纠正，以及评测驱动的示范细化。

## TOPS: Reshaping Flow Source and Transport for Multi-Task Robot Manipulation

- [arXiv 2610.36694](https://arxiv.org/abs/2610.36694) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36694)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36694)

任务条件流源塑形改善单步操作策略；主实验与π0.5扩展的评测类别覆盖不同。

## RoboSTD: Zero-Shot Single-to-Dual Transfer via Sagittal Mirroring for Bimanual Learning

- [arXiv 2610.36685](https://arxiv.org/abs/2610.36685) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36685)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36685)

镜像单臂示范结合协作约束，在不新增目标双臂采集的条件下训练双臂策略。

## Adapting Video Models for Robot Control via Motion-guided Asymmetric Prediction

- [arXiv 2610.36624](https://arxiv.org/abs/2610.36624) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36624)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36624)

MoGAP 为视频世界模型增加仅训练时使用的运动引导非对称噪声预测，不引入外部教师或额外推理分支。

## Mimetic Embodiment Transfer of Human-Humanoid Interaction from In-the-Wild Videos

- [arXiv 2610.36615](https://arxiv.org/abs/2610.36615) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36615)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36615)

HumiTransfer重定向人类视频时保持交互相对几何，并优化平衡/接触；HumiMimic提供人—人形动作数据。

## OpenJaws: An Open Hardware UMI Framework with Stereo Localization for Generalist Manipulation

- [arXiv 2610.36598](https://arxiv.org/abs/2610.36598) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36598)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36598)

双目定位UMI硬件面向可靠示范采集，并在两项小规模UR10策略任务上验证。

## LabWorld: Learning Interactive 4D Worlds for Scientific Experimentation

- [arXiv 2610.36592](https://arxiv.org/abs/2610.36592) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36592)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36592)

事件条件实验室重建揭示图像一致性与所建模交互有效性的差异，尚无下游机器人验证。

## CARD: Contact-Anchored Retargeting for Dexterous Manipulation

- [arXiv 2610.36539](https://arxiv.org/abs/2610.36539) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36539)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36539)

接触感知重定向配合触觉回放，在三项小规模真手任务中改善成功率。

## RoboAuto: Autonomous Robot Program Search through Multi-Level Physical Understanding

- [arXiv 2610.36533](https://arxiv.org/abs/2610.36533) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36533)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36533)

物理知识、场景落地与实验搜索联合增强程序；真机采用阶段完成评分。

## GRAFT: Geometry-Aware Residual Adaptation for Foundation Trackers

- [arXiv 2610.36507](https://arxiv.org/abs/2610.36507) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36507)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36507)

几何感知残差适应保持全身基础跟踪器冻结，学习地形执行，再将特权地形观测蒸馏为机载深度适配器。

## Whole-Body Humanoid Control via Stochastic Motion Tokenization

- [arXiv 2610.36452](https://arxiv.org/abs/2610.36452) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36452)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36452)

随机离散动作tokenizer连接自回归动作组合与潜变量条件全身跟踪策略。

## SO-101 Bench: Accessible Spatial Manipulation

- [arXiv 2610.36420](https://arxiv.org/abs/2610.36420) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36420)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36420)

低成本臂基准在控制适配预算并核对真机排序的条件下，直接检验代码Agent与VLA的互补作用。

## HIDRA: Hierarchical Dual-Routing Attention for Replay-Free Lifelong Imitation Learning

- [arXiv 2610.36374](https://arxiv.org/abs/2610.36374) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36374)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36374)

分层正则路由改善无回放终身模仿；当前代码链接仅有README。

## Bridging Exploration and Loss of Plasticity in On-Policy Reinforcement Learning

- [arXiv 2610.36309](https://arxiv.org/abs/2610.36309) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36309)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36309)

分析将PPO高斯探索方差塌缩与尖锐/低秩损失几何及可塑性丧失联系，并用方差重置改善适应。

## Learning Multi-Phase Robot Loco-Manipulation via Phase-Conditioned Policy Optimization

- [arXiv 2610.36270](https://arxiv.org/abs/2610.36270) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36270)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36270)

通过阶段条件critic、阶段门控奖励和多阶段重置，在无需人类动作示范的条件下训练统一移动操作策略。

## cuArms: GPU-Accelerated Conflict-Based Planning for Multi-Arm Manipulation

- [arXiv 2610.36250](https://arxiv.org/abs/2610.36250) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36250)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36250)

用GPU批量冲突检查与可复用单臂路图，将多臂运动规划接入任务分配及调度搜索。

## The Trinity:Capability-Driven Recursive Self-Improvement for Multimodal Agents

- [arXiv 2610.36077](https://arxiv.org/abs/2610.36077) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36077)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36077)

按能力组织Harness演化并迁移到CaP-X/SOON真机；证据是小样本整套配置比较。

## Rollback: Experience Backtracking in World Models for Policy Improvement

- [arXiv 2610.36068](https://arxiv.org/abs/2610.36068) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36068)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36068)

世界模型反事实树搜索改善三项真机单任务策略。

## OmniBrain-0: A Unified Agentic Model for Embodied Intelligence

- [arXiv 2610.36013](https://arxiv.org/abs/2610.36013) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36013)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36013)

OmniBrain-0 以 on-policy 蒸馏和 rubric 引导自改进将专家 agent 轨迹整合为统一高层模型，仍保留专用低层技能。

## E0.5: From Reconstructive to Future-Predictive 3D Foundations for Robotic World-Action Modeling

- [arXiv 2610.36011](https://arxiv.org/abs/2610.36011) · v1 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.36011)
- 收录历史: [2026-10-28 (v1, new)](../daily/2026-10-28.zh-CN.md#arxiv-2610.36011)

几何原生未来预测，附小样本真机评测。

## BiDex-100: A Comprehensive Benchmark for Bimanual Dexterous Manipulation Across 100+ Simulation Tasks

- [arXiv 2610.25459](https://arxiv.org/abs/2610.25459) · v2 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2610.25459)
- 收录历史: [2026-10-28 (v2, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2610.25459)

v1→v2删去数据含可精确重置初始状态的声明，并强调跨域及不同指标的排名翻转。

## From Grasps to Dexterity: Large-Scale Grasp Pretraining for Dexterous Manipulation

- [arXiv 2606.30749](https://arxiv.org/abs/2606.30749) · v2 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2606.30749)
- 收录历史: [2026-10-28 (v2, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2606.30749)

v1→v2增加UniDex-VLA/Dex1B对照、合成轨迹规模/组成消融、oracle子目标对照及Shadow到LEAP适配细节。

## FTP-1: A Generalist Foundation Tactile Policy Across Tactile Sensors for Contact-Rich Manipulation

- [arXiv 2606.13102](https://arxiv.org/abs/2606.13102) · v4 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2606.13102)
- 收录历史: [2026-10-28 (v4, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2606.13102)

v3→v4明确Sharpa的22关节到32槽位动作映射，并补充触觉特征探针及数据/算力共同扩展实验。

## FAWAM: Force-Aware World Action Models for Closed-Loop Contact-Rich Manipulation

- [arXiv 2606.08555](https://arxiv.org/abs/2606.08555) · v3 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2606.08555)
- 收录历史: [2026-10-28 (v3, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2606.08555)

v2→v3加入匹配人工干预预算的残差修正基线，并澄清无预测残差消融。

## Grasp-Then-Plan with Failure Attribution: A Closed Two-Stage Framework for Precise and Generalizable Robotic Manipulation

- [arXiv 2606.03385](https://arxiv.org/abs/2606.03385) · v2 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2606.03385)
- 收录历史: [2026-10-28 (v2, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2606.03385)

v1→v2补充失败归因审计、等数据预算对照和阈值敏感性，明确操作责任与物理因果并不等价。

## DeFM: Learning Foundation Representations from Depth for Robotics

- [arXiv 2601.18923](https://arxiv.org/abs/2601.18923) · v3 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2601.18923)
- 收录历史: [2026-10-28 (v3, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2601.18923)

v2→v3修订深度编码器分割探针表，并明确超参数协议；不是新增机器人控制结果。

## Learning to Feel the Future: DreamTacVLA for Contact-Rich Manipulation

- [arXiv 2512.23864](https://arxiv.org/abs/2512.23864) · v5 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2512.23864)
- 收录历史: [2026-10-28 (v5, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2512.23864)

v4→v5明确由轻量动作条件MLP预测触觉潜变量、预训练触觉世界模型保持冻结，并补充模型/数据扩展与局限分析。

## TS-DP: Reinforcement Speculative Decoding For Temporal Adaptive Diffusion Policy Acceleration

- [arXiv 2512.15773](https://arxiv.org/abs/2512.15773) · v2 · [最新归档](../daily/2026-10-28.zh-CN.md#arxiv-2512.15773)
- 收录历史: [2026-10-28 (v2, revised)](../daily/2026-10-28.zh-CN.md#arxiv-2512.15773)

实质性v2新增实时操作与保真证据，并明确区分NFE计量和实测时延。

## Learning Force-Reactive Humanoid Loco-Manipulation

- [arXiv 2610.35862](https://arxiv.org/abs/2610.35862) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.35862)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.35862)

采集无需机器人参与的力感知示范，将扩散位姿/力策略与混合柔顺全身控制结合。 任务及试次数较少，并依赖力传感硬件；消融不能证明任意接触技能迁移。

## OSWAM: An Effective World Action Model with One-Step Action Generation

- [arXiv 2610.35850](https://arxiv.org/abs/2610.35850) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.35850)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.35850)

利用动作/场景想象token提供结构化扩散初值，并蒸馏带未来条件的特权信息，实现一步动作去噪。 一步是速度/质量取舍，并非全面优越。真机样本小，完成时间只对成功轨迹从视频估计。H20与编译RTX5090延迟设置不同；NAVSIM不是真实道路部署。

## Pretraining Knows What, Simulation Teaches How: Compositional Generalization in a Sim-Trained Robot Agent

- [arXiv 2610.35817](https://arxiv.org/abs/2610.35817) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.35817)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.35817)

ZAP以成功轨迹SFT和仿真GRPO训练27B VLM使用统一感知/位姿控制工具接口，测试语义预训练与动作学习的组合泛化，不用真机训练轨迹。 每模型仅30次真机试验；harness提供SAM3.1分割、校准深度3D读数及控制反馈，非纯RGB端到端控制。仿真使用真机校准；成本按每小时7.10美元单B300计算；Franka迁移并非真机。

## Robot-Aligned 3D Gaussian Splatting for Precise Reaching with Wrist-Camera VLA Policies

- [arXiv 2610.35626](https://arxiv.org/abs/2610.35626) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.35626)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.35626)

从腕部相机采集重建机器人对齐3D高斯场景，渲染可行平滑接近轨迹，微调VLA并以指令条件距离验证器判断停止。 生成轨迹数量为对照十倍；主动采集不足10分钟，但总耗时约200分钟，与150条遥操相当。只学习接触前接近，精度由固定后续抓取例程验证。三目标各25次及中等主板位移不能证明任意布局或接触任务泛化。

## Zero-HLM: Generalizable Humanoid Loco-Manipulation without Real Robot Data

- [arXiv 2610.35075](https://arxiv.org/abs/2610.35075) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.35075)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.35075)

通过手机场景重建、Agent仿真构建及运动/环境协同适配，生成无需真实机器人示范的人形操作数据。 主打的20个百分点优势比较了不等量示范；扩展覆盖还改变训练分布，不能解释为等数据提升。

## How High Can GPT-6 Astra Climb in Contact-Rich Manipulation? PhysLadder: A Hierarchical, Matched Sim-Real Benchmark for Physical Interaction

- [arXiv 2610.34527](https://arxiv.org/abs/2610.34527) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34527)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34527)

PhysLadder定义16项仿真/真机匹配接触任务，递进考察接触几何、持续力调节、以及接触重配置与力调节协同。 单模型、每任务极少样本；一致性不等于普适仿真到真机排序有效。仿真接触/材料参数并非实测物理值，模型调用数受不同动作接口影响，不可直接比较。

## Scaling Dexterous Manipulation via Action Representation Pretraining

- [arXiv 2610.34453](https://arxiv.org/abs/2610.34453) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34453)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34453)

ARPG以人类操作数据让动作表示对齐视觉特征，冻结编码器，再在该空间训练130M生成骨干与解码器。 DexJoCo基线沿用原论文；真机仅3项任务、每项30次。同机器人示范不等于等优化预算：π0.5为25k步混合LoRA，ARPG另训编码器/解码器且下游最多120k步。小时数累计片段长度，可能计入重叠；开放语义与夹爪迁移未验证。

## ThinkLocoManip: A Whole-Body Control Agentic Harness for Legged Loco-Manipulation

- [arXiv 2610.34370](https://arxiv.org/abs/2610.34370) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34370)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34370)

ThinkLocoManip交替推理/行动，编排感知、导航、操作及全身运动工具；关键帧思考保留执行上下文以恢复失败。 仅单平台5类任务，每类10–20次；编排依赖工程化导航、抓取及控制工具，未隔离跨回合技能获取，也未证明全身控制器可迁移。

## RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions

- [arXiv 2610.34356](https://arxiv.org/abs/2610.34356) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34356)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34356)

RynnLAM以残差视觉预测、相机补偿3D流及相机运动解耦提取连续潜动作；流匹配VLA先用30.1K小时视频学习，再适配原生动作。 全规模比较不匹配预训练数据/算力，规模实验未隔离优化曝光量。几何为伪标签，并非度量或因果动作识别证据。真机适配用3,850条示范。RoboTwin主表/摘要88.6%，结论88.3%，存在不一致；未测推理速度。

## HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience

- [arXiv 2610.34186](https://arxiv.org/abs/2610.34186) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34186)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34186)

以2,087小时人类、仿真及机器人数据训练OFT、GR00T和π式人形策略，输出SONIC全身运动token及手部信号；用仿真补伪本体状态、渲染替换人臂以适配。 仅一项真机任务，固定预训练全身控制器并全参数下游微调。视觉适配仅增加2次成功；伪本体状态因文本截断反而损害OFT。报告前两阶段8张GPU约38+12小时，收益未分离额外数据与预训练算力。

## PS-DLO: Property- and Spatially Aware Deformable Linear Object Manipulation Policy

- [arXiv 2610.34147](https://arxiv.org/abs/2610.34147) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34147)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34147)

以文本物性先验调节柔性线状物操作策略，并向动作专家蒸馏未来视觉特征。 不同本体分别训练策略；未来观察用于训练，不是部署时在线预测世界模型接口。

## HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model

- [arXiv 2610.34126](https://arxiv.org/abs/2610.34126) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34126)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34126)

以历史本体状态及正运动学监督学习神经动力学，再通过模型梯度微调人形跟踪策略；低频参考扰动用于可部署数据采集。 真机重复次数少，使用任务专属跟踪/完成指标，而非广泛操作成功率。真机基线为直接迁移和可建模情况下的扰动PPO，不包含全部仿真对照。作者将适用范围限为时不变扰动设置；需先采集和训练再部署适配策略。

## RoboDuo: Attempt, Check and Atomic Recovery through Code for Vision-Language-Action Models

- [arXiv 2610.34108](https://arxiv.org/abs/2610.34108) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34108)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34108)

RoboDuo先让整任务VLA尝试并检查完成情况，再通过生成代码调用另行训练的原子VLA补齐剩余步骤，整任务策略冻结。 整体并非免训练：原子策略及完成检查编码代理使用示范派生数据集。五套件训练时收益缩小；真机仅一个任务族、小样本。公开参考行协议不同，非匹配重跑。

## X-World: Transferring Video Priors to Variable-View Robot Control

- [arXiv 2610.34105](https://arxiv.org/abs/2610.34105) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.34105)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.34105)

通过残差跨视角注意力、层对齐Q-Former及共享动作专家，将视频骨干迁移到可变视角控制；保留各数据集原生接口。 对比基线预训练数据/算力不匹配；相机、背景、噪声扰动弱于OpenVLA-OFT，LIBERO-Plus汇总权重未说明。只有一种真机平台，未证明未见形态迁移。

## RoboLongR: Causally Consistent Rewards Teach Robots to Progressively Master Long-Horizon Manipulation

- [arXiv 2610.33863](https://arxiv.org/abs/2610.33863) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33863)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33863)

以循环记忆、阶段打乱负样本和终止纠正学习历史敏感奖励，再通过RL微调行为克隆策略。 真机每任务仅10次。去记忆、阶段打乱或纠正后分别为28.9%、24.3%、28.4%。在线纠正仅用于RoboLongR与Progress+Mono，不用于ReWiND等基线；主对比评估完整流程。

## AdaDexTrack: Dynamic Modulation for Adaptive and Generalizable Dexterous Manipulation Tracking

- [arXiv 2610.33852](https://arxiv.org/abs/2610.33852) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33852)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33852)

在蒸馏灵巧跟踪器外增加强化学习的参考、物体隐变量与目标调制。 Completion是各轨迹满足跟踪误差阈值的帧比例再取平均，并非整任务二元成功率。依赖显式物体姿态、网格与可靠姿态估计，对称物体仍有挑战。

## One Scan is Enough: Demonstration-Free Adaptation for Language-Guided Navigation

- [arXiv 2610.33794](https://arxiv.org/abs/2610.33794) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33794)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33794)

将每栋建筑的一次手机扫描转换为高斯场景及指令导航样本，再以已知场景的Pareto效用进行策略后训练，无需人类示范或学习型critic。 无示范不等于无人介入：扫描和评估指令核对仍需人工。基线场景数据预算不同；未扫描区域仍属同建筑，而非未见建筑。真机成功半径1.5米，布局显著变化需重扫。属于场景后训练，非逐步在线TTT。

## Open-World Law-to-Action: Vision-Language Priors and Touch for Parts with Hidden Physics

- [arXiv 2610.33705](https://arxiv.org/abs/2610.33705) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33705)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33705)

结合视觉语言物理规律先验、触觉贝叶斯辨识，以及观察歧义时请求新视角。 没有硬件机器人验证；一个具身协议在两次留出测试之间修改，不应视为干净的验证性对照。

## EXE: Egocentric Cross-Embodiment Pretraining via Factorized Latent Actions for VLA Models

- [arXiv 2610.33685](https://arxiv.org/abs/2610.33685) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33685)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33685)

将人类/机器人动作拆为共享位置码与形态专属运动学，再以共享token共训VLM并微调机器人动作。 额外使用8张A800进行50k步tokenizer训练与30k步共训；基线省去这些阶段，并非等算力。真机用2,450条示范、每条件仅10次试验。消融把73.2%一行称作基线，与主表66.8%不一致。

## HA-DiPO: Diffusion Policy Optimization for Heterogeneous Cooperative Transport

- [arXiv 2610.33584](https://arxiv.org/abs/2610.33584) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33584)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33584)

以集中训练、分散执行训练分层多智能体扩散策略，实现协同载荷运输。 93.5%来自仿真而非真机成功率；最佳检查点选择与特定运输控制器限制结论范围。

## RBGA: Residual-Budget Guide Arbitration for Offline-to-Online Safe Reinforcement Learning in Dexterous Manipulation

- [arXiv 2610.33494](https://arxiv.org/abs/2610.33494) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33494)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33494)

依据剩余回合安全预算与代价到达估计，在离线引导和在线探索之间仲裁。 实验将二值代价改为连续代价；理论界依赖估计假设，硬件部分没有定量试验表。

## MDPO: Multi-constraint Dexterous Policy Optimization with Reinforcement Learning

- [arXiv 2610.33480](https://arxiv.org/abs/2610.33480) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33480)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33480)

将累计约束和逐状态约束分别投影，用于灵巧操作强化学习。 真机证据主要为定性展示，不等于定量验证真实安全保证；约束估计假设仍重要。

## MOTIO: Agentic Skill Engineering for Reality-Grounded Humanoid Loco-Manipulation

- [arXiv 2610.33446](https://arxiv.org/abs/2610.33446) · v1 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.33446)
- 收录历史: [2026-10-27 (v1, new)](../daily/2026-10-27.zh-CN.md#arxiv-2610.33446)

MOTIO将人类动作视频、尺度化3D资产及现有控制接口转为分阶段人形程序，通过物理反馈及人工批准修订，并以生成技能监督BC/DAgger蒸馏。 仍依赖人工批准及任务专属工程；真机演示和仿真变化测试并非随机化真机成功率基准。开发时长包含工具/资源等待，蒸馏证据来自仿真。

## Learning Goal-Conditioned Subgoals through Frozen Hierarchical World Models

- [arXiv 2610.26179](https://arxiv.org/abs/2610.26179) · v3 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.26179)
- 收录历史: [2026-10-27 (v3, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2610.26179)

v2→v3新增附录J按源状态分组、训练/选点/测试分离的评测：骨干仅在训练组从零训练，head在独立组选择，直接检验原发布资产基准的重叠顾虑；原主结果不是新贡献。 更严格分离下Push-T没有提升。新任务窗不同于原基准（Cube均匀起点、Push-T间隔80而非74步），不可跨协议比较绝对成功率；标准误只覆盖骨干种子，不覆盖任务/源组抽样。仅仿真。

## One-shot Human Video-Guided Adaptation for Vision-Language-Action Models

- [arXiv 2610.19746](https://arxiv.org/abs/2610.19746) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2610.19746)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2610.19746)

v1→v2新增两种改造后视频条件基线，补齐旧版未填完整的消融结果，并以十次试验真机结果替换原五次表格；主要RoboTwin CapPro表现在v1已存在。 新增基线是适配π0.5后的版本，不是原系统原样比较。真机每任务仅10次，困难分类成功率仅20%。one-shot指目标任务测试时的人类视频指导，不代表总共只用一条示范训练；仍需源任务训练。

## GE-Act 2.0: Pretraining and Scaling a World-Action Model for Robotic Manipulation

- [arXiv 2609.05588](https://arxiv.org/abs/2609.05588) · v3 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2609.05588)
- 收录历史: [2026-10-27 (v3, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2609.05588)

v2→v3实质替换附录A.1/表3的RoboTwin评测：六类扰动列改为每任务50条clean示范下的Clean-to-Clean和Clean-to-Random，并扩充榜单基线。这是协议/结果替换，不能作为同条件版本提升。 基线尽可能引用RoboTwin官方榜单及Qwen-RM报告，并非统一受控重跑；主要真机预训练/扩展结果沿用v2。

## What Can One Sentence Fix? A Failure Taxonomy and a Minimal Language Correction for Frozen VLA Policies

- [arXiv 2608.29967](https://arxiv.org/abs/2608.29967) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2608.29967)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2608.29967)

v1→v2将CorrectVLA改题并重构论述，以每条件三组10次真机运行替换旧小样本表，新增长程失败对照，明确区分仅失败重试恢复率与全部回合净成功率。仿真65/139及33/328恢复数沿用旧版。 人工标注失败类型并为失败运行编写带时窗纠正，耗时40–80秒，可追加纠正轮次。仅失败重试的仿真成功率不能证明无条件策略提升。该通道只修幅度/时机，不修语义目标或计划；LIBERO-90是指令OOD而非场景OOD。

## Learning Loco-Manipulation From SMPC Demonstrations With Sparse Offline-to-Online RL

- [arXiv 2608.12063](https://arxiv.org/abs/2608.12063) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2608.12063)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2608.12063)

v1→v2新增Q5/表2：将稀疏奖励离线到在线学习与FastTD3、IQL、Diffusion Policy直接复用SMPC代价或示范数据比较。原真机结果及稀疏奖励方法并非新增。 基线复用SMPC代价/数据，失败不能证明RL算法普遍较差；作者归因于代价不适配和缺少纠偏样本，并指出并行SMPC的DAgger成本过高。新增对比仅仿真。

## LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies

- [arXiv 2606.15768](https://arxiv.org/abs/2606.15768) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2606.15768)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2606.15768)

v1→v2新增八子任务Clean Table真机任务、光照变化测试、容量/预测接口对照及训练成本/置信区间。98.6% LIBERO与187毫秒主结果在v1已存在。 Clean Table绝对成功率仍低，光照变化下尤甚；真机任务较少。机理对照均去掉第二阶段预训练，不能直接等同完整预训练策略；光照测试复用已做颜色增强的任务检查点。

## PRISM: PRior-guided Imagination Sampling in world Models

- [arXiv 2606.07974](https://arxiv.org/abs/2606.07974) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2606.07974)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2606.07974)

v1→v2新增冻结特征动作预测探针及随机编码器对照、共用融合接口的diffusion先验、十种子主仿真评估及匹配真机无先验对照。高斯先验引导融合和两类真机平台在v1已存在。 diffusion和MLP头采用不同目标约定，不能单独归因于架构。探针分数来自验证集选模而非独立测试集。动作头训练/推理数字排除世界模型预训练及共享编码器/规划器成本。真机净增仅4次和6次，仍需更多试验。

## Learning Action-Conditional and Object-Centric Gaussian Splatting World Models for Rigid Objects

- [arXiv 2606.01950](https://arxiv.org/abs/2606.01950) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2606.01950)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2606.01950)

v1→v2新增基于FoundationPose的高斯渲染对比物体跟踪，评估以估计而非真值位姿输入的动力学预测，并新增两段定性真实场景录像。仿真非抓取MPC在v1已存在。 跟踪基准仅5个无连续旋转对称YCB物体、验证集选定的固定视角，并在可见性失败处截断轨迹。定量跟踪/预测仍在仿真，真机仅定性而非真实MPC成功率。重建是独立前置步骤，后段真机预测漏掉接触，训练位姿历史也更干净。

## BEACON: Cross-Domain Co-Training of Generative Robot Policies via Best-Effort Adaptation

- [arXiv 2605.08571](https://arxiv.org/abs/2605.08571) · v3 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2605.08571)
- 收录历史: [2026-10-27 (v3, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2605.08571)

v2→v3新增调优统一权重、源均值差异对照、特征对齐诊断及明确约束理论结论的权重审计；主要BEACON成功率在旧版已有。 理论界用于启发目标函数，不能当作已审计学习权重的有效保证。新增对齐结果是诊断证据；MMD基线也表明差异更小不必然带来更高任务成功率。

## RoboGene: Diversity-Driven Agentic Task Generation Framework for VLA Pre-training

- [arXiv 2602.16444](https://arxiv.org/abs/2602.16444) · v3 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2602.16444)
- 收录历史: [2026-10-27 (v3, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2602.16444)

v2→v3新增更广泛真机OOD评测及人工成本/记忆分析（附录H.2/H.4），不只是重述原任务生成架构和1.8万轨迹。 不是零样本任务迁移，仍需目标任务微调。人工成本按固定单次耗时估算，包含遥操作与人工验证；纠错率下降本身不能单独证明记忆因果贡献。

## FlowHOI: Flow-based Semantics-Grounded Generation of Hand-Object Interactions for Dexterous Robot Manipulation

- [arXiv 2602.13444](https://arxiv.org/abs/2602.13444) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2602.13444)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2602.13444)

v1→v2将定性机器人展示补为有次数的基线比较，新增匹配单阶段、抓取前缀预训练、重建及场景粒度分析。40倍推理加速和1.7倍仿真成功率主张在v1已存在。 离线场景重建、重定向及DexTrack修正后开环执行；衡量标称条件可执行性而非抗扰。预训练对照单训练种子，未显示明确物理成功增益。匹配单阶段快40ms且动作识别/仿真成功相当，两阶段优势主要是接触质量，非全面更优。

## UniManip: Open-World Robotic Manipulation via Agentic Operational Graphs

- [arXiv 2602.13086](https://arxiv.org/abs/2602.13086) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2602.13086)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2602.13086)

v1→v2新增LIBERO-Pro评测及明确的UR7e/Robotiq与灵巧手跨本体测试，并形式化有预算上限的AOG恢复。原22.5/25.0个百分点优势不是本次新增收益。 跨本体保留任务级AOG，但仍需替换URDF/关节限位、工具坐标标定、控制器映射及硬件接口适配，不能说完全零配置；灵巧手执行成功率仅53%。

## CRAFT-E: An Interpretable and Editable Neuro-Symbolic Framework for Affordance-Grounded Active Object Retrieval

- [arXiv 2512.04231](https://arxiv.org/abs/2512.04231) · v2 · [最新归档](../daily/2026-10-27.zh-CN.md#arxiv-2512.04231)
- 收录历史: [2026-10-27 (v2, revised)](../daily/2026-10-27.zh-CN.md#arxiv-2512.04231)

CRAFT-E v1→v2新增COCO-Tasks迁移、显式图编辑干预及扩展错误分解；动词—属性—物体图及真机检索流水线并非本次新增。 COCO迁移测图像落地，非实体检索。图编辑在查看同集失败后选择，证明可控性而非留出集自主修复。新文说明完整流水线相对GPT-4o差异不显著；监督COCO方法仅作背景，非匹配对照。

## DexPort: A Hand-Held Skill Interface for Dexterous Hand Data Collection

- [arXiv 2610.32969](https://arxiv.org/abs/2610.32969) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32969)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32969)

便携接口使用部署时的灵巧手，以参数化抓取和学习式旋转技能采集腕部运动及原生关节指令；模仿策略不接收技能标签。 评估样本少；螺丝刀旋转单独用速度指标，不计入三任务成功率均值。数据量与场景多样性同时变化；采集技能并非自主增长的技能库。

## ViT-H: Generative Video-To-Humanoid Control with Motion Tracking Feedback

- [arXiv 2610.32966](https://arxiv.org/abs/2610.32966) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32966)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32966)

从单目视频直接生成G1参考运动，以跟踪器反馈构造偏好对后训练扩散生成器；自回归版本支持视频遥操作。 百分比为仿真参考运动跟踪率，不是真机任务完成率。未建模精细手部姿态；真机证据以定性示范为主，在线初始化约10秒。

## RynnUnify: Towards Unified Embodied Brain

- [arXiv 2610.32965](https://arxiv.org/abs/2610.32965) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32965)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32965)

基于Cosmos3的16B模型耦合8B推理器和8B视频生成器；跨片段场景帧支撑交错视觉规划，另行RL训练的推理器选择是否调用生成证据，WAM适配联合学习视频与动作。 机器人适配使用约1,600小时原子任务及177小时组合任务数据。完整split的基线数值引用既有报告，精选20任务由作者评估；视觉历史是回合内上下文，不是已验证终身记忆，3项真机任务未隔离记忆贡献。

## If at First You Don’t Succeed, Backtrack: Lightweight Recovery for Frozen VLAs

- [arXiv 2610.32941](https://arxiv.org/abs/2610.32941) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32941)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32941)

用冻结策略rollout训练小型失败头，触发后回放实际已完成机械臂运动的逆序，再交回原策略重试。 仅仿真；汇总结果包含选参种子，留出种子π0.5收益为0.70个百分点。回退不恢复物体或保证安全，失败头仍需标注rollout训练。

## Regularised RL improves sim-to-real transfer

- [arXiv 2610.32855](https://arxiv.org/abs/2610.32855) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32855)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32855)

用缓慢更新参考策略把soft mellowmax扩展到连续控制actor–critic，检验正则化是否改善超越名义训练回报的sim2real鲁棒性。 回报不是成功率；仍需要域随机化，温度参数随任务变化。PPO/FastTD3因未通过预设仿真安全筛查而没有ANYmal扰动部署，空白不能算实测真机失败；MuJoCo调参预算不完全相等。

## Semantic Representation for Agentic Self-Play in Automated Laboratories

- [arXiv 2610.32755](https://arxiv.org/abs/2610.32755) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32755)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32755)

VERID提供持久语义实验室孪生，支持状态查询、执行前仿真门控、同步轨迹及故障续跑；代理跨运行保留物理操作边界和分析经验。 这是小规模案例而非隔离记忆因果效应的消融：挑战实例与实验策略同时变化。使用预设结构化Harness、内部Gemini检查点及受监督运行中的人工批准门控；未证明生物学突破或通用机器人策略迁移。

## Retiming Robot Demonstrations with a Learned Speed Prior

- [arXiv 2610.32676](https://arxiv.org/abs/2610.32676) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32676)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32676)

学习可迁移的示范速度分布，用已观测更快节奏重定时轨迹，并把预测节奏的VLA与约束感知实时轨迹执行层结合。 需要离线策略训练和专门执行控制器，不是直接加速推理的开关。速度先验不能超出已有示范节奏；超时会影响成功率，因此须看同速对照。SAIL对比采用不同机器人与策略。

## DynaSlots: Slot-Centric 3D Dynamics Pretraining for Robot Manipulation

- [arXiv 2610.32330](https://arxiv.org/abs/2610.32330) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32330)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32330)

从点云序列自监督学习时序一致的软槽位、槽位级潜在动作及邻近-运动关系，再为扩散策略提供3D动力学表征。 仿真基线沿用AFRO论文结果，各种子选最好评估检查点，非独立最终测试。真机误差条是布局间标准差，不是训练种子方差；只一个本体且杂物/新物体仅一个任务。

## MAST-VLA: Skill-Conditioned Adaptation with Trajectory-Affordance Priors for Multi-Skill Robot Manipulation

- [arXiv 2610.32312](https://arxiv.org/abs/2610.32312) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32312)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32312)

将技能条件LoRA专家与RGB-D轨迹可供性热图结合，以热图偏置动作注意力。 MAST额外使用深度而基线仅RGB，不能将收益全归因于架构。指令逐原语下发，并非自主分解长任务；几何失效和执行漂移仍存在。

## RoboCode: Learning Reusable Action Primitives for Robot Manipulation

- [arXiv 2610.32225](https://arxiv.org/abs/2610.32225) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32225)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32225)

先从多任务动作块学习可软组合的共享原语码本，再冻结解码接口，训练任务专属状态到码本编码器。 仅仿真，使用物体位姿/目标等状态而非图像语言输入；评估任务各自训练编码器，可复用码本不等于在线技能增长或未见任务迁移。已核评测部分未明确多种子不确定性及闭环试验次数。

## Geometry-Aware Reinforcement Learning for Close-Fitting Wearable Insertion

- [arXiv 2610.32143](https://arxiv.org/abs/2610.32143) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32143)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32143)

把紧贴手部的手环穿戴建模为几何插入，结合逐指软插入门控和分阶段课程，通过紧凑几何观测接口迁移到双臂机器人。 手环预抓持、假手静止，真机约减半速度。没有力感知观测/目标，手指偏转不是安全指标；大幅组合姿态扰动使仿真成功降至26/50。

## Coupling Execution Horizon and Sampling Depth in Flow-Matching VLA Policies

- [arXiv 2610.32102](https://arxiv.org/abs/2610.32102) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32102)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32102)

联合研究执行动作长度与flow求解步数，检验浅采样何时有效或有害。 长开环在移动目标上失效；加速指摊销推理成本，不保证任务墙钟加速。论文对仿真任务总数及π0.5动作块配置存在不一致描述。

## DiscoDemo: Discovering Efficient and Diverse Robot Demonstrations for Imitation Learning

- [arXiv 2610.32093](https://arxiv.org/abs/2610.32093) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.32093)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.32093)

用特权状态、潜变量条件RL、逆向课程和成功门控多样性生成过滤后的示范，再训练视觉π0.5，部署的不是RL生成器。 依赖准确仿真、特权状态、状态重置和成功信号。真机仅4个简单桌面任务、较小迁移差距及1个训练种子；过大多样性会损害任务能力。

## EgoForesight: Effectively Scaling Policy Learning with Noisy Egocentric Actions

- [arXiv 2610.31845](https://arxiv.org/abs/2610.31845) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31845)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31845)

以来源可靠性调节噪声与损失权重，将联合视觉-动作流与可见干净未来的EMA教师蒸馏结合，利用带噪人类动作标签。 外部RoboCasa基线取自发表结果、预训练和预算不同。π0.5真机对照重置输入输出层以适配58DoF，不能将差距纯归因方法；仍需动作标注，来源加权不能纠正系统性重定向偏差。

## FORCA: A Force-Aware Coding Agent for Contact-Rich Robot Manipulation

- [arXiv 2610.31841](https://arxiv.org/abs/2610.31841) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31841)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31841)

编码代理结合RGB-D与腕部力/力矩日志，生成并修订接触探测和力反馈Python程序；经验保存在可执行控制逻辑中，无需任务专属模型训练。 只有5项真机任务、单模型及少量试验；每次开发最多20个实体rollout和4小时，人类负责执行批准、场景操作及最终验收。对照同时移除力反馈和相关例程，并非单独隔离记忆贡献；每次推理耗时4–10分钟。

## WorldMirror: Agentic Real-to-Sim Generation of Interactive Worlds from In-the-Wild Robot Demonstrations

- [arXiv 2610.31834](https://arxiv.org/abs/2610.31834) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31834)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31834)

把真实演示的数字孪生构建写成可执行世界程序，由编码代理诊断回放失败并定向修复场景、资产与物理交互。 这是已录轨迹在重建仿真中的回放，不是真机新策略成功率或sim2real收益。空间指标并非全面胜过Astra；组件消融限于一个任务，尚不能归因长期记忆收益。

## SEVI: Safe Evidential Real-World Reinforcement Learning

- [arXiv 2610.31829](https://arxiv.org/abs/2610.31829) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31829)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31829)

证据式安全critic同时估计违规风险与认知不确定性，在在线RL中筛查动作并调用离线训练的恢复策略。 仅1项真机、2项仿真任务，无零违规形式保证。真机使用50条成功先验示范、200条恢复示范及验证集阈值；最终成功率与累计训练事件口径不同。

## PrefO2O: Zero-Shot Preference-Based Reinforcement Learning via Offline-to-Online Latent Preference Transfer

- [arXiv 2610.31812](https://arxiv.org/abs/2610.31812) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31812)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31812)

联合学习潜在偏好空间和奖励先验，通过置信度加权最优传输生成目标任务伪偏好，在不新增目标任务人工标签下在线强化学习。 零样本指无需目标人工反馈，并非无目标交互或训练。真机样本少，要求源目标共享偏好维度；PEARL做了在线化与维度补齐，PrefFew处于有限源数据设置并使用100个目标标签。

## KiRoSe: Using Kinematic Data for Efficient Segmentation of Robot Demonstrations

- [arXiv 2610.31801](https://arxiv.org/abs/2610.31801) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31801)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31801)

把统一14维双臂运动学压缩为每秒2个、由转折边界监督的稀疏运动token，再用LoRA语言模型输出时间片段和描述，并测试新机器人及人手迁移。 编码器采用整回合标准化和对称时间上下文，因此是离线模型。tokenizer比较同时存在输入表示及reader训练样本差异，不仅改变目标函数；分段及语义迁移不等于闭环策略收益。

## FLORA: An Open Model Suite for Scaling Robotics Data Engines

- [arXiv 2610.31779](https://arxiv.org/abs/2610.31779) · v1 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.31779)
- 收录历史: [2026-10-26 (v1, new)](../daily/2026-10-26.zh-CN.md#arxiv-2610.31779)

开放标注模型套件提供时序分段、动作意图描述及结果/稠密/规则奖励；分段与描述使用RL后训练，发布的奖励模型仅用SFT。 并非所有指标最优，各系统帧预算及算力不同。约125倍成本优势依赖假定GPU价格和建模吞吐，未含部署开销、生产GPU小时口径未核实，参考标注版本亦未完全匹配；这里未直接证明下游策略学习提升。

## ContactBench 1.0: A Benchmark for Everyday Contact-Rich Robotic Manipulation

- [arXiv 2610.24512](https://arxiv.org/abs/2610.24512) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.24512)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2610.24512)

包含8类接触丰富技能、36个参考任务及40余可打印资产与配套仿真的基准；在6任务上比较视觉及视触觉学习策略。 四系统的预训练、观测历史及触觉接口不同，并非完全隔离变量的触觉消融；36任务中仅6项做学习策略评估。魔术贴固定使部分原本需另一臂稳定物体的任务可由单臂完成。刚性/关节打印资产不覆盖形变接触；触觉负结果只适用于所测策略与传感器，不能泛化为触觉无用。

## RMMBench: A Comprehensive Benchmark for Robotic Mobile Manipulation

- [arXiv 2610.05414](https://arxiv.org/abs/2610.05414) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.05414)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2610.05414)

基于MuJoCo的移动操作基准，通过固定技能接口分别评估任务成功、子目标进展、空间定位及重复动作后的恢复。 仅仿真、每任务3回合、离散网格导航及固定技能库；抓取候选同时包含GraspNet输出与专家核验的真值兜底标注，不能证明端到端低层控制或自主技能扩展。执行效率仅在成功轨迹统计，反思分数仅在含重复动作循环的回合统计。

## Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena

- [arXiv 2610.00854](https://arxiv.org/abs/2610.00854) · v3 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2610.00854)
- 收录历史: [2026-10-26 (v3, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2610.00854)

统一评测在1,000个案例中区分几何预测、可供性定位、中间子目标和原生完整任务成功。 并集是事后覆盖，并非已部署集成策略成功率。各源任务保留接口与预算而非全部一致，部分补充回合及缺失记录单独处理。无代码错误和低延迟不能等同物理任务完成；本次是基准证据而非新增真机验证。

## Do Robotic World Models Really Follow Actions? Diagnosing and Aligning Action-Conditioned Generation for Policy Learning

- [arXiv 2608.24885](https://arxiv.org/abs/2608.24885) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2608.24885)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2608.24885)

WorldEcho以视觉筛查与末端轨迹对齐评估非专家动作跟随；WorldSync结合更广动作数据、动力学表征约束及干预效果监督。 主表微小门控差距仅为点估计，未证明显著；视觉筛查不保证完整性，人工核验每维仅15段。视频指标使用重建参考和独立生成批次；不同预训练语料及基线历史不能支持受控数据效率结论。

## PartialBiGrasp: Inferring Hidden Local Geometry for Bimanual Grasping from Partial Views

- [arXiv 2608.19188](https://arxiv.org/abs/2608.19188) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2608.19188)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2608.19188)

利用占据条件的全局与局部几何表征，从带分割的单视角RGB-D观测生成并细化双臂抓取对。 真机只评本方法，无同协议真机基线成功率；成功定义为抬起，不是完成后续操作。候选先经无碰撞及运动学可达过滤。另一个真实RGB-D数据集表使用数字孪生仿真指标，并非真机成功率，81.54%的GS不可与39/54抬起率混淆。

## RAPAC-DP: Response-Aligned Pending-Action Compensation for Diffusion Policies under Delayed Execution

- [arXiv 2608.15924](https://arxiv.org/abs/2608.15924) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2608.15924)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2608.15924)

在冻结扩散/流策略上加入待执行动作编码器和LoRA补偿，将动作块对齐计划交接时间，仅用无延迟示范构造延迟条件训练样本。 每方法/任务仅一个检查点，置信区间反映试验抽样而非训练种子鲁棒性。固定传送带速度/起点和离散注入延迟限制其对任意网络抖动的结论；低延迟动态抓取73.3%低于RTC76.7%。需要训练适配器，不是免训练修复。

## Semantic Anchoring for Robotic Action Representations

- [arXiv 2607.13597](https://arxiv.org/abs/2607.13597) · v3 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2607.13597)
- 收录历史: [2026-10-26 (v3, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2607.13597)

以冻结的操作文本编码器为锚，通过共享/私有表征的辅助对齐目标保留VLA微调中的任务语义，推理时移除辅助模块。 相关性不能证明语义侵蚀是分布外失败的唯一原因；各架构沿用不同官方微调方案。冻结语义编码器限制性能，共享/私有因子无可识别性保证；属于下游微调而非部署中的持续适配。

## WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time

- [arXiv 2607.06988](https://arxiv.org/abs/2607.06988) · v3 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2607.06988)
- 收录历史: [2026-10-26 (v3, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2607.06988)

通过人类视频写入世界动作模型的快权重记忆，配对人类—机器人元训练学习视频到动作的迁移接口。 对照是同一WAM内的接口变体，而非原系统完整复现；新增接口实验仅一个任务。FastWAM证据是3.2秒、8帧预测的定性展示，不是闭环控制迁移；部分对照依赖预训练技能潜变量，元训练阶段直接插入并不具备该先验。

## GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness For Variational Automation Tasks

- [arXiv 2607.05369](https://arxiv.org/abs/2607.05369) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2607.05369)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2607.05369)

GaP组合带类型的机器人技能图，在部署前通过仿真排练优化图结构、参数和吞吐。 新增吞吐证据来自仿真，并非新增真机生产率结果。论文明确承认CaP-X对照因已知环境几何信息不同而不公平；MORSL仅对齐部分感知/抓取组件，并未对齐所有运动原语、推理预算和系统选项。任务仍以准静态为主。

## Probing Collision Grounding in Vision-Language Models for Safe Human-Robot Collaboration

- [arXiv 2605.31196](https://arxiv.org/abs/2605.31196) · v2 · [最新归档](../daily/2026-10-26.zh-CN.md#arxiv-2605.31196)
- 收录历史: [2026-10-26 (v2, revised)](../daily/2026-10-26.zh-CN.md#arxiv-2605.31196)

TouchSafeBench在仿真人机共处中评估当前碰撞识别和提前预警，区分机器人—场景与人类接触风险。 真实录像无物理接触，且为人头戴相机；标签是1米阈值的二元接近状态，并非实际碰撞安全。误报统计只有12个难负例。提示测试仅一个模型/条件，单专家按固定顺序看不同视角；未验证闭环安全干预。

## METTA: Memory-Enhanced Test-Time Adaptation for Meta-Reinforcement Learning

- [arXiv 2610.31656](https://arxiv.org/abs/2610.31656) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.31656)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.31656)

METTA 将回合内可梯度更新的快速神经记忆与跨回合的紧凑摘要分开。它在 Meta-World ML10/45 未见任务族上报告超过 50% 成功率，并改善长上下文稀疏奖励探索。

## Echo: Coupled Action and Task Status Signal Denoising for Vision Language Action Models

- [arXiv 2610.31569](https://arxiv.org/abs/2610.31569) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.31569)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.31569)

将停止与失败两种信号加入动作块，采用结构化注意力和更快的信号去噪，让较干净的状态预测反过来指导动作。训练使用成功、失败及恢复轨迹，无需逐帧进度标注。 真实评分并非成功率；动作监督及训练预算匹配，但Echo额外使用失败状态数据。跨方法比较集中于插花，部分采用适配协议；两任务无失败测试样本。高层自动终止/重规划收益尚未验证。 三秒结果窗口F1并非瞬时故障检测；仿真状态准确率针对指定窗口的进行中/成功帧，并非通用三分类失败检测。

## FocusVLA: Future-Intent Guided Dynamic View Routing for Vision-Language-Action Models

- [arXiv 2610.31423](https://arxiv.org/abs/2610.31423) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.31423)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.31423)

在π0.5上利用当前多模态输入、状态及动作历史预测未来交互意图，动态调节全局/腕部视角；用轨迹自动构造弱监督标签。 真机提升为13.3个百分点；跨本体和多种摄像头配置尚待验证。模块需训练，不是无需训练的推理期补丁。

## PiHand: Latent Hand-Object Interaction Priors for Physics-Based Policy Learning

- [arXiv 2610.31299](https://arxiv.org/abs/2610.31299) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.31299)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.31299)

PiHand 将仿真中的动作捕捉跟踪专家蒸馏为目标条件手–物交互潜变量先验，再在潜空间中学习有界残差探索。同一交互先验可支持新物体、新轨迹、接物和双手交接。

## Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation

- [arXiv 2610.31166](https://arxiv.org/abs/2610.31166) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.31166)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.31166)

WholeBodyMem 用 SAM3 对象事件选择历史关键帧，以对象时空 token 和独立记忆注意力向全身动作专家提供已经消失的线索。 这是回合内感知历史，不是跨回合技能积累；真机每任务仅10次且未给均匀记忆真机对照。SAM3漏检与跟踪成本仍是限制。

## UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry

- [arXiv 2610.30991](https://arxiv.org/abs/2610.30991) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30991)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30991)

将未来视觉、3D 场景流和动作放入三专家联合注意力模型，以 10 个目标联合训练；部署不需场景流输入。 58.9% 是最佳评估种子；87.7% 是最佳已评检查点。实机逐任务训练、初始条件在示范范围内；流伪标签有噪声。

## In-Context Learning World Models for Robot Dual-Arm Manipulation of Soft Garment with Partial Observations

- [arXiv 2610.30988](https://arxiv.org/abs/2610.30988) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30988)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30988)

部分点云经生成式状态补全，再用上下文条件 Transformer 预测布料动力学，为流匹配动作候选排序；测试时不更新权重。 实机表无对照策略；成功由点云距离阈值定义。PCN 的 CD/EMD 更好；本文优势是对应点 MSE。快速动态操作及闭环重规划仍待验证。

## TEAR: Task-Evidence Authority Routing for Robotic Manipulation

- [arXiv 2610.30819](https://arxiv.org/abs/2610.30819) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30819)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30819)

在机器人本地结合网络质量、CLIP任务语义与历史状态，用因果时序卷积预测稀疏交接事件，切换人类遥操作与本地VLA控制。 真实评估有人监督，两回合共含4次人工切换；不能称完全自动仲裁。仅两种相近搬运任务与合成网络扰动。离线交接F1为0.308、召回0.286，低于规则基线召回0.429。未找到代码链接。 两种设置分别训练路由器。

## Adaptive Aerial Loco-Manipulation Policy Learning via LLM-Assisted Proactive Task Generation

- [arXiv 2610.30810](https://arxiv.org/abs/2610.30810) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30810)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30810)

ALMA 用动作条件未来响应预测训练历史上下文，并让LLM依据失败生成新的机械臂运动结构，扩展RL训练任务。 部署参数冻结，适应来自上下文，非test-time梯度训练；真机只对比PID，不可将79.6%改善当作相对最强仿真基线。接触力控制仍属后续方向。

## DeXplicit: Making Physical State Explicit in Dexterous Manipulation World Models

- [arXiv 2610.30781](https://arxiv.org/abs/2610.30781) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30781)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30781)

DeXplicit 先在公制三维空间预测物体运动与形变，再渲染动作条件视频。在相同几何与动作输入下，长时域运动点误差较适配后的 PointWorld 降低 27–40%，显式几何也提高了物体保真度。

## SmolVLA-MoE: Sparse Mixture-of-Experts for Efficient Multi-Task Robotic Manipulation

- [arXiv 2610.30732](https://arxiv.org/abs/2610.30732) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30732)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30732)

SmolVLA-MoE 在动作模块中加入按 token 路由的稀疏 FFN 专家与共享专家，并冻结 VLM。LIBERO 平均成功率为 84.25%，对比稠密 SmolVLA 的 82.75%；约激活 5 亿参数、存储 8 亿参数。

## Co^2Gen: Collaboratively Generating Task Plans for Decentralized Multi-Robot and Human Collaboration

- [arXiv 2610.30671](https://arxiv.org/abs/2610.30671) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30671)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30671)

通过多智能体规划生成带条件检查的协作程序，将执行轨迹用于分散式SmolVLA训练；把程序级协作经验转成动作策略数据。 最强结论依赖混合人工单臂数据，不能说全流程无人工；自动生成数据单独训练仍有执行瓶颈。仅两任务和有限试次，尚非跨本体普遍结论。

## Self-Distilling Future Video Representations for World Action Models

- [arXiv 2610.30320](https://arxiv.org/abs/2610.30320) · v1 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.30320)
- 收录历史: [2026-10-23 (v1, new)](../daily/2026-10-23.zh-CN.md#arxiv-2610.30320)

用观测历史与 EMA 教师自蒸馏，改善单次视频去噪产生的未来表征，再供动作解码器使用。 附录说明成功评分允许部分得分，不能都理解为完整成功率。未加入人类视频时，迁移指令遵循为 0%；跨具身对应是隐式学习。

## The Bitter Lesson Comes to Robotics

- [arXiv 2610.25287](https://arxiv.org/abs/2610.25287) · v2 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2610.25287)
- 收录历史: [2026-10-23 (v2, revised)](../daily/2026-10-23.zh-CN.md#arxiv-2610.25287)

《The Bitter Lesson Comes to Robotics》比较前沿语言模型在 40 次动作预算下直接控制真机 YAM 机械臂的表现。本次修订把 7 个模型、12 种设置扩展到 9 个模型、15 种设置，并更新历史性能趋势拟合。

## HEX: Humanoid-Aligned Experts for Cross-Embodiment Whole-Body Manipulation

- [arXiv 2604.07993](https://arxiv.org/abs/2604.07993) · v3 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2604.07993)
- 收录历史: [2026-10-23 (v3, revised)](../daily/2026-10-23.zh-CN.md#arxiv-2604.07993)

HEX 结合标准化身体部位状态、混合专家本体状态预测器、紧凑视觉历史和流匹配动作，完成类人机器人全身操作。本次修订新增两个家庭长时域任务、ψ0 对照、分布外预训练测试及数据规模与超参数实验。

## Beyond Imitation: Reinforcement Learning-Based Sim-Real Co-Training for VLA Models

- [arXiv 2602.12628](https://arxiv.org/abs/2602.12628) · v5 · [最新归档](../daily/2026-10-23.zh-CN.md#arxiv-2602.12628)
- 收录历史: [2026-10-23 (v5, revised)](../daily/2026-10-23.zh-CN.md#arxiv-2602.12628)

RL-Co 先用仿真与真机示范共同监督预热，再在仿真 RL 中保留真机监督约束。本次修订新增更强的 rollout 蒸馏对照，并明确真机统计评估的范围。

## CW-WAM: A Structured Contact-Wrench World Action Model for Force-Sensitive Manipulation

- [arXiv 2610.30117](https://arxiv.org/abs/2610.30117) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.30117)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.30117)

匹配消融支持接触力历史对力敏感操作的作用，但增益手设且部分接触力更大，不能概括为更安全。

## Asymmetric On-Policy Distillation Learns In-Context Exploration

- [arXiv 2610.30105](https://arxiv.org/abs/2610.30105) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.30105)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.30105)

特权专家的 on-policy 蒸馏支持共享隐变量下的跨回合探索，但真机样本有限，上下文并非永久技能库。

## From Reasoning to Action: Benchmarking Frontier AI Models on LIBERO-10 Robot Manipulation Tasks

- [arXiv 2610.30051](https://arxiv.org/abs/2610.30051) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.30051)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.30051)

LIBERO-10 工具控制基准评估无操作预训练的前沿模型；44/100 与 43/100 的差距不足以形成可靠排名。

## CausGround: Causal Interaction Grounding for Adaptive Embodied Planning

- [arXiv 2610.29702](https://arxiv.org/abs/2610.29702) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.29702)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.29702)

离线因果知识库改善规划，但 RoboCasa 采用回放式高层评估，部署时知识库不增长。

## Relational Geometry Forcing for World Action Models

- [arXiv 2610.29282](https://arxiv.org/abs/2610.29282) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.29282)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.29282)

训练时关系几何监督改善 WAM 泛化，但 LIBERO 增益较小，时间项单独使用反而有害。

## DepState-JEPA: Learning Depth-Grounded State Representation for Visual Perception and Manipulation

- [arXiv 2610.29246](https://arxiv.org/abs/2610.29246) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.29246)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.29246)

深度约束预测表征可迁移到匹配的实机场景，但固定标定、本体专用训练及未计入的搜索时间限制了迁移与速度结论。

## Learning to Absorb Corrections: Critic-Weighted Residual Flow for Vision-Based Insertion

- [arXiv 2610.29117](https://arxiv.org/abs/2610.29117) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.29117)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.29117)

critic 加权残差学习被 ACT 吸收：关闭残差后的成功率从 16% 提高到 76%，但跨任务遗忘和 VLA 迁移尚未验证。

## COWBOY: A Scalable Sim-to-Real Framework for Learning Contextual Whole-Body Manipulation

- [arXiv 2610.28948](https://arxiv.org/abs/2610.28948) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.28948)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.28948)

局部抓取专家支持情境化全身操作，真机成绩较强；但算力未匹配，部署时不进行持续学习。

## Real2Sem2Real: 3D Semantic Augmentations for Robot Learning from a Single Human RGB Demonstration

- [arXiv 2610.28880](https://arxiv.org/abs/2610.28880) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.28880)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.28880)

三维语义扩增将单个人类视频转为机器人数据，控变量实验增益明显，但与遥操作的比较不匹配，仍需人工设置。

## T-WLA: Bridging Slow Vision and Fast Touch

- [arXiv 2610.28814](https://arxiv.org/abs/2610.28814) · v1 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2610.28814)
- 收录历史: [2026-10-22 (v1, new)](../daily/2026-10-22.zh-CN.md#arxiv-2610.28814)

快速触觉编辑器修正待执行动作，但无触觉版本已接近完整模型表现，限制了可归因于触觉的增益。

## ASPIRE: Agentic /Skills Discovery for Robotics

- [arXiv 2607.00272](https://arxiv.org/abs/2607.00272) · v2 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2607.00272)
- 收录历史: [2026-10-22 (v2, revised)](../daily/2026-10-22.zh-CN.md#arxiv-2607.00272)

修订新增真机跨回合文本技能积累；单次旋转耗时下降，但魔方总解题时间不单调下降，仍需人类支持。

## μ0: A Scalable 3D Interaction-Trace World Model

- [arXiv 2606.13769](https://arxiv.org/abs/2606.13769) · v3 · [最新归档](../daily/2026-10-22.zh-CN.md#arxiv-2606.13769)
- 收录历史: [2026-10-22 (v3, revised)](../daily/2026-10-22.zh-CN.md#arxiv-2606.13769)

v3 揭示长程完成率低、动作块延迟高于 π0.5；原子任务主成绩未变，不能据此宣称组合能力进步。

## Physical Canvas: A Vision Tactile World Model For Robot Policy Evaluation And Learning

- [arXiv 2610.28613](https://arxiv.org/abs/2610.28613) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.28613)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.28613)

视触觉世界模型支持评测与策略后训练；四项 ARX 任务真机均值从 SFT 的 59.1% 升至 70.8%，但其中一项任务低于 SFT。

## Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future

- [arXiv 2610.28431](https://arxiv.org/abs/2610.28431) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.28431)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.28431)

任务与因果状态 token 引导世界—动作预测，处理视觉相似阶段；StageBench 从 40.9% 升至 69.4%，真机提升仍依赖任务示范且测试样本较小。

## De-Diffusing WAMs: Action-Sufficient Direct Prediction for Robot Control

- [arXiv 2610.28122](https://arxiv.org/abs/2610.28122) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.28122)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.28122)

冻结单步动作专家，以动作误差监督直接未来预测；LIBERO 为 97.1%、RoboTwin 为 85.4%，28 倍为模型侧加速，未证明普遍超越 teacher。

## PACT-VLA: Speculative Action-Chunk Verification with Pre-Commit Observations

- [arXiv 2610.28019](https://arxiv.org/abs/2610.28019) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.28019)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.28019)

用较新的提交前观测验证冻结 flow 策略的候选动作块；真机成功率从 60% 升至 82%，同时增加延迟，且不提供校准的安全保证。

## EventSync: Event-Driven Memory Updates for History-Dependent Manipulation

- [arXiv 2610.27917](https://arxiv.org/abs/2610.27917) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.27917)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.27917)

事件监控器在视觉和运动证据确认完成后才写入任务历史；RoboMME 达 64.5%，但需要事件监督，且对照沿用已发表基线。

## LaLa-World: Scaling Latent World Models with Natural Language Actions

- [arXiv 2610.27851](https://arxiv.org/abs/2610.27851) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.27851)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.27851)

自然语言动作表征统一潜在世界模型预训练及动作／未来联合预测；LIBERO 达 97.7%，DROID 动作预测评分不等于真机成功率。

## AWLS: Advantage-Weighted Latent Steering for One-Step Generative Robotic Manipulation Policies

- [arXiv 2610.27736](https://arxiv.org/abs/2610.27736) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.27736)
- 收录历史: [2026-10-21 (v1, new)](../daily/2026-10-21.zh-CN.md#arxiv-2610.27736)

优势加权潜在引导在不进行后训练真机 rollout 的条件下改进冻结单步 decoder；真机成功 65/100，只有相对 MeanFlow 的总体提升通过多重比较校正。

## PrismWAM: Decoupling State Representations in World Action Models

- [arXiv 2610.26564](https://arxiv.org/abs/2610.26564) · v1 · [最新归档](../daily/2026-10-21.zh-CN.md#arxiv-2610.26564)
- 收录历史: [2026-10-21 (v1, supplemental-previous-batch)](../daily/2026-10-21.zh-CN.md#arxiv-2610.26564)

补核 2026-10-20 公告：解耦 RGB 目标、深度未来与动作；基础版 RoboTwin C2R 为 70.57%，真机使用 RGB-D，15B 结果另有预训练。

## GPT-6 Astra Is a Native Visuo-Tactile Policy for Contact-Rich Manipulation

- [arXiv 2610.26846](https://arxiv.org/abs/2610.26846) · v1 · [最新归档](../daily/2026-10-20.zh-CN.md#arxiv-2610.26846)
- 收录历史: [2026-10-20 (v1, new)](../daily/2026-10-20.zh-CN.md#arxiv-2610.26846)

触觉 RGB 图像接入视觉接口，结合少样本演示与交互记忆做接触操作。

## PICA-WAM: Visual Perturbation Invariance via Cross-Appearance Self-Alignment in World Action Models

- [arXiv 2610.26813](https://arxiv.org/abs/2610.26813) · v1 · [最新归档](../daily/2026-10-20.zh-CN.md#arxiv-2610.26813)
- 收录历史: [2026-10-20 (v1, new)](../daily/2026-10-20.zh-CN.md#arxiv-2610.26813)

正常外观的 EMA teacher 与扰动观测 student 对齐浅/深层动作表征，推理无额外模型，面向 WAM 后训练与真实环境外观鲁棒性。

## TrajWAM: An Efficient Trajectory-Guided World Action Model for Dynamic Robotic Manipulation

- [arXiv 2610.25763](https://arxiv.org/abs/2610.25763) · v1 · [最新归档](../daily/2026-10-20.zh-CN.md#arxiv-2610.25763)
- 收录历史: [2026-10-20 (v1, new)](../daily/2026-10-20.zh-CN.md#arxiv-2610.25763)

由历史物体 mask 预测轨迹，用 Trajectory ControlNet 引导未来视觉，再通过视频蒸馏、适配器重对齐、动作 rollout 蒸馏保留一步未来条件接口，面向动态操作。

## SARAM: Sparse Adapter Allocation with Reuse and Merging for Lifelong Robot Learning

- [arXiv 2610.24804](https://arxiv.org/abs/2610.24804) · v1 · [最新归档](../daily/2026-10-20.zh-CN.md#arxiv-2610.24804)
- 收录历史: [2026-10-20 (v1, new)](../daily/2026-10-20.zh-CN.md#arxiv-2610.24804)

复用旧 LoRA、稀疏分配新适配器并惩罚重复；每回合先识别任务，再合并到骨干。为跨任务经验的参数化积累提供与显式技能库不同的对照。

## LIBERO-Dynamic: Benchmarking Robotic Manipulation in Dynamic Environments

- [arXiv 2610.24579](https://arxiv.org/abs/2610.24579) · v1 · [最新归档](../daily/2026-10-20.zh-CN.md#arxiv-2610.24579)
- 收录历史: [2026-10-20 (v1, new)](../daily/2026-10-20.zh-CN.md#arxiv-2610.24579)

40 个 LIBERO 任务加入 3 类轨迹×3 档速度，推理期间按实测延迟推进物理；6 个策略每配置 1,800 个动态条件，9,000 条动态示范，面向预测、实时性与重规划的公平比较。

## ORD-WM: Learning Object-Centric Rigid Dynamics for 3D World Modeling in Robotic Manipulation

- [arXiv 2610.23156](https://arxiv.org/abs/2610.23156) · v1 · [最新归档](../daily/2026-10-19.zh-CN.md#arxiv-2610.23156)
- 收录历史: [2026-10-19 (v1, new)](../daily/2026-10-19.zh-CN.md#arxiv-2610.23156)

用旋转等变潜变量编码物体形状，预测并解析施加 SE(3) 变化，使多步世界模型保持刚体几何。

## AnchorQ: Sample-Efficient Reinforcement Learning for Policy Improvement via Flow-Reversed Action Anchors

- [arXiv 2610.22852](https://arxiv.org/abs/2610.22852) · v1 · [最新归档](../daily/2026-10-19.zh-CN.md#arxiv-2610.22852)
- 收录历史: [2026-10-19 (v1, new)](../daily/2026-10-19.zh-CN.md#arxiv-2610.22852)

将粗参考动作通过 flow reversal 转成状态相关的噪声锚点，再以局部粒子和在线 critic 探索，保持基础 VLA 冻结。

## Embodiment-Classifier Guidance: Transferring Frozen VLAs Across Robot Dynamics without Demonstrations

- [arXiv 2610.22576](https://arxiv.org/abs/2610.22576) · v1 · [最新归档](../daily/2026-10-19.zh-CN.md#arxiv-2610.22576)
- 收录历史: [2026-10-19 (v1, new)](../daily/2026-10-19.zh-CN.md#arxiv-2610.22576)

以少量校准任务的成功 rollout 训练具身分类器，在 π0 每一步去噪时用分类器梯度引导动作，保持 VLA 参数冻结。

## Scaling Online Exploration for Robot Agents

- [arXiv 2610.22496](https://arxiv.org/abs/2610.22496) · v1 · [最新归档](../daily/2026-10-19.zh-CN.md#arxiv-2610.22496)
- 收录历史: [2026-10-19 (v1, new)](../daily/2026-10-19.zh-CN.md#arxiv-2610.22496)

冻结编码代理通过机器人接口探索，将感知、规划与控制沉淀为可执行程序；以持久笔记和已验证技能支持跨回合、跨任务复用。

