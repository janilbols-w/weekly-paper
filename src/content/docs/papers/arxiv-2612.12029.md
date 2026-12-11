---
title: "Rearchitecting the KV Cache for On-CPU LLM Serving"
description: "We present TileKV, a new KV cache for prefix caching in LLM serving on CPUs with matrix engines."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.12029) · [PDF](https://arxiv.org/pdf/2612.12029)

## 一句话摘要

We present TileKV, a new KV cache for prefix caching in LLM serving on CPUs with matrix engines.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present TileKV, a new KV cache for prefix caching in LLM serving on CPUs with matrix engines. Unlike existing KV caches for GPUs, TileKV targets the time of reading cached KV, not only its size, because CPUs read cached KV at a far lower rate than GPUs. On such CPUs, 1) a hit request is expensive because existing attention kernels read its cached prefix many times, and 2) a quantized KV format is not always faster because of type conversion at every read. Specifically, TileKV first ensures that the attention computations of a hit request share each read of its cached prefix, so that the request reads the prefix only a few times. Second, to reduce the number of bytes to read, TileKV stores cached KV as INT8, a type that the matrix engine can multiply directly without type conversion. Lastly, TileKV forms each step based on the predicted time of reading cached KV, to keep decode requests within their TPOT SLO. We implement TileKV in vLLM on CPUs with Intel AMX. Experiments show that TileKV improves goodput over vLLM by up to 48.3x.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, prefix caching
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Gyuyeong Kim, Soobin Cho
- 发布：2026-12-07；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/GyuyeongKim/TileKV-public](https://github.com/GyuyeongKim/TileKV-public)
- 阅读深度：metadata
