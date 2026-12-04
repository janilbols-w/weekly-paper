---
title: "From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation"
description: "Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](http://arxiv.org/abs/2611.41578v3) · [PDF](https://arxiv.org/pdf/2611.41578v3)

## 一句话摘要

Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services.

## 为什么值得关注

待编辑增强。

## 摘要原文

Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services. Recently, large language model (LLM)-based generative methods have shown promising progress. However, existing LLM-based methods often overlook POI categories as direct carriers of user mobility intents and neglect collaborative semantics between users and POIs, leading to a disconnect between users' mobility intents and their behavioral patterns. To address this issue, we propose AlignGPR, a progressive collaborative-semantic aligned framework for LLM-based generative POI recommendation, which captures the deep semantic association of POI category $\rightarrow$ mobility intent $\rightarrow$ behavioral pattern. AlignGPR introduces Dual Category-Collaborative Tokenization to encode category knowledge and collaborative signals into POI and user semantic identifiers (SIDs) via residual quantization. The resulting SID prefixes largely preserve category semantics, while collaborative signals enable fine-grained discrimination for autoregressive generation from user intent to specific POIs. AlignGPR further introduces Progressive Multi-level LLM Alignment, which extends the LLM vocabulary with SIDs and progressively aligns the LLM through concept-level index-language grounding, knowledge-level trajectory preference understanding, and task-level generative POI prediction. Experiments on three real-world datasets show that AlignGPR consistently outperforms the strongest baseline, improving MRR by up to 15.99% with only supervised fine-tuning on a 1.5B LLM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuxi Huang, Silin Zhou, Wenwen Zhao, Shen Gao, Shuo Shang
- 发布：2026-11-30；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
