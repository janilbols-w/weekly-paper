---
title: "Adaptive Sequence Modeling for Progressive Emergency Medical Service Protocol Prediction Under Streaming Information"
description: "Emergency Medical Technicians (EMTs) must select treatment protocols under time and cognitive constraints as patient information accumulates."
---

**评分：40/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2611.38357) · [PDF](https://arxiv.org/pdf/2611.38357)

## 一句话摘要

Emergency Medical Technicians (EMTs) must select treatment protocols under time and cognitive constraints as patient information accumulates.

## 为什么值得关注

待编辑增强。

## 摘要原文

Emergency Medical Technicians (EMTs) must select treatment protocols under time and cognitive constraints as patient information accumulates. Existing Emergency Medical Services (EMS) prediction systems typically evaluate completed records, leaving early-stage protocol discrimination and progressive evidence accumulation underexplored. We present a framework for progressive EMS protocol prediction and matched-evidence evaluation. Progressive Clinical Feature Learning (PCFL) formulates protocol ranking across six cumulative, workflow-informed stages. Stage-wise Ensembles for Temporal Pooling (STEP) integrates current-stage, earlier-stage, and modality-specific predictions through cross-fitted logarithmic pooling and confidence-conditioned Temporal Feature Aggregation (TFA). Staged-Evidence Prompting (SEP) enables fair comparisons with large language models (LLMs) under identical stage-specific observability. The Dispatch--Protocol Confidence Score (DPCS) explores contextual reliability through stage-dependent tiers derived from validation protocol recall and dispatch-conditioned accuracy. Across 82 protocols in the 2024 National Emergency Medical Services Information System (NEMSIS) dataset, accuracy increases from 20.72\% top-1 (38.34\% top-3) at dispatch to 59.31\% top-1 (79.82\% top-3) after provider impressions, with structured predictors outperforming zero-shot and few-shot LLMs at every stage. Controlled experiments demonstrate late-stage pooling gains over three-seed ensembles across seed replications, cross-year transfer, and timing-restricted vitals, while twelve-seed joint ensembling achieves comparable accuracy and adaptive gating improves log-likelihood. DPCS stratifies observed accuracy, although posterior confidence provides stronger error detection. These findings inform the design of progressive clinical decision support under evolving information availability.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Pasan Dineth Gunawardena, Liuyi Jin, Radu Stoleru, Michael Middleton
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
