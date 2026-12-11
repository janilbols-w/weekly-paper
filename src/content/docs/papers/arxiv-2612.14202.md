---
title: "Unifying Mixed-Precision KV Cache Policies for LLM Serving with Allotrope"
description: "Long-context workloads, e.g., multi-turn dialogue, RAG, and agentic tasks, inflate KV cache memory and limit serving performance."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.14202) · [PDF](https://arxiv.org/pdf/2612.14202)

## 一句话摘要

Long-context workloads, e.g., multi-turn dialogue, RAG, and agentic tasks, inflate KV cache memory and limit serving performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context workloads, e.g., multi-turn dialogue, RAG, and agentic tasks, inflate KV cache memory and limit serving performance. Mixed-precision KV cache quantization policies save memory by keeping sensitive regions in high precision and insensitive ones in low precision. However, existing implementations rarely turn memory savings into serving gains, often lagging behind production engines. This gap arises because dynamic, heterogeneous KV caches break homogeneous storage and compute designs, forcing each policy into a custom backend that loses engine optimizations. We present Allotrope, a unified layer that supports mixed-precision policies on production engines without per-policy re-engineering. A format abstraction represents policies uniformly and decouples them from a shared backend, based on the insight that they are combinations of four precision dimensions. Behind this abstraction, unified slab storage dynamically shares GPU memory across heterogeneous pages mapped by a virtual page table. A composable attention backend reuses FlashAttention and FlashInfer for native formats while switching non-native formats between fused decode and native prefill. We integrate Allotrope into vLLM and SGLang and evaluate nine policies across four models and two GPU platforms. Against FP8 production baselines, policies running on Allotrope deliver up to 3.81$\times$ higher throughput, sustain up to 1.84$\times$ higher request rates under 90% latency SLOs, and reduce P90 TTFT and TPOT by up to 53.2$\times$ and 6.05$\times$. Compared to their original open-source implementations, they achieve 7.2--46.4$\times$ higher throughput while preserving accuracy.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Minghao Gan, He Sun, Yapeng Jiang, Chuan Wu, Shinan Liu
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
