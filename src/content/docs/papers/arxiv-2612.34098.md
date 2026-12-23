---
title: "INT4 Is All You Need: A Unified Theory of Computing"
description: "Modern computing hardware pays a compounding precision-heterogeneity tax across rigid IEEE-754 floating-point islands (FP64, FP32, TF32, FP16, BF16, FP8, FP4) while leaving intermediate precisions unaddressable and inheriting non-associative floating-point drift."
---

**评分：54/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.34098) · [PDF](https://arxiv.org/pdf/2612.34098)

## 一句话摘要

Modern computing hardware pays a compounding precision-heterogeneity tax across rigid IEEE-754 floating-point islands (FP64, FP32, TF32, FP16, BF16, FP8, FP4) while leaving intermediate precisions unaddressable and inheriting non-associative floating-point drift.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern computing hardware pays a compounding precision-heterogeneity tax across rigid IEEE-754 floating-point islands (FP64, FP32, TF32, FP16, BF16, FP8, FP4) while leaving intermediate precisions unaddressable and inheriting non-associative floating-point drift. Starting from a first-principles study of 4B-704GB large language models (LLMs), this working monograph establishes that a single homogeneous signed 4-bit integer atom (INT4 in [-8,+7]), paired with carry-rounded Radix-16 positional bit-plane slicing, exact fixed-point integer superaccumulation, scalable addressable memory, and a 1-bit feedback wire, serves as a composable universal arithmetic building block across LLM inference, integer-reduced training and zero-drift RLVR/GRPO, arbitrary-precision super-FP64/FP128 scientific computing, elementary transcendental arithmetic, universal function approximation, bit-plane networking (BP-Net/PET-BP-Net), zero-state dark-silicon allocation, coupling-strength bit-plane decoupling, beyond-Softmax sparse variational attention, and Turing-complete control flow -- while optimal bit-width, end-to-end throughput, and system energy remain workload- and implementation-dependent. We separate formal theorems with complete proofs and explicit validity boundaries from hardware measurements on NVIDIA H20, Kunlunxin P800, x86_64 AVX-512, and Apple Silicon. Open-source reproduction code and an interactive demonstration are available at https://github.com/z2512690268/allint4_kit and archived at Zenodo DOI 10.5281/zenodo.25429718.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8, int4
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Keyao Zhang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/z2512690268/allint4_kit](https://github.com/z2512690268/allint4_kit)
- 阅读深度：metadata
