# CHANGELOG

最新的放最上面。每次合入都写清楚：新增了哪些论文、改了哪些字段、谁审核的。



## 2026-11-27 · 修复EBench-Astra迁站导致的链接检查失败

- 作者项目迁至Sage-PhysicalAI，旧官网返回404。核对新官网的报告标题、作者与既有实验结果，统一更新首页、知识卡、HTML和审阅表引用。
- 更新来源核对记录；论文方法、数字和团队内容保持原有记录。
- 本地格式及9项回归测试通过；全库链接检查无明确失效链接，限流及网络访问警告保留为未核实。

## 2026-11-27 · BAPL与EvoTER：策略边界与Skill迭代

- 新增[BAPL知识卡](papers/bapl.md)、[EvoTER知识卡](papers/evoter.md)、完整阅读笔记和离线HTML，保留5张不重复原论文图；附官方公开的插入Skill、几何脚本与调用记录。
- BAPL归入Code + Policy，EvoTER归入Skill Growth；同步README分类计数、审阅表与来源核对记录。
- BAPL保留D0/D1/D2训练、独立任务探索与冻结Memory、模型消融、耗时及归因限制；EvoTER保留3轮探索、新旧库完整任务验收、Sim2Real与开发token成本。
- 根据2026-11-26完成的本地报告同步；Codex对照原论文v1、官方项目与既有阅读讨论整理并自审，未运行作者实验；既有论文内容未改动。

## 2026-11-18 · AMP1+、JustRUA与PEAR：记忆、技能与参数迭代

- 新增3篇知识卡、完整笔记和离线HTML，新增[三篇迭代对比](reports/amp-justrua-pear.html)，保留5张不重复的原论文图。
- AMP1+归入Memory，JustRUA归入Code + Policy，PEAR归入RL后训练优化；同步分类计数、审阅表和一手来源记录。
- 补齐初始化、Memory读写、五轮技能修改、GRPO批次与课程、泛化及Sim2Real；保留JustRUA技能库的负结果与PEAR完整RoboDojo5.50%。
- Codex对照论文v1与官方代码快照整理并自审，明确论文与公开脚本的计量差异；原始用户笔记仅本地归档，未运行作者实验。

## 2026-11-08 · RoboBranch：同状态分支探索与指南更新

- 新增[RoboBranch知识卡](papers/robobranch.md)、[完整阅读笔记](ideas/robobranch-reading.md)和[离线图文汇报](reports/robobranch.html)，保留三张论文原图。
- 归入Code + Policy，关联Memory与技能成长；同步首页计数、审阅表及原文来源记录。
- 整理候选生成、仿真反馈选分支、每任务8轮指南更新、冻结指南评测、消融与串并行耗时；区分任务内留出与跨任务泛化。
- Codex对照用户提供的20页匿名原文整理并自审；团队保留匿名，ICLR 2027仅标投稿；讨论方案与论文验证结果分开，未运行作者实验。

## 2026-11-05 · 修复提交后的链接检查

- 更正PhysicalRSI基线集成链接的目录大小写：`policy/PhysicalRSI`。
- Codex对照XPolicyLab实际目录及README核实；保留既有方法、实验数字与团队信息。

## 2026-11-05 · LIFE：主动经验采集与可塑性记忆

- 新增[LIFE知识卡](papers/life.md)和[离线图文阅读页](reports/life.html)，同步Memory分类、审阅表和来源记录。
- 按运行流程整理事件筛选、图像与JSON存储、View维护、历史回填、EDM工具迭代与冻结能力评测；保留4张论文原图。
- 核对v2与官方AgibotTech/LIFE，区分RoboBeats LoRA训练、ReSight沿用实验及24小时录像离线构建；未将问答得分写成操作成功率。
- Codex整理并自审，用户原始笔记仅在本地保留，未运行作者模型或机器人实验；既有论文条目未改动。

## 2026-11-03 · 论文图收集

- 新增[论文图收集](reports/paper-figures.html)，收录Mem2Evolve完整标题与架构图。
- 保留图片原始PNG，提供放大、原图查看和下载；不将此图集条目视为全文论文调研。
- Codex完成图文对应、原图哈希、导航与页面检查。

## 2026-11-03 · REA与EBench-Astra

- 收录[REA](papers/rea.md)与[EBench-Astra](papers/ebench-astra.md)及离线阅读页，更新分类首页、审阅表和来源记录。
- REA保留Router变体、Route Memory统计、DeepSeek Judge的准确率与精确率、程序对齐条件及真机异步边界。
- EBench-Astra记录单条示范ICL、直接控制、任务等权指标与VLA/WAM对照；混合控制仅列为未来方向。
- Codex依据论文、官方实现及用户阅读问答整理并自审；未运行机器人实验，既有人工审核条目未改动。

## 2026-11-02 · RAPID：Sim2Real

- 收录[RAPID](papers/rapid.md)及[原图阅读HTML](reports/rapid.html)，同步Sim2Real分类、审阅表和来源记录。
- 整理演示初始化、原语构建、关系约束组合和真机部署；区分角色映射、连接函数与阶段状态传递。
- 按用户指定原文替换并加粗阶段关系表与连接函数说明，同步阅读页及知识卡。
- 保留开发耗时、八任务仿真及真机结果；单列LIBERO-Pro初始化差异与公开协议缺口。
- Codex对照论文v1和官方代码07a7a1e整理并自审，未运行机器人实验。

## 2026-11-02 · Flora：数据标注

- 按用户要求新增Data Annotation分类，收录Flora的知识卡、论文、代码与项目页链接；同步首页、审阅表与来源记录。
- 区分动作分段、语言描述和奖励标签；保留离线过程评分、标注指标与闭环任务成功率的边界。
- Codex依据NVIDIA官方论文和代码说明整理并自审。

## 2026-11-01 · 知识库分类补齐

- 新增Astranomy、FCGraft、HarnessPAI、π0.7、PLD、RECENT、RLT、SEES、SpatialHarness九篇知识卡；同步分类首页、审阅表与来源记录。
- 新增Perception and Execution类别；PLD与RLT归入Real-Robot Self-Improvement，HarnessPAI归入Harness Evolution。
- 本地知识库合并PyRUA-Lean重复入口，保留源材料并修复引用；网页源码快照归入素材。42个条目中，40篇论文／项目均有GitHub知识卡，另2项为综合调研。
- Codex对照原论文、官方网页及已有笔记补充并自审；已有人工审核条目的方法与结果未改动。

## 2026-11-01 · GO-3 Preview、CausGround

- GO-3 Preview归入RSI Projects；CausGround新增Planner External Augmentation分类。
- 补齐知识卡、原有HTML汇报、首页摘要、汇总表及来源核对记录；保留Preview阶段与实验条件。
- GO-3未提供统一成功率，Result使用规则允许的“-”；格式检查同步允许该缺省值，不补造数字。
- Codex对照官方发布材料、CausGround原论文与用户已有笔记整理并自审。

## 2026-10-31 · SkillRL、CaPtain与OmniBrain-0

- 新增三篇中文阅读笔记、原图HTML、论文卡片及来源记录；SkillRL／CaPtain归入RL后训练优化，OmniBrain-0归入RSI系统。
- 按用户追问整理技能更新时间、episode与样本口径、Critic信用分配、Base／专家／统一模型的训练顺序及Sim2Real边界。
- 区分CaPtain论文数据与公开数据集；不补造SkillRL初始采集量和OmniBrain-0迭代次数。

## 2026-10-30 · EmbodiedRSI：沿用已讲明白的反馈说明

- 按用户要求，以已讲明白的答复重写[反馈数据说明](papers/embodiedrsi.md#反馈数据怎么获得)，保留反馈表、逐步流程、奖励公式与成功率估计缺口。
- 删除额外教学例子、归纳疑问和重复理解，不再代用户扩展研究判断；本地知识库同步同一版笔记。Codex完成提交前自审，论文数字与分类未变。

## 2026-10-30 · EmbodiedRSI：统一 Memory 知识条目

- 按用户要求将机制解释、初始化、运行过程、记忆管理、PPO反馈、评测与研究疑问合并到同一份[知识笔记](papers/embodiedrsi.md)，主分类为Memory，关联Harness进化与RSI；同步首页、审阅表和来源记录。
- 明确Manager参数学习、记忆内容更新与代码/技能版本修订的区别；奖励依赖后续执行反馈，但下一步决策不必等待每次PPO更新；区分进化期评估与最终测试。
- 保留用户原话与原论文图2/3，分别标明论文证据、标准PPO解释与阅读判断。Codex依据原论文v1、作者公开材料核对并完成提交前自审；未补造奖励估计、更新频率或版本实现。

## 2026-10-29 · RoboAuto：初始化与知识迁移

- 按用户要求正式归入Code + Policy：同步[论文条目](papers/roboauto.md)、首页分类与审阅表；扩充经验字段英文摘录及中文注释、开发／测试边界、各benchmark预算与成功率、真机10次搜索／20次评测。
- 新增[阅读笔记](ideas/roboauto-initialization-sim2real.md)与[HTML](reports/roboauto.html)，重点核对90段示范初始化、物体知识与技能分层、真机10次搜索及独立20次评测。
- 保留图12／图8原图和阶段完成评分口径，区分知识迁移、目标域程序搜索与跨仿真器实验。Codex对照原文v1、附录及官方项目页整理并自审。

## 2026-10-29 · π0.7阅读讨论：训练分工、数据流与梯度隔离

- 新增[阅读笔记](ideas/pi07-training-and-gradient.md)与[连续阅读HTML](reports/pi07.html)，按用户关注点归为感知与执行／VLA训练与条件控制。
- 保留用户理解及修正：Expert读取主干特征，只阻断其损失到主干的梯度；主干仍由交叉熵损失更新。区分模块训练、数据依赖、coaching与部署异步。
- 收录原论文图2、原始来源与π0.5接口边界；以阅读讨论形式保存，不补造实验数字或未披露的冻结配置。Codex对照原文整理并完成提交前自审。

## 2026-10-29 · RAX归入RSI系统，RPG归入Sim2Real

- 新增 [RAX](papers/rax.md) 与 [RPG](papers/rpg.md)，同步阅读版HTML、原论文框架图、首页、审阅表与来源记录。
- 按用户讨论，RAX作为Coding Agent组织的完整机器人系统归入第7类RSI Projects；新增第10类Sim2Real收录RPG。技能成长保留为关联机制，不作为二者主分类。
- RAX保留Score／成功率、纯程序／Agent在环、推理／机器人耗时的区别；RPG保留特权诊断、候选验收、留出初始化、真机自主重试与底层harness固定的边界。
- 内容由Codex根据原论文与官方资料整理，用户确定分类；提交前完成来源核对与自审。

## 2026-10-28 · Harness 进化新增 BiPA

- 按用户理解收录 [BiPA](papers/bipa.md)，第6类扩展至4项；重点为Skill更新收益可信度与执行成本诊断。
- 说明候选选择回放、轮次—上下文二部图、四项成本分解及优化原则；保留原论文图2与成功率/Token口径。
- 明确未建立Skill适用边界识别，BiPA不直接强制约束Harness；不将被分析技能的观测结果写成BiPA的性能提升。Codex核对原论文v1与官方材料并完成自审。

## 2026-10-28 · 按用户理解重写 Method

- RSIFlow 突出 Task-Agent 执行与 Meta-Agent 改进之间的协同，以及 Task 系统和 Meta-Harness 的共同演化。
- GEAR 突出 Meta-Agent 按模块化搜索策略迭代 Harness；区分搜索算法模块与被修改的 Harness 组件。
- 同步首页 Method、审阅表、文献卡及本地报告；实验数字与来源不变。Codex 依据用户理解整理并完成自审。

## 2026-10-28 · Harness 进化分类调整

- 按用户指定，将 GEAR、RSIFlow 从第7类 RSI Projects 移入第6类；第6类由 Harness Evolution Boundary 扩展为 Harness Evolution，共3项，RRSI 保留为进化约束方向。
- 同步首页分类计数、审阅表和三篇文献卡的模块字段；论文方法、结果和来源不变。Codex 完成提交前一致性检查。

## 2026-10-28 · RSI Projects 新增 GEAR 与 RSIFlow

- 新增 [GEAR](papers/gear.md) 与 [RSIFlow](papers/rsiflow.md)，第7类由2项扩充至4项，并将分类说明扩展为递归自我改进系统。
- GEAR 按官网项目预印本资料收录；补入分阶段搜索、当前Python与历史算法的差异、共享100任务的评测边界。
- RSIFlow 说明三种改进路径、候选验收、Meta经验字段及维护、五轮案例与3,000开发/744报告任务隔离；区分SFT主配置与GRPO附录实验、平均得分与统一成功率。
- 保留作者原图，新增阅读收获并署名Codex；同步首页、审阅表与原始来源记录。提交前由Codex核对来源并自审。

## 2026-10-27 · RL 后训练优化

- 新建第9类「RL 后训练优化」，将 [PyRUA-Lean Coder](papers/pyrua-lean.md) 从 Code + Policy 移入，新增 [AgenticRoboRL](papers/agenticroborl.md)。
- PyRUA-Lean 按 v2 补入 Coder 的直接 GRPO、9任务45实例、30轮与60优化步、泛化和资源；保留框架实验并区分统计口径，更新 RoboDojo 的 v2 完整评测与团队。
- AgenticRoboRL 区分 SFT 与 RL 收益，列出实际模型请求记录、leave-one-out / dual-clipped PPO、教师记忆处理、训练规模和特权状态边界。
- 同步首页、审阅表与来源记录。新增整理与结合 Harness 的建议署明 Codex；提交前完成来源核对和自审。

## 2026-10-22 · 移除会议资料

- 删除会议纪要、原始文档与配图、会议衍生讨论稿和会议模板。
- 清理首页会议主线及相关入口，同步调整文档规范和查询、检查脚本。

## 2026-10-21 · 清理详情入口

- 删除首页和论文汇总表的详情、资料整理与来源核对入口文字。

## 2026-10-21 · Memory 新增 MemEvolve

- 新增 MemEvolve 详情、Memory 首页索引和论文汇总表，Memory 共 4 项。
- 对照论文表 2–3、附录 B.1 与官方仓库整理方法、实验、主要单位及 ICML 2026 信息；区分跨任务评测、演化使用题目和 pass@1 / pass@3。
- Codex 核对来源并进行提交前审查。

## 2026-10-17 · 核实后发布与页面清理

- 全部 17 个条目按论文、官方项目及已有原文记录核对，新增逐项来源索引。
- 移除所有公开条目中的审核状态和流程说明，删除过期补充草稿；无依据的代码、单位及结果字段不展示。
- GPT-as-Policy 团队确认为 Galbot（银河通用）；GroundingPI 补入表 5 的每框 token 数，区分序列化成本与机器人成功率。
- 更新收录规范与检查器，缺少来源或含未完成发布字段时阻断提交；增加发布内容回归检查。

## 2026-10-17 · 简写与待审核项目链接核查

- 精简首页 COAP、GroundingPI 重复标题、方法和机构名。
- 逐项核查 8 个待审核项目：正常链接保留；补 PhysMem 官方代码、GroundingPI 与 COAP 主页、COAP 团队和 JitRL 官方仓库声明的 ICML Spotlight 信息。
- PhysMem 解读固定链接至 v1，避免旧标题及方法与新版页面混用。保留技术报告、Preview 和未确认字段的事实边界。

## 2026-10-17 · 按已有资料整合论文与机制补充

- 按用户要求整合 7 项补充：新增 JitRL、COAP、PhysMem、GroundingPI 详情卡，同步首页和审阅表；新增感知基础模型分类。
- 补充 ASPIRE 的修复/搜索协议、HarnessVLA 的建库与评测边界、PhysicalRSI 的开发/评测及三类记忆分工；保留原已审核结果。
- 导入 7 份本地笔记快照及 SHA-256 清单，保留 17 项缺项审查记录。
- JitRL 固定记忆结果注明 165 个留出任务与基线；PhysMem 定性图不改写为总体成功率；PhysicalRSI 仍标 Preview。
- 整合由用户授权；尚无依据的会议、代码公开状态与实验字段继续标待核实，不把整合授权作为这些事实已获确认。

## 2026-10-16 · 全仓库一致性与检查修复

- 修复审阅表 Code + Policy、Memory、RSI 的合并单元格行数，避免新增条目错列；论文内容与实验数字保持不变。
- 修复查询脚本遗漏无 arXiv 项目、错误匹配正文引用与错误宣称全部内容已人工审核的问题；按元数据定位来源，保留逐条审核状态。
- 9 篇已入库论文详情页的 Review 字段与审阅表同步；明确待审核报告、Preview 的首页展示规则。
- 格式检查新增条目对应关系、模块、审核状态、总数和站内目标检查；新增 8 项回归测试并纳入 CI，覆盖类别计数、检索、表格列数、网络诊断与失败退出逻辑。
- 外链覆盖扩展至维护文档和审阅表，正确解析 Markdown 转义和 HTML 实体。原始文档归档不改写。全量 47 条外链本机验证成功。
- 移除误跟踪的 Python 字节码，添加缓存忽略规则；实际渲染核对审阅表排版。

## 2026-10-16 · 区分格式与外链检查

- 工作流改名 repository-checks，格式与链接检查拆为独立任务。
- 明确 HTTP 错误继续阻断；网络连接异常、限流、服务端错误标为访问未核实警告，重试一次并打印具体原因，不计为链接验证通过。移除吞掉所有异常的处理。
- 验证分类、重试、退出状态；本机全量 45 条链接通过。GitHub 环境的站点访问情况以 CI 注释为准。

## 2026-10-16 · Robota-Embed 汇报合并至 Memory

- 根据用户已有《Robota-Embed论文解读.html》与配套阅读记录，新增 [Robota-Embed](papers/robota-embed.md)，同步 Memory 五列表格和审阅表，标待人工审核。
- 方法突出视觉、语言和动作 embedding 检索记忆；区分检索准确率、机器人成功率、真机任务进度与 token 成本。
- 与论文 v1 表格核对：ManiSkill 五任务每条件每任务 20 次，Astra Direct 24%→Embed2Evolve 68%；开发积累长期记忆，正式测试固定记忆及配置。
- 保留团队的 RoboDojo + Astra 经验复用目标及待验证问题，不将 ManiSkill 成绩写成 RoboDojo 结果。官方代码、权重入口尚未核实。
- 来源核对与中文整理：Codex；原有条目未修改，未新增机器人实验。

## 2026-10-14 · RSI 项目与 Code + Policy 来源核查

- 新增 [LoopROS / LoopMaster](papers/loopros.md)、[PhysicalRSI](papers/physicalrsi.md) 到 RSI Projects，新增 [GPT-as-Policy](papers/gpt-as-policy.md) 到 Code + Policy；README 与审阅表使用现有表格样式，均标待审核。
- 核实官网与代码对应关系、公开范围和结果口径。LoopROS 只有客户端公开，论文 coming soon，10 任务 100 回合自报 82%；PhysicalRSI 仅 Preview，榜单 Score 36.27 / SR 31.38% 可交叉核对，旧 No.1 排名不沿用。
- GPT-as-Policy 公共逐样例表核算：混合 24/50、Direct 13/50；Direct Score 只用 48 个有效值。外部官方模型是重加权参考，并非同种子重跑。
- 保存核查链接、代码版本和证据摘要；原有已入库论文与 JitRL 内容不变。来源核查与中文整理：Codex；未运行付费模型或机器人实验。

## 2026-10-12 · 导入 FastHarness 文档与讨论

- 按用户要求，Memory 改为与其他类别相同的五列表格；方法提取自文档，缺失字段用 —，讨论原话保留在 Ideas。待审核行允许缺失元数据，已入库行仍执行原有完整性检查。

- 补充 README 的 Memory 栏：首页展示 JitRL 的待审核问题与方法，以及文档中的 Memory 和经验复用讨论；目录明确区分已入库与待审核数量。
- 保存用户提供的 FastHarness 原始文档及配图（已移除），补充第一次会议的文档入口；原文未注明会议日期。
- 导入 团队思考与测评方向（已移除），保留原话，包含 RPG 阅读线索、Memory、VLA 能力学习与仿真 / 真机测评设想。
- 审阅表 Memory 类别新增 JitRL：问题与方法取自该文档，标为待审核，实验、团队信息尚未提供；未同步进 README 的论文列表。
- README 与 Ideas 增加讨论入口；已有 9 篇入库论文的内容和审核状态未修改。
- 来源为用户提供的文档；文件归档、分栏与导航由 Codex 整理，未新增论文结论。

## 2026-10-11 · 链接与发表信息核对

- [ENPIRE](papers/enpire.md)：Venue 由 arXiv 改为 **CoRL 2026**（arXiv v2 备注 + UT Austin RPL、CMU LeCAR 论文列表）
- [RoboHarness](papers/roboharness.md)：补上 Code 链接（官方仓库 markli1hoshipu/RoboHarness，目前只有项目说明）
- 9 篇论文的 Paper、Code、Website 共 27 个链接全部检查可访问

## 2026-10-10 · 仓库初始化

**新增论文（9 篇）**

| 模块 | 论文 |
|---|---|
| 1. VLM1 + VLM2 | [Spotter](papers/spotter.md) |
| 2. Code + Policy | [CaP-X](papers/cap-x.md)、[Harness VLA](papers/harness-vla.md)、[PyRUA-Lean](papers/pyrua-lean.md)、[Show-Harness](papers/show-harness.md)、[RoboHarness](papers/roboharness.md) |
| 4. 技能增长 | [ASPIRE](papers/aspire.md) |
| 5. 真机迭代恢复 | [ENPIRE](papers/enpire.md) |
| 6. Harness 迭代边界 | [RRSI](papers/rrsi.md) |

**新增会议**
- 第一次会议（已移除）
