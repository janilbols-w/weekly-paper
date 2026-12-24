---
title: "PETRA: Transforming Web Text for Petroleum-Engineering Domain Adaptation"
description: "Petroleum-engineering search must recover procedural, scientific, and numerical evidence, but in-domain training data is scarce."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2606.24346) · [PDF](https://arxiv.org/pdf/2606.24346)

## 一句话摘要

Petroleum-engineering search must recover procedural, scientific, and numerical evidence, but in-domain training data is scarce.

## 为什么值得关注

待编辑增强。

## 摘要原文

Petroleum-engineering search must recover procedural, scientific, and numerical evidence, but in-domain training data is scarce. We introduce PETRA, a dataset and pipeline that converts heterogeneous public scientific and technical text into a 1.36M-chunk corpus and synthetic supervision for embedding retrieval and reranking. PETRA combines domain filtering, chunk-grounded query generation, filtered hard negatives, and candidate-list teacher distillation, yielding approximately 860k embedding rows and a 400k-row teacher-scored reranker pool. Human audits found less answer leakage in LLM-written negatives compared to retrieval-mined, while teacher scores correlated with human relevance ($\rho=.710$). Across two public benchmarks evaluated at both retrieval stages, the components improve different benchmark panels: fixed score fusion improves first-stage retrieval on both, while PETRA reranking raises Earth Science from .341 to .437 nDCG@10 and improves the six-task reasoning macro. Score fusion also improves a private operator benchmark, and the deployed stack combining score fusion with a TIES-merged reranker improves over the unadapted stack on all three domain benchmarks while retaining out-of-domain quality. A key negative finding is that high held-out accuracy on isolated synthetic-label pairs did not predict downstream retrieval quality; the strongest tested reranker instead learned from teacher-scored candidates drawn from baseline retrieval lists. PETRA dataset is available at https://huggingface.co/datasets/petra-2026/PETRA.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kirill Dubovikov (Mohamed bin Zayed University of Artificial Intelligence), Omar El Mansouri (Mohamed bin Zayed University of Artificial Intelligence), Hachem Madmoun (Mohamed bin Zayed University of Artificial Intelligence), Yanda Li (Mohamed bin Zayed University of Artificial Intelligence), Sandeep Kumar (Mohamed bin Zayed University of Artificial Intelligence), Aya El Mir (Mohamed bin Zayed University of Artificial Intelligence), Supriyo Ghosh (Inception AI), Writabrata Bhattacharya (Inception AI), Adrian Garcia-Garcia (Inception AI), Onkar Pandit (Inception AI), Sunil Kumar Sahu (Inception AI), Federico Castanedo (Inception AI), Larry Murray (Inception AI), Martin Takac (Mohamed bin Zayed University of Artificial Intelligence), Salem Lahlou (Mohamed bin Zayed University of Artificial Intelligence)
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
