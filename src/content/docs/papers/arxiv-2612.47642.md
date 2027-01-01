---
title: "NeoNTT: Unifying Spatial and NTT-Based Convolution for Quantized CNNs"
description: "Spatial convolution generally suits pointwise and depthwise layers, while transforms can reduce multiplications in dense multichannel layers."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.47642) · [PDF](https://arxiv.org/pdf/2612.47642)

## 一句话摘要

Spatial convolution generally suits pointwise and depthwise layers, while transforms can reduce multiplications in dense multichannel layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Spatial convolution generally suits pointwise and depthwise layers, while transforms can reduce multiplications in dense multichannel layers. Many convolutional neural networks (CNNs) mix these layers, so separate engines leave one multiplier array idle during layer-by-layer execution. We share a multiplier array across both domains in quantized CNNs. A single-modulus number-theoretic transform (NTT) avoids rounding errors, but distinct sums can share a residue. Transform size, twiddle factors, and multiplier widths guide modulus selection. A dot-product bound and the inverse NTT residue give a sufficient condition for exact recovery. When static analysis is inconclusive, hardware checks the range and recomputes the layer spatially if the check fails. Our programmable accelerator NeoNTT aligns product packing with operand splitting for modular multiplication to share multipliers and cascaded accumulators. Each digital signal processing (DSP) slice has one multiplier. A four-slice processing element performs eight 8-bit integer (INT8) or two 25-bit modular multiply-accumulates per cycle. An extension (EXT) interface supports custom operators. Butterfly pruning, narrower bit widths, and hardware reuse preserve the online filter generator's steady-state throughput without DSPs. In standalone synthesis, it uses 69.27% fewer lookup tables than a direct design. NeoNTT uses 399 DSPs at 190 MHz on a Xilinx XC7Z100. One bitstream supports 17 configurations of 15 CNNs. Across eight configurations, hybrid execution achieves a $1.29\times$ geometric mean speedup over all-spatial execution. End-to-end throughput reaches 212.61 and 258.55 billion direct-equivalent operations per second (GOPS) on VGG-16 and OpenPose, respectively, exceeding the array's theoretical spatial peak of 194.56 GOPS by 9.3% and 32.9%. Board readbacks match the spatial INT8 reference byte-for-byte.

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

- taxonomy keywords: int8, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xi Chen, Yishuo Meng, Jianfei Wang, Chen Yang
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
