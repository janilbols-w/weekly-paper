---
title: "CausalOPD: First-Wrong-Step Curriculum Online Process Distillation for Causal Chain Reasoning"
description: "Many critical reasoning tasks, including clinical diagnosis, legal judgment reasoning, and industrial fault diagnosis, share a common structure: a causal attribution is reached through a step-dependent chain in which each stage constrains the next."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2608.03673) · [PDF](https://arxiv.org/pdf/2608.03673)

## 一句话摘要

Many critical reasoning tasks, including clinical diagnosis, legal judgment reasoning, and industrial fault diagnosis, share a common structure: a causal attribution is reached through a step-dependent chain in which each stage constrains the next.

## 为什么值得关注

待编辑增强。

## 摘要原文

Many critical reasoning tasks, including clinical diagnosis, legal judgment reasoning, and industrial fault diagnosis, share a common structure: a causal attribution is reached through a step-dependent chain in which each stage constrains the next. An early error propagates through the chain, and a correct conclusion reached via invalid reasoning evades outcome-only evaluation. Large language models excel at such multi-step causal reasoning, yet privacy, latency, and controllability requirements motivate distilling them into locally deployable small models. Standard trajectory-imitation methods do not correct process-level errors on the student's own rollout distribution, allowing early-stage mistakes to compound through the causal chain. We propose CausalOPD, a curriculum online process distillation framework for step-dependent causal reasoning. CausalOPD first cold-starts the student with reasoning trajectories from a knowledge-augmented teacher grounded in domain-specific causal rules, entity relationships, and structural constraints. The student then generates on-policy trajectories on training cases; the teacher localizes the first wrong step, the earliest transition that verifiably contradicts the available knowledge constraints. From the verified prefix and localized error, short-horizon reinforcement learning targets the failure rather than re-optimizing the entire response. A causal-stage curriculum progressively advances the training focus from evidence-level through mechanism-level to conclusion-level error repair, following the order in which errors propagate through the causal chain. Across three domains, CausalOPD improves average path correctness by 23.4 percentage points over API-compatible sequence-level OPD and reduces the right-label-wrong-reasoning (RLWR) rate from 15.7% to 4.4%. The 8B students reach 83.16% mean path correctness versus 71.36% for Claude Sonnet 4.6.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jian Zhang, Bingyi Wang, Yizhi Liu
- 发布：2026-08-04；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
