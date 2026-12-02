---
title: "Towards Robust Adaptation of Graph Foundation Models under Label Noise"
description: "Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.39660) · [PDF](https://arxiv.org/pdf/2611.39660)

## 一句话摘要

Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning. Under label noise, however, adaptation becomes particularly challenging: GFMs cannot reliably detect corrupted labels before adaptation, yet direct supervised fine-tuning on noisy data may distort the useful priors learned during pre-training. To address this issue, we propose Prototype-calibrated Adaptation with Collaborative Tuning (PACT), a teacher-student distillation framework in which a robust teacher distills guidance to the student, aided by prototypes derived from pre-trained GFM priors. Specifically, PACT first employs a parameter-efficient LoRA teacher, which is less prone to memorizing noisy labels, to provide stable supervision for a high-capacity student and thus prevent pre-trained GFM representations from being rapidly distorted during full fine-tuning. With these representations preserved, PACT further introduces a graph-aware prototype calibration module that constructs class prototypes from frozen representations for reliable sample selection and label correction. Extensive experiments on multiple benchmark datasets across diverse noise settings demonstrate the effectiveness and robustness of PACT.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Rui Zhao, Bin Shi, Bo Dong
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
