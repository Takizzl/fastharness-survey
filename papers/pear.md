# PEAR: Training Reasoning Models in Simulation to Natively Use Real Robots

| 项目 | 内容 |
|---|---|
| 模块 | 9. RL 后训练优化 |
| Year / Venue | arXiv 2026.11 |
| Team | MIT、UC Berkeley、UC San Diego、NVIDIA、Inco AI |
| Paper | https://arxiv.org/abs/2611.18562v1 |
| Code | https://github.com/mit-han-lab/pear |
| Website | https://mit-han-lab.github.io/pear-blog/ |

[完整阅读笔记](../ideas/pear-reading.md) · [HTML汇报](../reports/pear.html) · [三篇对比](../reports/amp-justrua-pear.html) · [返回分类](../README.md#rl-post-training)

## 问题

开源推理模型通过低层动作直接操作机器人的能力较弱。

## 一句话

仿真GRPO训练Qwen3.8-27B看图生成末端动作，每1024条有效episode更新一次。

## 方法

Qwen3.8-27B在仿真中看图、推理并输出末端动作JSON，以完整episode成败做GRPO；128组×8条有效episode后更新一次，共148/77/115步课程，将参数能力迁移到新任务与YAM。

## 仿真结果

LIBERO40任务×50局：1.6%→74.4%；未训练Long0.4%→39.0%；新任务指令57.4%，π0.5为0.75%。最终完整RoboDojo42任务54配置×10局，宏平均0.08%→5.50%，21/540局成功。340步按配置推算348160条入选episode，非全部采样条数。

## 真机结果

新双臂YAM，每模型30次：基础0/30，LIBERO-only7/30，最终18/30；无真机训练数据。

来源：v1 §3–4，附录A/B/E/G、图11；官方train配方与README，d604856a；Stage3公开脚本保留LIBERO混采。

整理与核对：Codex，2026-11-18；依据原论文、官方材料与用户关注点整理并自审，未运行作者实验。
