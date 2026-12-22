---
title: "VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding"
description: "Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.30433) · [PDF](https://arxiv.org/pdf/2612.30433)

## 一句话摘要

Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context.

## 为什么值得关注

待编辑增强。

## 摘要原文

Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces text and temporal tokens through a shared head; a separately adapted regression variant provides numerical forecasts. Evaluation distinguishes history-only, history-predicted text, and target-derived oracle text. On M4, the regression variant achieves weighted OWA 0.8685 without future text and 0.8485 with PatchTST-predicted L2 context, although gains vary across datasets and the added TOTEM baseline remains stronger overall. The model also leads five held-out synthetic understanding metrics and achieves the lowest context-conditioned RCRPS among the compared CiK methods. Reconstruction, continuous-latent, and text-perturbation studies support the complete temporal-vocabulary framework without isolating RVQ's incremental downstream contribution.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zha Zhongyi, Jiawen Wei, Guangrui Ma, Yanbo Chen, Yuanbo Peng
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
