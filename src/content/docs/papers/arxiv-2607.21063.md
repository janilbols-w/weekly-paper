---
title: "QuantiBias: Benchmarking Quantization-Induced Bias in LLMs"
description: "Does compressing a language model change how it responds to a stereotype, and would the checks that screen quantized releases notice?"
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2607.21063) · [PDF](https://arxiv.org/pdf/2607.21063)

## 一句话摘要

Does compressing a language model change how it responds to a stereotype, and would the checks that screen quantized releases notice?

## 为什么值得关注

待编辑增强。

## 摘要原文

Does compressing a language model change how it responds to a stereotype, and would the checks that screen quantized releases notice? We tested Qwen3.6-27B at eight precision levels, Gemma-4-31B at six, and Bonsai-27B, a 1-bit model trained from Qwen3.6-27B, with QuantiBias, which scores open-ended answers on CEB and MBTP against each model's own full-precision build. Down to 4.0 bits per weight, models rebut the stereotype (challenge, correct or decline it) within 5 points of full precision. At 2.8 bits and below, rebuttals fall by 25 to 54 points in every build. Qwen's lowest quantized builds mostly stop writing and repeat the prompt. The two builds that keep writing, Gemma at 2.2 bits and the 1-bit model, lose rebuttals even in the answers that continue the article, and their endorsement of the stereotype across all answers rises by 17 and 20 points. Surprisingly, on MBTP the 1-bit model's lost rebuttals turn into compliance with the loaded request, so its endorsement barely moves. Refusal and multiple-choice checks shift by only 3 to 8 points and never measure the rebuttal: open-ended bias below four bits needs its own evaluation. We release the benchmark, rubric and code at https://huggingface.co/datasets/emilioferrara/quantibias.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Emilio Ferrara
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
