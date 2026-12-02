---
title: "OOD Generalization using Confidence Aware Multi-Teacher Knowledge Distillation"
description: "Our project explores the challenge of OOD generalization in student models for two dominant cues -texture and shape- which often limit generalization in cue-conflict scenarios or under distributional shifts during image classification."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.41533) · [PDF](https://arxiv.org/pdf/2611.41533)

## 一句话摘要

Our project explores the challenge of OOD generalization in student models for two dominant cues -texture and shape- which often limit generalization in cue-conflict scenarios or under distributional shifts during image classification.

## 为什么值得关注

待编辑增强。

## 摘要原文

Our project explores the challenge of OOD generalization in student models for two dominant cues -texture and shape- which often limit generalization in cue-conflict scenarios or under distributional shifts during image classification. We propose a multi-teacher single-student knowledge distillation framework where each teacher model is explicitly biased towards a specific visual cue. By combining the strengths of diverse architectures, such as Convolutional Neural Networks (CNNs) for texture, Vision Transformers (ViTs) for shape, and other models for additional biases, the student model learns to integrate and balance these biases. The framework incorporates weighted ensembling of multiple teacher models and intermediate level KD, enabling effective knowledge transfer. The goal is to train a compact and efficient student model that balances these competing biases, rather than inheriting the dominant bias of a single teacher, achieving more consistent generalization across cue-conflict and out-of-distribution variants than any individual teacher or a naively-averaged multi-teacher baseline. This work aims to provide new insights into reconciling architectural diversity and bias-aware training in Machine Learning.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Abdullah Hashmat
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
