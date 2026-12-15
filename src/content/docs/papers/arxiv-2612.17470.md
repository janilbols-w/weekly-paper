---
title: "FitKV: Fitting the KV Cache Budget to Each Inputfor Long Context Inference"
description: "The key value (KV) cache of a large language model (LLM) dominates memory in long context inference."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.17470) · [PDF](https://arxiv.org/pdf/2612.17470)

## 一句话摘要

The key value (KV) cache of a large language model (LLM) dominates memory in long context inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

The key value (KV) cache of a large language model (LLM) dominates memory in long context inference. Eviction methods shrink it by keeping the same number of tokens for every input, although how much an input needs varies widely. We ask whether this budget can be set per input without training, and propose FitKV, which reads how strongly the final prompt queries agree on where to attend and sets a budget between a user given minimum and the full prompt. On ten long context datasets, from NarrativeQA and HotpotQA to TREC and PassageRetrieval, FitKV improves on the best fixed budget baseline in ten of twelve settings, and with a minimum of 128 tokens it stays within 0.6 points of the full cache on question answering with Qwen2.5 models, where the best baseline loses 4 to 7 points. The budgets that FitKV assigned show why: it keeps 65 to 87% of the prompt, and a fixed budget of 2,048 tokens comes within 0.5 points of its accuracy, so the gain reflects a larger cache and not a better allocation. The agreement signal varies little between inputs and does not track the cache that an input needs. Code is available at https://github.com/paultrust26/FitKV.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Paul Trust
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/paultrust26/FitKV](https://github.com/paultrust26/FitKV)
- 阅读深度：metadata
