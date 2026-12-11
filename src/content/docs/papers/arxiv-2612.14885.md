---
title: "Ferry: Coordinated Expert Movement in Lossless Batched MoE Offloading"
description: "Batching amortizes weight transfers when offloading dense LLMs, yet it can backfire for mixture-of-experts (MoE) models."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.14885) · [PDF](https://arxiv.org/pdf/2612.14885)

## 一句话摘要

Batching amortizes weight transfers when offloading dense LLMs, yet it can backfire for mixture-of-experts (MoE) models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Batching amortizes weight transfers when offloading dense LLMs, yet it can backfire for mixture-of-experts (MoE) models. Because requests in a batch can activate different experts, a larger batch may require more experts than the GPU cache can hold and more PCIe transfers than computation can hide. Addressing these bottlenecks in isolation falls short: better caching leaves fewer reliable prefetch candidates, while shorter transfers allow more prefetches to fit within the compute-transfer overlap window. We present Ferry, a lossless MoE offloading system that coordinates expert movement to minimize exposed transfer time. Built on an expert activation predictor and a shared GPU frame pool, Ferry integrates three components: (1) a lookahead cache that combines decayed access history with next-step forecasts to retain experts with high near-term demand; (2) a window-aware prefetcher that measures the overlap window online and adjusts prefetch depth to maximize expected latency savings; and (3) an expert transport pipeline that overlaps transfers of losslessly compressed weights with GPU decompression. Across Switch-large-128, Qwen3-30B-A3B, and Mixtral-8x7B on RTX 4090D and A40 at batch sizes 1-32, Ferry achieves 1.18-2.95x the decode throughput of the fastest baseline among vLLM, llama.cpp, DeepSpeed, MoE-Infinity, and Diff-MoE, and reduces time to first token by 34.0% on average relative to the lowest-latency baseline.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Lingtao Tang, Tiancheng Fei, Gaoqiang Ji, Di Wang, Yulong Zhao, Lufei Zhang, Shengyun Liu, Zuoning Chen
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
