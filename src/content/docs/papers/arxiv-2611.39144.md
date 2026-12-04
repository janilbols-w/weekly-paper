---
title: "ZenMargin: Margin-Refined Two-Limb FP4 Attention for Long-Context Language Models"
description: "ZenMargin 将 KV 拆为共享尺度的主 FP4 与残差 FP4 两部分，并结合因果中心化、Hadamard 变换和在线间隔门控，使大多数块只读取主分量、仅对接近峰值的块精化；同一布局可直接复用于解码缓存。"
---

**评分：55/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.39144) · [PDF](https://arxiv.org/pdf/2611.39144)

## 一句话摘要

ZenMargin 将 KV 拆为共享尺度的主 FP4 与残差 FP4 两部分，并结合因果中心化、Hadamard 变换和在线间隔门控，使大多数块只读取主分量、仅对接近峰值的块精化；同一布局可直接复用于解码缓存。

## 为什么值得关注

它尝试在不保留 BF16 后备 KV 缓存的前提下兼顾长上下文检索质量、显存占用和 FP4 Tensor Core 吞吐，为低精度注意力从 prefill 延伸到持续解码提供了完整路径。

## 摘要原文

Long-context LLM serving faces a frustrating trade-off on 4-bit tensor cores: uniform 4-bit attention degrades long-range retrieval, while selective FP16 fallback forces systems to keep a full-precision KV cache and leaves decoding unaccelerated. We show that no FP16 backup is needed. Analyzing why 4-bit retrieval fails reveals two root causes: quantization error concentrates along a few dominant key directions, creating strongly correlated score errors, and retrieval heads operate with narrow score margins where modest 4-bit noise flips the winning key. ZenMargin resolves both directly in 4-bit precision. It smooths keys with causal centering and a lightweight Hadamard transform, then splits every KV pair into a primary 4-bit tensor and a residual 4-bit tensor under a shared scale (two-limb NVFP4). During prefill, an online margin gate reads only the primary 4-bit limb for 95-99% of blocks and refines the remaining 1-5% of near-peak blocks natively on FP4 tensor cores; during decoding, ZenMargin-Cache reuses the exact same split layout with zero repacking. Across six open LLMs on a single RTX 5090 (up to 128K context), ZenMargin is simultaneously fast, compact, and faithful. It reaches 867-967 TFLOPS on real activations (4.0-4.4x FlashAttention-2, 1.5-1.6x SageAttention2++, and faster than FlashInfer NVFP4), holds flat throughput across diffuse and code workloads with zero degradation cliff, and speeds up 64K time-to-first-token by up to 1.9x. By cutting KV-cache memory 44% below BF16 while reading mostly the primary 4-bit limb, ZenMargin-Cache lifts 32-layer single-GPU serving throughput 2.1-2.9x over FlashInfer BF16, and outperforms FlashInfer FP8, across both long-input and incremental-flush Long-CoT workloads. Without retraining, it matches BF16 accuracy across full 13-task RULER (up to 67.6K) and LongBench.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8, quantization
- quantitative claim detected
- code/artifact link detected
- 限制：结果来自单张 RTX 5090 上的六个开放模型，依赖 NVFP4 支持；摘要所述精度与性能结论仍需在更多硬件、模型及生产混合负载中验证。

## 元数据

- 作者：Yingwei Song, Tony Zhu, Kelly Peng, Yuan Gao, Huanrui Yang
- 发布：2026-11-28；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/wrencanfly/ZenMargin](https://github.com/wrencanfly/ZenMargin)
- 阅读深度：abstract
