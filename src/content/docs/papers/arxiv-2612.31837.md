---
title: "Lower Bounds on Layerwise Calibration Error in Post-Training Neural-Network Weight Quantization"
description: "Post-training quantization (PTQ) reduces the memory and computational costs of pretrained neural networks by representing their weights at low precision."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.31837) · [PDF](https://arxiv.org/pdf/2612.31837)

## 一句话摘要

Post-training quantization (PTQ) reduces the memory and computational costs of pretrained neural networks by representing their weights at low precision.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training quantization (PTQ) reduces the memory and computational costs of pretrained neural networks by representing their weights at low precision. Numerous PTQ methods have been developed, often involving auxiliary variables, or additional parameters, determining quantization scales with various structures, as well as low-rank corrections. These auxiliary variables induce approximation classes of functions from which a PTQ algorithm selects. While theoretical analyses have established upper bounds on the calibration error for some of the associated PTQ methods, the optimality of such guarantees cannot be quantified without accompanying lower bounds. Indeed, without lower bounds, it is also difficult to compare the approximation power associated with different approximation classes. Thus, having such lower bounds would help design engineers assess the tradeoffs associated with including auxiliary variables. In this paper, we consider group scaling with per-channel scaling as a special case, low-rank scaling, additive low-rank corrections, and combinations of different scaling choices with additive correction. Our lower bounds make explicit the dependence on quantization bit-width, the number and structure of the additional parameters, and the geometry of the calibration data.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: low precision, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Rayan Saab, Haoyu Zhang, Shihao Zhang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
