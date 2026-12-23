---
title: "SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee"
description: "Video diffusion transformers spend a large share of their inference compute on self-attention."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.33740) · [PDF](https://arxiv.org/pdf/2612.33740)

## 一句话摘要

Video diffusion transformers spend a large share of their inference compute on self-attention.

## 为什么值得关注

待编辑增强。

## 摘要原文

Video diffusion transformers spend a large share of their inference compute on self-attention. Training-free block-sparse attention cuts this cost by computing only a few key blocks for each block of queries (a row). We show that the methods that reach high sparsity share a knee, that is, an abrupt failure mode. The fidelity of generated videos degrades slowly up to about 94% sparsity and then deteriorates sharply. We trace the knee to two causes: rows that are left with almost no exactly computed key blocks, and blocks that are skipped and dropped instead of being approximated. We find that while calibrated and adaptive budgets do not fix this knee, a uniform per-row budget with approximated skipped blocks removes the knee. With this motivation, we introduce SPADE, which approximates each skipped block with a query-anchored summary. The summaries also improve other block selections that give every row a minimum budget. As the sparsity at which a video breaks varies from prompt to prompt, SPADE also optionally certifies each attention call from exact attention on a few sampled queries and raises the budget of calls that fail the check. On VBench prompts and at 12 sparsity levels from 80% to 99%, SPADE lowers LPIPS by up to 71% relative to the baselines and by up to 19% relative to the uniform budget. At 97% sparsity, SPADE breaks no video, while 69-79% of the baseline videos are broken (LPIPS above 0.5). Further, we provide a CUDA kernel that computes a SPADE attention call up to 27x faster than dense attention and up to 2.1x faster than a baseline's reference kernel at equal sparsity.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman, Hongjie Chen, Fan Du, Joshua Kimball, Alexey Tumanov
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
