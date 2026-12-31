---
title: "ARISE: AI-RAN Infrastructure Sharing and Elastic Orchestration"
description: "The AI-RAN paradigm envisions shared \\gpu infrastructure concurrently serving \\gls{ran} and \\gls{ai} workloads, unlocking new revenue streams and improving resource utilization."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.47152) · [PDF](https://arxiv.org/pdf/2612.47152)

## 一句话摘要

The AI-RAN paradigm envisions shared \gpu infrastructure concurrently serving \gls{ran} and \gls{ai} workloads, unlocking new revenue streams and improving resource utilization.

## 为什么值得关注

待编辑增强。

## 摘要原文

The AI-RAN paradigm envisions shared \gpu infrastructure concurrently serving \gls{ran} and \gls{ai} workloads, unlocking new revenue streams and improving resource utilization. However, unregulated \gpu sharing can compromise \gls{ran} reliability, while strict partitioning wastes resources. To address this challenge, we present \name, a full-stack resource management framework for AI-RAN that jointly addresses flexible workload placement and \gpu resource allocation across heterogeneous edge clusters. \name spans all three layers of the resource management stack: (i)~\textit{orchestration}: a modular architecture supporting the end-to-end lifecycle of \gls{ran} and \gls{ai} workloads; (ii) ~\textit{infrastructure sharing}: dynamic, fine-grained, isolation-aware workload multiplexing with a novel sharing mechanism for AI-RAN; and (iii)~\textit{resource allocation}: a fast, near-optimal algorithm for energy-efficient placement. We validate \name (i) experimentally, via a prototype on a multi-node \gpu cluster integrated with a private 5G testbed with commercial \glspl{ru} and smartphones; and (ii) at scale, through simulations. Experiments show that \name's infrastructure sharing gives a co-located \gls{llm} a $6.3\times$ larger KV cache and sustains 64 concurrent inference users where baseline \gls{mig} sharing saturates beyond 16, with a $4\times$ larger context window, without degrading \gls{ran} performance, while cutting power consumption by $28$--$44\%$ relative to the \texttt{MostAllocated} Kubernetes scheduler. At scale, \name satisfies workload prioritization and isolation requirements by construction and reduces the number of active servers by $13$--$76\%$ relative to an always-on deployment, depending on the load.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Niloofar Mohamadi, Reshma Prasad, Alessandro Vacca, Stefano Maxenti, Salvatore D'Oro, Leonardo Bonati, Antonio Capone, Michele Polese, Tommaso Melodia
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
