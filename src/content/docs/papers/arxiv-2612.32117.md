---
title: "Loop.xpu: Efficient Looped Language Model Inference on Heterogeneous Mobile SoCs"
description: "Looped language models (LoopLMs) are particularly attractive for memory-constrained smartphones, as they improve reasoning capabilities by increasing computational depth without increasing parameter storage."
---

**评分：38/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.32117) · [PDF](https://arxiv.org/pdf/2612.32117)

## 一句话摘要

Looped language models (LoopLMs) are particularly attractive for memory-constrained smartphones, as they improve reasoning capabilities by increasing computational depth without increasing parameter storage.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models (LoopLMs) are particularly attractive for memory-constrained smartphones, as they improve reasoning capabilities by increasing computational depth without increasing parameter storage. However, sequential dependencies between loops prolong token generation. Self-speculative decoding (SSD) alleviates this limitation by batching early-loop drafting with later-loop verification. On mobile SoCs, however, the increased execution cost per step can outweigh the benefits of fewer decoding steps. We find that speculative tokens incur non-uniform NPU execution costs, dynamic batch shapes and branches inflate memory consumption, and per-loop key--value (KV) accesses intensify memory bandwidth pressure. We present Loop.xpu, a heterogeneous inference runtime that adapts speculation to hardware costs and verification feedback, shares memory across execution plans and speculative branches, and asynchronously ranks KV blocks on the GPU for early-loop sparse attention. Across three LoopLMs, Loop.xpu achieves $1.41\times$--$2.75\times$ lossless decoding speedups over serial NPU execution. Its approximate mode achieves $1.60\times$--$2.02\times$ end-to-end speedups over LOON on LongBench.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: heterogeneous inference
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hailong Zou, Taohong Han, Maoliang Li, Yuze Lei, Jiayu Chen, Zihao Zheng, Jiawei Yang, Xiang Chen
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
