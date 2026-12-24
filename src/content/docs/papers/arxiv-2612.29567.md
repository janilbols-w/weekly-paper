---
title: "TriAD: A Tri-Mode Autoregressive-Diffusion Language Model"
description: "Standard autoregressive (AR) decoding generates one token per sequence per forward pass, limiting throughput."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.29567) · [PDF](https://arxiv.org/pdf/2612.29567)

## 一句话摘要

Standard autoregressive (AR) decoding generates one token per sequence per forward pass, limiting throughput.

## 为什么值得关注

待编辑增强。

## 摘要原文

Standard autoregressive (AR) decoding generates one token per sequence per forward pass, limiting throughput. Diffusion language models predict multiple tokens in parallel, but many AR-to-diffusion conversion methods rely on costly full fine-tuning. We investigate whether low-rank updates can recover diffusion performance on a frozen AR backbone. Approximating the weight updates via truncated singular value decomposition (SVD) preserves most of the benchmark performance of Fast-dLLM v2 and OPDLM but yields poor results on Dream-Base and Efficient-DLM. For the latter two models, refining the low-rank factors and normalization parameters on 300M tokens nearly restores their original diffusion performance. Motivated by these findings, we introduce \textbf{TriAD}, which supports AR generation, standalone diffusion, and self-speculative decoding on a single frozen AR backbone. Starting from a pretrained AR checkpoint, we train only switchable low-rank adapters and separate normalization parameters. TriAD uses the unmodified AR model for both AR generation and draft verification. Its shallow diffusion drafter combines layer skipping, FFN skipping, and reuse of the AR model's prefix KV cache. Extending adaptation to all decoder layers enables standalone diffusion generation. On Qwen3-8B, TriAD achieves a mean standalone diffusion score of 70.7 across eight benchmarks, versus 69.9 for Nemotron-Labs-Diffusion. Across seven decoding benchmarks on a single NVIDIA H200 at batch size one, TriAD achieves a mean decode-phase speedup of $5.47\times$ over greedy AR decoding, outperforming EAGLE-3 and DFlash in both mean acceptance length and speedup.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yong Liu, Yeonjoon Jung, Xiaoyou Wu, Yuxuan Lou, Scott Hoang, Ajay Jaiswal, Faith Ilhan, Han-byul Kim, Lauren Hannah, Richa Dixit, Minsik Cho, Cho-Jui Hsieh, Yingyan Celine Lin
- 发布：2026-12-21；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
