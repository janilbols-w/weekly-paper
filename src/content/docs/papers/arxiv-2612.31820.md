---
title: "Stronger, Yet Not Better: Demystifying Self-Distillation Initialization"
description: "On-policy self-distillation (OPSD) has emerged as a critical post-training paradigm for large language models (LLMs), providing token-level teacher supervision along the student's own rollouts."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.31820) · [PDF](https://arxiv.org/pdf/2612.31820)

## 一句话摘要

On-policy self-distillation (OPSD) has emerged as a critical post-training paradigm for large language models (LLMs), providing token-level teacher supervision along the student's own rollouts.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy self-distillation (OPSD) has emerged as a critical post-training paradigm for large language models (LLMs), providing token-level teacher supervision along the student's own rollouts. In this paper, we show that OPSD is highly sensitive to its initial checkpoint and the type of privilege information, which we jointly call initialization. Through hundreds of experiments across model scales, SFT checkpoints, and types of privilege information, we first challenge the common assumption that stronger students or teachers can lead to better distillation. We then proposed two proxies to select the initialization. The first is problem-level complementarity, which measures how much teacher outer performs the student. The second is the teacher-student divergence at each token. Interestingly, the role of divergence depends on the training stage: within a short SFT, low divergence reflects learnable supervision, but once the model overfits, it instead indicates that little new to learn. Based on these findings, we introduce an intervention for better initialization: Low-Divergence SFT (LD-SFT), which upweights the tokens with relatively lower student-teacher divergence. Experiments show that LD-SFT yields better OPSD than vanilla SFT, indicating that OPSD initializations should be chosen or shaped for downstream distillation rather than for accuracy. Code: https://github.com/LWang-Laura/OPSD_Initialization.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Leyao Wang, Rex Ying, Arman Cohan
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/LWang-Laura/OPSD_Initialization](https://github.com/LWang-Laura/OPSD_Initialization)
- 阅读深度：metadata
