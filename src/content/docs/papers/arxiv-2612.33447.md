---
title: "FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering"
description: "Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.33447) · [PDF](https://arxiv.org/pdf/2612.33447)

## 一句话摘要

Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost. Distilling this capability into a lightweight model is challenging: answer-only supervision does not guide local graph decisions, while single-path imitation is brittle because multiple answer-reaching trajectories can differ substantially in semantic quality. We propose FPD-KG, an LLM-scored Frontier Posterior Distillation framework for efficient KGQA. FPD-KG mines answer-reaching trajectories, uses a frozen LLM to assign graded semantic preferences over canonicalized trajectory units, and normalizes these preferences into a soft trajectory distribution. This distribution is projected onto the frontier actions and terminal candidates available to the student at inference time, providing supervision for both local reasoning decisions and complete candidate ranking. The resulting lightweight cross-encoder student performs standard inference without online LLM calls. For uncertain questions, an optional verifier can select only from the student's existing top-K candidates. Experiments on MetaQA, WebQSP, ComplexWebQuestions, and GrailQA demonstrate competitive KGQA performance with substantially lower inference latency and no online LLM cost during standard inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haihui Liu, Yanzeng Li, Jialun Zhong, Wenhua Wang, Tian Wang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
