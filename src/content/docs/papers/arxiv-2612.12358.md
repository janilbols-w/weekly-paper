---
title: "Precision As You Need: A Stochastic-Computing Mixture-of-Precision Neural Network Accelerator"
description: "Arithmetic precision is a primary lever for saving energy and reducing latency in deep neural network (DNN) inference, but on conventional binary hardware it is a spatial resource: every supported width needs its own compute unit, so accelerators expose only a few coarse precision levels and fine-grained mixed precision stays out of reach."
---

**评分：48/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.12358) · [PDF](https://arxiv.org/pdf/2612.12358)

## 一句话摘要

Arithmetic precision is a primary lever for saving energy and reducing latency in deep neural network (DNN) inference, but on conventional binary hardware it is a spatial resource: every supported width needs its own compute unit, so accelerators expose only a few coarse precision levels and fine-grained mixed precision stays out of reach.

## 为什么值得关注

待编辑增强。

## 摘要原文

Arithmetic precision is a primary lever for saving energy and reducing latency in deep neural network (DNN) inference, but on conventional binary hardware it is a spatial resource: every supported width needs its own compute unit, so accelerators expose only a few coarse precision levels and fine-grained mixed precision stays out of reach. We present PaYN, an algorithm-hardware co-design that makes precision temporal through stochastic computing (SC), which encodes a value in the density of a bit stream and multiplies two streams with a single gate. Precision becomes how long a stream runs: one datapath exposes 128 selectable stream lengths, and every computation group can take its own. At the algorithm level, a two-phase offline calibration allocates stream length per group under a compute budget -- first from measured reconstruction error, then fine-tuned against end-to-end loss -- and emits a compact threshold table from which inference selects each group's length using a cheap operand statistic with no retraining and no online search. At the hardware level, PaYN formalizes and expands the design space of the SC systolic array, and restructures the array to amortize the stream-staging registers and per-stream accumulators that dominate prior SC designs; the array terminates each group's stream at its selected length. Implemented at the register-transfer level in TSMC 22 nm and evaluated across convolutional, diffusion, world-model, and language workloads, PaYN improves perplexity over uniform SC at every matched target on language models. Holding perplexity within 1.10x of FP16, it cuts stream compute by 60-74%. On 14B, at 1.03x of FP16, it reaches a 2.0x energy-delay product (EDP) reduction over a binary-parallel INT8 array. At 6.58 bits, it spends 19-24% less energy than a W6A6 integer array on all four language models, at 1.03-1.09x of FP16 perplexity.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Haoran Jin, Barry Lyu, Kangqi Zhang, Jirong Yang, Soren Walther, Jonathan Postelnik, Qiuyi Ding, Justin Shin, Cheng Chiu, Aaron Xiong, Nathan Bleier
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
