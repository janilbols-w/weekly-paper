---
title: "Initialisation Determines the Basin: Efficient Codebook Optimisation for Extreme LLM Quantization"
description: "Additive quantization enables extreme LLM compression while preserving lookup-table inference with free-form codebooks."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2604.08118) · [PDF](https://arxiv.org/pdf/2604.08118)

## 一句话摘要

Additive quantization enables extreme LLM compression while preserving lookup-table inference with free-form codebooks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Additive quantization enables extreme LLM compression while preserving lookup-table inference with free-form codebooks. At 2 bits per weight, however, greedy sequential initialisation can cause large quality losses that wider assignment search and PV-tuning do not fully erase. We show that this failure reflects an interaction between representational pressure and sequential codebook coupling. We use $\rho=N/K^M$ as a structural pressure measure and propose OA-EM, a hard generalised-EM initialisation procedure using Hessian-weighted Mahalanobis distance to minimise output-aware reconstruction error. Across four models from 3B to 14B parameters, OA-EM consistently lowers matched post-PV perplexity. Controlled experiments at a fixed bitrate show that $\rho$ alone does not explain sensitivity to initialisation; the number and size of the additive codebooks also matter. A Euclidean-EM ablation and curvature diagnostics show that the gain is not explained by EM refinement alone: OA-EM reduces error in high-curvature directions. On Llama 3.2 3B, OA-EM also improves the measured quality-compute trade-off. Overall, the final quantized solution remains persistently dependent on initial codebook geometry. Code: https://github.com/kenno94-IK/aqlm-oaem

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Ian W. Kennedy, Nafise Sadat Moosavi
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/kenno94-IK/aqlm-oaem](https://github.com/kenno94-IK/aqlm-oaem)
- 阅读深度：metadata
