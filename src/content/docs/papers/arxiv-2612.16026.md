---
title: "Stand Alone, Improve Together: Distributed Error-Aware Collaborative Inference for Edge Large Language Models"
description: "Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](http://arxiv.org/abs/2612.16026v1) · [PDF](https://arxiv.org/pdf/2612.16026v1)

## 一句话摘要

Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets. However, aggressive quantization degrades accuracy, and recovering this loss often places extra compensation computation back on the same constrained device. Collaborative inference with external devices offers a promising auxiliary path, but existing methods typically split the critical forward path or keep quantization-error recovery on the constrained device. To address such blocking and overhead limitations, we propose Distributed Error-Aware Collaborative Inference (DEAC), a collaborative inference framework that derives asynchronous auxiliary compensation from quantization errors to recover accuracy. The main device runs the quantized model without waiting, while auxiliary devices compute correction signals for later-layer injection. Concretely, DEAC builds first-order MLP corrections from quantization errors, selects layers with large error impact under auxiliary resource budgets, and learns cross-layer mappings that adapt asynchronous corrections to later injection points. Experiments on low-bit quantized language models show that DEAC reduces perplexity by 33.9% on WikiText-2 and 34.6% on C4, and improves average zero-shot accuracy by 6.49% over raw quantized models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Feiye Ye, Ningning Ding
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
