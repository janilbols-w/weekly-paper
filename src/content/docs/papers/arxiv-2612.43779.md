---
title: "TurboDecode: Ultra-Wide Speculative Decoding for Hybrid Recurrent Language Models"
description: "Wide speculative verification (K >> 1) is straightforward on KV-cache Transformers, where rollback decrements a length pointer, but breaks on hybrid matrix-state decoders such as Gated DeltaNet (GDN), where naive state-history storage requires O(Kd^2) memory and exceeds single-GPU HBM above K=1,000."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.43779) · [PDF](https://arxiv.org/pdf/2612.43779)

## 一句话摘要

Wide speculative verification (K >> 1) is straightforward on KV-cache Transformers, where rollback decrements a length pointer, but breaks on hybrid matrix-state decoders such as Gated DeltaNet (GDN), where naive state-history storage requires O(Kd^2) memory and exceeds single-GPU HBM above K=1,000.

## 为什么值得关注

待编辑增强。

## 摘要原文

Wide speculative verification (K >> 1) is straightforward on KV-cache Transformers, where rollback decrements a length pointer, but breaks on hybrid matrix-state decoders such as Gated DeltaNet (GDN), where naive state-history storage requires O(Kd^2) memory and exceeds single-GPU HBM above K=1,000. We establish a general rollback principle for rank-r affine matrix-state recurrences: caching the O(rd) post-projection update factors already computed during forward verification decouples every matrix entry on commit with zero cross-element reductions (CompactGDN, 5.75x faster commit than SGLang's ReplaySSM on GDN). For ultra-wide widths (K 1,000 verification feasible on hybrid recurrent decoders for the first time; a secondary drafting study compares intra-step Q-FORK splicing against inter-step switching across drafter widths. On one NVIDIA B200 in high-reuse coding regimes (>= 40% output overlap), TurboDecode reaches 10,323 tok/s mean decode on 300-issue SWE-bench Lite (29.9x vs. K=1) on Qwen3.6-35B-A3B and 15,039 tok/s mean end-to-end throughput (48.8x) on Qwen4-35B-A3B, with unit-test parity verified on Qwen3.6 (n=122) and CanItEdit (n=105), 93.0% AST-identity on Qwen4 SWE-Lite, and exact non-greedy rejection sampling (12,808 tok/s E2E at T=0.6, 13,916 tok/s at T=0.8). Code, kernels, and evaluation harnesses are released alongside this report.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jesse Clark, Li Wan, Wentao Lu
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
