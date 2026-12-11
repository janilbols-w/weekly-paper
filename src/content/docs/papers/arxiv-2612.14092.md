---
title: "Instruction Distillation for Startup Pitch Ranking: LLMs as a Scalable First-Pass Filter"
description: "Expert committees are the bottleneck of early-stage venture screening, and a large language model (LLM) can relieve them as a first-pass filter only if it judges pitches as the committee does."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.14092) · [PDF](https://arxiv.org/pdf/2612.14092)

## 一句话摘要

Expert committees are the bottleneck of early-stage venture screening, and a large language model (LLM) can relieve them as a first-pass filter only if it judges pitches as the committee does.

## 为什么值得关注

待编辑增强。

## 摘要原文

Expert committees are the bottleneck of early-stage venture screening, and a large language model (LLM) can relieve them as a first-pass filter only if it judges pitches as the committee does. Nobody can tell it how. Even where a rubric is written down, experts judge by criteria and scales of their own, which they hold implicitly. We show that an LLM can distill these implicit criteria and scales from the committee's raw reviews, and that a small sample is enough. The LLM reads the reviews beside the pitches they judge and writes down the criteria the reviews share and what each score means, with no expert asked to state either; we call this instruction distillation. At one venture fund, an LLM distilled the reviews of just thirty-five one-minute pitches into four criteria on a single page. Two LLMs instructed with that page ranked the same pitches in line with the committee: their agreement at the top of the list scored 0.92 out of 1, where a random order scores 0.63. The fund then put the page into production, where an LLM reading pitches ahead of the experts held back nearly half of the 110 it read. A filter this simple costs a few cents per pitch, and with it the same experts can screen almost twice as many startups.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mikhail L. Arbuzov, Lee Mosbacker
- 发布：2026-12-08；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
