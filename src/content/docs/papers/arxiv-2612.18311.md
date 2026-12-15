---
title: "Routers Route Routers: Your MoE's Internal Router Is Secretly an External LLM Router"
description: "Model routing selects a model from a pool of candidates for each query to balance answer quality and inference cost."
---

**评分：49/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2612.18311) · [PDF](https://arxiv.org/pdf/2612.18311)

## 一句话摘要

Model routing selects a model from a pool of candidates for each query to balance answer quality and inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Model routing selects a model from a pool of candidates for each query to balance answer quality and inference cost. Current routers rely on training-free priors from pretrained models (e.g., text embeddings) or predictors trained on limited labeled routing data. Yet recent benchmarks show that even advanced routers can underperform the best single model. Prior studies have shown that mixture-of-experts (MoE) models activate different experts across tasks and domains. This observation motivates our central hypothesis: a MoE's internal router can itself serve as an external LLM router. Our experiments reveal three findings: (1) at the query level, routing patterns capture the capabilities a task requires, (2) at the response level, correct answers from different models elicit similar patterns of expert activation in deep MoE layers, and (3) at the model level, response routing patterns also reflect each model's writing style. More importantly, replacing text embeddings with MoE query routing patterns improves cost efficiency across all twelve advanced routers we evaluate. Building on these observations, we introduce MoE-as-a-Router (MoER), a model cascade that uses query routing patterns to select an initial model and response routing patterns to decide whether to call another. MoER outperforms all baselines at the best single model's cost on all four benchmarks, with average gains of 2.6--4.9 pp on the four ID splits and 1.7--3.4 pp on the three OOD splits. At 95% of the best single model's score, MoER saves 79.8% in generation and verification costs on average, exceeding their savings by 4.6--45.1 pp.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm router, model routing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jia Tang
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
