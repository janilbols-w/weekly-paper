---
title: "Making Self-Play Generalize for LLM Recursive Self-Improvement"
description: "Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%)."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.09570) · [PDF](https://arxiv.org/pdf/2612.09570)

## 一句话摘要

Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%).

## 为什么值得关注

待编辑增强。

## 摘要原文

Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%). We show that this difficulty-only objective suffers from directional blindness: under binary policy-gradient updates, pass rate controls only the reward-variance prefactor $\sqrt{p(1-p)}$ (which cancels under GRPO advantage normalization) while imposing zero constraint on alignment with out-of-distribution (OOD) target gradients. We introduce Generalization-Rewarded Self-Play (GRSP), a domain-agnostic RSI paradigm that rewards a direct cross-task generalization signal $R_{\mathrm{gen}}$: the Top-$k$ tail log-probability gain induced on unseen hard frontier probes via a shared-prefix KV-cache. Theoretically, $R_{\mathrm{gen}}$ acts as a forward meta-gradient proxy (validated against depth-spanning attention fast-weight gradients across 12 evenly spaced layers of all 36 blocks at ~100x lower cost: $r=+0.407, p=1.8\times 10^{-4}$), and our Sparse-Transfer Dilution Law shows why full-panel averaging collapses as $s/\sqrt{M} \to 0$ while Top-$k$ truncation preserves $\Omega(\sqrt{M/s})$ SNR. Evaluated on mathematical and coding testbeds over 5 rounds, GRSP lifts 5-benchmark math OOD average on Qwen3-8B from 45.83% to 62.80% (+7.14% over R-Zero, surpassing 10-round R-Zero in half the rounds), transfers to GLM-4-9B-0414 (+6.56% over R-Zero), code self-play (+3.80% over AZR), zero-human self-bootstrapped probes (65.40%), and code-guided math (60.38%), while scaling collapse-free over 23 rounds to 66.00% math, 67.98% zero-shot code, and 80.0%/66.7% AIME 24/25 Pass@32.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiaoxian Duan
- 发布：2026-12-06；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
