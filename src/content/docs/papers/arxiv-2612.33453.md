---
title: "CoordFlow: Taming PCIe Contention Collapse via Time-Shared Link Scheduling for LLM Serving"
description: "Serving large language models (LLMs) on commodity PCIe-connected GPUs simultaneously contains device-to-device (D2D) collectives for parallel execution and host-device copies for offloaded model weights and key-value (KV) caches."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.33453) · [PDF](https://arxiv.org/pdf/2612.33453)

## 一句话摘要

Serving large language models (LLMs) on commodity PCIe-connected GPUs simultaneously contains device-to-device (D2D) collectives for parallel execution and host-device copies for offloaded model weights and key-value (KV) caches.

## 为什么值得关注

待编辑增强。

## 摘要原文

Serving large language models (LLMs) on commodity PCIe-connected GPUs simultaneously contains device-to-device (D2D) collectives for parallel execution and host-device copies for offloaded model weights and key-value (KV) caches. Existing serving stacks issue these data flows independently, implicitly assuming that PCIe bandwidth could be divided additively under concurrency. Our characterization across two-topology multi-GPU servers falsifies this assumption: when concurrent transfers contend on shared PCIe paths, the bandwidth division is biased and may even lead to the degradation of the aggregate bandwidth. We call this phenomenon as contention collapse. We present CoordFlow, a scheduler that manages each GPU's PCIe link as a time-shared, exclusively allocated resource at chunk granularity. CoordFlow enforces PCIe Time-Sharing through conflict-free D2D round decomposition and an online cross-flow exclusion gate against host-device copies. To eliminate the latency penalties of exclusive access, CoordFlow introduces Priority-Aware Preemptible Scheduling, which prioritizes D2D collectives while preempting background host copies, and Zero-Idle PCIe Pipelining, which overlaps per-round dispatch, computation, and combine on GPUs. Integrated into vLLM and SGLang across three representative PCIe-connected servers and four LLM workloads, CoordFlow accelerates Time-to-First-Token by 1.11-2.16$\times$ and Time-between-Token by up to 1.12-1.48$\times$ over vLLM and SGLang.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Desen Sun, Sihang Liu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
