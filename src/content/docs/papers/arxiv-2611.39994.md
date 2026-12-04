---
title: "Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding"
description: "Large language models (LLMs) deployed on edge devices face a severe memory-bandwidth bottleneck during autoregressive decoding, which is further worsened by the ever-growing KV cache of emerging agentic workloads."
---

**评分：57/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2611.39994) · [PDF](https://arxiv.org/pdf/2611.39994)

## 一句话摘要

Large language models (LLMs) deployed on edge devices face a severe memory-bandwidth bottleneck during autoregressive decoding, which is further worsened by the ever-growing KV cache of emerging agentic workloads.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) deployed on edge devices face a severe memory-bandwidth bottleneck during autoregressive decoding, which is further worsened by the ever-growing KV cache of emerging agentic workloads. Tree-based speculative decoding (SD) only shifts this bottleneck to verification, where the full prefix KV cache must be reloaded at every step. We observe that most prefix tokens contribute negligibly to verification yet cost the same to load, while the draft model's attention scores offer a free importance proxy for selective KV loading. Building on this insight, we present Glimpse, an algorithm-hardware co-design that turns draft attention into verification bandwidth savings for mobile edge speculative decoding. At the algorithm level, Glimpse introduces a two-pass verification scheme. A lossy pass loads only the top-ranked prefix chunks guided by accumulated draft scores, while a periodic lossless pass merges the lossy-accepted chain with a reduced draft tree into one full-attention re-verification, restoring the target model's greedy output and amortizing its bandwidth cost over many accepted tokens. At the hardware level, Glimpse extends a conventional edge NPU with a lightweight Importance Selection Unit that performs on-chip score accumulation and top-K chunk selection at negligible overhead. Evaluated on six target LLMs and three benchmarks against the state-of-the-art (SotA) EAGLE-3, Glimpse delivers 1.33-1.74x speedup and 1.40-1.76x energy efficiency across 2K-64K contexts, with only 2.7% area overhead over the baseline edge NPU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Chao Fang, Xiaodong Liu, Robin Geens, Xiaoling Yi, Arne Symons, Yuqi Jiang, Marian Verhelst
- 发布：2026-11-29；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
