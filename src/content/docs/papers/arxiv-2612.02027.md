---
title: "Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees"
description: "Multi-stage LLM routing reduces serving cost by deciding after each model call whether to commit the current answer, continue to another model, or defer to a human."
---

**评分：49/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2612.02027) · [PDF](https://arxiv.org/pdf/2612.02027)

## 一句话摘要

Multi-stage LLM routing reduces serving cost by deciding after each model call whether to commit the current answer, continue to another model, or defer to a human.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-stage LLM routing reduces serving cost by deciding after each model call whether to commit the current answer, continue to another model, or defer to a human. Existing cost-aware routers lack finite-sample deployment guarantees, whereas risk-control methods certify prespecified policy families and typically treat cost only post hoc. Consequently, they may spend expensive model calls on queries unlikely to benefit from escalation and cannot directly minimize cost under explicit deployment constraints. To address this gap, we introduce Boundary-Adaptive Bellman Routing (BABR), a certified constrained-control framework for minimizing expected trajectory cost over finite acyclic model graphs under joint selective-risk and minimum-automation-coverage constraints. Its central principle is that routing should depend not only on the current-answer risk, but also on whether any legal continuation is worth its trajectory cost. BABR turns this principle into certified trajectory-level control: using action costs and downstream continuation values, it determines when to commit, which legal successor to invoke, and when to defer, while providing independent finite-sample certification of the selected policy for selective risk and minimum automation coverage. We further establish theoretical guarantees for policy structure, within-class population cost near-optimality, and joint finite-sample deployment validity. To the best of our knowledge, BABR is the first framework to combine post-call trajectory-cost optimization with finite-sample guarantees on both constraints. Across all evaluated settings, BABR outperforms strong topology-matched baselines in paired trajectory cost while preserving a certified operating region comparable to, and often larger than, those of the baselines. Code is available at https://github.com/XLIAaron/BABR.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: cost optimization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Xueyang Li, Naihao Xu, Gelei Xu, Ching-Hao Chiu, Kun Huang, Danny Z. Chen, Yiyu Shi
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/XLIAaron/BABR](https://github.com/XLIAaron/BABR)
- 阅读深度：metadata
