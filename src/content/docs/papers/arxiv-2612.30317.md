---
title: "Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings"
description: "Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise."
---

**评分：44/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.30317) · [PDF](https://arxiv.org/pdf/2612.30317)

## 一句话摘要

Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise.

## 为什么值得关注

待编辑增强。

## 摘要原文

Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise. Separating genuine gains from seed noise hinges on three sequential questions: whether cross-seed variance can be estimated from one run, which random sources multi-seed runs must vary, and when few-seed proxy rankings support scaling up. Combining formal bounds with four public multi-seed suites and a controlled crossed grid, we link these stages into one evaluation framework. (1) Within-run checkpoint spread cannot certify high cross-task correlation at few-seed budgets, and its error-bar bias flips sign between discrete accuracy and log-perplexity even after linear detrending, requiring direct multi-seed runs. (2) Two-way variance decomposition and our crossed grid show that single-source runs leave all-source floors unidentified at any seed count while cross-recipe heteroscedasticity rules out variance pooling, requiring bundled or crossed seeds with recipe-specific variances. (3) Using those variances, dependence-aware Welch testing separates pairwise transfer, certified winners, and top-1 picks, while target-free $\mathrm{SNR}_{\mathrm{sep}}$ tracks observed pairwise transfer at Spearman $+0.839$ on single-run 8.7B Datablations targets and $+0.813$ on DataDecide. Together, these bounds, designs, and diagnostics turn heuristic proxy shortcuts into principled pretraining experiments.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jinyu Tian
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
