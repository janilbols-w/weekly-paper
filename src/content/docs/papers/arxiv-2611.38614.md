---
title: "Writeback Freezing: How BF16 Rounding Drives Quantization Rebound in LLM Unlearning"
description: "A language model can appear to forget copyrighted or private text, only to reproduce it after four-bit quantization or pruning."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.38614) · [PDF](https://arxiv.org/pdf/2611.38614)

## 一句话摘要

A language model can appear to forget copyrighted or private text, only to reproduce it after four-bit quantization or pruning.

## 为什么值得关注

待编辑增强。

## 摘要原文

A language model can appear to forget copyrighted or private text, only to reproduce it after four-bit quantization or pruning. We trace this rebound to a hidden storage bottleneck: by default, five of seven audited single-GPU unlearning pipelines round every weight update to the nearest BFloat16 value. Small steps on large weights are rounded away, so surviving edits collect near zero, where pruning and four-bit formats erase them together. We derive the exact freezing cutoff, which grows with the learning rate, and prove that pruning at least as many weights as lie at or below it in each pruned tensor returns each pruned tensor exactly to its pruned initial value. Across five models and 200 exports, nearest rounding undoes up to 38.13 points of forgetting under NF4, 19.05 under group-128 GPTQ and 61.02 under FP4. At each model's worst FP4 rate, stochastic rounding (no extra memory) keeps every format within 2.23 points. On MUSE-News with early stopping, this single switch cuts FP4 rebound by 91.7%. Clamping full-precision edits near zero recreates most of a 7B model's FP4 rebound. The repair also preserves learned refusals after compression. Our deterministic alternative, SubULP-8, carries one extra byte per weight. On a 1.24B model it saves 5.81 GiB and runs 1.16 times as fast as mixed-precision training with FP32 parameters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Weiye Yuan, Xue Yuan
- 发布：2026-11-28；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
