---
title: "SOLM: Self-Organizing Lattice Memory for LLM Agents"
description: "Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extra"
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.34169) · [PDF](https://arxiv.org/pdf/2612.34169)

## 一句话摘要

Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extra

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extracts entities and relations and deduplicates edges via multiple LLM calls per episode. This construction cost scales with memory volume, tying throughput directly to model inference capacity. SOLM's structure-building (bottom-up placement, quantization-error-driven splitting, cross-branch weak links) needs zero LLM calls, computed from embeddings alone. Its only LLM usage is one fixed call per query for generation and one cheap small-model call per message for importance scoring; this is the only cost that scales with volume, far lighter than A-Mem, MemTree, or Zep's per-insertion costs. Weak links address what we call aggregation dilution: a cluster's centroid can fail to resemble a query even when a member buried inside it would match well, causing that branch to be wrongly discarded. (A non-generative reranking step narrows and reorders an already-retrieved pool at query time and is not counted here.) On LongMemEval-S, a controlled ablation (mean over 3 runs) shows weak links yield a relative accuracy improvement of 7.7% (68.6% to 74.0%) at matched settings; at nearly identical retrieved-context size, SOLM outperforms a flat similarity-retrieval baseline by a relative 13.8% (76.0% vs. 66.7%); and accuracy scales predictably with retrieved-context budget: 76.0%, 83.0%, and 86.0% for the top-5, top-10, and top-15 retrieved memories as answer context. These results show that competitive long-term memory accuracy does not require scaling LLM usage in proportion to memory volume.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Asrith Dasari
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
