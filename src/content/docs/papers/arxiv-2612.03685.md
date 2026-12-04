---
title: "Is High-Bandwidth Flash Cost-Effective? A Cross-Layer Analysis of When and Where It Pays Off in LLM Serving"
description: "As model sizes and context lengths grow, high-bandwidth flash (HBF) offers a promising solution to the capacity demands of large language model (LLM) serving."
---

**评分：40/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.03685) · [PDF](https://arxiv.org/pdf/2612.03685)

## 一句话摘要

As model sizes and context lengths grow, high-bandwidth flash (HBF) offers a promising solution to the capacity demands of large language model (LLM) serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

As model sizes and context lengths grow, high-bandwidth flash (HBF) offers a promising solution to the capacity demands of large language model (LLM) serving. Compared with HBM, HBF offers comparable bandwidth at a lower cost per bit. However, the extent to which these storage cost advantages translate into inference cost savings remains unclear. Evaluating the economic benefits of HBF necessitates a cross-layer analysis of its impact on serving. Existing studies give limited attention to cost-effectiveness, either adopt coarse HBF abstractions or time-consuming event-driven models, and focus on isolated architectures or scenarios. This compromises fair comparisons, limits accurate and efficient modeling to support cost analysis, and leaves the multi-level design space underexplored. To address this gap, this work proposes HBFCostSim, a cross-layer framework for cost analysis in HBF-augmented LLM serving. The proposed cost model quantifies capital expenditure per token, accounting for SLO-constrained throughput, acquisition cost, lifetime, and residual value. HBFCostSim integrates native vLLM scheduling, diverse architectures and data placements, and an efficient behavioral HBF model capturing internal flash mechanisms. With the modeling of scheduling-execution feedback and detailed flash behaviors, the framework achieves average errors of 2.01% against GPU measurements and 5.10% against an in-house event-driven HBF model. Multi-level exploration of HBF organization, architecture designs, and system provisioning provides design insights from an economic perspective.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Taixin Li, Yuhan Que, Tianyu Liao, Zekai Chen, Xiangqi Dong, Yu Wang, Huazhong Yang, Xueqing Li
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
