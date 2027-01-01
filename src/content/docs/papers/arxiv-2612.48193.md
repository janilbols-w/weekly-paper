---
title: "Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs"
description: "Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.48193) · [PDF](https://arxiv.org/pdf/2612.48193)

## 一句话摘要

Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost. Visual token compression reduces this cost, but aggressive pruning can discard fine details and merging can blur spatial distinctions. In parallel masked diffusion, one full-resolution step predicts logits for all answer positions simultaneously. Exploiting this property, we keep Step~1 uncompressed, formulate compressed decoding as residual logit estimation, and propose Residual Visual Compression (ReVC), a training-free framework built on \emph{dual-space decoupling} between token-space compression and logit-space recovery. ReVC measures the Step~1 logit residual via one compressed reference forward and reuses it across steps while compressed tokens track contextual updates. Theoretically, at shared states, residual reuse cancels reference bias to isolate visual--context interaction drift, which governs KL divergence and competitor margins. Across four dVLMs and nine benchmarks, ReVC improves accuracy by $17.7\%$ relative to RedVTP at $90\%$ nominal compression, retaining $97.5\%$ of full-resolution accuracy at $2.71\times$ speedup. On long-sequence generation, ReVC reaches the lowest hallucination and highest recall among compared compressors with $94.5\%$ final-answer retention at $1.96\times$--$2.02\times$ speedup.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xiang Xia, Donglai Li, Cheng Yan, Wuyang Zhang
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
