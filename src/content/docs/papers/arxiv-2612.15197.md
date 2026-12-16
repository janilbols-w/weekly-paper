---
title: "UnifiedSparse: Cross-Phase KV Pooling for Disaggregated Sparse LLM Serving"
description: "Conventional prefill-decode disaggregation separates phase computation but confines all key-value (KV) caches to decode-side high-bandwidth memory (HBM)."
---

**评分：44/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.15197) · [PDF](https://arxiv.org/pdf/2612.15197)

## 一句话摘要

Conventional prefill-decode disaggregation separates phase computation but confines all key-value (KV) caches to decode-side high-bandwidth memory (HBM).

## 为什么值得关注

待编辑增强。

## 摘要原文

Conventional prefill-decode disaggregation separates phase computation but confines all key-value (KV) caches to decode-side high-bandwidth memory (HBM). Native sparse attention makes this capacity limit the main bottleneck: although it reduces per-step KV reads, the complete KV history must stay resident for future selections, saturating decode HBM well before compute. Existing approaches trade latency for capacity: data-parallel attention avoids tensor-parallel KV replication at the cost of higher compute and communication overheads, while host-memory offloading places slow PCIe transfers on the decode critical path. We observe that prefill and decode have complementary memory demands. Prefill GPUs use little HBM for active prompts and can offload prefix caches to host DRAM, leaving substantial HBM available to store decode KV for low-latency access over intra-node NVLink. Based on this observation, we present UnifiedSparse, a cross-phase KV management system that decouples KV storage from decode parallelism. By co-locating paired prefill and decode GPUs within the same NVLink domain, UnifiedKV retains hot sparse KV pages on decode GPUs and pools cold pages in prefill HBM while keeping phase computation disaggregated. It introduces per-layer KV block management to decouple block allocation and reclamation across layers, capacity-aware scheduling to coordinate persistent decode KV with bursty prefill demand, and dual-granularity caching with an overlapped NVLink Switch retrieval kernel that hides remote fetches behind local attention. Across three frontier sparse-attention MoE models under long-context agentic workloads, UnifiedSparse improves SLO-constrained goodput by $1.49\times$-$1.77\times$ over pure-HBM vLLM and $1.51\times$-$1.70\times$ over host-offloading HiSparse. Under stricter latency SLOs, UnifiedSparse outperforms HiSparse by up to $5.30\times$.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiazhi Mi, Zicong Hong, Jian Lin, Ye Yang, Jiawei You, Haodong Wang, Yi Xiong, Qianli Liu, Yangjia Hu, Bochao Wang, Song Guo
- 发布：2026-12-09；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
