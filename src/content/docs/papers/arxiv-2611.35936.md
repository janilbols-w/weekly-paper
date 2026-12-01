---
title: "On-Policy Self-Distillation Does Not Require Verified Privileged Information"
description: "On-policy self-distillation (OPSD) trains a large language model on its own rollouts, with targets produced by the same model (as a teacher), while conditioned on \\textit{privileged information}."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.35936) · [PDF](https://arxiv.org/pdf/2611.35936)

## 一句话摘要

On-policy self-distillation (OPSD) trains a large language model on its own rollouts, with targets produced by the same model (as a teacher), while conditioned on \textit{privileged information}.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy self-distillation (OPSD) trains a large language model on its own rollouts, with targets produced by the same model (as a teacher), while conditioned on \textit{privileged information}. The privileged information is typically \textit{verified} reference solutions or reasoning trajectories. In this focused contribution, we investigate whether the privileged trajectory must be correct (i.e., conclude with a correct answer). Our experiments on text-only and vision-language mathematical reasoning render the correctness of privileged trajectories from a (larger) expert mostly inconsequential for OPSD, suggesting that an OPSD student benefits from the expert's more advanced reasoning even when incorrect. The same, however, does not hold for supervised fine-tuning: SFT-ing on incorrect expert trajectories yields significantly weaker students than training on correct ones. To explain this asymmetry, we probe the teacher's training signal and find that correct and incorrect contexts produce nearly the same per-token update directions, diverging mainly on the final answer tokens, which carry little of the loss.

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

- 作者：Gorjan Radevski, Kiril Gashteovski, Sascha Saralajew, G\"urkan Solmaz, Ammar Shaker, Carolin Lawrence, Goran Glava\v{s}
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
