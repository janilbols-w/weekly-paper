---
title: "Jumpin' Jack Flash: Enabling Long-context Decoding at Scale with ASU"
description: "Long-context LLM serving requires substantial KV-cache capacity, making SSDs an attractive storage tier beyond HBM and DRAM."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.14543) · [PDF](https://arxiv.org/pdf/2612.14543)

## 一句话摘要

Long-context LLM serving requires substantial KV-cache capacity, making SSDs an attractive storage tier beyond HBM and DRAM.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context LLM serving requires substantial KV-cache capacity, making SSDs an attractive storage tier beyond HBM and DRAM. Sparse attention reduces decode-time KV-read bandwidth demand by accessing only a small subset of historical KV entries at each step, making SSD offloading feasible while storing the full attention KV cache. However, existing work falls short at datacenter scale because of insufficient SSD IOPS, high tail latency, and limited scale-out efficiency. In this paper, we present ASU (AI Storage Unit) and its companion runtime, co-designed for datacenter-scale sparse KV serving. On the hardware side, we build a storage unit that combines a high-throughput controller with a flash backend that uses intra-device replication and contention-aware routing to sustain multi-million-IOPS KV accesses while mitigating tail latency. On the software side, ASU Runtime includes a connector that directly submits batched KV requests to the device and a scheduler that uses dual micro-batch pipelining to overlap KV retrieval with decode-time computation. We build ASU as a custom storage device and integrate its runtime with vLLM. Microbenchmarks show that ASU sustains up to 8~MIOPS while keeping P99.99 read latency below 289~$\mu$s. On end-to-end evaluation, ASU achieves up to $6.25\times$ higher throughput than HBM-only serving under long-context workloads

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chenxuan Yao, Longfei Luo, Erci Xu, Yuchong Hu, Yixiao Gao, Jun Liu, Gong Zhang, Shai Aviram Bergman, Ji Zhang
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
