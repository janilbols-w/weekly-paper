---
title: "GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text"
description: "Extracting knowledge from text is central to building and maintaining knowledge graphs."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.31092) · [PDF](https://arxiv.org/pdf/2612.31092)

## 一句话摘要

Extracting knowledge from text is central to building and maintaining knowledge graphs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Extracting knowledge from text is central to building and maintaining knowledge graphs. This requires a number of steps ranging from relation extraction to entity linking. However, extraction is challenging in practice because: (1) existing methods can be difficult to use, and usually cover only part of the task, leaving out, for example entity typing or entity linking; (2) many models are tied to a fixed schema; and (3) using frontier LLMs, while flexible, has issues in terms of costs and privacy. To address these challenges, we present GO-KGC, a family of compact open knowledge extraction models and a corresponding pipeline for their usage. GO-KGC can run locally, requiring only 8 GB of memory for the smallest model variant. Importantly, GO-KGC performs the entire knowledge extraction task including entity linking. Additionally, GO-KGC can be used with any input ontology allowing it to be used in different domains. We release the fine-tuned models (8B, 14B, 32B parameters) both full-precision and quantized, the corresponding pipeline, and the GO-KGC dataset. The dataset is an enriched version of the OSKGC dataset containing 10,171 texts with 19,763 triples that are anchored to text along with curated entity links to DBpedia, Wikipedia, and Wikidata. The models reach state-of-the-art performance. For example, on multi-sentence documents, the 4-bit 8B model achieves 87.5 F1 on triple extraction beating the best performing frontier model, Gemini 4 Neon, by 4.9 points.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Fina Polat, Ilaria Tiddi, Paul Groth
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
