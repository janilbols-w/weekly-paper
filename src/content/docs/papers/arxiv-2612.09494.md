---
title: "BitAcc: An End-to-End High-Performance Processing-Near-Memory BitNet Decoding Accelerator"
description: "Ternary large language models (LLMs), such as BitNet b1.58, constrain all linear-projection weights to {-1, 0, +1}, which makes them attractive for inference on the user's own machine at batch size one."
---

**评分：51/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.09494) · [PDF](https://arxiv.org/pdf/2612.09494)

## 一句话摘要

Ternary large language models (LLMs), such as BitNet b1.58, constrain all linear-projection weights to {-1, 0, +1}, which makes them attractive for inference on the user's own machine at batch size one.

## 为什么值得关注

待编辑增强。

## 摘要原文

Ternary large language models (LLMs), such as BitNet b1.58, constrain all linear-projection weights to {-1, 0, +1}, which makes them attractive for inference on the user's own machine at batch size one. Unfortunately, decoding a ternary LLM is limited by data movement: each token transfers all projection weights and a growing key-value (KV) cache from DRAM to the processor and uses each weight only once. Prior ternary inference engines make the arithmetic cheap but do not reduce this data movement, and prior processing-in-memory architectures target non-ternary LLMs with multiply-accumulate units. We propose BitAcc, a hierarchical processing-near-memory architecture on a DDR5 memory module. BitAcc leverages the key observation that a ternary projection splits into an activation-dependent part that is small and identical for all DRAM banks, and a weight-dependent part that is large and needs no multiplier. BitAcc executes the weight-dependent part and attention in bank-level processing engines (PEs) next to the banks that store the weights and the KV cache, and the activation-dependent part once, in a DIMM-level PE that all banks share. We implement both PEs in RTL and evaluate BitAcc with a Ramulator 2.0-based cycle-level simulator across twelve BitNet configurations (125M to 100B parameters). At a 128-token KV history, BitAcc improves decoding throughput by 3.14x, 3.18x, and 10.87x on average over BitNet.cpp, T-MAC, and llama.cpp on an Apple M2 Ultra, and exceeds by 5.1-17.3x the theoretical throughput of any processor that reads the weights from the same DDR5 rank. Its throughput improves by 3.85x from one to eight DRAM chips, and it reduces the time that decoding waits for off-chip data movement by 103x on average. The bank-level PEs occupy 32.95% of the area of a 16-Gb DDR5 die. BitAcc's simulation infrastructure is available at https://github.com/Jihochau/bitacc_release

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Zhihao Zhou, Shengzhe Lyu, Haocong Luo, Zhiheng Yue, Onur Mutlu
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Jihochau/bitacc_release](https://github.com/Jihochau/bitacc_release)
- 阅读深度：metadata
