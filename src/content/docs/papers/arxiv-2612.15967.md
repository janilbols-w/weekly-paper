---
title: "Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation"
description: "Autonomous research loops now run unattended: an agent proposes a change, trains, compares against the incumbent, and keeps the change if the number improved."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.15967v1) · [PDF](https://arxiv.org/pdf/2612.15967v1)

## 一句话摘要

Autonomous research loops now run unattended: an agent proposes a change, trains, compares against the incumbent, and keeps the change if the number improved.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autonomous research loops now run unattended: an agent proposes a change, trains, compares against the incumbent, and keeps the change if the number improved. Deployed loops such as Karpathy's autoresearch decide on a single run. Whether that is sound depends on one ratio, $ρ$, between the effect the loop is hunting and the standard deviation of re-executing the same code. We measure it for a published LLM distillation-and-quantization pipeline, re-executing each of 16 conditions 30 times under a pinned evaluation environment (480 runs, 7680 logged hyperparameter trials). Before 4-bit quantization the replicate SD is 0.09-0.32 accuracy points; after it, the metric the pipeline reports varies by 0.21-0.89. Quantizing the same trained model again varies about as much as a fresh re-execution does: the quantizer adds noise of its own. The optimizer effect the pipeline was built to find is not detected (0.00 +/- 0.07 points, inverse-variance pooled), so $ρ\le 0.13$ for the pooled effect, and the validation loss its search minimises does not track accuracy. Replaying accept rules over the real runs, best-of-one keeps 45.8% of exactly neutral candidates and peeking after every run 11.4%, against a nominal 5%. A Robbins normal-mixture e-process that plugs in the incumbent's estimated mean is not anytime-valid; a valid version on the information clock has 1.9% power at a half-SD effect against 18.0% for a fixed five-run Welch test. Finally, we examine a manuscript on which we are co-authors: its headline claim compares the maximum of five search replicates with one baseline run, and holds on 3 of 8 tasks when the same runs are summarised by their mean.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Brian Jalaian, Venkat R. Dasari
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
