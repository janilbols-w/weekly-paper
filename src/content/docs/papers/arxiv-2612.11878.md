---
title: "PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks"
description: "Large language models are often bottlenecked by memory bandwidth and storage, motivating ultra-low-bit parameter compression."
---

**评分：52/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.11878) · [PDF](https://arxiv.org/pdf/2612.11878)

## 一句话摘要

Large language models are often bottlenecked by memory bandwidth and storage, motivating ultra-low-bit parameter compression.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models are often bottlenecked by memory bandwidth and storage, motivating ultra-low-bit parameter compression. Existing vector quantization (VQ) methods rely on explicit codebooks or complex structured decoding, making high-dimensional VQ costly. We show that increasing vector dimension consistently improves reconstruction quality and prove that random codebooks in $2d$ dimensions outperform any structured codebook in $d$ dimensions at the same bitrate. We introduce PRQ, which represents vectors as compact pseudo-random seeds and decodes them directly into FP4 values through lightweight deterministic generation. PRQ enables large, implicit high-dimensional codebooks without codebook storage, with efficient on-the-fly decoding for FP4 tensor-core inference. Across the Qwen3.8, Gemma-4, DeepSeek-V4, and Nemotron-3.5 families, PRQ achieves competitive accuracy with prior VQ methods on reasoning and agentic benchmarks. With finetuning, 16-dimensional PRQ achieves Pareto-optimal accuracy-compression trade-offs at 1 bit per parameter, extending beyond the commonly assumed 2-bit limit. On DGX Spark, PRQ achieves up to 3.7x GEMM speedup and up to 38% higher end-to-end generation throughput over NVFP4.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Marina Neseem, Ganesh Ajjanagadde, Sweta Priyadarshi, Vikram Suresh, Rangharajan Venkatesan, Ben Keller, Aniket Shivam, Pradeep Ramani, Andrii Skliar, Luke Alonso, Tijmen Blankevoort, Brucek Khailany
- 发布：2026-12-07；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
