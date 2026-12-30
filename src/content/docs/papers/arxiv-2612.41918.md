---
title: "Who Moved My Decode Memory? Recovering Lost KV Cache in Disaggregated LLM Serving"
description: "In prefill-decode disaggregated LLM serving, decode-side KV memory limits batch size and throughput, particularly for agentic workloads."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.41918) · [PDF](https://arxiv.org/pdf/2612.41918)

## 一句话摘要

In prefill-decode disaggregated LLM serving, decode-side KV memory limits batch size and throughput, particularly for agentic workloads.

## 为什么值得关注

待编辑增强。

## 摘要原文

In prefill-decode disaggregated LLM serving, decode-side KV memory limits batch size and throughput, particularly for agentic workloads. During the prefill-to-decode handoff, this capacity is wasted both before and after allocation. Before allocation, first-in-first-out (FIFO) admission blocks subsequent requests whenever the queue head exceeds available memory, leaving free blocks idle. After allocation, early reservations occupy decode blocks throughout prefill and KV transfer without supporting token generation. Therefore, we present MemStretch, a disaggregated serving system that minimizes non-decoding memory loss across three coordinated handoff decisions. ReadyFirst uses readiness-aware backfilling to prioritize requests ready to decode while protecting skipped requests from repeated bypassing. To reduce pre-decode occupancy, FlexPush defers allocation based on prefill progress while preserving opportunities to overlap KV delivery with computation. Under asymmetric parallelism, RailGather distributes KV traffic across decode-side network interfaces and overlaps RDMA KV transfer with NVLink gathering through bounded relay buffers. We implement MemStretch in vLLM. On production and public traces across four models, MemStretch reduces wasted decode KV capacity by 69% on average relative to vLLM-Push. This reclaimed capacity increases average request throughput by 29.2% and reduces mean TTFT by 30.8%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qize Yang, Siran Liu, Donghua Jiang, Chuwen Zhang, Theo Tang, Guancheng Du, Wei Liu, Kai Liu, Jianchen Zhu, Yang Hu, Shouyi Yin
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
