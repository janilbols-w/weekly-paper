---
title: "AdaMX: Adaptive Heterogeneity-Aware Microscaling for Efficient Low-Bit LLM Inference"
description: "Microscaling (MX) has become the standard for low-bit large language model (LLM) inference, but its 4-bit form MXFP4 loses substantial accuracy because existing MX formats capture only limited forms of quantization heterogeneity, typically fixing either the element format or the precision-recovery scheme across blocks."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2608.03867) · [PDF](https://arxiv.org/pdf/2608.03867)

## 一句话摘要

Microscaling (MX) has become the standard for low-bit large language model (LLM) inference, but its 4-bit form MXFP4 loses substantial accuracy because existing MX formats capture only limited forms of quantization heterogeneity, typically fixing either the element format or the precision-recovery scheme across blocks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Microscaling (MX) has become the standard for low-bit large language model (LLM) inference, but its 4-bit form MXFP4 loses substantial accuracy because existing MX formats capture only limited forms of quantization heterogeneity, typically fixing either the element format or the precision-recovery scheme across blocks. We identify two levels of quantization heterogeneity: 1) across blocks, the best element format and precision-recovery scheme vary; 2) across operands, weights and activations demand different encoding. We introduce AdaMX (Adaptive Microscaling), a heterogeneity-aware format and accelerator that adapts precision recovery per block and specializes its representation for weights and activations, without increasing the equivalent bit width (EBW). The same design supports two block sizes, providing a higher-accuracy operating point and a lower-EBW operating point that reduces storage. To validate AdaMX, we implement a 22nm FD-SOI AI accelerator prototype incorporating the proposed decoder, computing unit, and quantization logic. Compared with an otherwise identical MXFP4-based accelerator using FP4-only multipliers, AdaMX adds 13.9% area per processing element, 3.2% total area including on-chip memory, and about 1% decode and 3% prefill energy. At the lower-EBW point, AdaMX is more accurate than the baseline, while reducing memory footprint and energy consumption. Across LLMs from 3B to 70B and at the same 4.5 EBW, AdaMX reduces the accuracy loss of MXFP4 by 82% on commonsense and 81% on MMLU, and of NVFP4 by 43% and 27%. AdaMX also generalizes to multimodal models: on Gemma-4 12B, it outperforms MXFP4 across all four vision-language benchmarks and retains up to 96% of BF16 accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, microscaling, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junyi Luo, Xinting Jiang, Tai-Hao Wen, Ruichen Qi, Minxing Chu, Hongyi Wu, Gregory Kielian, Ben Laurie, Qirui Zhang, Quan Cheng, Dennis Sylvester, Mehdi Saligane
- 发布：2026-08-04；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
