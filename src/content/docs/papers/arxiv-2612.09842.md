---
title: "Grounding Foundation Priors: Trustworthy Low-Label Brain Tumour Segmentation via Target-Support Regularization"
description: "Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budge"
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.09842) · [PDF](https://arxiv.org/pdf/2612.09842)

## 一句话摘要

Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budge

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budgets. Existing adaptation frameworks rely on compute-intensive adapter fine-tuning or interactive multi-prompt distillation, undermining accessibility in resource-constrained clinical settings. We investigate the zero-adaptation overhead regime: leveraging an out-of-the-box, strictly frozen SAM as an offline auxiliary supervision prior to train a lightweight, task-adaptive student model. To prevent the student from inheriting off-target hallucinations and false-positive segmentations, we introduce TS-DiceCE (Target-Support Dice and Cross-Entropy), a differentiable objective that balances overlap across target connected components while penalizing predicted probability mass outside target support regions. Evaluated under strict patient-wise partitions on the LGG brain MRI benchmark to eliminate slice-level data leakage, our framework achieves a mean Dice of 0.898 and an HD95 of 12.4mm with only 20 labeled slices, outperforming supervised baselines and semi-supervised methods. A 2 x 2 factorial decomposition reveals that frozen foundation pseudo-supervision yields a major leap under extreme label scarcity (+0.221 Dice at 1 slice), while target-support regularization prevents error propagation and refines boundary accuracy across all budgets. Cross-dataset validation on MSD Task 01 confirms consistent relative gains (+4.1% Dice) without hyperparameter retuning, establishing a reproducible, compute-efficient paradigm for annotation-scarce biomedical imaging.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 8 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Manisha Saha, Soupik Chowdhury, Kalpita Dutta
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
