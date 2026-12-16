---
title: "Codec-Gauge: Learning Compression-Friendly Gauges for Transformer KV Caches"
description: "Transformer-based large language models (LLMs) with long contexts have significant KV-cache memory costs."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2607.20538) · [PDF](https://arxiv.org/pdf/2607.20538)

## 一句话摘要

Transformer-based large language models (LLMs) with long contexts have significant KV-cache memory costs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Transformer-based large language models (LLMs) with long contexts have significant KV-cache memory costs. People use quantization and compression to save memory. This raises a question: how can we preserve the fidelity of the compressed KV cache to minimize the loss in task performance? We propose Codec-Gauge, which learns a small orthogonal channel transformation (or gauge) to give the KV cache a compression-friendly shape. It improves compression fidelity and further improves performance on selected downstream tasks. Our results show consistent improvement across 6 open models. At 3, 4, and 6 bits per value, our learned gauge reduces output KL divergence under zfp by 46.02% on average relative to raw coordinates. Our method also improved block-uniform and KIVI-style quantization quality. We also use a larger model and longer contexts to show this method is generalizable. The results show that with a low-cost post-training gauge, we can keep the existing compression backend and improve the KV-cache compression fidelity to better preserve model quality and behavior. Folding the gauge into the model eliminates the extra mapping computation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yitao Jiang, Yaoqing Yang, Luyang Zhao, Muhao Chen, Devin Balkcom
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
