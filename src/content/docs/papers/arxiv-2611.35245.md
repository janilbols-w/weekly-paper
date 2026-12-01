---
title: "Inference-Time Weak-to-Strong Transfer for Efficient Distillation"
description: "Weak-to-strong on-policy distillation can improve larger language models using guidance from smaller teachers, but identifying useful guidance often requires repeated student training."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.35245) · [PDF](https://arxiv.org/pdf/2611.35245)

## 一句话摘要

Weak-to-strong on-policy distillation can improve larger language models using guidance from smaller teachers, but identifying useful guidance often requires repeated student training.

## 为什么值得关注

待编辑增强。

## 摘要原文

Weak-to-strong on-policy distillation can improve larger language models using guidance from smaller teachers, but identifying useful guidance often requires repeated student training. We study inference-time weak-to-strong transfer to evaluate candidate guidance through student responses before updating model parameters. Using the closed-form policy of a KL-regularized distillation objective, we apply weak-teacher guidance directly during generation with frozen models. Its performance follows the trends of trained Direct-OPD students across teacher checkpoints, enabling efficient comparison of supervision sources. We then develop inference-time-guided rejection fine-tuning (IT-RFT), which uses verified responses from this policy to train a student that subsequently runs on its own. Across math, code, and instruction following, IT-RFT achieves competitive or higher performance than OPD baselines while requiring up to $7.3\times$ fewer GPU-hours in mixed-domain distillation. The same weak teachers transfer across student scales, and their student-conditioned responses yield stronger fine-tuning results than responses generated directly by more capable models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuxiao Yang, Shangzhe Li, Tianrun Yu, Kaixiang Zhao, Taylor W. Killian, Weitong Zhang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
