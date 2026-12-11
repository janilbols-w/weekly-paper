---
title: "Rhapsody: Efficient LLM Decoding at Scale via GPU-CSD Orchestration"
description: "LLM decoding at million-token scale faces complementary hardware limitations: GPUs provide sufficient compute but lack KV cache capacity, while computational storage devices (CSDs) can hold much larger KV caches but suffer from limited compute for attention."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.14422) · [PDF](https://arxiv.org/pdf/2612.14422)

## 一句话摘要

LLM decoding at million-token scale faces complementary hardware limitations: GPUs provide sufficient compute but lack KV cache capacity, while computational storage devices (CSDs) can hold much larger KV caches but suffer from limited compute for attention.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM decoding at million-token scale faces complementary hardware limitations: GPUs provide sufficient compute but lack KV cache capacity, while computational storage devices (CSDs) can hold much larger KV caches but suffer from limited compute for attention. We observe that long-context LLMs often adopt sparse attention, whose two operators exhibit complementary resource demands: Lightning Indexer (IDX) is compute-intensive with a compact cache, and Sparse Flash Attention (SFA) is storage-intensive with bounded computation. This match between operator demands and device capabilities motivate us to propose Rhapsody, a GPU-CSD orchestration system that executes IDX on GPUs and SFA on CSDs for efficient LLM decoding at scale. Rhapsody further integrates KV caching, KV placement, and pipelining to improve throughput. At million-token context and near-trillion-parameter model scales, Rhapsody achieves 5.8$\times$ and 23$\times$ the decoding throughput of the GPU-only and CSD-only baselines, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: flash attention, kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chenxuan Yao, Hua Cheng, Mingqi Li, Feifan Liu, Lin Wang, Yuchong Hu, Chuang Gan, Dan Feng, Shai Aviram Bergman, Ji Zhang
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
