---
title: "XPool: A Zero-Redundancy, Near-Zero-Overhead Multi-Tier KV Pool for Sparse-Attention LLM Serving"
description: "Native sparse attention reduces per-step computation and KV reads, yet still retains the full KV history, exhausting GPU HBM before long-context decoding saturates compute."
---

**评分：43/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.05921) · [PDF](https://arxiv.org/pdf/2612.05921)

## 一句话摘要

Native sparse attention reduces per-step computation and KV reads, yet still retains the full KV history, exhausting GPU HBM before long-context decoding saturates compute.

## 为什么值得关注

待编辑增强。

## 摘要原文

Native sparse attention reduces per-step computation and KV reads, yet still retains the full KV history, exhausting GPU HBM before long-context decoding saturates compute. Existing offloaders adopt a host-backed multi-tier KV cache (GPU-as-Cache) in which GPU-cached entries duplicate host DRAM copies. As modern GPU HBM approaches host DRAM capacity, this paradigm cannot convert growing HBM into runtime KV capacity, lacks HBM hardware scalability, and lets offloading overhead erode or degrade throughput. We present XPool, a zero-redundancy, near-zero-overhead multi-tier KV pool (GPU-as-Capacity) for prefill-decode (PD) disaggregated sparse-attention serving. By storing each main KV entry in one tier at steady state, XPool expands distinct main KV capacity from C to C + G with linear HBM scalability. To keep the resulting bidirectional writeback-recall chain off the critical path, XPool pairs an in-graph Token-Level KV Manager (prefill-heat placement, bucket-based eviction, MoE-window exchange on index-sharing layers, and local resolution-attention fusion on index-computing layers) with a PCIe Manager (pause-gated, chunked, dual-stream ingestion isolating urgent writebacks while RDMA continues). On an eight-GPU server node with HY4 and DeepSeek-V3.2, XPool delivers up to 3.44x active decode batch size and 62.6% higher throughput over same-engine GPU-only serving, up to 1.46x concurrency and 2.51x throughput over SGLang + HiSparse, and 14% higher throughput from PCIe Manager.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：DongHua Jiang, YuQing Yang, YangJia Hu, Wei Liu, Kai Liu, JianChen Zhu
- 发布：2026-12-03；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
