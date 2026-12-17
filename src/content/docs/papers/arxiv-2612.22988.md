---
title: "Episod: KV-Cache Affinity Routing for Distributed Multi-Turn LLM Serving"
description: "Large Language Model (LLM) inference engines avoid redundant prompt computation by caching Key-Value (KV) activations across shared sequence prefixes."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.22988) · [PDF](https://arxiv.org/pdf/2612.22988)

## 一句话摘要

Large Language Model (LLM) inference engines avoid redundant prompt computation by caching Key-Value (KV) activations across shared sequence prefixes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Model (LLM) inference engines avoid redundant prompt computation by caching Key-Value (KV) activations across shared sequence prefixes. While prefix caching reduces latency on a single GPU instance, its hit rate drops when multiple workers sit behind a stateless load balancer. Because round-robin and least-connection proxies assign each HTTP request independently, a multi-turn request reaches the replica holding its prior KV cache with probability $P = 1/K$ across $K$ workers. In an 8-replica cluster, 87.5% of multi-turn requests miss the local cache, forcing the assigned GPU to recompute prior prompt tokens and increasing Time-To-First-Token (TTFT). We present Episod, an asynchronous reverse-proxy gateway in Rust that routes multi-turn requests to the replica holding their cached KV state. Episod hashes session identifiers (x-episod-session) or shared prompt prefixes onto a consistent hash ring of weighted virtual nodes. Under stable cluster membership, Episod maintains replica affinity ($P \approx 1 - \epsilon$) and uses health-checking circuit breakers to route around failed workers. In a 4-worker analytical model with a 4,096-token shared prefix and 512 tokens per turn, Episod raises prefix cache hit rates from 25.0% to 98.2%, reduces Turn 2 TTFT from 865 ms to 104 ms (-88.0%), and cuts prefill FLOPs by 75.9%. In live HTTP/SSE socket benchmarks against a local inference engine, Episod adds 1 ms of proxy latency while reducing Turn 2 and Turn 3 TTFT by 47.5% and 54.5%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache, prefix caching
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hemanth HM
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
