---
title: "Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts"
description: "On-policy distillation (OPD) trains a student language model on its own rollouts with teacher supervision, mitigating train-inference mismatch."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.07748) · [PDF](https://arxiv.org/pdf/2612.07748)

## 一句话摘要

On-policy distillation (OPD) trains a student language model on its own rollouts with teacher supervision, mitigating train-inference mismatch.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) trains a student language model on its own rollouts with teacher supervision, mitigating train-inference mismatch. Standard OPD evaluates full-vocabulary KL at every token and, inheriting the episode loop of reinforcement learning, waits for every rollout to finish before updating. Yet neither constraint is inherent to OPD: a small set of sampled candidates suffices for teacher supervision, and causal teacher feedback depends only on the current prefix, allowing updates without waiting for completion. We introduce Distillation Without Completion (DWC), which decouples OPD updates from both full vocabularies and full rollouts to improve token training efficiency without degrading quality. On the vocabulary side, DWC computes restricted forward KL over a student-sampled candidate subset, eliminating dense output projections for both teacher and student. On the rollout side, DWC submits fixed-length windows early, trims long tails via stochastic boundary stopping, and reuses recomputed prefixes for cheap extra supervision. Across multi-update windows, lagged synchronization with sync-boundary termination avoids cross-version KV-cache rebuilds. On a single H100, DWC raises supervised token throughput by 29.1% over Full OPD (3,634 vs. 2,814 obs/GPU-s), completes math reasoning distillation 1.61x faster (3.32 vs. 5.36 h), and lifts six-benchmark macro-average accuracy from 53.41% to 55.02%. Code is available at https://github.com/dwe-lab/DWC.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Yuyang Zhang, Yuxin Li
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/dwe-lab/DWC](https://github.com/dwe-lab/DWC)
- 阅读深度：metadata
