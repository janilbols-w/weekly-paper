---
title: "ScaleShift: Shifting Block Scales to Accelerate Decode Attention on NVFP4 KV Caches"
description: "Attention during large language model (LLM) decoding reads the entire KV cache at every step, limiting long-context serving performance."
---

**评分：52/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.20134) · [PDF](https://arxiv.org/pdf/2612.20134)

## 一句话摘要

Attention during large language model (LLM) decoding reads the entire KV cache at every step, limiting long-context serving performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Attention during large language model (LLM) decoding reads the entire KV cache at every step, limiting long-context serving performance. On datacenter Blackwell GPUs, serving engines now use 4-bit NVFP4 KV caches to reduce HBM footprint and traffic. Yet we find that decode attention with these caches is no longer memory-bound and fails to fully utilize the available bandwidth. Our analysis of the trtllm-gen decode attention kernel used by serving engines reveals that faster KV cache reads expose two bottlenecks on the streaming multiprocessors: dequantization and softmax. Dequantization requires every key and value to pass through registers before reaching the Tensor Cores. Softmax maintains a running maximum, requiring cross-warp reductions and repeated rescaling of the intermediate output and running sum. We present ScaleShift, which restructures attention computation to address both bottlenecks. To eliminate this register-mediated dequantization path, ScaleShift feeds raw FP4 keys and values directly into mixed-precision MMAs and applies block scales to per-block partial results and attention probabilities rather than individual key and value elements. To eliminate running-maximum updates, it uses a fixed maximum and prevents exponential overflow with a power-of-two scale that adjusts the representable range. On B200, ScaleShift accelerates decode attention by up to 1.50x over trtllm-gen using the same NVFP4 format, achieving up to 93% of peak memory bandwidth. We integrate ScaleShift into vLLM and evaluate it on three models. It accelerates decoding steps by up to 1.23x and improves end-to-end throughput by 1.15x on a decode-heavy workload, with accuracy comparable to trtllm-gen on reasoning and long-context benchmarks. The code is available at https://github.com/bosungan/ScaleShift.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: attention kernel, kv cache
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Bosung An, Donghwee Son, Jae-Joon Kim
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/bosungan/ScaleShift](https://github.com/bosungan/ScaleShift)
- 阅读深度：metadata
