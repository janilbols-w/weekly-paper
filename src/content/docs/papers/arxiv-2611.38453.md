---
title: "VeSGA: Microsecond, Microjoule Hyperdimensional Graph Classification through Algorithm-Hardware Co-Design"
description: "Deploying graph classification at the edge requires pairing high predictive accuracy with ultra-low latency and energy consumption."
---

**评分：43/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.38453) · [PDF](https://arxiv.org/pdf/2611.38453)

## 一句话摘要

Deploying graph classification at the edge requires pairing high predictive accuracy with ultra-low latency and energy consumption.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying graph classification at the edge requires pairing high predictive accuracy with ultra-low latency and energy consumption. While message-passing hyperdimensional computing (HDC) closes the accuracy gap with graph neural networks (GNNs), existing formulations remain designed for software and map poorly onto resource-constrained hardware. We present VeSGA, an FPGA accelerator co-designed with its algorithm that adapts every stage of HDC graph classification to hardware. It is implemented on the ZCU104 FPGA board and evaluated across six benchmarks. Including data transfer, it runs up to 25x faster than GPU computation alone, achieves up to 42x lower latency than the closest prior accelerator, and consumes up to 3,900x less dynamic energy than the Nvidia RTX3090 GPU.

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

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Ahmad Tahmasivand, Hamed Poursiami, Guojing Cong, Catherine Schuman, Gina Adam, Thomas Potok, Khaled N. Khasawneh, Maryam Parsa
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
