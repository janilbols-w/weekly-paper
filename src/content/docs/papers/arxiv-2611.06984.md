---
title: "AdaFloor: Adaptive Floor Planning and Rank-Time Reuse for Long-Tail MoE RL Rollouts"
description: "Reinforcement learning post-training improves the capabilities of large language models, but generating training responses (rollouts) is a major computational bottleneck."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.06984) · [PDF](https://arxiv.org/pdf/2611.06984)

## 一句话摘要

Reinforcement learning post-training improves the capabilities of large language models, but generating training responses (rollouts) is a major computational bottleneck.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning post-training improves the capabilities of large language models, but generating training responses (rollouts) is a major computational bottleneck. In synchronous rollouts for mixture-of-experts models, a few long responses can keep an entire expert-parallel group occupied. Because experts are distributed across accelerators, devices that finish their local rollouts must continue serving expert requests from devices that are still generating. In our measurements, this interval accounts for approximately one-third of total allocated accelerator time during rollouts. We present AdaFloor, a system that shortens these intervals and releases accelerators early during synchronous rollouts. AdaFloor combines an offline planner with a graph-enabled runtime executor. The planner uses historical rollout lengths to form batches and set output-length limits. It coordinates prompt placement so enough accelerators finish early to leave the group together, while selecting group sizes that fit device memory. The executor monitors completion, releases finished accelerators for other tasks while preserving expert availability and communication correctness, and returns them to the group before policy updates. Compared with the verl baseline, AdaFloor improves rank-time resource efficiency by approximately 65.40% and rollout throughput by 52.74%, with little observed variation in rollout reward. By making reinforcement learning post-training more efficient, AdaFloor supports faster development and improvement of large language models and artificial intelligence agents.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jia Wei, Ziyi Qiu, Yi Xu, Xuehai Qian
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
