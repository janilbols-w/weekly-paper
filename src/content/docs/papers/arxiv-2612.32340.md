---
title: "Knowledge-Guided On-Policy Self Distillation for Medical MLLMs Continual Learning"
description: "Medical multimodal large language models (MLLMs) need continuous adaptation to emerging clinical tasks while preserving previously acquired capabilities, yet collecting high-quality trajectories and designing explicit rewards remain difficult."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.32340) · [PDF](https://arxiv.org/pdf/2612.32340)

## 一句话摘要

Medical multimodal large language models (MLLMs) need continuous adaptation to emerging clinical tasks while preserving previously acquired capabilities, yet collecting high-quality trajectories and designing explicit rewards remain difficult.

## 为什么值得关注

待编辑增强。

## 摘要原文

Medical multimodal large language models (MLLMs) need continuous adaptation to emerging clinical tasks while preserving previously acquired capabilities, yet collecting high-quality trajectories and designing explicit rewards remain difficult. On-policy self distillation (OPSD) enables continual learning by supervising the model on trajectories generated via its own evolving policy without complex reward design, but the effectiveness depends on the quality of the teacher-side privileged signal. In this work, we observe that the challenge in OPSD-based medical MLLMs continual learning is not simply to provide more medical context, but to construct privileged knowledge conditions that yield reliable teacher supervision on uncertain student-generated trajectories. With this insight, we propose knowledge-guided on-policy self distillation for medical MLLMs continual learning (MedKgSD), a reward-free and external-teacher-free framework that uses biomedical knowledge graphs to construct training-time privileged knowledge conditions for on-policy self-distillation. For each new task, MedKgSD builds a KG-induced task-level concept space and derives sample-specific privileged conditions from biomedical knowledge relations to interpret student-visited states under structured medical context. Since KG-derived conditions can be noisy or mismatched, we introduce token-selective entropy calibration to identify reliable teacher signals on informative student states and distills the calibrated teacher behavior along student-generated trajectories. This converts structured medical relations into dense on-policy supervision for new-task adaptation, with prior-policy distillation further reducing the forgetting of previous capabilities. Experiments across multiple medical MLLM backbones demonstrate that MedKgSD improves the adaptation-retention trade-off in continual medical adaptation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Pingyi Miao, Xianlai Chen, Yunbo Wang, Wei Tan, Taixiang Li, Yuxin Peng
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
