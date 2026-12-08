---
title: "CENT$: Cost-Efficient Token Serving at Scale"
description: "KV reuse reduces redundant computation in agentic LLM serving, but shifts the economic burden toward retaining and retrieving large amounts of context."
---

**评分：40/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](https://arxiv.org/abs/2612.07902) · [PDF](https://arxiv.org/pdf/2612.07902)

## 一句话摘要

KV reuse reduces redundant computation in agentic LLM serving, but shifts the economic burden toward retaining and retrieving large amounts of context.

## 为什么值得关注

待编辑增强。

## 摘要原文

KV reuse reduces redundant computation in agentic LLM serving, but shifts the economic burden toward retaining and retrieving large amounts of context. DRAM-backed caches provide fast access at high capacity and power costs, while SSD-backed caches offer economical capacity but incur retrieval and host-side I/O overheads. We present CENTS (Cost-EfficieNt Token serving at Scale), a remote KV caching system that co-designs CXL-hybrid memory hardware and serving software for cost-efficient token serving. Its key insight is to manage limited device DRAM as an explicit staging space whose lifecycle follows prefix retrieval and GPU transfer completion. By coordinating KV placement, device-side staging, and GPUDirect RDMA transfers, CENTS serves a terabyte-scale shared KV pool with a small DRAM footprint. Across the Opus 4.5 and Kimi-K2 coding-agent workloads and LMSYS-Chat-1M, CENTS retains 82.7%, 95.2%, and 75.5% of DRAM-only throughput, respectively. A more detailed comparison on the chat workload shows that CENTS achieves 1.70$\times$ and 2.04$\times$ higher throughput than optimized software-managed DRAM-SSD and SSD-backed caching, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: rdma
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hakbeom Jang, Inho Song, Younghun Min, Junki Park, Hoshik Kim, Sam H. Noh, Jongryool Kim
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
