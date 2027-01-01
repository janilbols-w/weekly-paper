---
title: "Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets"
description: "Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.47674) · [PDF](https://arxiv.org/pdf/2612.47674)

## 一句话摘要

Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes. Yet stock engines still pin a static host KV cache pool disconnected from sandboxes. In our prior work (CoPack-Agents v0.0.1, arXiv:2612.35695), this fixed boundary caused KV hit rates to drop from 70.1% to 28.7% at N=96 while sandbox RAM sat idle. We present CoPack (v0.0.2), an elastic memory and admission-control layer for single-node Linux unified-memory hosts (TP=1) requiring no kernel patches or vLLM forks. CoPack combines four mechanisms: (1) OS mmap/munmap elastic KV slabs with shrink-before-grow conservation shifting physical DRAM bidirectionally between KV cache and zero-swap sandbox cgroups; (2) proactive reaping of exited agents' KV blocks, lock-free slab compaction, and write-on-evict exclusive disk spill with page-cache bypass; (3) tier-specialized eviction (low_queue on Tier-1, auto_belady on Tier-2); and (4) an OpenAI-compatible proxy (copackd) defaulting to unpaced native-priority pass-through, with opt-in fair-queueing and engine-agnostic auto-pacing. Evaluated on a live NVIDIA DGX Spark (GB10, zero swap, vLLM 0.35.0) across 7B FP8, 32B FP8, and multimodal VLM fleets, CoPack maintains 0 conservation violations and 0 OOMs across all 16 elastic traces, breathing 3.0 17.0 GiB in 4.2 s and cutting logical KV disk reads 83.3%-90.8%. In a zero-confounder six-way 60 s real-SLO sweep, unpaced Elastic RAM + native vLLM priority doubles zero-error density (32 -> 64), cuts HIGH p95 11.2x (24.2 -> 2.16 s), uniquely meets 15 s User (9.61 s) and 5 s HIGH (2.63 s) SLOs under overload (lambda=1.0/s), and cuts physical NVMe writes 85.1%-94.7%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
