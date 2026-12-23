---
title: "Exploiting Token-Expert Affinity for Efficient Distributed DLM-MoE Inference"
description: "Diffusion language models (DLMs) have emerged as a promising alternative to auto-regressive models with block-wise parallel decoding."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.34507) · [PDF](https://arxiv.org/pdf/2612.34507)

## 一句话摘要

Diffusion language models (DLMs) have emerged as a promising alternative to auto-regressive models with block-wise parallel decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion language models (DLMs) have emerged as a promising alternative to auto-regressive models with block-wise parallel decoding. However, as DLMs adopt Mixture-of-Experts (MoE) architectures to scale model capacity, the combination of parallel decoding and token-wise routing causes expert explosion: tokens processed concurrently activate a large fraction of the expert pool, incurring substantial computation and cross-device communication under distributed deployment. Existing methods mostly adopt an expert-centric perspective, which regulates only expert activation, thereby overlooking the underlying token-expert coherence including token-wise routing distribution and expert co-activation patterns, which provides important locality exploitation opportunities. We instead formulate DLM-MoE inference from a joint token-expert perspective, characterizing token-expert affinity that captures both token groups with correlated expert activation and experts repeatedly co-activated by overlapping token groups. Subsequently, we develop an affinity-aware distributed inference framework that coordinates expert placement, token assignment, and runtime adaptation. Experiments on typical benchmarks demonstrate that our method achieves up to $1.36\times$ speedup with little accuracy degradation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: moe inference
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinhao Sun, Maoliang Li, Huadong Zhang, Zihao Zheng, Jiayu Chen, Xiang Chen
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
