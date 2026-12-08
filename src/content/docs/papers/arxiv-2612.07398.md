---
title: "Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?"
description: "As agent skills become widely adopted, the prevailing practice is to retrieve relevant skills for each task and orchestrate them on the fly."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.07398) · [PDF](https://arxiv.org/pdf/2612.07398)

## 一句话摘要

As agent skills become widely adopted, the prevailing practice is to retrieve relevant skills for each task and orchestrate them on the fly.

## 为什么值得关注

待编辑增强。

## 摘要原文

As agent skills become widely adopted, the prevailing practice is to retrieve relevant skills for each task and orchestrate them on the fly. When an agent repeatedly solves tasks of the same type, however, recompilng skills for every instance incurs extra LLM calls and latency, and discards the memory accumulated in earlier executions. Prior work compiles skills into dependency graphs or induces reusable skills from trajectories offline, yet still leaves orchestration to test time, performed anew for each task. We observe that successful executions of the same task type follow a highly consistent composition, so composition can be done once, at induction time. Building on this observation, we propose SkillRSI, which compiles an agent's skill-guided trajectories into one prefab per task type, pairing a slotted, task-level procedure with rules verified against the trajectories. At test time, the agent only selects the matching prefab and fills in its slots. Recompiling prefab-guided trajectories forms a feedback loop for skill-level recursive self-improvement without updating the backbone model. On ALFWorld, ScienceWorld, WebShop and MedCalc-Bench, SkillRSI outperforms existing methods in all evaluation settings with DeepSeek-V3.2, while taking fewer interaction steps than the strongest baseline. Prefabs compiled by a stronger model can also be reused directly by a smaller one, demonstrating cross-model distillation and the benefit of amortizing skill composition across executions.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiayang Yu, Jialun Zhong, Lei Zou
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
