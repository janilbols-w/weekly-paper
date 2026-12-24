---
title: "What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation"
description: "Vision-language-action (VLA) models often walk past the goal, stop too early or fail to recover after a wrong turn."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.16246) · [PDF](https://arxiv.org/pdf/2611.16246)

## 一句话摘要

Vision-language-action (VLA) models often walk past the goal, stop too early or fail to recover after a wrong turn.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language-action (VLA) models often walk past the goal, stop too early or fail to recover after a wrong turn. A large language model (LLM) planner can guide the VLA, but repeated calls cost time and tokens. Can the VLA learn from the agent that calls it? The planner gives a frozen VLA sub-instructions, moves the robot with its own tools and decides when to stop. Imitating the VLA alone would miss the planner's direct corrections. We introduce Harness-to-Executor (H2E) for task-level experience distillation. H2E turns each successful session into a single demonstration under the original task instruction. It maps motions by both the planner and the VLA to actions the VLA can execute. H2E keeps observations from detours as context but masks the loss on those steps. Near the goal, it assigns end labels even when the agent moves on. In round two, the agent restarts where the first-round VLA failed and shows how to recover. Running alone, the VLA reaches more goals, stops more reliably and recovers more often from wrong turns. H2E transfers all three skills from REVERIE-CE to NavRAG-CE without further training. It raises success rates by 15.6% and 11.1%, respectively, setting a new state of the art on both benchmarks. Both results surpass those of a method trained on a 10M-sample dataset. The distilled VLA succeeds more often than its teacher and runs 3.7 times as fast with zero LLM planner tokens. The 8B NavGPT waypoint VLA and the discrete-action Uni-NaVid improve in all three skills. Project page: https://jinze-tao.github.io/H2E-What-Can-a-VLA-Learn-from-the-Agent-That-Calls-It/

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jinze Tao, Yuxiao Han, Kangkang Dong, Yancong Wei, Xiaojun Zhu, Bokui Chen, Houde Liu
- 发布：2026-11-17；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
