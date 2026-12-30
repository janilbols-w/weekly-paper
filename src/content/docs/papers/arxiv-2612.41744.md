---
title: "Cross-Channel Resource Sharing for Diffusion LLM Inference on GPU-PNM Systems"
description: "Diffusion large language models (dLLMs) process varying numbers of tokens across denoising steps and requests, shifting batched GEMM and per-request attention between compute- and memory-intensive regimes."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.41744) · [PDF](https://arxiv.org/pdf/2612.41744)

## 一句话摘要

Diffusion large language models (dLLMs) process varying numbers of tokens across denoising steps and requests, shifting batched GEMM and per-request attention between compute- and memory-intensive regimes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion large language models (dLLMs) process varying numbers of tokens across denoising steps and requests, shifting batched GEMM and per-request attention between compute- and memory-intensive regimes. This creates an opportunity to exploit the GPU's substantial compute capacity and the high internal memory bandwidth of processing-near-memory (PNM). However, conventional PNM binds compute to memory banks or channels. Prior systems therefore either separate GPU access and PNM computation by channel or use data replication or additional memory-access paths, making adaptation across steps and user requests difficult or costly. To address these challenges, we present Resource-Decoupled Operator-Aware Dataflow (ROAD), a channel-granular framework for dLLM inference on a platform with a GPU and hybrid-bonded PNM. ROAD keeps weight and KV-cache partitions in their assigned channels, while two independent networks on the logic die forward work to idle processing elements and route GPU traffic to available die-to-die links. Its operator-aware dataflow partitions batched GEMM and per-request attention, and a lightweight runtime mapper selects channel modes and one- or two-stage plans using workload shape, input locations, and communication costs. Across four dLLM decoding methods and three datasets, ROAD achieves geometric-mean speedups of $1.86\times$, $1.56\times$, and $1.36\times$ and energy-efficiency gains of $1.45\times$, $1.28\times$, and $1.05\times$ over GPU-only, Duplex-like, and H$^2$-LLM-like mappings, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tenghao Zhao, Linye Wei, Weikai Xu, Yunhe Wang, Meng Li
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
