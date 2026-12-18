---
title: "Exploring Hardware Support for Ternary LLMs in CPUs"
description: "Large Language Models (LLMs) are becoming increasingly ubiquitous."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.25365) · [PDF](https://arxiv.org/pdf/2612.25365)

## 一句话摘要

Large Language Models (LLMs) are becoming increasingly ubiquitous.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Models (LLMs) are becoming increasingly ubiquitous. However, their continuously growing number of parameters imposes severe demands on memory capacity and bandwidth. One of the most effective techniques to reduce this footprint is weight quantization, with ternary models representing one of the most aggressive approaches. Ternary models use weights in the set {-1, 0, 1} (equivalent to about 1.58 bits per weight). While most hardware proposals target standalone FPGA or ASIC accelerators, current general-purpose processors natively support instructions that can accelerate these kinds of workloads. However, most accelerator proposals work with values down to only 8 bits, forcing software inference engines to unpack quantized weights before computation. In this work, we evaluate the implementation of a lightweight, dedicated functional unit (FU) in an open-source, in-order RISC-V processor (Rocket) that can natively execute single-cycle SIMD dot products on packed ternary weights via a custom instruction. Our implementation spans the full stack from Chisel RTL to the bitnet.cpp/llama.cpp inference framework. At the kernel level (ggml vec dot i2 i8 s), FPGA prototyping via Chipyard achieves a 10.58x speedup over a scalar baseline with only a 1.25% LUT increase (single-core Rocket). This speedup exceeds those of three configurations of the Saturn RISC-V vector unit (1.83x to 3.34x speedup at 2.36x to 3.59x tile LUT utilization). When running llama-cli on Debian Linux, our FU achieves a 3.24x speedup with one thread and a 2.70x speedup with four threads on a 1B-parameter model. Function-level profiling on a 350M-parameter model confirms that the FU reduces quantized dot-product execution time to 5%, shifting the remaining bottleneck to unquantized FP16 layers and suggesting potential for further gains on larger models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：David Aledo, Sergio Martinez-Arribas, Pablo Prieto, Pablo Abad, Valentin Puente
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
