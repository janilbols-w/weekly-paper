---
title: "Portix: Efficient LLM Inference Rescheduling via Progressive KV Cache Migration"
description: "In multi-instance large language model (LLM) serving, dynamic request arrivals and unpredictable autoregressive decoding can create runtime resource inefficiencies such as GPU external memory fragmentation and load imbalance, complicating low-latency serving under high load."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.31839) · [PDF](https://arxiv.org/pdf/2612.31839)

## 一句话摘要

In multi-instance large language model (LLM) serving, dynamic request arrivals and unpredictable autoregressive decoding can create runtime resource inefficiencies such as GPU external memory fragmentation and load imbalance, complicating low-latency serving under high load.

## 为什么值得关注

待编辑增强。

## 摘要原文

In multi-instance large language model (LLM) serving, dynamic request arrivals and unpredictable autoregressive decoding can create runtime resource inefficiencies such as GPU external memory fragmentation and load imbalance, complicating low-latency serving under high load. Runtime rescheduling can mitigate such inefficiencies by moving active requests across GPUs, but existing live-migration mechanisms require the full KV cache to be transferred before the source-side memory can be released. As a result, rescheduling decisions may take long to become effective, limiting their ability to promptly adjust resource allocation under evolving resource pressure. This paper revisits whether destination-side decoding must wait for full KV cache transfer. We observe temporal sparsity stability, where partial KV cache remains important over a short decoding window. With this property, the destination can resume decoding after receiving the temporally stable critical KV cache, while the remaining KV cache is refilled in the background. This enables earlier request handoff and source-side memory reclamation. So we design Portix, a rescheduling system for progressive KV cache migration. Portix exposes lightweight block-level attention statistics, selects migration-friendly requests with stable critical KV cache, and progressively refills the remaining KV cache after handoff. Our evaluation shows that, compared to a state-of-the-art rescheduling system, Portix reduces migration handoff latency by up to 6.89$\times$ and lowers migration-time KV cache footprint by about 30%, while preserving generation quality. In the main mixed-workload evaluation, compared with Llumnix, Portix reduces mean time-to-first-token (TTFT) by up to 24.0% and reduces P99 request latency and P99 TTFT by 27.1% and 47.3% on average, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yu Zhao, Shihao Zhou, Boyu Liu, Zaige Fei, Han Tian, Di Chai, Dian Shen, Junxue Zhang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
