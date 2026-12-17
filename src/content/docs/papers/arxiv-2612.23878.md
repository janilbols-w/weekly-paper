---
title: "Same Answer, Different Lesson: Defending On-Policy Distillation via Signal Decoupling"
description: "On-policy distillation (OPD) poses a growing threat to proprietary large language models (LLMs), as a student can efficiently imitate the teacher under per-token supervision on its own trajectories."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.23878) · [PDF](https://arxiv.org/pdf/2612.23878)

## 一句话摘要

On-policy distillation (OPD) poses a growing threat to proprietary large language models (LLMs), as a student can efficiently imitate the teacher under per-token supervision on its own trajectories.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) poses a growing threat to proprietary large language models (LLMs), as a student can efficiently imitate the teacher under per-token supervision on its own trajectories. Yet existing anti-distillation defenses target teacher outputs, leaving OPD's student-conditioned supervision underexplored. In this work, we address OPD protection in two components: First, we formulate OPD protection as a constrained adversarial optimization problem that decouples the teacher's prediction decision from the supervision signal exposed to the student, allowing the latter to be weakened while preserving the former. Second, we propose Selective Asymmetric Supervision Reshaping (SASR) to realize this objective at the OPD scoring interface. SASR consists of two key designs: 1) selective intervention, which focuses protection on positions with large teacher-student disagreement, 2) asymmetric reshaping, which modifies supervision according to the direction of the teacher-student gap. A decision-preserving projection further constrains the reshaped distribution to retain the teacher decision while controlling supervision distortion. Experiments across different teacher--student capacity settings and multiple OPD variants show that SASR consistently suppresses student performance, reducing accuracy by up to $7.26$ percentage points compared with the evaluated state-of-the-art defense. To our knowledge, SASR is the first defense to explicitly target student-conditioned supervision in OPD, addressing a previously underexplored protection surface.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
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

- 作者：Yufan Zhou, Suyun Zhao, Hong Chen, Cuiping Li
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
