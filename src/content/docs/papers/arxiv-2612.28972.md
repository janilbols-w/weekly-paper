---
title: "Cov-EPLB: Covariance-Aware Expert Parallel Load Balancing"
description: "Although expert parallelism (EP) scales sparse Mixture-of-Experts (MoE) LLMs across GPUs, it remains bottlenecked by instantaneous straggler GPUs."
---

**评分：42/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2612.28972) · [PDF](https://arxiv.org/pdf/2612.28972)

## 一句话摘要

Although expert parallelism (EP) scales sparse Mixture-of-Experts (MoE) LLMs across GPUs, it remains bottlenecked by instantaneous straggler GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Although expert parallelism (EP) scales sparse Mixture-of-Experts (MoE) LLMs across GPUs, it remains bottlenecked by instantaneous straggler GPUs. Existing methods balance only the long-term average per-GPU load, mitigating first-order mean skew while overlooking second-order fluctuations. In this study, we first decompose cross-GPU load variance on real serving traces, observing that a large portion of the total imbalance stems from second-order step-to-step fluctuation, i.e., co-activated experts on the same GPU fire together to create a straggler in one step, yet stay idle in another. To fill this gap, we propose the Covariance-Aware Expert Parallel Load Balancing strategy (Cov-EPLB), which directly minimizes total cross-GPU variance through three composable components. First, during model loading, Cov-EPLB predicts expert correlations from checkpoint router weights via the shared cross-layer routing subspace and spreads co-activated experts across GPUs. Second, Cov-EPLB performs online expert swapping without extra memory, tracking co-activation cost and exchanging expert pairs across GPUs when the variance reduction exceeds a statistical noise threshold. Third, when redundant slots are available, Cov-EPLB mitigates single-expert surges via tile-aware in-step dynamic routing and co-activation-aware redundant placement. On 8 NVIDIA B200 GPUs, Cov-EPLB achieves near-oracle performance. This paper presents the full technical report accompanying the vLLM blog post.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: load balancing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziqi Yin, Bowen Wang, Jiachen Shi, Bin Cui
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
