---
title: "SeLMRoute: Probabilistic Semantic Evidence for Large Language Model Routing"
description: "Large language model (LLM) routing aims to select the most suitable model for each incoming query."
---

**评分：51/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2609.34736) · [PDF](https://arxiv.org/pdf/2609.34736)

## 一句话摘要

Large language model (LLM) routing aims to select the most suitable model for each incoming query.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) routing aims to select the most suitable model for each incoming query. Most existing routers learn this decision directly from query embeddings, model representations, preference data, or clusters of similar examples. Such approaches can be effective, yet the representation used for routing rarely states what a query actually requires. We introduce SeLMRoute, a routing framework that separates the extraction of candidate-independent semantic evidence from the learning of candidate performance and the application of deployment objectives. A decision model first evaluates a set of interpretable questions about the query, such as its reasoning requirements and use of external knowledge, with each judgment retained as a probability distribution. The resulting probabilistic semantic state is used by a lightweight supervised router to estimate candidate model performance. Routing objectives are applied afterwards, so the same state supports performance-oriented and cost-aware decisions. On LLMRouterBench (15 datasets, 20 models, 11,481 queries), SeLMRoute achieves an average accuracy of $72.08 \pm 0.45$%, while grouped five-fold out-of-fold evaluation reaches 72.64%, compared with 69.23% for the strongest fixed candidate. Under identical partitions, SeLMRoute matches or exceeds the Avengers and nearest neighbor routers, as well as dense, lexical, and task-family representations, in mean accuracy. Probability mass helps most on semantically uncertain queries, and accuracy tracks decision model quality across four backends. In a separate 13-model performance-cost setting, SeLMRoute improves performance in all five grouped splits, with a mean PerfGain of 2.66%, while semantic extraction adds about 0.2% to candidate cost. Our code is available at https://github.com/Indigma-Innovations/SeLMRoute.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model routing
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Vasilis Perifanis, Nikolaos Pavlidis, Symeon Symeonidis
- 发布：2026-09-28；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Indigma-Innovations/SeLMRoute](https://github.com/Indigma-Innovations/SeLMRoute)
- 阅读深度：metadata
