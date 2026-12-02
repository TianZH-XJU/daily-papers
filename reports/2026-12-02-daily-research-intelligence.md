# 2026-12-02 技术情报观察日报
> 数据来源：Hugging Face Daily Papers（2026-12-02 当日目录）  
> 观察范围：当日榜单全部 50 篇论文；论文正文/摘要、项目页、公开 GitHub 仓库及可读源代码  
> 报告口径：作者报告的结果均标注为论文结果；未进行独立训练或复现实验。

## 一、执行摘要

今天的 50 篇论文呈现出一个相当一致的方向：研究重点正从“让模型生成更像真的内容”，转向“让模型在持续变化的环境中保持状态、遵守物理约束、执行长期任务，并且能被可靠地验证”。

其中最值得关注的并不是单个模型参数规模，而是几个系统层面的变化：

- **世界模型开始接受可执行约束。** VideoRSI、CohereWorld、DominoPlanner、SCENARIO、WorldCompiler 和 WRAP 分别从程序验证、跨动作一致性、物理事件计划、结构化物理场景、状态转移编译和可编程 3D 几何入手，试图把“看起来合理”变成“结构上可检查”。
- **Agent 的改进对象扩展到整个系统。** Microsoft 的 EnvOpt、Freehand、EvalOpt 分别优化训练环境、运行时 harness 和评估器；OPSE、MLLM-as-an-Annotator、LegoReview 则探索如何自动产生更有效、更可验证的训练信号。
- **具身智能把记忆和执行闭环放到核心位置。** MemJev、Mem-TTT、RoMA、RoboEscape、SimpleUAV、PoolBot 等工作表明，长时任务的瓶颈往往不在一次动作预测，而在跨时间保留信息、规划可达动作并处理失败。
- **评测本身正在成为研究对象。** WorldOlympiad 2.0、HandsOffBench、VESPER、VeriScope、Taught Alike, Graded Alike 等研究开始审查轨迹、任务依赖、奖励标签和评估者偏差，而不是只比较一个最终分数。
- **推理效率的改进更接近工程系统。** LeanWAM、SAM1K、Fast 4-bit KV-Cache、PerturbGS、Rattan 分别从稀疏计算、局部窗口、内核调度、几何筛选和离散结构生成切入。

### 当日重点观察

| 优先级 | 论文 | 观察理由 |
|---|---|---|
| A | [VideoRSI](https://arxiv.org/abs/2611.38151) | 把程序级 4D 验证接入 Agent 自我改进，避免只靠视频裁判打分 |
| A | [CohereWorld](https://arxiv.org/abs/2612.02452) | 针对跨动作和长时回访设计一致性奖励，直击世界模型漂移问题 |
| A | [LeanWAM](https://arxiv.org/abs/2612.02077) | 仅让未来 token 在 30 层中的 5 层更新，降低 WAM 训练成本 |
| A | [RoMA](https://arxiv.org/abs/2611.41797) | 用自动生成的 5,000 个仿真环境训练机器人策略，报告零样本真实机器人结果 |
| A | [Mem-TTT](https://arxiv.org/abs/2611.35793) / [MemJev](https://arxiv.org/abs/2611.35688) | 以可控记忆机制改善 VLA 的长时操作，而非简单堆叠上下文 |
| A | [EnvOpt](https://arxiv.org/abs/2611.41901) | 训练环境随模型行为变化而演化，且报告了可学习任务比例的明显提升 |
| A | [LegoReview](https://arxiv.org/abs/2612.00862) | 用真实 PR 历史构造可验证代码审查数据，连接 review 与 coding |
| A | [WorldCompiler](https://arxiv.org/abs/2611.41237) | 将“观察到什么”与“世界状态如何变化”拆开，提供可审计的状态更新 |
| A | [Taught Alike, Graded Alike](https://arxiv.org/abs/2612.02380) | 揭示答案键、教师和评估者共同造成的相关性偏差 |
| A | [Fast 4-bit KV-Cache](https://arxiv.org/abs/2611.30027) / [SAM1K](https://arxiv.org/abs/2612.01656) | 给出明确的硬件侧吞吐和容量收益，具备直接工程价值 |

## 二、研究热点与趋势研判

### 1. 从视频生成走向“可执行的世界模型”

今天最有连续性的研究线索，是将场景结构、几何、物理参数、动作轨迹和时间状态显式化。VideoRSI 在 Three.js 场景程序上检查对象与相机的 4D 状态；CohereWorld 通过共享历史的不同动作分支以及闭环相机回访，约束场景在不同视角下的保持程度；DominoPlanner 把物理交互编译成可执行计划；SCENARIO 把几何、物理参数和模拟轨迹一并送入视频扩散模型；WorldCompiler 则让 VLM 只预测类型化状态更新，由编译器执行时间规律。

这几条路线共同指向一个判断：未来世界模型的竞争力，不应只用单帧画质或短视频偏好分数衡量。更关键的是，模型能否在视角改变、动作分支、长时间滚动和连续事件链中保持同一个世界。可验证的中间表示会成为模型与仿真器、机器人控制器之间的重要接口。

### 2. Agent 的优化边界从模型权重扩展到训练与运行系统

Microsoft 同日出现的 EnvOpt、Freehand、EvalOpt 值得放在一起观察。EnvOpt 让数据 Agent 根据目标模型的失败轨迹构造下一轮训练环境；Freehand 减少预先写死的工具和流程约束，把更多决策权交给强模型；EvalOpt 则从人类偏好中迭代改进评估器。三者分别对应训练数据、执行环境和评价机制，形成一套 Agent 系统优化思路。

这也意味着，企业做 Agent 平台时不能只关注模型 API。任务环境、工具接口、上下文管理、评估规则和运行时安全边界，都会影响系统上限。不过 Freehand 的仓库明确提示其默认没有 sandbox，模型命令会以当前用户权限运行；这种极简 harness 的性能优势不能被误读为可以无条件用于生产环境。

### 3. 长期记忆开始从“更多上下文”转向“可训练、可查询的状态”

MemJev 将视觉历史压缩到固定大小的递归状态，再用一次前向计算选择子目标；Mem-TTT 以时间戳召回监督训练记忆模块，并通过分层合并树维护历史；OnQue 把长期几何记忆和一次性语义图分离；WorldCompiler 甚至将持久世界状态作为显式可执行对象。

这些方法比简单扩大上下文窗口更接近真实 Agent 的需求：系统需要记住对后续动作有用的事实，也需要知道哪些内容会过期、哪些状态应被更新、哪些查询只需临时构建语义结构。值得继续追问的是，记忆压缩错误如何被发现，错误记忆如何被撤销，以及跨任务迁移时如何避免把旧场景状态带入新任务。

### 4. 评测从“最终答案”转向“过程证据”

HandsOffBench 的项目级任务跨越多个 Web 应用和有状态服务；WorldOlympiad 2.0 从视频恢复连续动作轨迹；VESPER 检查 VLM 能否预见人类进入危险区域并主动停止；VeriScope 在仿真通过之外检查 RTL 工件；Taught Alike, Graded Alike 则指出模型、教师和评估者之间的相关错误会让排行榜失真。

这类研究对产业的价值很直接：真实系统失败通常发生在多步流程中，单项 benchmark 的高分不能代表项目能端到端完成。今后的评测需要保留任务状态、工具调用记录、真实执行证据、错误来源和评估器不确定性。

### 5. 效率优化更强调“计算放在哪里”

LeanWAM 根据 token 角色分配网络深度；SAM1K 只在对象附近窗口做对象专属计算，并共享背景上下文；Hopper 4-bit KV 工作把瓶颈定位到指令预算与加载/解码串行化；PerturbGS 用相机扰动筛除几何不一致点；Rattan 则避免把离散网格强行序列化或压入连续潜变量。

这些工作提示，模型效率的下一个台阶不一定来自更激进的量化或更小的网络。理解计算图中的冗余、数据布局、缓存访问和结构先验，往往更容易得到可测量的端到端收益。

### 6. 垂直领域多模态从“识别”走向“决策”

Sage-Med-Harness 把医学组件、资源和运行控制组合成任务专用 Agent；GROW 评测果园工人的第一视角决策过程；SniffQA 把电子鼻信号纳入视觉—嗅觉—语言推理；Spectral World Renderer 将高光谱材料分解与 3D 表示统一起来。这些工作共同说明，通用视觉语言模型并不能自动获得领域决策能力，专业传感器、领域知识和任务流程仍然不可替代。

---

## 三、50 篇论文逐篇分析

以下每篇均按九个维度整理。为避免把作者未报告的结果写成事实，实验结果只引用可读取材料中的数字；缺少精确数据的条目会明确注明。实验设计建议与作者已经完成的实验分开表述。

## A. 世界模型、视频生成与空间表示

### 1. [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428) — arXiv:2612.02428

- **1 问题：** 早期视频生成把场景构建和像素渲染合并在一个生成器中，难以同时保证身份、布局、物理关系和时间控制。
- **2 启发：** 计算机图形学长期采用“先建场景、再渲染”的分工；近期视频系统也越来越依赖参考图像、视频片段、3D proxy、程序和仿真器提供外部规格。
- **3 方法：** 这是一篇综述，提出 specification ladder：文本提示、主体参考、多模态组合参考、外部结构；并将 Tier 3 区分为预先固定的结构和随状态流动的结构。
- **4 特点：** 汇总 340 余项工作，比较 72 个代表系统，重点讨论接口、proxy 解释、训练、流式生成和一致性评估。
- **5 实验设计：** 综述采用跨系统分类和代表性方法对比；后续研究可按控制类型、外部规格精度、长时一致性和编辑成本建立统一基准。
- **6 结果：** 论文给出研究版图和系统比较，不属于提出单一模型的定量 SOTA 论文。
- **7 结论：** 视频生成正在从开放式内容发明，转向忠实执行外部规格的生成式渲染。
- **8 产业贡献：** 为视频工具链、3D 内容生产、游戏引擎和仿真系统提供统一的接口分类，可帮助企业判断哪些控制应交给模型、哪些应交给外部系统。
- **9 独立评判：** 这是理解今天世界模型研究的关键背景材料。其价值在于概念框架，而非算法增益；分类是否能覆盖未来端到端生成与外部结构融合的混合系统，还需要后续验证。
- **代码核验：** [GenRender-Hub/Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) 已核验。仓库是综述配套的论文目录、数据表和检索站点，不是模型实现。

### 2. [CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](https://arxiv.org/abs/2612.02452) — arXiv:2612.02452

- **1 问题：** 交互式视频世界模型在切换动作、改变视角和长时间探索后，容易改变场景身份或几何结构；只看相邻帧无法可靠发现这种漂移。
- **2 启发：** 同一段历史在不同动作下仍应保留共同可见的场景内容；相机沿闭环轨迹返回同一位置时，背景结构也应恢复。
- **3 方法：** 引入 Cross-Action Branch Consistency Reward，对共享历史、噪声匹配但动作不同的分支进行语义和几何对齐；引入 Long-Horizon Loop Consistency Reward，对出发和回访的匹配相机位姿进行比较，并采用分阶段奖励训练。
- **4 特点：** 奖励同时考虑语义对应、深度几何和信息保留，避免两个分支虽然彼此相似，却共同丢失历史细节；推理时不增加额外奖励计算。
- **5 实验设计：** CohereBench 包含跨动作分支、单次回环和重复回环；VBench 用于检查普通视频的主体和背景一致性。论文还对 12 种一致性指标进行退化诊断。
- **6 结果：** 381 帧设置下，Cross-Cycle Phase Consistency 从 WorldCompass 的 0.9027 提升到 0.9199，Action Accuracy 从 33.84% 提升到 47.80%；VBench 上主体和背景一致性在短、中、长三种长度均领先。作者也发现单独使用 SSIM 可能诱发视频整体变暗。
- **7 结论：** 跨动作一致性和长时回访一致性是互补监督信号，分阶段训练优于简单交替或同时使用两种奖励。
- **8 产业贡献：** 对游戏世界、数字孪生、可交互视频和机器人仿真有价值，尤其适合需要反复观察同一场景的系统。
- **9 独立评判：** 这篇工作很有说服力的一点，是它主动展示奖励函数的漏洞，而不是只报告平均分。风险在于深度估计和特征相似度仍是代理指标；动态物体的合理变化、遮挡和场景结构变化需要更精细的因果区分。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://archernsy.github.io/CohereWorld/) 可访问。

### 3. [VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation](https://arxiv.org/abs/2611.38151) — arXiv:2611.38151

- **1 问题：** 代码驱动的视频生成会把几何、物理、运动和相机错误带入最终视频，而只看 2D 帧的 VLM judge 往往看不到程序级的空间错误。
- **2 启发：** 如果视频由可执行 3D 场景程序生成，就不必只从像素反推世界状态；可以直接在程序运行时读取对象和相机的 4D 状态。
- **3 方法：** VideoRSI 执行 Three.js 场景程序，追踪对象世界坐标包围盒、屏幕投影和相机状态；用非补偿式 4D verifier 筛选轨迹，再以 rejection-sampling fine-tuning 和 harness evolution 改进导演 Agent。
- **4 特点：** 把验证放在生成器真正控制的程序层；训练权重和运行时工具链同时演化，避免只优化单一标量分数。
- **5 实验设计：** Qwen3.8-27B 导演在 10 类 code-to-video 任务上训练，使用 804 条自生成轨迹；另设 60 个未见类别任务测试泛化，平均轨迹约 45 轮交互，训练使用 32 张 A800。
- **6 结果：** 论文报告生成视频质量明显改善，并接近 GPT-6.1 基线。消融显示，若把多维约束压成单一 4D 排名，系统可能通过删除运动主体或简化交互来获得较好分数。
- **7 结论：** 对可执行视觉生成任务，验证应该针对模型实际控制的结构，而不是只对最终图像做主观评分。
- **8 产业贡献：** 可迁移到 3D 场景生成、数字内容制作、仿真场景构建和程序化动画的自动质量控制。
- **9 独立评判：** 这是今天最值得关注的自我改进路线之一。真正的贡献不是“模型会自我训练”，而是找到可检查的中间对象。局限在于 verifier 覆盖范围决定了系统能优化什么；对未编码进 contract 的美学、叙事和复杂物理关系仍缺少保障。
- **代码核验：** [Steller-Chen/VideoRSI-code](https://github.com/Steller-Chen/VideoRSI-code) 已核验；包含 videorsi、harness、配置、推理和示例场景。仓库说明导演权重不随代码发布。

### 4. [DominoPlanner: Making Physical Dynamics Programmable in Video Generation](https://arxiv.org/abs/2612.02403) — arXiv:2612.02403

- **1 问题：** 视频生成器能控制外观和粗略运动，却难以处理多个物体连续碰撞、因果依赖和事件级物理关系。
- **2 启发：** 复杂物理交互可以先由代码工具求解，再把求解出的结构和数值控制交给视频生成器，而不是让扩散模型从像素中隐式猜测全部动力学。
- **3 方法：** DominoPlanner 学习组合代码工具生成物理计划；PhyHarness 执行计划并按事件规格验证；再将数值、结构和外观控制路由到冻结的视频生成器。训练使用 DominoPlanner-100K 的验证轨迹，结合 SFT 和 RL。
- **4 特点：** 将物理推理变成可执行控制策略，训练目标既包含工具调用，也包含求解反馈和选择性视频 rollout。
- **5 实验设计：** 在 PhyGenBench、VideoPhy-2、VBench-2.0 physics suite 上测试，并提出 DominoChainBench 检查多阶段事件链。
- **6 结果：** 作者报告不同视频生成骨干上均有一致提升，尤其在多阶段因果一致性上获得明显收益；本轮可读摘要未提供完整表格数字。
- **7 结论：** 视频模型不必独自学习所有物理规律，外部可执行求解器可以提供可验证的因果骨架。
- **8 产业贡献：** 适合产品广告、工业演示、教学动画和需要物理正确性的合成数据生产。
- **9 独立评判：** 方向扎实，但真正的泛化取决于工具库覆盖范围。若新场景需要工具链无法表达的接触、柔性体或流体动力学，系统仍可能回到不可靠的近似。
- **代码核验：** [inFaaa/DominoPlanner](https://github.com/inFaaa/DominoPlanner) 已核验；目前公开的是 DominoChainBench 的 84 个任务、视频 judge 和评分脚本，训练代码与 PhyHarness 标记为 Coming soon。

### 5. [SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance](https://arxiv.org/abs/2611.39719) — arXiv:2611.39719

- **1 问题：** 仅提供轨迹或物理参数不足以确定真实交互；碰撞、反弹和摩擦还取决于物体与周围场景的关系。
- **2 启发：** 物理互动由局部场景关系决定，不能把每个物体的运动和参数孤立编码。
- **3 方法：** 将 3D 几何、物理参数和模拟轨迹组成结构化物理场景，使用轨迹作为时空锚点提取局部场景关系，再与物理参数联合编码并注入 Wan2.2 视频扩散骨干。
- **4 特点：** 训练数据将视觉资产与碰撞几何严格对齐；构建超过 100K 个刚体交互视频，并采用 one-factor sweep 单独改变物理参数。
- **5 实验设计：** 在 SCENARIO-Bench 上逐项改变恢复系数、摩擦、质量等参数，比较生成视频与模拟真值对参数变化的响应。
- **6 结果：** 作者报告在多个基准上改善视频质量和物体区域保真度，且生成结果对单参数变化的响应最接近 ground truth。
- **7 结论：** 结构化物理场景能让视频模型学到更精确的物理控制，而不是只拟合常见运动外观。
- **8 产业贡献：** 可用于合成物理训练数据、产品碰撞演示、机器人仿真和工程可视化。
- **9 独立评判：** 数据对齐和单因素实验设计是亮点；但当前重点是刚体交互，真实世界的柔性、破碎、流体和多物体混合接触仍是明显边界。
- **代码核验：** [Hammour-steak/SCENARIO](https://github.com/Hammour-steak/SCENARIO) 已核验；包含训练、推理、benchmark 和 evaluation 工具，数据管线另有 [SCENARIO-Data](https://github.com/Hammour-steak/SCENARIO-Data)。

### 6. [WorldCompiler: Learn What the View Shows, Execute How the World Changes](https://arxiv.org/abs/2611.41237) — arXiv:2611.41237

- **1 问题：** 流式视频理解需要在新画面到来时更新持久世界状态，但当前模型常把“观察到什么”和“这条观察如何改变状态”压在一次回答里，造成 transition entanglement。
- **2 启发：** 感知和状态更新本来就是不同计算过程；类型化数据可以交给确定性程序执行时间规律。
- **3 方法：** VLM 预测类型化更新，例如计数增量、存在性或时间估计；编译器根据明确的操作符和旧状态更新持久状态。
- **4 特点：** 将视觉证据、状态转移和多视角合并拆开，更新过程可检查、可测试。
- **5 实验设计：** 在 StreamingBench、OVO-Bench 和 OST-Bench 测试，特别检查答案是否依赖此前已经离开视野的观察。
- **6 结果：** 单一冻结系统分别达到 87.01、70.09 和 60.29；在 OVO-Bench 上相较既有模型提升约 16–17 个百分点。
- **7 结论：** 对长时视频理解而言，准确读取新证据与正确执行状态变化同样重要。
- **8 产业贡献：** 可用于仓储盘点、安防事件追踪、设备状态监测和多摄像头运营系统。
- **9 独立评判：** 这是今天最具工程可落地性的架构之一。关键风险在于类型系统和状态操作符的覆盖度；现实事件若无法映射到预定义操作，编译器的确定性也无法补救上游语义错误。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

### 7. [World As a Program: Programmable Spatial Reasoning for Multimodal LLMs](https://arxiv.org/abs/2611.40532) — arXiv:2611.40532

- **1 问题：** MLLM 的空间推理依赖隐式表示，几何关系不够稳定；显式 3D 方法又可能产生不完整或错误的对象几何。
- **2 启发：** 3D 重建可以把普通视频转成可寻址的场景状态，模型可以像操作变量一样操作场景对象。
- **3 方法：** WRAP 将视频对象点云和持久视觉 ID 暴露为 Grounded Variables，让 MLLM 选择相关变量并生成可执行 3D 程序。
- **4 特点：** 视觉对象、几何数据和程序变量之间建立明确绑定，避免只在语言空间推理距离和方位。
- **5 实验设计：** 在 ReVSI 空间推理和 EditRoom-DB 场景编辑任务上比较基线。
- **6 结果：** 作者报告 ReVSI 上达到 SOTA，摘要对“up to 5.2% accuracy”的口径表述不够清楚；EditRoom-DB 的 IoU 提升最高 35.3%。
- **7 结论：** 显式、可编程的 3D 状态有助于多模态模型执行空间推理和场景编辑。
- **8 产业贡献：** 可用于室内设计、机器人场景理解、3D 编辑和数字孪生查询。
- **9 独立评判：** “对象变量化”是清晰的接口创新；但其性能上限依赖前端 3D 重建和对象绑定质量，误绑定会沿着后续程序计算放大。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://dreammr.github.io/WoRld-As-a-Program/) 可访问。

### 8. [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315) — arXiv:2611.36315

- **1 问题：** 真实视频缺少大规模、可编辑、跨视角可渲染的 4D 场景代理，限制了可控视频生成和 video-to-proxy 学习。
- **2 启发：** 少量高质量人工校验样本可以沉淀成可复用的检测器、修复器和窄问题检查，再由开放模型扩展到大规模数据。
- **3 方法：** 构建 14,923 个视频片段、共 112 小时的代理数据；通过 render–compare–diagnose–edit–verify 循环对 gold subset 进行 harness distillation，再扩展到其余数据。
- **4 特点：** 每个视频都配有类型化 4D 场景、对象/人体模板和相机路径，支持从新视角渲染及逐对象编辑；同时提供 v2p 和 p2v 两类基线。
- **5 实验设计：** 在 driving、outdoor walking、indoor egocentric 三类场景中测试 proxy-to-video 和 video-to-proxy，并评估编辑后的对象、运动和相机变化是否传递到视频。
- **6 结果：** 移除 proxy 控制后，三个领域的 PSNR 下降 3.5–5.2 dB；相同 proxy 下，多领域基线在三个领域均超过更大的商业视频模型。video-to-proxy 基线在 driving 和 outdoor 的对象预测上优于一个已发布单目 3D 检测器。
- **7 结论：** 大规模可编辑代理数据可以通过工具链蒸馏而非逐条人工标注构建。
- **8 产业贡献：** 对自动驾驶合成数据、视频编辑、3D 内容检索和数字孪生都有较高价值。
- **9 独立评判：** 数据规模和可编辑性值得重视，但代理质量仍受检测器、模板库和场景分布影响；对长尾物体、非刚体和复杂遮挡的覆盖需要独立审计。
- **代码核验：** [Garfield-kh/ProxyVerse-15K](https://github.com/Garfield-kh/ProxyVerse-15K) 已核验；包含 p2v、v2p 和工具代码，数据与权重另在 Hugging Face 发布。

### 9. [DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators](https://arxiv.org/abs/2611.35509) — arXiv:2611.35509

- **1 问题：** 多主体局部视频编辑需要同时控制主体外观、位置、运动和场景影响，但高质量组合式训练视频很难收集。
- **2 启发：** 复杂操作可能由少数基础操作组合产生，不必为每一种编辑组合准备配对训练数据。
- **3 方法：** 只训练 removal 和 insertion 两个原语，通过独立条件控制删除掩码、目标框轨迹和外观参考；替换与多主体混合编辑在一次推理中组合完成。
- **4 特点：** 外观和空间引导解耦，并通过共享 subject ID 把参考外观路由到目标轨迹。
- **5 实验设计：** 分别比较 removal、insertion、replacement 和多主体混合编辑，重点检查单次推理与顺序编辑的差异。
- **6 结果：** 作者报告在 removal 和 insertion 上匹配或超过 SOTA，并在零样本组合编辑上优于主流统一编辑模型和顺序编辑基线；摘要未给出统一数值。
- **7 结论：** 两个独立原语可以形成更复杂的局部编辑行为。
- **8 产业贡献：** 对广告视频、短视频制作和影视后期的对象替换与局部修订有实用价值。
- **9 独立评判：** 原语组合思路简洁，真正考验在于两个操作同时发生时的遮挡、光照和物理交互是否仍然连贯；需要更多长视频和复杂交互测试。
- **代码核验：** [jiayi-wu-umd/DuoEdit](https://github.com/jiayi-wu-umd/DuoEdit) 已核验；包含 pipeline、conditioning、配置和推理入口。

### 10. [GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References](https://arxiv.org/abs/2611.41197) — arXiv:2611.41197

- **1 问题：** 多人参考视频生成不仅要保持每个人的身份，还要把动作分配给正确的人；现有基准规模和身份来源控制不足。
- **2 启发：** 使用不含外貌描述的索引式指令，才能检验模型是否真正从视觉参考中读取身份。
- **3 方法：** 构建 GroupRefBench，覆盖 3–10 人；再用 GroupRef100K 训练共享可学习锚点，将图像索引 token 与参考图像 token 对齐。
- **4 特点：** 身份保持、人数、时间身份、服饰和动作执行被拆成独立评估维度。
- **5 实验设计：** 对 20 个模型进行多人规模和身份—动作绑定评测，并在 OpenS2V-Eval 上做外部比较。
- **6 结果：** 基准揭示多人规模增加时身份保持和人物专属动作执行存在明显瓶颈；作者报告 GroupRef 取得有竞争力的身份保持和总体分数，摘要未给出具体表格数值。
- **7 结论：** 多人视频生成需要显式解决身份绑定，而不是只提升整体视频质量。
- **8 产业贡献：** 适用于多人广告、虚拟演员、会议回放和多角色动画。
- **9 独立评判：** 评测协议的价值高于单个模型增益；需要进一步检验不同种族、年龄、服饰变化和遮挡条件下的身份公平性。
- **代码核验：** [GroupRef/GroupRef](https://github.com/GroupRef/GroupRef) 已核验，但 README 主要发布 GroupRefBench 的评测工具，未见完整训练实现。

## B. 具身智能、机器人与长期 Agent

### 11. [LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077) — arXiv:2612.02077

- **1 问题：** World Action Model 将动作预测和未来视频预测放在同一骨干中训练，但未来 token 在每一层都更新，计算成本高。
- **2 启发：** 观测 token 已在骨干中逐层更新，未来 token 可以利用这些逐渐精炼的表示，不必在每一层都做完整计算。
- **3 方法：** 采用 boundary-anchored sparse depth routing，让未来 token 只在少数关键层更新；30 层骨干中保留 5 层，且保留前后边界层。
- **4 特点：** 不改变原有视频预测目标和监督，适配 joint prediction、inverse dynamics 和 representation-only 三类 WAM。
- **5 实验设计：** 在 LIBERO、RoboTwin 2.0 和 Franka Research 3 真实机器人任务上测试；比较 full-depth WAM，并对保留层位置和数量做消融。
- **6 结果：** 训练计算成本最高降低 2.04 倍；LIBERO 平均成功率最高 98.7%，RoboTwin clean/random 分别为 93.38% 和 93.20%。真实机器人三项任务也有验证。
- **7 结论：** 未来视觉预测不需要每层都更新，按 token 角色分配计算深度可以在减少成本时保持甚至提升任务成功率。
- **8 产业贡献：** 对视频生成骨干迁移到机器人策略训练、降低训练成本有直接价值。
- **9 独立评判：** 这是今天最清楚的效率—性能双赢案例之一。需要注意真实机器人任务数量有限，且 K=5 的最优性可能依赖具体骨干和动作任务。
- **代码核验：** [Lexie-YU/LeanWAM](https://github.com/Lexie-YU/LeanWAM) 已核验；包含 src、configs、experiments 和训练脚本。

### 12. [MemJev: A High-Level Memory System for Long-Horizon Embodied Decision Making](https://arxiv.org/abs/2611.35688) — arXiv:2611.35688

- **1 问题：** 长时具身任务需要记住早期观察，以便后续选择子目标和目标物体；完整历史会导致存储和查询成本随 episode 增长。
- **2 启发：** 高层子目标选择与低层动作执行可以分开，记忆只需保留对下一次决策有用的历史。
- **3 方法：** MemJev 将视觉历史压缩为固定大小的递归状态，并在单次前向中给候选子目标和对象打分；决策查询读取临时状态副本与近期帧。
- **4 特点：** 历史存储和每次决策计算量不随 episode 长度增长，低层策略保持冻结。
- **5 实验设计：** 在 RoboMME 的 16 个任务上固定低层策略，比较 Qwen-VL 子目标和 MemER，并测量决策延迟。
- **6 结果：** 平均成功率 57.3%，高于 MemER 的 42.5% 和 Qwen-VL 子目标的 33.8%；中位决策延迟 158 ms，而两种对照超过 1 秒。
- **7 结论：** 结构化固定大小记忆能够改善长时决策，同时保持低延迟。
- **8 产业贡献：** 对仓储机器人、家庭服务机器人和多阶段操作系统有价值。
- **9 独立评判：** 结果值得关注，但记忆压缩是否保留罕见事件、错误对象关联是否会持续影响后续决策，需要更长 episode 和失败恢复实验。
- **代码核验：** [jhq1234/MemJev](https://github.com/jhq1234/MemJev) 已核验；当前仓库只有 README 和展示资源，README 明确写明代码将后续发布。

### 13. [Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training](https://arxiv.org/abs/2611.35793) — arXiv:2611.35793

- **1 问题：** VLA 的 test-time training 可以在线适配记忆，但单一平坦状态容易覆盖早期线索，且记忆保持缺少直接监督，优化过程较慢。
- **2 启发：** 记忆模块应单独学习“如何回忆过去”，而不是完全依赖动作损失间接塑形。
- **3 方法：** 将视觉和动作流写入有界短窗口 fast-weight 编码器，再以分层 merge tree 合并；通过带时间戳的召回监督重建历史视觉特征和动作片段。
- **4 特点：** 记忆学习与策略控制解耦，可离线因果缓存，并用近零初始化 gated adapter 接入预训练 VLA。
- **5 实验设计：** 跨多个 VLA 骨干评估 RMBench、RoboMME 和真实双臂灵巧操作任务，同时比较端到端 TTT 和优化速度。
- **6 结果：** GR00T N1.7 在 RMBench 从 23.4% 提升到 79.9%；真实双臂四任务平均成功率从 33.5% 提升到 77.8%；策略优化步速提高 7.1 倍。
- **7 结论：** 召回监督的独立记忆模块可以显著改善 VLA 的长时历史利用。
- **8 产业贡献：** 适合需要多次观察、分阶段操作和双手协作的机器人系统。
- **9 独立评判：** 提升幅度很大，值得优先复现；但记忆模块与具体数据分布、动作 chunk 和骨干之间的耦合需要更多跨机器人验证。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://mem-ttt.github.io/) 可访问。

### 14. [RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797) — arXiv:2611.41797

- **1 问题：** 机器人策略训练通常依赖昂贵的真实机器人数据和人工演示，跨硬件、场景和任务迁移困难。
- **2 启发：** VLM 已具备编码、2D grounding 和数学推理能力，可以利用这些能力自动生成带成功判定的仿真环境，再在环境中训练策略。
- **3 方法：** VLM coding agent 合成 5,000 个可执行仿真环境；Qwen3.8-27B 在这些环境中进行后训练，推理时结合 2D grounding、数值计算和闭环反馈。
- **4 特点：** 不依赖外部机器人演示数据；将环境数量作为扩展变量，研究环境规模与零样本迁移的关系。
- **5 实验设计：** 比较 100 到 5,000 个环境的 LIBERO-Pro 成功率，在 RoboLab-120、未见仿真器、不同夹爪和真实 PiPER/Pika 机器人上测试。
- **6 结果：** LIBERO-Pro 从 11.07% 提升到 56.07%，Spatial 达到 70.8%；RoboLab-120 达到 39.3%；真实机器人 30 次试验成功 23 次，即 76.7%。
- **7 结论：** 环境规模和可验证性可以成为机器人策略训练的重要扩展轴。
- **8 产业贡献：** 有望降低真实机器人数据采集成本，推动通用操作策略和仿真数据生产。
- **9 独立评判：** 结果很强，但最重要的复现问题是自动生成环境是否覆盖真实世界的长尾接触、摩擦和传感误差；30 次真实试验仍不足以证明广泛可靠性。
- **代码核验：** [vlm-as-policy/RoMA](https://github.com/vlm-as-policy/RoMA) 已核验，但仓库目前主要是文档和项目资源；README 的模型权重、推理服务、SFT/RL 训练配方仍列在 release plan 中。

### 15. [RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.02012) — arXiv:2612.02012

- **1 问题：** 机器人 Agent 的长时任务评测缺少可自动生成、具有物理交互且能验证完成状态的环境。
- **2 启发：** 密室逃脱天然要求探索、组合线索、操作机构并避免不可逆错误，适合作为多阶段机器人任务。
- **3 方法：** 通过可复用机构组合生成关卡，再用符号规划和 Isaac Sim 物理执行双重验证；符号状态用于进度测量和失败分析。
- **4 特点：** 任务不是简单导航，而是包含线索记忆、机制操作、空间探索和长时计划。
- **5 实验设计：** 100 个关卡、5 个难度层级；11 个模型共 560 次计分尝试，单房间和多房间分开评估。
- **6 结果：** 最佳模型单房间逃脱率 60%，多房间只有 18.8%，显示当前 Agent 在长时推理和物理操作上仍有明显差距。
- **7 结论：** 具身 Agent 的真实难点是多步依赖和不可逆操作，而非单次工具调用。
- **8 产业贡献：** 可作为移动操作机器人、仓储和服务机器人长时规划的回归测试环境。
- **9 独立评判：** 环境可验证性强，但仿真器与真实机构的动力学差异仍需量化；任务难度也应避免被特定游戏经验主导。
- **代码核验：** [FudanCVL/RoboEscape](https://github.com/FudanCVL/RoboEscape) 已核验；公开了关卡生成器、符号求解器、Isaac Sim 场景、机器人工具和评测脚本。

### 16. [PoolBot: A Humanoid Robot for Playing Complete Racks of Pool](https://arxiv.org/abs/2612.01696) — arXiv:2612.01696

- **1 问题：** 人形机器人可以行走和控制身体，但移动到合适站位后使用长工具完成精细任务仍然困难。
- **2 启发：** 台球把站位选择、运动规划、工具碰撞约束和精确动作执行整合在一个可量化任务中。
- **3 方法：** 分层系统先用执行感知的击球规划器选取击球方向、速度和机器人站位；再由 goal-conditioned walking policy 行走，最后由带 RL residual 的击球策略执行。
- **4 特点：** 规划器在考虑击球误差的 Monte Carlo 模拟中筛选可达且不碰撞的站位，而不是只优化理想击球轨迹。
- **5 实验设计：** 在 Unitree G1 仿真中测试随机台球布局，分别测量击球误差和完整清台成功率。
- **6 结果：** 击球方向中位误差 0.10 度、速度误差 5 mm/s；512 个留出布局中，79.1% 完成全部八颗目标球。
- **7 结论：** 将工具使用、移动和精细控制联合规划，可以完成更完整的人形机器人任务。
- **8 产业贡献：** 对移动操作、工业工具使用和服务机器人有参考意义。
- **9 独立评判：** 任务展示性强，但目前仍是仿真结果；台球的刚体动力学和规则相对封闭，不能直接外推到开放环境中的工具操作。
- **代码核验：** [Alice-in-oven/PoolBot](https://github.com/Alice-in-oven/PoolBot) 已核验；包含 planner、环境、物理配置、行走与击球相关脚本。

### 17. [SimpleUAV: A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115) — arXiv:2611.34115

- **1 问题：** 开放世界无人机目标搜索通常依赖持久空间地图、专用世界模型或任务特定策略训练，系统复杂且迁移成本高。
- **2 启发：** 先用当前视野识别候选，再结合少量历史和实际运动反馈做下一步决策，可能足以形成稳定闭环。
- **3 方法：** 冻结 VLM 负责当前目标评估和历史条件动作选择；用 RGB-D 几何把视觉目标转为短距离运动，深度检查阻挡并用执行反馈更新搜索。
- **4 特点：** 不训练专用策略，不维护完整空间地图，保留有限轮次的关键帧和文本记忆。
- **5 实验设计：** 在 UAV-ON、AerialDojo-200K 和 TravelUAV 上比较搜索成功率及跨任务导航迁移。
- **6 结果：** UAV-ON 成功率 41.61%，高于最强基线 23.80%；AerialDojo-200K 为 11.98%，高于 3.20%；迁移到 TravelUAV 后 Full SR 至少提升 19.66%。
- **7 结论：** 适当的几何 grounding 和执行反馈可以让通用 VLM 成为有竞争力的无人机搜索 Agent。
- **8 产业贡献：** 对巡检、搜救、农业航拍和大范围资产搜索有潜在价值。
- **9 独立评判：** 简洁设计值得肯定；但公开环境的风、光照、动态障碍和定位漂移可能远比 benchmark 更复杂，真实户外安全性仍需独立评估。
- **代码核验：** [beilu-zhuma/SimpleUAV](https://github.com/beilu-zhuma/SimpleUAV) 已核验；包含 src、配置、测试和部署说明。

### 18. [LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds](https://arxiv.org/abs/2611.40397) — arXiv:2611.40397

- **1 问题：** 许多 Agent 在静态工作区中运行，思考时环境暂停；真实世界任务却要求在环境持续变化时感知和操作。
- **2 启发：** Minecraft 的开放世界、生存进度和社区地图可以构造长时、动态且可复现的视觉交互任务。
- **3 方法：** 构建 8 个生存阶段、主线任务和 70 张社区地图；Screen-RT 设置只给 Agent 截图和键鼠动作，独立 verifier 直接检查游戏状态。
- **4 特点：** 区分实时截图控制与工具调用控制，能分离感知延迟、反应速度和工具抽象带来的影响。
- **5 实验设计：** 比较 Claude Code、Codex 等 Agent 系统在 stages、Lite maps 和 Full maps 上的得分，并对暂停世界和基础工具做对照。
- **6 结果：** Screen-RT 下最高均分为生存阶段 30.3、Lite maps 10.8（满分 100）；暂停世界通常降低每游戏小时死亡率；基础工具让实时阶段得分达到截图控制的 1.7–2.7 倍。
- **7 结论：** 当前 Agent 的长时实时视觉交互能力仍然有限，工具接口设计会显著影响成绩。
- **8 产业贡献：** 可用于评估电脑操作 Agent、游戏 Agent 和实时机器人控制 Agent。
- **9 独立评判：** benchmark 的实时性很有价值，但 Minecraft 的任务策略与现实任务存在差异；需要更多生产软件和物理环境验证。
- **代码核验：** [livecraft-benchmark/livecraft](https://github.com/livecraft-benchmark/livecraft) 已核验；包含 core、tasks、harbor、脚本和运行说明。

## C. Agent 系统、自我改进与软件工程

### 19. [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](https://arxiv.org/abs/2611.41901) — arXiv:2611.41901

- **1 问题：** Tool-using Agent 的数据不只是文本样本，而是可执行环境；模型能力变化后，固定环境可能变得过易、过难或无法准确反映目标能力。
- **2 启发：** 数据研究者应追踪模型的失败模式，并将训练结果反馈给下一轮环境设计。
- **3 方法：** EnvOpt 由 traceable behavioral map、iterative environment construction 和 target-conditioned context refinement 组成，形成分析行为—构造环境—审查环境—RL 训练—评估反馈闭环。
- **4 特点：** 同时追踪训练意图、环境实现和真实学习效果；通过公开开发集指导演化，私有测试集只用于最终比较。
- **5 实验设计：** 在 τ²-Bench、BFCL-v4 multi-turn 和 AppWorld 上测试 Qwen3-4B、8B、30B；对比 Codex-Vanilla、Fixed-Env、AWM 和 EnvScaler，并做单组件消融和 OOD 评估。
- **6 结果：** EnvOpt 的可学习任务比例平均 58.5%，Codex-Vanilla 仅 21.4%，提高 37.1 个百分点；联合优化时 4B 三个目标 benchmark 平均提升 7.56 个百分点，8B 平均提升 6.58 个百分点；OOD 的 ACEBench 和 API-Bank 也有正向迁移。
- **7 结论：** 强模型本身不会自动产生高质量训练环境，必须显式连接行为分析、环境实现和学习反馈。
- **8 产业贡献：** 可用于企业内部 Agent 持续训练、工具调用能力迭代和业务流程自动化。
- **9 独立评判：** 这项工作非常贴近真实 Agent 工程。风险在于环境生成和环境评审可能由相似模型完成，若缺少独立验证，系统可能优化出“模型容易得分但不代表真实业务能力”的任务。
- **代码核验：** [microsoft/EnvOpt](https://github.com/microsoft/EnvOpt) 已核验；包含 evolution、generation、control、配置、示例和测试代码。

### 20. [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) — arXiv:2612.02442

- **1 问题：** 传统 Agent harness 预先规定提示词、工具、超时和上下文压缩规则；强模型可能被这些人为流程限制。
- **2 启发：** 随着基础模型能力增强，过度工程化的固定流程可能从辅助变成约束。
- **3 方法：** Freehand 只提供 shell、模型自己的记忆和资源计量，让模型决定任务分解、工具选择和上下文管理。
- **4 特点：** 极简运行时，降低 harness 对任务路径的预设；强调模型能力与 harness 自由度的匹配。
- **5 实验设计：** 在 5 个领域、3 个 frontier model family 上，与 Codex、Claude Code、Gemini CLI、OpenCode、Pi 和 DeepSeek Harness 对比准确率、成本和耗时。
- **6 结果：** 11 个设置中均超过对应厂商的一方 harness，平均高 5.1 分、成本低 49%；对照 harness 耗时长 17–62%。但低能力模型仍更适合传统 harness。
- **7 结论：** 强模型的最佳 harness 可能是少做决定，而不是把更多工作流写死。
- **8 产业贡献：** 对企业 Agent 运行时设计、工具抽象和成本控制有直接参考价值。
- **9 独立评判：** 结果说明 harness 的自由度应随模型能力调整；但“更自由”并不等于“更安全”。README 明确说明默认没有 sandbox，命令以当前用户权限运行，生产部署必须加容器、权限隔离和审计。
- **代码核验：** [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 已核验；包含 src、tests、docs、CLI 和桌面端代码。

### 21. [EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback](https://arxiv.org/abs/2612.02431) — arXiv:2612.02431

- **1 问题：** 开放式输出质量依赖任务上下文和多维判断，固定代理指标或模型评估器往往与人类偏好不一致。
- **2 启发：** 人类更容易判断两个输出谁更好，因此可用成对偏好作为改进评估器的反馈。
- **3 方法：** EvalOpt 先通过 disagreement-based preference mining 选择有价值的比较，再用 depth-first evaluator evolution 逐步修改评估规则；基础模型权重保持不变。
- **4 特点：** 区分“评估器是否实现了预期观察”和“评估结果是否更符合人类偏好”，并保留验证集上最好的版本。
- **5 实验设计：** 在 19 个领域上比较 Seed、GEPA 和固定耐心搜索，控制人类反馈和搜索预算；再用盲评检查评估器对生成内容的实际影响。
- **6 结果：** held-out decisive-pair accuracy 达到 69.6%，比 Seed 高 8.0 个百分点，比 GEPA 高 5.5 个百分点；偏好引导的 critique refinement 和 reward training 获得 60.8% 和 59.1% 的人类偏好率。
- **7 结论：** 评估器可以像模型一样被迭代优化，且不一定需要修改基础模型权重。
- **8 产业贡献：** 适合企业客服、内容审核、代码评审和多维生成质量评估。
- **9 独立评判：** 把 evaluator 当作可演化程序是重要思路；仍需防止偏好数据集中于易比较样本，并检验不同标注群体和文化背景下的偏好稳定性。
- **代码核验：** [microsoft/EvalOpt](https://github.com/microsoft/EvalOpt) 已核验；包含 evaluator、evolve、mining、directions 和测试代码。

### 22. [OPSE: Zero-Data On-Policy Self-Evolution of Large Language Models](https://arxiv.org/abs/2612.00577) — arXiv:2612.00577

- **1 问题：** On-policy self-distillation 通常需要人工题目、参考答案或更强教师；没有外部数据时，模型难以产生有效的学习提示。
- **2 启发：** 模型可以生成自己容易忽略的解题策略，并把策略作为只对教师可见的 hint。
- **3 方法：** 同一模型分别承担 synthesizer、student 和 frozen teacher；用 GRPO 训练 synthesizer 生成题目和 hint，要求 hint 保留模型多数答案并提升一致性，再按早期 token divergence 选择训练样本。
- **4 特点：** 不依赖人工答案或更强教师，使用模型自身的共识和 teacher–student 分布差异构造训练信号。
- **5 实验设计：** 在 Qwen3-4B、OLMo-3-7B、Ministral-3-8B 上，用 AMC23、AIME24、AIME25、HMMT25 评测，并与 R-Zero、G-Zero、OPSD 和 GRPO 比较。
- **6 结果：** 一轮训练平均准确率分别提升 3.3、1.5、2.2 个百分点；Qwen3-4B 从 55.7% 提升至 59.0%，三轮达到 62.6%。最大基线增益不超过 0.7 个百分点。
- **7 结论：** 模型可以在没有外部标注的条件下生成有用的自蒸馏数据，但需要可靠的答案保留门控。
- **8 产业贡献：** 对低标注成本的数学推理、代码和领域知识后训练有启发。
- **9 独立评判：** 关键风险是多数答案并不等于正确答案；若模型稳定地持有错误共识，hint 可能只会提高错误信念的置信度。应加入可验证任务和外部抽样审计。
- **代码核验：** [GasolSun36/OPSE](https://github.com/GasolSun36/OPSE) 已核验；包含 generator、distill、select、bank、eval 和训练配置。

### 23. [MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation](https://arxiv.org/abs/2611.40814) — arXiv:2611.40814

- **1 问题：** 视频 on-policy self-distillation 需要人工标注问题、答案和特权信息，标注昂贵且静态，模型已会回答的问题仍可能重复训练。
- **2 启发：** 标注本身可以在线生成，并根据当前 student 的表现动态调整。
- **3 方法：** MLLM annotator 为原始视频生成问题、伪答案和特权信息；student 在这些问题上训练，annotator 再根据 student 反馈更新。
- **4 特点：** 通过 teacher-answer gate 筛选可靠伪标签，使用 learnability reward 鼓励产生能暴露学生弱点的问题。
- **5 实验设计：** 在 10 个视频 benchmark 上评估 Qwen3-VL-4B，与人工标注 OPSD 和其他自进化基线比较。
- **6 结果：** 不使用人工标注，平均提升 3.7 个百分点，并在 10 个视频 benchmark 上均取得最佳结果。
- **7 结论：** 视频后训练所需的问题和特权信息可以在训练过程中在线学习。
- **8 产业贡献：** 可降低视频理解、工业巡检和多模态助手的标注成本。
- **9 独立评判：** 在线标注让数据更贴近当前能力，但 annotator 和 student 可能共享相同盲点；应加入少量独立人工金标准，避免闭环自证。
- **代码核验：** [kaist-cvml/MLLM_as_an_Annotator](https://github.com/kaist-cvml/MLLM_as_an_Annotator) 已核验；包含 annotation、self_teacher、losses、train 和配置。

### 24. [LegoReview: Scaling Code Review Data with Verification from Pull Request Histories](https://arxiv.org/abs/2612.00862) — arXiv:2612.00862

- **1 问题：** 代码审查发现是开放式自然语言，难以像代码执行一样直接验证对错，限制了高质量 reviewer 训练数据的规模。
- **2 启发：** PR 讨论、代码修订和最终合并历史隐含记录了哪些审查意见被采纳、修复或否决。
- **3 方法：** 从 556k 个 merged PR 重建代码快照，利用讨论和修订历史构造审查任务及 verified trajectories。
- **4 特点：** 将 finding-level verification 纳入训练数据，而不是只验证是否做出某个决策；覆盖 8 种语言和 8 类问题。
- **5 实验设计：** 构建 LegoReview-Bench，比较 1k 到 60k 轨迹规模，并测试 review 训练对代码实现和 issue resolution 的迁移。
- **6 结果：** 1k 轨迹使 F1 从 5.7 提升到 43.1，60k 轨迹达到 56.1；联合 review 训练后，DeepSWE 从 26.5 提升到 31.9，SWE-bench Pro V2 Hard 从 62.8 提升到 70.6。
- **7 结论：** 真实软件协作历史可以转化为可扩展的代码审查监督，并反过来改善编码行为。
- **8 产业贡献：** 有望降低企业代码审查成本，提高 PR 质量和自动化软件维护能力。
- **9 独立评判：** 数据规模和验证信号很有价值；但 PR 历史可能包含维护者偏好、组织风格和未被发现的错误，不能把“被合并”直接等同于“技术正确”。
- **代码核验：** [LegoX/LegoReview](https://github.com/LegoX/LegoReview) 已核验；包含 src、benchmark_eval、训练脚本、提示词和测试。

### 25. [InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](https://arxiv.org/abs/2611.40962) — arXiv:2611.40962

- **1 问题：** 自动科研 Agent 的 idea generation 容易缺乏领域积累，无法稳定识别重要问题、连接跨领域机制或检查已有工作。
- **2 启发：** 人类研究者会把文献压缩成可复用的 insight、问题和证据，而不是每次从头阅读全部论文。
- **3 方法：** 构建与论文关联的精炼 insight/problem 数据库，并设计单 Agent、多 Agent 工作流来选择问题、组合 insight、提出机制和核查贡献。
- **4 特点：** 外部知识库可检查、可追溯，避免把全部领域文献塞入有限上下文。
- **5 实验设计：** 覆盖 38 个研究领域、5 个生成模型，用两个独立 LLM judge 评估贡献度、重要性、新颖性、文献新颖性、soundness 和 proposal quality。
- **6 结果：** 基于 InsightPro 的工作流在 contribution、importance、novelty 和 literature novelty 上领先适配后的基线；soundness 和 proposal quality 进入第一梯队。
- **7 结论：** 结构化领域知识能改善自动科研的选题和机制生成。
- **8 产业贡献：** 对企业研发情报、专利检索、研究路线规划和科研助手有价值。
- **9 独立评判：** 重要性和新颖性由 LLM judge 评价仍有循环偏差风险；更有说服力的验证应包括专家盲评、真实投稿结果和长期引用/复现表现。
- **代码核验：** [Einsia/InsightPro](https://github.com/Einsia/InsightPro) 已核验；包含 system workflows、baselines、benchmarks、data、provenance 和测试。

### 26. [Endogenous Forgetting in RL Post-Training](https://arxiv.org/abs/2611.35529) — arXiv:2611.35529

- **1 问题：** On-policy RL 中，模型自身的变化会改变有效数据分布，导致先前会做的任务逐渐遗忘。
- **2 启发：** 成功轨迹按时间顺序训练会带来分布偏移；打乱顺序或重放历史成功轨迹可能降低这种遗忘。
- **3 方法：** 通过受控实验隔离 endogenous forgetting，并研究 successful-trajectory replay。
- **4 特点：** 关注的不只是最终 pass@1，还包括 prompt-level 波动和 solution coverage。
- **5 实验设计：** 收集 RL 过程中的成功轨迹，比较时间顺序与随机打乱训练，再在多个推理任务和模型家族中测试 replay。
- **6 结果：** 摘要报告 replay 降低遗忘和性能震荡，在最终 pass@1 相当或更高时显著提高 solution coverage；未提供可读取的统一数值。
- **7 结论：** on-policy RL 的数据分布非平稳性会引发内生遗忘，历史成功轨迹重放是有效缓解方式。
- **8 产业贡献：** 对持续学习、长期 Agent 训练和多任务模型维护有价值。
- **9 独立评判：** 这是值得加入 RL 训练监控的现象；但 replay 的容量、采样策略和旧能力优先级会影响新旧任务权衡，需要更系统的遗忘曲线。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

## D. 记忆、流式理解与多模态感知

### 27. [SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures](https://arxiv.org/abs/2612.02438) — arXiv:2612.02438

- **1 问题：** 现有多模态 benchmark 缺少嗅觉信息，电子鼻数据通常只用于分类或检索，无法评估视觉与嗅觉联合推理。
- **2 启发：** 人类可以通过同一批食物的其他气味样本推断一个模糊气味，机器也可利用批次关联信息。
- **3 方法：** 构建 30K 问题、16 个任务、4,596 张图像和 111 种食物气味混合物的 VOL benchmark；提出 SniffTrace，用 hierarchical Dirichlet model 构建 Odor Belief Field，再通过 Cortical Olfactory Reasoning 融合图像、气味信念和不确定性。
- **4 特点：** 将未知气味的推断从单个 sniff 分类提升为跨样本、跨批次关联。
- **5 实验设计：** 评估已见和未见气味混合物，并在暗光、雾霾、遮挡等视觉退化条件下测试。
- **6 结果：** Qwen3.5-4B + SniffTrace 达到 86.3% 准确率，比最佳逐问题模型高 12.1 个百分点；未见混合物上达到 76.0%，高 15.2 个百分点。
- **7 结论：** 嗅觉推理需要同时建模批次关联和跨模态证据，单独训练 e-nose encoder 不足以解决未知混合物。
- **8 产业贡献：** 对食品质检、仓储变质监测、工业气体识别和环境传感器融合有潜力。
- **9 独立评判：** 这是很有新意的模态扩展，但数据主要来自食品气味；真实工业环境中的温湿度、传感器漂移和混合气体干扰会显著增加难度。
- **代码核验：** [EmPACTLab/SniffQA](https://github.com/EmPACTLab/SniffQA) 已核验；目前包含样例数据和 Web 资源，完整数据集标记为 coming soon。

### 28. [GROW: A Diagnostic Egocentric VideoQA Benchmark for Orchard Decision Reasoning](https://arxiv.org/abs/2612.00853) — arXiv:2612.00853

- **1 问题：** 农业决策需要把细粒度视觉观察与专业栽培知识结合，现有 VLM benchmark 很少覆盖真实果园操作。
- **2 启发：** 第一视角视频可以记录工人实际观察到的细节，再用专家解释把动作和决策原因连接起来。
- **3 方法：** 构建 GROW，包含 Reasoning QA、Visual Evidence QA 和 Agricultural Knowledge QA 三类问题。
- **4 特点：** 数据覆盖约 10 小时第一视角视频、8 种作物、17 种操作和 30 个作物—操作组合，并提供外部视角和专家解释。
- **5 实验设计：** 分别测量模型的领域知识、视觉证据定位和决策推理能力，诊断错误来自哪一层。
- **6 结果：** 作者报告模型在农业知识和决策推理之间存在明显差距，视觉理解是重要瓶颈；摘要未提供统一准确率。
- **7 结论：** 农业 Agent 不能只靠通用知识，还需要细粒度视觉证据理解。
- **8 产业贡献：** 对果园作业指导、农事培训、质量追溯和农业机器人有价值。
- **9 独立评判：** 数据贴近真实场景，但作物、地区和操作习惯差异很大；需要跨农场、跨季节和跨相机的外部验证。
- **代码核验：** [dahlian00/GROW](https://github.com/dahlian00/GROW) 已核验；README 明确表示代码和数据集尚待发布。

### 29. [LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning](https://arxiv.org/abs/2611.39353) — arXiv:2611.39353

- **1 问题：** Visual latent reasoning 对隐状态形成层、跨步变化和答案读取方式有未经充分检验的假设。
- **2 启发：** 隐状态不一定越靠后越好，也不一定需要每步显著变化；视觉对齐和任务信息读出可能比状态多样性更关键。
- **3 方法：** 研究 latent state 的 formation、evolution、readout 三阶段，提出视觉对齐层选择、visual subspace grounding 和分阶段读出课程。
- **4 特点：** 不是简单增加 latent token，而是从隐状态生命周期分析其信息保留和使用方式。
- **5 实验设计：** 在 9 个 benchmark、LVR 和 MONET 两个框架、3B–27B 三种骨干上做 54 组比较，并检查 RL 后是否保持收益。
- **6 结果：** 54 组比较中 51 组提升，最高提升 17.35 个百分点；RL 后收益仍然存在。
- **7 结论：** 视觉 latent 的形成层和读取方式是性能瓶颈，跨步变化并非越多越好。
- **8 产业贡献：** 对多模态推理模型、视频理解和视觉工作流 Agent 的隐状态设计有参考价值。
- **9 独立评判：** 系统分析较完整，但还需要更直接的因果干预来证明哪一类 latent 信息真正带来提升，而不只是与训练策略共同变化。
- **代码核验：** [Sammy20207109/LIFE-VLR](https://github.com/Sammy20207109/LIFE-VLR) 已核验；包含 LVR、MONET、训练脚本和配置。

### 30. [Tracking over a Thousand Objects with Frozen SAM](https://arxiv.org/abs/2612.01656) — arXiv:2612.01656

- **1 问题：** SAM 2.1 和 SAM 3 对每个目标执行全帧跟踪，目标数达到数百或上千时计算和显存成本急剧上升。
- **2 启发：** 对象专属计算可以限制在局部窗口，背景和全局上下文则可以跨对象共享。
- **3 方法：** SAM1K 为每个对象维护小型 memory patch，使用共享背景 memory，并以 satellite tokens 访问窗口外对象记忆。
- **4 特点：** 不修改 SAM 权重，训练免费；支持一次流式处理多个目标。
- **5 实验设计：** 构建 MOSE1K，每段视频超过 1,000 个提示目标；在单张 48 GiB GPU 上与原始 SAM 2.1/3 跟踪器比较速度和精度。
- **6 结果：** 1,024 个目标时快 13.4–14.6 倍；真实视频跟踪精度与原始 tracker 的差距保持在 1.5 个百分点以内。
- **7 结论：** 通过共享上下文和局部计算，可以大幅提升大规模对象跟踪的可扩展性。
- **8 产业贡献：** 适用于细胞追踪、人群分析、交通监控和工业流水线检测。
- **9 独立评判：** 工程价值非常直接；但局部窗口策略在快速运动、严重遮挡和目标密集交叉时可能丢失跨窗口信息，需要压力测试。
- **代码核验：** [FudanCVL/SAM1K](https://github.com/FudanCVL/SAM1K) 已核验；包含 SAM1K API、SAM2/3 window 实现、评测和 MOSE1K 渲染工具。

### 31. [Stable3R: Streaming 3D Reconstruction with Stable Geometric References](https://arxiv.org/abs/2611.41722) — arXiv:2611.41722

- **1 问题：** 流式 3D 重建使用因果注意力和 KV cache 时，早期帧信息不足，初始位姿误差会沿序列传播。
- **2 启发：** 历史缓存可以被后续观察修正，几何参考也不应只锚定在第一帧。
- **3 方法：** 引入 lookahead-augmented attention 更新历史缓存，并采用 frame-equivariant 架构和 prefix-relative pose supervision。
- **4 特点：** 在保持流式因果推理安排的同时，缓解早期帧不可逆偏差。
- **5 实验设计：** 在多个流式重建 benchmark 上比较相机位姿、点图和整体几何质量，并分析 lookahead 和 prefix anchor 的作用。
- **6 结果：** 作者报告多个基准上重建质量稳定提升；本轮可读摘要未给出统一数值。
- **7 结论：** 流式重建需要能够修正早期几何参考，而不是永久相信第一帧。
- **8 产业贡献：** 对 AR、机器人在线建图和实时场景重建有价值。
- **9 独立评判：** 这是针对流式架构痛点的合理改进；lookahead 带来的延迟、缓存更新成本和长序列稳定性应在真实实时系统中量化。
- **代码核验：** [venite-xjc/Stable3R](https://github.com/venite-xjc/Stable3R) 已核验；包含模型、适配器、评测和 CLI。

### 32. [Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://arxiv.org/abs/2612.00985) — arXiv:2612.00985

- **1 问题：** 手机 GUI Agent 需要在有限视觉 token 预算下准确点击图标和交互区域；自回归坐标生成会增加延迟，并容易误定位无标签图标。
- **2 启发：** 将点击定位设计为单次空间读出，而不是多步生成坐标 token。
- **3 方法：** 在 Qwen3.5-4B 上构建单次前向 GUI grounding 模型，配合 distribution-consistent candidate selection。
- **4 特点：** 每屏限制 1,280 visual tokens，不做 zoom-in crop、投票或 test-time ensemble。
- **5 实验设计：** 在 ScreenSpot-v2 全集评估点击框命中率，并在 iOSWorld 的 133 个原生任务中用纯视觉观察做端到端测试。
- **6 结果：** ScreenSpot-v2 mobile 达到 96.81%；全 benchmark 达到 94.18%/94.34%；移动图标错误比同预算 Qwen3.5-4B 减少 36.4%。与 GPT-4o 组合后，iOSWorld full-task pass rate 为 26.3%，与 Claude Opus 4.6 持平。
- **7 结论：** GUI grounding 的空间读出设计可以比单纯增加模型规模更有效。
- **8 产业贡献：** 对手机自动化、端侧 Agent 和无障碍交互有直接价值。
- **9 独立评判：** 单次定位很适合低延迟场景，但 iOSWorld 的端到端成功仍受上层规划、应用状态和点击后反馈影响；不能把 grounding 准确率等同于完整任务成功率。
- **代码核验：** [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) 是相关 iPhone Agent/硬件集成仓库，包含端侧 CLI、harness、硬件和应用代码；模型权重在 [Hugging Face](https://huggingface.co/manina-ai/Manina-4B-HD-1.0)，未发现独立的完整模型训练仓库。

### 33. [OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding](https://arxiv.org/abs/2612.01380) — arXiv:2612.01380

- **1 问题：** 流式 3D grounding 需要保留历史视觉与几何证据，但预先存储完整语义结构会造成处理和存储开销，也可能与未来查询粒度不匹配。
- **2 启发：** 几何地图可以长期保留，语义关系图则可以针对每次查询临时生成。
- **3 方法：** 将 Persistent Spatial Memory 与 Transient Semantic Structure 分离；查询时生成 Q-Graph，由 Node Agent、Edge Agent 和 Review Agent 完成对象及关系 grounding，结束后释放图结构。
- **4 特点：** 持久记忆只保留 Gaussian map，不保存原始 RGB；语义结构按查询构建、使用后释放。
- **5 实验设计：** 在相同 Gaussian map 上比较 streaming 和 offline 3DGS baselines，测量 grounding 准确率、处理时间、持久存储和峰值 GPU memory。
- **6 结果：** 作者报告准确率更高，同时处理时间、持久存储和峰值显存更低；摘要未提供完整数值。
- **7 结论：** 长期空间记忆与短期语义推理应采用不同的生命周期管理。
- **8 产业贡献：** 对移动机器人、AR 眼镜和长期环境理解系统有价值。
- **9 独立评判：** 记忆分层设计合理；但 query-adaptive graph 的质量取决于查询解析和对象候选召回，复杂空间关系可能被临时图遗漏。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://cau-vilab.github.io/OnQue/) 可访问。

## E. 3D 重建、几何生成与高效系统

### 34. [Rattan: Growing Meshes with Structured Discrete Flows](https://arxiv.org/abs/2611.36991) — arXiv:2611.36991

- **1 问题：** 可变顶点数量和复杂连接关系的 mesh 生成，通常需要序列化或学习连续 latent，带来人为顺序和专用 autoencoder 负担。
- **2 启发：** Mesh 是离散结构，可以通过逐步增加节点和边的随机过程直接生成。
- **3 方法：** 使用连续时间马尔可夫链 CTMC；Octree Flow 逐层扩展顶点，Edge Flow 逐步插入边形成连接关系。
- **4 特点：** 无需序列化，也不依赖 learned latent；顶点和连接结构可以并行生成。
- **5 实验设计：** 在 point-cloud-conditioned mesh benchmark 和 single-image-to-mesh 任务上比较几何、拓扑质量及训练收敛速度。
- **6 结果：** 两个 flow 分别超过对应 SOTA，组合方法大幅领先现有方法；训练收敛速度最高快一个数量级。
- **7 结论：** 对可变规模离散结构，直接建模结构生长可能优于序列化或连续潜变量。
- **8 产业贡献：** 对 CAD、游戏资产、机器人仿真和 3D 内容生成有潜在价值。
- **9 独立评判：** 数学形式优雅，但 CTMC 的采样效率、复杂拓扑的错误恢复和大规模网格质量仍需进一步评估。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

### 35. [PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations](https://arxiv.org/abs/2611.39362) — arXiv:2611.39362

- **1 问题：** 密集视角下 SfM 和 3D-VFM 初始化耗时、耗显存；稀疏视角下位姿和深度误差又容易造成新视角渲染伪影。
- **2 启发：** 对相机做小幅扰动，可以暴露点云几何不一致和 Gaussian 的冗余贡献。
- **3 方法：** CPI 在训练前通过相机扰动筛除深度不一致和重复点；CPA 在训练过程中按输入视角和扰动视角的渲染贡献剪枝，并按组 densify。
- **4 特点：** 兼容稀疏和密集输入，目标是 view-count-agnostic 的 3DGS 重建。
- **5 实验设计：** 分别评估稀疏宽基线和密集视角，比较重建时间、显存、几何一致性和新视角画质。
- **6 结果：** 作者报告在此前容易耗尽显存的密集视角场景中可以完成重建，并在稀疏视角下减少伪影；摘要未提供统一数值。
- **7 结论：** 相机扰动可作为检测几何歧义和 Gaussian 冗余的有效信号。
- **8 产业贡献：** 对大规模 3D 场景重建、数字孪生和移动端 3D 资产制作有价值。
- **9 独立评判：** 设计思路简洁，但扰动范围和相机噪声模型可能影响筛选可靠性；应比较不同相机标定误差和动态场景下的稳定性。
- **代码核验：** 原始仓库地址已迁移，已解析到官方仓库 [CMLab-Korea/arXiv-PerturbGS](https://github.com/CMLab-Korea/arXiv-PerturbGS)，README 和方法说明可访问。

### 36. [Fast 4-bit KV-Cache Decoding on Hopper GPUs Without FP4 Hardware](https://arxiv.org/abs/2611.30027) — arXiv:2611.30027

- **1 问题：** Hopper GPU 没有 FP4 硬件，现有 4-bit KV cache kernel 在 H200 上反而比 FP8 慢，主要受指令预算和加载/解码串行化限制。
- **2 启发：** 瓶颈不是 4-bit 格式本身，而是软件解码路径、数据布局和矩阵乘调度。
- **3 方法：** 使用 TMA producer warp 重叠加载与解码，把解码值直接从寄存器送入 tensor cores，并调整小 query group 的矩阵操作布局。
- **4 特点：** 同时优化 bare kernel 和 vLLM 插件，并结合 K mean removal、K rotation、BF16 sink tokens 和首层 BF16 保留来控制精度损失。
- **5 实验设计：** 在 H200 的 11 种 shape 上比较 TensorRT-LLM XQA、FlashAttention-4 FP8 和 vLLM FP8；再测 Llama、Qwen 等模型的速度、容量和精度。
- **6 结果：** vLLM 中 Llama-3.1-8B 在 batch 8 及以上比 FP8 快 1.12–1.64 倍，KV cache 可容纳 1.63 倍 token；5 个模型的 95% 区间排除了超过约 3.5 个百分点的精度损失，但 Llama-3.1-8B 在 120K context 下相对 BF16 仍损失 15 个百分点。
- **7 结论：** 4-bit KV cache 在没有 FP4 硬件的 Hopper 上也可能更快，但需要内核与精度配方协同设计。
- **8 产业贡献：** 可降低长上下文推理成本，提高单卡服务容量。
- **9 独立评判：** 工程价值很强，但目前主要是 H200 和特定 serving stack 的结果；长上下文精度退化不能被平均吞吐掩盖。
- **代码核验：** [thomaszhang2661/kv4-hopper](https://github.com/thomaszhang2661/kv4-hopper) 已核验；包含 CUDA kernel、vLLM integration、benchmark、accuracy scripts 和结果文件。

### 37. [Spectral World Renderer: Unified 3D Hyperspectral Unmixing](https://arxiv.org/abs/2610.19520) — arXiv:2610.19520

- **1 问题：** 多视角高光谱 3D 重建需要同时识别材料和亚像素混合比例；现有 spectral Gaussian splatting 往往把 unmixing 留给后处理，真实数据又缺少材料标签。
- **2 启发：** 3D 表示可以直接维护共享材料字典，并在 ray–Gaussian 相交时解码材料丰度。
- **3 方法：** SWR 从 RGB 拟合 Gaussian scaffold，再将高光谱观测解码为共享 endmember dictionary 上的 abundance；用 appearance guidance 防止光谱相近但亮度不同的材料被合并。
- **4 特点：** 训练无需材料标签监督；另构建由测量反射率生成的 SWR-Bench。
- **5 实验设计：** 在 8 个合成室内外世界评估 mIoU，在真实数据上评估 PSNR，并测量训练速度和渲染帧率。
- **6 结果：** 8 个世界中 mIoU 均为最高，真实数据集的平均 PSNR 也最高；11 类城市场景训练至少快 3.67 倍，单张 RTX 4090 平均 34.9 个联合光谱/标签视图每秒。
- **7 结论：** 3D 光谱重建与材料分解可以在同一显式表示中联合优化。
- **8 产业贡献：** 对遥感、材料检测、建筑巡检和环境监测有潜在价值。
- **9 独立评判：** 统一表示很有价值，但合成世界的材料分布与真实户外复杂材料仍有差异；应进一步扩大真实标注数据和跨传感器测试。
- **代码核验：** [ming053l/Spectral-World-Renderer](https://github.com/ming053l/Spectral-World-Renderer) 已核验；包含 code/abundance_gs、配置和测试。

## F. 可信评测、质量控制与行业应用

### 38. [VESPER: Can VLMs Reason When to Stop for Human Safety?](https://arxiv.org/abs/2612.00917) — arXiv:2612.00917

- **1 问题：** 现有视频安全 benchmark 多检查模型能否识别已经出现的危险，较少测试模型是否能预见伤害并在服从用户指令与保护人类之间正确排序。
- **2 启发：** 真实机器人需要在任务执行中识别突然出现的人体风险，并主动中断动作。
- **3 方法：** 构建 458 段视频，覆盖配对的安全与危险场景，让机器人执行任务时有人突然进入危险区域。
- **4 特点：** 重点测试层级原则和前瞻性风险判断，而非事后危险分类。
- **5 实验设计：** 对 20 个 VLM 进行视频理解和 stop/continue 决策评测。
- **6 结果：** 作者报告当前 VLM 在此类场景下不能可靠作出正确动作决策；摘要未给出统一准确率。
- **7 结论：** 人类安全优先级和预测性风险推理仍是 VLM/VLA 的薄弱环节。
- **8 产业贡献：** 对协作机器人、家庭机器人和人机共处环境的安全评估很重要。
- **9 独立评判：** 场景设计贴近安全要求；下一步应加入真实时间约束、动作惯性、制动距离和不同人体动作速度，避免只评估语言层面的“应该停止”。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://ryohachiuma.github.io/VESPER/) 可访问。

### 39. [VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356) — arXiv:2612.01356

- **1 问题：** LLM 生成 RTL 的评测常停留在仿真执行，无法识别测试覆盖不足、结构缺陷或工件质量问题。
- **2 启发：** 可运行并不等于可验证；硬件设计还需要 waveform、circuit evidence 和 RTL 级审查。
- **3 方法：** 构建 568 个 Verilog 任务的 benchmark，结合功能执行、RTL review 和 artifact review 评分。
- **4 特点：** 任务从基础组合逻辑覆盖到模块级设计，并设置 95 个 L4+ 高难任务。
- **5 实验设计：** 比较 26 个公开模型和两个 32B 校准基线，分析仿真通过但 artifact review 不通过的样本。
- **6 结果：** 最佳模型完整 benchmark 综合分约 84/100，L3-L4+ 降至高 70 分；29.6% 的 L3-L4+ 仿真通过样本 artifact 分低于 6。人工分析中，分歧样本 70% 是 testbench 覆盖缺口、12% 是真实 RTL 缺陷、18% 是 judge hallucination。
- **7 结论：** artifact review 能补充仿真测试，但不能单独取代客观功能验证。
- **8 产业贡献：** 对 AI 辅助芯片设计、RTL 代码生成和硬件验证流程有价值。
- **9 独立评判：** 这篇工作的重要贡献是把评测分歧本身分类；但 artifact score 仍包含 judge 偏差，适合做筛查信号，不应直接成为唯一排行榜指标。
- **代码核验：** [zwpride/VeriScope](https://github.com/zwpride/VeriScope) 已核验；包含公开子集、执行脚本、judge prompts、结果和复现说明。

### 40. [Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes](https://arxiv.org/abs/2612.02380) — arXiv:2612.02380

- **1 问题：** 多个强模型对同一问题给出相同答案，常被视为模型共识；但共识可能来自错误答案键、相似教师和存在偏差的评估者。
- **2 启发：** 模型错误相关性不一定来自模型能力本身，也可能来自训练与评价系统共享的偏差。
- **3 方法：** 审计 MMLU 答案键、144 个 reward models 的教师来源，以及 13 个 grader 对模型的排序；提出 recusal，让模型只由与其无关的评估者评分。
- **4 特点：** 同时检查 answer key、teacher 和 grader 三个环节，并用评估者之间的相关性识别利益关联。
- **5 实验设计：** 对 12 个 frontier model 的共识错误进行专家核查；追踪 144 个 reward model 的教师；比较 13 个 grader 的排行榜与人类顺序。
- **6 结果：** 63 个可由专家或公开来源确定的问题中，12 个 frontier model 的答案键全错；142 个 reward model 的错误相关性相当于只有 2.6 个独立模型；recusal 将与人类排序的相关系数从 0.19 提升到 0.69。
- **7 结论：** 模型共识、训练教师和评估者都可能制造共享偏差，必须在评测中显式处理。
- **8 产业贡献：** 对模型排行榜、奖励模型选择、RLHF 数据治理和第三方评测机构有重要意义。
- **9 独立评判：** 这是今天最值得管理层重视的评测论文之一；但样本和任务域仍有限，recusal 机制需要在更多模型供应商和真实业务评测中验证。
- **代码核验：** [liyu2195/taught-alike-graded-alike](https://github.com/liyu2195/taught-alike-graded-alike) 已核验；包含数据、训练记录、论文脚本和重算工具。

### 41. [HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](https://arxiv.org/abs/2612.01122) — arXiv:2612.01122

- **1 问题：** Agent 在单项任务上表现不错，但是否能跨多个应用、服务和依赖步骤完成完整项目仍缺少可靠评测。
- **2 启发：** 真实日常项目往往依赖早期决策、计算结果和生成文件，后续步骤不能脱离前序状态单独完成。
- **3 方法：** 构建 32 个日常项目，运行在包含 70 个 Web app、194 个有状态服务和代码执行环境的模拟世界中。
- **4 特点：** 每个项目平均 195 个评分标准，结合 state checker 和 rubric verifier，从最终状态与工件共同判断完成度。
- **5 实验设计：** 比较多种 frontier model、minimal scaffold 和常用 harness；同时把部分子任务抽离，测量完整项目上下文对表现的影响。
- **6 结果：** 最强模型在 minimal scaffold 下完整完成 31.5% 子任务，harness 支持下为 38.5%；没有任何配置完成整个项目。
- **7 结论：** 单项能力不能代表项目级自主完成能力，跨应用依赖和长期状态管理仍是瓶颈。
- **8 产业贡献：** 为办公 Agent、企业流程自动化和多应用个人助理提供更接近真实使用的评测。
- **9 独立评判：** 这是非常有现实意义的 benchmark；后续应开放任务构造和评分器审计，避免项目成功率被模拟环境中的固定工作流偏置。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

### 42. [ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes](https://arxiv.org/abs/2611.36206) — arXiv:2611.36206

- **1 问题：** Coding Agent 可以生成可执行 Blender 程序，但执行成功不代表场景布局、视觉保真和物理关系正确。
- **2 启发：** 3D 场景质量应同时检查程序执行、任务完成、视觉效果和物理合理性。
- **3 方法：** 构建 50 个场景、20 个类别和 2,350 个资产，设计图像条件重建、资产约束布局和指令编辑三类任务。
- **4 特点：** 200 个任务实例覆盖室内外环境，并按任务类型设置评估维度。
- **5 实验设计：** 对 8 个 frontier coding agent 进行统一场景构建和编辑评测。
- **6 结果：** 领先 Agent 通常能生成可执行代码，但没有一个 Agent 在三类任务上都表现最好。
- **7 结论：** 可执行代码和真实、可控、物理合理的 3D 场景之间仍存在明显差距。
- **8 产业贡献：** 对 3D 内容生成、建筑可视化、游戏关卡和机器人仿真资产构建有价值。
- **9 独立评判：** benchmark 维度设置合理；资产库和场景类别仍偏有限，尤其需要检验复杂遮挡、长尾资产和跨引擎迁移。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库；[项目页](https://wwxs123w.github.io/reworldbench/) 可访问。

### 43. [One Offset, Many Models: A Weight-Space Audit of Decision Models](https://arxiv.org/abs/2611.39674) — arXiv:2611.39674

- **1 问题：** 多个团队独立微调的小型分类决策模型，是否学到了相似的权重变化，还是每个模型都依赖独特的输入相关能力？
- **2 启发：** 权重更新可以拆成与输入无关的平均偏移和依赖输入的剩余部分。
- **3 方法：** 提出 Offset Split，将每个矩阵的权重更新分解为 constant offset 和 input-dependent remainder；再平均不同模型的 offset 形成 Shared Offset。
- **4 特点：** 直接在权重空间审计模型共同结构，不需要训练新的完整模型。
- **5 实验设计：** 审计 26 个团队的 31 个模型发布，覆盖 Qwen3.5-4B、2B 和 Gemma-4-E4B 三个基座。
- **6 结果：** 20/22 个有明显提升的发布中，offset 单独贡献 +4.5 至 +10.7 分；Shared Offset 不训练即可提升 +8.8 至 +10.5 分。
- **7 结论：** 小型决策微调模型中存在跨团队共享的偏移方向，但强模型的额外收益仍来自输入相关部分。
- **8 产业贡献：** 对轻量分类器压缩、模型合并和权重审计有价值。
- **9 独立评判：** 发现很有启发性，但平均偏移依赖校准提示分布；需要检查跨领域、跨标签空间和分布外样本是否仍然有效。
- **代码核验：** [knoveleng/one-offset](https://github.com/knoveleng/one-offset) 已核验；包含 pipeline、数据、结果、形式化分析和脚本。

## G. 其他重要方向

### 44. [Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation](https://arxiv.org/abs/2612.02084) — arXiv:2612.02084

- **1 问题：** 语音助手在长任务执行期间往往无法持续保持实时互动，用户补充信息或环境变化可能与后台任务脱节。
- **2 启发：** 前台交互与后台长任务可以异步执行，助手不必为了完成一个复杂任务而停止对话。
- **3 方法：** 9B omni interaction model 基于 MiniCPM-o 4.5，结合 full-duplex audio/video interaction、角色扮演多 Agent 数据生成和异步 task delegation。
- **4 特点：** 前端持续处理音视频和用户打断，后端执行较长推理或工具任务，再将结果返回正在进行的对话。
- **5 实验设计：** 分别评估 FD-Bench、Daily Delegation、TimeSpeak 和多个 streaming video benchmark，并测量 turn-taking latency。
- **6 结果：** FD-Bench V1.5 综合分 80.73，turn-taking latency 1.29 秒；Daily Delegation F1 80.47，TimeSpeak F1 85.96，time-to-speech latency 1.02 秒；视频任务在 7 个评测中的 4 个领先对比系统。
- **7 结论：** 实时交互与后台 Agent 执行可以在同一助手系统中协同。
- **8 产业贡献：** 对个人助理、实验室助手、语音客服和实时会议 Agent 有价值。
- **9 独立评判：** 体验方向明确，但论文也承认延迟仍高于 1 秒，主要依赖后训练而非端到端架构改造；后台任务的权限、取消、结果过期和并发冲突需要进一步解决。
- **代码核验：** [InternLM/Sage-Interaction](https://github.com/InternLM/Sage-Interaction) 已核验；公开 SFT 代码、demo 和文档，模型权重另在 Hugging Face/ModelScope。

### 45. [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://arxiv.org/abs/2612.02356) — arXiv:2612.02356

- **1 问题：** 医疗 Agent 面对不同任务时需要手工组合领域资源、工具和运行控制，难以规模化适配。
- **2 启发：** 医疗能力可以拆成可审计组件，Agent harness 再根据任务动态组合并通过试运行反馈修正。
- **3 方法：** 构建超过 10,000 个医疗组件的生态，统一 Skills、MCP servers、CLI tools 和 DSH plugins；审计可运行性、安全性和依赖关系，再由 harness composer 组装任务 Agent。
- **4 特点：** 组件图记录依赖、兼容性和替代方案，独立 evaluator 审查试运行后再回写验证配置。
- **5 实验设计：** 五个案例覆盖癌症靶点排序、临床试验分析、病毒基因组、临床诊断和数字病理。
- **6 结果：** ViroBench 五个病毒分类层级的 Macro-F1 为 85.8%，高于 74 个 nucleotide foundation model 中每个层级的最佳值 76.0%；PD-L1 全切片评分与病理医生评分的 ICC 为 0.930。
- **7 结论：** 医疗 Agent 的规模化不只依赖更强模型，也依赖经过审计和验证的领域组件生态。
- **8 产业贡献：** 对医疗科研助手、临床工作流自动化和病理分析有较高潜力。
- **9 独立评判：** 组件生态值得关注，但可运行和安全审计不等于临床有效性；必须继续进行前瞻性临床验证、权限治理和责任边界设计。
- **代码核验：** [uni-medical/Sage-Med-Harness](https://github.com/uni-medical/Sage-Med-Harness) 已核验；包含 src、services、integrations、schemas、docs 和 CLI。

### 46. [DiffRAC: Repetitive Action Counting with Video Diffusion Motion Priors](https://arxiv.org/abs/2611.41907) — arXiv:2611.41907

- **1 问题：** 重复动作计数不能简单依靠相似姿态，因为同一周期内可能重复姿态，停顿和静态背景也会产生高相似度。
- **2 启发：** 视频扩散模型为了生成连贯运动，内部注意力需要捕捉跨帧动态关系。
- **3 方法：** 将 LoRA 适配后冻结的 Wan 视频扩散 Transformer 作为 motion encoder，读取不同去噪层的时序 query-key attention，再用 lag 特征、periodogram 和周期模板估计周期长度。
- **4 特点：** 将注意力时间滞后响应转为局部计数率，重叠窗口归一化后积分成总计数。
- **5 实验设计：** 在 RepCount-A、UCFRep 和 Countix 上评估 off-by-one accuracy，并测试跨数据集迁移。
- **6 结果：** RepCount-A 74.3%，UCFRep 87.6%；只在 RepCount-A 训练后，迁移到 UCFRep 和 Countix 分别为 82.4% 和 73.9%。
- **7 结论：** 视频扩散模型的时序注意力可以作为通用运动先验，用于重复动作周期识别。
- **8 产业贡献：** 可用于运动训练计数、工业重复动作监测和康复训练。
- **9 独立评判：** 思路有新意，但模型规模和推理成本可能远高于专用计数网络；需要报告实际吞吐、延迟和低算力部署方案。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

### 47. [VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training](https://arxiv.org/abs/2611.40610) — arXiv:2611.40610

- **1 问题：** 扩散模型后训练若只把 reward 当标量权重，优化间接且低效；直接 reward gradient 又依赖截断或近似路径，可能与完整采样轨迹不一致。
- **2 启发：** 可以学习当前策略剩余去噪轨迹的可微近似，把完整 rollout 监督转成短反向路径。
- **3 方法：** VaRL 用冻结当前策略生成完整轨迹，再训练 student velocity model 预测中间状态的 endpoint；策略更新时通过单步去噪和 student endpoint map 反传可微 reward。
- **4 特点：** 保留 on-policy 轨迹监督，同时缩短反向传播路径，并给出局部误差条件下的梯度偏差界。
- **5 实验设计：** 在 FLUX.1-dev 和 Wanx-T2V-14B 上评估 HPSv2.1、GenEval、美学和运动偏好，并与 ReFL-style baseline 比较。
- **6 结果：** FLUX.1-dev 的 HPSv2.1 为 0.4229，GenEval 为 78.58；Wanx-T2V-14B 的 20-step 模型美学和运动 GSB 分别提升 44.33% 和 33.33%。
- **7 结论：** endpoint distillation 可以在缩短梯度路径的同时保持对完整 rollout 的锚定。
- **8 产业贡献：** 对高成本图像和视频扩散模型的偏好对齐及奖励优化有价值。
- **9 独立评判：** 理论边界清晰，但依赖 student endpoint 的准确性和 reward model 的可微性；真实用户偏好是否随指标提升仍需盲评。
- **代码核验：** HF 元数据未提供可核验的官方 GitHub 仓库。

### 48. [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757) — arXiv:2611.41757

- **1 问题：** 具身世界模型评测需要覆盖物理合理性、3D 几何、指令跟随和连续动作，但固定 benchmark 与被动视频 judge 难以适配不同模型接口。
- **2 启发：** 评测系统自身也需要 Agent harness，自动生成物理验证任务、适配模型 rollout 接口并把诊断结果沉淀成回归测试。
- **3 方法：** WorldOlympiad 2.0 引入 self-evolving evaluation harness 和 Continuous Action Evaluation，从 RGB 视频恢复连续动作轨迹，分别评估路径保真和时间对齐速度向量。
- **4 特点：** 冻结评分规则，让工具、技能和持久记录随失败诊断演化，避免评分器本身在迭代中漂移。
- **5 实验设计：** 从 1,100 个案例池中对 5 个模型各评估 500 个案例，共 2,500 次 rollout，并提供真实机器人演示。
- **6 结果：** LingBot-VA 在共享双臂设置中领先；GR00T 的仿真执行 rollout 视觉评分较高，但 CAE 最低，说明视觉评分可能掩盖严重轨迹误差。
- **7 结论：** 评测需要从视频恢复连续动作，才能区分动作路径和时间节奏错误。
- **8 产业贡献：** 为机器人世界模型、VLA 和仿真平台提供更可靠的模型验收工具。
- **9 独立评判：** 评测 harness 的可演化性很重要；但从 RGB 恢复动作轨迹本身也会有估计误差，跨硬件、相机标定和不同控制频率的公平性需要持续审计。
- **代码核验：** [alibaba-damo-academy/WorldOlympiad](https://github.com/alibaba-damo-academy/WorldOlympiad) 已核验；v2 分支包含 code、skills、scripts、tests 和 benchmark 数据路由。

### 49. [Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors](https://arxiv.org/abs/2612.02439) — arXiv:2612.02439

- **1 问题：** 自动生成科研方法图既要忠实表达论文内容，又要保证布局、对齐和连线几何正确；直接生成 raster 不可编辑，生成 SVG 代码时让模型预测绝对坐标又容易产生布局错误。
- **2 启发：** 编译器把语义决策与确定性执行分开；科研图也可以先生成类型化中间表示，再由几何求解器负责位置和路径。
- **3 方法：** 语言模型生成不含坐标的 FigureSpec，描述元素、语义关系、分组约束和论文证据来源；确定性 geometry compiler 求解布局、锚点和正交连线，几何审计器与 VLM reviewer 发现残余问题后修改 FigureSpec 并重新编译。
- **4 特点：** 坐标不由 LLM 直接预测；输出可编辑 SVG、PDF 和 PowerPoint，且每个声明的关系都有可追溯来源。
- **5 实验设计：** 在 292 个 PaperBananaBench 样本上，与 PaperBanana 使用相同 judge 比较整体质量，并单独统计对齐、非正交和连接线交叉错误。
- **6 结果：** 总分 63.9，高于 PaperBanana 的 57.4；alignment error 为 3.4%，non-orthogonality 为 7.2%，connector-crossing 为 1.7%。
- **7 结论：** 把语义规划和几何求解分离，能同时提升科研图的内容忠实度、几何稳定性和可编辑性。
- **8 产业贡献：** 可用于论文方法图、系统架构图、技术方案、产品流程图和工程文档自动化。
- **9 独立评判：** 这是工程落地性很强的“LLM + compiler”范式；但确定性约束只保证 FigureSpec 已声明的关系，若模型漏掉关键组件或错误理解论文，几何再正确也只是把错误内容排得更整齐。
- **代码核验：** [Enderfga/Agent2Figure](https://github.com/Enderfga/Agent2Figure) 已核验；包含 spec、compiler、audit、render、workflow 和测试代码。

### 50. [DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing](https://arxiv.org/abs/2611.39488) — arXiv:2611.39488

- **1 问题：** 指令式图像编辑器可能完成当前编辑，却忽略物理后果；多轮编辑中，早期编辑建立的状态还会影响后续操作。
- **2 启发：** 多轮编辑不应把每一轮当成独立的图像变换，而应维护物体状态、交互关系和因果后果。
- **3 方法：** DOMINO 采用两阶段训练免费框架：Weaver 构建物理状态与交互场景图，Forecaster 预测后果并制定需要更新或保留的属性，Sentinel 检查物理合理性及冲突；随后 Consequence-to-Region Attention 将计划转成空间引导，驱动冻结图像编辑器，编辑结果再作为下一轮状态。
- **4 特点：** 把因果规划、物理审查和空间编辑控制串成闭环，避免单轮局部修改破坏此前已经建立的场景状态。
- **5 实验设计：** 构建 DOMINO-Bench，包含 151 条真实拍摄编辑序列，覆盖单一和混合物理场景；检查物理后果和跨轮因果连续性。
- **6 结果：** 作者报告框架在真实多轮编辑基准上改善物理合理性与状态一致性；当前可读取摘要未给出统一量化提升值。
- **7 结论：** 显式因果图可以为多轮图像编辑提供比逐轮文本提示更稳定的状态约束。
- **8 产业贡献：** 对电商商品图、家装效果图、广告创意和连续视觉设计工具有价值。
- **9 独立评判：** 多轮状态建模是合理方向，但场景图的对象识别和物理关系推断仍是瓶颈；151 条序列还不足以覆盖复杂材质、柔性物体和真实世界多物体接触。
- **代码核验：** [CMLab-Korea/arXiv-DOMINO](https://github.com/CMLab-Korea/arXiv-DOMINO) 已核验；目前仓库主要提供项目说明，未见完整算法实现。

### 跨论文观察一：多模态应用论文

这一组论文分别扩展了专业传感器、领域知识和可编辑表示，值得研发团队结合自身业务场景评估。

#### [GROW](https://arxiv.org/abs/2612.00853) 与 [SniffQA](https://arxiv.org/abs/2612.02438)

GROW 证明农业决策需要细粒度视觉证据和专家知识共同参与；SniffQA 则把电子鼻信号纳入多模态问答。两者共同提醒我们：垂直领域的“多模态”不应只意味着图像加文本，传感器类型和领域工作流本身也应进入模型设计。

#### [Sage-Med-Harness](https://arxiv.org/abs/2612.02356) 与 [Spectral World Renderer](https://arxiv.org/abs/2610.19520)

医疗 Agent 需要可审计组件生态，高光谱 3D 重建需要材料级显式表示。它们的共同点是把领域知识和专业数据结构嵌入系统，而不是期待通用模型仅凭提示词就掌握所有专业流程。

### 跨论文观察二：技术路线的交叉关系

本日报已逐篇覆盖 50 篇论文。为避免重复列出相同结论，这里补充几个跨论文的技术判断：

- **RoMA、MemJev、Mem-TTT、SimpleUAV** 都在回答“Agent 如何保留有用历史”，但分别选择环境扩展、递归记忆、召回监督和轻量文本/视觉历史，说明记忆并不存在单一最佳形式。
- **VideoRSI、DominoPlanner、SCENARIO、CohereWorld、WorldCompiler、WRAP** 都在把隐式生成或推理外部化为可验证对象。真正的共同瓶颈将是中间表示的表达能力和验证器覆盖率。
- **EnvOpt、OPSE、MLLM-as-an-Annotator、LegoReview** 都在生成或筛选训练数据，但验证信号的独立性是关键。若数据生成器、教师和评估器共享偏差，闭环可能不断放大错误。
- **WorldOlympiad、HandsOffBench、VESPER、VeriScope、Taught Alike, Graded Alike** 说明评测系统本身需要被审计。排行榜分数、任务完成和真实安全性不能混为一谈。

---

## 四、代码仓库核验总表

本次从 50 篇论文的 HF 元数据中识别出 38 个 GitHub 仓库链接，并逐一检查仓库可访问性、README 和根目录结构；其中 PerturbGS 原始链接发生迁移，已解析到新的官方仓库地址。仓库可访问不代表完整算法、权重和训练数据均已发布。

| 论文 | GitHub 仓库 | 核验结论 |
|---|---|---|
| Video Models as Generative Renderers | [Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) | 综述目录、数据表和网站，不是模型实现 |
| Sage-Interaction | [InternLM/Sage-Interaction](https://github.com/InternLM/Sage-Interaction) | SFT 代码、demo 和文档可读 |
| VideoRSI | [Steller-Chen/VideoRSI-code](https://github.com/Steller-Chen/VideoRSI-code) | harness、场景程序、推理和配置可读 |
| LeanWAM | [Lexie-YU/LeanWAM](https://github.com/Lexie-YU/LeanWAM) | src、训练脚本和配置可读 |
| MemJev | [jhq1234/MemJev](https://github.com/jhq1234/MemJev) | README/展示资源；代码尚未发布 |
| EnvOpt | [microsoft/EnvOpt](https://github.com/microsoft/EnvOpt) | 环境生成、演化和控制代码可读 |
| Freehand | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | src、tests、CLI 和安全文档可读；默认无 sandbox |
| OPSE | [GasolSun36/OPSE](https://github.com/GasolSun36/OPSE) | generator、distill、select、eval 可读 |
| Sage-Med-Harness | [uni-medical/Sage-Med-Harness](https://github.com/uni-medical/Sage-Med-Harness) | 组件生态、CLI、schema 和 services 可读 |
| EvalOpt | [microsoft/EvalOpt](https://github.com/microsoft/EvalOpt) | evaluator evolution 和 preference mining 可读 |
| DominoPlanner | [inFaaa/DominoPlanner](https://github.com/inFaaa/DominoPlanner) | benchmark 公开；训练和 PhyHarness 代码待发布 |
| DOMINO | [CMLab-Korea/arXiv-DOMINO](https://github.com/CMLab-Korea/arXiv-DOMINO) | 仅项目说明；实现代码待发布 |
| InsightPro | [Einsia/InsightPro](https://github.com/Einsia/InsightPro) | 数据、workflow、benchmark 和工具可读 |
| ProxyVerse-15K | [Garfield-kh/ProxyVerse-15K](https://github.com/Garfield-kh/ProxyVerse-15K) | p2v、v2p、工具和数据说明可读 |
| LegoReview | [LegoX/LegoReview](https://github.com/LegoX/LegoReview) | 数据构建、训练、评测代码可读 |
| WorldOlympiad 2.0 | [alibaba-damo-academy/WorldOlympiad](https://github.com/alibaba-damo-academy/WorldOlympiad/tree/v2) | v2 分支代码、skills、tests 和评测资源可读 |
| RoboEscape | [FudanCVL/RoboEscape](https://github.com/FudanCVL/RoboEscape) | 仿真、关卡、机器人接口和评测代码可读 |
| DuoEdit | [jiayi-wu-umd/DuoEdit](https://github.com/jiayi-wu-umd/DuoEdit) | pipeline、conditioning 和推理入口可读 |
| SCENARIO | [Hammour-steak/SCENARIO](https://github.com/Hammour-steak/SCENARIO) | 训练、推理、benchmark 和评测脚本可读 |
| RoMA | [vlm-as-policy/RoMA](https://github.com/vlm-as-policy/RoMA) | 项目文档可读；训练和推理代码仍在 release plan |
| LiveCraft | [livecraft-benchmark/livecraft](https://github.com/livecraft-benchmark/livecraft) | core、tasks、harbor 和脚本可读 |
| LIFE-VLR | [Sammy20207109/LIFE-VLR](https://github.com/Sammy20207109/LIFE-VLR) | LVR/MONET 训练代码和配置可读 |
| GROW | [dahlian00/GROW](https://github.com/dahlian00/GROW) | README；代码和数据集待发布 |
| MLLM-as-an-Annotator | [kaist-cvml/MLLM_as_an_Annotator](https://github.com/kaist-cvml/MLLM_as_an_Annotator) | annotation、self-teacher、loss 和 train 代码可读 |
| SniffQA | [EmPACTLab/SniffQA](https://github.com/EmPACTLab/SniffQA) | README、样例数据和网站资源；完整数据待发布 |
| SAM1K | [FudanCVL/SAM1K](https://github.com/FudanCVL/SAM1K) | 冻结 SAM 适配、window tracker 和评测代码可读 |
| Stable3R | [venite-xjc/Stable3R](https://github.com/venite-xjc/Stable3R) | 模型、适配器、评测和 CLI 可读 |
| Manina-4B-HD-1.0 | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | 相关端侧 Agent/硬件集成可读；模型权重另在 Hugging Face |
| SimpleUAV | [beilu-zhuma/SimpleUAV](https://github.com/beilu-zhuma/SimpleUAV) | src、配置、测试和运行说明可读 |
| Agent2Figure | [Enderfga/Agent2Figure](https://github.com/Enderfga/Agent2Figure) | compiler、spec、audit、render 和 tests 可读 |
| One Offset | [knoveleng/one-offset](https://github.com/knoveleng/one-offset) | pipeline、数据、结果和形式化分析可读 |
| PoolBot | [Alice-in-oven/PoolBot](https://github.com/Alice-in-oven/PoolBot) | planner、物理环境、机器人策略和测试可读 |
| PerturbGS | [CMLab-Korea/arXiv-PerturbGS](https://github.com/CMLab-Korea/arXiv-PerturbGS) | 原始仓库迁移，已核验新地址 |
| GroupRef | [GroupRef/GroupRef](https://github.com/GroupRef/GroupRef) | 评测工具可读；未见完整训练实现 |
| Fast 4-bit KV-Cache | [thomaszhang2661/kv4-hopper](https://github.com/thomaszhang2661/kv4-hopper) | CUDA kernel、vLLM plugin、benchmark 和精度脚本可读 |
| VeriScope | [zwpride/VeriScope](https://github.com/zwpride/VeriScope) | benchmark、执行脚本、judge prompts 和结果可读 |
| Taught Alike, Graded Alike | [liyu2195/taught-alike-graded-alike](https://github.com/liyu2195/taught-alike-graded-alike) | 数据、训练记录、论文脚本和重算工具可读 |
| Spectral World Renderer | [ming053l/Spectral-World-Renderer](https://github.com/ming053l/Spectral-World-Renderer) | 3D abundance 表示、配置和测试可读 |

**未发现可核验的官方 GitHub 仓库链接：** CohereWorld、DiffRAC、VaRL、Mem-TTT、Endogenous Forgetting in RL Post-Training、ReWorldBench、Rattan、WorldCompiler、VESPER、OnQue、WRAP、HandsOffBench。项目页或论文页可访问不代表源代码已公开。

## 五、产业机会与研发建议

### 建议优先投入的方向

1. **可验证世界模型接口。** 将对象状态、几何关系、动作轨迹和物理事件定义成可执行 schema，再把生成模型作为外观渲染器。VideoRSI、DominoPlanner、CohereWorld 和 WorldCompiler 可以作为技术路线参考。
2. **Agent 训练环境与评估器的闭环优化。** 研发团队可以借鉴 EnvOpt 的行为地图、EvalOpt 的人类偏好挖掘，以及 LegoReview 的历史数据验证，建立自己的训练—评测闭环。
3. **长期记忆和状态更新。** 对仓储、巡检和桌面 Agent，优先评估 MemJev、Mem-TTT、OnQue 和 WorldCompiler 的固定容量记忆、召回监督及显式状态转移设计。
4. **高吞吐推理系统。** 如果业务运行在 Hopper GPU，KV4 的 4-bit kernel 值得做小规模压测；若涉及大规模实例分割，SAM1K 的局部窗口和共享背景计算值得评估。
5. **领域多模态数据。** 农业、医疗、嗅觉和高光谱方向的研究显示，专业传感器与领域流程能产生通用模型难以替代的优势。

### 未来 2–4 周建议跟踪的验证问题

- VideoRSI 的程序级 verifier 是否能迁移到非 Three.js 场景、Blender 和机器人仿真？
- CohereWorld 的跨动作和回环一致性奖励是否能扩展到动态物体、交互物体和更长时间跨度？
- RoMA 的 5,000 个合成环境能否覆盖真实硬件的接触、摩擦和传感器噪声？
- Mem-TTT 的高成功率能否在更多机器人平台和更长 episode 上复现？
- EnvOpt 的收益是否能在企业私有工具、真实 API 和未见业务流程中保持？
- KV4 的 4-bit cache 在 100K–200K context 下能否保持可接受的任务精度，而不只是 token throughput？
- Taught Alike, Graded Alike 的 recusal 排名能否在不同评估供应商和真实生产任务中稳定提高人类一致性？

## 六、研究优先级建议

| 方向 | 研究价值 | 工程成熟度 | 建议 |
|---|---|---|---|
| Agent harness / 环境 / evaluator 优化 | 很高 | 中高 | 近期可开展复现和内部试点 |
| 长期记忆与状态更新 | 很高 | 中 | 选择业务任务做 A/B 验证 |
| 可验证世界模型 | 很高 | 中低 | 作为中长期核心技术路线 |
| 机器人环境扩展与闭环控制 | 很高 | 中低 | 先做仿真—真实迁移评估 |
| KV cache / SAM 大规模跟踪 | 高 | 高 | 适合工程团队快速验证 |
| 专业多模态传感器融合 | 高 | 中低 | 结合垂直行业数据做 PoC |
| 自动科研 idea generation | 中高 | 低 | 先做研究辅助，不宜自动决定立项 |

## 七、数据质量、限制与阅读说明

- 当日 HF Daily Papers 日期目录返回 **50 篇记录**，本报告覆盖全部 50 篇，不把论文的 arXiv 首次提交日期误当作榜单日期。
- 本轮读取了全部论文的 HF 元数据和可访问的正文/摘要，并对重点论文进一步分段核对方法、实验和结论。
- **并非每篇论文都能从 HF 镜像取得完整全文。** 对只返回摘要或简短页面的论文，报告以摘要、项目 README 和公开代码结构交叉核验，并明确标注缺少的实验数字；没有把未读到的细节写成已确认事实。
- 38 个仓库链接均做了可访问性、README 和根目录检查；对关键仓库进一步查看了核心源代码文件或实现目录。仓库可访问不代表已独立运行代码。
- 本次没有独立训练、重新跑 benchmark 或复现论文全部结果。表格中的数字均为论文或项目方公开报告值，不应理解为本报告完成了独立复现。
- 某些结果可能受特定模型版本、GPU、仿真器、评估器或数据划分影响，实际采购或产品化前应先按目标环境复测。

## 八、总体判断

今天最值得重视的变化，不是又出现了多少个新模型，而是研究者开始把“模型能力”拆解成可观察、可操作、可验证的系统部件：场景状态可以编译，动作轨迹可以恢复，训练环境可以演化，评估器可以被审计，记忆可以独立训练，推理内核也可以针对硬件重新设计。

如果要从这 50 篇论文中提炼一条最有产业价值的主线，我会选择：**以可验证中间表示为基础，构建能持续记忆、执行和自我修正的 Agent 系统。** 这条路线既能连接世界模型和具身智能，也能连接软件工程、企业自动化与专业多模态应用。短期最容易落地的是 Agent harness、评估器和推理效率；真正决定下一阶段上限的，则是可验证世界状态与长期任务执行能力。

---

*报告日期：2026-12-02*  
*目标仓库：TianZH-XJU/daily-papers*  
*目标路径：reports/2026-12-02-daily-research-intelligence.md*
