---
title: "TraCT: Disaggregated LLM Serving with CXL Shared Memory KV Cache at Rack Scale"
description: "Disaggregated LLM serving improves resource efficiency by separating prefill and decode, but requires transferring key/value (KV) cache tensors between workers, typically through the network stack."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.13607) · [PDF](https://arxiv.org/pdf/2612.13607)

## 一句话摘要

Disaggregated LLM serving improves resource efficiency by separating prefill and decode, but requires transferring key/value (KV) cache tensors between workers, typically through the network stack.

## 为什么值得关注

待编辑增强。

## 摘要原文

Disaggregated LLM serving improves resource efficiency by separating prefill and decode, but requires transferring key/value (KV) cache tensors between workers, typically through the network stack. CXL shared memory can eliminate this transfer while enabling rack-scale prefix reuse, but current devices lack cross-host atomics and cache coherence. We present TraCT, a rack-scale LLM serving system that unifies KV cache handoff and prefix reuse in CXL shared memory. TraCT provides a two-tiered lock for inter-node mutual exclusion, a software-managed visibility protocol for non-coherent memory, and a shared object directory for pointer-free data structures. Implemented as a general-purpose CXL shared memory library and a vLLM external KV cache plugin, TraCT achieves 2.6x lower average TTFT, 3.0x lower P99 TTFT, and 1.9x higher goodput than LMCache at 100 concurrent sessions on a 1P1D ShareGPT workload. On an agentic workload with 16 concurrent sessions in a 2P2D setup, TraCT delivers 1.4x the request throughput of MooncakeStore, while reducing mean TTFT by a factor of 3.1. These results demonstrate that CXL shared memory is an efficient substrate for rack-scale KV cache sharing.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Dongha Yoon, Junesoo Kang, Younghoon Min, Hoshik Kim, Sam H. Noh, Jongryool Kim
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
