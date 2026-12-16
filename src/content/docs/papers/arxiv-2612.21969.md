---
title: "Quantization-Aware Non-Linear Primitives: A Self-Contained RVV ISA Extension for AI Inference"
description: "Aggressive quantization and massively parallel tensor engines accelerate linear operations ((general matrix multiplication (GEMM)) in AI inference, increasing the relative importance of non-GEMM operators such as non-linearities."
---

**评分：50/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.21969) · [PDF](https://arxiv.org/pdf/2612.21969)

## 一句话摘要

Aggressive quantization and massively parallel tensor engines accelerate linear operations ((general matrix multiplication (GEMM)) in AI inference, increasing the relative importance of non-GEMM operators such as non-linearities.

## 为什么值得关注

待编辑增强。

## 摘要原文

Aggressive quantization and massively parallel tensor engines accelerate linear operations ((general matrix multiplication (GEMM)) in AI inference, increasing the relative importance of non-GEMM operators such as non-linearities. As the set of non-linear functions used in AI models keeps evolving, addressing this shifting bottleneck requires programmable solutions that retain both flexibility and acceleration. However, existing programmable solutions present limitations: some target a single function, others require control and status registers (CSRs) to configure execution, and those that do account for quantization derive their precision allocation empirically, per function and per model, without offering a transferable operator-level criterion. To close this gap, we propose a self-contained RISC-V vector (RVV) instruction set architecture (ISA) extension for seven non-linear primitives across FP32, BF16, and FP16, guided by precision targets set by the storage format for quantized inference and validated against a high-precision mpmath reference across multiple datatypes. We validate our approximations end-to-end on RoBERTa, DeiT-Tiny, and Qwen2-0.5B, where task-level accuracy loss stays under 1% compared to exact functions, while our ISA extension delivers 1.05x-3.45x speedup over optimized RVV software baselines. Energy and area costs lead the state-of-the-art for flexible non-linear function acceleration, achieving 2.4 pJ/Op in a 12 nm node and only 25 kGE area overhead per floating-point unit (FPU) by reusing existing FPU sub-units in parallel.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Danilo Cammarata, Francesco Murande, Hong Pang, Arpan Suravi Prasad, Angelo Garofalo, Luca Benini
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
