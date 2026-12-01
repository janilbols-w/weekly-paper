---
title: "RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures"
description: "Extreme low-bit post-training quantization is key to serving large-scale mixture-of-experts (MoE) language models, yet reasoning models quantized to around two bits often collapse on long-horizon reasoning tasks."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.37751) · [PDF](https://arxiv.org/pdf/2611.37751)

## 一句话摘要

Extreme low-bit post-training quantization is key to serving large-scale mixture-of-experts (MoE) language models, yet reasoning models quantized to around two bits often collapse on long-horizon reasoning tasks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Extreme low-bit post-training quantization is key to serving large-scale mixture-of-experts (MoE) language models, yet reasoning models quantized to around two bits often collapse on long-horizon reasoning tasks. We show that a major source of this collapse is not a loss of knowledge but a failure to stop reasoning. When a near-2-bit reasoning model emits the end-of-thinking token (\texttt{}), it almost always completes its answer, and for most methods the accuracy of such responses stays close to full precision; a large share of the remaining errors (up to 47\% for GPTQ) come from reasoning traces that never close. We trace this termination decision to a small subset of routed experts (approximately 2\% of all routed experts) that are consistently selected at the end-of-thinking position but are largely overlooked by standard sensitivity metrics. Building on this finding, we propose RTAQ (Reasoning-Termination-Aware Quantization), a weight-only quantization pipeline with three stages: (1) constructing a bank of activation-weighted, DP-optimal scalar codebooks for every expert and bit-width; (2) performing termination-aware bit allocation, which fixes termination experts at higher precision within the bit budget and assigns the remaining bits through knapsack optimization; and (3) applying grid-preserving recalibration, which reassigns codes using GPTQ-style error compensation and rescales expert outputs in under one second per expert. At an average bit-width of 2.0 for routed experts, RTAQ preserves over 94\textasciitilde 98\% of the full-precision performance on long-reasoning benchmarks such as AIME. On a single GPU, \ouralg{} also shrinks routed-expert memory by 6.3$\times$ and roughly doubles decoding throughput over BF16.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Minjae Choi, Seung-gyeom Kim, Sukmin Yun, Insu Han
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
