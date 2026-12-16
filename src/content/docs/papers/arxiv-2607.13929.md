---
title: "VAIOM: Continuous-Input, Discrete-Output Decoder-Only Financial Sequence Modeling"
description: "We introduce Vector-Input Autoregressive Inference for Ordinal-Return Modeling (VAIOM), a decoder-only Transformer for probabilistic next-return modeling on hourly foreign-exchange bars."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2607.13929) · [PDF](https://arxiv.org/pdf/2607.13929)

## 一句话摘要

We introduce Vector-Input Autoregressive Inference for Ordinal-Return Modeling (VAIOM), a decoder-only Transformer for probabilistic next-return modeling on hourly foreign-exchange bars.

## 为什么值得关注

待编辑增强。

## 摘要原文

We introduce Vector-Input Autoregressive Inference for Ordinal-Return Modeling (VAIOM), a decoder-only Transformer for probabilistic next-return modeling on hourly foreign-exchange bars. Continuous multivariate event inputs preserve numerical structure, while a categorical distribution over the next volatility-normalized return bucket supports likelihood evaluation. The selected 0.9M Hybrid Continuous Input (HybridContIn) model combines continuous features with categorical asset metadata, a Mixture-of-Market-States (MoMS) return head, Gap, volatility-regime and Ordinal auxiliary objectives, and full-sequence supervision (FullSeq). Models and preprocessing are fitted before 2024, selected on 2024H2 Validation and evaluated without refitting on two 2025 Test periods. Across three training seeds, every VAIOM model outperforms Frequency, Markov, context-512 LightGBM and a task-adapted PatchTST in both Test halves. Mean gains over LightGBM512 are 0.0148 and 0.0308 bits per event, with positive synchronous cross-asset time-block intervals. A parameter-matched GRU is competitive. Field-matched three-seed experiments favor HybridContIn over discrete input by 0.0370 bits per event. FullSeq reaches a better observed Validation checkpoint with fewer optimizer steps than historical last-position references. Gap-only improves all three seeds; Ordinal and MoMS effects vary with configuration and seed, while the full auxiliary bundle is nearly tied with NoAux. Proper tail scores and zero-target sensitivity preserve the main predictive advantage. A capacity study favors the 0.9M model over the evaluated 5M and 15M alternatives.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yiming Ma, Xinyu Chen
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
