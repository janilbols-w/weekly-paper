---
title: "Native-Block Execution for Quantized Projection and K/V-Resident Computation with Dual-View Access for LLM Inference on RISC-V Vector Processors"
description: "Certain key data states in large language model (LLM) inference persist across instructions and are difficult to express and exploit directly through the single-operation semantics of the RISC-V Vector Extension (RVV)."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.31937) · [PDF](https://arxiv.org/pdf/2611.31937)

## 一句话摘要

Certain key data states in large language model (LLM) inference persist across instructions and are difficult to express and exploit directly through the single-operation semantics of the RISC-V Vector Extension (RVV).

## 为什么值得关注

待编辑增强。

## 摘要原文

Certain key data states in large language model (LLM) inference persist across instructions and are difficult to express and exploit directly through the single-operation semantics of the RISC-V Vector Extension (RVV). This work defines specialization boundaries based on these state lifetimes and introduces Quantized Block Streams (QBS) and Attention/KV Context (AKV) while preserving RVV programmability. QBS unifies native quantized-block decoding, integer dot products, format-specific corrections, and ordered FP32 accumulation across $K$ blocks, supporting activation reuse across output tiles. AKV enables cross-query reuse through K/V residency, provides dual views aligned with the computation directions of QK and PV, and reuses existing vector floating-point units for resident computation. Cycle-accurate RTL simulations show that both mechanisms reduce instruction execution and data movement overheads. Post-route analysis of the TSMC 28nm HPC+ implementation shows that the specialized extensions occupy 12.98% of the processor's total cell area. With little change in average power, energy efficiency improves nearly in proportion to throughput for the evaluated operators. Compared with optimized RVV, the FPGA implementation achieves end-to-end inference speedups of $10.75\times$ for Qwen3-1.7B and $10.86\times$ for Llama-3.2-1B-Instruct, with approximately 91% lower core-rail energy per request for both models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Weiying Wang, Yuanyang Xiang, Zhiwei Zhang
- 发布：2026-11-24；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
