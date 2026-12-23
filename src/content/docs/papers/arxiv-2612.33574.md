---
title: "MxGemmini: Hardware-Software Co-design of Fused Multi-Format Microscaling for Mixed-Precision LLMs"
description: "Microscaling floating-point (MXFP) quantization enables efficient LLM inference, but it remains challenging to (1) support multiple formats efficiently in hardware, and (2) evaluate their system-level tradeoffs."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.33574) · [PDF](https://arxiv.org/pdf/2612.33574)

## 一句话摘要

Microscaling floating-point (MXFP) quantization enables efficient LLM inference, but it remains challenging to (1) support multiple formats efficiently in hardware, and (2) evaluate their system-level tradeoffs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Microscaling floating-point (MXFP) quantization enables efficient LLM inference, but it remains challenging to (1) support multiple formats efficiently in hardware, and (2) evaluate their system-level tradeoffs. We present MxGemmini, an open-source MX accelerator generator for hardware-software co-design of mixed-precision LLM inference. MxGemmini features a fused, configurable processing element (PE) supporting all 25 MXFP4/6/8 format pairings through shared arithmetic, with runtime format selection and optional lookup-table (LUT) projection to improve higher-precision throughput. Per-instruction precision state enables format and LUT configuration changes without pipeline drains. MxGemmini integrates bit-exact LLM evaluation, ASIC area and power, and cycle-accurate RISC-V SoC simulation in one flow. In 16 nm, the fused PE reduces area by 1.8-6.4x compared with per-pair datapaths. Across three LLMs, mixed-precision inference runs at 95-97% of ideal speedup and 2.0-2.7x the energy efficiency of uniform MXFP8. Further hardware-aware optimizations improve area efficiency by up to 1.56x through LUT projection, and reduce perplexity by up to 19% at equal energy through energy-aware precision allocation and configurable requantization scale formats.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: microscaling, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Nicolas Rakela, Man Shi, Chloe Wong, Ruohan Richard Yan, Hansung Kim, Agustin Coppari Hollman, Jack Burd, Coleman Hooper, Yakun Sophia Shao
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
