# RoboBranch: Branching Exploration as a New Scaling Axis for Robot-Use Agents

| 项目 | 内容 |
|---|---|
| 模块 | 2. Code + Policy（关联 Memory、技能成长） |
| Year / Venue | ICLR 2027 匿名投稿，未确认录用；依据用户提供的 20 页原文 |
| Team | Anonymous；作者与机构未公开 |
| Paper | https://openreview.net/forum?id=TJteJVAzk1 |

[完整阅读笔记](../ideas/robobranch-reading.md) · [HTML 汇报](../reports/robobranch.html) · [返回分类](../README.md#code-policy)

原文未提供可确认的官方代码或独立项目网站。OpenReview 入口与用户提供的投稿编号 41121 对应；外部页面访问受限时，以该版本 PDF 为内容核对依据。

## 一句话

冻结 Qwen 与 VLA，从同一仿真状态执行候选工具调用，比较全部分支结果并逐轮修订任务指南，最终用冻结指南执行单条轨迹。

## 问题

独立 rollout 在一个状态只观察到一个动作结果，重新尝试又难以复现相同起点，限制了动作比较与经验提取。

## 方法

冻结Qwen和VLA，同状态比较10个候选结果，逐轮修订任务指南，评测执行单条轨迹。

Agent 与 Learner 使用同一个冻结的 Qwen3.8-Flash-Next。Agent 提出工具、指令和参数候选；各候选从相同仿真器、控制器与会话快照执行。Learner 同时读取图像、机器人状态、环境进度／成功检查与错误反馈，优先选择成功、否则推进最多的分支末状态继续。

每轮结束后，用本轮全部分支及旧指南更新一次；每任务 8 轮。指南记录 Applicability、Procedure (Do)、Avoid、Success checks、Recovery、Limitations，每项修订引用具体分支证据。评测不分支、不写回，也没有 SFT／RL 参数更新。

## 仿真结果

| Benchmark | 评测规模 | Harness VLA＋同一 Qwen | RoboBranch |
|---|---|---:|---:|
| LIBERO-Pro | 8 splits × 10 任务 × 10 seeds＝800 episodes | 61.9% | 73.4% |
| RoboCasa365 | 50 任务，340 episodes；任务等权 | 39.4% | 49.0% |
| RoboTwin C2R | 50 任务 × 5 seeds＝250 episodes | 46.8% | 57.6% |

LIBERO-Pro／RoboCasa 的开发 seed 与评测 seed 分离；RoboTwin 在 clean 条件开发、randomized 条件评测。每个任务先开发自己的指南，不能将其解释为指南零开发迁移到完全未见任务。RoboCasa Composite-Unseen 指底层 VLA 预训练未见，上层仍提前探索；该组为 15.0% → 17.5%。

保持数据、所选后继与更新日程相同，去掉共同起点的分组关系，RoboTwin 为 53.6%，完整方法为 57.6%。只保留所选分支或成功分支的结果也低于完整方法。

## 开发预算与耗时

每任务 8 轮、N＝10：LIBERO-Pro／RoboCasa／RoboTwin 平均执行 960／625／320 个分支，Agent＋Learner Token 为 6.07M／4.85M／2.39M。

RoboCasa 十候选的提案＋执行平均耗时：串行 271.66 s，RoboBranch 并行 44.46 s，加速 6.11×；排除一次性初始化，不是整个八轮开发总耗时。实验使用 32 张 H100 集群，未报告最小部署配置。

## 真机结果

本文实验全部在仿真完成，未报告真机或 Sim2Real 实验。

## 相关问题

- 指南由 Qwen 归纳，证据引用不自动保证规则正确；论文未独立量化指南正确率或误用率。
- 按当前进度选后继不保证全局最优；没有完整搜索树回溯，也未训练通用的 VLA 能力边界预测器。
- 跨任务指南共享、长期维护及真机可比起点仍需验证；不能把未验证写成已经发生过拟合。

来源：用户提供的 ICLR 2027 匿名稿，§3–5、Algorithm 1、Tables 1–6、8–12、Appendices A–E。完整阅读页将论文结果与本次讨论提出的方案分开记录。

整理与核对：Codex，2026-11-08；未运行论文实验，未取得官方代码或审稿意见正文。
