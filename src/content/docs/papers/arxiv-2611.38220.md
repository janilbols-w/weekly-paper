---
title: "TesseraKV: KV Paging via Co-retrieval"
description: "Agentic workloads increasingly operate over long contexts, causing KV caches to grow rapidly and making memory bandwidth a major bottleneck during generation."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.38220) · [PDF](https://arxiv.org/pdf/2611.38220)

## 一句话摘要

Agentic workloads increasingly operate over long contexts, causing KV caches to grow rapidly and making memory bandwidth a major bottleneck during generation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic workloads increasingly operate over long contexts, causing KV caches to grow rapidly and making memory bandwidth a major bottleneck during generation. KV paging alleviates this cost by retaining the cache while retrieving only the pages needed at each decoding step. There are two critical challenges in KV paging: how keys are grouped into pages and how pages are scored for retrieval. Existing methods construct pages using heuristics, and score those pages using a separate criterion. These two decisions should instead be derived from a common objective: whether the keys in a page are likely to be retrieved together. We propose TesseraKV, which derives both page construction and page scoring from co-retrieval: keys should share a page when their attention logits tend to vary together under the query distribution of a head. This common principle yields a covariance-weighted geometry for partitioning keys and a spread-aware score for estimating the attention mass of each page. Because the decoding-query distribution is unavailable when the cache is constructed, we further study how to estimate this geometry from queries available beforehand. We find that prefill queries provide a useful but task-dependent signal for decoding-query geometry, while incorporating queries from the downstream instruction substantially improves the co-retrieval structure relevant to partitioning. Across a range of LLMs with NoPE, long-context tasks, and agentic workloads, TesseraKV consistently improves downstream generation quality over state-of-the-art KV retrieval methods at matched KV budgets. For example, on Claw-Eval agentic tasks, TesseraKV achieves an overall success rate of 70.32, improving over the previous state of the art at 42.58 by 27.74 points. We report empirical results on RoPE models and its integration with KV CPU offloading. Code at https://github.com/JeffreyWong20/TesseraKV.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jeffrey T. H. Wong, Taowen Liu, Can Xiao, Cheng Zhang, Qian Zuo, Bryan Tan, Davide Buffelli, Alberto Bernacchia, Yiren Zhao
- 发布：2026-12-01；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/JeffreyWong20/TesseraKV](https://github.com/JeffreyWong20/TesseraKV)
- 阅读深度：metadata
