---
title: "Towards Multidimensional Span-Level Summarization Evaluation"
description: "Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10210) · [PDF](https://arxiv.org/pdf/2612.10210)

## 一句话摘要

Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are.

## 为什么值得关注

待编辑增强。

## 摘要原文

Automatic summarization metrics typically return a single holistic score, which reveals little about where errors occur, what type they are, and how severe they are. We introduce AutoSumMQM, an LLM-based metric that adapts the Multidimensional Quality Metrics (MQM) framework to summarization: given a source document and a summary, it identifies error spans and assigns each of them attributes such as type and severity. These annotations are then aggregated into faithfulness and overall quality scores. We further apply Minimum Bayes Risk (MBR) decoding to AutoSumMQM at inference time and propose MBR distillation, a fully unsupervised training method based on it. To meta-evaluate span-level outputs, we propose Span Error-Mass Agreement (SEMA), which measures agreement between predicted and human error annotations in span location, type, subtype, and severity. Across four benchmarks and two open-weight LLMs, AutoSumMQM is competitive with state-of-the-art metrics on faithfulness and overall quality while also providing span-level error feedback. MBR decoding and distillation further improve overall quality evaluation and span-level agreement. The code and models will be made publicly available once the paper is accepted.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Boxuan Lyu, Soichiro Murakami, Hidetaka Kamigaito, Peinan Zhang
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
