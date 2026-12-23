---
title: "Unlocking Prefix Sharing in Time Series Foundation Models"
description: "Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.34053) · [PDF](https://arxiv.org/pdf/2612.34053)

## 一句话摘要

Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast.

## 为什么值得关注

待编辑增强。

## 摘要原文

Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast. Language models avoid this by reusing the key-value (KV) cache of a shared prompt, but such reuse is exact only if the representation of the history does not depend on what differs between forecasts. By tracing this dependency across 14 TSFMs, we find that causal attention is neither necessary nor sufficient for sharing the full history. Sampling generally permits sharing with fixed normalization, whereas future covariates break it wherever the history attends to them. For these models, we mask that attention and let each scenario recompute a short window of recent history, optionally fine-tuning under the mask with the original model as a teacher. Our attention kernel FlashBranch then reads the shared history and each forecast's own tokens in one fused pass. Speedups over independent execution reach $2.9\times$ for sampling with Chronos-T5 and $23\times$ for scenario-based forecasting with TimesFM 3.0. Without fine-tuning, Timestral matches full-attention accuracy within 0.7% on 14 long-history tasks at $4.5$--$10.2\times$ the speed. During training, sharing adds scenarios per history at comparable cost, reducing Chronos-3's simulated counterfactual effect error by 13-15% at equal histories per update. Our framework enables efficient prefix sharing across diverse TSFMs. Code is available at https://github.com/VinciZhu/FlashBranch.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yunqin Zhu, Feng Qiu, Yao Xie
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/VinciZhu/FlashBranch](https://github.com/VinciZhu/FlashBranch)
- 阅读深度：metadata
