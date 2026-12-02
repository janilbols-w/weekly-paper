---
title: "Exploring Runtime-Configurable Piecewise Linear Function Interpolation for FPGA-Based LLM Hardware Acceleration"
description: "Non-linear functions constitute a significant computational cost in modern Transformer-based AI inference."
---

**评分：40/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.40175) · [PDF](https://arxiv.org/pdf/2611.40175)

## 一句话摘要

Non-linear functions constitute a significant computational cost in modern Transformer-based AI inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Non-linear functions constitute a significant computational cost in modern Transformer-based AI inference. While FPGAs improve efficiency through custom numerical representations, most implementations rely on function-specific hardware that limits flexibility and cross-model reuse. This work presents an FPGA accelerator featuring a specialized hardware datapath that evaluates multiple non-linear functions (exponential, GELU, ReLU, Sigmoid, Swish (SiLU), and tanh) via runtime coefficient configuration. Implemented on an AMD Alveo U55C FPGA, the architecture achieves fixed-point approximation errors on the order of $10^{-3}$ at 24-bit and 32-bit precisions. Integrating the framework into the \texttt{Qwen2.5-0.5B-Instruct} inference pipeline demonstrates that Q16.16, Q8.16, and Q8.8 configurations preserve stable language generation behavior, increasing cross-entropy loss by $\approx 0.083$ and perplexity from 11.31 to 12.29 relative to the FP32 baseline, while Q4.4 causes numerical failure. The results demonstrate that the proposed non-uniform piecewise-linear approach provides a practical balance between numerical fidelity, resource utilization, and architectural flexibility for reusable neural network acceleration.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Patrick Nepveu-Nelson, Fabiola Jim\'enez-Chac\'on, Roger Morales-Monge, Luis G. Le\'on-Vega, Jorge Castro-God\'inez
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
