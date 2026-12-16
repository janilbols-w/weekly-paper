---
title: "Digit-Budget Quantization: Cheap Weights for Hardwired Language Models"
description: "Inference chips that build a network's weights directly into logic remove the memory wall, but they change what a weight costs: multiplying by a constant takes one adder per non-zero digit of its canonical signed-digit (CSD) form, so different values of the same bit-width have very different hardware costs."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.20748) · [PDF](https://arxiv.org/pdf/2612.20748)

## 一句话摘要

Inference chips that build a network's weights directly into logic remove the memory wall, but they change what a weight costs: multiplying by a constant takes one adder per non-zero digit of its canonical signed-digit (CSD) form, so different values of the same bit-width have very different hardware costs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Inference chips that build a network's weights directly into logic remove the memory wall, but they change what a weight costs: multiplying by a constant takes one adder per non-zero digit of its canonical signed-digit (CSD) form, so different values of the same bit-width have very different hardware costs. Post-training quantizers ignore this. We propose Digit-Budget Quantization (DBQ), which rounds each weight to minimize squared error plus $\lambda$ times its CSD digit count inside GPTQ's error-compensation loop, giving a single dial from accuracy to silicon cost. On four language models from 0.5B to 3B parameters, DBQ removes 26-27% of int8's digits at a WikiText-2 perplexity cost of 0.01-0.06 and 38-40% at 0.05-0.21. Synthesis of 72 circuits of real weights with logic optimization onto a 45 nm library confirms the cost model ($R^2 = 0.994$). At equal hardware cost, DBQ beats per-channel int4 in all 20 model, seed and corpus comparisons (2.6-6.1% lower perplexity). Against group-wise int4 it is level in a direct adder-tree design (-1.0% to +1.3%), and ahead by 2-5% in a design that shares multipliers between equal weights. The advantage persists under quantization-aware training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, int8, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Aditya Karan
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
