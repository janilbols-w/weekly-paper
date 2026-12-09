---
title: "ThinkBit: Search Codewords, Recalibrate Scales, Select by Reasoning"
description: "Reasoning language models generate thousands of tokens per answer, and generation speed is limited by memory bandwidth, so storing weights in two bits instead of bfloat16 can potentially make inference ~8x cheaper."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2610.34886) · [PDF](https://arxiv.org/pdf/2610.34886)

## 一句话摘要

Reasoning language models generate thousands of tokens per answer, and generation speed is limited by memory bandwidth, so storing weights in two bits instead of bfloat16 can potentially make inference ~8x cheaper.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reasoning language models generate thousands of tokens per answer, and generation speed is limited by memory bandwidth, so storing weights in two bits instead of bfloat16 can potentially make inference ~8x cheaper. Two-bit methods are usually judged by perplexity and multiple-choice question-answering accuracy, both of which say little about whether a model can still reason through more difficult problems. We present ThinkBit, a strictly scalar two-bit framework built to preserve reasoning, in which every weight is an integer codeword times a bfloat16 scale shared by a group of weights. We first use a sensitivity metric to assign each layer a ternary, 2-bit, or 3-bit tier under a decoder bit budget. This is followed by a layerwise Gumbel-softmax-based scalar quantization algorithm that searches for codewords block by block. Since a layerwise scheme does not capture how quantized layers interact with each other, we recalibrate scales, with the codewords frozen, using a knowledge-distillation-based loss against the teacher model. We then perform a short quantization-aware training (QAT) stage that lets the model mimic the base model's distribution by reassigning codewords. Finally, strict accuracy on MATH training problems selects among recalibrated and QAT checkpoints. On Qwen3-1.7B at matched size, our recalibrated checkpoint scores 46.6 on MATH-500 against 30.0 for EfficientQAT trained on the same data, and the checkpoint selected on MATH training problems scores 79.5 after QAT on reasoning traces. At 0.52 GB it is smaller than every published 2-bit GGUF of the model yet more accurate on reasoning tasks. At 14B, a model quantized using ThinkBit at 3.74 GB scores 95.5 on MATH-500, against 97.5 for the 29.5 GB bfloat16 model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Rhea Sanjay Sukthanker, Pashmina Cameron
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
