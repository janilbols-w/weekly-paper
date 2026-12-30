---
title: "In Search of Lost Consistency in Dataset Distillation"
description: "Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43762) · [PDF](https://arxiv.org/pdf/2612.43762)

## 一句话摘要

Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost. This would make hyperparameter optimization and neural architecture search feasible even for increasingly large foundation models. Recent DD methods report impressive accuracy, but does dataset distillation truly deliver on its promises? We argue that accuracy alone is insufficient. Equally crucial is consistency, the extent to which distilled data rank hyperparameters or architectures as the full dataset does. To study this, we introduce the Dataset Distillation Testbed (DataDistillBed), which spans 13 DD methods, five datasets up to ImageNet-1K, and diverse hyperparameter configurations and convolutional architectures. Our results show that DD delivers on its promises only in part. At matched training budgets, distilled data do not yet replace the full dataset. As proxies for search, however, they rank training hyperparameters largely as the full dataset does (median Spearman correlation 0.83 at 50 images per class), though architectures less faithfully (0.52). Case studies that use DD to retrace the design of ConvNeXt and EfficientNet show its practicality and limitations. We further analyze how consistency relates to accuracy, compression ratio, training cost, and individual hyperparameters. Building on these findings, we design a search strategy that uses distilled data as a cheap first stage and matches the strongest full-data baselines at about half of the simulated search-stage cost. Because accuracy depends strongly on training hyperparameters, we also propose an evaluation protocol that compares DD methods under shared, randomly drawn training configurations and reports consistency alongside accuracy. We hope that the release of DataDistillBed will catalyze more rigorous, reproducible, and practically effective DD methods.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dingcheng Duan, Haoyang Liu, Weichen Zhou, Kaijie Zhu, Yilin Xia, Nuno Vasconcelos, Yijiang Li
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
