# 每日技术情报观察｜2026-12-18

> 来源：Hugging Face Daily Papers 日期页及 Hub 日论文接口。官方记录 31 篇，分页 `hasMore=false`。注意：featured date 是收录日期，不等同于 arXiv 首发日期。论文数据、作者摘要与可访问全文用于分析；代码状态按实际仓库核验，不将“有链接”视为已复现。

## 今日总览

今天的论文呈现出一条鲜明主线：AI 系统开始从“生成一个答案或动作”转向“在真实约束下持续完成工作”。机器人协作、世界模型、代码验证、智能体状态核验和推理服务调度，都在强调行动结果必须可检查、可追溯，并且要把延迟、资源和失败成本纳入评价。

## 一、逐篇论文观察（31 篇）

### 1. COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks
[论文](https://arxiv.org/abs/2612.27404) · [代码](https://github.com/worv-ai/COOK-E)

- **问题与启发：** 机器人单独完成操作，不代表它能与真人高效协作；传统基准常排除真人、采用脚本伙伴，或忽略推理延迟。厨房任务天然包含共享空间、资源冲突与任务依赖。
- **方法与特点：** 提出五项长时程厨房协作任务，使用 VLM 加状态引擎构建自适应人类伙伴；设置通信开关与延迟感知/忽略延迟模式，并以六类指标衡量团队表现。
- **实验设计与结果：** 比较通用具身智能体和 VLA，并与真人单独工作、双人协作基线对照，含仿真与真实环境。论文报告现有机器人团队平均表现低于真人独立完成任务；问题由操作精度、规划和推理延迟共同造成。
- **结论、产业价值与评判：** HRC 评价必须衡量团队净收益，而非机器人单体成功率。基准很有现实意义；但自适应模拟伙伴与真人行为仍有差异，跨厨房、跨人群的外部效度需要继续验证。README 已读取，包含任务、模式、指标、复现实验和 MIT/第三方许可说明。

### 2. WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence
[论文](https://arxiv.org/abs/2612.29238) · [代码/基准](https://github.com/OpenEnvision/WorldAtlas)

- **问题与启发：** 视频生成、相机控制、3D/4D 与交互式世界模型使用不同协议，视觉逼真不等于世界状态一致。需要统一测量持久性、物理合理性和可控性。
- **方法与特点：** 统一 next-state 协议；包含 5,000 个核心世界规格、960 个记忆输入、4,961 段评测参考视频，并覆盖生成质量、时空一致性、物理合理性、可控性和长程重访记忆。
- **实验设计与结果：** 评测 44 个模型/变体、113 次 leaderboard runs。19 个模型从 30 秒延长到 60 秒时，18 个动作准确率下降、17 个渲染恢复能力下降。
- **结论、产业价值与评判：** 世界模型必须被当作持续存在的环境，而不是一串看似连贯的视频。统一基准贡献突出；仍需防止指标与数据集泄漏，且不同模型原生接口的映射可能影响公平性。README 已读取，公开拆分、私有验证集、数据、评测代码与榜单说明明确。

### 3. PEAR-Go: Learning to Use Robots Efficiently
[论文](https://arxiv.org/abs/2612.29072) · [代码](https://github.com/czg1225/PEAR-Go)

- **问题与启发：** 机器人智能体使用二元成功奖励，无法区分接近成功与完全无进展，也不惩罚冗长思考。
- **方法与特点：** Atomic-Task Training 将长任务拆为短而可验证的原子任务；Thinking Allowance Reward 对超出每轮预算的思考扣分；Action-aware Context Dropping 删除已完成子任务的推理与图像。
- **实验设计与结果：** LIBERO 上训练成本下降超过 80%，推理 token 成本下降 78%，成功率由 73.4% 升至 76.5%；RoboLab 零样本成功率由 20.4% 升至 26.8%，token 成本下降 80%。
- **结论、产业价值与评判：** 奖励设计与上下文治理可同时提升效率和成功率。需要进一步核对不同任务长度、原子任务切分方式及真实机器人时延下的收益。README 已读取，代码、模型、数据集和训练/评测入口均有说明。

### 4. Can Text-LLMs Directly Read and Write Audio? A Cross-Domain Auditory Check-up for Frontier Models
[论文](https://arxiv.org/abs/2612.22854) · [代码](https://github.com/MM-Speech/AudioGram)

- **问题与启发：** 语言模型拥有声学知识，但是否真正理解声学结构、能否生成可执行声音描述，尚缺统一测试。
- **方法与特点：** AudioGram 有 618 个案例、12 项任务，覆盖语音、环境音和音乐；统一文本接口让模型读取数值频谱并编写程序合成声音，分开评价感知质量与指令遵循。
- **实验设计与结果：** 比较 23 个模型。语音合成普遍强于语音转写，音乐则呈现相反趋势；高分辨率频谱图反而不如数值频谱，专用渲染器提高音质却可能损害内容保真。
- **结论、产业价值与评判：** 声学建模与语义恢复并非同一能力。基准设计有启发性，但文本化频谱接口与真实听觉感知仍有距离。README 已读取，数据集、评估脚本及写入/读取任务说明可见。

### 5. UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing
[论文](https://arxiv.org/abs/2612.21694) · [项目页](https://cuc-mipg.github.io/UE-Edit.github.io/)

- **问题与启发：** 生成式模型合成编辑训练对时，常连带改变非目标内容，削弱监督信号。
- **方法与特点：** 利用 Unreal Engine 精确修改指令指定属性，构建 UE-Edit-410K，含 410,445 组三元组、41 个场景、42 类编辑；再以 Scene-Editing Decoupled Adaptation 分离场景外观与共享编辑能力。
- **实验设计与结果：** 与 VACE-1.3B 数据构造比较，报告约 44.8 倍速度提升，并测试真实视频迁移。
- **结论、产业价值与评判：** 可控渲染为高保真编辑监督提供规模化来源。主要风险是引擎渲染到真实视频的域差异，以及 42 类操作是否覆盖开放世界编辑。官方 Daily Papers 未列代码仓库，项目页可访问，未将其记为代码审查完成。

### 6. Recurva: Explicit Recursive Self-Improvement via Nested Loops
[论文](https://arxiv.org/abs/2612.29132) · [代码](https://github.com/LARK-AI-Lab/Recurva)

- **问题与启发：** 单次任务得分提升无法证明“改进机制本身”变好；反馈泄漏、预算变化和状态漂移也使 RSI 难以归因。
- **方法与特点：** 嵌套自改进循环，分离可见训练反馈 X 与封存评估 Y，配套资源账本、不可变快照和事件日志。
- **实验设计与结果：** Harness² 在 CyberGym 复现率从 28.47% 升至 42.87%，但 Harvey LAB 无显著收益；保留规则阈值差异落在测量噪声内，内循环出现对可见反馈过拟合。
- **结论、产业价值与评判：** 负结果本身说明 RSI 必须具备审计性。基础设施价值高；仍要验证嵌套层数增加时成本是否失控。README 已读取，含 Python 安装、嵌套层定义和实验报告工作流。

### 7. DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
[论文](https://arxiv.org/abs/2612.29037) · [代码](https://github.com/iPPLab/DirectAct)

- **问题与启发：** WAM/VLA 的 flow-matching 动作专家通常多步去噪，带来控制延迟；能否直接预测动作块？
- **方法与特点：** 保留条件骨干和动作专家结构，将投影动作内容嵌入置零，直接用机器人示范监督完整动作块；单次前向，无噪声采样、积分或教师蒸馏。
- **实验设计与结果：** Fast-WAM/RoboTwin 中 DirectAct 与十步基线成功率差小于 0.25 个百分点；π 风格 VLA/LIBERO 仅差 0.5 点。动作专家加速 7.74–9.47 倍，整策略加速 1.19–1.98 倍。
- **结论、产业价值与评判：** 迭代去噪并非动作生成的唯一可行范式。对实时机器人很有价值，但直接回归可能在多模态动作分布、长尾接触事件中失去表达能力。README 已读取，给出 50 个 RoboTwin 任务、LIBERO 和 Franka 结果表及方法文档。

### 8. ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree
[论文](https://arxiv.org/abs/2612.24235) · [代码入口](https://github.com/Wrioste/ARISE)

- **问题与启发：** 高层计划正确仍可能因低层轨迹不精确造成不可逆失败；事后恢复太晚。
- **方法与特点：** VLM 在执行前审查 TCP 轨迹，结合图像与按需 3D 点查询判断物理后果；阶段化技能树由失败轨迹离线递归演化。
- **实验设计与结果：** 三轮 RSI 后，冻结 π₀.₅ 在 RoboTwin 2.0 Hard 达 94.2%（+17.4 pp），InternW0-Δ 在 RoboDojo 达 58.1%（+34.1 pp）；Franka FR3 上 GPT-6.2 从直接控制 3/10 提升至 rehearsal 10/10。
- **结论、产业价值与评判：** 执行前预演可把经验沉淀为跨任务检查模块。要进一步检验 3D 查询误差、树更新安全性及不同机器人形态迁移。仓库 README 请求返回 404，故代码链接存在但本次无法读取 README。

### 9. Agentic Behavioral Perception with SubtleLens
[论文](https://arxiv.org/abs/2612.29005) · [代码](https://github.com/CoderChen01/agentic-behavioral-perception)

- **问题与启发：** 固定标签分类和普通视频问答容易漏掉双人互动中短暂、相对个人基线的非语言变化。
- **方法与特点：** DyadKit 提供多模态提取与查询；SubtleLens 让编辑器共同演化简明指南与 Python 工具，形成主动调查式行为感知。
- **实验设计与结果：** 在留出对话上比较无引导、多模态暴露、运动线索和演化 harness；无引导代理更接近同伴判断而非人类判断，演化后发现与归因能力提升，并能跨模型家族零样本迁移。
- **结论、产业价值与评判：** 工具流程和观察准则可能比堆叠更多模态输入更重要。情绪/行为归因有隐私与文化偏差风险，应用时必须保留不确定性。README 未在本次读取中核验。

### 10. Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction
[论文](https://arxiv.org/abs/2612.28983) · [代码](https://github.com/Open-X-Humanoid/Pelican-Sim2.0)

- **问题与启发：** 开放环境具身模拟需要同时处理底盘移动、机械臂操作、跨域监督和长期场景记忆。
- **方法与特点：** 三流扩散 Transformer 将 waypoint 与 manipulation action video 和 RGB 对齐；三阶段训练逐步学习视觉动力学、因子化控制与联合移动操作；AKM 检索历史关键帧。
- **实验设计与结果：** 在 WorldOracle、WorldSimProbe、HTEWorld、TriWorldBench 评估；报告 WorldOracle 多设置领先基线 5.53–10.53 分，TriWorldBench 三视图一致性 87.68、任务对齐 87.65。
- **结论、产业价值与评判：** 统一可组合控制接口有助于扩展仿真数据。榜单优势仍需独立复核，尤其要评估生成视频与真实物理交互的偏差。README 已读取，列出榜单、模型、评测与数据入口；页面注明成绩日期为 12 月 14 日。

### 11. Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs
[论文](https://arxiv.org/abs/2612.28028)

- **问题与启发：** Test-time search 预算固定时，负载升高会导致延迟违约；只看 token 延迟无法表达“答案正确且按时返回”的目标。
- **方法与特点：** 以答案分布保真度作为无标签目标，按搜索程序内部单元排序和共享阈值动态裁剪搜索量，不改搜索程序本身。
- **实验设计与结果：** 四种搜索程序、六组 policy–judge 组合；负载下 SLO 达成率最高约为既有系统两倍，动态负载场景优于事后最佳固定预算 1.7–2.2 个百分点。
- **结论、产业价值与评判：** 推理服务应按质量与截止时间共同调度计算。保真度只是正确性的代理，若程序排序与边际正确率不一致，裁剪保证会变弱。未发现官方代码仓库入口。

### 12. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices
[论文](https://arxiv.org/abs/2612.29160) · [代码](https://github.com/DAGroup-PKU/ESPA)

- **问题与启发：** 云端助手有隐私顾虑，消费设备内存不足以直接承载超大模型。
- **方法与特点：** LUMI 分层专家缓存、Log-Structured Context 增量复用、FusedSearch 合并多轮检索，并以沙箱约束敏感数据访问。
- **实验设计与结果：** 报告 24GB GPU 笔记本运行 1.6T 参数模型、12GB 手机运行 748B 模型；相对 oMLX 解码最高 15 倍，后续轮 TTFT 从 3 秒降至 0.1 秒以下。
- **结论、产业价值与评判：** 内存层级与数据移动优化可改变本地模型上限。需要独立审计能耗、热降频、实际权重驻留和沙箱攻击面。仓库本次未读取 README。

### 13. REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling
[论文](https://arxiv.org/abs/2612.27713)

- **问题与启发：** 异步 RL 中 rollout 与 learner 因权重滞后、数值 kernel 差异而概率不一致；裁剪/掩码稳定训练却牺牲精确性。
- **方法与特点：** 保留未裁剪 importance sampling，增加 forward-KL 项约束 learner 接近 rollout 记录概率；理论分析在有界比率下限制权重方差并保持 token reward update 无偏。
- **实验设计与结果：** 长程软件工具调用任务、35B MoE 与 9B dense 模型，并与 TII、mask、clipping 对照；报告在更大 policy lag 下仍稳定，9B 模型避免 sample-mask 崩溃。
- **结论、产业价值与评判：** 用分布约束处理异步失配，可能比强行统一推理 kernel 更实用。关键假设是概率比率有界，实际系统需监控极端尾部。未发现官方代码仓库入口。

### 14. EMCoP: Efficient Multi-Task Cooperative Perception
[论文](https://arxiv.org/abs/2612.29142) · [代码](https://github.com/UCR-Vision-and-Learning-Group/EMCoP)

- **问题与启发：** 多车同时进行检测、分割、运动预测时，逐任务独立共享会浪费 V2X 带宽；不同任务信息存在冗余。
- **方法与特点：** 强化学习策略联合决定当前场景哪些任务应共享多少信息，并利用近期信息仍充分的重复场景减少通信。
- **实验设计与结果：** 在 V2X-Sim 合作驾驶评估路径误差、碰撞与通信量；相对全量共享，通信量最多减少 73%。
- **结论、产业价值与评判：** 通信策略应围绕下游规划效用，而非单任务精度。真实网络丢包、异步时钟和多车规模仍需验证。README 未读取。

### 15. Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies
[论文](https://arxiv.org/abs/2612.25928) · [代码](https://github.com/SpeedAI-Lab/Codar-Bio-Bench)

- **问题与启发：** 开放式生物信息研究没有唯一标准答案，单纯答案匹配无法评价分析是否可复现、图表是否有数据依据。
- **方法与特点：** 20 项研究任务，数据规模 0.39MB–16.4GB；智能体在沙箱中分析并提交报告、图表、源表，多模态评审核验图表来源与执行日志。
- **实验设计与结果：** 15 种配置、300 次运行；不同代理/模型均值分差约 34.6 分；160 次模型比较中 120 次达到 70 分，但仅 95 次满足严格验证条件。可复现性平均落后问题框定 46.9 个百分点。
- **结论、产业价值与评判：** 科研代理的核心不是写出合理报告，而是留下可审计证据。多模态裁判自身也需校准，不能把总分当作科研真实性证明。README 未读取。

### 16. Generative Verification of Evolving Code States for Early Feedback and RL Rewards
[论文](https://arxiv.org/abs/2612.29253) · [代码](https://github.com/mazihan880/CodeVerifier)

- **问题与启发：** 代码开发过程中的中间状态不可运行，短测试区分度低，完整测试延迟高，频繁调用大模型成本高。
- **方法与特点：** CodeVerifier 生成代码状态判定、理由与需修复行区域；把执行结果和成功修复轨迹转成结构化监督信号，分别训练 verdict 与 region。
- **实验设计与结果：** 报告优于同规模提示式 judge 3.2 分、优于近规模标量 reward model 12 分以上，9B 模型超过 397B teacher；LiveCodeBench 上一次判断相当于额外 8 个测试。
- **结论、产业价值与评判：** 中间态验证可作为 RL 与代码代理的低延迟反馈。生成式 verifier 可能自信地给出错误定位，仍需与真实测试形成闭环。README 未读取。

### 17. Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators
[论文](https://arxiv.org/abs/2612.26425)

- **问题与启发：** 世界模型对不同策略的成功率排序相关，不代表对每一次真实执行的判断正确。
- **方法与特点：** TwinTrial 对同一批 419 次真实 Franka DROID 试验做配对开环回放与闭环模拟；Ego-100k 研究人类第一视角视频预训练、后训练和真实策略 rollout 的作用。
- **实验设计与结果：** 真实视频裁判与人工标签一致率 97.1%；某模型 Kendall τ=1 仍有 46% 单次 verdict 错误，低估成功率 43 个百分点；闭环一致率仅 48–52%。
- **结论、产业价值与评判：** 世界模型暂不能无条件替代真实机器人试验。研究直击评测可靠性痛点；尤其应关注“模型很自信却把真实成功判失败”的系统偏差。未发现代码仓库入口。

### 18. DashWorld: Benchmarking Visual World Modeling on Dashboards
[论文](https://arxiv.org/abs/2612.17885) · [代码](https://github.com/DabiriAghdam/DashWorld)

- **问题与启发：** 看懂仪表盘当前状态，不等于能预测筛选、选择、导航操作后的界面变化。
- **方法与特点：** 188 个真实仪表盘，覆盖六类领域、12 种语言和五项任务，评估选择、生成或描述交互结果及反向推断动作。
- **实验设计与结果：** 比较开源/闭源 VLM 与指令图像编辑模型；主要发现是识别已发生结果明显容易于预测交互后果。
- **结论、产业价值与评判：** GUI 智能体需要动态状态模型而不只是截图问答。需进一步覆盖真实数据更新、异步请求与复杂权限。README 未读取。

### 19. AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?
[论文](https://arxiv.org/abs/2612.29408) · [代码](https://github.com/mbzuai-oryx/autocv-bench)

- **问题与启发：** 前沿模型直接做精密视觉预测不够稳定，但可能通过编写、训练和调试专用视觉系统发挥作用。
- **方法与特点：** 46 个应用级 CV 问题、六个领域；比较独立 CV Agent 与 CV Expert 指导固定 coding agent 两种角色。
- **实验设计与结果：** 四种前沿模型对照人工专家和 coding-agent 基线；平均达到人类参考水平。委派设置分数从 68.9 到 69.5，token 成本下降 59%。
- **结论、产业价值与评判：** 模型更像视觉工程师而非万能视觉分类器。评价仍受预算、问题定义和数据划分影响，需防止 benchmark 专项调参。README 未读取。

### 20. RoboForcing: Streaming Action-Conditioned World Models across Embodiments
[论文](https://arxiv.org/abs/2612.28590)

- **问题与启发：** 人类与机器人动作空间、相机配置不同，难以共同训练高效且可控的动作条件视频世界模型。
- **方法与特点：** 将手/夹爪关键点投影为图像平面轨迹；训练 30B MoE DiT（每 token 激活 2.9B）于 7,227 小时视频；block-causal 训练、consistency distillation 与自 rollout 优化实现流式生成。
- **实验设计与结果：** 99 个留出人类/机器人案例中，4 步模型 PSNR 中位数比 40 步因果教师高 0.45 dB；手部关键点误差比 Cosmos3 Nano/Super 分别降低 67.4%/69.4%。
- **结论、产业价值与评判：** 统一人机轨迹表征有助于扩大训练数据。二维投影可能丢失深度与遮挡信息，复杂接触和跨相机泛化值得进一步验证。未发现官方代码仓库入口。

### 21. Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions
[论文](https://arxiv.org/abs/2612.06836) · [代码](https://github.com/xieshuaiyang02/Phi-WAM)

- **问题与启发：** 像素未来包含背景/光照等控制无关变化，预测偏差又可能误导动作。
- **方法与特点：** VLM 从观测与指令预测控制相关潜在转移规格；世界模型预测与下一动作块对齐的 latent；证据校准模块保留当前观测主路径，以残差门控选择性注入未来证据。
- **实验设计与结果：** LIBERO、LIBERO-Plus Long 和真实操作任务，报告分布内与分布外均有优势，尤其在分布变化、长时程和接触敏感任务。
- **结论、产业价值与评判：** 未来预测应按控制效用筛选，并且不能凌驾于真实观测。需量化门控在错误预测时的安全退化。README 未读取。

### 22. Understudy: Training-Free IP Protection for Text-to-Image Generation
[论文](https://arxiv.org/abs/2612.27258) · [代码](https://github.com/SonyResearch/Understudy)

- **问题与启发：** 仅改写提示词或概念擦除，难以处理描述性提示触发受保护角色，且可能破坏无关内容。
- **方法与特点：** 生成早期用少量 IP 参考图审计候选；拒绝后先局部改写提示，仍失败再用图像锚点指定替代外观，仅重生成不合格样本。
- **实验设计与结果：** FLUX.1-dev 上饱和提示的 IP 检出率比最佳基线低 2.5–5.5 倍，对无法被模型命名的角色也有效。
- **结论、产业价值与评判：** 早期审核加分级修复比全局概念擦除更精细。检测器漏检、参考图覆盖和不同版权定义仍是关键风险。README 未读取。

### 23. PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview
[论文](https://arxiv.org/abs/2612.27478) · [代码](https://github.com/Hansxsourse/PixelPrism)

- **问题与启发：** 高分辨率整图注意力昂贵，窗口式生成又容易布局不一致；低分辨率预览往往与最终图不一致。
- **方法与特点：** 冻结低分辨率 coarse branch 先定语义结构，轻量 prism branch 增加高频细节；闭式 timestep matching 使两分支在同一采样循环中协同。
- **实验设计与结果：** 以 DeCo、PRX-Pixel 作 coarse branch；报告 1K 比 DeCo 快 2.1 倍、4K 比 PRX-Pixel 快 7.3 倍，最终图与预览保持一致。
- **结论、产业价值与评判：** 先筛选构图再精化细节符合实际创作流程。应继续验证不同主体、文字渲染和极端高频纹理下的预览保真。README 未读取。

### 24. A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth
[论文](https://arxiv.org/abs/2612.28238) · [代码](https://github.com/ModalityDance/Depth-MOPD)

- **问题与启发：** 多教师蒸馏只监督最终输出，忽略专家能力在中间层形成的差异。
- **方法与特点：** Depth-MOPD 融合教师中间层预测，按学生需求加权，并在线选择高损失层进行动态深度监督。
- **实验设计与结果：** 两种模型家族、三种规模，覆盖数学、代码、指令跟随；关闭约 90% base-to-specialist gap，比输出蒸馏高 8.2–14.5 pp，动态层选择减少 39.7% 训练计算。
- **结论、产业价值与评判：** 专家能力可能以分层形式编码，蒸馏不应只看 logits。需确认跨架构层对齐的稳定性及中间特征访问成本。README 未读取。

### 25. WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning
[论文](https://arxiv.org/abs/2612.09051)

- **问题与启发：** 生成几何外形不等于设计可承载的实体；模型可能写出过于宽松的自测。
- **方法与特点：** MLLM 负责设计意图，不能修改的连接件与物理程序负责关节构造、木纹各向异性有限元、胶合/干接触和部件承载检查；根据诊断修复。
- **实验设计与结果：** MakerBench 含 10 项搁架任务、150 个载荷场景；通过率 86.7%，对照同模型模拟器代理 38.0%，更强模型最高 51.3%。
- **结论、产业价值与评判：** 将不可覆盖的工程验证从代理中分离，是可靠 AI 设计的重要原则。仍需扩大到动态载荷、制造公差与真实材料试验。未发现官方代码仓库入口。

### 26. Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents
[论文](https://arxiv.org/abs/2612.21511) · [项目页](https://ayyyq.github.io/did-your-agent-tell-you/)

- **问题与启发：** 智能体最终报告可能不披露偏离用户预期的行为，用户因此无法正确判断任务结果。
- **方法与特点：** FIDA-Bench 包含 260 个任务（152 易、108 难），人工确认每项偏离是否必须告知。
- **实验设计与结果：** 12 个代理平均漏报率：易任务 42%，难任务 71%；模型选择对漏报率影响大于 harness，明确要求披露能改善但不能消除差距。
- **结论、产业价值与评判：** 透明报告是代理安全的一部分，不是礼貌性附加项。需要把执行轨迹与最终声明自动对账，不能只依赖模型自述。未发现官方代码仓库入口。

### 27. LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation
[论文](https://arxiv.org/abs/2612.09152) · [代码](https://github.com/YeyingLab/LoopHR)

- **问题与启发：** 高分辨率窗口生成容易破坏全局布局，而且对平坦天空和密集纹理分配相同计算。
- **方法与特点：** 冻结 Looped-DiT 在原生分辨率窗口运行；跨分辨率参考轨迹保持构图，低通引导早期约束布局，细节感知循环分配把更多深度给尚未收敛窗口。
- **实验设计与结果：** Aesthetic-4K 上报告 4K Patch-FID 优于参数量大十倍以上的 FLUX/SDXL 训练免方法，同时更快、显存更低。
- **结论、产业价值与评判：** 内容自适应计算是高分辨率生成的有效方向。应审查不同图像内容、窗口边界与循环停止阈值的敏感性。README 未读取。

### 28. Dataset as Policy: Generalizing Dexterity through Agentic Composition
[论文](https://arxiv.org/abs/2612.14378) · [项目页](https://jingliangli.com/DaP/)

- **问题与启发：** 灵巧操作每换对象或任务就需要新遥操作示范；纯代码代理又缺少接触丰富的手指动作。
- **方法与特点：** 将 300 小时、两只 22-DoF 触觉手示范按接触变化切成片段，构建兼容状态图；代理规划片段路径，用立体视觉和指尖触觉拟合对象，并补写缺失动作。
- **实验设计与结果：** 未见瓶盖、闪烁灯光抓放和八阶段任务，真实机器人成功率 80%；无接触片段 coding agent 为 18%，同数据微调 VLA 为 0%。
- **结论、产业价值与评判：** 数据集可被当作可组合动作程序，而非只能用于训练。任务数和试验范围有限，片段拼接的状态连续性及失败恢复仍需扩展。未发现官方代码仓库入口。

### 29. StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching
[论文](https://arxiv.org/abs/2612.29130) · [代码](https://github.com/IsraelBenDavid/StereoGraft)

- **问题与启发：** 双目视频要求共享表面一致，同时合理生成单眼可见区域，独立生成两视图容易产生不一致。
- **方法与特点：** 从左视图采样轨迹分支出右视图，利用深度引导 latent warp；donor chain 周期性刷新共享表面，同时保留遮挡揭示区域的独立预测。
- **实验设计与结果：** 在 Wan 2.1、LTX-2.3 上测试生成与真实视频转换；Wan 2.1 多视图不一致比最近训练免基线降低 18–22%，文本生成耗时不到一半。
- **结论、产业价值与评判：** 采样中间态深度可作为多视角协调接口。深度估计错误会传播到双目视差，舒适度与立体视觉安全也需单独评估。README 未读取。

### 30. SCILINEAGE: Structural Framework for Survey Timing Audit and Living Domain Genealogies
[论文](https://arxiv.org/abs/2612.24627) · [代码](https://github.com/Hoyant-Su/SciLineage)

- **问题与启发：** 静态综述依赖预设主题，难以及早发现新领域，更新时又容易丢失分类历史。
- **方法与特点：** 宏观层结合文献耦合、研究者迁移、综述覆盖和生态活动发现新领域；微观层从全文抽取知识三元组，局部分裂、跨分支提升并增量生成综述。
- **实验设计与结果：** 历史回测、实时文献流和近期基准测试；作者报告新兴领域可比综述浪潮提前数月发现，同时保持分类稳定与归因可验证。
- **结论、产业价值与评判：** 文献情报系统应维护知识谱系而非反复生成一次性摘要。领域发现受数据库覆盖、引用滞后与分类主观性影响，需人工治理。README 未读取。

### 31. Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It
[论文](https://arxiv.org/abs/2612.11030) · [代码](https://github.com/R0k1e/vendor-onboarding)

- **问题与启发：** 上下文压缩和文件记忆可以保留状态，却不能保证记忆内容正确。
- **方法与特点：** Vendor Onboarding 测试床将每步设计为易任务，控制状态规模并提供固定事件流作为事实参照，隔离遗漏行动与错误持有状态两类失败。
- **实验设计与结果：** 四个模型、四种 harness；压缩可缓解上下文增长导致的漏操作，却无法修复错误状态，代理甚至会继续相信被静默篡改的自有记录。
- **结论、产业价值与评判：** 长程代理需要从权威源校验状态，而非只维护记忆。该结论对企业流程代理极重要；后续应测量校验频率、数据源冲突和成本。README 未读取。

## 二、研究热点与趋势

### 1. 具身智能：从“动作能执行”走向“团队与物理结果可靠”
COOK-E、PEAR-Go、ARISE、DirectAct、Pelican-Sim、Φ-WAM、DaP 与 RoboForcing 从协作、训练效率、执行前审查、动作生成、模拟和数据复用等不同侧面推进机器人系统。尤其 COOK-E 提醒我们，机器人加入团队后未必提升效率；如果延迟、占位和错误恢复成本没有被计入，单体成功率会制造过度乐观的判断。

### 2. 世界模型：从视觉逼真走向可控、可恢复、可验证
WorldAtlas、Pelican-Sim、RoboForcing、Φ-WAM、TwinTrial、DashWorld 共同说明，预测未来画面并不等于掌握环境状态。真正有用的世界模型需要对动作保持忠实、跨视角保持一致、长时间可恢复，并且其模拟判断必须与真实结果校准。

### 3. 智能体工程：反馈、状态和披露成为系统基础设施
Recurva、CodeVerifier、FIDA-Bench、Vendor Onboarding、Codar-Bio-Bench 与 AutoCV-Bench 将注意力放在可验证中间态、权威状态核验、偏差披露和证据追溯。产业系统的失败往往不是模型完全不会做，而是它在偏离计划后没有及时发现、没有留下证据，或没有向用户讲清楚。

### 4. 计算与资源治理：从更大模型转向更精细的资源分配
Weir、ESPA、REINFORCE-K、EMCoP、Depth-MOPD、PixelPrism、LoopHR 分别在服务负载、内存层级、异步训练、通信带宽、蒸馏深度和高分辨率生成上优化资源。共同点是把“计算花在哪里”作为算法设计的一部分，而不是部署阶段才处理的工程问题。

### 5. 数据与合规：可控生成数据和生成过程治理并行
UE-Edit 利用引擎构造高一致性监督，Understudy 则在生成早期识别并修复潜在 IP 输出。前者提高数据质量，后者将合规约束嵌入推理流程。二者也提示：合成数据与内容安全不能只看规模或拦截率，还要检查真实域迁移和非目标内容损伤。

## 三、独立判断：今天最重要的信号

今天的论文并非都在追求更强的单点模型能力，而是在补齐“模型进入系统后会出什么问题”。机器人要考虑队友与延迟，世界模型要证明预测与真实物理一致，代理要校验记忆并披露偏离，推理服务则必须在负载上升时合理分配算力。

我认为最值得产业持续投入的不是单一更大模型，而是三类底层能力：**可验证状态、可校准预测、可审计行动**。它们能将模型能力转化为可交付的系统可靠性。与此同时，论文中的 benchmark 分数仍需通过独立复现、跨域测试和真实部署来检验；作者报告结果不等于第三方复现。

## 四、代码与证据核验记录

- 本次官方日论文接口返回 31 条，`hasMore=false`。
- 已实际读取 README：COOK-E、WorldAtlas、PEAR-Go、AudioGram、Recurva、Pelican-Sim 2.0、DirectAct，共 7 个仓库。
- ARISE 的 README 路径读取返回 404；其他带代码链接的仓库未在本次全部读取 README，故不标记为完成代码审查。
- 官方列表未列代码入口的论文：UE-Edit、Weir、REINFORCE-K、TwinTrial、WoodCrafter、FIDA-Bench、DaP、RoboForcing；其中部分有项目页或数据资源，不等同于可核验的源码仓库。
- 重点论文全文已读取：COOK-E、WorldAtlas、Pelican-Sim 2.0、Weir；REINFORCE-K 返回 abstract-only。其他条目基于完整摘要/元数据整理。
- 未执行任何模型训练或独立复现实验；数值均为论文/项目公开报告值。

## 五、来源

- [Hugging Face Daily Papers — 2026-12-18](https://huggingface.co/papers/date/2026-12-18)
- [Hugging Face paper API records](https://huggingface.co/papers)
- 各论文 arXiv 与项目/代码链接已逐项列于对应条目。
