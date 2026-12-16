---
title: "Page Parcels: Reducing Memory Storage and Traffic Requirements for Lossless LLM Inference"
description: "Large language model (LLM) inference places high demands on memory capacity and bandwidth through model weights and the key-value (KV) cache."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.21497) · [PDF](https://arxiv.org/pdf/2612.21497)

## 一句话摘要

Large language model (LLM) inference places high demands on memory capacity and bandwidth through model weights and the key-value (KV) cache.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) inference places high demands on memory capacity and bandwidth through model weights and the key-value (KV) cache. We present Page Parcels, a memory-system organization that stores these data in a compact, bit-exact form and reconstructs native FP8 or BF16 values before computation. A fixed-width exponent code, an outlier stream, and unchanged sign and mantissa fields provide the evaluated lossless codec. The architectural contribution is the organization around that codec: independently decodable, variable-size chunks; chunk-vector indexing; packing of parcels across physical-frame boundaries; and shared metadata for offline-recoded weights and dynamically generated KV entries. Where Linearly Compressed Pages uses fixed-size compressed cache-line slots, Page Parcels uses independently decodable chunks of variable physical length and packs their parcels across frame boundaries. The design targets read-only weights and write-once KV chunks and requires operating-system and allocation support while retaining native inference arithmetic and kernels. Across four LLMs, checkpoint and captured-KV analysis yields net footprints of 70.9-71.2% of native size for BF16 configurations and 84.4-88.2% for mixed-precision configurations with FP8 weights and BF16 KV data. Two-layer DRAM replay reports 24.7-28.7% lower BF16 traffic. Native-A100-calibrated roofline models project 1.26-1.40$\times$ decode speedup for three models, conditional on sufficient decoder throughput. These projections establish potential under the modeled conditions; they are not measurements of an integrated Page Parcels system.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Maxwell Michalec, Swamit Tannu, Gurindar S. Sohi
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
