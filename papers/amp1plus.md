# AMP1+: On Agentic Manipulation Policies

| 项目 | 内容 |
|---|---|
| 模块 | 3. Memory |
| Year / Venue | arXiv 2026.11 |
| Team | Apple |
| Paper | https://arxiv.org/abs/2611.09892v1 |
| Code | https://github.com/apple-aiml-research/ml-amp |
| Website | https://apple-aiml-research.github.io/ml-amp/ |

[完整阅读笔记](../ideas/amp1plus-reading.md) · [HTML汇报](../reports/amp1plus.html) · [三篇对比](../reports/amp-justrua-pear.html) · [返回分类](../README.md#memory)

## 问题

每局重新编写操作代码，过去的有效方法和失败经验无法供后续任务复用。

## 一句话

固定模型，练习后更新笔记与Python库，分别测试任务独立记忆和跨任务共享记忆。

## 方法

固定模型权重，练习后修改Markdown笔记与Python代码；每任务独立Memory和跨任务共享Memory分别评测。

## 仿真结果

RoboDojo42任务：Few-shot SR26.4%→84.1%，每任务最多12轮×4episode，5次运行经seed1选择，seed2报告新布局；共享Memory SR26.4%→57.6%，先经历10任务后未见的最后12任务24%→47%。官方共享快照10/20/30/42任务为50.3/49.9/54.1/57.6%。

## 真机结果

AMP1零样本：Franka Research 3，12任务×9次，104/108成功；这不是AMP1+记忆收益实验。

来源：v1 §2C、§4E、图4；官方practice文档、配置、continual_chain00快照，ba7035c2。

整理与核对：Codex，2026-11-18；依据原论文、官方材料与用户关注点整理并自审，未运行作者实验。
