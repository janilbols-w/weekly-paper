---
title: "RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution"
description: "Long-context LLM inference is increasingly bottlenecked by key--value (KV) cache capacity and memory bandwidth, making sparse attention a promising approach for scalable execution."
---

**评分：52/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.25912) · [PDF](https://arxiv.org/pdf/2612.25912)

## 一句话摘要

Long-context LLM inference is increasingly bottlenecked by key--value (KV) cache capacity and memory bandwidth, making sparse attention a promising approach for scalable execution.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM inference is increasingly bottlenecked by key--value (KV) cache capacity and memory bandwidth, making sparse attention a promising approach for scalable execution. RetroInfer addresses this challenge with a training-free, cluster-based sparse attention engine designed to maximize decoding throughput. It retrieves important KVs by vector search and estimates attention scores for the remaining clusters using their centroids to handle dynamic sparsity. Meanwhile, it offloads the KV cache to CPU memory to reduce GPU memory pressure and employs CPU-managed LRU caching to minimize PCIe traffic. Its effectiveness relies on accurate attention estimation and careful system-level optimization. Building on it, we present RetroInferV2, which further improves accuracy and efficiency through algorithmic and systematic innovations. First, we introduce second-order estimation, which analyzes the residual errors of the original first-order estimation through Taylor expansion and applies a second-order correction using diagonal cluster variance, without fetching additional tokens. On the system side, we introduce GPU-centric fused execution, featuring a parallel GPU-side CLOCK kernel that accelerates cache management by up to 7.3x and enables full-path CUDA Graph capture, as well as a fused sparse attention kernel that reduces redundant HBM access and cuts attention latency by up to 81.7%. Experiments show that RetroInferV2 narrows the accuracy gap to full attention by over 30% on RULER and 80% on LongBench, while delivering up to 67% higher peak throughput than the original RetroInfer. The code is available at https://github.com/microsoft/RetrievalAttention.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel, kv cache
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Yaoqi Chen, Baotong Lu, Qianxi Zhang, Qi Chen
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/microsoft/RetrievalAttention](https://github.com/microsoft/RetrievalAttention)
- 阅读深度：metadata
