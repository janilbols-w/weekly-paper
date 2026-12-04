---
title: "MeditronFO: An Auditable Pipeline for Clinical LLMs"
description: "Clinical decision-support LLMs are either proprietary or open-weight, without the training data and development pipelines required for end-to-end reproducibility and auditing."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2605.16215) · [PDF](https://arxiv.org/pdf/2605.16215)

## 一句话摘要

Clinical decision-support LLMs are either proprietary or open-weight, without the training data and development pipelines required for end-to-end reproducibility and auditing.

## 为什么值得关注

待编辑增强。

## 摘要原文

Clinical decision-support LLMs are either proprietary or open-weight, without the training data and development pipelines required for end-to-end reproducibility and auditing. We investigate how much of the gap between fully-open and open-weight clinical specialists is closeable under full-openness constraints. We introduce MeditronFO (Meditron Fully Open), to our knowledge, the first fully-open pipeline for clinical LLM finetuning. The pipeline creates three new synthetic datasets (340k QA pairs) from clinician-authored adversarial vignettes, clinical practice guidelines and public medical QA, using open-weight gpt-oss-120b for rejection-sampling distillation with pass@8, with generation prompts co-authored by a panel of four clinicians. We apply the pipeline to five fully-open base models from three families and one open-weight control (Gemma-3-27B). On the average of five medical benchmarks, Apertus-70B-MeditronFO reaches 54.56\%, against 48.35\% for Apertus-70B-Instruct and 63.75\% for MedGemma-27B, closing 40\% of the gap; the Gemma-3-27B-MeditronFO control reaches 58.65\%. We also introduce AutoMOOVE, an automated open-ended clinician preference benchmark, whose judgments agree with blinded clinicians' preferences ($\kappa = 0.564$). The Gemma-3-27B-MeditronFO control is level with or ahead of MedGemma-27B on this benchmark (57.1\% win rate under a three-judge majority vote, above parity under two of three judges). We release the data, code and model weights as public artifacts.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xavier Theimer-Lienhard, Vadim El Guedj, Mushtaha El-Amin, Fay Elhassan, Sahaj Vaidya, Kristina Keitel, David Sasu, Lars Klein, Mary-Anne Hartley
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
