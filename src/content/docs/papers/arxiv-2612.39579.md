---
title: "SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving"
description: "Large language model serving systems use tiered key-value (KV) caches to reduce time to first token (TTFT)."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.39579) · [PDF](https://arxiv.org/pdf/2612.39579)

## 一句话摘要

Large language model serving systems use tiered key-value (KV) caches to reduce time to first token (TTFT).

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model serving systems use tiered key-value (KV) caches to reduce time to first token (TTFT). Fetching KV state from an SSD can be slower than recomputation. A prefetch timeout lets SGLang recompute missing KV state, but a blocking read can still fetch pages the server discards. Even pages fetched in time may be evicted from DRAM before use. Hit rates and aggregate read amplification mask this distinction. On a Mooncake workload dominated by transfer discards, stopping slow reads yields higher goodput than prioritizing ready requests. The opposite holds when evictions dominate on a second workload. This reversal motivates us to develop SluiceKV , a control plane that coordinates storage I/O and GPU admission for requests with different TTFT targets. In SluiceKV , its Page Lifecycle Ledger distinguishes transfer discards from evictions before use. SluiceKV considers advancing ready requests only after observing such evictions. It limits these promotions based on urgent request's wait times. When a read threatens a deadline and recomputation appears faster, StreamRelease coordinates early stopping across tensor-parallel ranks. The ranks retain the longest contiguous prefix they all confirm. SluiceKV splits background writes so reads can proceed between chunks. We evaluate SluiceKV on three models. With Llama 3.1 8B on a SATA SSD, SluiceKV raises mean TTFT target attainment from 91.46% under SGLang's native write-through policy to 94.38%. Disk read volume falls by 37.4%. Write volume increases, as does the 95th percentile of each request's longest inter-token gap.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving, model serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhuofan Zhao, Yang Xu, Hongli Xu, Yonghai Gong
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
