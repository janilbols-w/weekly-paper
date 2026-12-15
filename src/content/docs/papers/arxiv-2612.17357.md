---
title: "CARE-PIC: Context-Adaptive Reuse Engine for Position-Independent KV Caching"
description: "Position-independent caching (PIC) accelerates large language model serving by compiling reusable context chunks once and assembling their key-value (KV) caches on demand."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.17357) · [PDF](https://arxiv.org/pdf/2612.17357)

## 一句话摘要

Position-independent caching (PIC) accelerates large language model serving by compiling reusable context chunks once and assembling their key-value (KV) caches on demand.

## 为什么值得关注

待编辑增强。

## 摘要原文

Position-independent caching (PIC) accelerates large language model serving by compiling reusable context chunks once and assembling their key-value (KV) caches on demand. This suits retrieval-augmented generation, where requests reuse overlapping documents in different orders. However, PIC introduces context staleness: independently compiled chunks encode local positions, so linked caches suffer positional misalignment and repeated position-zero attention sinks. Prior link-time repair engines differ only in which tokens they recompute, yet all assemble every cached chunk regardless of relevance to the query. A request therefore retains context the model does not need: in our workloads, 74-94% of chunks are irrelevant to the query. Repair cannot remove this dilution, the spread of attention over keys the query does not need, and full assembly pins resident KV at the full context size. We propose CARE-PIC (Context-Adaptive Reuse Engine for Position-Independent Caching), a link-time engine that decides which cached chunks to reuse before repairing them. At the coarse chunk level, it ranks cached chunks against the query with a lightweight encoder and keeps the highest-ranked whole chunks within a token budget, in their original order. At the fine-grained token level, it repairs only the survivors, recomputing their leading tokens under correct global positions. Resident KV and downstream attention then scale with the retained chunks, not the full context. CARE-PIC preserves 94.6% of full-recompute QA-F1 at a 4.25x time-to-first-token (TTFT) speedup and 40.5% of full-context KV across four question-answering workloads and three models. Relative to EPIC-128, the strongest repair-only baseline, it cuts TTFT by 25% with less than half the resident KV at matched quality, and a matched random control attributes +9.18 QA-F1 points to relevance ranking, not to shortening the context.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Ebod Shojaei, Adil Nadeem, Zhi-Qi Cheng, John C. S. Liu, Xutong Liu
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
