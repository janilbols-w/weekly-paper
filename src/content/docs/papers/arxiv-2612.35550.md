---
title: "ReplayKV: Bounded-Replay Long-Context Serving with a Self-Built Index"
description: "Long-context serving costs memory and compute proportional to context length, although for most queries only a small, query-dependent fraction of the context is relevant."
---

**评分：51/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.35550) · [PDF](https://arxiv.org/pdf/2612.35550)

## 一句话摘要

Long-context serving costs memory and compute proportional to context length, although for most queries only a small, query-dependent fraction of the context is relevant.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context serving costs memory and compute proportional to context length, although for most queries only a small, query-dependent fraction of the context is relevant. We present ReplayKV, a serving architecture for evidence-shaped long-context workloads (retrieval, tracking, aggregation, multi-hop QA) in which the serving engine indexes its own token stream: one CPU pass computes per-block lexical statistics and looks up semantic tags from a 2.4 MB table distilled offline from an embedding model, so no neural network, vector store, or second model exists in the serving path. At query time, typed operators select a bounded working set of a few thousand tokens; the model attends only to those tokens, making GPU memory independent of context length. The claim is scoped to a better serving architecture for this workload class, not general reasoning over arbitrary long contexts. On official RULER at 128K tokens, ReplayKV scores 95.38 (Qwen2.5-7B), 98.46 (14B), and 100.0 (32B), exceeding dense full-context attention at every scale (by 15.5-27.4 points) and on a held-out family (Llama-3.1-8B: 95.38 vs. 76.36). From 1M to 8M tokens, quality remains 95.0-100.0 (n=5 per task) on a single A100 at a constant 33.4 GB, context lengths where dense attention cannot run on this hardware. Eviction baselines (SnapKV, StreamingLLM) retaining 50x more tokens score 19.1-26.4 on the same data, and an embedding-retrieval pipeline at matched replay budget trails end-to-end while requiring roughly 100x the index size and a second resident model. ReplayKV is implemented as a vLLM plugin and an engine-agnostic proxy for local inference engines. All benchmarks use official data generators; code, runners, configurations, and per-sample artifacts are available at https://github.com/KookiesNKareem/replaykv

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Kareem Fareed
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/KookiesNKareem/replaykv](https://github.com/KookiesNKareem/replaykv)
- 阅读深度：metadata
