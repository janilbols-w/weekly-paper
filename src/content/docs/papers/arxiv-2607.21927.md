---
title: "RIS-Kernel: A Model-Agnostic Architecture for Long-Context LLM Inference via Sparse Attention"
description: "Full self-attention in large language models scales as O(N^2), limiting 65,536-token document analysis to costly GPU clusters."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2607.21927) · [PDF](https://arxiv.org/pdf/2607.21927)

## 一句话摘要

Full self-attention in large language models scales as O(N^2), limiting 65,536-token document analysis to costly GPU clusters.

## 为什么值得关注

待编辑增强。

## 摘要原文

Full self-attention in large language models scales as O(N^2), limiting 65,536-token document analysis to costly GPU clusters. Reduced Interaction Sampling (RIS) addresses this constraint as a model-agnostic inference engine that prunes up to 99% of pairwise interactions (1% density) without modifying weights. While graph-theoretic RIS formulations establish an asymptotic O(N log N) bound under logarithmic edge budgets, we evaluate a fixed-density sampling regime on unaccelerated CPU servers. On Qwen2-1.5B-Instruct at 32,768 tokens (where native dense attention reaches 71.88%), RIS-Stochastic at 1% density and 70 seeds achieves 75.00% accuracy, while 5% density at 10 seeds matches the 71.88% baseline. This suggests stochastic sparsification acts as an attention regularizer, filtering sequence-level distractors while keeping factual anchors. A matched-budget ablation with a single static random mask (N=1, d=0.50) drops to 53.12%, showing that multi-seed topological diversity, not raw edge density, drives contextual recovery. Under tighter budgets, RIS-Structural reaches 65.62% at 1% density with 10 seeds (50.0% gap recovery over the 59.38% zero-context floor) and 68.75% (75.0% recovery) with 30 seeds, matching 2% density at 10 seeds. At 65,536 tokens, where dense attention triggers out-of-memory faults, RIS achieves gains of up to 14.06 percentage points over the 51.56% zero-context floor (McNemar p = 0.078 < 0.10). All evaluations run on commodity CPU servers (16-128 GB RAM) without GPU acceleration.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Anderson R. Santos
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
