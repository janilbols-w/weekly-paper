---
title: "Matching Rates and Optimal Allocation for Federated Probe-Logit Distillation under Heterogeneous Bandwidth Budgets"
description: "Large language models need vast training data, yet in medicine, finance, and government, the data cannot leave the site that holds it, leaving each site with a small local model."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2605.29642) · [PDF](https://arxiv.org/pdf/2605.29642)

## 一句话摘要

Large language models need vast training data, yet in medicine, finance, and government, the data cannot leave the site that holds it, leaving each site with a small local model.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models need vast training data, yet in medicine, finance, and government, the data cannot leave the site that holds it, leaving each site with a small local model. Federated distillation, an emerging remedy, shares neither data nor model weights: each site reports its model's log-probabilities (logits) on a public set of probe inputs, and a server averages them and trains one global model on the average. Such systems are already built, but without statistical guarantees; this paper supplies them for the method's unavoidable cost: the uplink carries few bits, so logits must be quantized. Accuracy is Kullback-Leibler risk, expressed in the quantities an operator controls: $K$ sites, $V$ response categories, and $B$ bits per site per input. For quantize-and-average protocols, the communication term has exact order $K^{-1}2^{-2B/V}$, with matching upper and lower bounds, and refining residuals across rounds improves it geometrically. Unequal links call for a closed-form water-filling allocation of a fixed budget, using scale information the messages already carry. Over arbitrary encoders, the rate is governed by the total budget $KB$ instead, which quantifies the price of averaging. In a seven-model GPT federation, the allocation rule cuts perplexity by 27.8% at the tightest budget.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Prasanjit Dubey, Xiaoming Huo
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
