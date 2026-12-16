---
title: "DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving"
description: "Long-context LLM serving is increasingly constrained by the memory capacity and bandwidth required to store and stream the KV cache."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.22714) · [PDF](https://arxiv.org/pdf/2612.22714)

## 一句话摘要

Long-context LLM serving is increasingly constrained by the memory capacity and bandwidth required to store and stream the KV cache.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM serving is increasingly constrained by the memory capacity and bandwidth required to store and stream the KV cache. Existing low-bit KV-cache methods often apply rotations to keys or allocate precision heuristically for each key dimension, although key errors affect attention scores through the distribution of incoming queries and RoPE couples key dimensions in fixed two-dimensional pairs. We present DEFECT, a query-calibrated mixed-precision KV-cache compression system for efficient long-context LLM serving. DEFECT uses each pre-RoPE coordinate pair as the common unit for codebook learning, precision allocation, storage layout, and fused decoding. During offline calibration, it learns candidate two-dimensional codebooks for every RoPE pair and weights their reconstruction errors by query energy. A global allocation solver then assigns mixed precision across all heads under a configurable target key-cache budget. At runtime, DEFECT stores pair-major label bands and reconstructs keys inside a fused Triton attention decoder. At 2.13 bits per element (BPE) for the KV cache, DEFECT remains competitive with compressed baselines operating at 2.41--4.61 BPE on retrieval and reasoning tasks while reducing measured KV-cache storage by $7.33\times$ relative to the BF16 cache. On a single NVIDIA A800, end-to-end measurements show up to $1.59\times$ speedup at large batch sizes, while DEFECT supports longer contexts within the same memory budget. Overall, DEFECT offers a favorable rate--quality frontier for KV cache quantization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hongyu Su, Kun Quan, Shuai Zhang, Zuchao Li, Haojun Ai, Baoyuan Qi
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
