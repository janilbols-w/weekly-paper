---
title: "WaveFit: Wave-Aware Split Selection for INT4 KV-Cache Decode Attention"
description: "Quantizing the key-value (KV) cache to 4 bits substantially reduces memory traffic during large language model decoding."
---

**评分：55/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.48034) · [PDF](https://arxiv.org/pdf/2612.48034)

## 一句话摘要

Quantizing the key-value (KV) cache to 4 bits substantially reduces memory traffic during large language model decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Quantizing the key-value (KV) cache to 4 bits substantially reduces memory traffic during large language model decoding. However, the resulting speedup depends on how the GPU distributes work across sequences. In large batches with mixed sequence lengths, existing attention kernels often restrict thread blocks to a single execution wave. This limits the parallelism available to long sequences and leaves much of the GPU idle once shorter sequences finish. We present WaveFit, an INT4 decode attention kernel that adapts parallelism to the sequence lengths in each batch. WaveFit uses smaller thread blocks to double the number of blocks that can execute concurrently on an NVIDIA H200. Its wave-aware split selection assigns more blocks to longer sequences and predicts when the additional parallelism outweighs the cost of extra execution waves and reductions. Across 94 large mixed-length batches, WaveFit achieves a median kernel speedup of 2.87x over FOSCAR. Median effective KV bandwidth rises from 1.56 to 3.89 TB/s. Ablation experiments show that wave-aware split selection contributes most of the performance gain, raising the cumulative speedup from 1.10x with the kernel alone to 2.62x. In vLLM, WaveFit delivers 1.65-1.85x the throughput of FOSCAR when long contexts fill the KV cache.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel, kv cache, kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hung-Wei Lai, Chih-Chung Hsu
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
