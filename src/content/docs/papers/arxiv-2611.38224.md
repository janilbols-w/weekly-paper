---
title: "Multiplier-less Neural Network Inference for Low-Power Embedded LSTMs"
description: "Constrained-Hamming Quantization is a fixed-point quantization framework designed to reduce energy consumption in power-constrained edge devices, particularly for neural networks dominated by multiply-accumulate operations."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.38224) · [PDF](https://arxiv.org/pdf/2611.38224)

## 一句话摘要

Constrained-Hamming Quantization is a fixed-point quantization framework designed to reduce energy consumption in power-constrained edge devices, particularly for neural networks dominated by multiply-accumulate operations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Constrained-Hamming Quantization is a fixed-point quantization framework designed to reduce energy consumption in power-constrained edge devices, particularly for neural networks dominated by multiply-accumulate operations. Constrained-Hamming Quantization bounds the number of active bits within the fixed-point representation of neural network weights to a predefined maximum, while retaining the original word width and fixed-point scaling, preserving numerical granularity near zero and preventing small-magnitude coefficients from collapsing to zero. This active-bit bound enables a positional encoding strategy in which the locations of the active bits are stored explicitly. To exploit the resulting representation efficiently in hardware, this work introduces a dedicated arithmetic architecture that replaces conventional multipliers with a shift-and-add arithmetic structure, lowering switching activity and dynamic power dissipation. To facilitate deployment, we also introduce an automated RTL design flow that trains, quantizes, and maps Constrained-Hamming Quantization models directly onto FPGAs. While the methodology is applicable across diverse network architectures, the proposed approach is evaluated on embedded LSTM models through both hardware-level and system-level experiments, including comparisons against a conventional hardware implementation and a representative mobile edge device. Experimental results show that the proposed arithmetic architecture achieves a 25% energy reduction compared with the baseline hardware implementation, maintaining this efficiency advantage across varying model complexities while ensuring the quantization error satisfies the target requirements.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：F\'elix Tena, Oscar Garnica, Juan Lanchares, J. Ignacio Hidalgo
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
