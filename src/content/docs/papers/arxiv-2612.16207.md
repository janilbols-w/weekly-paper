---
title: "Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation"
description: "Humanoid locomanipulation controllers act largely as reference trackers, so their capability is bounded by their reference library."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.16207v1) · [PDF](https://arxiv.org/pdf/2612.16207v1)

## 一句话摘要

Humanoid locomanipulation controllers act largely as reference trackers, so their capability is bounded by their reference library.

## 为什么值得关注

待编辑增强。

## 摘要原文

Humanoid locomanipulation controllers act largely as reference trackers, so their capability is bounded by their reference library. Yet references from teleoperation, mocap, or generative models are costly, require retargeting, and may fail on the robot. We present Emelia, a self-improving loop that builds a destination-only policy and its robot-executable reference library jointly. Each round, an exploration policy attempts sparse targets, and executions passing outcome and process checks join the library. A mastery policy then rehearses these references in closed loop, and DAgger distills that feedback mastery back into the explorer. Unlike outcome-only filtering, tightened process checks prevent gait degradation and preserve cross-simulator transfer, while a diffusion world-action explorer accelerates OOD discovery. From 651 demonstrations, three rounds expand coverage from 32% to 100% and raise OOD success from 52.9% to 77.9%. On a Unitree G1, a policy distilled from the expanded library succeeds in 122/128 trials across six tasks with zero falls. Project page: https://nangongyeee.github.io/Emelia/

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tongye Xu, Yumeng Liu, Yijun Fan, Jian Deng, Haojian Lu, Yiyi Liao, Rong Xiong, Yue Wang
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
