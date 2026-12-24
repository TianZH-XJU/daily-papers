# 每日技术情报观察｜2026-12-24

> 官方 Hugging Face Daily Papers 日期接口：2026-12-24；返回 25 篇，hasMore=false。featured date 是收录日期，不等同于首次发表日期。25 篇均读取官方详情/摘要；重点论文读取全文 Markdown；11 个作者仓库 README 实际核验。未执行训练或独立复现，数字均为作者报告结果。

## 今日判断

今天的研究重心集中在四个方向：具身智能从动作生成走向执行前验证；长期代理把记忆作为独立工程层；专业代理评测从答案转向完整交付；多模态与三维生成越来越依赖结构化中间表示。

## 一、逐篇论文分析（九维压缩版）

### 1. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents
- **问题**：通用 LLM 难同时保证长期记忆完整、结构一致和 token 成本。
- **启发**：记忆写入应成为独立能力，并以其下游问答效果训练。
- **方法**：MemoraX W1 基于 Qwen3.5-9B，五字段记忆协议；SFT 后两阶段 RL，分别优化答案质量与长度。
- **特点**：Quality Writer 与 Efficient Writer 对应质量—压缩率权衡。
- **实验设计**：固定答案模型与裁判，在私有 MemBench 和八个公开基准测试。
- **结果**：Efficient Writer 比 Quality Writer 减少 52.1% 序列化记忆 token，离线 QA 均值下降 3.13 分。
- **结论**：记忆压缩可调，但需要接受下游质量代价。
- **产业贡献**：长期助手和企业代理可降低存储与检索成本。
- **独立评判**：应补充跨会话事实更新、矛盾消解、错误记忆删除和长期漂移评测。官方未列 GitHub。

### 2. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence
- **问题**：长程工具代理能力提升时可能越权；安全微调又可能过度拒绝。
- **启发**：能力和安全应在相同可执行环境中联合构造。
- **方法**：125B/6B 与 35B/3B 激活 MoE；环境、Harness、策展三引擎递归优化，再以意图、证据、授权反事实任务训练安全。
- **特点**：失败轨迹、昂贵成功、过程审计、动作级 loss masking 和安全退火构成闭环。
- **实验设计**：20 项能力基准、10 项代理行为安全基准及内容安全评测。
- **结果**：论文报告 125B 模型在 20 项能力基准中 18 项领先，匹配评测中多数任务减少生成 token，最高 61.7%。
- **结论**：过程级监督与环境共设计有望降低安全—能力冲突。
- **产业贡献**：适用于浏览器、终端和办公工具代理。
- **独立评判**：需增加长期红队、提示注入、权限变化和跨模型迁移测试。
- **代码**：README 已读，含模型、快速启动、基准结果、Codebook 与复现说明。[仓库](https://github.com/inclusionAI/Agent-Venus)。

### 3. LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation
- **问题**：科研代理是否能从原始遗传数据完成因果基因发现与机制推断，现有评测难排除知识污染。
- **启发**：用时间锁定知识沙箱和未来发现构建前瞻任务。
- **方法**：预 2022 多组学资源、盲化 GWAS、工具链和受控日期搜索；分 Open-Discovery 与 Perturbation-V2F。
- **特点**：变异排序、轨迹级机制验证、目标级时间切分与证据可用性审计。
- **实验设计**：比较 16 个代理，评估端到端通过率、排序与机制证据。
- **结果**：最强系统端到端通过率 53.8%；全基因组发现明显难于变异优先级。
- **结论**：科研代理距离可靠的人类遗传学发现仍有差距。
- **产业贡献**：为药物靶点发现与基因组医学代理提供真实评测框架。
- **独立评判**：需持续审计任务代表性、实验室验证成本、数据偏倚与标签版本。
- **代码**：README 已读；v2.3 含 71 个主要任务、沙箱和防污染提示。[仓库](https://github.com/ShuqiLu/LiveGeneBench)。

### 4. Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation
- **问题**：第一视角视频缺少手部接近、接触发生和触觉响应监督。
- **启发**：将手部几何与接触后的触觉变化统一到共享手部坐标系。
- **方法**：Ego Hand Interface；FeelFormer 输入连续四帧 RGB 与相机内参，联合预测手姿态、表面交互场、接触和触觉响应。
- **特点**：几何、接触和触觉联合建模。
- **实验设计**：14 个数据集，并迁移至真实灵巧手触觉预测。
- **结果**：真实戴手套视频对齐关节误差降低 2.0mm；编辑裸手视频响应 cIoU 提升 9.0 个百分点。
- **结论**：第一视角视觉可成为几何与触觉监督的可扩展入口。
- **产业贡献**：降低机器人模仿学习对昂贵触觉采集的依赖。
- **独立评判**：需检验手套、肤色、遮挡、材质和传感器漂移下的鲁棒性。
- **代码**：README 已读，含 FeelFormer、数据集、演示和安装说明。[仓库](https://github.com/ant-research/Touch-AoE)。

### 5. Parallelizing Flows for One-Pass Action Generation
- **问题**：Flow 机器人策略多步去噪拖慢闭环控制，简单减步可能损害质量。
- **启发**：把串行去噪分摊到连续重规划周期。
- **方法**：OneFlow 维护不同噪声阶段的滚动动作块，一次前向并行推进，并用新观测更新。
- **特点**：适配预训练策略，训练免改，配套执行引擎。
- **实验设计**：RoboTwin、SimplerEnv、RoboMimic，覆盖 flow policy、VLA、WAM；测任务与延迟。
- **结果**：README 报告 A100 端到端加速 10.3–30.3 倍；真实 air-hockey 回报率由 6% 到 66%，延迟 11.97ms。
- **结论**：跨重规划周期并行化可用单次前向逼近多步去噪质量。
- **产业贡献**：适合高频机器人控制。
- **独立评判**：需关注观测突变、动作块误差累积和控制频率变化；README 标注 PolyForm Noncommercial 许可，商业使用需审阅。
- **代码**：README 已读。[仓库](https://github.com/ky-ji/OneFlow)。

### 6. Confucius4-T3PO: Simultaneous Translation via Pareto Policy Optimization
- **问题**：同传 READ/WRITE 决策不可撤回，翻译质量与延迟冲突。
- **启发**：固定加权奖励容易偏向低质量低延迟捷径，应探索 Pareto 前沿。
- **方法**：SIBS 生成分段监督；FAT-GRPO 探索早/晚提交轨迹；SPA 使用 Pareto 排名。
- **特点**：冷启动数据与多目标轨迹优化结合。
- **实验设计**：ACL 英中、RealSI、newstest2021、CoVoST 2，评估 COMET 与片段长度。
- **结果**：COMET 86.95、平均源片段 4.50 词；低延迟设置 COMET 85.65、片段 2.82 词。
- **结论**：显式建模 Pareto 关系能更细致控制同传延迟。
- **产业贡献**：实时会议翻译、字幕和语音交互。
- **独立评判**：需补充语音识别误差传播、语言对扩展和真实用户体验。
- **代码**：[Confucius4-T3PO](https://github.com/netease-youdao/Confucius4-T3PO)，本轮未读取 README。

### 7. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model
- **问题**：通用 LLM 操作机器人缺少持久状态和测试机制，容易在真实设备上反复试错。
- **启发**：机器人维护场景模型，动作先演练，只有可认证安全步骤才下发。
- **方法**：按计划需求分辨率分配精度的 foveated world model；不确定时主动移动相机；模型跨任务持久化。
- **特点**：plan sufficiency、主动感知、持久场景状态、rehearsal-first。
- **实验设计**：RoboTwin 2.0、LIBERO-PRO 与真实双臂机器人。
- **结果**：摘要报告 RoboTwin 成功率 90.6%，强基线 85.0%，每集耗时减少 37%；README 对照口径另列 OpenRUA 74.0%，真实机器人成功率 67%。
- **结论**：显式世界状态和执行前验证可提升成功率与效率。
- **产业贡献**：降低真实机器人试错成本。
- **独立评判**：安全认证依赖模型误差边界，需测试动态障碍、接触变化和置信度校准。
- **代码**：README 已读，含安装、评测协议、视频与 Apache 2.0 许可。[仓库](https://github.com/WURO-AI/WorldRUA)。

### 8. See2Work: Benchmarking Working Agents in Realistic Visual Workspaces
- **问题**：真实工作要综合多材料、跨阶段决策并交付可用成果，不只是看图回答。
- **启发**：评测最终专业产物，而非只看对话答案。
- **方法**：120 个视觉工作任务，9 个职业领域、24 个场景；证据地图、生产技能、有效性检查和双代理验证。
- **特点**：贴近真实工作流，人工复核评分标准。
- **实验设计**：九种模型—Harness 配置，评 rubric 与全任务成功率。
- **结果**：rubric 通过率 46.3%–68.9%，完整满足全部任务标准仅 2.5%–11.7%。
- **结论**：部分完成与专业级交付差距巨大。
- **产业贡献**：办公、设计和专业工作流代理验收。
- **独立评判**：需确保评分器不偏向特定产物格式，任务代表真实行业流程。
- **代码**：README 已读，含任务下载和评分说明。[仓库](https://github.com/CostaliyA/See2Work)。

### 9. ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS
- **问题**：多视图输入变密时，3DGS 冗余 primitive 增多，latent NVS 注意力成本呈二次增长。
- **启发**：压缩预算应由场景覆盖和特征相似性自适应决定。
- **方法**：多尺度球面 RBF 相似矩阵与谱熵估计 anchor 数，最大覆盖选 anchor，再融合邻域特征。
- **特点**：pose-free、query-agnostic，适配 3DGS 与 latent NVS。
- **实验设计**：六种骨干、DL3DV-10K，比较压缩率、重建质量、速度与姿态噪声。
- **结果**：摘要显示跨六种骨干评估；本轮可见文本不足以核实具体数字，不补造。
- **结论**：特征驱动视图压缩可成为大规模 NVS 通用模块。
- **产业贡献**：降低场景重建显存与计算压力。
- **独立评判**：需评估动态场景、标定误差与细节损失。
- **代码**：[ZPressor](https://github.com/ziplab/ZPressor)，本轮未读取 README。

### 10. JevBot: Embodied Decision Models as Efficient Robot-Use Agents
- **问题**：机器人代理每步生成长篇推理，造成秒级延迟。
- **启发**：动作决策可结构化为选择，不必输出自然语言推理。
- **方法**：单次前向回答机械臂下一关键帧的八个选择题；运动规划器生成轨迹；SFT 后以二值奖励做 RURL。
- **特点**：无文本推理，决策与运动规划解耦。
- **实验设计**：RLBench-18 与真实机器人，测成功率、延迟和零真实数据迁移。
- **结果**：RLBench-18 成功率 59.1%，A800 单轮 0.331 秒；真实机器人 120 次成功 100 次。
- **结论**：受限动作空间中结构化决策可能比自由文本推理高效。
- **产业贡献**：轻量、高频机器人控制。
- **独立评判**：需测试未见动作、精细接触和规划器失败恢复。
- **代码**：[JevBot](https://github.com/AIGeeksGroup/JevBot)，本轮未读取 README。

### 11. Imagining: Text-Only Training for Streaming Omni-Modal Interaction
- **问题**：流式音视频交互需要大量精确标注片段，难训练模型适时沉默和主动回应。
- **启发**：训练阶段用文字描述模拟连续多模态流。
- **方法**：文本分块后让模型想象多模态流，每块监督回复或 silence；推理时用原始音视频编码器。
- **特点**：仅用文本对话训练流式响应行为。
- **实验设计**：36,000 条文本对话，在六个流式全模态基准比较。
- **结果**：作者报告六项基准中的五项超过四个开源 SOIM。
- **结论**：交互时序与沉默策略可部分通过文本监督迁移。
- **产业贡献**：降低实时多模态助理训练成本。
- **独立评判**：需测真实声学时序、误打断、噪声、多人重叠和非语言事件。
- **代码**：[Imagining](https://github.com/HarlandZZC/Imagining)，本轮未读取 README。

### 12. SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow
- **问题**：高维状态表示不一定带来好控制，出现 Rank–Control Paradox。
- **启发**：状态表示价值取决于其与动作的关系。
- **方法**：SIGReg 各向同性先验、Masked Rectified Flow 联合补全状态动作、动作调制状态注意力。
- **特点**：状态与动作共同建模，规划时补全当前到目标的轨迹。
- **实验设计**：六环境七设置，比较成功率、潜变量秩和规划质量。
- **结果**：摘要报告平均成功率 90.8%，优于基线 85.1%，潜空间更紧凑。
- **结论**：动作条件化联合表示可能更利于控制。
- **产业贡献**：紧凑世界动作模型与机器人规划。
- **独立评判**：哲学类比不是证据，需跨机器人形态和真实硬件检验。
- **代码**：[SunyaWM](https://github.com/Thrillcrazyer/SunyaWM)，本轮未读取 README。

### 13. Memory as Program: Should Agents Run Their Experience Instead of Rereading It?
- **问题**：文本记忆需反复阅读，难表达条件流程和可复用程序。
- **启发**：把经验编译为可执行程序，按需运行而非重读长文本。
- **方法**：将交互经验程序化并在后续任务调用；具体实现以论文全文为准。
- **特点**：记忆由被动文本转为可执行资产。
- **实验设计**：应比较文本 RAG、摘要记忆、技能库与程序记忆的迁移、正确性、维护成本和安全性。
- **结果**：本轮摘要不足以可靠摘录完整数字。
- **结论**：经验编译成可复用程序是值得检验的研究假设。
- **产业贡献**：企业流程代理与自动化运维。
- **独立评判**：错误经验可能被自动执行，必须有沙箱、版本控制、权限约束和失效检测。
- **代码**：[MemAP-code](https://github.com/MemoryAsProgram/MemAP-code)，本轮未读取 README。

### 14. Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling
- **问题**：轨迹后段关键步骤出现频率低，代理难学长任务后半程；在线训练依赖环境。
- **启发**：识别到达率最低的阶段，对瓶颈及后续片段过采样。
- **方法**：CDUP 将轨迹切阶段，统计覆盖率，定位瓶颈并上采样后续步骤。
- **特点**：利用已有轨迹重加权，不需重新构造环境。
- **实验设计**：WebShop、ScienceWorld，对比原始、均匀采样和瓶颈上采样。
- **结果**：摘要显示两环境均有提升，未见完整可核实数字。
- **结论**：轨迹分布不均衡是长程代理训练瓶颈之一。
- **产业贡献**：可用企业日志改善代理而减少环境交互成本。
- **独立评判**：需检查阶段切分、过采样分布偏移及瓶颈随模型变化。
- **代码**：[cdup](https://github.com/tim-siu/cdup)，本轮未读取 README。

### 15. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs
- **问题**：像素/潜空间视频编辑难保持跨帧几何、物理与多指令一致性。
- **启发**：把视频重建为可执行 3D 场景程序。
- **方法**：重建代理生成场景代码；内循环修改代码与首帧，外循环评估视频并反馈。
- **特点**：编辑对象从像素转为结构化程序，无需专门视频编辑训练。
- **实验设计**：四个公开基准，测试指令遵循、组合编辑、推理和物理一致性。
- **结果**：作者报告四项基准均排名第一。
- **结论**：3D 程序可成为长程视频编辑中间表示。
- **产业贡献**：广告、影视预演和可控内容生产。
- **独立评判**：重建误差会传递到编辑结果，需量化动态物体和复杂场景失败率。官方未列 GitHub。

### 16. Understanding Active Perception in MLLM-Based Robot Policies
- **问题**：机器人策略依赖预设视角，无法动态获取操作阶段所需证据。
- **启发**：让策略决定何时、从哪里补充观察。
- **方法**：无需额外策略训练，允许模型请求新视角；测试完整状态与 RGB-D 视角生成。
- **特点**：主动感知嵌入决策循环。
- **实验设计**：17 项 RoboLab 与 6 项 Ditto-Bench Hard 任务。
- **结果**：RoboLab 成功率 22.4% 升至 56.5%；Ditto-Bench Hard 26.7% 升至 51.7%；RGB-D 达 49.4%。
- **结论**：主动选择视角可提升操控和失败恢复。
- **产业贡献**：多相机机器人、仓储抓取和精密装配。
- **独立评判**：完整状态生成视角是假设较强的条件，应关注纯传感器条件下的成本。官方未列 GitHub。

### 17. Roll-JEPA: Compressing the World Without Losing Control
- **问题**：视觉表征要过滤外观噪声，却不能丢失决定动作的细节。
- **启发**：未来预测告诉编码器可丢弃什么，动作监督告诉它必须保留什么。
- **方法**：共享编码器、动作头和按专家动作块递归更新的潜变量预测器；联合优化两项目标。
- **特点**：端到端 JEPA，无独立 target encoder 或显式 anti-collapse loss。
- **实验设计**：五个仿真基准、两个真实任务，分析成功率、有效秩和 PCA 截断。
- **结果**：20M 参数模型在 LIBERO 成功率 96.7%；RoboTwin 86.3%/83.7%，DexJoCo 64.3%；有效秩下降 79%，成功率提高 4.17 个百分点。
- **结论**：紧凑潜表示可提高策略效率且不损控制。
- **产业贡献**：边缘机器人部署。
- **独立评判**：应检验复杂接触和分布外物体。
- **代码**：README 已读，含训练、评测和部分可复现基准。[仓库](https://github.com/teee000/Roll-JEPA)。

### 18. Gated and Higher-Rank Delta Learning
- **问题**：Deep Delta Learning 每层只修正一个 key-value 预测，表达能力受限。
- **启发**：从加权岭回归统一推导门控与高秩更新。
- **方法**：GDL 门控整个输入状态；DDL-2 修正最近 r 个预测；GDL-2 组合两者。
- **特点**：给出更新下降条件与算子谱分析。
- **实验设计**：LAMBADA、BABILong QA、MQAR、StateBench，比 perplexity、准确率和奇异值能量。
- **结果**：不同变体在不同基准各有优势；主奇异分量解释 95.8%–98.7% correction energy，但仅保留该分量仍提高 next-token loss。
- **结论**：更新秩、门控和跨层残留存在任务相关权衡。
- **产业贡献**：序列模型记忆/状态更新模块。
- **独立评判**：需在真实代理轨迹和长文档上验证。
- **代码**：[nanogptpro](https://github.com/nanogptpro/nanogptpro)，本轮未读取 README。

### 19. SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation
- **问题**：专用分割头按任务维护成本高，医学影像跨模态与器官差异大。
- **启发**：边界可表示为坐标序列，适合自回归生成。
- **方法**：基于 Qwen3.5-9B，将掩码转多边形坐标文本；先 SFT，再用 IoU 奖励 RL。
- **特点**：不使用专用 mask decoder，把分割作为 VLM 原生生成任务。
- **实验设计**：270 个数据集、12 种模态；训练 3.62M 图像/16.15M 标注；测试 774,619 图像—目标对。
- **结果**：作者报告模型与数据规模提升分割表现，RL 改善 mask overlap；包含公共、内部和外部数据。
- **结论**：坐标自回归可把医学分割纳入通用 VLM 生态。
- **产业贡献**：统一多器官、多模态分割接口。
- **独立评判**：坐标序列对细碎边界、拓扑孔洞和小病灶可能不稳定，临床部署需校准与医生验证。
- **代码**：README 已读，含数据格式、训练、vLLM 推理与评测。[仓库](https://github.com/script-Yang/SegScale)。

### 20. ALBUM: Asset Localization By Unified Matching
- **问题**：多视角 RGB 实例重建中，逐场景优化成本高，生成式方法难恢复精确对象身份与姿态。
- **启发**：把对象识别和布局统一为资产库参考视图匹配。
- **方法**：多视角图像、点提示和资产库输入，预测资产 ID 与 7-DoF 位姿。
- **特点**：单次前向完成检索和布局；推理时可替换资产库。
- **实验设计**：ALBUM-Bench、Scan2CAD、Replica、3D-FRONT、ScanNet++。
- **结果**：Scan2CAD 类别平均对齐准确率 42.7%，实例平均 48.4%；README 报告未见资产 Top-1 72.21%、Top-5 93.45%。
- **结论**：资产检索与布局联合学习可减少逐场景优化。
- **产业贡献**：数字孪生、室内重建、游戏资产布置。
- **独立评判**：依赖资产库覆盖，需评估库外对象拒识。
- **代码**：README 已读，含 6,961 纹理资产和约 100K 场景布局。[仓库](https://github.com/Inception3D/ALBUM)。

### 21. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction
- **问题**：深度 3D 模型回归丢失亚像素约束；经典优化难处理密集对应。
- **启发**：冻结基础表征做鲁棒匹配，规则像素网格做高效 BA。
- **方法**：密集多视图对应 + 规则视图图；基于 source rays 直接优化 dense warp。
- **特点**：复用每视图特征，避免关键点量化和 track merging。
- **实验设计**：ETH3D、Texture-Poor、TUM RGB-D、ETH3D-SLAM。
- **结果**：ETH3D 相对位姿 AUC@1° 达 88.6%，作者报告多个基准 SOTA。
- **结论**：密集匹配与规则化优化兼顾精度和规模。
- **产业贡献**：机器人 SLAM、摄影测量和三维重建。
- **独立评判**：需测试动态物体、滚动快门、低纹理和长序列漂移。
- **代码**：[cvg/dmap](https://github.com/cvg/dmap)，论文称代码将发布，本轮未读 README。

### 22. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes
- **问题**：代理工具操作仅需毫秒，但有状态 microVM 恢复耗时数百毫秒。
- **启发**：执行槽与持久磁盘状态分离，复用干净的硬件隔离 tinyVM。
- **方法**：常驻无状态 tinyVM 池，通过 virtio-fs 热切换代理 SandFS 根文件系统。
- **特点**：计算与磁盘解耦，异步 swap-out，四层隔离。
- **实验设计**：warm/cold P95、swap-out、复用吞吐及 Claude Code trace。
- **结果**：warm P95 0.88–0.96ms，cold P95 1.99–2.19ms；真实流量每 tinyVM 约 50–100 次复用/秒。
- **结论**：代理基础设施可大幅降低 sandbox 冷启动成本。
- **产业贡献**：代码代理、自动化测试、多租户工具执行平台。
- **独立评判**：必须审计跨租户残留、内核攻击面、文件系统竞态和拒绝服务。
- **代码**：[Sandswap](https://github.com/ChaoyiHuang/sandswap)，本轮未读 README。

### 23. Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning
- **问题**：可解释 RL 往往训练后才收集偏好，错过在线引导机会。
- **启发**：交替更新偏好模型与策略，并以语义特征表示策略。
- **方法**：进化算法生成候选策略，偏好模型估计属性，过滤被全面支配的候选以提升查询信息量。
- **特点**：人类偏好参与训练过程。
- **实验设计**：两个 RL 环境，合成偏好数据验证策略对齐与查询效率。
- **结果**：本轮摘要未提供完整可核实数字。
- **结论**：可解释策略空间可作为人类偏好交互接口。
- **产业贡献**：人机协作决策与可控自动化。
- **独立评判**：需真实用户研究、偏好漂移与查询负担评估。官方未列代码。

### 24. The Geometry of Action-Induced Change in World Models
- **问题**：世界模型要保留高维状态，又要高效评估大量候选动作。
- **启发**：状态可高维，但局部动作引起的即时变化可能位于低维子空间，且随物理状态旋转。
- **方法**：L²WM 保留完整 latent state，以历史条件化低秩更新子空间与动作相关坐标混合器表示转移。
- **特点**：候选动作并行编码，不丢弃循环状态更新。
- **实验设计**：四个视觉控制基准、三随机种子，比较成功率、延迟并固定子空间消融。
- **结果**：平均规划成功率 93.3%，比 LeWM 高 10.0 个百分点；规划延迟降低 9.66 倍。固定子空间使成功率下降 5.9 个百分点。
- **结论**：动作变化的局部几何可用于高效规划。
- **产业贡献**：大规模候选动作搜索与实时视觉控制。
- **独立评判**：需测试接触切换、突发事件和域外状态下子空间稳定性。
- **代码**：README 已读，含训练、CEM 规划和测试命令。[仓库](https://github.com/yupuyao/l2wm)。

### 25. Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset
- **问题**：静态图像训练的息肉分割模型在视频中受镜头移动、模糊、失焦影响。
- **启发**：从单图与掩码合成已知轨迹伪视频，不依赖真实视频标签或估计光流。
- **方法**：MEPVA 生成短时掩码一致伪视频，加入运动耦合退化，以已知位移监督掩码传播。
- **特点**：训练期利用伪时序，推理仍为普通单帧模型。
- **实验设计**：仅用 Kvasir-SEG 训练，在外部息肉数据集零样本评测，多骨干、三随机种子和低数据量消融。
- **结果**：SegFormer-B0 退化集 Dice 从 AugMix 的 0.652 提升至 0.725；仅用 12.5% 训练图像仍有效。
- **结论**：运动结构化合成监督可提高视频退化泛化。
- **产业贡献**：内窥镜实时辅助诊断，且无额外推理负担。
- **独立评判**：需验证合成轨迹覆盖真实内窥镜运动和组织动态。
- **代码**：README 已读，含生成流程、运动参数、训练与评测。[仓库](https://github.com/ReaganWu/MEPVA)。

## 二、研究热点与趋势

### 1. 机器人智能从动作输出走向行动前验证
WorldRUA、OneFlow、JevBot、Touch-AoE、Roll-JEPA、SunyaWM 与 L²WM 表明，具身系统的核心已不只是视觉理解或动作生成，而是如何形成可用于控制的状态表示、在有限延迟内生成动作，并校验执行结果。产业指标应同时包含成功率、闭环频率、恢复率、接触安全和真实硬件成本。

### 2. 长程代理把记忆当作独立工程层
MemoraX 研究专用记忆写入器，Memory as Program 探索可执行经验，CDUP 从轨迹分布识别训练瓶颈，Agent-Venus 将执行过程与安全边界共同训练。趋势不是单纯增加上下文，而是让代理拥有可更新、可审计、可执行且受权限约束的长期状态。

### 3. 评测从答得好转向工作交付完整
See2Work 的 rubric 通过率与完整任务成功率差距显著；LiveGeneBench 要求机制推断而非论文复述。专业代理需要以可用工件、证据链、过程质量和失败恢复作为验收标准。

### 4. 多模态生成与三维重建走向结构化中间表示
ALBUM 通过资产匹配重建场景，DMap 将基础视觉表征与密集几何优化结合，视频编辑论文把视频转为可执行 3D 程序，ZPressor++ 研究多视图压缩。这些方法倾向于在像素与最终结果之间引入结构化、可检查的中间表示。

### 5. 医疗与生命科学 AI 更强调跨域证据
SegScale 用多模态数据探索分割 scaling law；MEPVA 关注真实临床视频域偏移；LiveGeneBench 检验遗传发现的机制证据。核心挑战仍是外部泛化、不确定性校准、临床验证和责任边界。

## 三、产业观察与研发优先级

| 优先级 | 方向 | 观察理由 | 建议验证指标 |
|---|---|---|---|
| P0 | 具身代理世界模型与执行前校验 | 同时影响安全、成功率与真实机器人试错成本 | 成功率、碰撞率、校验误报漏报、闭环延迟 |
| P0 | 长期记忆与代理安全治理 | 跨会话工作中记忆错误和越权会累积 | 事实保持、冲突更新、授权遵循、token 成本 |
| P1 | 专业工作交付评测 | 部分通过率高、完整交付率低 | 工件有效性、rubric 全通过率、人工返工时长 |
| P1 | 一次前向动作生成 | 高频控制需要低延迟且不牺牲质量 | P50/P95 延迟、动作平滑性、成功率 |
| P1 | 医疗与科研代理前瞻验证 | 需要排除知识污染和表面推理 | 外部验证、机制证据、校准、时间切分 |
| P2 | 结构化视频与三维编辑 | 可检查、可修改的中间表示具生产潜力 | 几何一致性、跨帧一致性、编辑成功率 |

## 四、值得持续跟踪的问题

1. WorldRUA 的演练通过能否给出可校准风险上界？模型误解场景时是否会错误放行？
2. OneFlow 的滚动去噪面对快速变化观测时，动作块是否累积时序错配？
3. MemoraX 与 Memory as Program 能否形成可追溯事实与可执行技能的双层记忆？
4. See2Work 完整交付率能否预测真实企业流程的人工返工成本？
5. LiveGeneBench 能否形成定期更新、独立审计且防标签泄漏的长期科研代理评测？
6. SegScale 的坐标生成能否稳定处理复杂拓扑、极细边界与三维体数据？

## 五、质量与证据边界

- 官方日期接口：25 条，分页结束；部分论文首次发表日期早于 12 月 24 日，属于当日新增/展示条目。
- 论文详情与摘要：25 篇均读取。
- 全文：对重点论文读取了可用全文 Markdown；其余以官方摘要和可见资料为基础，不宣称全部逐段精读。
- 代码：11 个仓库 README 实际读取；其他仓库只确认官方记录中的链接，不视为完成代码审查。
- 未执行模型训练、推理基准或独立复现。实验数字均为作者报告值。
- 摘要未给出或可见文本不足以核实的数字，明确留空，不推测补齐。

## 来源入口

- [Hugging Face Daily Papers — 2026-12-24](https://huggingface.co/papers/date/2026-12-24)
- [Agent-Venus](https://github.com/inclusionAI/Agent-Venus)
- [LiveGeneBench](https://github.com/ShuqiLu/LiveGeneBench)
- [Touch-AoE](https://github.com/ant-research/Touch-AoE)
- [OneFlow](https://github.com/ky-ji/OneFlow)
- [WorldRUA](https://github.com/WURO-AI/WorldRUA)
- [See2Work](https://github.com/CostaliyA/See2Work)
- [Roll-JEPA](https://github.com/teee000/Roll-JEPA)
- [SegScale](https://github.com/script-Yang/SegScale)
- [ALBUM](https://github.com/Inception3D/ALBUM)
- [L²WM](https://github.com/yupuyao/l2wm)
- [MEPVA](https://github.com/ReaganWu/MEPVA)
