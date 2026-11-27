# EvoTER: Evolving Embodied Agents via Tool-Use Experience and Reflection

| 项目 | 内容 |
|---|---|
| 模块 | 4. 技能增长 |
| Year / Venue | arXiv 2026.11 |
| Team | 中科院自动化所、国科大 |
| Paper | https://arxiv.org/abs/2611.27797v1 |
| Code | -（项目提供部分Skill、Python和调用记录，未提供完整官方仓库。） |
| Website | https://evoter-project.github.io/ |

[完整阅读笔记](../ideas/evoter-reading.md) · [HTML汇报](../reports/evoter.html) · [返回分类](../README.md#skill)

## 问题

局部操作修复不保证共享Skill库能提高完整任务成功率，更新也可能影响后续步骤。

## 一句话

固定模型与工具，Agent从轨迹修订技能文档和脚本，完整任务成功率提高才接受。

## 方法

冻结GPT-6.1 Sol medium及阶段内普通工具，由Explorer记录成功和失败轨迹，Diagnoser修订Skill文档和Python脚本，Validator用相同验证任务与种子比较新旧库，仅接受完整任务成功率提高的候选。3轮进化后冻结仿真库，迁移真机继续修改并验证，不更新模型参数。

## 仿真结果

RoboCasa365 Target50：18Atomic、16Composite-Seen、16Composite-Unseen，同模型同工具空库→进化库：81.11%→94.44%、47.50%→78.75%、28.75%→66.25%，任务宏平均53.60%→80.40%。每轮50任务×5探索种子，每实例初次加最多2次重试；3轮进化。验证种子与该轮探索不同、跨轮更换；验证记录可用于后续诊断，最终冻结测试不参与更新。Seen/Unseen指VLA训练接触情况，不代表Agent未开发该任务。

## 真机结果

Franka双指软夹爪。3个短任务，空库→仿真初始化首次成功尝试4→1、2→1、2→1；冻结测试3/5→4/5、2/5→5/5、1/5→4/5。3个长任务从同一仿真库出发：直接迁移各1/5，真机继续进化后4/5、5/5、5/5；各条件测试5局。真机π0.5微调数据量与独立策略成功率未报告；开发尝试更少不保证总token更少。

来源：v1 §III–IV、TablesI–II、Figures1–5；官方constrained-insertion Skill、geometry.py及调用JSON。

整理与核对：Codex，2026-11-27；依据原论文v1、官方项目与已有阅读讨论整理并自审，未运行作者实验。
