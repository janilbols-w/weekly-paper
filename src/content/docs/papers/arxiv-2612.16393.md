---
title: "CoRoll: Fast and Memory-Efficient Mixed-Version Rollout for Asynchronous RL Post-Training"
description: "Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](http://arxiv.org/abs/2612.16393v1) · [PDF](https://arxiv.org/pdf/2612.16393v1)

## 一句话摘要

Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning (RL) post-training alternates between generating response trajectories during rollout and updating policy weights from completed trajectories. In asynchronous RL, new policy versions arrive while long-tailed trajectories from older versions are still decoding in shrinking batches. Because LLM serving engines bind each rollout instance to one policy version at a time, new-version requests cannot fill these idle batch slots, forcing existing systems either to interrupt unfinished trajectories and rebuild their KV caches or to isolate versions on separate instances. Yet policy consistency is required per trajectory, not per rollout instance. We present CoRoll, an asynchronous RL system that batches trajectories from multiple policy versions while keeping each on its bound policy. CoRoll builds on the observation that consecutive RL policies in our workloads differ in less than 1% of their BF16 weight bytes. Each instance stores its oldest active policy as a dense anchor and chains sparse BF16 updates across newer versions for exact reconstruction. Stage-aware kernels patch weights in place during prefill and fuse sparse reconstruction into shared-memory decode GEMMs to share anchor-tile reads across versions, while a version-aware scheduler consolidates stragglers and live-migrates KV caches. Across math and coding workloads on 2B--8B models and 8--64 GPUs, CoRoll achieves up to 2.90x and 2.53x higher throughput than Laminar and PSRL, respectively, and reaches partial rollout's peak reward in 24% less wall-clock time without mid-trajectory policy switches.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhiqiang Tan, Sijie Wang, Wenxiang Lin, Shaohuai Shi
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
