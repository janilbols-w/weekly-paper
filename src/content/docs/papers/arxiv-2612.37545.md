---
title: "Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training"
description: "We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545)

## 一句话摘要

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model. On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. Self-speculative decoders and a dedicated inference engine let it commit several tokens per forward pass: it generates about 900 tokens per second on one H200 at its best accuracy, and more than 1,400 in FP8. We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Andrea Miele, Riccardo Tripodi, Robin Faro, Kimon Protopapas, Aurelien Lucchi, Ilija Bogunovic
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
