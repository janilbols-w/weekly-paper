---
title: "TACO: Ternary Absolute-max Column-wise One-sparse Optimizer for LLM Fine-Tuning"
description: "Full-parameter fine-tuning of large language models (LLMs) incurs substantial optimizer state memory overhead, limiting the model sizes that fit on modern GPUs."
---

**评分：43/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2610.02199) · [PDF](https://arxiv.org/pdf/2610.02199)

## 一句话摘要

Full-parameter fine-tuning of large language models (LLMs) incurs substantial optimizer state memory overhead, limiting the model sizes that fit on modern GPUs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Full-parameter fine-tuning of large language models (LLMs) incurs substantial optimizer state memory overhead, limiting the model sizes that fit on modern GPUs. Existing approaches either compress optimizer state, abandon first-order gradients, or change the update geometry while retaining dense state. The recently introduced Muon optimizer reduces optimizer memory through matrix-valued updates. Still, its geometry differs from AdamW and can lead to performance degradation when fine-tuning AdamW-pretrained models. To reduce optimizer memory while preserving competitive downstream accuracy and computational efficiency in LLM fine-tuning, we propose Ternary Absolute-max Column-wise One-sparse optimizer, or TACO, which follows Muon's operator-norm steepest-descent view but takes the geometric route further. TACO computes the exact steepest-descent direction under a dimension-normalized $1 \to 1$ operator norm by selecting the sign of the largest magnitude entry in each column of two-dimensional weight matrices. This retains first-order gradients while making optimizer state memory nearly negligible. Our practical TACO optimizer maintains only a small set of low precision gradient components per column, reducing persistent optimizer state by $174\times$ relative to AdamW8bit (from $27.7$ GB to $0.16$ GB) and peak training memory by $2.9\times$ (from $80.6$ GB to $27.5$ GB) on OPT-13B, while achieving comparable accuracy, $1.75\times$ higher throughput than AdaLOMO, and up to $458\times$ lower collective input payload in multi-GPU distributed training. TACO further enables full-parameter fine-tuning of 30-32B-parameter models on a single 80 GB H100 GPU across multiple model families and tasks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jichao Jiang, Cristian McGee, El Houcine Bergou, Hanqin Cai, Aritra Dutta
- 发布：2026-10-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Jichao2357/TACO_optimizer](https://github.com/Jichao2357/TACO_optimizer)
- 阅读深度：metadata
