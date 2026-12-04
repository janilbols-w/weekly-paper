---
title: "Lightning Context Parallel"
description: "Context parallelism (CP) scales attention to long sequences by sharding the sequence across GPUs and exchanging queries, keys, values, or partial outputs between them."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.04363) · [PDF](https://arxiv.org/pdf/2612.04363)

## 一句话摘要

Context parallelism (CP) scales attention to long sequences by sharding the sequence across GPUs and exchanging queries, keys, values, or partial outputs between them.

## 为什么值得关注

待编辑增强。

## 摘要原文

Context parallelism (CP) scales attention to long sequences by sharding the sequence across GPUs and exchanging queries, keys, values, or partial outputs between them. Existing implementations keep the attention kernel unchanged and exchange data through separate collectives and layout copies, which leaves the kernel waiting on transfers or competing with collectives for streaming multiprocessors when overlapped on another stream. We present Lightning Context Parallel (LCP), which fuses this communication into a single FlashAttention-4 kernel supporting Ulysses, K/V all-gather, pass-Q, and unified CP algorithms. In each thread block, a warp unused by FlashAttention-4 copies Q, K, and V over NVLink into peer GPUs in the layout attention expects, while the compute warps attend to blocks as they arrive. In algorithms where a GPU computes attention for another GPU's tokens, the kernel writes finished output tiles back to that peer's memory and merges partial outputs in-kernel. This eliminates separate collectives and intermediate layout copies while keeping all streaming multiprocessors dedicated to attention. Across bidirectional, streaming, causal prefill, and chunked prefill workloads on 2, 4, and 8 NVIDIA B200 GPUs, LCP achieves 1.12x, 1.23x, and 1.39x geometric-mean kernel speedups over the fastest of 13 open-source CP libraries. In vLLM-Omni, SGLang, and FastFrames, LCP reduces transformer forward-pass latency by up to 15% on bidirectional video, 28% on streaming video, 35% on image diffusion, and 4-17% on LLM prefill. Project Page: https://a-r-r-o-w.github.io/lightning-context-parallel/

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Aryan V S, Guande He, Tianpei Gu, Nan Liu, Chris Rockwell, Yanke Song, Xun Huang
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
