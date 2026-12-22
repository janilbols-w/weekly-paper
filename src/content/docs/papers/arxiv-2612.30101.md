---
title: "LLM-Codec: Energy-Aware Hardware IP for High-Throughput LLM KV Cache Quantization"
description: "Long-context LLM inference is increasingly constrained by KV cache movement."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.30101) · [PDF](https://arxiv.org/pdf/2612.30101)

## 一句话摘要

Long-context LLM inference is increasingly constrained by KV cache movement.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM inference is increasingly constrained by KV cache movement. GPU-based quantization reduces the data movement cost, but it also introduces substantial processing overhead. In this paper, we present the design and performance evaluation of LLM-Codec, a hardware IP that combines randomized Hadamard transformation with a heterogeneous primary-residual quantization datapath to reduce KV cache traffic. We conduct an energy-aware design- space exploration by considering Hadamard rotation rounds, arithmetic precision, and codebook parameters to trade off quantization error against RTL-level power, performance and area (PPA). End-to-end evaluation shows that, under the selected configuration, LLM-Codec delivers up to 3.23x and 2.46x faster decoding while reducing energy consumption by up to 55.0% and 46.6% over the BF16 baseline on NVIDIA H100 SXM and TPU v4, respectively, with negligible accuracy degradations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Miao Sun, Umit Yusuf Ogras, Partha Pratim Pande
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
