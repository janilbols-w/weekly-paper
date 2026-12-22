---
title: "EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding"
description: "A key-value (KV) cache stored remotely must be sent over links whose bandwidth differs between requests."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.30841) · [PDF](https://arxiv.org/pdf/2612.30841)

## 一句话摘要

A key-value (KV) cache stored remotely must be sent over links whose bandwidth differs between requests.

## 为什么值得关注

待编辑增强。

## 摘要原文

A key-value (KV) cache stored remotely must be sent over links whose bandwidth differs between requests. Entropy-coded KV codecs such as CacheGen and KVTC fix their rate at encoding, so serving several rates means storing several copies. EmbedKV is an embedded transform codec that encodes a KV cache once. It decorrelates the channels of all layers with a Karhunen-Loeve transform, weights the distortion by the measured sensitivity, and entropy codes the coefficients as dead-zone bit planes on the GPU. The bit planes are ordered by rate-distortion slope as in JPEG 2000, so the complete segments of any prefix decode to a lower-rate cache. On eight LongBench tasks with Qwen2.5-7B and Llama-3.1-8B, one stream is statistically indistinguishable from the BF16 score from 0.5 bits per element (bpe, 32x) and keeps 95% of it at 0.13-0.24 bpe (67-123x). At 0.25 bpe it scores 57.5 and 60.9, on par with KVTC at twice the rate (57.9 and 60.3 at 0.51 and 0.52 bpe). On two vision-language models it is at most one point below BF16 at 0.25 bpe on seven of eight model-dataset pairs. A 31.5k-token context reaches its first token in 0.09 s at 10 Gbit/s, versus 0.96 s for recomputation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
