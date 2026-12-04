---
title: "FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning"
description: "Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2611.41732) · [PDF](https://arxiv.org/pdf/2611.41732)

## 一句话摘要

Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data.

## 为什么值得关注

待编辑增强。

## 摘要原文

Personalized federated fine-tuning of large language models calls for adaptation to heterogeneous client tasks together with reliable uncertainty estimates under limited local data. Existing personalized federated low-rank adaptation (LoRA) methods expose only a single level of cross-client locality, average the LoRA factors $A$ and $B$ identically despite their structural asymmetry, and return point estimate adapters whose predictions remain poorly calibrated. To address these limitations, we propose FLAME, a Federated Laplace-Aligned Mixture of Experts whose three design choices are each grounded in the geometry of the learned parameter space. To capture hierarchical locality across client adaptations, FLAME jointly routes among self, intra-cluster, and cross-cluster experts, with the trainable individual expert active in every forward pass. To resolve the LoRA basis ambiguity that Euclidean aggregation introduces, FLAME aligns the input-side factor $A$ on the Grassmann manifold and keeps the output-side factor $B$ in Euclidean space, where the entry-level task-specific signals live. For calibrated per-client predictive distributions, FLAME fits a local post-hoc Kronecker-factored Laplace posterior over each client's individual expert, leaving training and communication untouched. We further establish a non-asymptotic convergence guarantee for FLAME and show that the Grassmannian aggregator tightens the aggregation-drift more than Euclidean averaging. Experimental results across $12$-client MCQA classification benchmark and $8$-client FLAN NLG benchmarks spanning IID, cross-dataset, and label-skew heterogeneity show that FLAME consistently improves both accuracy and calibration (ECE, NLL) over all baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: mixture of experts
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haotian Xiang, Heng Zhang, Ping Xu, Qin Lu
- 发布：2026-11-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
