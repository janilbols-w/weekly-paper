---
title: "How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns"
description: "Pretraining is what makes an EEG foundation model, yet nothing measures what it learns."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](http://arxiv.org/abs/2612.16910v1) · [PDF](https://arxiv.org/pdf/2612.16910v1)

## 一句话摘要

Pretraining is what makes an EEG foundation model, yet nothing measures what it learns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Pretraining is what makes an EEG foundation model, yet nothing measures what it learns. Pretext losses say how well a model fills in masked signal. Benchmarks score the encoder together with fine-tuning, heads and datasets, and disagree. We define $η$, an ABX discriminability index computed on the frozen pretrained encoder with real EEG. Two independent windows of one patient in one state are compared with a third in which one clinical meaning is changed by a known amount in natural units: the background state, an interictal epileptiform discharge at its natural signal-to-noise ratio, or the discharge's location. We prove that $η$ is zero for maps blind to the change, unbiased, invariant to similarity transforms and driven to zero by noise. A random-initialisation twin of each model isolates what pretraining added. Under a frozen specification we scored 15 open foundation models and tested pre-registered predictions in held-out patients and three external datasets. $η$ was reliable across disjoint patients ($ρ=0.95$) and predicted how each embedding organises unedited EEG in held-out patients, across models and within architecture (six of six tests). Six of eight external predictions held after Holm correction, including eyes-open/closed geometry at a new centre (202 subjects, $ρ=0.84$), the effect of pretraining there ($ρ=0.90$), and seizure geometry in 48 patients from a third centre ($ρ=0.72$). Cross-subject nearest-neighbour accuracy was not predicted. Pretraining raised $η$ in 11 of 14 working models, almost entirely through background state. No model organised discharges beyond band-power level, and every standard embedding was blind to discharge location, mostly because it averages over channels. $η$ measures what pretraining has put into an EEG representation, without labels and in physiological units, and can be checked on every checkpoint.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jeet Bandhu Lahiri, Siddharth Panwar
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/jeetblahiri/eeg-ness-eta](https://github.com/jeetblahiri/eeg-ness-eta)
- 阅读深度：metadata
