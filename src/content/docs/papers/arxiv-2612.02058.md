---
title: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning"
description: "Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.02058) · [PDF](https://arxiv.org/pdf/2612.02058)

## 一句话摘要

Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy. Existing corrections each repair one failure and expose another: truncated importance sampling slows learning under quantized rollouts, score centering over-sharpens the policy late in training, and trust regions on the lag need a second forward pass. We show that these failures are the uncontrolled terms of a single bias decomposition, and that the mismatch behind them has two kinds that call for different tools: a lag, which a weight refresh removes, and an engine discrepancy, which survives every refresh. We prove that every estimator with bounded importance weights has a bias floor set by the leak, the trainer's probability mass above the weight cap, and that the leak at a refresh and its growth afterwards separate the two kinds online, from the top-K log-probabilities the engine already returns. The resulting method, GRACE, centers every update, refreshes the sampler when the lag part of the leak exceeds a budget, and switches on truncation when the engine discrepancy grows. Across nine settings that span stale, quantized and asynchronous FP8 and NVFP4 rollouts with Qwen3 models up to 8B parameters, GRACE is the only correction that attains the highest accuracy in every one. It matches on-policy training with 7-9 times fewer refreshes under a stale sampler, improves on centered truncated importance sampling by up to 4.4 points under NVFP4 rollouts, and matches the lag-ratio trust region at 11% lower cost per step.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Runguo Li (University of Illinois Urbana-Champaign), Dezhen Lu (University of T\"ubingen), Lingxiang Gao (Swan College, Central South University of Forestry, Technology)
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
