---
title: "Checkpoint Jitter in LLM Fine-Tuning: Measurement, Mechanisms, and Reliable Evaluation"
description: "Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is transient, and more samples cannot remove it."
---

**评分：45/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.42706) · [PDF](https://arxiv.org/pdf/2612.42706)

## 一句话摘要

Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is transient, and more samples cannot remove it.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fine-tuning practice reads the score of a single checkpoint as the state of the model, yet item by item much of what changes between checkpoints is transient, and more samples cannot remove it. In supervised fine-tuning of three LLM families at a constant learning rate of $10^{-5}$ or more, about 85% of the mean squared change in an item's pass rate between checkpoints 125 steps apart does not persist. We call this non-persistent part checkpoint jitter. At $10^{-5}$, 90% of it decorrelates within about 55 steps. Data order drives most of this item-specific jitter. The jitter variance grows with the learning rate $\eta$, scales close to $\eta/\sqrt{B}$ across batch sizes $B$, as in Adam's scaling rule, and nearly vanishes once the rate has decayed. To estimate per-item pass rates reliably under jitter, we introduce SSF, an online state-space filter that includes the jitter in each current estimate and carries only the persistent item state forward. After a shared 64-sample start, SSF uses 4 samples per item at each checkpoint; the plain estimate needs 3.86 times as many for equal accuracy. SSF beats all 15 online baselines, including the strongest, the mixed model GLMM-AR1, in all 26 main runs and ranks first in 15 of 16 evaluation settings, including both RL settings. Allocating samples by its posterior, SSF keeps its accuracy with 2.28 samples instead of 4. In six constant-rate runs, weight-averaging the last 8 checkpoints beats the best of them, picked on disjoint items, by 1.06 pass@1 points.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shijie Dong, Zixiang Jin, Jiaxuan Li, Shihao Dong, Yan Wang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
