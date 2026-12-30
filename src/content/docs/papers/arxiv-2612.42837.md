---
title: "Chiral: A 3.5-Bit Mirrored-Coset Format and Microarchitecture for Low-Bit LLM Inference"
description: "In bandwidth-bound small-batch LLM decoding, four-bit microscaling (MXFP4, NVFP4) requires 4.25-4.50 bits per weight, whereas sub-four-bit formats lose accuracy on symmetric grids, unpack split planes (Q3-K), or use 2 KiB tables (IQ3-S) that enlarge decoders."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.42837) · [PDF](https://arxiv.org/pdf/2612.42837)

## 一句话摘要

In bandwidth-bound small-batch LLM decoding, four-bit microscaling (MXFP4, NVFP4) requires 4.25-4.50 bits per weight, whereas sub-four-bit formats lose accuracy on symmetric grids, unpack split planes (Q3-K), or use 2 KiB tables (IQ3-S) that enlarge decoders.

## 为什么值得关注

待编辑增强。

## 摘要原文

In bandwidth-bound small-batch LLM decoding, four-bit microscaling (MXFP4, NVFP4) requires 4.25-4.50 bits per weight, whereas sub-four-bit formats lose accuracy on symmetric grids, unpack split planes (Q3-K), or use 2 KiB tables (IQ3-S) that enlarge decoders. We propose Chiral, a (b+0.50)-bit mirrored-coset family built from fixed analytical distributions with 4,096-token calibration for weighted per-block encoding. Each 14-byte Chiral-3.5 block packs 32 three-bit indices, four two-bit selectors, and one eight-bit scale; reflection and scale-residue switching fit regular and exact-zero grids in 32 B. A register-resident GPU kernel scales eight-weight integer partial sums in FP32, and a six-stage 28 nm tile sums all 32 products before scaling. One fixed table beats MXFP4 and evaluated sub-four-bit baselines in perplexity across 1.5B-14B models (AMS-SYM (Int) on 7B-14B), reaching 74.80% Qwen2.5-14B zero-shot accuracy versus 74.88% for BF16 weights under A8 activations. Across five A8 SIMT kernels versus BF16 cuBLAS (with BF16 activations), Chiral-3.5 leads at batch one on RTX 4090 (2.60-2.68x). On RTX 5090, it achieves 1.90-1.99x at batch one behind IQ3-S and four-bit kernels, and leads IQ3-S by 4.7-5.1% at batch four in the high-latency regime. At 500 MHz, 28 nm pre-layout synthesis cuts tile area by 23.6% and Whisper-trace power by 16.2% below IQ3-S. For single-stream Qwen2.5-7B (L=1024), a 256-tile HBM2E model projects 16.0% and 21.1% lower energy for seven projections and KV traffic than MXFP4 and NVFP4.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu kernel
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yunxiang He, Quanyu Chen, Xin Lou
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
