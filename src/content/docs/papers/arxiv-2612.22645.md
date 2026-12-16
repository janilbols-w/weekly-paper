---
title: "Selective Partial Sum Reuse for Bit-Sliced Matrix Multiplication"
description: "Bit-slicing for GEMM computation has become a widely adopted technique for accelerating quantized DNNs, replacing costly integer multiplications with lightweight shift-and-add operations and naturally exposing bit-level sparsity."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.22645) · [PDF](https://arxiv.org/pdf/2612.22645)

## 一句话摘要

Bit-slicing for GEMM computation has become a widely adopted technique for accelerating quantized DNNs, replacing costly integer multiplications with lightweight shift-and-add operations and naturally exposing bit-level sparsity.

## 为什么值得关注

待编辑增强。

## 摘要原文

Bit-slicing for GEMM computation has become a widely adopted technique for accelerating quantized DNNs, replacing costly integer multiplications with lightweight shift-and-add operations and naturally exposing bit-level sparsity. However, bit-level sparsity alone typically eliminates only about half of the additions. Although prior studies have attempted to go beyond this limit through comprehensive reuse of partial sums across all exposed bit-vector patterns, this approach requires costly routing or exponentially growing lookup tables, limiting scalability under practical hardware budgets. To overcome this limitation, we shift from comprehensive reuse to selective reuse, which retains only a compact set of high-contribution recurring patterns, termed hot patterns. We realize this principle through an algorithm-architecture co-design framework consisting of Hot Pattern Encoding (HPE) and Hot Pattern Precompute Caching (HPPC). HPE constructs a budgeted set of hot patterns while accounting for pattern overlap and encodes their dependency-ordered definitions and reuse locations. HPPC consumes this representation to materialize and cache the selected pattern sums on chip and reuse them through lightweight direct lookups on a shared datapath. By decoupling reuse-scope size from pattern-cache capacity, the framework enables fine-grained performance-resource tradeoffs while preserving substantial reuse benefits. Across the evaluated LLM weight GEMMs, HPPC achieves geometric-mean speedups of 1.32$\times$ and 1.38$\times$ over state-of-the-art dependency-based and LUT-based accelerators, respectively.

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

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuta Nagahara, Takuto Nakamori, Yuki Ichikawa, Hikari Otsuka, Tatsuya Kaneko, Thiem Van Chu, Masato Motomura, Daichi Fujiki
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
