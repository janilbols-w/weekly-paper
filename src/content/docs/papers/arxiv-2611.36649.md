---
title: "EviCastKV: Query-Conditioned Multimodal KV Cache Compression"
description: "Multimodal large language models produce large key--value (KV) caches, making compression a joint problem of evidence retention, physical allocation, and execution cost."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.36649) · [PDF](https://arxiv.org/pdf/2611.36649)

## 一句话摘要

Multimodal large language models produce large key--value (KV) caches, making compression a joint problem of evidence retention, physical allocation, and execution cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multimodal large language models produce large key--value (KV) caches, making compression a joint problem of evidence retention, physical allocation, and execution cost. We present EviCastKV, a training-free approach to query-conditioned cache construction with exact-retention and shared-source configurations. Exact retention combines prompt-conditioned demand, value-sensitive inter-modal coverage, and routed planning. A shared capacity transaction packs selected original K/V entries under an initial physical-byte budget while preserving positions. Across two LLaVA checkpoints, matched-capacity experiments show that EviCastKV improves COCO CIDEr from 107.84 to 111.48 over a local VL-Cache implementation at 40 MiB, with 19.65% lower mean request time. On MileBench at 16 MiB, it improves ROUGE-L by 2.21 points and Accuracy by 18.75 percentage points over a local LOOK-M implementation, with 38.6% lower request time. Prompt Top-K remains competitive in quality. EviCastKV's shared-source configuration quantizes a common projection input, protects selected entries exactly, and reconstructs layer-local operands. On 256 inspected COCO images, it uses 41.14/73.22 MiB initial/final decode-owned storage and scores 119.77 CIDEr. Together, these configurations characterize complementary quality--latency and storage trade-offs in query-conditioned multimodal cache construction.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Arup Kumar Sarker, Mills Staylor, Aymen Alsaadi, Gregor von Laszewski, Yue Cheng, Shantenu Jha, Geoffrey Fox
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
