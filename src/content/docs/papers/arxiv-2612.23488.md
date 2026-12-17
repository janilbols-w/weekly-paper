---
title: "SPECTER3: Embeddings for Scientific Search and Patent Retrieval"
description: "Embedding-based retrieval of scientific documents powers literature search, recommendation, and reviewer matching."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.23488) · [PDF](https://arxiv.org/pdf/2612.23488)

## 一句话摘要

Embedding-based retrieval of scientific documents powers literature search, recommendation, and reviewer matching.

## 为什么值得关注

待编辑增强。

## 摘要原文

Embedding-based retrieval of scientific documents powers literature search, recommendation, and reviewer matching. SPECTER2, released in 2023, is still one of the most popular models for these tasks, although embedding models built on large language models have since moved the field forward. We introduce SPECTER3, a family of embedding models for scientific papers and patents at 270M (small), 0.6B (base/late) and 4B (large) parameters, and SPECTER-Bench, with 11 training tasks, 28 development and 54 test sets sourced from Asta research-assistant usage logs, the Semantic Scholar paper and patent citation graphs, and public datasets. We add BM25 candidates to the mined hard negatives and remove likely false negatives with a learned cross-encoder (training sets) or relabeling with GPT-6.1 (evaluation sets). A recipe ladder including cross-encoder distillation, and ablations on the development sets measure what each training decision contributes. SPECTER3-base gains .065 nDCG@10 over its base model on the trained tasks and .033 on held-out tasks, and is .107 ahead of SPECTER2 overall. Our smaller models are on par with or better than larger general embedders: SPECTER3-base (.828) against Octen-Embedding-4B (.822), and SPECTER3-small (.802) against harrier-0.6B (.792). SPECTER3-large matches its teacher on the trained tasks (.843 vs .839) but lags on held-out tasks (.901 vs .934). In whole-corpus retrieval, SPECTER3-large (recall@100 .838) leads every embedder, and with Matryoshka training and quantization, SPECTER3-base's 1,024-bit binary codes (128 bytes per paper, .802) outperform the float embeddings of the model that serves Semantic Scholar's snippet search API (.774, 4 KB per paper). SPECTER3-late, a multi-vector model trained on the same data, rises from .771 to .824 nDCG@10, level with SPECTER3-base (.828). We release the models, the data, and the associated code.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shriya Atmakuri, Dany Haddad, Varsha Kishore, Aryeh Tiktinsky, Doug Downey, Sergey Feldman, Amanpreet Singh
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
