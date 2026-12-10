---
title: "Recovery, Transfer and Forgetting with On-Policy Distillation"
description: "On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.13544) · [PDF](https://arxiv.org/pdf/2612.13544)

## 一句话摘要

On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers. Yet little is known about what a student actually inherits from its teacher with OPD: how much of the teacher's expertise it acquires, how its skills change in domains it is not distilled on, and how both depend on the teacher. We present a rigorous study of OPD in a realistic experimental setting, that tests \emph{recovery} of the teacher's expertise in the distilled domain, \emph{transfer} of the teacher's expertise in domains the student never sees, and \emph{forgetting} of skills that neither the teacher nor the distillation data covers. Across two model families, three domains, RL and SFT teachers, and single and multi-teacher setups we find that students \emph{recover} over 95\% of the teacher's expertise; without seeing a single prompt from it, significantly but partially \emph{transfer} their teachers' expertise in other domains; and show no systematic \emph{forgetting}. We find \emph{recovery} is reached early and is maintained as training continues, \emph{transfer} grows with additional steps, and longer training does not cause \emph{forgetting}. We confirm that our findings hold for multi-teacher distillation, distillation from SFT teachers, and distilling across model sizes. We conclude that OPD is a sample-efficient and robust method, and practitioners can safely scale OPD without trading away students' other capabilities.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ashutosh Adhikari, Florian Strub, Tom Hosking
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
