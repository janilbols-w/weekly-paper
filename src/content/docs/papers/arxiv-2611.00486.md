---
title: "Integer-Exact Microscaling: Accurate 4-Bit Weight Formats for INT8 Matrix Units"
description: "4-bit weights make large language models fit on personal hardware, and the most accurate formats use fine-grained float block scales."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.00486) · [PDF](https://arxiv.org/pdf/2611.00486)

## 一句话摘要

4-bit weights make large language models fit on personal hardware, and the most accurate formats use fine-grained float block scales.

## 为什么值得关注

待编辑增强。

## 摘要原文

4-bit weights make large language models fit on personal hardware, and the most accurate formats use fine-grained float block scales. Many matrix units, however, are fastest on INT8xINT8, requiring per-block partial-sum scaling or FP16 conversion. We ask how much accuracy it costs to avoid this. Any format whose weights are one row scale times an integer block multiplier times an integer code runs as one exact INT8 GEMM with one rescale per output when the largest product is at most 127. A bound explains why integer multipliers track a block's ideal scale where powers of two cannot; in a 134-format sweep, doubled E2M1 codes with multipliers 1..10, the INT8 limit, lie near the optimum. With INT8 activations and calibration-free rounding, 8-wide blocks (4.51 bits) beat NVFP4 (4.5 bits) with scale search on all eight models tested (four families, up to a 125B MoE), with paired intervals excluding zero on every one; paired with zero-overhead folded SmoothQuant, calibrated 8-wide beats calibrated NVFP4 and W4A16 NVFP4 on all three dense models tested. 16-wide blocks (4.26 bits) match standard NVFP4 on seven of eight models and solve 94.8% of GSM8K on the 125B model (8-wide: 95.3%, vs. 91.0% for MLX's MXFP4). In MoE models, dense projections (<4% of weights) carry over half of the loss and decode bytes. Standard MXFP4 joins the family when a row's block exponents span at most three (97.9-99.97% of rows across eight models). Exact W4A8 prefill runs 1.43-1.72x faster than MLX on an M5 dense model and 1.12-1.60x on three MoEs up to 125B (decode 0.98-1.03x SC-MXFP4, 0.90-0.98x 8-wide), and on an NVIDIA L4 prefills Qwen3-4B and Mistral-7B 1.18-1.37x faster than FP16 (1.22-1.68x vs. Marlin W4A16) at 2.4-3.0x lower peak VRAM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, microscaling
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shinyoung Kang, Junhyung Ahn, Yujun Kim, Jungho Park
- 发布：2026-11-03；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
