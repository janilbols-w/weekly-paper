---
title: "Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization"
description: "Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.21533) · [PDF](https://arxiv.org/pdf/2612.21533)

## 一句话摘要

Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training quantization (PTQ) is widely adopted to reduce the memory and inference cost of large language models (LLMs) at low bit widths. Although learned orthogonal rotations preserve low-bit accuracy far better than fixed Hadamard transforms, what these dense transformations actually learn remains poorly understood. Through bidirectional attribution across architectures, bit widths, and methods, we find that a global rotation acts primarily on a single nearly input-invariant position, the attention sink, effectively selecting static discrete codes. Moreover, keeping this sink in full precision is suboptimal, because learned low-bit codes broadcast a reusable key-value shift through attention to offset downstream quantization drift. Based on this insight, we propose SinkRound, which retains a training-free Hadamard rotation and learns static per-channel rounding offsets for the sink token by minimizing output KL divergence. SinkRound keeps all quantized values on the standard integer grid without additional decode-time operations and reduces calibration compute by over an order of magnitude compared to end-to-end learned rotations. Across eight LLMs from four families, SinkRound outperforms learned-rotation baselines on most 3-bit (W3A3KV3) benchmarks, maintains strong 4-bit accuracy, and combines with smooth-scaling transforms for further gains.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yongkang Yang, Yi Liu, Yangrong Hu, Peijie Dong, Angqing Jiang, Zhiyuan Fan, Zhao Zhang, Hong Zhang
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
