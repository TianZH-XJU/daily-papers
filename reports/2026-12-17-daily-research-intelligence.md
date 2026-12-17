# 每日技术情报观察｜2026-12-17

> **采集口径**：通过 Hugging Face Daily Papers 的日期筛选接口读取 `2026-12-17`，共返回 **28 篇**，`hasMore=false`，无后续分页。这里的“今日”指 HF Daily Papers 收录日期，并非论文首次发表日期；本批论文的 arXiv 发布时间从 12 月 4 日到 12 月 17 日不等。
>
> **证据边界**：28 篇的官方收录元数据、摘要及可用的 AI summary 已核对；对重点论文读取了可用 HTML 全文。代码仓库检查以公开 README 为主，抽查了 10 个明确链接的仓库。未执行训练、推理或完整复现实验；未提供代码链接的论文不推断其一定没有代码。作者报告结果均非本报告独立复现。

## 一、今日概览

今日 28 篇的重心相当清晰：具身智能与世界—动作模型、长时程智能体、视频生成/理解、视觉表示与生成效率占据主要位置。值得注意的变化不是“模型更大”这一条老路线，而是研究者越来越具体地处理系统在持续运行时的状态、反馈与风险：机器人要知道何时停止，视频模型要管理远距离历史，智能体要在执行中修订工具链，云基础设施也开始被建模为可预测、可干预的动态系统。

最值得优先跟进的论文是 **PLAMI、Embodied-SafeWorld、Cardea、VideoFoundry、Toy Challenge、Digital World Models**。它们分别从执行恢复、人本安全、想象依赖调节、数据闭环、主动探索能力和基础设施预测切入，问题定义都比较贴近真实部署。

## 二、逐篇论文评审

以下每篇均按九个观察维度压缩呈现：问题、启发、方法、特点、实验设计、结果、结论、产业价值、独立评价。对未取得全文的论文，方法与实验部分以摘要为依据，明确保留证据边界。

### 1. What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction
- 论文：[arXiv 2612.11568](https://arxiv.org/abs/2612.11568)｜[HF](https://huggingface.co/papers/2612.11568)｜[代码](https://github.com/Linxi000/attention-misalignment)
- **问题**：助手回答虽然相关，却常把用户当前最关心的信息埋在长回复中，造成多轮协作摩擦。
- **启发**：人类协作依赖对伙伴即时注意焦点的预判；对话系统也应预测“此刻用户最想知道什么”，而不只是预测下一个 token。
- **方法**：提出 User Attention Prediction 任务，构建 40,375 轮真实多轮对话基准，以用户后续回复显式关注点作为监督信号。
- **特点**：关注回复内部的焦点位置，而非简单的回复相关性、简洁度或长期用户画像。
- **实验设计**：比较不同 LLM、用户画像/记忆/个性化框架及 SFT；另做多轮控制实验，检验前置用户焦点信息对任务完成的影响。
- **结果**：模型在回复中段焦点预测的 top-1 命中率均低于 46%；近半数轮次焦点出现在回复结束前，焦点之后新增内容的主动采纳率低于 1%。准确前置焦点可减少对话轮次并恢复任务完成。
- **结论**：即时注意力对齐是独立于通用模型能力的难题，长期记忆和更强模型并不能自然解决。
- **产业贡献**：为智能客服、代码助手、企业 Copilot 的信息排序、分段呈现和主动摘要提供新评测目标。
- **独立评价**：任务定义很有产品价值，但“后续追问焦点”只是用户注意力的代理变量，不能完整代表用户是否阅读、理解或信任了内容。建议补充眼动/阅读行为或真实界面实验，并检查不同用户群体的公平性。
- **代码核验**：README 展示数据集、任务定义、Apache-2.0 许可与 Quickstart 入口；本次核验了项目说明，未运行完整评测。

### 2. Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video Generation
- 论文：[arXiv 2612.25958](https://arxiv.org/abs/2612.25958)｜[HF](https://huggingface.co/papers/2612.25958)｜[代码](https://github.com/DAGroup-PKU/PixVerse-Omni)
- **问题**：长时、多镜头、跨模态参考的视频生成面临时空注意力成本、角色一致性、因果合理性与音画协同难题。
- **启发**：把生成、编辑和多模态参考统一到一个主干，并让稀疏计算与硬件执行协同设计，可能比堆叠多个任务专用模型更高效。
- **方法**：PixVerse Omni-One 使用 Flow-Adaptive Sparse Attention、Pix-MoE、双分支细节/全局建模，以及渐进式多模态训练。
- **特点**：支持最长 90 秒、2K 输出、最多 40 个镜头，并接收图像/视频/音频参考；强调模型与推理引擎共同设计。
- **实验设计**：在 Artificial Analysis Video Arena、V-Pitfalls、RBench 等评测生成质量、物理合理性、因果事件推进和偏好表现；比较全精度与稀疏/低精度推理成本。
- **结果**：作者报告最高 99% 视频注意力稀疏度，服务计算成本较全精度基线降低约 60%；在 2026-12-15 公榜上文本生成视频两条赛道排名第一，V-Pitfalls 三评审聚合六维度排名第一。
- **结论**：高分辨率长视频的竞争已从单纯生成质量扩展到长上下文调度、物理因果与服务栈效率。
- **产业贡献**：面向广告、影视预演、商品内容和多语种营销素材，提供统一生成/编辑能力的工程路线。
- **独立评价**：指标非常亮眼，但论文主体是厂商技术报告，排行榜和自建 V-Pitfalls 都需要关注评审偏差、提示词覆盖与可重复性。应要求公开模型权重、推理代码、第三方盲测及真实用户制作成本。
- **代码核验**：README 有架构、评测图和模型介绍；部分展示带有产品发布性质，不能据此认定完整训练代码已开放。

### 3. Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses
- 论文：[arXiv 2612.21769](https://arxiv.org/abs/2612.21769)｜[HF](https://huggingface.co/papers/2612.21769)
- **问题**：VQ tokenizer 的最近邻量化不可导，传统 codebook/commitment 辅助损失与最终重建目标方向不一致。
- **启发**：既然最终评价的是重建质量，码本更新也应直接受到重建损失梯度的影响。
- **方法**：PPVQ 通过编码特征距离上的 Gaussian kernel，把重建梯度传给每个码；有益码被拉近，有害码被推远。
- **特点**：用单一重建目标替代两类辅助损失，并促进码本全量利用。
- **实验设计**：在 ImageNet 256×256 上替换 FVQ/IBQ 量化器，比较不同码本大小的 rFID；再比较类别条件 AR 生成和 tokenizer-generator 联合训练。
- **结果**：作者报告各测试码本规模下 rFID 均下降；与 IBQ 相比，GEAR 联合训练 gFID 降低 18–30%。
- **结论**：码本学习应与下游重建目标保持梯度一致，而不只是优化编码空间距离。
- **产业贡献**：可能改善离散视觉 token 的质量，为自回归图像生成和统一多模态 token 化提供更稳定基础。
- **独立评价**：思路直接且有解释力；需继续评估 kernel 带宽、码本规模、训练稳定性和高分辨率/视频迁移。HF 本次未列出作者 GitHub 仓库，不能将“未列出”当作没有实现。

### 4. Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI
- 论文：[arXiv 2612.21936](https://arxiv.org/abs/2612.21936)｜[HF](https://huggingface.co/papers/2612.21936)｜[项目页](https://safeai-lab-x.github.io/embodied-safeworld)
- **问题**：传统机器人安全多关注碰撞、力矩和运动约束，却可能忽略任务和环境造成的人身、财产、隐私等真实伤害。
- **启发**：物理上合规不等于对人无害；安全判断必须把任务意图、环境上下文和延迟后果纳入。
- **方法**：构建危险世界生成流程、ESW-Vista 行为生成基准、ESW-Arena 仿真执行基准，并加入动态自进化 red teaming。
- **特点**：覆盖 9 类风险、6 个任务维度，包含直接/伪装、即时/延迟、短/长时程危险。
- **实验设计**：21.6K 对安全/危险任务；在 23 个模型、4 类模型家族上测试生成行为和仿真执行，并以模型反馈迭代危险场景。
- **结果**：作者报告 23 个模型普遍存在人本安全缺陷；全文对比显示其风险覆盖维度较既有基准更广。
- **结论**：具身安全应从机器约束扩展到人本后果，并需动态红队而非只依赖静态题库。
- **产业贡献**：可用于家用机器人、仓储、工业协作与服务机器人上线前的风险审计。
- **独立评价**：这是今日最重要的安全评测工作之一。合成场景规模大并不等于真实风险覆盖充分，危险机制的标注质量、仿真到现实的差距，以及风险严重度校准都需要外部验证。
- **代码核验**：有项目页；本次未确认可公开获取的完整代码仓库，因此不声称完成代码审查。

### 5. Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space
- 论文：[arXiv 2612.23913](https://arxiv.org/abs/2612.23913)｜[HF](https://huggingface.co/papers/2612.23913)｜[项目页](https://zyshan0929.github.io/Cosmos-Latent-Policy)
- **问题**：世界—动作模型每次控制都生成未来视频，训练成本和动作延迟较高。
- **启发**：视频生成器的条件 latent 已包含运动先验，策略未必需要真的解码出未来帧。
- **方法**：冻结 Cosmos3-Nano 主干，先训练约 1M 参数的 latent gateway，再用轻量 action expert 读取语义 query state 和视觉 state 学习动作。
- **特点**：把世界模型从显式视频生成器转成潜在动作先验提供者；跨 embodiment 中期训练。
- **实验设计**：LIBERO-Plus、SimplerEnv、LIBERO、RoboTwin 2.0 与五项真实机器人任务，比较成功率、扰动鲁棒性、FLOPs、GPU 小时和动作块延迟。
- **结果**：作者报告 LIBERO-Plus 88.1%、LIBERO 99.1%、RoboTwin 2.0 90.8%；真实任务平均成功率 81.0%，最佳基线 54.5%；匹配 SimplerEnv 成功率时后训练 FLOPs/GPU 小时分别减少约 2.7/1.9 倍，动作块延迟最高降低 5 倍。
- **结论**：世界模型的潜在状态可以直接服务控制，显式生成视频不是唯一接口。
- **产业贡献**：有望降低机器人基础模型部署成本，让视频预训练知识更直接地转化为控制能力。
- **独立评价**：结果强，但关键问题是 latent gateway 是否真正保留了对未见动力学的因果预测，而不只是压缩动作相关特征。需要更多跨机器人、跨相机和真实扰动测试。
- **代码核验**：HF 记录提供项目页但未列 GitHub 地址；全文可读，未取得可检查实现。

### 6. BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization
- 论文：[arXiv 2611.09218](https://arxiv.org/abs/2611.09218)｜[项目页](https://johan-27b.github.io/boxbox-website/#perfrace)
- **问题**：离线优化的 agent harness 难以应对长时间开放式软件优化任务中不断出现的新瓶颈。
- **启发**：任务运行过程中的新经验应能反过来修改执行框架，而非只用于下一次任务。
- **方法**：提出 PerfRace 与 BOXBOX，允许 agent 在执行中修订 harness，并由内核热重载而保留运行上下文。
- **特点**：把 harness 优化从离线准备改为任务内递归改进。
- **实验设计**：在匹配测试时间预算下，与 Frozen Harness、离线 Harness Evolution、Harness Scaling 对比长期软件性能优化。
- **结果**：作者报告 Speedup@4h 达 1.70×，强基线为 1.54×。
- **结论**：持续运行任务中的在线经验可改善工具/流程配置。
- **产业贡献**：适合持续性能调优、自动化工程维护和长周期代码优化 agent。
- **独立评价**：需要关注在线修改引入回归、评测泄漏和资源消耗；“更快”应同时报告正确性、稳定性与回滚成本。HF 未列 GitHub 仓库，当前仅摘要/项目页级证据。

### 7. VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation
- 论文：[arXiv 2612.26190](https://arxiv.org/abs/2612.26190)｜[HF](https://huggingface.co/papers/2612.26190)｜[代码](https://github.com/mlvlab/VideoFoundry)
- **问题**：VideoLLM 适配新领域时，视频收集和标注成本高，固定数据池与固定标注策略难以针对目标模型改进。
- **启发**：数据引擎应利用目标模型验证反馈，同时调整“找什么视频”和“如何标注”。
- **方法**：Video Collector 从 YouTube 检索视频并根据 verifier 反馈改写查询；Video Annotator 依据目标 VideoLLM 的验证表现更新标注策略。
- **特点**：收集与标注形成闭环，验证集由自采数据构成，不直接使用 benchmark 视频或标注。
- **实验设计**：两种 VideoLLM、六个跨机器人、医疗、异常检测领域基准，与固定策略/预收集视频的 agentic pipeline 及人工标注比较。
- **结果**：作者报告相对人工标注性能高 10.9%，成本低 10.3 倍、速度快 6.9 倍。
- **结论**：数据工程可以成为面向目标任务自适应优化的 agent 系统。
- **产业贡献**：对垂直视频模型、工业质检、医疗影像视频和机器人数据管线有直接价值。
- **独立评价**：闭环设计很有潜力，但 YouTube 数据的版权、隐私、来源偏差和验证器偏差不可忽略；需要公开数据筛选规则、去重和许可审计。
- **代码核验**：README 明确说明 collector/annotator/verifier 流程；代码与模型当时标注为 coming soon，README 还提供项目页和演示，故本次属于文档核验而非完整可运行代码审查。

### 8. Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation
- 论文：[arXiv 2612.26075](https://arxiv.org/abs/2612.26075)｜[HF](https://huggingface.co/papers/2612.26075)｜[代码](https://github.com/PolyU-VCLab/StreamDuo)
- **问题**：流式视频系统需要在固定记忆预算下兼顾历史回忆与实时细节感知，两者可能互相干扰。
- **启发**：历史语义摘要与当前原始帧提供互补而非同质的信息。
- **方法**：StreamDuo 使用 History teacher（紧凑片段字幕）和 Realtime teacher（近期帧），通过证据路由把两者蒸馏到统一 student。
- **特点**：把长期记忆压缩成语义，而不是无限保留原始帧；当前视觉细节仍由近期帧承担。
- **实验设计**：在 OVO-Bench、StreamingBench 对比 recent-frame、流式记忆模型和在线视频 agent。
- **结果**：作者报告显著超过近期帧基线、流式记忆模型和在线 agent；摘要未给出统一绝对增益数字。
- **结论**：流式理解需要把“记住过去”和“看清现在”分工处理。
- **产业贡献**：适合实时监控、会议助手、运动分析和长视频交互。
- **独立评价**：架构简洁且切中资源矛盾。仍需测试字幕摘要错误如何污染长期记忆，以及时间戳、事件边界和突发事件是否被压缩丢失。
- **代码核验**：README 有模型、数据、训练、评估和安装入口，并链接 4B/8B 模型与数据集；本次检查 README，未执行环境安装。

### 9. Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?
- 论文：[arXiv 2612.26079](https://arxiv.org/abs/2612.26079)｜[HF](https://huggingface.co/papers/2612.26079)｜[代码](https://github.com/bijiaxihh/Toy-Challenge)
- **问题**：现有视觉基准常测静态识别，或把基本动作与复杂知识、长程规划和机器人运动学混在一起。
- **启发**：儿童玩具交互可拆解出感知、控制、探索、归纳四层基础能力。
- **方法**：107 个纯视觉交互任务，划分 L1 感知、L2 控制、L3 探索、L4 归纳，不提供文字状态或奖励提示。
- **特点**：强调主动获取缺失信息和从反馈归纳规则，而非只对已有图像推理。
- **实验设计**：10 个前沿模型、22 种推理配置，统一 40 轮预算、每步输出限制并重复运行。
- **结果**：作者报告 GPT-6.2 Astra High 从 L1 的 100% 降至 L4 的 60.5%；10 个模型中有 6 个 L4 低于 15%。增加 test-time reasoning 对信息使用的帮助明显大于信息获取。
- **结论**：当前 agent 的核心短板仍是主动探索、验证物理结果和基于反馈归纳规则。
- **产业贡献**：为 GUI agent、机器人和交互式多模态 agent 提供更基础的能力诊断。
- **独立评价**：任务设计很有诊断价值，但玩具仿真与真实物理交互仍有差距；需检验不同视觉输入、动作接口和随机种子对结果的影响。
- **代码核验**：README 公开 107 项任务、oracle 解、验证器、容器镜像、Agent 接口和详细分层结果，复现入口较完整。

### 10. AuraWorld: An Agent Harness for Self-Evolving Code to World
- 论文：[arXiv 2612.26709](https://arxiv.org/abs/2612.26709)｜[HF](https://huggingface.co/papers/2612.26709)｜[代码](https://github.com/NoizAI/AuraWorld)
- **问题**：代码驱动世界模型中，程序化世界与视频渲染器之间存在视觉保真度和控制一致性鸿沟。
- **启发**：创建世界的 coding agent 也应负责观察渲染偏差、修正代理数据并迭代专属渲染器。
- **方法**：从单张参考图构建可执行世界与任务代理，迭代生成 proxy-video 对，由 agent 审查修复并训练 world-specific LoRA。
- **特点**：每个世界拥有专属 renderer，训练数据由世界构建和评审过程逐轮产生。
- **实验设计**：比较代码驱动与交互式视频世界模型，在控制保真度、世界一致性和总体质量上评估，并分相机运动子集分析。
- **结果**：作者报告在三类评估器上，完整测试集与相机运动子集总体均排名第一；摘要未给统一绝对数值。
- **结论**：世界生成可被视为一个由程序、代理视频、渲染器和 agent 共同优化的闭环。
- **产业贡献**：有望用于可控游戏世界、虚拟拍摄、仿真场景和交互式内容制作。
- **独立评价**：闭环有意思，但 renderer 专属 LoRA 可能过拟合有限代理任务；需测跨任务、跨视角、物理规律和长时状态一致性。
- **代码核验**：README 已标注论文、代码、四个 world-specific LoRA checkpoint 发布，并展示 Scene Builder、Planner、Proxy Builder、Reviewer/Proposer 流程；本次为 README 核验。

### 11. Grounding Dexterous World Action Models in Physical Representations
- 论文：[arXiv 2612.24998](https://arxiv.org/abs/2612.24998)｜[HF](https://huggingface.co/papers/2612.24998)｜[代码](https://github.com/Sage-PhysicalAI/Sage-DexMan)
- **问题**：并行夹爪的图像运动较容易对应动作，但灵巧手的关节动作通过手—物接触和指节运动间接体现，纯像素监督存在歧义。
- **启发**：把视频—动作关系分解成可验证的物理中间变量，而非让网络隐式猜测。
- **方法**：Sage-DexMan 联合预测视频、手物 3D 点流、运动学手拓扑和机器人动作，以相机投影、局部 3D 运动、正向运动学约束相邻环节。
- **特点**：每个关节指令都要与手和物体的运动对应起来。
- **实验设计**：22 项仿真与 6 项真实灵巧操作任务，对比 VLA/WAM 基线。
- **结果**：作者报告平均成功率较最强基线在仿真提升 5.6 个百分点、真实环境提升 16.7 个百分点。
- **结论**：灵巧操作需要结构化物理表示补足视觉—动作之间的欠定映射。
- **产业贡献**：面向精细装配、工具使用和复杂抓取。
- **独立评价**：物理中间表示合理，但多传感器/几何估计误差可能沿链条传播；需要报告标定误差、遮挡鲁棒性和跨手型迁移。
- **代码核验**：HF 列出 Sage-DexMan 仓库；本次未成功取得其 README 内容，故只核验到仓库链接，不对代码完整度作结论。

### 12. Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- 论文：[arXiv 2612.10899](https://arxiv.org/abs/2612.10899)｜[HF](https://huggingface.co/papers/2612.10899)｜[代码](https://github.com/adamcwan/mathes)
- **问题**：单视图 3D 重建容易产生空间不一致、细节缺失和物理不合理；固定流水线限制 coding agent 灵活调用专用模块。
- **启发**：把 3D 工具做成可组合的标准模块，并从失败修复中积累可复用策略。
- **方法**：多 3D 子 agent 编排工具砖块、审查结果并回传几何证据；evolving advisor 总结历史问题与修复经验。
- **特点**：主 agent 负责决策，子 agent 负责模块组合与验证，策略库跨任务演化。
- **实验设计**：在 Mathes-Bench 比较 GPT-6 Astra、不同基础模型和不同 coding harness。
- **结果**：作者报告多项指标优于 GPT-6 Astra，并能跨基础模型泛化；摘要未提供具体分数。
- **结论**：3D agent 的进步不仅取决于底模，也取决于工具编排与经验沉淀。
- **产业贡献**：可用于商品建模、数字孪生、资产生成和场景重建。
- **独立评价**：模块化便于扩展，但系统结果可能依赖工具库覆盖与 advisor 的经验质量；需与强单体 3D 模型在同等工具/算力条件下比较。
- **代码核验**：HF 提供 GitHub 链接；本次未逐文件审查。

### 13. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis
- 论文：[arXiv 2612.27231](https://arxiv.org/abs/2612.27231)｜[HF](https://huggingface.co/papers/2612.27231)
- **问题**：VAE 的高保真重建与 latent 对扩散建模的友好性之间存在张力。
- **启发**：不仅 clean latent 的语义结构重要，扩散过程中被噪声污染的 latent 也需要保持可用语义。
- **方法**：提出 Noisy Latent Alignment，以 semantic denoiser 将 noisy latent 对齐预训练表示，并处理信息投机、高噪声偏置、clean-target 混淆和通道不平衡。
- **特点**：目标表示可按文本、运动、人脸、手部等理解任务选择或组合。
- **实验设计**：比较图像、视频及语音等模态 VAE 的重建—可扩散性边界，与社区 VAE 对比。
- **结果**：作者报告图像和视频的上界显著提高，并可扩展到语音；摘要未给具体数值。
- **结论**：扩散友好性应在 noisy latent 空间直接优化。
- **产业贡献**：可提升多模态生成系统的 tokenizer/VAE 组件质量。
- **独立评价**：方向有潜力，关键是确认改进并非来自更强语义教师或额外训练预算；需要统一参数量、数据与推理成本比较。未在 HF 条目中找到明确代码链接。

### 14. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation
- 论文：[arXiv 2612.27215](https://arxiv.org/abs/2612.27215)｜[HF](https://huggingface.co/papers/2612.27215)｜[代码](https://github.com/NVlabs/fastgen)｜[项目页](https://research.nvidia.com/labs/genair/causal-pdd)
- **问题**：自回归分块视频生成长时间运行时容易视觉漂移，KV 历史不断增长。
- **启发**：因果教师提供正确的时间轨迹，双向教师提供更充分的窗口分布，两种监督可以互补。
- **方法**：Causal PDD 单阶段蒸馏，同时匹配因果教师的 chunk trajectory 与双向教师的 window distribution；增加可学习 KV 压缩和历史选择器。
- **特点**：兼顾实时因果生成、样本多样性与长程历史检索。
- **实验设计**：文本视频、相机控制图生视频、深度条件视频到视频；重点检查长时间一致性与视角重访。
- **结果**：作者报告达到所测任务的 SOTA 和实时长程一致性，摘要未列出具体延迟/质量数值。
- **结论**：长视频生成需同时处理蒸馏目标与历史记忆压缩。
- **产业贡献**：适合实时视频交互、长镜头生成和流式视频工具。
- **独立评价**：双教师蒸馏的成本与 teacher 误差值得核算；KV 压缩需检查远距离小物体、角色身份和镜头回访是否受损。
- **代码核验**：有 NVlabs GitHub 项目入口；本次未读取其 README，暂不评价实现成熟度。

### 15. PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering
- 论文：[arXiv 2612.22300](https://arxiv.org/abs/2612.22300)｜[HF](https://huggingface.co/papers/2612.22300)｜[代码](https://github.com/zju3dv/PoseSpecGS)
- **问题**：不同传感器的成像光谱响应不同，且相机位姿不准，导致多模态新视角重建难以共享紧凑场景表示。
- **启发**：把传感器差异表示为光谱响应算子，并以 RGB 几何结构辅助对齐其他模态相机。
- **方法**：Spectrum-Response Rendering 用共享 Gaussian 光谱特征合成模态图像；Cross-Modal Alignment 将辅助相机注册到 RGB SfM 框架并联合优化位姿与场景。
- **特点**：无需已知 rig 外参或同步帧对应；支持静态和时间条件重建，并可从 RGB 监督迁移到多模态。
- **实验设计**：多模态新视角合成，比较重建质量、存储、训练迭代和零样本迁移。
- **结果**：作者报告在所测基准达到 SOTA，存储更小、训练迭代更少；摘要未列数值。
- **结论**：跨传感器场景可通过共享几何/光谱表示统一建模。
- **产业贡献**：适合机器人感知、自动驾驶、多光谱测绘与工业检测。
- **独立评价**：关键风险在于跨模态曝光、动态物体和非刚性场景；应增加真实异步采集与低质量位姿测试。
- **代码核验**：HF 给出 ZJU3DV 仓库与项目页；未运行代码。

### 16. JevAgent: Bringing Decision Models into Agent Systems
- 论文：[arXiv 2612.26255](https://arxiv.org/abs/2612.26255)｜[HF](https://huggingface.co/papers/2612.26255)｜[代码](https://github.com/taoszhang/JevAgent)
- **问题**：依赖逐 token CoT 的 agent 决策延迟高，不适合需要快速响应的交互环境。
- **启发**：部分交互决策可以压缩为一次前向传播的直接动作选择，而非每步显式生成长推理。
- **方法**：把 VLM 词表头替换为线性决策头，先做通用视觉语言微调，再用专家轨迹单步决策训练，最后用任务奖励 RL 优化长程策略。
- **特点**：System-1 式低延迟动作决策，并以重要性采样降低策略更新成本。
- **实验设计**：BALROG 六款游戏，以及 AndroidControl、AndroidWorld 移动 GUI 任务。
- **结果**：作者报告在六款 BALROG 游戏中四款排名第一，并在移动 GUI 的 step accuracy 与 task success 上超过所比较 agent。
- **结论**：快速决策头可补充而非完全替代显式推理型 agent。
- **产业贡献**：适合移动端自动化、实时 GUI 控制和高频交互机器人。
- **独立评价**：单步反应快不代表长程目标稳定；应检查错误恢复、分布外 UI 变化与何时需要切回 System-2 推理。
- **代码核验**：HF 列出 GitHub 链接，本次未检查 README 内容。

### 17. Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models
- 论文：[arXiv 2612.25599](https://arxiv.org/abs/2612.25599)｜[HF](https://huggingface.co/papers/2612.25599)｜[项目页](https://zhusq20.github.io/LoopMechanism/)
- **问题**：循环 Transformer 增加 loop 数量后，是否等价于增加隐式推理步骤？
- **启发**：应直接观察每轮 hidden state 与 next-token 预测，而不是从最终准确率反推计算过程。
- **方法**：研究五个模型家族、八个开源模型，逐 loop 分析预测、隐藏状态，并做状态干预和匹配计算量 CoT 对照。
- **特点**：区分组合式计算与预测精炼两种机制。
- **实验设计**：统计 token 保持/替换比例、准确率随 loop 饱和曲线，并比较 CoT 长度、speculative decoding 与跨 loop KV 共享。
- **结果**：后续 loop 对 42–68% token 保持 top-1 并提高概率，仅 3–22% 替换 top token；匹配算力下增加 CoT 长度通常比增加 loops 更能提升推理准确率。
- **结论**：loop 并非普遍一轮对应一步推理，更多时候是在精炼已有预测；但在限制显式推理长度时仍有压缩价值。
- **产业贡献**：为循环模型推理预算、提前退出和 KV 复用提供机制证据。
- **独立评价**：机制分析扎实，但模型家族和任务覆盖有限；需要扩展到闭源模型及工具调用场景，并检验 loop 机制在多步规划中的作用。
- **代码核验**：有项目页，HF 未列 GitHub 仓库。

### 18. Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies
- 论文：[arXiv 2612.19947](https://arxiv.org/abs/2612.19947)｜[HF](https://huggingface.co/papers/2612.19947)
- **问题**：机器人达到目标后仍继续动作，可能把已经完成的任务重新破坏；常规基准自动终止会掩盖该问题。
- **启发**：成功不应只看某一瞬间的状态，还要看动作停止后目标能否保持。
- **方法**：从 VLA 已有 hidden states 训练轻量停止头，预测 30 步物理 hold 后是否仍满足目标；用 Learn-then-Test 校准停止阈值并控制风险。
- **特点**：无需额外 Transformer 前向计算，CPU 推理低于 0.1ms，校准时显式设置风险预算。
- **实验设计**：关闭 simulator 自动成功终止，在 90 项 LIBERO/Meta-World 任务测试四种 VLA，并做 1H–3H 延长时域、未见任务和 LoRA 对照。
- **结果**：Meta-World 在线闭环中保留成功率从 26.5% 提至 35.6%，减少 rollout 时间 20.3%；另一种反事实伤害校准达 39.8%，时间减少 32.2%。LIBERO 保留率提升 0.9–3.5 个百分点，时间减少约 29.9–35.8%。
- **结论**：停止是机器人策略的一项重要能力，应与动作生成共同设计并进行风险校准。
- **产业贡献**：对家庭服务机器人、机械臂和工业自动化尤其重要，可减少过度操作和不必要能耗。
- **独立评价**：非常实用且易部署，但 30 步 hold 只是特定稳定性代理；动态环境中“停止”本身也可能有风险，需要加入安全姿态、外部扰动和人机接管策略。
- **代码核验**：HF 条目未列 GitHub 地址；全文包含较完整的实现审计和统计附录，本次未独立复现。

### 19. NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses
- 论文：[arXiv 2612.25663](https://arxiv.org/abs/2612.25663)｜[HF](https://huggingface.co/papers/2612.25663)｜[代码](https://github.com/UCSB-AI/NavRSI)
- **问题**：agent harness 自我改进时，任务效用、安全、token 与工具成本相互冲突，单目标优化容易牺牲其他指标。
- **启发**：搜索方向应由当前 Pareto frontier 决定，并把历史成功/失败转成按目标分类的经验。
- **方法**：NavRSI 使用动态 Pareto 前沿指导搜索，NavSkill 记录各目标下有效/有害的 harness 设计并指导 hook 修改。
- **特点**：关注一组可权衡的 harness，而非只追逐一个最高分配置。
- **实验设计**：四个 agent benchmark、五种底模，在匹配优化 token 预算下比较 best-harness 总分和 Pareto hypervolume。
- **结果**：作者报告整体分数与 Pareto hypervolume 均优于代表性基线，并具有跨基准泛化。
- **结论**：递归改进必须显式处理多目标，而不是把效用提升当成唯一成功标准。
- **产业贡献**：对企业 agent 平台的成本—安全—效果治理具有直接价值。
- **独立评价**：Pareto 方法合理，但目标定义、权重与评测器可能决定最终前沿；应公开各目标原始值、失败案例和人工偏好敏感性。
- **代码核验**：README 展示 Pareto-guided search、NavSkill、目标定义和结果表；本次核验 README，未运行完整 benchmark。

### 20. Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing
- 论文：[arXiv 2612.26249](https://arxiv.org/abs/2612.26249)｜[HF](https://huggingface.co/papers/2612.26249)｜[代码](https://github.com/iuiuJaon/Lorikeet)
- **问题**：全景相机数据通常需先拼接，再交给多个分别处理感知/编辑任务的模型；双鱼眼原始输入与 ERP 投影之间存在流程割裂。
- **启发**：把相机原生输入、拼接、感知和编辑统一到一个多任务生成框架，可减少专用模型链路。
- **方法**：在 ERP canvas 上做 prompt-guided generation，并用跨球面方向一致的文本生成处理全景语言任务；同时支持未拼接 dual-fisheye 和 ERP 输入。
- **特点**：13 项全景任务共享框架，无任务专用 head 或 adapter。
- **实验设计**：自建多任务数据集与公开基准，对比专用模型的重建/感知/编辑表现。
- **结果**：作者报告与专用模型相比具有竞争力；摘要未列具体指标。
- **结论**：全景视觉可由统一多任务模型处理，且输入端可进一步贴近相机原始数据。
- **产业贡献**：适合 360 相机、沉浸式媒体、巡检和全景内容制作。
- **独立评价**：统一任务减少系统复杂度，但不同任务间可能互相干扰；应单独报告拼接质量、极区畸变、跨视角文本一致性和任务负迁移。
- **代码核验**：HF 提供仓库链接；本次未读取 README，摘要称代码、模型和数据将发布，需以后续实际提交确认开放程度。

### 21. Cardea: Learning How Much Robot Policies Should Rely on Imagination
- 论文：[arXiv 2612.27229](https://arxiv.org/abs/2612.27229)｜[HF](https://huggingface.co/papers/2612.27229)｜[代码](https://github.com/UMass-Embodied-AGI/Cardea)
- **问题**：WAM 总是依赖生成的未来，video-free policy 则完全不依赖；两种固定策略都不适合所有状态。
- **启发**：想象未来的价值随任务阶段和场景变化，应学习“依赖多少”而不是只决定“用不用”。
- **方法**：在 action token 对 imagined future 的 attention logits 上加连续 imagination gate；轻量 gate policy 根据任务成功学习每个 action chunk 的 gate。
- **特点**：冻结主体模型，两个 gate 端点分别恢复 joint-modeling 与 video-free policy，中间值形成连续控制。
- **实验设计**：RoboTwin 2.0 七项困难任务和真实双臂机器人，与固定端点、固定 gate oracle、CFG 和其他适配方法比较。
- **结果**：仿真成功率 63.8%，高于最佳端点 59.7% 和 best-of-three 固定 gate oracle 61.3%；真实机器人 45%，固定策略为 25%/30%。
- **结论**：世界模型的价值取决于状态，策略应学会动态调节对预测未来的信任。
- **产业贡献**：可提高复杂操作中的泛化，同时避免不可靠视频预测干扰精细动作。
- **独立评价**：机制清楚且实机结果可贵；真实实验样本量、任务覆盖和 gate 对失败状态的响应需更充分报告。README 目前主要是论文简介和引用，尚不足以证明完整实现已公开。

### 22. What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models
- 论文：[arXiv 2612.23105](https://arxiv.org/abs/2612.23105)｜[HF](https://huggingface.co/papers/2612.23105)｜[代码](https://github.com/choiszt/context-for-vla)
- **问题**：VLM planner 给 VLA 传递额外文本时，哪些信息真正改善动作，哪些只是冗余上下文？
- **启发**：上下文应补充策略看不到或无法推断的信息，而非重复视觉中已有内容。
- **方法**：把上下文分为 perception、knowledge、memory、prediction 四层，在六类 VLA、三个基准中逐因子控制。
- **特点**：以受控实验研究“上下文内容与训练/部署一致性”，而非只提出新的 prompt 模板。
- **实验设计**：比较不同上下文来源、长度、格式与训练时是否见过；用层级 probing 检查无收益文本是否仍被编码。
- **结果**：训练时纳入 planner 全输出，在七项 RoboMME 任务上较仅指令提高 15–35 个百分点；冗余改写无稳定收益，移除训练中依赖的上下文则可能造成最高 91 点下降。
- **结论**：有效上下文应简短、动作相关、补充不可见信息，并与部署输入分布匹配。
- **产业贡献**：对 VLM-VLA 分层机器人系统的接口设计和数据训练配方很有价值。
- **独立评价**：论文的消融思路比单纯提出架构更有普适性；但 91 点下降说明策略可能形成脆弱依赖，必须加入上下文缺失/错误/延迟时的鲁棒性测试。
- **代码核验**：HF 列出 GitHub 与项目页；本次未读取 README。

### 23. Joint Hiddenness in Risk-Weighted Compute Permit Enforcement
- 论文：[arXiv 2612.25838](https://arxiv.org/abs/2612.25838)｜[HF](https://huggingface.co/papers/2612.25838)｜[代码](https://github.com/compute-permits/joint-hiddenness)
- **问题**：风险加权算力许可制度依赖开发者申报训练算力和模型风险，但两者都可能被策略性隐瞒。
- **启发**：分别针对算力造假或风险操纵设计的审计制度，未必能抵御两者同时发生。
- **方法**：建立开发者隐瞒算力/操纵风险、监管方选择审计率的博弈模型，推导不合规无利可图的条件并进行模拟。
- **特点**：将联合隐瞒作为独立威胁模型，分析罚款上限和审计成功率的作用。
- **实验设计**：理论推导加多种 concealment 成本、审计率与处罚参数的仿真。
- **结果**：作者报告单独威慑每种隐瞒的审计率，面对联合隐瞒可能失效；有限罚款且审计难以同时恢复两项信息时，可能不存在足以消除作弊动机的审计率。
- **结论**：监管设计必须针对联合策略和审计信息不完整性。
- **产业贡献**：为前沿模型算力披露、审计制度和 AI 治理提供机制分析。
- **独立评价**：问题重要，但结论依赖博弈假设、参与者效用和可审计性设定；政策使用前需与真实机构流程、保密计算和第三方审计能力结合验证。
- **代码核验**：HF 提供 GitHub 地址，本次未检查仓库文件。

### 24. Residual Ordered Action Tokenization
- 论文：[arXiv 2612.00919](https://arxiv.org/abs/2612.00919)｜[HF](https://huggingface.co/papers/2612.00919)｜[代码](https://github.com/intcomp/roat)
- **问题**：OAT 的单级有限标量量化会损失动作细节，简单扩大词表又增加预测难度。
- **启发**：保留有序前缀解码的同时，用残差补偿精度损失。
- **方法**：ROAT 由 Affine Residual Quantization 和 Interleaved Pair Modeling 组成，基础码后立即预测残差码。
- **特点**：不扩大码本词表，仍可对完整 latent 位置前缀进行 anytime 解码。
- **实验设计**：四个仿真基准和两个真实操作任务，测重建误差与闭环成功率。
- **结果**：作者报告相对 OAT 仿真平均成功率提高 9.5 个百分点；README 给出 LIBERO 55.2→65.0、RoboMimic 64.4→70.4、MetaWorld 39.7→43.7、MimicGen 31.9→50.1，均为五个 seed 的均值±标准误。
- **结论**：残差精化可以在保留渐进解码的情况下改善动作表示。
- **产业贡献**：可改善 VLA 的低延迟动作 token 接口。
- **独立评价**：结果与开源表格较具体，值得复现；但 ROAT-8 生成 16 个 token 而 OAT-8 生成 8 个 token，比较时必须把延迟/吞吐量和 prefix 语义一并纳入。
- **代码核验**：README 提供架构、训练入口、配置、结果表、checkpoint 与 dataset 链接，复现路径相对明确。

### 25. Concession Aversion: Why Skeptical Language Model Personas Reject True Claims
- 论文：[arXiv 2612.25095](https://arxiv.org/abs/2612.25095)｜[HF](https://huggingface.co/papers/2612.25095)｜[代码](https://github.com/the-hugin/persona-truth-masking-bench)
- **问题**：被设定为怀疑者的人格可能不仅反驳错误说法，也拒绝承认真命题，即使模型内部表征含有真值信息。
- **启发**：模型内部可读出的判断与最终对外表达的立场可能被 persona 约束分离。
- **方法**：研究 persona prompting、LoRA、tagless checking 指令、逐层 hidden-state 替换与权重编辑。
- **特点**：把“事实判断正确”与“语言立场承认”分开测量。
- **实验设计**：俄语/英语真假陈述，比较 base、LoRA、检查指令和表征干预，并对权重编辑做多重检验校正。
- **结果**：俄语样本中怀疑者 persona 对真命题仅承认 34/60；tagless checking 后俄语 120/120、英语 119/120 或 120/120 正确表态。权重编辑差异未通过 Holm 校正。
- **结论**：persona 可能造成表达立场偏置，而简单的检查指令在该样本上能缓解。
- **产业贡献**：对角色扮演、辩论助手、事实核查和对话安全有启示。
- **独立评价**：样本规模与语言覆盖仍有限，检查指令也可能改变语气和解释质量；应扩展到多领域事实、对抗性陈述和真实用户评价。
- **代码核验**：HF 列出基准仓库；本次未读取 README。

### 26. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- 论文：[arXiv 2612.19034](https://arxiv.org/abs/2612.19034)｜[HF](https://huggingface.co/papers/2612.19034)｜[代码](https://github.com/sarapieri/plami)
- **问题**：VLA 擅长原子动作，却不善长程任务规划与失败恢复；通用 agent 直接控制机器人又带来较高推理成本。
- **启发**：让冻结 VLA 承担熟练动作，让通用 agent 负责规划、监控和少量必要干预，可能兼顾效率与适应性。
- **方法**：PLAMI 将任务分解给 VLA，读取结构化执行报告和视觉摘要判断进度；失败时选择重试或基于传感器信息进行直接纠正。
- **特点**：所有决策只用机器人可获得的信息，不依赖 simulator oracle 或任务成功信号。
- **实验设计**：RoboCasa365、RoboVoLo 与真实 UR5；消融执行反馈、监控、重试和直接控制。
- **结果**：RoboCasa365 从底层 VLA 53.8% 提至 71.4%；RoboVoLo 从 12.6% 提至 55.6%；真实 UR5 五项任务 94% 对比 policy-only 12%。与仅基本观察/控制工具的 agent 相比，推理成本低 3.6 倍。
- **结论**：机器人 agent 的价值在于根据执行证据选择何时调用技能、何时介入，而不是每一步都由大模型直接控制。
- **产业贡献**：对家庭机器人、仓储和多步骤操作流程具有较强落地潜力。
- **独立评价**：今日最值得工程团队深读的工作之一。真实机器人 94% 的任务数和试验次数较少，需扩大任务、环境和失败统计；直接控制的安全边界也要独立验证。
- **代码核验**：README 提供 agent tools、RoboCasa365/RoboVoLo simulator servers、policy servers、launchers、Slurm 与单机运行说明；开放内容相对完整，但需要配置集群/模型后才能复现。

### 27. Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration
- 论文：[arXiv 2612.07094](https://arxiv.org/abs/2612.07094)｜[HF](https://huggingface.co/papers/2612.07094)
- **问题**：小模型推理过程中的局部错误常被整段置信度掩盖，固定升级规则又无法区分局部修复与整体重做。
- **启发**：模型协作应在推理步骤级估计风险，并根据错误类型决定干预范围。
- **方法**：RADA 联合建模全局可靠性与 step-level 风险，校准历史动作质量，再选择接受、局部修复或完整重启。
- **特点**：把 SLM-LLM 协作建模为风险感知多动作决策问题。
- **实验设计**：多个数学与通用推理基准、多组 SLM/LLM 配对，比较准确率与计算成本。
- **结果**：作者报告数学推理平均准确率较最佳基线最高提升 4.33 个百分点，并保持较好的准确率—计算权衡。
- **结论**：强模型调用应针对局部风险，不必把所有不确定回答都升级。
- **产业贡献**：有助于降低企业推理成本，同时保留复杂任务的纠错能力。
- **独立评价**：需要确认风险估计是否跨任务校准，以及局部修复是否会破坏前后步骤依赖；摘要未提供公开代码链接。

### 28. Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure
- 论文：[arXiv 2612.26213](https://arxiv.org/abs/2612.26213)｜[HF](https://huggingface.co/papers/2612.26213)｜[项目页](https://presagelabs.ai)
- **问题**：传统云监控主要事后告警，时间序列预测模型又难理解 API 调用、资源创建/删除等控制面变化。
- **启发**：云基础设施也是动态系统，可以学习资源、负载、API 操作与 telemetry 之间的“云物理”。
- **方法**：cloud-1 为潜在预测模型，预测环境对用户/agent 操作的响应；cloud-g 为扩散模型，生成真实云场景并充当模拟器。
- **特点**：把计划中的 API 调用作为条件，在未见环境/会话上预测状态演化。
- **实验设计**：真实基础设施上的场景工作负载，留出未见环境/会话，与 29 种预测模型、50 多种配置比较。
- **结果**：两个模型仅 1.3M/8.0M 参数，作者报告超过最高 2.5B 参数的时间序列基础模型及其他基线；预测未来 12 分钟 telemetry 的形状，而非仅水平值。
- **结论**：云运维可从反应式 observability 迈向动作条件的前瞻性仿真与预防。
- **产业贡献**：对 AIOps、容量规划、发布风险评估和 agent 操作安全具有高价值。
- **独立评价**：这是跨领域迁移 world model 思路的有趣案例，但需审查训练/测试环境隔离、真实事故召回率、预测校准和错误干预代价。预测准确不等于策略能安全执行，仍需 shadow mode 与人工审批。
- **代码核验**：HF 未列 GitHub 仓库；项目页可访问，未声称代码开放。

## 三、代码与可复现性审查汇总

本次实际读取了以下 10 个 GitHub README：
- [attention-misalignment](https://github.com/Linxi000/attention-misalignment)：有数据集说明、Quickstart、Apache-2.0 标识；未运行。
- [PixVerse-Omni](https://github.com/DAGroup-PKU/PixVerse-Omni)：有架构与评测说明，项目展示偏产品/模型发布；不能据 README 推断完整训练代码开放。
- [VideoFoundry](https://github.com/mlvlab/VideoFoundry)：README 说明 collector/annotator/verifier，但代码和模型标记为 coming soon。
- [StreamDuo](https://github.com/PolyU-VCLab/StreamDuo)：提供模型、数据、训练与评估链接；未安装运行。
- [Toy Challenge](https://github.com/bijiaxihh/Toy-Challenge)：任务、oracle、验证器、容器和分层结果说明较完整。
- [AuraWorld](https://github.com/NoizAI/AuraWorld)：README 说明论文、代码和四个 LoRA checkpoint 发布，包含主要迭代流程。
- [Cardea](https://github.com/UMass-Embodied-AGI/Cardea)：README 主要是论文介绍与引用，当前不能据此确认完整代码可复现。
- [PLAMI](https://github.com/sarapieri/plami)：包含 agent tools、仿真服务器、policy servers、launcher 与环境配置说明。
- [ROAT](https://github.com/intcomp/roat)：包含量化器、policy、配置、训练/评估入口、结果表和数据/权重链接。
- [NavRSI](https://github.com/UCSB-AI/NavRSI)：README 给出 Pareto 搜索、NavSkill、目标定义、结果与 Quick Start 结构。

其余论文的 GitHub 链接按 HF 元数据列出，但未逐个读取仓库文件；无仓库链接的论文只核验论文/项目页，不把它们标为“代码审查通过”。本次未安装依赖、下载权重或执行训练，因此所有复现状态均为“未运行”。

## 四、今日研究热点与趋势

### 1. 机器人研究从“动作生成”转向“动作闭环治理”
PLAMI、Cardea、Cosmos-Latent-Policy、Sage-DexMan、ROAT、Knowing When to Stop、Embodied-SafeWorld 和 Toy Challenge 共同说明，具身智能的难点正在从单纯生成动作，扩展到何时依赖预测、如何表示动作、何时停止、如何恢复，以及如何保证对人的安全。未来更有竞争力的机器人系统，可能是分层的：快速策略负责常规动作，世界模型提供预测，agent 监控异常并在必要时介入，独立安全层负责约束危险行为。

### 2. 世界模型不再只追求视频逼真度
PixVerse-Omni、Causal PDD、AuraWorld、Cosmos-Latent-Policy 与 Digital World Models 展现出不同方向：长视频因果一致性、代码定义世界、潜在状态控制，以及云基础设施的动作条件预测。共同点是把“生成未来”转化为“预测可干预的状态变化”。对产业而言，能否预测行动后果比单纯画面真实更重要。

### 3. Agent 的核心资产逐渐从底模扩展到 harness、数据与反馈
BOXBOX、NavRSI、Mathes、VideoFoundry、JevAgent 和 RADA 说明，性能改进越来越多来自工具编排、执行反馈、经验沉淀和选择性升级。未来 agent 平台的壁垒可能不仅是模型权重，而是任务运行数据、可靠评测、可演化工具链和成本控制策略。

### 4. 记忆与注意力开始强调选择性，而非无限扩张
StreamDuo 将历史压缩为语义摘要，用户注意力预测试图将信息按当前焦点排序，循环 Transformer 研究则揭示额外计算未必等价于额外推理步骤。这些工作共同提示：系统应决定保留什么、何时读取、何时停止继续计算，而不是把所有上下文都塞进模型。

### 5. 模型效率研究更强调端到端成本
PPVQ、NoLA、Causal PDD、PixVerse-Omni、Cosmos-Latent-Policy 与 ROAT 分别从量化、latent 表示、KV 记忆、稀疏计算和动作 token 接口优化成本。评价这类工作时必须同时报告质量、延迟、显存、训练预算与真实硬件表现，单看 FLOPs 或单项 FID 容易误判实际收益。

## 五、产业观察与优先级建议

| 优先级 | 方向 | 代表论文 | 建议关注点 |
|---|---|---|---|
| 高 | 长程机器人执行与安全 | PLAMI、Embodied-SafeWorld、Knowing When to Stop | 真实任务成功保持率、失败恢复、风险校准 |
| 高 | 世界模型与可控生成 | Cardea、Cosmos-Latent-Policy、AuraWorld、Causal PDD | 状态一致性、动作可控性、推理成本 |
| 高 | Agent 数据/工具闭环 | VideoFoundry、NavRSI、BOXBOX | 反馈质量、在线改进是否引入回归、成本 |
| 中高 | 视频理解与注意力管理 | StreamDuo、What Matters Right Now | 长期记忆与即时信息的取舍 |
| 中 | 表示与生成效率 | PPVQ、NoLA、ROAT、PoseSpecGS | 跨数据集泛化、统一预算下的质量/效率 |
| 中 | AI 治理与模型行为 | Joint Hiddenness、Concession Aversion | 外部审计、事实立场一致性和制度假设 |

## 六、结语

12 月 17 日的论文组合呈现出一个清晰信号：AI 系统正在从“能给出答案或动作”迈向“能在连续环境中管理状态、成本、风险和失败”。机器人领域强调动作后的保持与恢复，世界模型强调对未来状态的结构化预测，agent 研究强调工具链自我修订，而视频和生成模型则把记忆、稀疏计算与多模态一致性纳入系统设计。

我认为最值得投入的不是单一模型排行榜，而是把执行闭环、风险控制和成本核算放到同一套评测中。PLAMI 与 Embodied-SafeWorld 提供了这一方向的两端：前者关注任务如何可靠完成，后者追问完成任务是否真的对人安全。若未来的具身系统能把两者结合，产业落地才会从“可演示”走向“可托付”。

---

## 附：采集清单与链接

本次官方收录 28 篇：
1. [2612.11568](https://huggingface.co/papers/2612.11568) What Matters Right Now?
2. [2612.25958](https://huggingface.co/papers/2612.25958) Beyond Trial and Error
3. [2612.21769](https://huggingface.co/papers/2612.21769) Pull-Push Vector Quantization
4. [2612.21936](https://huggingface.co/papers/2612.21936) Embodied-SafeWorld
5. [2612.23913](https://huggingface.co/papers/2612.23913) Cosmos-Latent-Policy
6. [2611.09218](https://huggingface.co/papers/2611.09218) BOXBOX
7. [2612.26190](https://huggingface.co/papers/2612.26190) VideoFoundry
8. [2612.26075](https://huggingface.co/papers/2612.26075) StreamDuo
9. [2612.26079](https://huggingface.co/papers/2612.26079) Toy Challenge
10. [2612.26709](https://huggingface.co/papers/2612.26709) AuraWorld
11. [2612.24998](https://huggingface.co/papers/2612.24998) Sage-DexMan
12. [2612.10899](https://huggingface.co/papers/2612.10899) Mathes
13. [2612.27231](https://huggingface.co/papers/2612.27231) NoLA
14. [2612.27215](https://huggingface.co/papers/2612.27215) Causal PDD
15. [2612.22300](https://huggingface.co/papers/2612.22300) PoseSpecGS
16. [2612.26255](https://huggingface.co/papers/2612.26255) JevAgent
17. [2612.25599](https://huggingface.co/papers/2612.25599) Do Loops Count as Reasoning Steps?
18. [2612.19947](https://huggingface.co/papers/2612.19947) Knowing When to Stop
19. [2612.25663](https://huggingface.co/papers/2612.25663) NavRSI
20. [2612.26249](https://huggingface.co/papers/2612.26249) Lorikeet
21. [2612.27229](https://huggingface.co/papers/2612.27229) Cardea
22. [2612.23105](https://huggingface.co/papers/2612.23105) What Should a Planner Tell an Action Model?
23. [2612.25838](https://huggingface.co/papers/2612.25838) Joint Hiddenness
24. [2612.00919](https://huggingface.co/papers/2612.00919) Residual Ordered Action Tokenization
25. [2612.25095](https://huggingface.co/papers/2612.25095) Concession Aversion
26. [2612.19034](https://huggingface.co/papers/2612.19034) PLAMI
27. [2612.07094](https://huggingface.co/papers/2612.07094) Accept, Repair, or Restart
28. [2612.26213](https://huggingface.co/papers/2612.26213) Digital World Models
