---
title: "A note on conditional PAC-efficient reasoning in large language model routing"
description: "We study distribution-free performance loss control for model routing, motivated by overthinking in large language model reasoning."
---

**评分：38/100** · AI 基础设施 > 服务平台 > Gateway、路由与弹性

[论文原文](https://arxiv.org/abs/2512.03057) · [PDF](https://arxiv.org/pdf/2512.03057)

## 一句话摘要

We study distribution-free performance loss control for model routing, motivated by overthinking in large language model reasoning.

## 为什么值得关注

待编辑增强。

## 摘要原文

We study distribution-free performance loss control for model routing, motivated by overthinking in large language model reasoning. We show that pointwise validity forces nearly trivial routing at almost every unsafe input: the router must call the expert model with probability at least $1-\alpha$, where $\alpha$ bounds the calibration failure probability. Under marginal validity, a router can still choose the fast model with near certainty at rare unsafe inputs. We therefore introduce a restricted conditional formulation and construct a router that controls expected performance loss simultaneously on prespecified structured sets. Under separation and margin conditions, we bound excess expert-model usage over a threshold oracle by calibration and small-set costs. For finite families, we give an explicit calibration bound. Simulations show that group calibration can reduce worst-group risk with few extra expert calls. On MATH-500, the group binomial rule saved no calls at a $5\%$ loss tolerance because each subject had too few calibration examples.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: model routing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hao Zeng, Bingyi Jing
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
