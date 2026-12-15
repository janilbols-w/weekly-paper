---
title: "Treecode Attention: Multipole Far-Field Approximations for Sub-Linear Long-Context LLM Decoding on GPUs"
description: "Long-context LLM decoding is memory-bandwidth bound: each token streams the full KV cache from GPU memory at arithmetic intensity bounded by the GQA ratio G in {4, 7}, far below compute ridge points."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.18616) · [PDF](https://arxiv.org/pdf/2612.18616)

## 一句话摘要

Long-context LLM decoding is memory-bandwidth bound: each token streams the full KV cache from GPU memory at arithmetic intensity bounded by the GQA ratio G in {4, 7}, far below compute ridge points.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM decoding is memory-bandwidth bound: each token streams the full KV cache from GPU memory at arithmetic intensity bounded by the GQA ratio G in {4, 7}, far below compute ridge points. Sparse KV methods discard unselected tokens, degrading perplexity and fidelity on diffuse or long-range contexts below 15-20% budgets. Inspired by Barnes-Hut treecodes and N-body multipole expansions, we introduce BIRCH-TC, a training-free, 100% GPU-resident treecode for KV attention replacing hard eviction with continuous, query-adaptive four-tier evaluation: exact sinks/recent tokens, exact critical-leaf particle-to-particle (P2P), rank-r spectral quadrupole (p = 2) far-field corrections (M2P) via Stein's identity, and monopole (p = 0) approximations on negligible clusters. Evaluating N KV sources against G << N queries (d = 128) favors metric-clustered treecodes (P2M + M2P + P2P over BIRCH balls) over spatial octrees or Fast Multipole (M2L) methods. We co-design (i) a zero-padding CSR-packed SoA layout with five CUDA-Graph-safe fused Triton kernels (64-wide Tensor Core tiles, zero host sync) and (ii) a 100% GPU multiblock BIRCH builder/flusher (2.53 us/tok) via matrix-free Cholesky-QR subspace iteration. On RTX 5090, our kernel reaches 1,760 GB/s (98.2% GDDR7 peak) and 7.37x speedup over cuDNN SDPA at 256k context (1.93x-2.00x on untuned H100 NVL). Across Qwen2.5-7B (128k, YaRN) and Llama-3.1-8B (64k RTX 5090; 128k H100 NVL), BIRCH-TC achieves 1.45x end-to-end speedup and 3/3 needle retrieval at 8.4%-8.6% KV bytes (11.6x-11.9x compression, 0.5% P2P tokens). On 128k Llama-3.1-8B, +1.0%-1.2% far-field bytes cuts KL divergence vs. hard pruning by 14.0x-25.6x on RULER (KL = 0.0031 at 8.6% B, 99% Top-1; KL = 0.0007 at 19.5% B, 100% Top-1), avoids a +1.39 PPL collapse on 128k prose (Moby Dick: 12.468 vs. 12.491 exact at 10.2% B), and beats Quest by 5.5x-33x in KL.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Berenger Bramas, Clement Flint
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
