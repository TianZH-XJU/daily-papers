# 每日技术情报观察｜2026-12-25

> 采集口径：Hugging Face Daily Papers 官方日期接口，日期 2026-12-25。返回 23 条，hasMore=false。第三方 Trendoday 当日动态归档记录 30 个条目；两者采集时点和统计口径不同，本报告以官方连接器返回的 23 条为主，不混合计数。

## 执行摘要

今日论文集中在四个相互关联的方向：长程智能体的记忆与 harness 自我改进、世界模型与机器人仿真、多模态实时感知与生成、以及模型训练后能力保持和专家合并。值得注意的是，研究重心不再只是让模型输出更好，而是让系统在多轮交互、环境变化和有限资源下保持状态一致、可验证并可控。

### 今日重点判断

1. **Agent 系统的优化对象正在从模型转向 harness 与组织结构。** Multivac-RSI、RSI-Galaxy、Organizational AGI 都把循环、工具、记忆、角色和治理视为可迭代的系统组件。
2. **世界模型需要对动作负责。** WorldVerse、MoRA-World、WAM-vs-VLA、DreamTamer 都在不同层面处理跨视角一致性、动作条件真实性或真实机器人迁移。
3. **实时多模态系统在重做输入编码和推理调度。** LLaVA-OneVision-2.5、PixRenderer 分别从 codec tokenization、VAE-free 解码和流式生成降低延迟。
4. **训练后能力保持成为独立问题。** ReSink、Nesterov Policy Optimization、DESA、CalibFlow 触及长上下文状态、RL 更新引发的遗忘和专家合并偏置。
5. **评测从单项分数转向完整工作流。** CADFlow、WEDex、State in Plain Words 等研究提示：局部能力强，不代表完整交付可靠。

## 一、逐篇论文分析

以下每篇均按九个维度整理。除明确标注“全文已读取”的论文外，分析以官方论文记录和摘要为依据；摘要没有提供的实验细节不作推测。作者报告结果不是本报告独立复现实验。

### 1. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM
- 论文：[arXiv:2612.32186](https://arxiv.org/abs/2612.32186)
- 问题：混合线性递归与 softmax attention 的长上下文模型，在淘汰历史 KV、保留递归状态时会出现重复循环。
- 启发：注意力 sink 并非可脱离递归状态独立处理的静态 KV 条目；边界 token 的初始状态可能决定 sink 是否形成。
- 方法：训练免费的边界重置规则，仅用零线性状态评估边界 token，其余 token 继续使用前缀状态。
- 特点：不增加 KV 槽或特殊 token，避免 pinned sink 的 RoPE 漂移。
- 实验设计：跨九种混合模型家族、七种 KV 淘汰策略、稀疏路由、长视频 QA 和 mid-CoT 场景比较。
- 结果：作者报告可稳定至 1M token，延迟开销低于 0.7%，并提升有效 goodput。
- 结论：混合架构的缓存策略必须联合考虑 attention 与递归状态。
- 产业价值与评价：对长上下文推理服务有直接价值。关键复核点是不同 serving batch、请求长度分布下的吞吐收益，以及长上下文任务是否存在任务类型偏差。
- 证据：已读取全文开头与方法概述；未独立复现。

### 2. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate
- 论文：[arXiv:2612.39353](https://arxiv.org/abs/2612.39353) · [代码](https://github.com/biuboomc/Multivac-RSI)
- 问题：不同任务的自我改进算法、设备和执行环境碎片化，难以统一实验与安全控制。
- 启发：将“改进算法”和“实验环境”之间建立标准化边界，使优化流程本身也能被递归优化。
- 方法：Unified Loop 负责组合、动态改写和递归嵌套改进算法；Unified Gate 管理异构设备与执行环境。
- 特点：面向文本、图像、视频、音频，以及 CPU、GPU、桌面、容器和 3D 模拟器。
- 实验设计：跨科学发现、电脑操作、具身操作和网络优化验证算法在线调整与环境接入。
- 结果：论文报告多种场景可集成并支持在线修订；具体任务收益需结合全文表格逐项核对。
- 结论：通用自我改进平台的关键是可组合循环与受控执行接口。
- 产业价值与评价：可作为 agent 实验平台的架构参考。需要重点审查 gate 的权限隔离、评测可信度、失败回滚和递归修改的成本上限。
- 证据：全文已读取；GitHub README 已读取，显示 Python 3.10+、MIT 许可和扩展注册信息。

### 3. WorldVerse: Any Views To Compose, One World To Traverse
- 论文：[arXiv:2612.39578](https://arxiv.org/abs/2612.39578) · [代码](https://github.com/YuxueYang1204/WorldVerse)
- 问题：视图生成模型难保证轨迹连续性；视频轨迹模型又会在跨路线和重访场景时损失一致性。
- 启发：把相机视角视为可组合的空间观测，而不是必须按视频时间顺序排列的帧。
- 方法：逐帧 VAE latent 与双向联合注意力；以 pose rank 替代帧索引的 RankRoPE；结合点云/3DGS、Plücker rays 与 camera-only 训练提供 3D 引导。
- 特点：支持离散、连续、混合视图布局，并提供四步自回归流式版本。
- 实验设计：单图探索、稀疏视图新视角合成、3DGS 增强和多路线重访。
- 结果：作者报告在相机控制、空间记忆和跨视角合成方面表现突出；摘要未给出统一数值。
- 结论：世界模型需要同时解决视角编排、几何先验和空间记忆。
- 产业价值与评价：适用于仿真、空间内容生成和机器人场景建模。仍需检验长时程漂移、动态物体、遮挡后重访及真实相机噪声。
- 证据：全文已读取；GitHub README 已读取。

### 4. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations
- 论文：[arXiv:2612.31967](https://arxiv.org/abs/2612.31967) · [代码/文献索引](https://github.com/NoetixAI/awesome-org-agi)
- 问题：临时多智能体流水线难以保留跨会话记忆、协作惯例和共享环境的一致性。
- 启发：将组织视为持续存在的认知系统，而非一次性角色对话。
- 方法：提出五级组织工作层次、组织自主性与运行保障双轴成熟度框架，以及集体认知、环境执行、组织协调、安全治理四模块架构。
- 特点：把角色、沟通、共享记忆、协作规则和安全控制纳入组织级自适应。
- 实验设计：量化比较 210 种 agent 架构与基准，并评估组织结构调整的成本收益。
- 结果：摘要报告组织适配优于固定流程的证据；完整数值需查阅正文。
- 结论：更高阶的智能可能来自持久组织结构，而非单个模型的孤立能力。
- 产业价值与评价：适合企业级多代理平台设计。组织复杂度也会增加沟通成本、审计面和故障传播风险，必须证明结构演化收益超过人工审核与协调成本。
- 证据：摘要及 README 已读取；仓库 README 定位为论文索引和阅读指南，不应误称为完整算法实现。

### 5. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
- 论文：[arXiv:2612.41368](https://arxiv.org/abs/2612.41368)
- 问题：长程工具代理的成功高度依赖 harness，但静态 prompt、plan、tool、memory 和 compact 配置难以覆盖任务差异。
- 启发：把通过任务的高效 harness 轨迹积累为训练数据，再将其能力蒸馏进通用代理。
- 方法：固定主循环，按任务演化五类模块；扩展 MCP 服务与任务集合；最后通过 SFT internalize 高效轨迹。
- 特点：Evolve、Scale、Internalize 三阶段耦合，包含静态重试难以达到的 hard cases。
- 实验设计：AutomationBench、MCPMark Verified、SkillsBench 和 Codex 等评测，并比较静态 harness pass@4。
- 结果：摘要报告多个基准有数个百分点提升，训练池覆盖率由 52.4% 提升至 79.5%，中位交互轮数由 40 降至 24。
- 结论：优化 harness 本身并将有效经验内化，是提升代理效率的可行路径。
- 产业价值与评价：对工具调用密集型企业代理很有价值。要进一步验证跨模型、跨工具版本的迁移，以及训练数据是否包含选择偏差。
- 证据：摘要级分析；未在本轮读取完整论文与代码仓库。

### 6. PixRenderer: VAE-Free Streaming Generative Reference Rendering
- 论文：[arXiv:2612.41443](https://arxiv.org/abs/2612.41443) · [代码](https://github.com/Enderfga/PixRenderer)
- 问题：生成式参考渲染中的 3D VAE 会增加输入延迟、颜色泄漏和解码开销。
- 启发：如果结构信息可直接进入 backbone 特征，推理阶段可能不需要完整 3D VAE 编解码链。
- 方法：VAE-free in-context structure conditioning，加上 feature-coupled streaming decoder，直接将特征映射到像素。
- 特点：可控制参考遵循强度，分块流式输出，支持深度、语义图、点云、骨架等结构输入。
- 实验设计：与同规模含 3D VAE 模型比较质量、延迟、显存、结构遵循和长时序一致性。
- 结果：作者报告同等质量下约 2 倍速度、近一半峰值显存、2.3 倍更快响应；双工作站 GPU 达 25.65 FPS。
- 结论：移除推理时 VAE 路径可以改善交互式生成效率。
- 产业价值与评价：可用于游戏、模拟器和机器人视觉合成。应检查极端结构条件下的几何忠实度，以及不同 GPU 和视频长度下的稳定性。
- 证据：摘要与 README 已读取；README 声称 5B 模型、四步生成，并提供权重、数据和训练入口。

### 7. LLaVA-OneVision-2.5: Codec-Native Full-Frame-Rate Streaming Intelligence
- 论文：[arXiv:2612.38897](https://arxiv.org/abs/2612.38897) · [代码](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5)
- 问题：高帧率视频理解需要压缩视觉 token，同时保持连续感知和生成期间的输入处理。
- 启发：视频 codec 的编码成本可作为运动显著性线索，避免均匀抽帧浪费 token。
- 方法：Adaptive Peak-Canvas 选取高活动区域；fork-and-commit 双工推理让父流继续接收帧，分支解码回答后再提交记忆。
- 特点：4B/9B 模型统一离线与流式视频理解，支持最高 30 FPS。
- 实验设计：离线视频基准、流式 OVO-Bench、空间指代基准和视觉 token 消耗对比。
- 结果：作者报告 9B 模型在 23 个离线基准中的 22 个优于均匀抽帧基线；多个基准 token 减少 2.3–24.1 倍；OVO-Bench 得分 72.0。
- 结论：codec 原生表示与双工调度可同时改善效率和实时感知。
- 产业价值与评价：适合实时视频助手和具身代理。需关注低码率、剪辑边界、快速小目标和音视频同步的鲁棒性。
- 证据：摘要与 README 已读取；README 指向模型、数据、代码及 vLLM 支持资源。

### 8. MoRA-World: A World Robots Can Practice In
- 论文：[arXiv:2612.40964](https://arxiv.org/abs/2612.40964) · [代码](https://github.com/morphi-ai/MoRA-World)
- 问题：真实机器人采集成本高、场景重置慢，限制并行试错和策略评估。
- 启发：结合视频生成的视觉真实感与显式 3D 约束，建立可用于训练和闭环评估的混合神经模拟器。
- 方法：动作条件视频模型预测物体响应，3D 视角记忆保持重访一致；OMP 将单条演示扩展为多布局任务程序，并在仿真中验证轨迹。
- 特点：跨七种机器人平台和人手视频预训练，四步分块生成，支持实时 VR 遥操作。
- 实验设计：模拟闭环评估、多个桌面与移动任务，并对比真实机器人成功率。
- 结果：摘要给出真实机器人成功率改善，但本次可见摘要截断，未引用缺失的具体数字。
- 结论：神经模拟器可成为机器人数据扩增和策略训练的中间层。
- 产业价值与评价：可能降低数据采集成本。核心风险是生成模型的视觉可信度与物理真实性不等价，仿真中的成功仍需真实硬件验证。
- 证据：摘要与 README 已读取；README 显示推理、训练说明及多个适配器已发布。

### 9. WAM Beats VLA on Most Tasks in a Controlled Comparison
- 论文：[arXiv:2612.41454](https://arxiv.org/abs/2612.41454) · [代码](https://github.com/iPPLab/WAM-vs-VLA)
- 问题：以往 WAM 与 VLA 对比常混淆 backbone、动作专家和训练数据差异。
- 启发：控制模型规模、动作专家结构、示范数据和训练计划，单独检验视频监督价值。
- 方法：构建 Q-VLA 与 W-WAM，使用可比 backbone 和相同 flow-matching action expert；W-WAM 只在训练阶段预测未来帧。
- 特点：将视频监督与推理时动作生成解耦，形成较公平的控制实验。
- 实验设计：LIBERO、RoboTwin、RoboCasa、扰动基准及四项真实机器人任务。
- 结果：W-WAM 在 114 项任务中赢 62 项、平 20 项；真实任务标准条件 78% 对 72%，有干扰条件 40% 对 26.67%。
- 结论：在受控设定下，视频监督有助于提升动作策略的泛化和鲁棒性。
- 产业价值与评价：为机器人基础模型的数据策略提供证据。仍需检查不同视频数据规模、动作专家容量及更多机器人平台的可迁移性。
- 证据：摘要级分析；本轮未读取仓库 README。

### 10. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?
- 论文：[arXiv:2612.41441](https://arxiv.org/abs/2612.41441) · [代码](https://github.com/VVeiCao/RetakeBench)
- 问题：视频视角重定向可能忽略目标轨迹、扭曲运动主体或将其放置在错误位置，现有评测缺少轨迹上的可靠参考。
- 启发：应为动态场景视角重定向构建可控、可对齐的评测数据，而不是只凭视觉观感判断。
- 方法：论文提出 RetakeBench 类评测资源，摘要强调对极端视角和动态主体进行系统检查。
- 特点：关注轨迹遵循、主体形变和目标视角定位。
- 实验设计：将生成视频与目标轨迹、动态主体和可用参考进行比较。
- 结果：本次摘要未给出具体数值，不推测。
- 结论：动态视角重定向需要更严格的时空一致性评测。
- 产业价值与评价：对影视预演、虚拟制作和空间视频有意义。需关注合成评测到真实多机位数据的域差距。
- 证据：摘要级分析。

### 11. Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding
- 论文：[arXiv:2612.32047](https://arxiv.org/abs/2612.32047)
- 问题：多模态模型能描述事件，却难以围绕每个参与者形成连贯、身份一致的行为理解。
- 启发：以个体为分析单位，把相对稳定的身份线索与时变行为关联起来。
- 方法：提出 Identity-Aware Human Understanding 框架。
- 特点：强调跨帧身份与行为关系，而非只生成场景级描述。
- 实验设计：应比较身份保持、动作识别、交互关系与长视频一致性；具体实验配置需以全文为准。
- 结果：本轮摘要未提供可引用的具体指标。
- 结论：以人为中心的结构化表征可能改善复杂社交场景理解。
- 产业价值与评价：适用于视频检索、辅助分析等场景，但涉及隐私、偏差和身份误识风险，部署必须有明确用途与治理约束。
- 证据：摘要级分析。

### 12. Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space
- 论文：[arXiv:2612.39846](https://arxiv.org/abs/2612.39846)
- 问题：VLM 是否能在公制空间中把单张 RGB 图像转成可执行 3D 场景程序，而不只是回答空间问答？
- 启发：用可执行场景表示联合检验几何、语义和视觉保真度。
- 方法：建立覆盖驾驶、室内和桌面场景的空间编码基准。
- 特点：将空间理解转为可执行程序评估，强调 metric-space 几何。
- 实验设计：比较重建几何、对象语义、程序可执行性和渲染一致性。
- 结果：摘要指出 GPT-6.3 Astra 在单张未标定 RGB 输入条件下的表现，但数值在当前摘要中截断。
- 结论：原生空间编码应以可执行几何表示检验。
- 产业价值与评价：对机器人、数字孪生和场景理解有价值。必须区分先验记忆、单图深度猜测和真实尺度恢复能力。
- 证据：摘要级分析。

### 13. From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets
- 论文：[arXiv:2612.39800](https://arxiv.org/abs/2612.39800)
- 问题：多数 3D 生成资产外观精致却是静态模型，缺少关节结构、运动关系和物理属性，无法直接进入仿真。
- 启发：模拟就绪资产应从部件层级构建，而不是在完整网格生成后再补做运动学。
- 方法：自底向上的自回归部件生成路线。
- 特点：目标同时覆盖几何、外观、层级组织、关节和物理属性。
- 实验设计：应检验资产结构有效性、关节运动、物理交互和下游仿真任务成功率。
- 结果：本轮摘要未提供具体数字。
- 结论：3D 生成的实用终点应是可交互资产，而非静态网格。
- 产业价值与评价：对机器人仿真、游戏和数字孪生重要。需要检查自动生成碰撞体和质量参数是否稳定。
- 证据：摘要级分析。

### 14. Nesterov Policy Optimization
- 论文：[arXiv:2612.41057](https://arxiv.org/abs/2612.41057) · [代码](https://github.com/callsys/NPO)
- 问题：异步 rollout、策略陈旧和训练/推理不匹配下，RLVR 容易在任务奖励提升与通用知识保持之间形成尖锐权衡。
- 启发：借鉴 Nesterov 式更新思路，处理 off-policy 更新的方向与稳定性。
- 方法：提出 Nesterov Policy Optimization。
- 特点：面向现实异步 off-policy RL，而非理想化同步训练。
- 实验设计：应同时评估任务奖励、通用语料 perplexity、策略陈旧程度和训练推理差异。
- 结果：摘要强调可实现高奖励与低遗忘，但本次未取得具体数值。
- 结论：RLVR 优化应显式考虑通用能力保持。
- 产业价值与评价：适合持续训练的大模型团队。需要排除训练 token 数、数据质量和采样策略带来的混杂因素。
- 证据：摘要级分析。

### 15. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows
- 论文：[arXiv:2612.41332](https://arxiv.org/abs/2612.41332) · [代码](https://github.com/wangyuchi369/CADFlow_Bench)
- 问题：现有 CAD benchmark 偏向简单零件和孤立操作，无法衡量完整专业工作流。
- 启发：用真实工程 brief、异构材料和原生 CAD 环境构建端到端交付任务。
- 方法：130 项跨五领域 CAD 任务，结合程序化约束检查与独立代理审查。
- 特点：分别评估功能正确性、工程质量和视觉质量。
- 实验设计：十二种前沿 MLLM 代理执行完整工作流。
- 结果：最强代理平均 71.93/100，多数模型低于 50。
- 结论：模型能构建合理几何，不代表能完成专业工程交付。
- 产业价值与评价：为 CAD 自动化采购和验收提供更接近实际的基准。后续需引入专家双盲评分和制造后验证。
- 证据：摘要级分析。

### 16. DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models
- 论文：[arXiv:2612.39173](https://arxiv.org/abs/2612.39173)
- 问题：动作条件世界模型在相同观测和动作下会因采样 seed 不同而产生不同交互结果；仅优化图像相似度还可能通过压制难预测动作来“作弊”。
- 启发：早期去噪步骤决定交互结果，后期步骤更多影响视觉细节。
- 方法：RL 后训练集中优化早期去噪步骤，联合视觉相似度、运动奖励并惩罚低质量样本。
- 特点：同时优化平均预测质量与多 seed 最差表现，强调动作遵循。
- 实验设计：Ctrl-World、DreamDojo、Genie Envisioner，比较 mean 与 worst-of-four 及消融。
- 结果：作者报告预测质量提高且 seed 间方差下降。
- 结论：世界模型必须对动作条件忠实，而非只生成相似画面。
- 产业价值与评价：对机器人规划和仿真训练至关重要。仍需真实执行验证模型预测偏差是否与实际动作后果相关。
- 证据：摘要级分析。

### 17. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts
- 论文：[arXiv:2612.39741](https://arxiv.org/abs/2612.39741) · [代码](https://github.com/bjzhb666/DESA)
- 问题：RLVR 专家更新的稀疏性和能量差异，使传统稀疏合并与谱方法难以公平保留不同专家能力。
- 启发：合并时应关注每个专家实际获得的更新能量，而不只是参数幅值。
- 方法：在共享谱空间中重新分配 delivered energy，并设置最低保留预算。
- 特点：避免某些专家因更新规模或表示差异而被过度削弱。
- 实验设计：语言和视觉语言 RLVR 专家池，对比准确率与各能力轴恢复程度。
- 结果：作者报告优于强基线，但本轮摘要未给出具体数值。
- 结论：专家合并需要显式控制能力预算分配。
- 产业价值与评价：可降低多专家部署成本。需要评估专家数量、任务相关性和底模差异对收益的影响。
- 证据：摘要级分析。

### 18. CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging
- 论文：[arXiv:2612.38977](https://arxiv.org/abs/2612.38977) · [代码](https://github.com/inclusionAI/Uni-merge)
- 问题：参数平均难处理专家更新重叠和范数差异；只依赖激活回归又可能放大采样不足方向的漂移。
- 启发：权重更新和 prompt 激活各自提供不同校准信号，应结合使用。
- 方法：权重代理与 prompt 激活联合对齐，使用自适应混合和两轮谱流校准；可将 base 模型作为零目标域。
- 特点：无需任务专属超参数调优，强调通用能力保留和专家吸收。
- 实验设计：四个底模、两类架构、4–16 个专家，比较通用能力保持和专业能力吸收。
- 结果：作者报告优于竞争基线，摘要未提供具体分数。
- 结论：模型合并需要同时约束权重空间和输入行为。
- 产业价值与评价：适用于多团队专家模型整合。需要公开校准 prompt 的覆盖范围，避免对校准集过拟合。
- 证据：摘要级分析。

### 19. Omni-Agent: Harnessing Agents for Any Modality
- 论文：[arXiv:2612.35524](https://arxiv.org/abs/2612.35524) · [代码](https://github.com/Omni-Verses/Omni-Agent)
- 问题：原生多模态模型只覆盖有限模态，代码代理虽能打开多种文件，却常误读内容。
- 启发：模态集合开放，但承载数据的文件形式相对有限，可为文件形式建立专用感知算子。
- 方法：Sense 层为 11 种数据形式接入感知算子并逐层读取；Mind 层并行生成独立推理轨迹，冲突时重新测量文件。
- 特点：不训练新模型，分开评估感知正确性与最终回答准确性。
- 实验设计：10 个 backbone，覆盖 GPT 与 9B–552B 开源模型，跨十种任务评测。
- 结果：相对 tools-only agent，困难任务感知提高 10.1 分，整体答案准确率平均提高 8.8 分；特定模型组合报告 98.1% 感知准确率。
- 结论：通用多模态能力可以通过工具化感知层扩展。
- 产业价值与评价：对科学数据、医疗影像和工业传感器分析有价值。需要检查感知工具的版本、单位、元数据与数值精度错误。
- 证据：摘要级分析。

### 20. State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs
- 论文：[arXiv:2612.40097](https://arxiv.org/abs/2612.40097)
- 问题：代理交接时的自然语言摘要可能改变原始证据的状态，把要求改写为建议、把未决问题改写成结论。
- 启发：交接不只是压缩信息，也是在重新组织下一阶段的证据与行动边界。
- 方法：在 360 项任务、六个公开语料和 15 种受控语言交互变化中研究 handoff 的信息损失与决策影响。
- 特点：同时分析写入端表达和读取端行动，而非只评估摘要相似度。
- 实验设计：比较完整记录与 handoff 文本下的判断、承诺措辞、突出未决问题等因素。
- 结果：单步交接中 16.8% 出现无根据的 claim 状态变化；即使查询主题可恢复，代理仍有 32.7% 的完整记录决策被反转。
- 结论：自然语言 handoff 会改变事实状态和行动决策。
- 产业价值与评价：对多代理工作流、审计链和法律/医疗任务有直接意义。关键改进是保留结构化证据引用、状态标签和原始记录回链。
- 证据：摘要级分析。

### 21. SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models
- 论文：[arXiv:2612.33738](https://arxiv.org/abs/2612.33738) · [代码](https://github.com/inclusionAI/SingVL)
- 问题：通用 VLM 可能具备整体能力，却在局部感知、时序推理、扰动文本识别和领域知识上薄弱；分别增强专家也不保证能统一使用。
- 启发：先培养专项能力，再通过学生自身轨迹进行多教师 on-policy 蒸馏。
- 方法：专家强化、专家增强 SFT、多教师 on-policy distillation、多维评估与归因四阶段循环。
- 特点：不直接合并专家权重，而是通过任务路由数据和教师分布整合能力。
- 实验设计：测量专项能力增益、迁移效果和通用能力保持。
- 结果：摘要描述框架与评测方式，具体数字需查全文。
- 结论：专家能力统一需要轨迹级整合与持续归因。
- 产业价值与评价：适合构建统一多模态底模。多教师输出冲突、训练成本和能力遗忘仍需单独审计。
- 证据：摘要级分析。

### 22. WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?
- 论文：[arXiv:2612.40532](https://arxiv.org/abs/2612.40532) · [代码](https://github.com/worldEngineDev/WEDex-Harness)
- 问题：前沿模型能否在真实世界控制双五指灵巧手完成双手协作任务？
- 启发：用统一 harness 和大规模重复试验，区分偶然成功与稳定可复现能力。
- 方法：33 项任务、7 个模型、4,305 次试验，统一输入三路相机图像与文本状态，输出工具动作。
- 特点：逐试验按步骤 rubric 人工评分，并测试深度、校准和手势库消融。
- 实验设计：比较任务成功率、重复成功稳定性、无进展比例及不同推理预算。
- 结果：最佳模型整体成功率 45.2%；最佳模型虽至少完成过 22 项任务，但十次全部成功的仅 5 项。移除校准使成功率下降 10.8 个百分点。
- 结论：灵巧双手操作仍远未达到稳定通用能力，校准与动作库具有实质作用。
- 产业价值与评价：为高精度装配和操作型机器人提供现实基准。任务集规模仍有限，需覆盖更多物体材质、摩擦和长期磨损。
- 证据：摘要级分析。

### 23. SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency
- 论文：[arXiv:2612.30876](https://arxiv.org/abs/2612.30876)
- 问题：VLM 对同一场景中语义等价的空间问题可能给出互相矛盾的答案，反映语言理解与物体几何脱节。
- 启发：将被指代实例显式识别并提升到共享 3D 空间，让模型围绕对象几何计算，而非记忆任务答案映射。
- 方法：实例识别、跨观察几何提升和共享空间推理。
- 特点：冻结 27B VLM 即可工作，并提供 4B 版本。
- 实验设计：ReVSI-1K、VSTI-Bench、OST-Bench、OVO-S-Bench、OSI-Bench。
- 结果：作者报告 27B 平均得分 85.9；4B 模型在 ReVSI full 得 76.5、VSTI-Bench 得 86.5。
- 结论：语言与几何一致性是空间推理的重要瓶颈。
- 产业价值与评价：对机器人导航、空间问答和场景理解有价值。需要进一步检验遮挡、动态物体和单目尺度歧义。
- 证据：摘要级分析。

## 二、代码仓库核验

本轮实际读取了以下六个作者仓库的 README：

| 仓库 | 核验观察 |
|---|---|
| [Multivac-RSI](https://github.com/biuboomc/Multivac-RSI) | README 有论文、项目页、MIT 许可、Python 3.10+ 与扩展信息 |
| [WorldVerse](https://github.com/YuxueYang1204/WorldVerse) | README 有论文、项目页、模型与演示入口 |
| [awesome-org-agi](https://github.com/NoetixAI/awesome-org-agi) | README 定位为论文索引与阅读指南，不等同完整算法实现 |
| [PixRenderer](https://github.com/Enderfga/PixRenderer) | README 说明模型、权重、数据、训练代码与 demo 入口 |
| [LLaVA-OneVision-2.5](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5) | README 提供代码、模型、数据和部署生态链接 |
| [MoRA-World](https://github.com/morphi-ai/MoRA-World) | README 提供模型适配器、推理与训练文档 |

其余带 GitHub 链接的论文仓库本轮未完成 README 实际读取；没有把链接存在等同于代码已审查。没有运行训练、推理或独立复现实验。

## 三、今日研究热点与产业趋势

### 1. Agent 由提示词编排转向可进化的运行系统
Multivac-RSI、RSI-Galaxy、Organizational AGI 和 State in Plain Words 共同表明：代理的持续能力取决于组织结构、交接协议、记忆和执行治理。产业落地需要把结构化状态、证据引用、角色权限和审计日志作为一等组件。

### 2. 世界模型由视觉逼真转向动作一致与可重复
WorldVerse 关注跨视角和重访一致性；MoRA-World 关注机器人训练与模拟迁移；DreamTamer 直接针对相同动作不同 seed 得到不同交互结果的问题；WAM-vs-VLA 则提供受控的视频监督比较。未来评测不能只看帧质量，还应测量动作遵循、最差样本、跨路线记忆和真实机器人成功率。

### 3. 实时多模态系统开始重构数据通路
LLaVA-OneVision-2.5 利用 codec tokenization 选择信息密集区域；PixRenderer 去掉推理期 VAE；Omni-Agent 用文件感知算子覆盖开放模态。共同目标是减少无效输入和解码延迟，同时不丢失任务相关证据。

### 4. 训练后能力保持和模型合并更加精细
ReSink 处理混合模型的缓存边界；NPO 关注异步 RLVR 中的通用能力遗忘；DESA 与 CalibFlow 处理专家更新能量和校准信号。模型优化开始从“平均指标变好”转向“能力结构是否被保留”。

### 5. 专业工作评测强调完整交付
CADFlow 显示几何构建与专业工程交付之间存在明显差距；WEDex 显示偶发成功与重复稳定成功差异巨大。企业评测应引入完整流程、硬约束、重复试验和专家审查。

## 四、值得持续跟踪的研究问题

1. Agent handoff 能否用结构化证据状态替代自由文本摘要，同时保留可读性？
2. 世界模型的 worst-case action fidelity 能否成为机器人训练前的准入指标？
3. 实时视频代理在持续输入、打断、延迟和记忆提交之间如何分配计算？
4. RLVR 专家合并是否能在更大专家池和跨架构底模中保持优势？
5. 专业工作代理能否从 benchmark 得分进一步走向可审计的真实交付验收？

## 五、质量与证据边界

- 官方日期接口返回 23 条，分页结束；第三方归档显示 30 条动态记录，二者统计口径不同。
- 23 篇均完成摘要级九维整理；本轮取得 ReSink、Multivac-RSI、WorldVerse 三篇全文，已读取全文开头与方法相关内容，但没有宣称三篇均逐页精读完毕。
- 6 个作者仓库 README 已实际读取；其余仓库未完成 README 核验。
- 所有性能数字均为论文作者报告值；没有独立训练、运行代码或复现实验。
- 摘要未提供的实验细节和数字均明确标为未提供，未自行补齐。

## 总结

2026 年 12 月 25 日最值得关注的信号是：AI 系统研究正在围绕“长期一致性”重新组织。代理需要保留事实状态，世界模型需要忠实反映动作后果，多模态系统需要在实时输入下维持记忆，模型训练则需要在提升任务能力时避免破坏已有知识。下一阶段的产业优势，很可能来自这些系统工程能力，而非单一模型分数的提升。
