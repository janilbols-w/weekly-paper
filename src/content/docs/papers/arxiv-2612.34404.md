---
title: "ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back"
description: "LLMs increasingly work as agents that call the model many times per task, and every call resends a growing history."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.34404) · [PDF](https://arxiv.org/pdf/2612.34404)

## 一句话摘要

LLMs increasingly work as agents that call the model many times per task, and every call resends a growing history.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLMs increasingly work as agents that call the model many times per task, and every call resends a growing history. Serving engines reuse the key-value (KV) cache of this history and extend the cache into host memory when GPU memory runs out. However, host memory is becoming scarce and costly. Replaying an agentic SWE-bench trace, we find two regimes. In the recompute regime, the working set of active sessions exceeds what the GPU and host tiers hold together, and recomputation severely degrades serving performance. In the reuse regime, the working set fits, and only the cost of stores and loads remains. We show that write-through, the default of most engines, makes the host tier inclusive of the GPU tier, so it enters the recompute regime with a smaller working set and needs up to twice the host memory of write-back to meet the same service-level objective (SLO). In the reuse regime, the two policies cost about the same. We then present ZipBack, a host KV tier that integrates lossless compression into write-back. ZipBack compresses and decompresses on the GPU with a fixed-length code, using the GPU idle time at each eviction and bounding the GPU resources that decompression takes. Even with compression, its stores and loads are faster than those of native SGLang, and its fixed-size slots let the host tier hold 1.4x as many tokens. ZipBack meets the SLO with 2-2.9x less host memory than write-through, while matching or exceeding the throughput of write-back in the reuse regime.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
