---
title: "EmbeddingProstate: A Unified Model Integrating Diagnostic, Spatial, and Semantic Representations for Prostate MRI"
description: "Training examples for prostate MRI are scattered across institutions, tasks, and training objectives."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.35785) · [PDF](https://arxiv.org/pdf/2611.35785)

## 一句话摘要

Training examples for prostate MRI are scattered across institutions, tasks, and training objectives.

## 为什么值得关注

待编辑增强。

## 摘要原文

Training examples for prostate MRI are scattered across institutions, tasks, and training objectives. A segmentation model is trained on the exams with lesion masks, a classification model on the exams labeled for clinically significant prostate cancer (csPCa), and an image-report model on the exams with reports, which leaves several specialist models, each optimized on its own data, and a radiologist needs all of them to read one exam. Hence, we investigate whether the same training examples can instead produce one model that matches or even beats each specialist. We present EmbeddingProstate, a unified model for prostate MRI distilled from three specialists, which performs csPCa classification, lesion segmentation, and image-report retrieval with a single encoder. In addition, we introduce Teacher-Residual Supervision, which reduces the uneven overfitting across tasks that occurs when ground-truth labels are added to distillation. Extensive experiments on prostate MRI from three hospitals and two public datasets (PI-CAI and PROMIS) show that EmbeddingProstate matches the specialists in csPCa classification and lesion segmentation, with average gains of 2.5% in AUROC and 3.4% in Dice, and improves image-to-report R@10 by 27.4%. As a foundation model, its frozen encoder also outperforms five public encoders on three external datasets, with an average gain of 18.4% in linear-probe csPCa AUROC over the best of them. To our knowledge, EmbeddingProstate is both the first foundation model for prostate MRI and the first model specifically developed for image-report alignment in prostate MRI. We will publicly release the code and pretrained weights upon acceptance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhonghao Liu, Hanxue Gu, Yu-Dong Zhang, Jie Bao, Kang Wang, Yang Yang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
