---
title: "Shallow-Recompute, Deep-Offload: The Telescoping Value Law and Contiguous Split Architecture for Multi-Tier LLM Prefix Caching"
description: "Multi-tier KV-cache hierarchies (HBM, DRAM/RDMA, NVMe SSDs) extend prefix reuse across multi-turn LLM workloads, yet uniform offloading baselines (Blind-PC+PC) treat shallow and deep blocks identically."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.43473) · [PDF](https://arxiv.org/pdf/2612.43473)

## 一句话摘要

Multi-tier KV-cache hierarchies (HBM, DRAM/RDMA, NVMe SSDs) extend prefix reuse across multi-turn LLM workloads, yet uniform offloading baselines (Blind-PC+PC) treat shallow and deep blocks identically.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-tier KV-cache hierarchies (HBM, DRAM/RDMA, NVMe SSDs) extend prefix reuse across multi-turn LLM workloads, yet uniform offloading baselines (Blind-PC+PC) treat shallow and deep blocks identically. Under depth-linear prefill cost c(d) = alpha + beta*d, we prove two multi-tier pathologies: (i) unbounded negative utility of blind Tier-2 offloading (Theorem 1, collapsing to -49.52% and -30.78% NetLSR on Mooncake NVMe and -34.5 pp below HBM-only on chutes 604M); and (ii) failure of uncapped single-tier Landlord in HBM (Theorem 2), which over-protects Tier-2-backed blocks by Omega(c_max/tau_r) (verified up to 94.6x). We resolve both via the Exact K-Tier Telescoping Value Decomposition c(b) = sum_{m=1}^K v_m(b), v_m(b) = (min(c(b), tau_m) - tau_{m-1})_+, establishing Inverted Tier Specialization. Unlike single-tier gap-tolerant caching, multi-tier depth splitting enables Contiguous Depth-Split (ContigSplit): HBM remains 100% stock prefix-closed while Tier-2 serves a single contiguous deep segment [s_2, e_2) in parallel with GPU shallow recomputation [h_1, s_2), requiring zero custom attention kernels. We prove zero-MSA offline equivalence OPT_{PC,ContigSplit} = OPT_{GT,GT} on equal-length alternating chains with write-payback and capacity-starvation bounds (Theorem 3), exact discrete minimax overlap dominance (Theorem 4), and abstract K-tier HBM-inserting demand-paging bounds with Ski-Rental write gating (Theorem 5). Across 4 production traces (1.26B blocks), ContigSplit-APL beats Blind-PC+PC by +10.35 to +53.49 pp NetLSR while cutting logical SSD writes by 87.8%-99.5%; in 1,400 closed-loop runs, ContigSplit-LRU cuts burst SLA exceedance to 0/20 and raises in-window throughput by +43.1%-54.7%; and an RTX 5060 + NVMe prototype on Qwen2.5-7B confirms wall-clock overlap (343.8 ms vs. 382.8 ms full-NVMe and 5170.7 ms full-GPU at L=8192).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache, prefix caching
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuyang Zhang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
