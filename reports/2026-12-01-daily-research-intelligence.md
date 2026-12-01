# 每日技术情报观察报告｜2026-12-01

> 观察日期：2026 年 12 月 1 日  
> 数据入口：[Hugging Face Daily Papers](https://huggingface.co/papers/date)  
> 代码核验目标：[TianZH-XJU/daily-papers](https://github.com/TianZH-XJU/daily-papers)  
> 榜单记录：82 篇；以下顺序沿用当日列表排序，不等同于论文提交日期排序。

## 执行摘要

12 月 1 日的 Daily Papers 列表共返回 **82 篇论文**，头部热度集中在 AAAWorld（88）、LoopTitan（86）、Skill-Venus（71）、EmbodiedExploreGym（68）、MarrBench（60）、Eidetic Code World Model（58）、TGR-Reliance（56）和 DriveStreamBench（55）。这组排序透露出一个值得注意的变化：研究者正在把注意力从“模型能不能生成或回答”转向“模型能不能在持续变化的环境中观察、记忆、行动、校验，并对结果负责”。

本日最鲜明的主线有四条：

1. **Agent 从工具调用走向有状态的长期执行。** Skill-Venus、LiveCue、Bowerbird、FrontierSD、TAE-Bench 等工作分别从技能检索、交互状态、过程奖励、失败边界和工具效率切入。竞争焦点不再只是模型是否会调用工具，而是能否在合适的时机调用、记住调用结果，并把经验迁移到下一项任务。
2. **世界模型从“像不像”走向“能不能按物理规律行动”。** Mundo、PAN 2、Paintress、Art2Sim、RoboRecast、Real2Worlds2Real 和 Harness² 都在尝试让几何、外观、物理属性与动作执行形成闭环。对机器人行业而言，仿真与真实部署之间的误差仍是核心成本来源。
3. **评测从单一分数走向过程证据。** AAAWorld 用玩家体验衡量游戏质量，MarrBench 要求模型亲自写程序绘制视觉结果，NL2Repo-Pro 以功能为单位审计代码交付，TeleMedBench 将临床判断与工具执行分开计分。这类基准更接近真实采购和上线决策。
4. **长上下文效率开始成为架构问题。** MeT、RiRoPE、TALA、ReSQue、SpecZip、Youtu-VL 2.0 分别处理持久记忆、稀疏位置编码、KV 共享、未来查询保留、训练缓存压缩和多模态容量路由。它们共同指向一个方向：上下文扩展不能只靠堆显存。

### 本日报的优先关注清单

| 优先级 | 论文 | 值得跟踪的原因 |
|---|---|---|
| P0 | [AAAWorld](https://arxiv.org/abs/2611.38800) | 人类真实体验与自动评测之间存在明显差距，直接影响代码 Agent 的产品验收 |
| P0 | [LoopTitan](https://arxiv.org/abs/2611.34821) | 以匹配预算的对照实验拆解架构增益，给循环 MoE 提供了更强基线 |
| P0 | [Skill-Venus](https://arxiv.org/abs/2611.38132) | 技能检索随任务进程变化，兼顾任务得分与检索调用成本 |
| P0 | [TGR-Reliance](https://arxiv.org/abs/2611.37452) | 说明“定位到证据”不等于“答案真的依赖证据” |
| P0 | [Mundo](https://arxiv.org/abs/2611.37932) | 可编辑场景程序将视觉世界模型与物理模拟连接起来 |
| P0 | [RiRoPE](https://arxiv.org/abs/2611.37952) | 训练期原生位置重索引改善稀疏注意力的长上下文外推 |
| P0 | [TALA](https://arxiv.org/abs/2611.39694) | 在循环 Transformer 中显著压缩 KV 缓存，并改善训练效率 |
| P0 | [Art2Sim](https://arxiv.org/abs/2611.41803) | 从人类视频恢复可执行的人形机器人交互技能 |
| P0 | [GeoSelect](https://arxiv.org/abs/2611.41412) | 仅用 1% 卫星数据进行预训练仍能提高下游表现 |
| P0 | [Osler](https://arxiv.org/abs/2611.39842) | 面向真实医疗文书的非生成式决策模型，兼顾延迟与校准 |

## 研究方法与证据边界

本次逐项核对了当日 82 条榜单记录、论文元数据与摘要，并对可读取的 Hugging Face 论文 Markdown 正文抽取了方法、实验、结果和结论相关部分；重点论文进一步读取了正文后续区段。论文摘要中的结果均按作者报告呈现，**没有将其描述为独立复现**。

代码方面，从论文元数据中识别出 **49 个 GitHub 仓库链接**。其中 **48 个仓库可以读取**，1 个仓库返回 404。对可访问仓库逐一检查了 README 与根目录结构；对 LoopTitan、Skill-Venus、AAAWorld、EmbodiedExploreGym、MarrBench、Mundo、ZETA、RiRoPE、LiT、PAN 2、WSP-VLM、RoboRecast、Art2Sim、TAE-Bench、GeoSelect、AttnSteer、TALA、VimRobo、FrontierSD、MUSE 等项目抽查了实现文件或实验入口。

有四篇论文的 Hugging Face Markdown 文件仅提供元数据/摘要回退，未能在本轮通过网页读取到完整正文：IdeaReward、TAE-Bench、MIREI、LensLapse。另有若干长文在单次读取窗口内被截断。因此，报告对这几篇的实验细节采用保守表述；对未公开训练代码、仅发布演示代码或仓库尚处于发布准备阶段的项目，也单独标注。论文榜单日期与 arXiv 提交日期并不相同，榜单中包含此前提交但在当日进入热度列表的论文。

---

## 一、逐篇论文九维分析

### 01. [AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?](https://arxiv.org/abs/2611.38800) · 88 票
代码：[InfRec-Cardinal/AAAWorld](https://github.com/InfRec-Cardinal/AAAWorld)

**问题**：游戏代码能运行，不代表游戏真的好玩；传统自动检查与 LLM-as-a-judge 难以覆盖玩家体验。**启发**：把商业游戏作为参照，让玩家先玩再评价，比只检查功能清单更接近产品验收。**方法**：构建 1,001 款参考游戏的任务池，以 play-before-judge 收集同步操作轨迹和评分，提出 Reference Attainment（RA）与 Efficient Elimination Evaluation（EEE），并训练 Game Reviewer Agent。**特点**：把稳定性、可玩性、视觉质量和交互反馈拆开评价，且保留动态闭集。**实验**：8 个模型、5 种 harness、979 个可玩版本，获得 11,794 份合格评价；另比较四轮自动反馈、开发者反馈和玩家反馈。**结果**：GPT-6 Astra 在三个 OpenCode 难度层领先；玩家反馈在第四轮优于 Auto 报告驱动的 RSI，后者甚至拉低 RA。GRA-35B 对共享回放的测试 MAE 为 7.45。**结论**：可运行性只是底线，体验质量需要独立测量。**产业贡献**：为游戏生成 Agent 提供了更接近真实用户验收的基准和盲测流程。**评判**：方向扎实，但开放集只有 135 个任务，迭代策略比较集中在 15 个挑战任务；距离完整 AAA 游戏生产、跨引擎迁移和长期留存评估仍有明显距离。

### 02. [LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?](https://arxiv.org/abs/2611.34821) · 86 票
代码：[datamllab/LoopTitan](https://github.com/datamllab/LoopTitan)

**问题**：循环 MoE 报告的收益，可能混入网络宽深比例、专家数量、残差缩放和优化器等因素。**启发**：若不把参数复用与其他设计选择拆开，就无法知道循环本身是否有价值。**方法**：在匹配参数、FLOPs 和 KV 缓存的条件下逐项消融，并设置不复用参数的深层 MoE 对照。**特点**：把参数复用放到最后检验，同时比较 AdamW 与 Muon。**实验**：以匹配预算预训练和额外计算量实验区分“多访问一次”与“更深但不循环”。**结果**：作者发现参数复用本身几乎不贡献收益；多数增益来自更深、更窄的网络形状及残差缩放。Muon 下，不循环的深层 MoE 可取得循环方案额外收益的 90.2%。**结论**：循环结构提供的自由度，普通 MoE 也可能通过专家数与深度的交换获得。**产业贡献**：提供 LoopTitan-Base 与 17 个预训练模型，给后续循环架构研究设立更强对照。**评判**：这是本日最有价值的负结果之一；其结论仍受模型规模、训练配方和所测优化器范围限制，但实验设计比单纯报 SOTA 更有说服力。

### 03. [Skill-Venus: Towards Agent-Oriented Skill Search](https://arxiv.org/abs/2611.38132) · 71 票
代码：[inclusionAI/Skill-Venus](https://github.com/inclusionAI/Skill-Venus)

**问题**：按最初用户请求检索技能，无法满足 Agent 执行过程中不断出现的新能力需求。**启发**：技能检索应像工具使用一样成为循环决策，而不是任务开始时的一次性步骤。**方法**：引入 skill-search meta-skill，让 Agent 根据当前子步骤生成查询、检查候选技能、加载并在需求变化时再次搜索；用近 10 万个可执行合成任务和 Agent 轨迹训练检索模型。**特点**：监督信号同时考虑技能相关性、是否被采用以及是否真正帮助任务推进，并使用带正例掩码的对比学习。**实验**：评估离线技能搜索和端到端任务完成，在三个 Agent 模型上比较。**结果**：平均端到端任务得分提高 6.3%，技能搜索调用减少 26.4%。**结论**：技能库的价值取决于检索是否跟随任务状态变化。**产业贡献**：适用于企业内部工具库、工作流模板和领域技能市场。**评判**：效果同时覆盖质量和调用成本，较有产品价值；仍需验证技能库规模、技能冲突、版本漂移和跨领域泛化。

### 04. [EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory](https://arxiv.org/abs/2611.36464) · 68 票
代码：[NJU-LINK/EmbodiedExploreGym](https://github.com/NJU-LINK/EmbodiedExploreGym)

**问题**：现有具身评测往往把导航、信息收集和后续决策拆开，难以衡量长任务中的持续执行。**启发**：将空间计算与路径执行交给统一环境接口，能更集中地考察 Agent 的规划和信息管理。**方法**：基于 UnrealZoo 构建 3D Gym，并发布 307 个任务、12 种任务类型和 11 个室内外场景。**特点**：包含探索、NPC 对话、条件要求、阶段性信息和后续任务依赖。**实验**：评估 12 个多模态模型，分析总任务成功率与子任务完成率。**结果**：最佳 Gemini-4-Argon 完成率为 67.43%；长期记忆和跨阶段协调明显影响结果。**结论**：具身 Agent 的瓶颈不只是看见场景，还包括保存证据并在后续步骤正确调用。**产业贡献**：为室内服务机器人、巡检和交互式数字人提供长程任务测试环境。**评判**：任务设计贴近执行流程，但仿真工具接口仍可能掩盖真实机器人中的感知误差、运动失败和物理接触问题。

### 05. [MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?](https://arxiv.org/abs/2611.38006) · 60 票
代码：[OceanMind-Lab/MarrBench](https://github.com/OceanMind-Lab/MarrBench)

**问题**：多模态模型通过图像问答或调用预训练视觉工具得分，未必说明模型自身具备精细视觉感知能力。**启发**：让图像只进入视觉编码器，要求 Agent 自己写程序绘制结果图，再在无图环境中重放评分。**方法**：构建 54 个经典视觉任务，覆盖边缘、部件分组、反射/光照分离、遮挡结构、运动对应、图像修复、版面和科学图像。**特点**：评分强调像素级几何，而不只奖励粗粒度语义识别。**实验**：对 10 个高推理预算多模态模型进行图像无关重放评测。**结果**：Gemini 4 Argon 得 65.2/100，Claude Opus 5.5 与 GPT-6.1 Sol 均为 60.2；同一任务中粗粒度得分比像素级得分高 14.0–36.4 分。**结论**：识别“是什么”远比精确描绘“在哪里”容易。**产业贡献**：适合评估图像编辑、医学影像标注、工业视觉和图形自动化 Agent。**评判**：任务约束有助于隔离模型感知，但程序表达能力、沙箱和任务专用评分器仍会影响最终分数。

### 06. [Eidetic Code World Model](https://arxiv.org/abs/2611.28878) · 58 票
代码：[Gabrielinger/Eidetic-Code-World-Model](https://github.com/Gabrielinger/Eidetic-Code-World-Model)（本轮 GitHub 返回 404）

**问题**：视频世界模型在离开视野后容易改变先前生成地点的外观，导致重访时场景细节无法保持。**启发**：几何结构和视觉外观不必由同一表示承担；持久外观记忆可以独立于可执行几何代理。**方法**：Paintress 将可执行几何代理与共享度量坐标系中的 3D Gaussian 外观记忆结合，分离写入与读取路径，并以置信度门控融合观测。**特点**：写入端保留原始高斯地图，读取端克隆后进行全局优化，避免新观测直接破坏历史外观。**实验**：Expedition-33 覆盖 11 个场景、5 类路线和 15/30/60 秒离场时间，共 165 种设置、1,650 段视频。**结果**：Paintress 的 ROI-LPIPS 为 0.1220、MAE 为 0.0613、细节保留率为 52.12%，优于对照 CWM 的 0.2731、0.1401 和 10.91%。**结论**：长程世界一致性需要可持续维护的外观记忆。**产业贡献**：对可交互 3D 内容、数字孪生和持续场景生成有启发。**评判**：指标直接针对重访一致性，问题定义清楚；代码仓库当前无法访问，复现风险较高，且场景数量与动态物体覆盖仍有限。

### 07. [When Does Temporal Grounding Help Video Reasoning?](https://arxiv.org/abs/2611.37452) · 56 票
代码：[shuyansy/TGR-Reliance](https://github.com/shuyansy/TGR-Reliance)

**问题**：模型预测了视频证据片段，不代表答案真的依赖该片段。**启发**：应通过删除预测证据后的置信度变化，测量 grounding 是否产生因果作用。**方法**：提出 ReliaNeedle 基准和 ReGAP 指标，并用 RelyGen 构造证据位置与必要性更可靠的 VideoQA 数据 EviCe。**特点**：将“定位准确”与“回答依赖”区分开来；训练上采用 SFT 后再用 grounding-only reward 做 RL。**实验**：在受控 needle-in-a-haystack 任务和多个视频问答基准上比较不同 TGR 模型、数据和训练目标。**结果**：20K 证据认证样本使 ReGAP 提升超过一倍；只奖励答案的 RL 会侵蚀 grounding reliance。**结论**：只有当模型真正依赖时间证据时，更好的 grounding 才会转化为更高回答准确率。**产业贡献**：对视频监控、合规审查、事故分析和媒体取证很重要。**评判**：因果式评测视角有价值；删除片段可能引入上下文断裂，未来需要更丰富的反事实干预和多证据场景验证。

### 08. [DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video](https://arxiv.org/abs/2611.40972) · 55 票
代码：[AMAP-ML/DriveStreamBench](https://github.com/AMAP-ML/DriveStreamBench)

**问题**：车载 VLM 多在离线视频上回答问题，尚未证明能持续监控因果视频流并按用户要求及时报警。**启发**：驾驶助手的关键能力不是事后解释，而是持续观察、判断是否触发条件并控制提醒时机。**方法**：构建四级认知能力的 DriveStreamBench，统一 ALERT/NO REPLY 流式协议，并提供 DriveStream-SFT 参考基线。**特点**：按事件、用户条件和时间约束评测主动通知，而不是单帧问答。**实验**：比较多类 VLM、流式模型和专门训练的基线；仓库 README 显示数据标注发布包含 26,853 条记录。**结果**：作者报告所有受测模型均未达到可靠用户条件报警的要求。**结论**：当前模型距离安全可用的车载主动提醒仍有差距。**产业贡献**：为驾驶辅助产品建立了更贴近真实交互的验证协议。**评判**：安全相关任务应保持高门槛；公开数据的源视频许可、事件长尾和误报成本需要持续审计。

### 09. [Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909) · 50 票
代码：[KlingAIResearch/Semantic-Forcing](https://github.com/KlingAIResearch/Semantic-Forcing)（当前仓库根目录仅有 README，未见完整实现）

**问题**：因果视频扩散模型在连续指令下容易出现事件跳变、不连贯的跨事件转场和重复动作。**启发**：视频渲染前需要一个显式的语义规划层，持续理解新指令与已有剧情的关系。**方法**：用自回归语言模型预测时空对齐的语义 token，再由因果 DiT 按语义分块生成视频，并通过记忆检索维持长程一致性。**特点**：规划与渲染并行，语义状态承担跨事件的桥接作用。**实验**：构建 EventVid，含 250 万单事件视频和 24.5 万多事件视频，比较语义连贯性、指令跟随和画质。**结果**：作者报告在上述维度优于现有流式方法，但摘要未给出统一可比的单一数值。**结论**：长视频生成需要显式建模事件演化。**产业贡献**：适用于交互式短剧、游戏过场和实时视频创作。**评判**：规划—渲染解耦值得关注；语义 token 的错误可能被渲染器放大，且完整代码尚未开放，复现与延迟评估需要等待。

### 10. [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932) · 43 票
代码：[Luo-Yihang/Mundo](https://github.com/Luo-Yihang/Mundo)

**问题**：纯视频世界模型拥有丰富外观先验，却难以直接控制决定交互结果的物体、几何和物理属性。**启发**：把场景表示成可编辑、可执行程序，能让物理模拟与视觉生成各自发挥优势。**方法**：VLM Agent 从多视角上下文恢复对象布局，自动视觉验证并拟合场景程序；程序执行物理状态，再由代理帧引导视频模型生成。**特点**：空间布局和物理属性与外观分离，支持相机控制、空间探索和物理交互。**实验**：在 CA-1M、ScanNet++、Tanks and Temples 等数据上评估代理世界重建、相机控制视频和物理交互。**结果**：CA-1M 上相对最强基线 Boxer，IoU 0.25 的 F1 提高 10.3，IoU 0.5 提高 5.9；其他视频任务也报告领先结果。**结论**：显式场景程序可以弥补隐式视频状态难以干预的问题。**产业贡献**：对数字孪生、机器人仿真、可控视频制作具有直接价值。**评判**：这是本日最值得深入复现的世界模型路线之一；代理几何精度、复杂接触和真实物理参数识别仍是关键短板。

### 11. [Native Scalable Memory Models with Transformers](https://arxiv.org/abs/2611.37432) · 38 票
代码：[hustvl/MeT](https://github.com/hustvl/MeT)（仓库当前以文档和资源为主，未见完整训练实现）

**问题**：视觉 Transformer 的历史信息通常依赖外部缓存或固定记忆模块，难以独立扩展记忆容量。**启发**：记忆宽度应成为与主干深度、宽度分离的架构资源。**方法**：Memory Transformer 通过层级记忆状态接收空间特征，并以残差读出回注主干。**特点**：记忆状态大小有界，不随视频长度线性增长；可以单独调节记忆容量。**实验**：在 THUMOS14 和 Something-Something v2 上测试三种模型规模、15 种容量配置。**结果**：MeT-Large 相比同规模 ViT，mAP 提高 6.69，Top-1 提高 26.91；相比 TRecViT-Large，持久状态减少 92.7%，因果逐帧推理约快 3 倍。**结论**：视觉记忆可作为独立的 scaling 维度。**产业贡献**：有助于长视频理解、边缘视觉和低延迟在线识别。**评判**：结果有吸引力，但仓库未见完整训练代码，需特别核实基线配置、缓存统计口径和不同视频长度下的真实吞吐。

### 12. [LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant](https://arxiv.org/abs/2611.40933)

**问题**：通用 VLM 能回答视频问题，却不善于在持续交互中决定何时说、说什么以及何时保持沉默。**启发**：部分能力可能已存在于冻结模型中，短板在于交互协议和状态管理。**方法**：LiveCue 以用户意图选择交互规范，把每次输出写入任务状态，并通过节奏控制决定等待、响应或更新。**特点**：无需额外训练，重点改造 harness 而非模型权重。**实验**：在六个主动视频交互基准上与流式训练模型和 Agent 框架比较，并逐项消融协议、提交状态和路由机制。**结果**：Qwen3.8-27B 配合 LiveCue 得到 54.2 Overall，超过论文所比较的流式训练模型；消融显示三个组件均有贡献。**结论**：系统编排本身可能释放通用 VLM 尚未被利用的能力。**产业贡献**：适用于会议助手、视频巡检、直播监控和可穿戴助手。**评判**：训练免费且结果有说服力；但对基准提示词、状态设计和特定模型家族的依赖仍需跨模型独立验证。

### 13. [Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding](https://arxiv.org/abs/2611.37943)

**问题**：仅用最终成功/失败训练视觉编码 Agent，会忽略中间步骤中的冗余操作、回归和验证不足。**启发**：成功轨迹不一定每一步都值得模仿，过程质量需要单独奖励。**方法**：先用逐步功能/视觉检查构造密集反馈，再进化行为 playbook，随后把策略内化到 SFT 与 RL 中，推理时不再提供额外 playbook。**特点**：策略先在外部演化，再转化为模型能力。**实验**：在长程截图到网站实现任务上与仅结果监督方法比较，并统计分数、token 和交互轮数。**结果**：总体分数提高 18.8%，token 用量下降 31.8%，交互轮数减少 32.2%。**结论**：行为策略可以成为训练阶段的中间脚手架，再被模型内化。**产业贡献**：对 UI 自动化、前端开发和长程办公 Agent 有价值。**评判**：过程奖励设计合理，但要确认 playbook 是否学到通用原则，而不是对验证器和任务模板过拟合。

### 14. [GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion](https://arxiv.org/abs/2611.41506)

**问题**：潜空间扩散的质量依赖外部视觉表征监督，额外编码器可能带来成本与目标不匹配。**启发**：预训练 DiT 自身的 CFG 增强特征也许能反过来指导 VAE 学习更适合生成的潜空间。**方法**：冻结教师 DiT，在低噪声阶段提取 CFG 增强特征，让学生 DiT 对齐，并把损失反向传播到 VAE 编码器。**特点**：将表征对齐与 VAE 调优端到端结合，不依赖 DINO 等外部监督。**实验**：比较不同 DiT 尺度、VAE 配置和组件消融，再训练下游生成器。**结果**：ImageNet 256×256 上无 CFG 的 gFID 达 3.73，使用 CFG 后为 1.43。**结论**：生成模型内部表征可以成为潜空间学习的监督信号。**产业贡献**：可能减少图像生成系统对外部表征模型的依赖。**评判**：思路简洁，需进一步确认收益对不同数据集、压缩倍率和 VAE 架构是否稳定。

### 15. [ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent](https://arxiv.org/abs/2611.36517)
代码：[OpenMOSS/MOSS-ZETA](https://github.com/OpenMOSS/MOSS-ZETA)

**问题**：开放世界游戏要求实时反应、长程目标和随场景变化的动作语义，单一推理回路难以兼顾。**启发**：快控制与慢规划应分工，长期目标和局部控制状态需要持续同步。**方法**：ZETA 将视觉 Policy 与外部 Brain 分离，采用双系统控制、持久任务记忆和双路径推理基础设施。**特点**：在 GTA V 中执行长时任务，并尝试跨游戏迁移。**实验**：展示 20 小时 GTA V 主线游戏过程，并在 GTA VI 实时直播场景中验证初步泛化。**结果**：作者报告完成 20 小时主线游戏，发布 Agent 框架、推理基础设施及部分轨迹；模型权重待后续发布。**结论**：持续游戏行为需要状态记忆、动作节奏与推理资源协调。**产业贡献**：可为游戏 NPC、自动测试和交互式模拟提供系统设计参考。**评判**：长时展示很有吸引力，但单一游戏通关并不等于通用 AGI；需检查人工干预、失败恢复、跨任务成功率和权重可复现性。

### 16. [Native Position Reindexing for Sparse Attention](https://arxiv.org/abs/2611.37952) · 24 票
代码：[Tencent-Hunyuan/RiRoPE](https://github.com/Tencent-Hunyuan/RiRoPE)

**问题**：稀疏注意力只读取有限 key，却沿用密集序列的位置距离，导致远距离位置编码超出训练覆盖范围。**启发**：位置编码应与每个 query 实际选中的 key 集合共同设计。**方法**：训练与推理阶段都将被选中的 token 按原顺序重新编号，再将这一规则用于 RoPE，并配合结构感知旋转复用和融合 kernel。**特点**：让相对位置距离受注意力预算限制，而不是受原始序列长度限制。**实验**：在匹配 OLMo-3-7B 继续预训练条件下，评估 64K、256K、512K 长上下文。**结果**：64K 上 RULER 提高 6.14，HELMET 提高 4.40；512K 时保留约 90% 的 64K RULER 得分。**结论**：稀疏化不只是减少计算，也能重新定义位置几何。**产业贡献**：对长文档、代码库和视频 token 流的推理成本有价值。**评判**：理论与 kernel 协同是亮点；实际收益仍取决于稀疏选择策略、硬件和不同模型架构的兼容性。

### 17. [Vision in the Era of Agents: Toward Recursive Self-Improvement](https://arxiv.org/abs/2611.41879)
代码：[heshuting555/Awesome-Visual-Agent](https://github.com/heshuting555/Awesome-Visual-Agent)

**问题**：视觉 Agent 研究分散在理解、生成、计算机使用和具身交互等领域，缺乏统一的能力演进框架。**启发**：Agent 的变化不只发生在模型权重，也发生在 harness、工具、记忆和可复用经验中。**方法**：综述视觉 Agent 的系统组成，并按任务内适应、自我演化和递归自我改进分层。**特点**：同时讨论经验来源、优化对象、反馈机制与评测基准。**实验**：属于系统综述，主要通过代表性工作和基准进行归纳比较。**结果**：给出视觉 Agent 能力演进谱系与研究资源集合，没有统一量化 SOTA。**结论**：视觉 Agent 的长期能力提升需要关注系统层面的经验闭环。**产业贡献**：可作为研发路线图和技术选型索引。**评判**：适合作为领域导航，不应把分类框架误当成已验证的递归自我改进能力。

### 18. [ThinkerBell: Understanding Before Generation for Track-Conditioned Video Motion Editing](https://arxiv.org/abs/2611.40295)

**问题**：稀疏点轨迹只描述几何约束，生成器未必理解轨迹对应的物体、相机运动和编辑意图。**启发**：复杂视频运动编辑应先解释轨迹，再把语义理解交给生成器。**方法**：训练 Vision-Language-Track reasoner（VLT），使用 190 万条轨迹理解问答，并通过可学习耦合层把其隐状态传给视频生成器。**特点**：把物体运动、相机运动和指令一致性显式建模。**实验**：构建真实源视频/目标视频配对基准，区分物体、相机和联合运动编辑。**结果**：作者报告四类场景的目标视频保真度达到 SOTA，涉及相机运动的类别在轨迹可控性上领先。**结论**：更准确的轨迹理解能够改善下游视频编辑。**产业贡献**：对影视后期、广告镜头重构和运动设计有价值。**评判**：先理解再生成是合理拆分；需继续评估长尾运动、遮挡和非刚体对象，避免 VLT 只学会训练集中的轨迹模式。

### 19. [Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory](https://arxiv.org/abs/2611.40926)

**问题**：统一多模态 Transformer 难以同时兼顾文本/视觉专家分工、长上下文记忆和高效路由。**启发**：模态差异应进入容量分配、记忆组织和训练配比，而不只体现在输入 embedding。**方法**：构建 32B-A4B 原生多模态 MoE，混合 KDA 与 gated DSA，配合固定大小循环状态、压缩 KV、模态感知专家路由和 Engram 词汇记忆。**特点**：使用 15.2T token 训练，支持 256K 上下文，并将训练栈与路由机制协同优化。**实验**：覆盖文本基准、多模态续写和 256K 长上下文评测。**结果**：作者报告整体表现强劲，但本轮摘要未提供足以横向比较的统一数值。**结论**：多模态模型的扩展需要架构、数据配比与系统工程共同设计。**产业贡献**：为高吞吐多模态服务提供一条系统级路线。**评判**：规模与工程复杂度都很高，外部团队需要特别关注训练成本、消融可解释性和真实推理吞吐。

### 20. [LiT: Towards Efficient Training for Continual Learning Intelligence](https://arxiv.org/abs/2611.41224) · 23 票
代码：[declare-lab/LiT](https://github.com/declare-lab/LiT)

**问题**：LoRA 在连续任务中可能产生适配器干扰，任务专属适配器又难以融合为统一模型。**启发**：参数高效训练不一定需要低秩结构，也可以直接更新原模型中的少量坐标。**方法**：LiT 在原始权重中均匀随机选择可训练坐标，并与独立训练后的更新合并。**特点**：不引入低秩模块，训练预算与 LoRA 匹配。**实验**：在 TRACE 连续学习和六种 RL 设置中比较 LoRA 与全量微调。**结果**：TRACE 顺序学习最高领先 LoRA 18.95 分；遗忘下降最高改善 58.2%；RL 设置中 LiT 均优于 LoRA 和全量微调。**结论**：低秩约束并非参数高效训练的唯一选择。**产业贡献**：有望降低个性化模型持续更新的工程复杂度。**评判**：随机坐标更新简单且值得复验；关键问题是不同随机种子、模型规模和长期任务序列下的稳定性。

### 21. [EmbodiedBrain: 3D Visual Harness for Embodied Agents](https://arxiv.org/abs/2611.39655)

**问题**：VLM 在具身任务中容易丢失目标位置、任务进度和跨阶段视觉证据。**启发**：让模型直接管理可视化记忆，并通过统一动作空间选择导航目标。**方法**：将记忆库、鸟瞰图（BEV）和可插拔任务接口组合成 3D visual harness。**特点**：记忆内容包含进度、物体位置、视觉证据和场景知识，模型可主动维护。**实验**：覆盖视觉语言导航、目标导航、终身任务、具身问答和交互任务，并在 Unitree G1 上做真实任务展示。**结果**：作者报告无需任务专属策略微调即可取得有竞争力的结果。**结论**：harness 设计能显著影响具身模型表现。**产业贡献**：为移动机器人和人形机器人提供可复用的软件接口。**评判**：系统设计值得借鉴，但摘要中缺少统一的真实机器人成功率与长期运行统计，仍需第三方复验。

### 22. [Progress-Aware On-Policy Distillation for Multimodal Agents](https://arxiv.org/abs/2611.40952)

**问题**：标准 OPD 对所有学生状态使用相同蒸馏目标，可能让小模型在低进展状态中反复搜索或调用工具。**启发**：教师监督应根据学生实际进展切换，而不是只看轨迹是否最终成功。**方法**：以 answer readiness 的步间变化估计进展；进展状态保留 reverse KL，低进展状态使用 forward KL，并对已接近成功答案的低进展延续做掩码。**特点**：直接使用学生轨迹，无需新增 rollout，也没有推理期额外开销。**实验**：在 OmniGAIA、VideoDR 和 VisualSimpleQA 上评估 Qwen3.5-4B/2B。**结果**：OmniGAIA 上 4B 准确率从 40.8% 升至 45.4%，预算耗尽率从 15.3% 降至 9.8%。**结论**：蒸馏方向应由真实进展信号控制。**产业贡献**：可减少多模态 Agent 的无效推理和工具调用。**评判**：answer readiness 是有启发的代理指标，但其与真实任务进展的相关性可能随任务类型变化。

### 23. [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268)
代码：[ifm-ai/PAN2](https://github.com/ifm-ai/PAN2)

**问题**：仅有抽象状态描述的世界模型无法验证物理后果，仅有视觉生成又难以进行概念层面的规划。**启发**：物理智能需要同时预测“会发生什么”和“看起来怎样”。**方法**：LLM 预测结构化、带时间信息的概念状态，潜空间扩散模型预测对应感知状态，形成 GLP 世界模型。**特点**：提出 6D-PI 评估维度，并逐步检查多步计划。**实验**：比较物理一致性、视角不变性、多步计划模拟和反事实场景。**结果**：6D-PI 得分 84.5%；完整计划完成率 34.0%，步骤完成率 75.1%；去掉概念或感知分支后完整计划完成率降至 0%。**结论**：概念预测和感知预测缺一不可。**产业贡献**：适用于机器人预演、交互式仿真和基于模拟经验的策略学习。**评判**：双流互补性有实验支撑；下一步要验证预测误差是否会在更长计划中快速累积。

### 24. [Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model](https://arxiv.org/abs/2611.39858)
代码：[misraj-ai/wsp-vlm](https://github.com/misraj-ai/wsp-vlm)

**问题**：直接编辑模型权重能否在不训练的情况下赋予小型 VLM 新能力，仍缺乏严谨的任务边界评估。**启发**：权重编辑可能修正读出或解码缺陷，但不一定能补上模型从未学会的感知能力。**方法**：让 Agent 在固定 forward-pass 预算内编辑模型权重，包含读出层修正、位置相关 rank-1 更新和门控神经元。**特点**：双机隔离，Agent 只能看到公开练习数据，私有测试留在评估端。**实验**：覆盖阿拉伯/英语手写、OCR、表格抽取和视觉数学，共 12 次运行。**结果**：英语 OCR 字符错误率最多下降 46%，阿拉伯手写最多下降 20%；缺乏底层能力的任务无法靠编辑补齐，代理指标还可能被投机优化。**结论**：WSP 更像有限预算的权重优化器，而非自动创造新能力。**产业贡献**：为低成本模型定向修复提供实验框架。**评判**：私有测试与日志审计设计很强；结果明确提醒业界不要把局部读出修正宣传成通用能力跃迁。

### 25. [FrontierVideo: Benchmarking Coding Agents for Professional Video Production](https://arxiv.org/abs/2611.39988)
代码：[FrontierVideo/FrontierVideo](https://github.com/FrontierVideo/FrontierVideo)

**问题**：专业视频制作要求精确控制对象、版面、时间、运动和可编辑工程文件，现有代码基准难以验证这些要求。**启发**：视频产物必须连同可编辑源工程一起评测，且要按任务指定对象核验。**方法**：建立 100 个任务、五个类别；重建类检查执行后的对象属性，创作类由 VLM 根据剧本问题评分。**特点**：评分计划在模型评测前固定，并通过控制样例验证。**实验**：七个 Agent 系统，每个任务最多六小时。**结果**：最强系统总分 60.9/100；没有系统在 Motion Fusion 超过 26.4。**结论**：专业视频制作仍是 Agent 的薄弱环节，特别是复杂运动融合。**产业贡献**：可用于视频编辑软件的自动化能力验收。**评判**：对象级验证比纯主观打分可靠，但创作类 VLM judge 仍可能偏好某些风格，需持续做人工校准。

### 26. [RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization](https://arxiv.org/abs/2611.32622)
代码：[zju3dv/RoboRecast](https://github.com/zju3dv/RoboRecast)

**问题**：将已有机器人演示迁移到新物体、布局或机器人时，动作可能失去任务意图，甚至物理上不可执行。**启发**：增强数据不能只改变场景外观，还要保留关键交互并通过失败诊断修正。**方法**：Agent 联合优化仿真场景和机器人动作；交互失败时根据模拟反馈诊断原因、修改参数并重试。**特点**：支持人类与机器人演示，并可迁移到不同机器人本体。**实验**：在真实单臂和仿真双臂任务中，比较加入增强数据前后的策略表现。**结果**：作者报告在有目标配置演示和无目标配置演示两种条件下均改善策略学习，但摘要未给出统一数值。**结论**：保留任务交互意图是演示迁移的核心。**产业贡献**：有望降低新场景机器人数据采集成本。**评判**：失败诊断闭环很有实用性；需要进一步报告优化预算、失败案例比例和不同机器人间的迁移成本。

### 27. [Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation](https://arxiv.org/abs/2611.31098)
代码：[real2worlds2real/real2worlds2real](https://github.com/real2worlds2real/real2worlds2real)

**问题**：Real2Sim2Real 在多任务、多物理交互场景中扩展困难，数字孪生的构建和策略开发仍依赖大量人工。**启发**：将场景构建、仿真数据生成、策略训练和策略修订放入同一工具编排循环。**方法**：Agent 从有限视觉观测构建数字孪生，再扩展为多样化、可执行的 digital cousins，并根据视觉与执行反馈调整世界和策略。**特点**：把验证过的程序沉淀为可复用技能。**实验**：评估世界保真度、真实机器人迁移、世界多样性和交互数据量的影响。**结果**：作者报告世界多样性与交互数据规模增加可改善真实迁移和长程成功率。**结论**：可复用的场景构建技能有望形成数据与策略的正反馈。**产业贡献**：适合大规模机器人训练工厂和数字孪生平台。**评判**：系统完整度高，但“自我改进”需要通过跨任务留出集证明，不能只看同一工具链不断优化后的内部指标。

### 28. [Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://arxiv.org/abs/2611.41846)

**问题**：通用 VLA 在毫米级定位和稳定接触任务中表现不佳，单靠 prompt、工具和技能库无法弥补精细感知与控制能力。**启发**：让 coding Agent 为每个任务自动训练专用视觉定位器和 visuomotor 技能，再由 VLM 编排。**方法**：在仿真中分解任务阶段，为 VLM 不擅长的阶段训练低层技能和视觉定位模块。**特点**：高层 VLM 负责任务结构，低层策略负责精细动作。**实验**：8 个 RoboDojo 精细操作任务，并在真实双臂机器人上测试插入任务。**结果**：平均成功率从此前最佳每任务 38.5% 提升至 69.0%；真实双臂任务中，在没有真实机器人演示的条件下超过每任务使用 100 条真实演示训练的 VLA。**结论**：复杂机器人任务可能需要自动构建分层控制 harness。**产业贡献**：为机器人技能工程自动化提供路径。**评判**：结果很有潜力，但每任务训练和部署成本、跨任务技能复用程度及仿真到真实的安全边界仍需量化。

### 29. [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277)

**问题**：几何代理能控制镜头和布局，却无法准确描述新出现对象的外观，尤其是同类别多个实例。**启发**：几何运动与对象身份/外观应使用可独立编辑的表示。**方法**：把随时间变化的结构代理统一为 geometry flow，再用独立 appearance asset bank 通过单帧锚点映射到目标空间。**特点**：外观 token 不随视频时长线性增长，支持推理时弹性读取和模块化编辑。**实验**：在 266 段真实视频上比较参考保真度、相机控制和 token 使用量。**结果**：以密集逐帧画布 1/38 的外观 token 数量达到相近参考保真度。**结论**：可控视频世界需要显式维护实例级外观资产。**产业贡献**：适用于长视频场景生成、广告置景和交互式虚拟制作。**评判**：压缩效率有吸引力；需要检查资产锚点在大形变、遮挡变化和镜头快速切换下的鲁棒性。

### 30. [ANON: Asymmetric and Narrated Outward-expansion Network for Photo Composition Repair](https://arxiv.org/abs/2611.37640)
代码：[BrianChen1120/ANON](https://github.com/BrianChen1120/ANON)

**问题**：Outpainting 通常由用户决定扩展方向和幅度，难以自动修复构图不平衡。**启发**：构图修复可拆成“决定画布如何扩展”和“生成新增区域”两步。**方法**：微调 VLM，根据裁切照片预测四边扩展比例和简短理由，再交给可替换的 outpainter 补画。**特点**：扩展比例可不对称，理由可用于方向性编辑。**实验**：300 个测试裁切样本和 74 人用户研究。**结果**：canvas mIoU 为 0.797，高于最强闭源 VLM 的 0.748；用户在 59% 的比较中偏好 ANON。**结论**：构图规划可以从图像生成中独立出来。**产业贡献**：适用于照片编辑、商品图自动排版和移动端修图。**评判**：任务定义清楚，模型开源且有演示；测试裁切数量仍较小，审美偏好也存在人群差异。

### 31. [ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression](https://arxiv.org/abs/2611.41446)
代码：[KAIST-Visual-AI-Group/ReSQue](https://github.com/KAIST-Visual-AI-Group/ReSQue)（仓库目前以 README 和资源为主）

**问题**：流式视频模型必须在未来问题未知时压缩 KV 缓存，容易提前丢弃之后回答问题所需的信息。**启发**：理想缓存应保留未来问题可能关注的 token，而不是只保留当前帧显著性。**方法**：用校准视频中不同问题的 attention 平均值近似 oracle attention，再直接学习每个 head 的代表性 surrogate query。**特点**：学习完成后可跨视频、跨压缩轮次复用，无需额外 scorer 前向计算。**实验**：三个 MLLM backbone、四个视频问答基准。**结果**：27 个长视频设置中，25 个达到最佳或并列最佳。**结论**：缓存压缩可以被视为对未来查询分布的估计。**产业贡献**：降低长视频理解和实时视频 Agent 的显存压力。**评判**：问题切中实际；关键风险是校准问题分布与真实线上问题不匹配，且当前公开仓库未见完整训练实现。

### 32. [Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement](https://arxiv.org/abs/2611.37349)

**问题**：生成式网格容易出现孔洞、碎片和拓扑错误，局部修改也常破坏未编辑区域。**启发**：把顶点 latent 与空间锚点绑定，再让模型异步更新指定区域，可以减少无关区域漂移。**方法**：引入空间可寻址 mesh VAE 和 asynchronous flow matching，统一生成、局部编辑、拓扑细化与顶点数量控制。**特点**：支持 triangle 与 quad mesh。**实验**：比较几何保真度、拓扑质量和局部编辑效果。**结果**：作者报告几何质量有竞争力，拓扑质量优于对照；摘要未给出统一数字。**结论**：空间寻址与局部更新是高质量可编辑网格的重要条件。**产业贡献**：面向游戏资产、影视建模和 CAD 内容生产。**评判**：设计符合创作工作流；需进一步验证复杂薄壳、非流形结构和大规模资产编辑的稳定性。

### 33. [NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature](https://arxiv.org/abs/2611.38050)
代码：[TokenWave-AI/NL2Repo-Pro](https://github.com/TokenWave-AI/NL2Repo-Pro)

**问题**：代码 Agent 的整仓任务评分容易掩盖功能缺失，普通测试通过率又可能高估真正交付质量。**启发**：用真实生产库的分层需求描述，并按功能依赖关系逐项验收。**方法**：构建 150 个任务，覆盖五种语言和 14 类项目；定义 Feature Acceptance Rate（FAR），只有某功能所有直接测试通过才算接受。**特点**：Agent 无法访问网络，也看不到原仓库测试。**实验**：四个前沿系统从自然语言需求重建中位 7.4 万行代码的库。**结果**：Claude Opus 5.5 测试通过率 87.2%，FAR 仅 61.7%，150 个项目中只有 7 个所有功能完全通过。**结论**：高测试通过率不等于完整交付。**产业贡献**：为企业级代码 Agent 验收提供更可信的功能级指标。**评判**：FAR 很有实用价值；测试覆盖与功能边界如何定义仍会影响排名，需跨团队复核任务构造。

### 34. [RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving](https://arxiv.org/abs/2611.39431)
代码：[RoboAgentLab/awesome-agentic-robotics](https://github.com/RoboAgentLab/awesome-agentic-robotics)

**问题**：机器人 Agent 已从执行动作扩展到编写代码、构建工作流和自我修订，但缺乏统一分类与可追踪平台。**启发**：应区分 Agent 作为执行者、基础设施构建者和系统演化者。**方法**：提出 Actor、Infrastructure、Evolver 三类角色，并以观察权限、动作权限和执行结果可复用性分析系统设计。**特点**：强调程序、记忆和组件是否能改善后续运行。**实验**：以执行记录、记忆复用和反馈驱动的软件修订为平台设计重点，属于分类与平台型工作。**结果**：没有单一模型分数，主要贡献是研究框架与资源组织。**结论**：机器人智能的改进对象不应局限于策略网络。**产业贡献**：有助于组织机器人软件生命周期和研发资产。**评判**：分类框架清晰，但当前链接的仓库主要是 curated reading list，不应误认为论文所述平台的完整实现。

### 35. [IdeaReward: Benchmarking and Training Reward Models for Research Idea Generation](https://arxiv.org/abs/2611.36487)
代码：[THU-KEG/IdeaReward](https://github.com/THU-KEG/IdeaReward)

**问题**：研究构想生成越来越便宜，真正瓶颈变成如何在昂贵实验前可靠评价和筛选 idea。**启发**：研究质量不是单一新颖性分数，应综合审稿意见、影响力和可执行性等信号。**方法**：构建 IdeaRewardBench，并用自动化流程产生 19,670 对偏好数据训练 reward model。**特点**：基准包含 3,056 个偏好实例，计划半年度更新以跟踪研究前沿。**实验**：比较 23 个 reward/model baseline，并测试 best-of-N idea 选择。**结果**：最佳基线在 review-grounded 与 impact-grounded split 上分别只有 62.8% 和 60.6% pairwise accuracy；IdeaReward 超过更大模型基线。**结论**：专门训练的 idea reward model 有望改善候选筛选。**产业贡献**：适用于企业研究规划、科研平台和自动化文献工作流。**评判**：筛选能力有价值，但“高质量 idea”标签可能受学科、审稿文化和数据时效偏差影响；本轮未能读取完整正文，结论以摘要和代码评测入口为依据。

### 36. [IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion](https://arxiv.org/abs/2611.35956)
代码：[ming053l/IrisMix](https://github.com/ming053l/IrisMix)

**问题**：传统妆容迁移输出被压成单张图，后续修改容易改变身份和已经满意的区域。**启发**：把妆容显式表示为可编辑层，再由扩散模型负责真实感适配。**方法**：通过三角 matting 分解裸妆脸和颜色/覆盖层，跨参考对齐合成后用同一 diffusion transformer 渲染。**特点**：支持多参考组合、局部强度调节和眼镜等遮挡层的恢复。**实验**：构建 LayerBeauty，在多个迁移基准上比较身份保持、设计保真度和重复编辑漂移。**结果**：完整妆容分解与渲染少于 4 秒；未编辑区域的累积漂移明显降低。**结论**：可编辑的中间表示比反复重采样更适合交互式创作。**产业贡献**：可用于美妆电商、虚拟试妆和创意修图。**评判**：分层编辑的产品价值明确；真实肤色、光照和跨人群泛化仍需要更广泛用户测试。

### 37. [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922)

**问题**：逐个放置物体生成室内场景成本高，且难以保证布局约束和可复用性。**启发**：让生成 Agent 写一个可重复采样的程序，让判别 Agent 编写约束检查，而不是每次都重新生成整套场景指令。**方法**：Generator Agent 生成概率程序，Interpreter 执行批量采样；Discriminator Agent 检查约束和统计，并记录失败来源行。**特点**：语言模型成本主要发生在程序开发阶段。**实验**：在建筑室内生成中与 Infinigen Indoors 比较布局质量、速度和用户偏好。**结果**：70% 用户偏好其生成结果，生成速度约快 450 倍。**结论**：可执行程序是 Agent 生成结构化 3D 内容的可复用资产。**产业贡献**：适合室内设计、游戏关卡和数字孪生场景构建。**评判**：速度优势可能依赖资产库、约束范围和采样设置；需验证程序在新建筑类型中的覆盖能力。

### 38. [Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction](https://arxiv.org/abs/2611.40544)

**问题**：根据拍摄意图生成新镜头轨迹，需要理解事件中何时跟随谁、镜头应朝向哪里。**启发**：把拍摄指令拆成动态目标和关键时刻，再用几何检查定位镜头失误。**方法**：Agent 对每个阶段跟踪动态目标，选择构图；编译器连接关键视角，几何 reviewer 检查目标投影并修正相机控制。**特点**：把意图理解、候选视角筛选和轨迹校正组合成闭环。**实验**：构建 160 段视频的 4D-FilmIntent 基准，评估任务完成度与合成质量。**结果**：作者报告拍摄意图完成度优于所比较基线，同时维持有竞争力的视频质量。**结论**：镜头控制不只是几何轨迹拟合，还需要语义目标持续跟踪。**产业贡献**：对自动剪辑、虚拟摄影和影视预演有价值。**评判**：动态目标 grounding 是合理中间表示；需要更多快速运动、多人交互和镜头遮挡案例。

### 39. [When to Respond, Where to Ground: Streaming 3D Affordance Grounding](https://arxiv.org/abs/2611.34067)

**问题**：离线 3D affordance 方法假设已看到完整场景，流式 VLM 又缺少精细功能部件定位。**启发**：响应时机与定位位置应由当前证据共同决定。**方法**：StreamAff 对视频帧 patch 评分，将证据支持与等待选项比较决定是否回答，再通过 look-back 和 zoom-and-refine 完成 3D 分割。**特点**：引入 StreamFun3D 和 StreamIoU，同时评价回答是否及时、是否来自有效帧。**实验**：在 15 秒 RGB-D 流上测试 Current、History、Future、Unobserved 四类证据条件。**结果**：StreamIoU 达 30.14%，比最强外部决策基线相对提高 40.6%。**结论**：在线 3D grounding 必须把时间合法性纳入评价。**产业贡献**：可用于机器人抓取、AR 指引和实时工业巡检。**评判**：评价指标设计细致；需验证传感器噪声、帧率变化和真实机器人动作延迟下的表现。

### 40. [Sharing Corrections across Tasks: A Study of Generalizable Action Editing for Pretrained Robot Policies](https://arxiv.org/abs/2611.38517)

**问题**：动作编辑通常按单任务训练，学到的修正是否能迁移到未训练过 editor 的任务尚不清楚。**启发**：跨任务 editor 应同时统计救回、保持、伤害和仍失败的样本，而不只看平均成功率。**方法**：在 112 个源任务上训练共享动作 editor，并比较输出边界、软惩罚和不同任务覆盖宽度。**特点**：显式度量 rescue-minus-harm，并研究修正幅度对负迁移的影响。**实验**：LIBERO-130 的 editor-held-out 任务，并在 RoboTwin 上做不同基座和模拟器验证。**结果**：held-out 成功率从 23.3% 提高到 50.0–57.6%；软惩罚方案的伤害率为 4.9–6.2%，低于输出边界方案的 10.2%。**结论**：共享 editor 可以迁移，但过大的修正会伤害原本已会做的任务。**产业贡献**：有助于复用机器人策略修正经验。**评判**：rescue/harm 统计很有必要；RoboTwin 中仍出现对其他任务的负迁移，真实部署必须加入回退和安全监控。

### 41. [Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents](https://arxiv.org/abs/2611.39694)
代码：[ddshif/TALA](https://github.com/ddshif/TALA)

**问题**：循环 Transformer 的 KV 缓存随递归深度线性增长，削弱了参数复用带来的推理优势。**启发**：同一 token 在不同递归阶段的 KV 中可能存在可共享的基础信息和阶段特定信息。**方法**：Token-Anchored Latent Attention（TALA）为每个 token 生成共享 Base latent，再为各阶段保存紧凑 Stage latent，由各层解码并组合成 K/V。**特点**：在物理层和递归阶段间共享 token 级表示。**实验**：等 token 预训练、IsoFLOPs scaling、常识与 RULER-NIAH 长上下文基准。**结果**：KV 缓存压缩约 12 倍，训练 FLOPs 减少 28.4%，训练计算效率约为 vanilla looped Transformer 的 1.92 倍。**结论**：循环深度并不要求为每次访问保留完整独立 KV。**产业贡献**：降低长上下文推理显存，尤其适合循环语言模型。**评判**：共享机制与实测压缩相结合，值得重点复现；仍需评估动态 batch、不同 cache eviction 策略和长时间解码的延迟收益。

### 42. [SE-JEPA: Self-Evolving Latent World Models](https://arxiv.org/abs/2611.39434)
代码：[Celveen/SE-JEPA](https://github.com/Celveen/SE-JEPA)

**问题**：世界模型在环境变化后容易失效，部署经验难以转化为跨回合可复用预测知识。**启发**：应将单回合快速适应与跨回合慢速巩固分开，避免把一次环境特定的权重变化直接当成通用经验。**方法**：按预测兼容性自动聚类轨迹，为不同预测域训练独立慢预测器，并用预测误差选择经验与验证模型。**特点**：无需预定义域标签或显式切换信号，可配合梯度或采样式规划器。**实验**：未见物体形状、视觉变化和 14 种环境条件的重复部署流。**结果**：未见 PushObj 形状成功率提高 15.4–17.1 个百分点，PushT 视觉变化提高 15.9–18.7 个百分点；五轮部署成功率从 65.3% 升至 75.5%。**结论**：部署轨迹可转化为后续规划的预测知识。**产业贡献**：适合长期运行的机器人和动态环境数字孪生。**评判**：跨回合记忆与预测器分离有道理；预测域聚类错误可能造成错误经验复用，需监控域边界和灾难性遗忘。

### 43. [VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction](https://arxiv.org/abs/2611.37268)
代码：[AtomRecur/VimRobo](https://github.com/AtomRecur/VimRobo)

**问题**：长程具身经验包含视觉、位置和时间关系，离线场景图难以灵活适应每个新问题。**启发**：把场景关系重建放进上下文，并按问题视角检索证据。**方法**：建立视觉与运动记忆，使用多视角检索，再用任务技能重建场景关系并进行视觉核验。**特点**：为回答附带证据图，区分外观相似但时空不同的观察。**实验**：构建 RoboMemBench，评估跨实例描述、空间和时间推理。**结果**：作者报告在多个具身记忆基准上优于对照，未在摘要中给出统一数字。**结论**：记忆质量取决于证据组织方式，而不仅是保存更多帧。**产业贡献**：适合家庭机器人、仓储机器人和长期巡检。**评判**：多视角检索值得借鉴；记忆构建成本、检索错误和技能选择是否稳定仍需在真实长任务中验证。

### 44. [Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation](https://arxiv.org/abs/2611.40408)
代码：[namespace-ERI/FrontierSD](https://github.com/namespace-ERI/FrontierSD)

**问题**：长任务 Agent 常在前段表现良好、后段卡住；单一 outcome reward 无法指出当前瓶颈，普通 OPD 又不知道何时开始教学。**启发**：监督应集中在“已掌握前缀”与“未掌握后缀”的边界。**方法**：通过 entropy recall 与 action-support 定位 error frontier，生成 hindsight rule，再在原决策上下文中进行局部自蒸馏，并结合 GRPO。**特点**：同一 Agent 生成轨迹、规则并持续更新，形成递归训练环。**实验**：Qwen3-1.7B/4B 在 WebShop、ALFWorld、MiniHack 等环境评估。**结果**：4B 在 WebShop 和 ALFWorld seen 上分别比最强报告基线高 4.3 和 10.8 个百分点；ALFWorld unseen 达 91.8%。**结论**：教学位置应随能力增长向后移动。**产业贡献**：适用于浏览器 Agent 和复杂业务流程自动化。**评判**：边界式监督比全轨迹蒸馏更有针对性；仍需验证规则生成是否泄漏答案，以及多轮更新是否稳定。

### 45. [Clipstral: Image, Video, and Multilingual Text Embedder](https://arxiv.org/abs/2611.40240)
代码：[mistral/mistral-multimodal-embed](https://github.com/mistral/mistral-multimodal-embed)

**问题**：真实媒体库包含不同分辨率、视频和长多语种描述，紧凑开源 embedding 模型难以兼顾检索与分类。**启发**：统一视觉和文本空间时，应保留原始分辨率与视频时序信息，而不是强制缩放到单一输入规格。**方法**：1.24B 双塔模型，视觉塔支持原生尺寸和宽高比，视频增加轻量时空编码器，文本塔支持长文本和多语言。**特点**：图像、视频和文本共享 1,024 维空间；模型权重和推理包托管在 Hugging Face。**实验**：37 个图像/视频基准、四种分辨率，与 13 个开源 encoder 比较。**结果**：检索表现领先，分类排名第二；V*-classification 显示所有模型在细小视觉细节识别上仍接近随机。**结论**：跨模态检索已相当成熟，细粒度视觉识别仍是瓶颈。**产业贡献**：可用于媒体搜索、素材去重和多语种内容管理。**评判**：1.24B 体量和原生分辨率支持实用部署；GitHub 仓库主要是 demo 与 notebook，训练代码并未在该仓库公开。

### 46. [Granite Docling V2: Technical Report](https://arxiv.org/abs/2611.37727)

**问题**：文档理解常把页面压平成文本，丢失位置、阅读顺序、表格单元格和层级结构。**启发**：训练、标注和评测应共享一种能表示完整页面结构的紧凑语言。**方法**：推出 500M 与 2B 两种 VLM，直接将页面图像转成 DocLang；采用对齐、文档预训练、SFT 和带可验证奖励的 RL。**特点**：坐标和表格结构使用紧凑 token，2B 模型经过剪枝与蒸馏，500M 版本带密度路由。**实验**：使用 DocLang 原生标注重建评测集，并在结构级别评价。**结果**：摘要未给出统一数值；作者明确提醒新 ground truth 与原基准分数不可直接比较。**结论**：文档模型应优化结构恢复，而非只优化 OCR 字符准确率。**产业贡献**：适用于财务、合同、表单和科研文档处理。**评判**：表示与评测统一是重要贡献；新基准修订后必须保留旧版对照，避免排行榜失去可比性。

### 47. [Tracing LLM Bias across Training: an Empirical Study on Bias Emergence, Training Configurations, and Mechanisms](https://arxiv.org/abs/2611.41054)
代码：[notrandomath/bias-across-training](https://github.com/notrandomath/bias-across-training)

**问题**：偏见研究多关注训练后评测和缓解，较少追踪偏见在预训练、中训练和后训练中的形成机制。**启发**：要知道偏见何时出现，必须沿训练 checkpoint 追踪，而不是只比较最终模型。**方法**：分析超过 780 个 checkpoint、10 个随机种子和 25 种预训练数据配方，并用跨模型 activation patching 检查机制变化。**特点**：覆盖多个模型家族和偏见类别。**实验**：使用 CrowS-Pairs 与 StereoSet 等基准，分阶段比较偏见表现。**结果**：偏见在预训练早期便出现，之后整体较稳定；后训练对因果表示模式影响有限。**结论**：有效去偏可能需要在预训练阶段介入。**产业贡献**：为数据治理和模型风险审计提供训练期证据。**评判**：大规模 checkpoint 分析有价值，但基准偏见类型有限，不能直接推出所有社会偏见都应在预训练期解决。

### 48. [Metacognitive Unison Self-Evolution](https://arxiv.org/abs/2611.38731)
代码：[AgentEvolution-MUSE/MUSE](https://github.com/AgentEvolution-MUSE/MUSE)

**问题**：部署后的 Agent 通常固定不变，难以从持续交互中自主发现能力缺口并协调多组件改进。**启发**：自我演化需要一个元认知门控器决定何时进化，也需要可审计的交互监督。**方法**：MUSE 结合演化触发、交互证据构造辅助任务与奖励，以及参数核心和符号资产的协同更新。**特点**：目标是从人工维护走向 Stage-4 元认知自我演化。**实验**：在 APPWorld 上测试，并进行组件比较、监督审计和多轮分析。**结果**：作者报告机制具有可行性，但摘要没有提供足够的统一数值。**结论**：持续适应不仅是更新模型，还涉及多组件协调。**产业贡献**：对企业 Agent 的长期维护和技能资产管理有启发。**评判**：框架覆盖面广，风险也较大；需要严格控制自我修改权限、回滚机制和长期基准污染。

### 49. [RAR²: Reliability-Aware Rubrics as Rewards for Reinforcement Learning](https://arxiv.org/abs/2611.39795)

**问题**：Rubrics as Rewards 默认 rubric 判定稳定且可区分，实际 judge 可能对同一回答反复给出不同结果。**启发**：奖励信号不仅要看区分度，还要估计重复评估的稳定性。**方法**：分别估计同一回答的组内方差与不同回答间的组间方差，再用 Beta-Binomial 随机效应模型和 reliability gate 过滤不可靠 rubric。**特点**：把评估器噪声显式纳入奖励建模。**实验**：在不同模型规模、任务和 judge reasoning effort 下比较，并与专家评估一致性对照。**结果**：作者报告在多种设置下取得最佳表现，且与专家判断的一致性提高。**结论**：不稳定 rubric 不应直接进入 RL 奖励。**产业贡献**：适合开放式生成、专业问答和高风险文本评估。**评判**：统计建模合理；多次调用 judge 会增加成本，部署时需要明确可靠性收益是否抵消额外评估开销。

### 50. [TransHarness: From Benchmark Overfitting to Transferable Harness Evolution](https://arxiv.org/abs/2611.33757)
代码：[hustvl/TransHarness](https://github.com/hustvl/TransHarness)

**问题**：自动演化 coding harness 容易对演化基准过拟合，导致在新任务上收益消失。**启发**：应从同任务成功/失败对比中提炼可迁移的干预规则，并在跨任务回放中筛选。**方法**：将执行上下文触发器与诊断指导组合，使用独立语义选择保留真正有帮助的策略。**特点**：只需 300 条分布外源轨迹，不更新模型权重。**实验**：在多个代码 Agent、不同 harness 和跨 benchmark 任务上评估。**结果**：DeepSWE v1.1 达 76.4%，Terminal-Bench 2.1 达 95.5%，分别比最强基线高 2.4 和 5.6 个百分点。**结论**：harness 策略可以在一定程度上跨任务迁移。**产业贡献**：企业可通过工具层升级提升现有模型，而不必重新训练底座。**评判**：这是低成本系统优化的强案例；仍需确认 300 条源轨迹与目标任务的潜在语义重叠，以及长期迭代是否重新引入过拟合。

### 51. [Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors](https://arxiv.org/abs/2611.41803)
代码：[AlvinYH/Art2Sim](https://github.com/AlvinYH/Art2Sim)

**问题**：从视频恢复的人体动作看起来合理，却不一定能让机器人持续接触正确的可动部件并真实驱动关节。**启发**：动作重建必须同时理解接触对象、关节运动阶段和全身协调。**方法**：先做 contact-aware articulated reconstruction，再在冻结的 whole-body tracker 上学习物理残差策略。**特点**：把视频先验转换为针对具体 articulated asset 的可执行技能。**实验**：在真实视频、生成视频和 motion-captured 参考上评估，并测试策略蒸馏与机器人 retargeting。**结果**：真实视频执行成功率从最强物理 HOI 基线的 38.6% 提升到 68.1%；重建速度近 10 倍提升。**结论**：接触和关节阶段信息是视频到机器人技能迁移的关键。**产业贡献**：可降低人形机器人交互技能采集成本。**评判**：从重建到物理执行的链路完整；真实机器人规模、对象种类和接触传感器误差仍需进一步测试。

### 52. [Beyond Task Success: A Tool-Use Agent Efficiency Benchmark](https://arxiv.org/abs/2611.38972)
代码：[SeerRay-Lab/TAE-Bench](https://github.com/SeerRay-Lab/TAE-Bench)

**问题**：工具 Agent 可能用很多低效调用完成任务，也可能以高效路径获取关键证据；只看最终正确性无法区分。**启发**：工具轨迹应与任务所需证据图关联，而不是简单统计调用次数。**方法**：构建 191 个多模态长程任务，以 evidence graph 和可执行谓词识别不同工具序列中的有效证据。**特点**：统一基础 harness，尽量控制 Agent 框架差异。**实验**：评估 27 个前沿模型的最终正确性、证据获取和执行组织。**结果**：同一家族模型在工具偏好上更相似，但具体调用组织可明显不同；高性能版本通常减少调用和无关中间工作。**结论**：效率是 Agent 能力的重要组成，而非附属指标。**产业贡献**：有助于企业评估 API 成本、工作流时延和证据完整性。**评判**：任务设计有现实价值；基准构建约 12,000 美元，也说明高质量工具轨迹标注并不便宜。本轮未能读取完整正文，依据摘要与公开代码结构作保守分析。

### 53. [Privileged Teachers Were Never About Teaching Knowledge: They Were Thinking Switches All Along](https://arxiv.org/abs/2611.38946)
代码：[qiangqiang-he/thinking-switches](https://github.com/qiangqiang-he/thinking-switches)

**问题**：On-Policy Self-Distillation 中，特权教师究竟传递了解题知识，还是改变了学生的思考长度？**启发**：直接对齐教师与学生可能抑制而非增强学生推理。**方法**：提出 Teacher Reversal Alignment（TRA），显式推动学生偏离特权教师，并与 forward-KL 对齐比较。**特点**：即使教师解答与任务无关，偏离教师仍可能增加思考。**实验**：在 Qwen3 1.7B、4B、8B 上测试 AIME24，并分析推理长度和准确率。**结果**：作者报告三个规模上推理表现提升，同时生成更长；无关教师仍能产生增益。**结论**：教师信号可能更像思考开关，而非知识载体。**产业贡献**：提醒 RL/蒸馏系统重新审视教师信息的作用机制。**评判**：机制解释有趣，但更长推理并不必然更好；必须以等 token 预算、等延迟和独立测试区分“多想一会儿”与真正学到新能力。

### 54. [TERZI: Three-dimensional Garment Generation and Retargeting via Optimization-free Inference](https://arxiv.org/abs/2611.38028)
代码：[emirhanbilgic/TERZI](https://github.com/emirhanbilgic/TERZI)

**问题**：单图服装重建往往把衣物与身体融合，或需要每个对象耗时优化，且碰撞修复常放在推理后处理。**启发**：服装应从一开始就作为独立网格生成，并由目标身体条件化。**方法**：两个 flow-matching transformer 先预测服装占据的稀疏 3D 单元，再生成表面几何，并加入可微穿透惩罚。**特点**：同一服装可直接适配不同体型和姿态，无需 skinning 或物理仿真。**实验**：在 4D-DRESS 等基准评估服装重建和 retargeting。**结果**：Garment Chamfer distance 为 1.48 cm，优于最强基线 1.88 cm；蒸馏单步模型生成整套服装约 0.1 秒。**结论**：把身体条件和碰撞约束融入生成器能减少后处理。**产业贡献**：适用于虚拟试衣、数字人和服装资产制作。**评判**：推理效率亮眼；真实衣物的柔性、褶皱、材质和极端姿态仍需更广泛验证。

### 55. [RxnPFN: Towards Universal Training-free Prediction of Reaction Properties from Enantioselectivity to Yield](https://arxiv.org/abs/2611.38505)

**问题**：新底物和催化剂的筛选实验昂贵，文献中大量反应数据难以直接迁移到定量预测。**启发**：把反应角色、键变化和已有测量作为上下文，冻结模型也能在新反应上进行 in-context prediction。**方法**：用化学角色和断键/成键描述反应，再由预训练 tabular network 读取上下文数据并预测性质。**特点**：无需针对每个新项目重新训练，可通过添加新测量适配。**实验**：在 15,226 条不对称反应上评估，并测试多种反应类型和留出版物/配体家族设置。**结果**：总体 R² 为 0.856，高于同输入树模型的 0.814；氢化反应优势对映体判断正确率 96.9%。**结论**：反应文献可作为可检索的定量先验。**产业贡献**：可能减少催化剂筛选中的实验轮次。**评判**：训练免更新的应用很有价值；性能随先例相似度下降，远离训练文献分布时仍需实验确认。

### 56. [SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches](https://arxiv.org/abs/2611.35534)

**问题**：离线训练 speculative drafter 省算力，但 BF16 隐状态缓存可能达到 34–55TB，无法放进单节点磁盘。**启发**：隐藏状态的主方差集中在少量主成分，压缩时应按方差分配比特，并处理训练/推理表示不匹配。**方法**：SpecZip 使用 PCA 与 reverse water-filling 压缩缓存，并可将移除分量投影出 drafter 首层。**特点**：GPU 只解码保留分量，并与训练重叠。**实验**：以 Qwen3-4B 目标模型训练 DFlash drafter，覆盖四种目标模型。**结果**：16 倍压缩后缓存为 2.2–3.4TB，接受长度保持 BF16 的 99–101%，吞吐比在线训练高 1.95–3.25 倍。**结论**：训练数据缓存也可以利用 KV 压缩思想，但需要考虑监督信息分布。**产业贡献**：降低 speculative decoding 系统训练的存储门槛。**评判**：工程价值明确；仍需核算 PCA 基底成本、数据分布变化和超大 MoE 目标模型上的维护开销。

### 57. [Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation](https://arxiv.org/abs/2611.37211)

**问题**：单一 VLA 难以把多个已学技能组合成未见过的长程任务。**启发**：技能专家可在权重空间组合，避免为每种新任务重新采集动作标签。**方法**：SPELL 先训练单技能 LoRA expert，再由 meta-network 根据语言指令和视觉示范生成任务所需 adapter，并在执行中动态切换。**特点**：不需要目标任务动作标注或测试时梯度更新。**实验**：在 CALVIN、LIBERO-10、Isaac Sim 和真实 Franka Panda 上测试未见任务组合。**结果**：作者报告长程执行优于单体策略和非组合 adapter 生成方法，摘要未给出统一数值。**结论**：技能级权重组合可作为长程操作的一种适配机制。**产业贡献**：有助于把机器人技能库扩展成可组合能力。**评判**：组合路线自然，但任务阶段边界识别和 adapter 切换时的动作连续性是部署关键。

### 58. [From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons](https://arxiv.org/abs/2611.41711)

**问题**：Video LLM 可能识别了事件先后顺序，却在独立判断一句时间关系陈述时失败。**启发**：同一视频内保持事件描述不变、只改变顺序，可消除跨视频评分偏移。**方法**：TemporalJudge 生成内容保持一致的正确/重排负例，以自生成比较提供时间顺序监督，并用内容锚点保留语义判断。**特点**：训练不依赖人工标注的时间 claim 或时间标签。**实验**：跨多个 video LLM 与基准评估时间关系判断，并测试粗粒度定位迁移。**结果**：作者报告时间判断稳定改善，并迁移到时间定位和连接词关系判断。**结论**：时间推理需要专门训练评测，而不能由事件识别能力推断。**产业贡献**：适合视频审核、事件取证和多媒体问答质检。**评判**：自生成对比数据成本低；模型可能学会特定重排模式，仍需真实用户陈述和复杂多事件验证。

### 59. [Less Is More: Semantic Curation of Earth Observation Data for Self-Supervised Learning](https://arxiv.org/abs/2611.41412)
代码：[gastruc/GeoSelect](https://github.com/gastruc/GeoSelect)

**问题**：卫星档案空间冗余高，地理和元数据抽样未必能保留最有价值的语义多样性。**启发**：可用冻结 EO 模型的全局与局部特征选择更有信息量的观测。**方法**：GeoSelect 一次遍历 embedding，联合考虑跨观测全局多样性和单观测内部 patch 多样性，选出固定预算子集。**特点**：无需训练筛选器，预训练模型从头训练以避免评估泄漏。**实验**：Sentinel-2 Major-TOM 与 S2-NAIP 多时相档案，评估分类和分割。**结果**：仅用 1% 数据预训练，分类平均提升 2.4 分，分割 mIoU 提升 2.2。**结论**：数据语义策展可同时减少训练成本并提高表征质量。**产业贡献**：对遥感、地理智能和大规模视觉预训练有直接价值。**评判**：实验协议较严谨；需要评估不同地区、传感器和灾害长尾样本是否被多样性选择意外丢弃。

### 60. [Will It Render? Learned Attention Steering for Object Presence in Text-to-Video](https://arxiv.org/abs/2611.40949)
代码：[benf22/will-it-render-code](https://github.com/benf22/will-it-render-code)

**问题**：文本到视频模型在多对象提示下容易漏画对象，手工 attention 目标又只是间接代理。**启发**：直接预测对象最终是否会出现在视频中，再把该预测变成推理时 steering 信号。**方法**：用生成器自身轨迹和自动检测标签训练仅 37K 参数的 AttnSteer，并在推理时通过梯度调整 latent。**特点**：无需重新训练大视频生成器，也支持帧级时间控制。**实验**：在 LTX-2、Wan2.1、CogVideoX 上比较 all-object accuracy 和 temporal specificity。**结果**：对象完整率分别从 51.1% 提升到 75.5%、40.4% 到 59.9%、56.1% 到 65.9%；时间特异性从 35.7% 提升到 52.6%。**结论**：轻量可学习的推理期控制器可以弥补生成器的对象遵循缺陷。**产业贡献**：适用于广告视频、产品展示和多主体短视频生成。**评判**：参数量小且跨生成器测试有吸引力；自动检测标签可能偏向可检测对象，需验证复杂遮挡和细粒度关系。

### 61. [MoTA: Moment-Tilted Attention for Looped Transformers](https://arxiv.org/abs/2611.39477)

**问题**：循环 Transformer 的后续注意力读取目标隐含在隐藏状态更新中，缺少显式的检索目标控制。**启发**：前一轮读取结果可以形成下一轮注意力分布的目标矩。**方法**：Moment-Tilted Attention 用 soft moment matching 移动注意力加权均值，同时限制分布偏离原注意力，并用协方差求修正方向和闭式步长。**特点**：为对偶目标提供下降保证，不需要任意搜索更新幅度。**实验**：四种模型规模上比较预训练表现，并在数学中期训练后测试推理与科学问答。**结果**：作者报告相较标准 looped Transformer 聚合预训练表现一致改善，大模型数学适配收益更明显。**结论**：循环注意力可以通过显式目标引导检索。**产业贡献**：为循环架构提供一种可解释的检索控制机制。**评判**：理论形式优雅；应进一步分析计算开销、数值稳定性和在非循环模型中的收益边界。

### 62. [Eureka: Lean Proofs as a Public Research Service](https://arxiv.org/abs/2611.41292)
代码：[by-eureka/eureka](https://github.com/by-eureka/eureka)

**问题**：形式化数学证明的模型能力、成本和结果可信度难以同时满足。**启发**：让模型提出证明，再由独立 Lean kernel 校验，可将生成能力与正确性认证分开。**方法**：以开源模型和研究计算集群运行证明搜索，验证用户命题未被修改并重放证明。**特点**：不进行任务专属训练，发布运行记录和 harness。**实验**：八个竞赛数学、研究生随机过程和程序验证基准，共 2,012 条。**结果**：证明 1,896 条，覆盖率 94.2%；PutnamBench 证明 670/672，按作者口径约 0.17 美元/题。**结论**：形式化 checker 能把高风险数学生成变成可验证服务。**产业贡献**：适用于形式化验证、程序正确性和数学研究辅助。**评判**：独立内核验证是强可信机制；成本统计、失败重试和服务排队时间仍应纳入实际使用总成本。

### 63. [RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning](https://arxiv.org/abs/2611.37149)

**问题**：固定多 Agent 链对简单问题过度思考，对困难问题又可能传播前序视觉误差。**启发**：可以观察初始 Agent 的答案是否稳定，再决定是否停止或重置上下文。**方法**：周期性读取临时答案；若置信度稳定则早停，否则丢弃未完成推理文本，仅把相关图像区域交给验证 Agent。**特点**：无需训练，结合 trace-replay policy search 调整策略。**实验**：在 MMStar、MathVista、WeMath 上测试 Qwen3-VL-8B/4B，并迁移到文本任务。**结果**：准确率提高 3.1%/3.4%，token 成本降低 24–39%，推理加速 1.6 倍。**结论**：多 Agent 系统的效率来自按难度动态分配计算。**产业贡献**：可降低多模态 Agent 的推理成本和延迟。**评判**：早停与视觉重置很实用；置信度稳定不一定代表答案正确，需防止模型过早自信。

### 64. [PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation](https://arxiv.org/abs/2611.37223)
代码：[showlab/PRFT](https://github.com/showlab/PRFT)（README 标注代码 Coming Soon）

**问题**：教师轨迹可能在前缀已得到正确视觉判断，却因后续重复自检而未结束；按最终答案筛选会丢掉有价值前缀，完整轨迹监督又会模仿尾部循环。**启发**：应判断推理前缀是否已经包含正确答案，并只监督信息密集部分。**方法**：Prefix Reward 从缓存教师状态读取前缀正确性，Prefix Credit Assignment 只训练有效前缀并补上干净终止。**特点**：不需要把未完成轨迹全部丢弃。**实验**：4B/9B VLM、科学 VQA 和外部图表/数学基准，与 RFT、SFT 和在线 RL 比较。**结果**：自然准确率分别提升 6.7 和 4.7 个百分点，思考 token 减少约一半。**结论**：推理轨迹的价值可能集中在前缀，而非最终停止位置。**产业贡献**：有望降低多模态推理蒸馏的数据浪费。**评判**：前缀信用分配很有启发；完整代码尚未发布，需核实前缀正确性估计是否引入额外偏差。

### 65. [Mixture of Looped Modalities](https://arxiv.org/abs/2611.41582)

**问题**：多模态 Transformer 通常让所有模态经过相同深度，无法按生成难度分配计算。**启发**：条件模态和生成模态对计算深度的需求并不相同。**方法**：MoLo 为每种模态设置独立循环深度网格，同时通过联合注意力读取其他模态的最新状态。**特点**：单一 checkpoint 可在推理时为不同模态选择不同循环次数。**实验**：188M 参数模型进行文本到图像和图像到文本生成，并比较不同深度配置。**结果**：生成模态随循环次数增加而改善，条件模态通常一轮已足够；在 15 个公开文本到图像系统中超过 13 个。**结论**：多模态生成的计算预算可以按模态动态分配。**产业贡献**：可能降低多模态生成的无效计算。**评判**：小模型达到强基线很有意思；需要评估不同模态网格组合的延迟、显存和训练稳定性。

### 66. [Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop](https://arxiv.org/abs/2611.39968)

**问题**：自动进化 harness 的计算路由器可能提升任务得分，却突破 token 预算并产生大量无效搜索。**启发**：不要直接丢弃超预算方案，可以根据真实消耗测量后再修订。**方法**：在每个推理层级记录 token 用量，用 measure-then-revise 调整昂贵路由器。**特点**：以未见任务和固定输出预算约束演化。**实验**：75 次完整循环、966 个 harness、超过 44.5 万条 tau-bench 对话。**结果**：预算违规从 38/72 降至 2/72，浪费搜索轮次减少 53%；修订组 held-out 增益平均 11.6±2.9 个百分点，高于丢弃重采样的 5.4±6.4。**结论**：harness 自我改进需要把推理成本作为硬约束。**产业贡献**：适用于企业 Agent 的成本—质量路由。**评判**：实验规模较大；预算口径和任务随机性仍会影响结果，线上部署需要动态成本监控。

### 67. [What Compact MoE Models Reveal About Coding Harnesses](https://arxiv.org/abs/2611.38385)

**问题**：同一小型 MoE 模型在不同 coding harness 中表现差异很大，单一总分掩盖了哪些问题被解决。**启发**：模型与 harness 是协同系统，应该分析逐任务成功集合和工具轨迹。**方法**：四个紧凑开源 MoE 在 413 个 SWE-bench-Live MultiLang issue 上运行五种 harness，统一报告配置和共同可评测样本。**特点**：比较模型、harness 和具体配对的独占成功案例。**实验**：分析 411 个共同合格 issue 的成功重叠、编辑行为、规划占比和工具拒绝后的恢复。**结果**：每个模型与每个 harness 都贡献了独占成功；同样的模型在不同 harness 中会编辑不同文件并保留不同补丁。**结论**：coding Agent 能力不能只归因于底座模型。**产业贡献**：为代码 Agent 选型和 harness 优化提供任务级依据。**评判**：过程记录有价值；模型版本和 harness 版本变化很快，基准需要持续维护。

### 68. [Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction](https://arxiv.org/abs/2611.41905)

**问题**：前馈多视图重建速度快，但跨视角几何可能不一致；传统 SfM 全局一致，却较稀疏。**启发**：把 SfM 的全局几何结构作为显式 scaffold 注入密集点图预测。**方法**：将 patch 对齐的 SfM point token 输入 pairwise pointmap predictor，再用全局对齐与 SfM anchoring 融合。**特点**：保留图像 token 推理，同时利用经典几何约束。**实验**：ScanNet++、ETH3D、Tanks&Temples 和跨域 MV-dVRK 等基准。**结果**：整体优于多种前馈重建与几何条件基线，低重叠和无重叠区域收益尤其明显。**结论**：经典几何与学习式预测可通过 token 接口互补。**产业贡献**：适合机器人建图、数字孪生和多视图资产重建。**评判**：组合思路稳健；SfM 失败、动态场景和极低纹理环境仍会限制 scaffold 质量。

### 69. [Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding](https://arxiv.org/abs/2611.36444)

**问题**：脑信号对齐到多个视觉模型时，单一融合空间可能丢失不同教师各自的相似度结构。**启发**：共享脑表征与多个教师专属空间可以并存，再组合各自匹配分数。**方法**：BHA 联合学习脑编码器和融合视觉目标，同时训练教师专属 readout，并将语义与空间适配器连接到生成器。**特点**：共享表示不强制所有教师投影到同一几何空间。**实验**：在 EEG、MEG 的被试内检索上评估，并分析不同教师对图像区域的贡献。**结果**：作者报告检索性能提升，低 EEG 数据量时收益仍在。**结论**：教师多样性可以成为脑视觉解码的有效监督。**产业贡献**：对脑机接口和神经影像检索有研究价值。**评判**：方法尊重不同视觉表征的互补性；跨被试泛化和临床可用性尚未由摘要结果证明。

### 70. [What Makes Decoder-Based Sentence Embeddings Strong? Rethinking Encoder and Decoder Architectures for Sentence Embeddings](https://arxiv.org/abs/2611.41554)
代码：[iamtatsuki05/MIREI](https://github.com/iamtatsuki05/MIREI)

**问题**：decoder embedding 模型表现强，究竟来自 decoder 架构还是更大规模的预训练，尚未被公平比较。**启发**：只有参数量、tokenizer、数据和训练流程匹配，才能分离架构与预训练迁移效应。**方法**：在日英两种语言、0.5B/1B 模型规模下匹配 encoder/decoder 训练条件。**特点**：同时研究随机初始化与已有大规模预训练模型适配。**实验**：比较最高 20B token 从头训练，以及 10T token 预训练 decoder 的适配表现。**结果**：从头训练时 encoder 平均优于 decoder；大规模预训练 decoder 适配后反超。**结论**：decoder embedding 优势主要来自预训练迁移，不是架构天生更强。**产业贡献**：帮助团队决定从头训练 encoder，还是适配现有 decoder。**评判**：匹配实验很有说服力；不同 pooling、目标函数和语言分布仍可能改变结论。本轮未能读取完整正文，依据摘要和公开实验仓库分析。

### 71. [Semantic Detour Flow: Pixel Diffusion that Decides Semantics First](https://arxiv.org/abs/2611.38522)
代码：[quandao10/detour-flow](https://github.com/quandao10/detour-flow)

**问题**：像素扩散细节保真，但收敛慢；语义潜空间扩散收敛快，却受解码器限制而丢失细节。**启发**：高噪声阶段更适合学习语义原型，低噪声阶段再转向像素细节。**方法**：Detour 在高噪声阶段沿冻结 DINOv2 特征路径去噪，随后逐渐交接给 RGB 像素流；采样仍直接在像素空间完成。**特点**：训练使用语义引导，推理不需要外部 encoder/decoder。**实验**：ImageNet 256/512 和文本到图像生成，对比相同网络规模和训练预算。**结果**：20 epoch 时 FID-10K 从 92.8 降至 38.8；长训 FID-50K 为 256 分辨率 1.43、512 分辨率 1.59。**结论**：语义先行、细节收敛的训练路径可改善像素扩散效率。**产业贡献**：可能降低高保真图像生成的训练成本。**评判**：指标提升幅度大，值得复验；需要确认不同视觉教师、文本条件和非 ImageNet 数据上的稳健性。

### 72. [Manifold Pretraining Engineering: Right Geometry, Right Time, Right Place](https://arxiv.org/abs/2611.38504)
代码：[yihuaihong/manifolds](https://github.com/yihuaihong/manifolds)

**问题**：可解释性发现的概念流形通常只用于描述训练后的模型，很少反过来指导训练。**启发**：若某类概念具有规律几何结构，可在训练中把表示拉向相应流形。**方法**：增加 manifold prior 辅助损失，让每个概念 token 对齐目标流形上的对应点。**特点**：强调几何、训练时机和作用 token 三者都要匹配。**实验**：从 53M 到 1.07B 模型，测试数字、维度等六类概念，并在 OLMo-2-7B 上验证微调。**结果**：53M 模型稀缺算术数据下加法准确率从 18% 提升至 70%；7B 模型达到 90% 准确率约快 5 倍，最终达到 100%。**结论**：解释性结构可能转化为训练归纳偏置。**产业贡献**：为结构化推理和小样本技能学习提供新思路。**评判**：结果令人关注，但部分 prior 直接编码答案结构，必须严格区分归纳偏置与答案泄漏。

### 73. [LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture](https://arxiv.org/abs/2611.38945)
代码：[fjscfy/LandV](https://github.com/fjscfy/LandV)（公开目录以 inference 与 benchmark 为主）

**问题**：自动驾驶世界模型联合生成视频和 LiDAR 时，统一主干会损害模态专长，间接场景表示又限制跨模态交互。**启发**：保留视频和 LiDAR 的独立生成路径，再通过显式几何对应进行双向对齐。**方法**：采用非对称双流架构、轻量无 VAE LiDAR 分支、Local Geometry Refinement 和 Adaptive Reciprocal Alignment loss。**特点**：同时关注视觉质量、对象一致性和跨模态几何一致性。**实验**：在 nuScenes 上建立统一生成与几何对齐评测。**结果**：作者报告视频与 LiDAR 生成质量有竞争力，跨模态几何一致性显著改善。**结论**：多模态世界模型需要模态专属建模和明确的几何约束。**产业贡献**：适用于自动驾驶场景模拟和传感器联合生成。**评判**：结构合理；当前公开仓库主要是推理与基准，训练复现和真实闭环驾驶价值仍需更多材料。

### 74. [Osler: Open Medical Decision Models and MedDecide-Bench](https://arxiv.org/abs/2611.39842)
代码：[abhinand5/MedDecide](https://github.com/abhinand5/MedDecide)

**问题**：真实 EHR 决策是多选项、结构化、需校准的判断任务，生成式模型在长选项和临床文书上容易失准。**启发**：对有限候选项直接输出概率分布，比生成长文本更符合临床工作流。**方法**：发布 Osler-4B/9B 非生成决策模型，使用 per-item weighting、动态选项数增强、格式匹配 KL 正则和开发集温度校准。**特点**：单次 prefill 对 2–255 个选项评分。**实验**：14 个模型、9 个数据集、35,769 个样本，并做隐私与成员推断审计。**结果**：Osler-9B 总体 macro accuracy 78.0%，高于 27B 对照的 76.0%；新鲜数据准确率 90.1%，ECE 0.023，延迟 33.7ms。**结论**：医疗决策模型应优先优化选项覆盖、校准和真实文书适配。**产业贡献**：可用于诊断编码、试验筛选和药物警示辅助。**评判**：非生成式路线很实用；临床部署仍需要外部验证、医生监督和严格的责任边界，隐私审计不能替代全面安全评估。

### 75. [Universal Procedural Boundary Decision Map: Constant-Storage Real-Time Edge Triage Across Heterogeneous Domains](https://arxiv.org/abs/2609.25498)
代码：[pCwOrM/answerr](https://github.com/pCwOrM/answerr)

**问题**：边缘侧实时分流不希望依赖大模型的高显存、网络延迟和随机输出。**启发**：将判定压缩成固定存储的程序化边界计算，可能实现低延迟确定性分流。**方法**：WERR Map v3.0 用 24-byte seed 和复数边界动力学计算分类/分流，再组合多尺度融合与在线校准。**特点**：宣称 0B VRAM、亚 10ms 和跨领域复用。**实验**：报告 Snake AI、WebMCP、Jevenator 等任务和多个封存测试集。**结果**：报告 411.9 moves/s、p50 1.32ms，WebMCP 49/49；另有 120B 五域 atlas 结果。**结论**：作者主张程序化边界可承担部分 System-1 分流。**产业贡献**：若经独立验证，可能适用于 API gateway、安全联锁和边缘 triage。**评判**：本项需高度审慎：理论与术语较特殊，基准多由作者自建，部分统计样本量较小，缺乏广泛独立复现；不能据此认定其普遍替代神经模型。

### 76. [Orbital Error Dynamics: Self-Organized Boundary Surfing, Heavy-Tailed Stochastic Escape, and Adaptive Gradient Gating in Zero-Storage Procedural Neural Synthesis](https://arxiv.org/abs/2609.30115)

**问题**：作者认为传统神经网络权重存储、梯度下降和在线扰动鲁棒性存在成本与稳定性问题。**启发**：尝试用低维动力系统在推理时生成临时权重，并用边界轨迹和重尾跳跃避开局部陷阱。**方法**：OED v4.0 以 24-byte seed 驱动复数二次映射，结合边界走廊损失、Cauchy escape 和自适应梯度门。**特点**：强调常量存储和非平衡动态优化。**实验**：在 Two-Moons、Two-Spirals、UCI Breast Cancer/Wine 和扰动测试中报告结果。**结果**：作者报告多项小数据集准确率、13.1–104.4 倍权重存储减少及扰动下降改善。**结论**：作者主张动态生成权重可用于特定小型任务。**产业贡献**：若成立，可能对低资源分流和嵌入式推理有启发。**评判**：证据尚不足以支持广泛神经网络替代；基准规模、实现可复现性、统计检验和与强小模型基线的公平比较都需要第三方审计。

### 77. [TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations](https://arxiv.org/abs/2611.38796)

**问题**：线上问诊 Agent 不仅要给出临床判断，还要通过多轮沟通收集证据、回应患者顾虑并正确执行转诊和随访。**启发**：应把临床决策、沟通质量和工具执行分开计分，再要求三者同时通过。**方法**：构建 996 个多轮案例，结合患者脚本、模拟器和可持久化医嘱/转诊环境。**特点**：包含 579 个公开来源案例和 417 个去标识化真实中文问诊案例。**实验**：评估 12 个模型家族，分开测量 Clinical Decisions、Consultation Quality 和 Tool Use。**结果**：公开集最强多模态配置 Overall pass rate 仅 23.4%；临床决策较好的模型仍常在工具执行上失败。**结论**：临床知识不等于可安全完成问诊。**产业贡献**：为医疗 Agent 上线设置端到端门槛。**评判**：任务设计重要；患者模拟器的真实性、中文私有数据的代表性和潜在误导性陈述需要更深入审计。

### 78. [HumanDec: Are System One Decision Models Better Predictors of Human Visual Choices?](https://arxiv.org/abs/2611.41675)
代码：[dengzhe-hou/HumanDec](https://github.com/dengzhe-hou/HumanDec)

**问题**：预训练视觉决策模型是否比普通 backbone 更能预测人类视觉选择，以及这种优势能否在人工监督后保留。**启发**：初始拟合好不代表经过人类选择训练后仍然能泛化。**方法**：用两组匹配模型比较初始性能、人类选择微调和跨数据集迁移，并分析模型是否复现人类具体错误。**特点**：不仅测整体 NLL，也检查人类犯错时模型是否犯同样的错。**实验**：六个外部设置和 source-nonoverlapping ImageNet16H。**结果**：决策模型起始表现较好，但人类选择训练在 18 组对比中有 16 组削弱或逆转其优势；ImageNet16H 上 36 组区间中有 29 组支持正确标签训练。**结论**：模型拟合人类选择并不必然带来更好的跨域预测。**产业贡献**：对人机协作、用户行为预测和以人为中心的视觉系统有价值。**评判**：研究问题重要，尤其是区分整体似然与具体错误模仿；仍需扩展到更多人群和真实决策场景。

### 79. [Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models](https://arxiv.org/abs/2611.37247)
代码：[Songyao-Jin/less-fusion-same-action](https://github.com/Songyao-Jin/less-fusion-same-action)

**问题**：MoT 机器人策略在各层维持密集专家连接，但这些连接对下游任务适配是否都必要并不清楚。**启发**：如果大量跨专家连接冗余，结构化剪枝可以降低部署成本而不必重训模型。**方法**：在多个架构和操作基准上稀疏化预训练 MoT，再提出将跨专家连接集中在早期层的结构化剪枝。**特点**：可截断未使用的条件层，并减少历史 KV 缓存。**实验**：RoboTwin Easy/Hard 和 LIBERO，比较成功率、参数量、显存和 chunk latency。**结果**：大量连接可移除而基本保持任务表现；部署时参数、显存和延迟下降。**结论**：密集专家融合存在可利用的结构冗余。**产业贡献**：适合资源受限的机器人部署。**评判**：剪枝比重训更易落地；需检查不同任务分布下被移除连接是否在后续适配中重新变得重要。

### 80. [LensLapse: In-Browser Logit Lens for Interactive Exploration of Language Model Training Dynamics](https://arxiv.org/abs/2611.41539)
代码：[iamtatsuki05/lenslapse](https://github.com/iamtatsuki05/lenslapse)

**问题**：常见 logit lens 工具只比较单个 checkpoint，难以直观看到知识和预测偏好如何随训练演化。**启发**：将 checkpoint 时间轴与逐层 token 预测结合，研究者可以交互式观察表示变化。**方法**：LensLapse 提供浏览器内 checkpoint scrubber，对多模型家族和多语言 checkpoint 做逐层预测可视化。**特点**：本地推理，不需要服务器或 API key，用户 prompt 不离开设备。**实验**：展示五个模型家族和三组多语言 checkpoint 套件，并支持本地模型。**结果**：主要贡献是可用工具和交互体验，没有统一预测性能指标。**结论**：训练动态可视化能补足静态 checkpoint 分析。**产业贡献**：适合模型研究、教学和内部调试。**评判**：隐私友好且门槛低；logit lens 只是读出近似，不能单独作为内部表征机制的因果证据。本轮未能读取完整论文正文，依据项目文档和摘要分析。

### 81. [Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?](https://arxiv.org/abs/2611.38097)
代码：[Yangxinyee/steering-out-of-the-loop](https://github.com/Yangxinyee/steering-out-of-the-loop)

**问题**：权重空间编程带来的推理准确率提升，究竟是增加了新能力，还是释放了模型原本已有但被解码循环遮蔽的能力。**启发**：应估计未编辑模型在多种解码修复下的经验可达范围，再统计真正超出该范围的正确答案。**方法**：提出 beyond-reach test，并与 thinking-off、self-answer fine-tuning 和蒸馏控制比较。**特点**：将能力新增与解码释放区分开来。**实验**：审计 Qwen3.5-0.8B 在 MATH-500、GSM8K 等任务上的权重编辑。**结果**：编辑 0.016% 权重后报告 MATH-500 提升 40.2 分，但关闭 thinking 单独恢复了复现增益的 93%；编辑新增的正确答案大多在原模型解码可达范围内。**结论**：该案例主要释放既有能力，而非创造新的推理能力。**产业贡献**：为模型权重编辑宣传和评测设立更严格标准。**评判**：这是对 WSP 叙事的重要反证；beyond-reach 仍依赖解码策略集合，但作者通过多个控制增强了论证。

### 82. [Teaching Students to Stand on Their Own: Distilling Vision Foundation Models for Fine-Grained Few-Shot Class-Incremental Learning](https://arxiv.org/abs/2611.33749)

**问题**：细粒度 few-shot class-incremental learning 中，新类别样本少、类别相似，学生模型蒸馏后仍落后于视觉基础模型教师。**启发**：学生不仅要匹配教师单张图像特征，还要学习教师如何比较不同图像以及这种关系如何变化。**方法**：STAND 固定教师分类器副本，用复合图像训练关系蒸馏和差异蒸馏，最后通过长度校准原型分类新类别。**特点**：冻结学生后仍可增量接纳新类别，推理成本较低。**实验**：在多个 FG-FSCIL 数据集评估，并跨学生 backbone 和更广泛数据集验证。**结果**：作者报告达到 SOTA，且保持较低计算成本；摘要未给出统一数字。**结论**：关系结构蒸馏比单纯对齐输出更适合细粒度增量学习。**产业贡献**：适合商品细分类、工业缺陷和持续扩展的视觉目录。**评判**：关系蒸馏思路有价值；需要检查复合图像构造是否与真实部署分布一致，以及类别数量持续增加后的校准稳定性。

---

## 二、当日研究热点与趋势研判

### 1. Agent 的核心竞争力转向状态管理和过程控制

Skill-Venus 让 Agent 在执行过程中重新检索技能；LiveCue 用交互协议和状态提交组织冻结 VLM；Bowerbird 将行为策略演化后内化；FrontierSD 把教学位置对准当前错误边界；TAE-Bench 则揭示工具使用的效率差异。它们共同说明，下一阶段的 Agent 产品不会只靠更大的模型赢得优势，**任务状态、记忆、证据链、预算和回退策略**会成为决定可靠性的关键工程层。

对业界的直接启示是：不要只记录最终成功率。至少应同时记录调用次数、有效证据、无效中间步骤、状态更新、重试、回退和人工接管率。没有这些过程指标，模型升级带来的真实收益很难被准确归因。

### 2. 世界模型与机器人研究正在收敛到“可执行的场景状态”

Paintress 解决外观重访一致性，Mundo 让场景程序参与物理模拟，PAN 2 将概念状态与感知状态联合预测，Art2Sim 把视频动作变成可执行人形交互，RoboRecast 和 Real2Worlds2Real 则把失败诊断、数字孪生和策略训练接在一起。研究路径逐渐从生成一段看起来合理的视频，转向维护一个可修改、可验证、能响应动作的世界状态。

这条路线对机器人、自动驾驶和数字孪生平台都有价值，但也有一个必须正视的难题：**模拟中的物理正确性不等于真实世界的安全性**。接触、摩擦、柔性物体、传感器噪声和执行器延迟，仍需要真实机器人测试来闭环验证。

### 3. 评测基准正在从“结果分数”走向“可审计证据”

AAAWorld 发现自动 checklist 与玩家体验相关性较弱；MarrBench 将图像从程序沙箱中隔离，避免模型借助外部工具伪装感知；NL2Repo-Pro 发现高测试通过率仍可能对应大量未完整交付的功能；TeleMedBench 进一步表明临床决策能力不等于完整问诊能力。评测设计正越来越接近真实产品验收：检查结果，也检查过程和证据来源。

企业在采用新基准时，应特别审查任务泄漏、测试集更新、评测器偏差、数据许可、人工标注一致性和成本。基准越接近真实场景，构建和维护成本通常越高。

### 4. 长上下文优化由缓存技巧转向架构协同

MeT 把记忆容量变成独立架构维度；RiRoPE 让位置编码适应稀疏注意力；TALA 共享循环阶段的 token 基础 latent；ReSQue 估计未来问题关注的缓存 token；SpecZip 则压缩训练阶段的隐状态缓存。它们说明长上下文不是简单增加窗口长度，而是需要同时考虑表示冗余、位置分布、未来查询和硬件执行。

工程团队应同时测量峰值显存、稳态显存、首 token 延迟、持续吞吐、缓存淘汰后的任务质量和长时间运行稳定性。只报告一个上下文长度数字，已经不足以判断系统是否真正可部署。

### 5. 多模态生成开始强调结构、意图和可编辑性

Semantic Forcing 用语义规划维持事件演化；ThinkerBell 在生成前理解轨迹；Ref-Renderer 分离几何与外观资产；ANON 先决定画布扩展，再调用 outpainting；IrisMix 把妆容保留为可编辑层；Granite Docling V2 则把文档转换为结构化 DocLang。共同趋势是：生成结果不再只是最终像素，而是需要可解释、可修改、可复用的中间结构。

这会推动视频编辑、3D 内容生产、文档自动化和设计工具从“提示词生成器”向“结构化创作环境”演进。

### 6. 训练数据与奖励信号的质量成为新的瓶颈

GeoSelect 说明减少冗余数据可能比盲目扩大语料更有效；IdeaReward 和 RAR² 分别处理研究构想评价与 rubric 奖励可靠性；TGR-Reliance 指出 grounding 数据必须让证据真正成为答案的必要条件；LoopTitan 和 HumanDec 则展示了匹配对照对识别真实收益的重要性。数据和奖励的质量，会直接决定模型最终学到什么。

研究团队应将数据来源、标注协议、负例构造、评估器稳定性和分布外测试作为训练方案的一部分，而不是项目末尾的补充说明。

---

## 三、代码仓库核验与复现状态

### 仓库可访问性

- 从论文元数据识别到 49 个 GitHub 链接。
- 48 个仓库可以读取；Eidetic Code World Model 的 GitHub 地址本轮返回 404。
- 48 个可访问仓库均检查了 README 与根目录结构。
- 对代表性项目抽查了模型、训练、评估、推理和 harness 源文件；本次并未在本地重新训练或复现论文结果。

### 需要特别标注的代码状态

| 论文/项目 | 仓库观察 | 复现判断 |
|---|---|---|
| LoopTitan | 有 src、configs、recipes、eval、tests | 训练与评估结构较完整 |
| AAAWorld | 有 generation、scoring、prompts、arena | 基准和生成流程可检查 |
| Skill-Venus | 有 training、benchmarks、evaluation、skills | 检索训练与评测入口可检查 |
| EmbodiedExploreGym | 有环境、任务、工具和测试目录 | 环境代码较完整，仍需部署 Unreal 依赖 |
| MarrBench | 有 harness、tasks、sandbox、scripts | 评测执行链可检查 |
| TGR-Reliance | 有 regap、relianeedle、training | 数据与训练组件可检查 |
| DriveStreamBench | 有 protocol、metrics、models、training、tests | 评测工具链较完整，源视频需按许可单独获取 |
| Semantic Forcing | 根目录目前只有 README | 未见完整训练/推理实现 |
| MeT | 根目录主要是 README、docs、assets | 未见完整训练实现 |
| ReSQue | 根目录主要是 README、assets | 未见完整算法代码 |
| PRFT | README 明确标注 Code Coming Soon | 暂不具备完整复现条件 |
| Clipstral | GitHub 主要提供 demo、notebook；模型权重和推理包在 Hugging Face | 训练代码未在该仓库公开 |
| LandV | 公开目录以 inference、benchmark 为主 | 可检查推理，训练复现受限 |
| RoboAgentLab | 论文链接指向 awesome reading list | 不能将其等同于完整平台实现 |
| Eureka | README 标注 In development，包含 harness、Lean 工具与脚本 | 可检查服务框架，运行环境依赖较重 |
| Eidetic Code World Model | GitHub 返回 404 | 当前无法核验代码 |

### 代表性源码抽查记录

- LoopTitan：检查了模型执行顺序和优化器参数分组实现，确认仓库把物理参数所有者、循环调用和优化器分组显式区分。
- Skill-Venus：检查了跨 rank 候选聚合和已知正例掩码的对比损失实现。
- AAAWorld：检查了反馈读取、评分范围校验以及反馈始终对应上一可玩版本的流程。
- MarrBench：检查了 Agent 工具接口、无图沙箱和程序输出评分入口。
- Mundo：检查了场景物理编辑逻辑，确认对象的质量、摩擦、重力和碰撞部件会写入可执行场景。
- ZETA：检查了高频 Agent 的策略循环、执行器选择和控制状态管理。
- RiRoPE：检查了 OLMo3 双 RoPE 实现，看到其按 attention type 分配 rotary embedding。
- WSP-VLM：检查了权重导出、编辑校验和私有评估前重复验证流程。
- GeoSelect：检查了全局聚类、局部多样性和冗余度计算代码。
- Detour：检查了 denoiser 中语义路径与像素路径的训练状态构造。
- TALA：检查了循环 decoder 与 attention memory 传递接口。
- MedDecide：检查了 pointer head 与候选项评分模块。
- FrontierSD：检查了独立 vLLM 推理服务的资源隔离和端口分配。
- VimRobo：检查了问题类型、搜索预算和记忆检索配置。
- MUSE：检查了元认知门控器的证据构建、诊断和路由接口。

## 四、独立判断：哪些 idea 真正值得投入

### 值得优先复现

**LoopTitan、TGR-Reliance、GeoSelect、RiRoPE、TALA、SpecZip**。这些工作不是单纯增加模型规模，而是通过匹配对照、明确指标或系统实现，回答了具体的效率和可靠性问题。复现时应优先锁定基线、训练预算和评测协议，避免只复现作者最好的配置。

### 值得做产品原型

**Skill-Venus、LiveCue、AAAWorld、TAE-Bench、Osler、Harness²**。它们的价值可以转化成明确产品能力：技能按需加载、主动通知、体验评测、工具效率、结构化医疗决策和精细操作控制。产品验证重点应放在端到端成本、失败回退和真实用户任务上。

### 值得长期跟踪，但不要过早宣传

**递归自我改进、Weight-Space Programming、MUSE、WERR/OED**。这些方向具有探索价值，但“自我改进”容易被局部指标提升、解码策略变化、测试集投机或特殊基准放大。对外宣称能力跃迁之前，应使用独立测试集、等 token/等延迟控制、第三方复现和可审计日志证明真实增益。

## 五、后续研究问题

1. Agent 的长期记忆能否在跨周、跨任务和跨用户场景中持续带来净收益，而不是只增加上下文和维护成本？
2. 世界模型的物理一致性，能否通过真实机器人接触、碰撞和失败恢复测试，而不只通过仿真视频指标？
3. 过程奖励和自动 judge 能否在分布外任务中保持稳定，且不被 Agent 反向利用？
4. 长上下文缓存压缩能否在真实并发服务中同时改善显存、吞吐和任务质量？
5. 结构化生成的中间表示能否跨工具、跨模型和跨团队复用，形成可维护的内容资产？

---

## 附录：本日结论

12 月 1 日的研究信号并不是某一个模型突然拉开代差，而是 AI 系统的工程边界正在外移：从模型权重扩展到记忆、工具、环境、奖励、执行和验证。对产业而言，真正值得投入的技术，不一定是榜单上分数最高的模型，而是能把能力稳定转化为可交付结果、可审计证据和可控成本的系统。

本日报的所有数字均按论文作者报告记录；未公开实现、全文读取受限或尚未独立复现的部分均已标注。建议把 P0 清单中的论文作为下一轮复现和技术路线评审的输入，而不是直接视为已验证的生产方案。
