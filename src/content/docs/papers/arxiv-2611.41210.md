---
title: "SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications"
description: "A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2611.41210) · [PDF](https://arxiv.org/pdf/2611.41210)

## 一句话摘要

A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit.

## 为什么值得关注

待编辑增强。

## 摘要原文

A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit. Existing resources align only part of that unit: a published chart is paired with a caption, a data table, or code, while the finding it supports is left outside the instance. To align the unit as a whole, we introduce SciChartAlign, a dataset of 4,342 charts from 2,336 published NLP papers that aligns each source chart and caption with a reconstructed data table, executable Python code, rendered chart, visual style metadata, and an author-written finding. Paper-native components are kept distinct from metadata proposed by three multimodal large language models and curated by human experts for visual fidelity and chart-finding consistency. External evaluation reproduces the curated rendered chart with 0.812 accuracy, and 83.19% of non-selected candidate findings are semantically covered by the curated finding. Across chart data extraction, chart explanation, and retrieval-augmented chart-to-code generation, dataset examples improve chart-to-table extraction and caption-style explanation, and retrieving findings together with code attains the highest LLMScore (0.7624) and the lowest execution error rate (0.1295). SciChartAlign thus aligns reproducible visual evidence with author-written messages in published NLP papers.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hyeonseok Kang, Hyuk Namgoong, Jaewon Heo, Sangkeun Jung
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
