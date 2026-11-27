# BAPL: Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation

| 项目 | 内容 |
|---|---|
| 模块 | 2. Code + Policy |
| Year / Venue | arXiv 2026.11 |
| Team | 电子科技大学、上海人工智能实验室、同济大学、上海创智学院 |
| Paper | https://arxiv.org/abs/2611.32238v1 |
| Code | -（项目标注 Code soon；未提供已公开的完整实现。） |
| Website | https://kaipengfang.github.io/bapl-agentic-manip/ |

[完整阅读笔记](../ideas/bapl-reading.md) · [HTML汇报](../reports/bapl.html) · [返回分类](../README.md#code-policy)

## 问题

VLA只在部分起始状态下可靠，Agent可能在不合适的位置、朝向或任务阶段交出控制权。

## 一句话

局部接触训练π0.5，Agent按状态交接；成功系统轨迹重训VLA，提前接管并减少调用。

## 方法

用多起点接触片段训练π0.5，并用提示词明确原语准备、局部VLA执行与事后检查；再用整理后的成功完整轨迹重训VLA，提前接管任务。每个Agent配置先探索任务、形成Memory，再冻结记忆评测；没有训练独立路由器或对Agent做RL。

## 仿真结果

Claude Opus5.5 high，RoboTwin2.0全50任务各10局C2R：Harness VLA72.0%→BAPL98.4%。30任务模型消融：Sol high85.0%、Astra high83.3%，各自探索自己的Memory。RoboDojo仅26任务平均69.2%，Harness40.8%。D1后全50任务Easy96.4%→97.2%、Hard93.6%→94.2%，API成本与耗时降幅跨两设置平均41.3%、37.5%；不能混作同一测试集。

## 真机结果

双臂灵巧手将梨和橙子放入白碗，40条局部遥操作示范；展示一次成功，记录571秒、40次LLM调用；未报告重复试验平均成功率或真机第二阶段。

来源：v1 §3–4、Tables1–2、Figure6；附录A/B/C/E/F，TablesS6–S9；项目页Code soon。

整理与核对：Codex，2026-11-27；依据原论文v1、官方项目与已有阅读讨论整理并自审，未运行作者实验。
