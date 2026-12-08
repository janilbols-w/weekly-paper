---
title: "VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling"
description: "Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.07534) · [PDF](https://arxiv.org/pdf/2612.07534)

## 一句话摘要

Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-teacher on-policy distillation transfers complementary capabilities from domain-specialized large language model teachers into a single student. However, existing hard-routing methods supervise each trajectory with only one teacher, while exact teacher-pool aggregation requires inference cost that grows linearly with the pool size. We introduce VISTA, a routing-preserving importance-sampling framework for scalable multi-teacher on-policy distillation of large language models. VISTA formulates a domain-conditioned teacher-pool objective that retains the routed specialist as the primary supervisor while assigning a small aggregation mass to counterfactual teachers. To optimize this objective efficiently, VISTA always evaluates the routed teacher and estimates the remaining pool correction through an importance-weighted auxiliary-teacher query. By using the routed teacher as a control variate, VISTA yields a conditionally unbiased estimator of the detached exact-pool update while requiring only $(1+p)$ teacher evaluations in expectation, independent of the teacher-pool size. We further introduce a variance-adaptive proposal that allocates auxiliary-teacher queries according to historical teacher-score residuals, and establish a theoretical connection between these residuals and the directional discrepancy induced by hard routing. Experiments with three-specialist pools across three capability domains, three model families, five query probabilities, and four domain mixtures show that VISTA improves multi-domain capability integration, attaining 97.3% of exact-pool average recovery on Qwen2.5 with 1.50 versus 3 teacher evaluations per rollout.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Lingyuan Liu, Mengxiang Zhang
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
