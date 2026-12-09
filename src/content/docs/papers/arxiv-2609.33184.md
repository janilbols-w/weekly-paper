---
title: "Resource-Efficient Speculative Decoding for Long-Context LLM Serving"
description: "Speculative decoding reduces calls to the Target model by verifying several Draft-proposed tokens in parallel in a single Target forward pass."
---

**评分：46/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2609.33184) · [PDF](https://arxiv.org/pdf/2609.33184)

## 一句话摘要

Speculative decoding reduces calls to the Target model by verifying several Draft-proposed tokens in parallel in a single Target forward pass.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding reduces calls to the Target model by verifying several Draft-proposed tokens in parallel in a single Target forward pass. Both models' KV Caches grow with sequence length, limiting long-sequence generation and batched inference under constrained GPU memory. Offloading KV to CPU memory relieves this pressure, but the extra transfers can slow both the generation of candidate tokens and Target verification. We present SpecStream, a speculative decoding system that exploits the distinct KV access patterns of the Target and Draft models to coordinate KV management and execution across CPUs and GPUs. For the Target, SpecStream offloads only committed KV history and uses multi-query streaming verification. Each KV chunk serves all verification queries in the round as soon as it arrives. Online softmax combines the partial results to preserve full attention. For the Draft, the CPU computes attention over offloaded KV, and the GPU handles the remaining computation. This avoids moving the same history KV back to the GPU at every drafting step. SpecStream also gives the Target priority on shared GPUs, using idle GPU compute capacity during KV transfers to enable parallel speculation. Experiments show that SpecStream maintains task quality while supporting longer outputs and more concurrent requests than speculative decoding with fully GPU-resident KV. Under the same workloads, its average output throughput ranges from 1.44$\times$ to 2.82$\times$ that of the offloading baselines. Compared with parallel speculative decoding on separate Target and Draft GPUs, SpecStream improves output throughput per GPU by 51.96\% on average.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Fei Li, Song Liu, Shiqiang Nie, Jinyu Wang, Weiguo Wu
- 发布：2026-09-27；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
