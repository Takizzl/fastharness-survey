# JustRUA: A Controlled Study of GPT-6 Robot-Use Agents

| 项目 | 内容 |
|---|---|
| 模块 | 2. Code + Policy |
| Year / Venue | arXiv 2026.11 |
| Team | 华中科技大学、清华大学、北京大学、ModelBest、腾讯 |
| Paper | https://arxiv.org/abs/2611.16009v1 |
| Code | https://github.com/ZefanW/JustRUA |
| Website | https://zefanw.github.io/JustRUA/ |

[完整阅读笔记](../ideas/justrua-reading.md) · [HTML汇报](../reports/justrua.html) · [三篇对比](../reports/amp-justrua-pear.html) · [返回分类](../README.md#code-policy)

## 问题

不同机器人Agent同时改变Harness、动作接口、经验与评测范围，难以判断设计收益。

## 一句话

固定Astra与规划器，拆分验证历史、动作、经验和几何；最终保留局内历史、短运动与几何。

## 方法

固定GPT-6 Astra、运动规划器与RoboDojo，分别验证历史、动作、经验复用及几何输入；最终保留完整局内历史、20步短运动、实测反馈、预测深度与代码坐标求解，不保留自建技能库。

## 仿真结果

统一42任务111局：最终Overall29.7→50.3，SR22.5%→43.3%。五轮技能库消融Overall38.0→37.0、SR31.0%→26.3%，首轮空抓47→33。附录Table19列9/9/5/7/6次，共36次执行；最终配置未使用该库。

## 真机结果

未报告真机实验。

来源：v1 Tables1/3/4/19，§2–5、附录B/D/G；官方README与项目页，7429b76f。

整理与核对：Codex，2026-11-18；依据原论文、官方材料与用户关注点整理并自审，未运行作者实验。
