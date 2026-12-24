---
title: "Spectral Unforgetting: Post-Hoc Recovery of Damaged Capabilities Without Retraining"
description: "Fine-tuning a language model for a target task degrades capabilities that the training data never explicitly threatened, yet it also improves other held-out skills as a useful side effect."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2605.20296) · [PDF](https://arxiv.org/pdf/2605.20296)

## 一句话摘要

Fine-tuning a language model for a target task degrades capabilities that the training data never explicitly threatened, yet it also improves other held-out skills as a useful side effect.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fine-tuning a language model for a target task degrades capabilities that the training data never explicitly threatened, yet it also improves other held-out skills as a useful side effect. Low-rank fine-tuning methods limit the forgetting but forfeit these incidental gains. Recovering the damaged capabilities usually requires the original training data, which practitioners who fine-tune open-weight models rarely have. We study post-hoc repair of this catastrophic forgetting using only the pre-fine-tuned checkpoint $W_{\mathrm{base}}$ and its fine-tuned descendant $W_{\mathrm{ft}}$: recover the damaged capabilities while preserving the target-task gains and incidental held-out improvements that reversion toward the base discards. A single fine-tuning update separates in singular-value space into a few task-aligned spikes and a broad bulk that matches the Marchenko-Pastur prediction for an IID noise matrix. DG-Hard applies the Gavish-Donoho optimal hard singular-value threshold to each weight-delta matrix, keeps the spikes, and reverts the bulk. The cutoff is closed-form, so the repair needs no further training, gradients, data, or hyperparameters. We also introduce a partition-conditional metric that separately tracks healing, preservation, non-damage, and target-task retention. Across nine held-out benchmarks, DG-Hard attains the highest combined score among non-spectral training-time and post-hoc baselines and, among them, the highest mean held-out accuracy. We show that the retained signal carries the fine-tuning gains, and a model rebuilt from the discarded bulk alone keeps only a third of the incidental held-out gains. Fixed-rank and fixed-energy truncation must tune a retained fraction against old-task performance to match what DG-Hard attains without tuning. The same repair also recovers most of the safety alignment eroded by benign fine-tuning, without alignment data.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Aarash Abro, Muhammad Tahir
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
