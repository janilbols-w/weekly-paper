---
title: "BFloat16 Writeback Freezing Makes LLM Unlearning Fragile to Wide-Gap Four-Bit Quantization"
description: "Four-bit post-training quantization can make an unlearned language model recall text it was trained to forget, a failure we call rebound."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.38614) · [PDF](https://arxiv.org/pdf/2611.38614)

## 一句话摘要

Four-bit post-training quantization can make an unlearned language model recall text it was trained to forget, a failure we call rebound.

## 为什么值得关注

待编辑增强。

## 摘要原文

Four-bit post-training quantization can make an unlearned language model recall text it was trained to forget, a failure we call rebound. A major driver under default settings is a silent trainer precision choice: five of seven public unlearning codebases, run on a single GPU, keep weights only in BFloat16 and write updates back with round-to-nearest (RN). RN discards any update below half the local number spacing even with full-precision optimizer states, so our default MUSE and OpenUnlearning runs leave 83% to 95% of weights unchanged. The updates that land concentrate on near-zero weights, which wide-gap four-bit quantizers and magnitude pruning erase, while finer-grained quantizers rebound less. Replacing only writeback with unbiased stochastic rounding (SR) adds zero weight memory over the same fused kernel and spreads updates across magnitudes so their average effect survives compression. On MUSE-News with Llama-2-7B, SR cuts Epoch 10 verbatim memorization from 30.21 to 0.09 under four-bit floating-point quantization (99.7%) and from 19.01 to 0.21 under per-channel GPTQ (98.9%). In separate early-stop experiments across three seeds, SR reduces rebound from 24.25 to 1.94 percentage points under four-bit floating point (92.0%) and from 9.35 to 0.28 under per-channel GPTQ (97.0%). Arithmetic bounds, 1B to 8B replications, and localized 27B freezing checks support a practical audit rule: measure trained-layer weight movement before jointly tuning writeback precision, learning rate, and stopping point against compressed performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Weiye Yuan, Xue Yuan
- 发布：2026-11-28；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
