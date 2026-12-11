---
title: "MosaicKV: Serving Long-Context LLMs with Dynamic Two-D KV Cache Compression"
description: "Long-context inference with large language models (LLMs) maintains a growing key-value (KV) cache that limits request concurrency, GPU-resident context length, and decode performance."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2607.00760) · [PDF](https://arxiv.org/pdf/2607.00760)

## 一句话摘要

Long-context inference with large language models (LLMs) maintains a growing key-value (KV) cache that limits request concurrency, GPU-resident context length, and decode performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context inference with large language models (LLMs) maintains a growing key-value (KV) cache that limits request concurrency, GPU-resident context length, and decode performance. Existing works introduce KV cache sparsity to select important elements for attention computation along either the sequence or channel dimension. Operating along a single dimension limits achievable memory savings as context windows continue to scale. Na\"ively combining both dimensions, however, causes significant accuracy loss. This paper introduces MosaicKV, a system that accelerates extremely long-context serving with dynamic two-D (dimensional) KV cache sparsity. It combines per-vector channel selection with query-dependent token selection to exploit sparsity along both dimensions, while adapting sparsity strategies to individual KV cache segments to preserve accuracy at high sparsity levels. Packed sparse attention computes directly on the sparse KV cache, while heterogeneous double compression buffering offloads incremental strategy generation and asynchronous KV recompression to the CPU. Across multiple LLMs and deployment settings, MosaicKV incurs only 2.3% average accuracy loss. Forcloud-side serving, MosaicKV achieves up to 7.8x higher throughput than vLLM; for device-side serving, it supports 3x longer contexts than Quest.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Sheng Qiang, Ruiwei Chen, Yinpeng Wu, Jinyu Gu, Zhichao Hua, Yubin Xia, Binyu Zang, Haibo Chen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
