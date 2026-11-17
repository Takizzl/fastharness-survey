# AMP1+

On Agentic Manipulation Policies

Apple · Chen Chen、Omid Bagherieh 等，Vladlen Koltun · arXiv:2611.09892v1，2026-11-06。

[paper](https://arxiv.org/abs/2611.09892v1) · [code](https://github.com/apple-aiml-research/ml-amp) · [website](https://apple-aiml-research.github.io/ml-amp/)

**问题**　机器人每个 episode 都重新推理和编写操作代码，过去发现的操作方法与失败原因无法供后续任务使用。

**解决方案**　**AMP1+ 在 AMP1 的代码执行框架中加入跨 episode 的文件记忆，由模型在练习后根据成败与交互记录修订笔记和 Python 代码，后续 episode 读取并复用，模型权重保持固定。**

## 系统框架

[原论文图6。通用模型通过持久 Python 解释器调用 sensing、perception、motion 接口，虚线 Memory 是 AMP1+ 新增部分。](https://arxiv.org/html/2611.09892v1#S4.F6)

| 模块 | 输入与职责 | 输出或保留内容 |
|---|---|---|
| 通用模型 | 任务、机器人观测、SDK 文档和可用记忆，生成并检查控制代码 | Python 调用、后续动作及结果核验 |
| 当前 episode 的 Python kernel | 执行代码，调用感知与运动 SDK | 保留本局变量、导入和函数，返回文字、报错、主动显示的图像 |
| Robot server | 返回观测，检查并执行模型给出的带时刻 TCP waypoints 和夹爪指令 | 实际状态、运动结果和剩余预算 |
| 跨 episode workspace | 保存练习后的有效知识与代码 | 下一局读取笔记，导入或执行已保存的 Python 程序 |

公开 RoboDojo 练习配置采用 **Claude Opus 5.5、high reasoning**。这组实验只提供 RGB，不提供深度与相机标定；任务指令附 benchmark 的 task recipe 与 scoring rubric。论文中 RoboLab 的完整 RGB-D 感知配置不能直接套到这里。

来源：原论文 §2C、§4A–B、§4E、图6；官方 `src/amp/practice/studies/fewshot.json`、`continual.json`。代码快照 `ba7035c285ef8bc40279bf99d335f997442a0968`。

## 记忆怎样组织、写入和提供

**Memory 是一个文件夹，作者没有规定统一字段或固定知识图谱。执行模型在每局开始时获得该文件夹，反思模型在练习结束后修改它。**

| 内容 | 实际保存什么 | 后续如何使用 |
|---|---|---|
| Markdown notes | 成功／失败策略、注意事项、坐标系与本体限制、常量和操作参数 | 执行前读取，约束本次规划与代码 |
| Python library | 几何计算、抓取、放置和任务操作程序 | 在新局的解释器中 import 或执行，复用已验证的计算与动作程序 |
| 版本记录 | 官方运行目录保存 `versions/<sha>/`、debrief、历史和状态 | 冻结选定 workspace，并检查版本一致性 |

公开 few-shot 麻将记忆包含 `make_kong/notes.md` 和 `make_kong/kong_helpers.py`。continual 的阶段快照包含 `NOTES.md` 和 `helpers.py`。这些是实际发布文件名，其他任务可以采用不同文件组织。

反思阶段延续其中一条练习 episode 的模型对话，读取历次奖励、交互 transcript 与此前 Memory 版本，再编辑 workspace。transcript 包含模型消息、代码、工具输出和相机图像。普通执行 episode 获得的是 Memory，完整练习奖励与 transcript 供反思阶段使用。

评测时使用冻结的 Memory；本局产生的临时编辑不会写回下一局。当前局 Python 变量与跨局文件记忆是两个存储层。

来源：原论文 §2C；官方 `docs/practice.md`、`src/amp/practice/notebooks/`。

## Few-shot　每个任务独立练习

```text
Task A 的空 Memory
    → 同一 Memory 并行执行 4 个练习 episode
    → 读取这一批与历史各批的奖励、轨迹
    → 反思并修改 Task A 的笔记／代码
    → 下一批，最多 12 批或模型主动停止
    → 冻结最终 Memory，评测新布局

Task B 独立重复以上过程，使用另一份 Memory
```

| 计量 | 论文与公开配置 |
|---|---|
| 范围 | RoboDojo 的 42 个任务各自练习，任务间不共享 Memory |
| 一批练习 | 4 个 episode 共享同一版 Memory，批后反思一次 |
| 单次练习预算 | 每任务最多 48 个 episode，即 12 批；26 个任务提前结束，16 个用满预算 |
| 独立运行 | 每任务运行 5 次练习流程，用 seed 1 的成功率选择一次 |
| 数据划分 | seed 0 练习，seed 1 选运行，seed 2 报告未见布局结果 |
| 最终结果 | 全部 42 任务汇总 SR 从 26.4% 提升至 **84.1%** |

**84.1% 对应练习过的任务在新布局上的表现。**它包含每任务五次练习运行和验证选择，单个运行的最多 48 次不能当作整个实验的总探索量。

前两轮后，39/42 个任务的 Memory 已包含代码库。作者报告模型调用次数主要在这一阶段下降，后续轮次主要修复失败并提高 SR；效率图使用成功 episode 的模型调用统计。

| Mahjong 案例 | 从反馈中发现什么 | 写入后如何使用 |
|---|---|---|
| 第2轮 | 对照成败末帧，发现麻将牌还需按正确方向竖立 | 记录牌的上端和相应抓取端 |
| 第3轮 | 接近牌堆前需要先打开夹爪 | 修改抓取顺序 |
| 第6轮停止 | 后续练习已持续成功 | 冻结记忆，在未见布局上由 10% 提升至 100% |

来源：原论文 §2C、§4E、图4B–H；官方 `docs/practice.md` 的 few-shot 与 select 流程。

## Continual　跨任务共享一份记忆

```text
空共享 Memory
    → 完成 Task 1 的练习并反思，更新 Memory
    → Task 2 读取新版 Memory，再执行、再更新
    → 按随机顺序遍历 42 个任务
    → 在第10、20、30、42个任务后冻结快照
    → 各快照分别评测全部42任务的新布局
```

| 已经历任务数 | seed 2 全部任务 SR | 来源 |
|---:|---:|---|
| 0 | 26.4% | 论文零记忆基线 |
| 10 | **50.3%** | 官方 `continual_chain00/README.md` |
| 20 | **49.9%** | 同一条学习链的阶段快照 |
| 30 | **54.1%** | 同一条学习链的阶段快照 |
| 42 | **57.6%** | 原论文与官方快照一致 |

**只经历前10个任务，尚未经历的最后12个任务的 SR 已从 24% 提高到 47%。**这组结果直接检查跨任务经验迁移。共享内容主要是坐标系、机械臂限制、缺少深度／标定时的处理，以及抓放代码。

源码的计数单位需要单独说明。论文按 42 个任务位置叙述更新；公开 continual 配置在 Generalization 的每个任务上同时运行 standard 与 randomized 两种配置，再做一次 debrief。按 30 个其他任务加 12×2 个泛化配置展开，为 **54 个 episode、42 个任务级反思位置**。这是公开配置展开的计数，不能把“42个任务”直接写成精确的底层 episode 总数。

来源：原论文 §2C、图4I–K；官方 `continual_chain00/README.md`、`continual.py` 文件头、`studies/continual.json`。

## 原始结果与相关问题

[原论文图4，PDF第9页。B–H展示独立任务练习，I–K展示共享记忆的持续学习；保留原图中的实验曲线与分任务段结果。](https://arxiv.org/html/2611.09892v1#S2.F4)

- **记忆组成贡献未独立量化。**论文没有报告 Notes-only、Code-only 的结果。公开代码提供这些实验入口，入口存在不等于已有消融结论。
- **阶段成绩并非单调提升。**官方快照显示 10→20 个任务时总体 SR 从 50.3% 降至 49.9%，不能把后续学习概括为每次都增益。
- **Continual 仅一条随机任务顺序。**图4说明来自一次随机排列的运行，不能据此量化不同任务顺序的稳定性。
- **真机与记忆收益分开。**104/108 次真机成功属于 AMP1 的零样本实验，使用 Opus 5.5；AMP1+ 的上述记忆学习证据来自 RoboDojo 仿真。

核对记录：论文全文与附录，官方 practice 文档、配置及已发布 Memory 文件。未运行作者实验。中间检查点与任务／episode 计数根据官方代码补充。
