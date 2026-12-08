---
title: "BitECG: Ultra-Compact 1.58-bit Ternary Neural Networks for Real-Time Edge ECG Biometrics"
description: "Deep learning models for Electrocardiogram (ECG) biometric identification are accurate, but their memory and energy demands are hard to meet on edge hardware."
---

**评分：44/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.06337) · [PDF](https://arxiv.org/pdf/2612.06337)

## 一句话摘要

Deep learning models for Electrocardiogram (ECG) biometric identification are accurate, but their memory and energy demands are hard to meet on edge hardware.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deep learning models for Electrocardiogram (ECG) biometric identification are accurate, but their memory and energy demands are hard to meet on edge hardware. This paper presents BitECG, an ultra-compact 1.58-bit ternary 1D convolutional neural network trained from scratch with quantization-aware training and edge-preserving signal refinements. Hardware feasibility is assessed without accelerator bias on a single-thread CPU benchmark that profiles memory, single-core latency, operation counts, and a theoretical CMOS energy model; identification is evaluated on ECG-ID, CYBHi, and Heartprint. BitECG reaches 88.46% record identification on Heartprint and 81.48% on ECG-ID, within 2.1~points of its FP32 student on Heartprint and 0.7~points above it on ECG-ID under identical whitened record scoring, with record-level EERs of 2.9%/5.1%, and 91.80%--73.21% on CYBHi under its published within-phase protocol (34.85%--41.54% cross-phase), at or near the FP32 baseline throughout. It converts 97.0%--97.8% of FP32 multiply-accumulate operations into ternary bit operations, and needs only 0.15--0.28~MB of weight storage, 17--66~KB of peak activation RAM, and 1.56--2.50~ms per heartbeat at standard width. These results indicate that high-precision continuous ECG biometrics fit within sub-350~KB budgets on microcontroller-class hardware. Nonetheless, the budgets are estimated on a single-thread CPU proxy; validation on physical edge platforms remains future work.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Youssef Elmir, Larbi Boubchir
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
