---
title: "CroTab: Cross-Rendering Self-Distillation for Robust Table Reasoning"
description: "Table reasoning is a core capability of large language models."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43552) · [PDF](https://arxiv.org/pdf/2612.43552)

## 一句话摘要

Table reasoning is a core capability of large language models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Table reasoning is a core capability of large language models. Tables in real-world applications come from many sources, so the same table can take many surface forms: it can be serialized in different ways, and its rows and columns reordered without changing its content. We refer to these surface forms as table renderings. However, prior studies find that models perform differently across renderings of the same table. Our systematic analysis reveals three observations: models exhibit clear performance gaps across renderings; these gaps stem from severe cross-rendering inconsistency, as a model is neither consistently correct nor consistently incorrect across renderings of one table; and their potential ceilings lie far above their actual performance. We further find that these capabilities are complementary, since samples answered incorrectly under one rendering are often answered correctly under another. This leads to our idea of letting the model learn from itself across renderings. We propose CroTab, a cross-rendering self-distillation framework that dynamically selects teachers for each sample, aligns only the answer and the evidence on the original table, and leaves the reasoning free. Averaged over four benchmarks, CroTab improves accuracy by 2.0 to 4.7 points and reduces answer inconsistency by 3.6 to 5.0 points over the strongest baseline on every backbone.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shenghao Ye, Wang Luo, Yue Yu, Yu Guo, Shuangwu Chen, Xiaobin Tan, Jian Yang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
