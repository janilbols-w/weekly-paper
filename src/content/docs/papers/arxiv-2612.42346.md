---
title: "HuffEdge: A Resource-Efficient FPGA Accelerator for Memory-Bound LLM Inference via Entropy-Aware Quantization and Huffman Coding"
description: "The growing size of large language models creates big demands on memory bandwidth and data transfer, which makes it challenging to infer them on edge and embedded platforms with limited memory bandwidth, such as FPGAs."
---

**评分：48/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.42346) · [PDF](https://arxiv.org/pdf/2612.42346)

## 一句话摘要

The growing size of large language models creates big demands on memory bandwidth and data transfer, which makes it challenging to infer them on edge and embedded platforms with limited memory bandwidth, such as FPGAs.

## 为什么值得关注

待编辑增强。

## 摘要原文

The growing size of large language models creates big demands on memory bandwidth and data transfer, which makes it challenging to infer them on edge and embedded platforms with limited memory bandwidth, such as FPGAs. During the inference phase, LLMs need to load entire model weights over and over. Thus, data reuse is low, and the memory bandwidth is the main bottleneck. Low-bit quantization helps, but fixed-length quantization does not take redundancy into account, which leads to inefficient model compression leading. In this paper, we introduce Huff-Edge LLM, a hardware-software co-design framework using entropy-aware quantization and Huffman coding to accelerate LLMs on edge and embedded FPGAs. On the algorithm side, an entropy-regularized quantization scheme is proposed that reduces both the quantization error and the expected number of bits needed to encode the weights. Accuracy is then restored through knowledge distillation. On the hardware side, a parallel Huffman decoding engine and a balanced weight-packing strategy tackle the sizes of encoded weights while keeping decoding latency. The architecture of the hardware accelerator uses resource-sharing and a novel work-balance scheduling method to prevent underutilization. In our experiment on Llama-3.2-1B, the average encoded weight length is 3.08 bits, cutting the amount of weight storage and data transfer between the FPGA and off-chip memory by about 23\% compared to the usual 4-bit weights, and the model reaches a perplexity of 12.38 on the WikiText-2 dataset.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ehsan Shaafi, AmirMahdi Zeighami, Hossein Moghim, Mahdi Shabany, Matin Hashemi
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
