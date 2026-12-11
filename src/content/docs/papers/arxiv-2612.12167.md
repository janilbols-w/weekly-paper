---
title: "Bicameral: Memory-Efficient Transformer via Latent Tensor Rematerialization"
description: "Memory capacity limits the size of language models that can be trained and served on given hardware."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.12167) · [PDF](https://arxiv.org/pdf/2612.12167)

## 一句话摘要

Memory capacity limits the size of language models that can be trained and served on given hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Memory capacity limits the size of language models that can be trained and served on given hardware. Quantization lowers the precision of each weight, but leaves the number of trainable parameters unchanged, and with it the gradients and optimizer states that dominate training memory. We introduce Latent Tensor Rematerialization (LTR), which generates each weight matrix on demand from compressed latent codes with small learned generators, and in doing so converts a standard matrix into a recomputable activation. This reduces memory usage by directly storing fewer parameters and optimizer states, as an alternative to lowering precision. Moreover, LTR leverages underutilized compute to reduce the number of parameters that must be stored, and its full-precision parameters remain compatible with quantization. We validate the effectiveness of LTR with Bicameral, a LLaMA-style transformer architecture whose weight matrices are generated on demand by small decoders. We train Bicameral models with 2B effective parameters on 10B and 40B tokens, and find that Bicameral matches the uncompressed baseline on perplexity and zero-shot benchmarks at both horizons while reducing stored parameters by 50% and training memory usage by up to 48%

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhongyi Kurt Gu, Vikram Iyer, Mark Oskin
- 发布：2026-12-07；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
