---
title: "Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading"
description: "Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.22688) · [PDF](https://arxiv.org/pdf/2612.22688)

## 一句话摘要

Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length. While KV cache offloading can expand GPU memory capacity using host memory (i.e., hierarchical KV caching), the host-GPU interconnect bandwidth is the bottleneck. To overcome this, existing offloading systems propose to reduce the KV cache loading traffic via lossy sparsity or quantization. However, this can significantly hurt token generation quality. In this paper, we present Coda, an inference engine that co-designs self-speculative decoding with hierarchical KV caching, with the observation that self-speculative decoding with sparse attention can enable efficient, lossless offloading by keeping a small KV subset in GPU memory during drafting, and only loading the full KV cache from host memory once per verification pass. To best utilize the host-GPU interconnect link bandwidth with large KV cache transfers while keeping KV pages small for drafting accuracy, we design a log-structured KV cache that organizes GPU memory into large, page-aligned segments for coalesced DMA transfers. To eliminate bursty KV fetch traffic during verification, Coda develops a bandwidth-aware request scheduler that mixes drafting and verifying requests in the same forward pass with balanced GPU compute and KV fetch time. To hide KV fetch latency with minimal memory overhead, Coda further introduces layer-pipelined KV prefetching that overlaps KV fetches and computation at layer granularity. We implement Coda within vLLM and evaluate it across diverse LLMs and long-context workloads on both PCIe-attached H100 NVL GPUs and an NVLink-C2C-based GH200 Superchip. Coda improves the token generation throughput by 1.30$\times$-2.79$\times$ on H100 NVL and 2.16$\times$-3.44$\times$ on GH200 over vLLM, while outperforming the state-of-the-art lossless KV offloading system by 23%-48%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory, offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yikang Yue, Yuqi Xue, Chen Wang, Alaa Youssef, Jian Huang
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
