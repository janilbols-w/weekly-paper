---
title: "Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation"
description: "On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.36522) · [PDF](https://arxiv.org/pdf/2612.36522)

## 一句话摘要

On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures, and protocols. Costly specialist-teacher training and multi-domain rollouts further motivate a shared basis for comparison. To bridge this gap, we benchmark 10 representative methods across six domains and three model sizes, covering standard OPD baselines, single-teacher OPD methods applied to MOPD, and dedicated MOPD methods. Our study spans 14 benchmarks and 450 checkpoint evaluations, totaling 12,915.4 recorded TPU-hours. Our evaluation yields three main findings. First, basic MOPD with standard OPD objectives already approaches the teacher composite reference, leaving limited room to improve final accuracy. Second, similar final scores mask substantial differences in convergence speed, training stability, and multi-teacher compute cost. Third, near-identical single-turn performance contrasts with sharp divergence and severe degradation on multi-turn agentic tasks. We will release all code, specialist teacher models, and evaluation pipelines, and hope this unified platform helps researchers focus more on practical MOPD beyond single-teacher settings.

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

- 作者：Linhao Zhong, Huanyi Zheng, Liyang Li, Xuehao Wang, Duochao Shi, Haokai Zhang, Jiuhe Shu, Xiaoman Li, Hao Chen, Jingdong Chen, Chunhua Shen
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
