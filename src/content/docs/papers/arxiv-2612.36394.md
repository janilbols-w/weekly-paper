---
title: "Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment"
description: "Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.36394) · [PDF](https://arxiv.org/pdf/2612.36394)

## 一句话摘要

Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone is accumulate-only; two-term additive powers of two then remove the last scalar multiplies, leaving no multiplier anywhere in the spike core, without retraining and within +0.42/+0.13/-0.11 pp of multiply-using int8 accuracy. Two design choices make this deployment exact and parallel: a gated soft-reset core written as a fixed-point iterate, so the parallel scan used in training and the sequential sweep used at inference evaluate the same recurrence (zero label-level train-deploy gap, bit-exact in integer arithmetic); and an input-projected gate, decoupled from the recurrent state, whose integer logit reduces consistently across channel-partitioned cores. Across PTB, ADFTD, and PTB-XL, trained FP32 Firefly matches the strongest transformer baselines at 11-110x fewer parameters and 1-3 orders of magnitude lower estimated energy by op count (while outperforming a prior spike-based SSM by +6.8 pp on PTB), and we verify the hardware claims directly: the on-device integer firmware is bit-exact against the integer reference on every full test set (PTB, ADFTD, PTB-XL) and stays within 0.2-0.9 pp of FP32 accuracy on each (on PTB, 87.18% FP32; 86.99% multiply-using int8, 87.41% multiplier-free); the channel-parallel mapping that the input-projected gate makes possible runs at 0.44 s/sample, an 8.38x end-to-end speedup over the scalar layer-partitioned baseline (2.40-2.66x from parallel mapping alone).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Si Yong Lee, Hawon Park, Ryangjin Lee, Yoon Seok Yang
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
