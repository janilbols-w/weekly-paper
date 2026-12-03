---
title: "Composable CXL Memory as a Kubernetes-Native Shared Memory for LLM Serving"
description: "We present a Kubernetes Dynamic Resource Allocation (DRA) driver that makes composable Compute Express Link (CXL) memory a schedulable cluster resource, and evaluate the resulting shared-memory tier for cross-node KV-cache transfer and reuse in LLM serving."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2609.10790) · [PDF](https://arxiv.org/pdf/2609.10790)

## 一句话摘要

We present a Kubernetes Dynamic Resource Allocation (DRA) driver that makes composable Compute Express Link (CXL) memory a schedulable cluster resource, and evaluate the resulting shared-memory tier for cross-node KV-cache transfer and reuse in LLM serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

We present a Kubernetes Dynamic Resource Allocation (DRA) driver that makes composable Compute Express Link (CXL) memory a schedulable cluster resource, and evaluate the resulting shared-memory tier for cross-node KV-cache transfer and reuse in LLM serving. The driver composes CXL regions on demand, materializes them as DAX devices on each participating host, and injects them into pods under a single Container Device Interface (CDI) name. A shared-memory connector for vLLM uses that region as a KV-cache tier with a slot directory embedded inside the shared medium, which requires no external metadata service. On a two-node cluster with a 512 GiB CXL appliance and Qwen2.5-7B-Instruct, cross-node prefix reuse reduces TTFT by 5.5x-36.6x at an external hit rate of 95.4-99.5%, while node-local tiers (GPU prefix caching, CPU-DRAM offload) fall back to full recompute. The sharing gap, defined as the latency ratio between cross-node and same-node reuse, is 1-4%, indicating that cross-node reuse incurs little additional latency relative to same-node reuse. On a KV cache transfer case between disaggregated prefill/decode, CXL and RDMA converge to within 7% at all prefix lengths. We report these results as a feasibility study, not a performance evaluation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache, prefix caching
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Hongjian Fan, Kevin Zhang, David Habinsky, Sean Dykstra
- 发布：2026-09-09；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
