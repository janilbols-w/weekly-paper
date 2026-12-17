---
title: "Can a weight editor still identify its target after quantization?"
description: "A language model can keep every tested answer after compression while losing the information a particular editor needs to decide whom to update."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.23086) · [PDF](https://arxiv.org/pdf/2612.23086)

## 一句话摘要

A language model can keep every tested answer after compression while losing the information a particular editor needs to decide whom to update.

## 为什么值得关注

待编辑增强。

## 摘要原文

A language model can keep every tested answer after compression while losing the information a particular editor needs to decide whom to update. We study corrections that identify an employee by a previous assignment. A valid move requires exactly one holder. We encode site counts in a single existing projection and prove that, under a span condition, a rank-one perturbation can change the inferred counts while preserving every logit along fixed transcripts. We derive an integer uniqueness test and a sharp worst-case bound for concentrating the count response into one column during storage. On 48 new panels, a direct readout restores all decision triples for Qwen2.5-3B-Instruct after four-bit rounding. On SmolLM2-135M-Instruct, the same readout passes no panel with a dense probe and all 48 with a coordinate probe. The model also answers correctly for both movers on 29 panels. In a separate 32-panel SmolLM2 experiment, a storage-only reflection preserves all outward and return decisions on every panel, compared with none for an angle-matched random reflection. Stochastic rounding also preserves every decision cycle. Only ten aligned panels recover all four mover answers, and none recovers every person's answers across the cycle. These results separate the information required to authorize an edit from the information required to generate its consequences.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dekun Yang
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
