---
title: "HALO: Hybrid Attention-Linear Block Diffusion Language Models"
description: "Hybrid language models combine full attention with fixed-state Gated DeltaNet (GDN) layers to reduce long-context cache memory, yet remain bottlenecked by sequential decoding."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.33231) · [PDF](https://arxiv.org/pdf/2612.33231)

## 一句话摘要

Hybrid language models combine full attention with fixed-state Gated DeltaNet (GDN) layers to reduce long-context cache memory, yet remain bottlenecked by sequential decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models combine full attention with fixed-state Gated DeltaNet (GDN) layers to reduce long-context cache memory, yet remain bottlenecked by sequential decoding. Adapting them to block diffusion enables parallel generation, but GDN is restricted to causal recurrence and suffers from state degradation across heavily masked tokens. We present HALO, a block diffusion framework tailored for hybrid attention-linear backbones. First, Decomposed Bidirectional GDN decouples surrounding context from local Delta updates to enable intra-block bidirectionality while preserving pretrained representations. Second, Associative Draft Memory (ADM) maintains previous-step predictions in a separate stream to provide dense context without perturbing masked states. At inference, HALO generates initial block drafts alongside prefix-cache updates and uses selective parallel decoding for stable long-horizon generation. Fine-tuned from Qwen3.5-9B via lightweight SFT alone, HALO-9B surpasses its data-matched autoregressive baseline and the 100B LLaDA-2.1-flash across reasoning, science, and coding benchmarks. It thus achieves lossless parallel acceleration while retaining a compact long-context cache.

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

- taxonomy keywords: context cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zeyuan Yang, Yuyan Zhou, Yuxuan Song, Hongli Yu, Wei-Ying Ma, Hao Zhou
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
