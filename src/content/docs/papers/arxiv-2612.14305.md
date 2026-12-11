---
title: "Price, Don't Erase: An Amplitude Budget That Generalizes Per-Token Normalization"
description: "Standard transformers normalize each token independently at the block input, discarding amplitude information by projecting tokens onto a fixed-radius hypersphere."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.14305) · [PDF](https://arxiv.org/pdf/2612.14305)

## 一句话摘要

Standard transformers normalize each token independently at the block input, discarding amplitude information by projecting tokens onto a fixed-radius hypersphere.

## 为什么值得关注

待编辑增强。

## 摘要原文

Standard transformers normalize each token independently at the block input, discarding amplitude information by projecting tokens onto a fixed-radius hypersphere. We demonstrate that this de facto industry standard is a degenerate, silently expensive corner of a broader design space. Erasing amplitude at the read leaves it unpriced by the training loss, so the optimizer parks an unbounded activation outlier at a structural fixed point of causal attention. Our survey of public checkpoints up to 32B parameters finds these outliers in every model that leaves the residual write unnormalized, while every model that constrains it stays below that range. They are precisely what causes naive low-bit quantization to collapse. Crucially, we show the pathology is separable from attention's functional requirements: quantization failure is driven by the outlier's extreme amplitude, not by the attention its position receives. To address this, we price amplitude rather than discarding it. We introduce a one-parameter amplitude budget that generalizes per-token normalization, recovering standard normalization as its zero-amplitude limit; its interior is a parameter-free, strictly causal normalizer that suppresses outlier formation. Consequently, models trained with our budget survive naive per-tensor INT8 quantization on real integer kernels, up to 0.78B parameters, where standard baselines collapse, while holding the residual stream at several times the baseline's effective rank. Our approach keeps the attention the sink receives, adds no parameters and negligible compute, and modestly improves pre-training loss.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Meiying Xue, Bing Zhou
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/cellopus/anchor-norm](https://github.com/cellopus/anchor-norm)
- 阅读深度：metadata
