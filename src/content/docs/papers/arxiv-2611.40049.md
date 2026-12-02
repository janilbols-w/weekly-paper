---
title: "AstraLLM: Serving Multi-Turn LLM Sessions Across Orbital Data-Center Satellites"
description: "As the power demand of large language models (LLMs) surges, data centers are moving into space to harness abundant solar power."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2611.40049) · [PDF](https://arxiv.org/pdf/2611.40049)

## 一句话摘要

As the power demand of large language models (LLMs) surges, data centers are moving into space to harness abundant solar power.

## 为什么值得关注

待编辑增强。

## 摘要原文

As the power demand of large language models (LLMs) surges, data centers are moving into space to harness abundant solar power. However, serving multi-turn LLM conversations in orbit breaks a foundational assumption of terrestrial serving systems, which rely on stationary servers to reuse each session's key-value (KV) cache. In space, the satellite holding a session's KV cache continuously drifts away between user turns, becoming a drifting holder. Although this drift adds only minor latency to a single turn, naive scheduling decisions severely overload scarce onboard GPUs and congest inter-satellite links, degrading performance for later requests. We present AstraLLM, the first scheduler designed for multi-turn LLM serving across orbital data centers. AstraLLM jointly selects the serving satellite and KV-cache action for each turn by pricing the congestion its GPU work and cache transfers impose on subsequent requests, while probabilistically spreading traffic across independent gateways. In a packet-level ns-3 simulation built from real Starlink orbits and production LLM traces, AstraLLM reduces mean time to first token (TTFT) by 2.5x compared with the strongest serving system, and serves 1.7x and 2.3x more requests per second than SGLang and Mooncake.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hung-chun Lin, Ting-Wei Hsu, Ching-Lun Tai, Karthikeyan Sundaresan, Raghupathy Sivakumar
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
