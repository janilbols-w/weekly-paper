---
title: "SHARP: Sparse Hardware for Accurate Recurrent Processing"
description: "Spiking neural networks (SNNs) promise energy-efficient inference, since silent neurons trigger no synaptic computation."
---

**评分：41/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.15178) · [PDF](https://arxiv.org/pdf/2612.15178)

## 一句话摘要

Spiking neural networks (SNNs) promise energy-efficient inference, since silent neurons trigger no synaptic computation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Spiking neural networks (SNNs) promise energy-efficient inference, since silent neurons trigger no synaptic computation. On Graph- ics Processing Units (GPUs), however, every neuron in an SNN is updated at every step. Most SNNs use point neurons, which sum all inputs into one membrane potential. Dendritic neurons split their inputs among branches with their own time constants. They improve accuracy on temporal tasks but add state to every neu- ron, and, to our knowledge, no FPGA accelerator supports them in recurrent SNNs. We present Sharp, an event-driven FPGA ac- celerator for recurrent SNNs with dendritic neurons. In Sharp, a spike costs one multiply-accumulate per neuron for any number of branches. Its formally verified primitives make it bit-exact with an FP32 reference. On an AMD Alveo U55C, it has up to 19x higher throughput and 45x less energy than a compiled GPU at batch 1, and up to 1.9x and 4.3x at batch 64. Dendrites add 15.1 accuracy points on average, which wider point models do not reach.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Riccardo Revalor, Adam H. Ross, Jalees Rehman, Debjit Pal
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
