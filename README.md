<div align="center">

# FastHarness Survey


</div>

## Contents

| Category | Focus | Papers |
|:---:|:---:|:---:|
| [1. VLM1 + VLM2](#vlm) | Plugging in VLMs, failure reflection | 1 |
| [2. Code + Policy](#code-policy) | Code / orchestration driving policies | 12 |
| [3. Memory](#memory) | Memory mechanisms | 7 |
| [4. Skill Growth](#skill) | Accumulating a skill library | 3 |
| [5. Real-Robot Self-Improvement](#real-robot) | Iterating policies on real robots | 3 |
| [6. Harness Evolution](#harness-evolution) | Harness search, selection, diagnosis and constraints | 5 |
| [7. RSI Projects](#rsi-projects) | Integrated robot systems and self-improvement | 6 |
| [8. Perception Foundation Models](#perception) | Spatial grounding for action models | 1 |
| [9. RL 后训练优化](#rl-post-training) | Planner, tool use and code generation | 5 |
| [10. Sim2Real](#sim2real) | Simulation practice and physical deployment | 2 |
| [11. Planner External Augmentation](#planner-augmentation) | State, knowledge and action feasibility | 1 |
| [12. Perception and Execution](#perception-execution) | Observation, action interfaces and policy conditioning | 4 |
| [13. Data Annotation](#data-annotation) | Video segmentation, action captions and reward labels | 1 |

[论文图收集](reports/paper-figures.html)：Mem2Evolve 架构图。

<br>

<a id="vlm"></a>

## 1. VLM1 + VLM2

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **Spotter**: Let the Embodied Model Lead, and the VLM Reflect for It<br>\[[Paper](https://arxiv.org/abs/2609.36808)\] \[[Code](https://github.com/zqc3117/Spotter)\] \[[Website](https://zqc3117.github.io/Spotter/)\] | arXiv 2026.09 | VLA 执行；VLM1（Qwen）给每段动作打出错风险分，出错时 VLM2（Astra）诊断、修复并验证后交还 | Franka 真机 3 个任务各 10 次：π0.5 单独 53%，加上后 83% | Griffith Univ.<br>Tsinghua |

<br>

<a id="code-policy"></a>

## 2. Code + Policy

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **CaP-X**: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation<br>\[[Paper](https://arxiv.org/abs/2603.22435)\] \[[Code](https://github.com/capgym/cap-x)\] \[[Website](https://capgym.github.io)\] | ICML 2026 | Coding Agent 只用 SAM3、IK、运动规划这些低级原语写代码，每轮读报错和画面变化描述再改 | CaP-Bench（Robosuite 7 个任务）：底层接口多轮 54%，高层接口单次 39% | NVIDIA<br>UC Berkeley |
| **Harness VLA**: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents<br>\[[Paper](https://arxiv.org/abs/2607.08448)\] \[[Code](https://github.com/RLinf/RPent)\] \[[Website](https://harnessvla.github.io/)\] | arXiv 2026.07 | 冻结的 VLA 只做抓取放置，Agent 用移动、旋转、夹爪原语摆位，没抓住就重摆再调 VLA | LIBERO-Pro 扰动测试：82.4%，单用 VLA 50.0% | Tsinghua |
| **Show-Harness**: Just a VLM Agent Can Play Robots<br>\[[Paper](https://arxiv.org/abs/2609.10522)\] \[[Code](https://github.com/showlab/Show-Harness)\] \[[Website](https://showlab.github.io/Show-Harness)\] | arXiv 2026.09 | VLM 每步输出一个语义动作（前、后、左、右、上、下、旋转、抓取、松开），换算成 2 或 4 cm 末端位移 | Franka 真机 10 个抓放任务：89%，π0.5 只有 39% | NUS |
| **RoboHarness**: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning<br>\[[Paper](https://arxiv.org/abs/2607.18060)\] \[[Code](https://github.com/markli1hoshipu/RoboHarness)\] \[[Website](https://robo-harness.com)\] | ECCV 2026 Workshop<br>**Best Paper** | Agent 按能力把子任务分给 VLA、RL、TAMP，换策略前先把机器人移到下一个策略熟悉的状态 | LIBERO-LoHo 长任务：95.2%，单用 π0.5 只有 6.4% | Huawei Noah's Ark |
| **GPT-as-Policy**: GPT 6 Astra as an Embodied Policy<br>\[[Report](https://anonymous-report-421.github.io/public-website/?view=1)\] \[[Code](https://github.com/anonymous-report-421/GPT-as-Policy)\] \[[Website](https://anonymous-report-421.github.io/public-website/?view=1)\] | 技术报告 2026 | GPT 检查 π0.5 动作与执行历史，确认失败或子目标错位后修正，恢复后交还控制。 | RoboDojo 50 例：混合 48%，Direct 26% | Galbot |
| **COAP**: Embodied Turing Machines<br>\[[Paper](https://arxiv.org/abs/2610.12369)\] \[[Website](https://etmcode-bit.github.io/)\] | arXiv 2026.10 | Agent 根据反馈改程序；测试冻结代码，用显式状态与重试执行。 | RoboDojo 42任务：成功率70.24%，均为仿真 | NTU<br>Ropedia |
| **RoboAuto**: Autonomous Robot Program Search through Multi-Level Physical Understanding<br>\[[Paper](https://arxiv.org/abs/2610.36533v1)\] \[[Website](https://roboauto-ai.github.io/)\] · [笔记](papers/roboauto.md) | arXiv 2026.10 | Agent检索物体知识、测量场景，分阶段写代码并验证，失败后修改或做诊断实验。 | RoboTwin 4任务各50次：24.5%→91.5% | Washington Univ. in St. Louis |
| **FCGraft**: Robust and Rapid Code-Policy Synthesis for Embodied Agents<br>\[[Paper](https://arxiv.org/abs/2606.13097v2)\] · [笔记](papers/fcgraft.md) | ICML 2026 | 检索已验证函数及KV缓存，拼接代码并局部修补，成功后更新函数缓存库。 | 真机办公桌27次：RAGCache44.44%→77.78% | Sungkyunkwan Univ. |
| **REA**: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control<br>\[[Paper](https://arxiv.org/abs/2610.42053v1)\] \[[Code](https://github.com/InfRec-Cardinal/REA)\] \[[Website](https://mikeeeeeeeeeeeeee.github.io/REA/)\] | arXiv 2026.10 | 统一策略接口，按统计或Agent选程序，按异常或视觉判断触发恢复 | LIBERO-Pro 3000次：95.9%，SDK 94.7% | NUS<br>InfRec |
| **RoboBranch**: Branching Exploration as a New Scaling Axis for Robot-Use Agents<br>\[[Paper](https://openreview.net/forum?id=TJteJVAzk1)\] · [笔记](papers/robobranch.md) | ICLR 2027 投稿 | 冻结Qwen和VLA，同状态比较10个候选结果，逐轮修订任务指南，评测执行单条轨迹。 | RoboTwin250局：同Qwen基线46.8%→57.6% | Anonymous |
| **JustRUA**: A Controlled Study of GPT-6 Robot-Use Agents<br>\[[Paper](https://arxiv.org/abs/2611.16009v1)\] \[[Code](https://github.com/ZefanW/JustRUA)\] \[[Website](https://zefanw.github.io/JustRUA/)\] | arXiv 2026.11 | 固定Astra与规划器，拆分验证历史、动作、经验和几何；最终保留局内历史、短运动与几何。 | RoboDojo111局：技能库38.0→37.0分 | HUST<br>Tsinghua |
| **BAPL**: Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation<br>\[[Paper](https://arxiv.org/abs/2611.32238v1)\] \[[Website](https://kaipengfang.github.io/bapl-agentic-manip/)\] · [笔记](papers/bapl.md) | arXiv 2026.11 | 局部接触训练π0.5，Agent按状态交接；成功系统轨迹重训VLA，提前接管并减少调用。 | RoboTwin50任务×10局：Harness72%→98.4% | UESTC<br>Shanghai AI Lab |

<br>

<a id="memory"></a>

## 3. Memory

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **JitRL**: Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates<br>\[[Paper](https://arxiv.org/abs/2601.18510)\] \[[Code](https://github.com/liushiliushi/JitRL)\] | ICML 2026 Spotlight | 检索历史回报，修正候选动作概率，不更新模型参数。 | WebArena-Lite 留出165任务：12.70%→40.88% | NUS |
| **Robota-Embed**: Unified VLA Embeddings for Robot In-Context Learning and Evolution<br>\[[Paper](https://arxiv.org/abs/2610.19495v1)\] \[[Website](https://robota-ai.github.io/robota-embed/)\] | arXiv 2026.10 | 将任务、画面和动作编码为向量，检索历史执行片段，把画面、命令和反馈交给策略复用。 | ManiSkill 5 任务×20 次：Astra 24%→68% | NVIDIA<br>MIT |
| **PhysMem**: Learning Physical Principles from Interaction: Self-Evolving Planning via Test-Time Memory<br>\[[Paper](https://arxiv.org/abs/2602.20323v1)\] \[[Code](https://github.com/haoyangli16/PhysMem)\] \[[Website](https://phys-mem.github.io/)\] | arXiv 2026.02 | 从交互中生成并验证物理假设，将可靠原则写入记忆，检索后辅助下一次规划。 | 真机推球：12 次连续交互定性展示 | UC San Diego<br>Stanford |
| **MemEvolve**: Meta-Evolution of Agent Memory Systems<br>\[[Paper](https://arxiv.org/abs/2512.18746v1)\] \[[Code](https://github.com/bingreeky/MemEvolve)\] | ICML 2026 | 内层积累执行记忆，外层根据反馈改写记忆编码、存储、检索与管理代码。 | xBench-DS 100题：Flash-Searcher 69%→74%（pass@1） | OPPO<br>NUS |
| **EmbodiedRSI**: Active Continual Robot Learning Through Hypothesis-Guided Co-Evolution<br>\[[Paper](https://arxiv.org/abs/2610.10498v1)\] \[[Website](https://geeksongs.github.io/agentic_robotics/)\] · [知识笔记](papers/embodiedrsi.md) | arXiv 2026.10 | 冻结VLA，试验演化代码与技能，用后续执行收益通过PPO训练记忆管理器。 | RoboCasa365总体：Harness VLA 63.6%→77.0% | Columbia<br>Princeton |
| **LIFE**: Learning to Live: A Step Toward Lifelong Embodied Intelligence<br>\[[Paper](https://arxiv.org/abs/2611.00180v2)\] \[[Code](https://github.com/AgibotTech/LIFE)\] · [笔记](papers/life.md) | arXiv 2026.10 | 轻量模型筛选事件，文件记忆保留证据，Coding Agent提炼并注册查询工具与技能 | 24小时录像6问：Codex B 95%，LIFE 98.3% | Agibot |
| **AMP1+**: On Agentic Manipulation Policies<br>\[[Paper](https://arxiv.org/abs/2611.09892v1)\] \[[Code](https://github.com/apple-aiml-research/ml-amp)\] \[[Website](https://apple-aiml-research.github.io/ml-amp/)\] | arXiv 2026.11 | 固定模型，练习后更新笔记与Python库，分别测试任务独立记忆和跨任务共享记忆。 | RoboDojo42任务：练习后SR26.4%→84.1% | Apple |

<br>

<a id="skill"></a>

## 4. Skill Growth

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **ASPIRE**: Agentic /Skills Discovery for Robotics<br>\[[Paper](https://arxiv.org/abs/2607.00272)\] \[[Code](https://github.com/NVlabs/ASPIRE)\] \[[Website](https://research.nvidia.com/labs/gear/aspire/)\] | arXiv 2026.06 | 记录每个原语调用的输入、输出和画面，Agent 只修出错的原语，验证有效的修复存入技能库 | LIBERO-Pro 扰动测试：72%，之前最好的 CaP-Agent0 18% | NVIDIA |
| **RECENT**: Efficient Skill Grounding via Code Refactoring with Small Language Models<br>\[[Paper](https://arxiv.org/abs/2606.07999v1)\] · [笔记](papers/recent.md) | ICML 2026 | 保留技能代码控制结构，小语言模型修改本体和环境相关绑定，执行检查触发局部修复。 | 真机扫码装袋10次：CaP4/10→RECENT8/10 | Sungkyunkwan Univ. |
| **EvoTER**: Evolving Embodied Agents via Tool-Use Experience and Reflection<br>\[[Paper](https://arxiv.org/abs/2611.27797v1)\] \[[Website](https://evoter-project.github.io/)\] · [笔记](papers/evoter.md) | arXiv 2026.11 | 固定模型与工具，Agent从轨迹修订技能文档和脚本，完整任务成功率提高才接受。 | RoboCasa365 50任务：空库53.6%→80.4% | CASIA<br>UCAS |

<br>

<a id="real-robot"></a>

## 5. Real-Robot Self-Improvement

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **ENPIRE**: Agentic Robot Policy Self-Improvement in the Real World<br>\[[Paper](https://arxiv.org/abs/2606.19980)\] \[[Code](https://github.com/NVlabs/ENPIRE)\] \[[Website](https://research.nvidia.com/labs/gear/enpire/)\] | CoRL 2026 | Agent 先写好自动复位和成功判定并固定，再在真机上改 BC / RL 训练代码，8 台机器经 Git 共享 | YAM 双臂真机插销、推 T、剪扎带：99%（允许重试 8 次） | NVIDIA<br>CMU |
| **PLD**: Self-Improving Vision-Language-Action Models with Data Generation via Residual RL<br>\[[Paper](https://arxiv.org/abs/2511.00091v1)\] \[[Website](https://wenlixiao.com/self-improve-VLA-PLD)\] · [笔记](papers/pld.md) | arXiv 2025.10 | 训练残差专家，用基础VLA与残差混合采集恢复轨迹，再通过SFT更新通用VLA。 | LIBERO：PLD任务成功率99% | NVIDIA<br>UC Berkeley |
| **RLT**: Bootstrapping Online RL with Vision-Language-Action Models<br>\[[Paper](https://arxiv.org/abs/2604.23073v2)\] \[[Website](https://www.pi.website/research/rlt)\] · [笔记](papers/rlt.md) | arXiv 2026.04 | VLA输出紧凑RL token，在线训练轻量Actor-Critic，改进精细操作阶段的动作。 | 4项真机任务：精细阶段最高提速3倍 | Physical Intelligence |

<br>

<a id="harness-evolution"></a>

## 6. Harness Evolution

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **RRSI**: Regularized Recursive Self-Improvement of Agent Harnesses<br>\[[Paper](https://arxiv.org/abs/2609.24972)\] \[[Code](https://github.com/google-research/rrsi)\] \[[Website](https://regularized-rsi.com)\] | arXiv 2026.09 | 每轮能改的地方逐轮减少；只保留不含测试题答案、提升超过随机波动、多花的 token 有回报的改动 | JobBench、GDPval、APEX-Agents 平均：原始 harness 39.7 → 43.6 | Google |
| **GEAR**: An Open General Evolutionary Architecture for Recursive Self-Improvement of LLM Agent Harness<br>\[[Report](https://rsi-gear.github.io/)\] \[[Code](https://github.com/rsi-gear/gear)\] \[[Website](https://rsi-gear.github.io/)\] | 项目预印本 2026.10 | Meta-Agent 按模块化搜索策略生成、评测并迭代 Harness | Marketing 100共享任务：Luna 27%→40% | Imperial College London<br>Duke University |
| **RSIFlow**: Adaptive Self-Improvement Workflows with an Evolving Meta-Agent<br>\[[Paper](https://arxiv.org/abs/2610.21791)\] \[[Code](https://github.com/1HUAN1/RSI-Flow)\] | arXiv 2026.10 | Task-Agent 执行任务，Meta-Agent 据反馈改进 Task 系统和自身 Harness，形成协同演化 | 六基准留出评测：4B平均SIA 45.15→51.21 | Beihang University<br>Tsinghua University |
| **BiPA**: Does Your Generalist Skill Optimizer Really Incentivize Agentic Tasks? Rethinking Skill Optimization via Bipartite Attribution<br>\[[Paper](https://arxiv.org/abs/2610.37201)\] \[[Code](https://github.com/valleysprings/BiPA)\] | arXiv 2026.10 | 回放候选选择检验收益可信度，用轮次与上下文二部图分解 Skill 更新的执行成本 | 三基准16技能：成功率+0.1pp，输入token×1.16 | Shanghai AI Laboratory<br>Fudan University |
| **HarnessPAI**: An Evolving Harness for Physical AI<br>\[[Paper](https://arxiv.org/abs/2609.29166v2)\] \[[Code](https://github.com/Darwin-Agent/HarnessPAI)\] \[[Website](https://darwin-agent.github.io/HarnessPAI/)\] · [笔记](papers/harnesspai.md) | arXiv 2026.09 | Agent跨rollout改写验证程序，按工作流节点存储修复；执行时固定程序调用动作模型。 | LIBERO-PRO60任务：π0.5 34.9%→96.5% | Xiaomi<br>Tsinghua |

<br>

<a id="rsi-projects"></a>

## 7. RSI Projects

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **LoopROS / LoopMaster**: A Recursively Self-Evolving Robot Operating System for Agentic Manipulation<br>\[[Report](https://loopmaster.ai/loopros/)\] \[[Code](https://github.com/Boxjod/LoopROS_Client)\] \[[Website](https://loopmaster.ai/)\] | 技术报告 2026.10 | Agent 读示范与场景，在线规划并执行；把动作反馈组织为任务 Skills，供后续检索复用。 | 自报 RoboDojo 10 任务 100 例：SR 82%，Score 88.90 | LoopMaster |
| **PhysicalRSI**: Physical RSI 1.0: Recursive Self-Harness for Scaling Embodied Skills<br>\[[Code](https://github.com/PhysicalRSI/PhysicalRSI)\] \[[Website](https://mmlab.hk/research/PhysicalRSI)\] | Preview 2026 | Agent 根据执行反馈改写 harness，评测候选并保留更优版本，继承代码技能与任务记忆。 | RoboDojo 官网快照：Score 36.27，SR 31.38% | HKU MMLab<br>KAI |
| **RAX**: Scaling Online Exploration for Robot Agents<br>\[[Paper](https://arxiv.org/abs/2610.22496v1)\] \[[Code](https://github.com/robot-agent-exploration/rax)\] \[[Website](https://robot-agent-exploration.com/)\] | arXiv 2026.10 | Coding Agent 自主探索，合成感知、规划与控制程序，保存经验并复用已验证技能 | RoboDojo 7任务：Score 24.9%→78.3% | Harvard<br>NVIDIA |
| **OmniBrain-0**: A Unified Agentic Model for Embodied Intelligence<br>\[[Paper](https://arxiv.org/abs/2610.36013v1)\] \[[Code](https://github.com/luo-yc17/OmniBrain-0)\] \[[Website](https://public-bots.github.io/OmniBrain-0/)\] · [笔记](papers/omnibrain0.md) | arXiv 2026.10 | 训练操作与导航专家，再蒸馏统一Planner；迭代提醒、回收成功轨迹并重新训练。 | LIBERO-Pro：9B65.5%→RSI69.3% | Xiaomi<br>Tsinghua |
| **GO-3 Preview**: Genie Master and WRAM<br>\[[Report](https://www.agibot.com/article/231/detail/133.html)\] \[[Website](https://www.agibot.com/article/231/detail/133.html)\] · [笔记](papers/go-3-preview.md) | Preview 2026.10 | Genie Master组织任务与反馈，经验写入记忆或用于策略训练；WRAM预测未来并生成动作。 | - | AGIBOT |
| **SEES**: A Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation<br>\[[Paper](https://arxiv.org/abs/2609.32698v1)\] · [笔记](papers/sees.md) | arXiv 2026.09 | 统计失败原子技能，恢复仿真状态并生成成功检测函数，用PPO训练技能类别共享LoRA。 | GR00T三轮：未见组合任务3.5%→6.1% | MBZUAI<br>Univ. of Sydney |


<a id="perception"></a>

## 8. Perception Foundation Models

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **GroundingPI**: A Grounding Foundation Model towards Physical Intelligence with Visual Primitives<br>\[[Paper](https://arxiv.org/abs/2609.39601)\] \[[Code](https://github.com/groundingpi/GroundingPI)\] \[[Website](https://groundingpi.github.io/)\] | arXiv 2026.09 | 用定位监督训练视觉语言底座，将中间特征接入动作模型，支持精确感知与控制。 | COCO：每框输出 7.6 tokens | XPeng、PKU、HKU |

<br>

<a id="rl-post-training"></a>

## 9. RL 后训练优化

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **PyRUA-Lean Coder**: Fewer Tokens, Better Action: GPT-6 Astra Robot Agents with 14% Higher Success Rate but 65% Fewer Tokens<br>\[[Paper](https://arxiv.org/abs/2610.01939)\] \[[Code](https://github.com/DAGroup-PKU/PyRUA-Lean)\] \[[Website](https://dagroup-pku.github.io/PyRUA-Lean/)\] | arXiv 2026.10 | 冻结原语与 VLA，用成败奖励做 GRPO，训练 4B Planner 组合代码、检查与重试 | LIBERO、RoboTwin、RC365 未见655例：18.8%→44.1% | PKU<br>NUS |
| **AgenticRoboRL**: Bringing Coding-Agent Post-Training to Agentic Robotics<br>\[[Paper](https://arxiv.org/abs/2610.28589)\] \[[Code](https://github.com/xinxinliu-ai/AgenticRoboRL)\] \[[Website](https://xinxinliu-ai.github.io/AgenticRoboRL/)\] | arXiv 2026.10 | 成功示范 SFT 后，用多轮 RL 训练 9B Planner 调用 VLA 或生成控制代码 | RPent / LIBERO-PRO：18.1%→65.1%→71.0% | UCF<br>USC |
| **SkillRL**: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning<br>\[[Paper](https://arxiv.org/abs/2602.08234v2)\] \[[Code](https://github.com/aiming-lab/SkillRL)\] · [笔记](papers/skillrl.md) | NeurIPS 2026 | o3提炼文字技能，SFT与GRPO训练Qwen使用技能，训练失败推动技能库更新。 | ALFWorld：固定技能84.4%→动态89.9% | UNC-Chapel Hill<br>University of Chicago |
| **CaPtain**: A Pipeline for Post-Training Code-as-Policy Robot Agents<br>\[[Paper](https://waltstephen.github.io/captain/assets/paper/CaPtain.pdf)\] \[[Code](https://github.com/waltstephen/CaPtain)\] \[[Website](https://waltstephen.github.io/captain/)\] · [笔记](papers/captain.md) | 技术论文 2026 | Qwen先SFT再RL，物理状态Critic估计调用前后进展，为代码调用分配信用。 | LIBERO留出240局：SFT55.4%→RL73.8% | CUHK MMLab<br>NovaXBot |
| **PEAR**: Training Reasoning Models in Simulation to Natively Use Real Robots<br>\[[Paper](https://arxiv.org/abs/2611.18562v1)\] \[[Code](https://github.com/mit-han-lab/pear)\] \[[Website](https://mit-han-lab.github.io/pear-blog/)\] | arXiv 2026.11 | 仿真GRPO训练Qwen3.8-27B看图生成末端动作，每1024条有效episode更新一次。 | LIBERO2000局：SR1.6%→74.4% | MIT<br>NVIDIA |

<br>

<a id="sim2real"></a>

## 10. Sim2Real

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **RPG**: Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents<br>\[[Paper](https://arxiv.org/abs/2610.02204v1)\] \[[Website](https://rpg-robot.github.io/)\] | arXiv 2026.10 | 从离线数据构造仿真练习，用执行与视频诊断迭代技能和提示词，验证后部署真机 | MuJoCo/YAM 22任务：28.6%→95.0% | UC Berkeley<br>Amazon FAR |
| **RAPID**: Robot Agentic Programming from Demonstrations<br>\[[Paper](https://arxiv.org/abs/2609.30249v1)\] \[[Code](https://github.com/nature21/RAPID)\] \[[Website](https://yuyaoliu.me/projects/rapid/)\] · [笔记](papers/rapid.md) | arXiv 2026.09 | 从演示重建仿真并验证原语，按场景关系计算阶段目标、优化轨迹后迁移真机 | MuJoCo八任务：CaP-Agent0 14.6%→75.9% | MIT<br>NUS |

<br>

<a id="planner-augmentation"></a>

## 11. Planner External Augmentation

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **CausGround**: Causal Interaction Grounding for Adaptive Embodied Planning<br>\[[Paper](https://arxiv.org/abs/2610.29702v1)\] \[[Code](https://github.com/Intelligent-Interaction/CausGround)\] \[[Website](https://causground.github.io/)\] · [笔记](papers/causground.md) | arXiv 2026.10 | 从交互提取动作前置条件与效果，检索因果依赖并结合视觉状态，辅助冻结Planner选动作。 | VirtualHome：平均成功率24.9%→53.3% | ECNU<br>BAAI |

<br>

<a id="perception-execution"></a>

## 12. Perception and Execution

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **Astranomy**: An Empirical Study of GPT-6 Astra as a Native Robot Policy<br>\[[Report](https://research.nvidia.com/labs/srl/projects/astranomy/)\] \[[Website](https://research.nvidia.com/labs/srl/projects/astranomy/)\] · [笔记](papers/astranomy.md) | 技术报告 2026.10 | 固定Astra，对比直接控制、Agent执行和监督下游策略，消融几何、历史与动作接口。 | RoboLab-120：Direct66.3%，Agentic74.8% | NVIDIA |
| **π0.7**: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities<br>\[[Paper](https://www.pi.website/download/pi07.pdf)\] \[[Website](https://www.pi.website/blog/pi07)\] · [笔记](papers/pi07.md) | 技术论文 2026.04 | coaching训练上层子任务策略，世界模型生成目标图；VLA训练隔离梯度，部署据目标输出动作。 | 图16：5任务比较自主执行与人工coaching | Physical Intelligence |
| **SpatialHarness**: Test-Time Spatial Scaffolding for Fine Robotic Manipulation<br>\[[Paper](https://arxiv.org/abs/2610.12457v1)\] \[[Website](https://emilia113.github.io/SpatialHarness/)\] · [笔记](papers/spatialharness.md) | arXiv 2026.10 | 维护与真实执行同步的仿真场景，渲染互补视角并提供物体位姿，辅助冻结Astra控制。 | Franka4任务各15次：18.33%→83.33% | Fudan Univ.<br>SMU |
| **EBench-Astra**: How Far Does a Frontier Agent Get as an Embodied Policy?<br>\[[Paper](https://sage-physicalai.github.io/EBench-Astra-Tech-Report/)\] \[[Website](https://sage-physicalai.github.io/EBench-Astra-Tech-Report/)\] | Technical Report 2026 | Astra读取单条加工示范，根据图像和状态直接输出动作块，与VLA和WAM独立对比 | EBench 26任务510次：46.7%，OpenWAM 55.3% | Shanghai AI Lab<br>SJTU |

<br>

<a id="data-annotation"></a>

## 13. Data Annotation

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Paper&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Venue&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Method&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Result&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;Team&nbsp;&nbsp;&nbsp; |
|:---:|:---:|:---:|:---:|:---:|
| **Flora**: An Open Model Suite for Scaling Robotics Data Engines<br>\[[Paper](https://research.nvidia.com/labs/gear/flora/assets/paper/flora.pdf)\] \[[Code](https://github.com/NVIDIA/Flora)\] \[[Website](https://research.nvidia.com/labs/gear/flora/)\] · [笔记](papers/flora.md) | 技术报告 2026.10 | 三个模型分别定位动作时段、描述动作、评价执行结果与过程，输出时间戳、语言标签及奖励。 | WGO百条视频分段F1：Flora50.3，Astra46.0 | NVIDIA GEAR |
