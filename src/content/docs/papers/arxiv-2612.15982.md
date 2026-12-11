---
title: "Refit: Model- and Workload-Driven Reconfiguration of Cross-Vendor Clusters for Cost-Efficient LLM Serving"
description: "Large language model (LLM) serving increasingly runs on cross-vendor clusters."
---

**评分：40/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](http://arxiv.org/abs/2612.15982v1) · [PDF](https://arxiv.org/pdf/2612.15982v1)

## 一句话摘要

Large language model (LLM) serving increasingly runs on cross-vendor clusters.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) serving increasingly runs on cross-vendor clusters. Existing work focuses on optimizing the model deployment on these clusters to maximize LLM serving performance. However, existing clusters are rarely configured for the model and workload they serve, which makes it hard to maximize serving cost-efficiency even with an optimized model deployment. There are two investment paths to reconfigure an existing cross-vendor cluster: (i) adding or removing accelerator chips and (ii) upgrading or downgrading the interconnect links connecting existing accelerator chips. We characterize both paths on cross-vendor clusters, demonstrating how the benefit of each path varies across models and workloads and how the two paths interact. This motivates model- and workload-driven reconfiguration of existing cross-vendor clusters, jointly adjusting accelerator chips and interconnect links to maximize serving cost-efficiency, and informs the configuration of future cross-vendor clusters. We therefore introduce Refit, a cluster reconfiguration framework that takes a target model, its workload, an existing cross-vendor cluster, and an investment budget, and returns the reconfiguration that maximizes serving cost-efficiency. Refit prices both investment paths in one currency with a cost model, simulates each candidate reconfiguration, and selects the reconfiguration and its model deployment with a two-level scheduling algorithm. Across two models and three workloads on two cross-vendor clusters of NVIDIA and AMD GPUs, Refit improves serving cost-efficiency by 45% on average (up to 70%) over the optimized model deployment on the existing cross-vendor cluster, by 12% on average (up to 38%) over adjusting accelerator chips alone, and by 34% on average (up to 64%) over adjusting interconnect links alone.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Youhe Jiang, Ziming Mao, Jiayi Nie, Zeyu Cao, Taiyi Wang, Haoran Wu, Hanzhang Shen, Rika Antonova, Robert Mullins, Yi Xu, Binhang Yuan, Fangcheng Fu, Aakanksha Chowdhery, Adnan Aziz, Ion Stoica, Eiko Yoneki
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
