---
title: "TailKeep: Query-Agnostic Visual KV-Cache Compression via Spectral-Tail Selection"
description: "Vision-language models encode a document page into thousands of visual tokens, whose keys and values are stored in the KV cache and attended to at every generation step."
---

**评分：51/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.18394) · [PDF](https://arxiv.org/pdf/2612.18394)

## 一句话摘要

Vision-language models encode a document page into thousands of visual tokens, whose keys and values are stored in the KV cache and attended to at every generation step.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language models encode a document page into thousands of visual tokens, whose keys and values are stored in the KV cache and attended to at every generation step. When several questions are asked about the same page, this cache has to be compressed once, before any question is known. We present TailKeep, a training-free, query-agnostic method that decides which visual tokens to keep from the cached Value vectors alone. TailKeep weights each token by its Value energy across layers and heads, and then greedily keeps the tokens whose last-layer Value descriptors add new directions, through a ridge-regularized log-determinant diversity objective. This objective is a concave function of the spectral energies of the selected descriptors, so it rewards energy added along weakly covered directions, without computing a decomposition. A block-wise Metal kernel performs the selection in 41 to 125 ms per page. On a held-out set of 100 DocVQA pages and 583 questions with Qwen2.5-VL-7B, evaluated under an analysis plan fixed in advance, TailKeep improves exact match over end-of-image attention by 8.75 and 12.35 percentage points at 75\% and 85\% visual-token eviction, that is, keeping 25\% and 15\% of the visual tokens, while the difference at 50\% is not significant. It also outperforms an energy baseline and an image-only SnapKV-style adaptation at all three budgets. Development experiments associate these gains with retaining more of the Value spectrum. Code is available at https://github.com/gpavlid/TailKeep

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/gpavlid/TailKeep](https://github.com/gpavlid/TailKeep)
- 阅读深度：metadata
