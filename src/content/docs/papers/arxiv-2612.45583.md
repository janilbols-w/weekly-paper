---
title: "CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference"
description: "Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.45583) · [PDF](https://arxiv.org/pdf/2612.45583)

## 一句话摘要

Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents. In long-context inference, the key-value (KV) cache becomes the bottleneck of both GPU memory and decoding speed. Existing optimizations for long-context inference cannot achieve low GPU memory, high speed, and high accuracy at the same time. We present CacheSplice, an efficient self-speculative inference system that tackles these challenges. We introduce an efficient KV representation that keeps a low-bit KV cache in GPU memory for drafting and offloads the residual bits to host memory. To preserve the accuracy with little data movement, we propose mixed-precision verification, which splices the residual bits back for only the important entries and uses the low-bit KV cache for the rest of the context. We further develop efficient attention kernels that compute directly on the low-bit KV cache, and adapt the configuration to the model, hardware, and workload. We evaluate CacheSplice on A100 systems, where it reduces the KV cache in GPU memory by up to 5.5x and improves the decoding throughput by up to 3.3x over vLLM, while matching the accuracy of full-precision inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Cunyang Wei, Prajwal Singhania, Abhinav Bhatele, Yafan Huang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
