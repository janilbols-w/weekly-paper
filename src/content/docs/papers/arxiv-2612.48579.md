---
title: "MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference"
description: "Hybrid language models reduce KV cache growth through recurrent layers, yet per-request recurrent states can dominate GPU memory in large-batch serving."
---

**评分：50/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.48579) · [PDF](https://arxiv.org/pdf/2612.48579)

## 一句话摘要

Hybrid language models reduce KV cache growth through recurrent layers, yet per-request recurrent states can dominate GPU memory in large-batch serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models reduce KV cache growth through recurrent layers, yet per-request recurrent states can dominate GPU memory in large-batch serving. State quantization reduces storage but can discard small updates through repeated rounding. We observe that recurrent state energy concentrates in a few singular directions that evolve during decoding, and that singular values alone do not fully capture their importance for future outputs. We propose MambaMolt, which exploits scalar decay and rank-one writes to update low-rank factors through incremental SVD without dense reconstruction. Readout-Weighted Truncation (RWT) incorporates future readout importance when enabled by model-level calibration, while Head-Wise Rank Calibration (HRC) allocates ranks according to head sensitivity. We combine numerical stabilization with mixed-precision factor storage and implement readout-first kernel fusion to reduce decoding overhead. With HRC at mean rank 4 for Mamba-2 hybrids and 8 for Qwen3.5, MambaMolt requires 1.3-2.0 effective bits per state element across four hybrids. On three hybrids, 64K retrieval and four-task average reasoning accuracy remain within 0.25 and 2.0 percentage points of FP32-state Dense, respectively. At mean rank 4, MambaMolt achieves up to 1.62x matched-batch decoding speedup on Nemotron Nano 9B v2 and 2.59x peak throughput on Nemotron 3 Super 120B (efficiency only), both over FP16-state Dense. Code: https://github.com/artvill040807-ux/MambaMolt_Code

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 16 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Woojin Hyun, Yongwoo Lee, Sangjin Kim
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/artvill040807-ux/MambaMolt_Code](https://github.com/artvill040807-ux/MambaMolt_Code)
- 阅读深度：metadata
