---
title: "LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers"
description: "Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](http://arxiv.org/abs/2612.17080v1) · [PDF](https://arxiv.org/pdf/2612.17080v1)

## 一句话摘要

Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating prefill or rely on two-stage causal encoder-decoder rewrites rather than the standard Prelude-Core-Coda structure of looped models. We introduce LoopExit, which cuts prefill compute and persistent KV nearly in half without rewriting the three-stage backbone or adding parameters, exiting prefill midway while keeping all $R$ rounds during decoding. During prefill, only the final $w$ prompt tokens enter the remaining Core rounds, attending jointly to each layer's shared midpoint KV and a local window of width $w$, while Coda pairs with Prelude layers in reverse order and processes only the final prompt position without storing a KV cache. Across 144M-770M eight-round dense models, LoopExit lowers decode perplexity by 1.1%-1.4% over standard loops and retrofits pretrained checkpoints within 2%-10% extra tokens. Under matched budgets, it occupies a balanced, lossless operating point relative to same-backbone KV-sharing and heterogeneous looped encoder-decoder baselines. On from-scratch 51B KDA and 69B MLA looped MoEs, LoopExit improves four-benchmark averages by +2.78 and +1.33 points over non-loop baselines while closely matching standard loops. Further analyses confirm that midpoint exit holds across recurrence depths and requires only a fixed-width local window at long contexts, while end-to-end GPU benchmarks deliver 1.92x-1.98x 128K TTFT speedups with near-parity decode and higher fixed-memory throughput.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jiayu Qin, Shipeng Bai, You Wu, Hong Liu, Xili Wang, Pingwei Sun, Jianchao Tan, Jiacheng Li, He Zhang, Yifan Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
