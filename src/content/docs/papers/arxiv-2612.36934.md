---
title: "Sluice: Scheduling Host Memory for KV-Cache Reloads on Multi-GPU Nodes"
description: "Long-context LLM serving keeps the key-value (KV) caches of inactive sessions in host memory and reloads them into the GPU when a session returns."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.36934) · [PDF](https://arxiv.org/pdf/2612.36934)

## 一句话摘要

Long-context LLM serving keeps the key-value (KV) caches of inactive sessions in host memory and reloads them into the GPU when a session returns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM serving keeps the key-value (KV) caches of inactive sessions in host memory and reloads them into the GPU when a session returns. On PCIe-attached GPU servers this reload now dominates the request. On an 8-GPU Blackwell B300 node it takes 64-95% of time-to-first-token (TTFT), because per-GPU compute has grown 18x over four generations while the host link has grown 4x. A reload uses only its own GPU's link, and the links of the other GPUs are idle most of the time. Relaying a transfer through those links is known, but existing multipath systems plateau at 245 GB/s of the 442 GB/s available. We show that the limit is the host memory system: with the pinned cache on one socket, that socket's DRAM, and not the interconnect, sets the rate. Reads and writes share that memory, so background offloads slow latency-critical reloads. We present Sluice, which treats host memory as the resource to schedule. Sluice splits the pinned KV pool across sockets, reads every part over links local to its socket, and lets reloads go before offloads. It runs inside the KV management layer, the only layer that both allocates the memory and knows which transfers a user is waiting for. Sluice reaches 428 GB/s, 97% of what eight links can carry. With eight engines replaying multi-turn sessions at the arrival times of a production trace, it lowers the median TTFT of reloading requests by 4.3-4.4x over direct transfers and by 1.48-1.86x over a relay that ignores placement. The same mechanisms lower the cold-start TTFT of on-demand model loading by 6.2-6.7x.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Achref Rebai, Marco Canini
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
