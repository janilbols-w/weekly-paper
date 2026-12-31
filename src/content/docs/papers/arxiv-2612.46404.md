---
title: "Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models"
description: "Intra-expert channel pruning reduces memory consumption and per-token computation in mixture-of-experts (MoE) language models while preserving the pretrained router and all experts."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.46404) · [PDF](https://arxiv.org/pdf/2612.46404)

## 一句话摘要

Intra-expert channel pruning reduces memory consumption and per-token computation in mixture-of-experts (MoE) language models while preserving the pretrained router and all experts.

## 为什么值得关注

待编辑增强。

## 摘要原文

Intra-expert channel pruning reduces memory consumption and per-token computation in mixture-of-experts (MoE) language models while preserving the pretrained router and all experts. However, existing methods often adopt uniform expert widths or couple capacity allocation with calibration statistics, leaving underexplored how capacity should be distributed under an exact global pruning budget. We propose HARP, a framework that decouples capacity allocation from channel selection to preserve cross-task performance. Its calibration-free Hierarchical Capacity Allocator (HCA) derives layer and expert priorities from pretrained weight concentration and assigns three hardware-aligned width tiers under an exact global budget. HCA accommodates existing channel scorers and supports efficient grouped matrix multiplication on GPUs. Across three MoE models and eight benchmarks, replacing uniform allocation with HCA improves mean retained performance (MRP) by 9.2-15.9 percentage points across three scorers on Qwen3 and Qwen3.6 at 50% pruning. At fixed layer budgets and width distributions, WikiText-2 routing frequency yields lower held-out text KL divergence but trails HARP in mean math and code accuracy by 26.1 points on Qwen3 and 33.9 on Qwen3.6. Optional SP rank anchoring further improves MRP in 46 of 48 calibration settings. On a single NVIDIA H20, HARP saves 27-30 GiB and delivers $1.13$-$1.26\times$ prefill and $1.02$-$1.21\times$ end-to-end speedups across batch sizes 1-16.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinpei Gao
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
