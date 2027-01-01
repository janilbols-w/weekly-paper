---
title: "ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases"
description: "Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.47942) · [PDF](https://arxiv.org/pdf/2612.47942)

## 一句话摘要

Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base.

## 为什么值得关注

待编辑增强。

## 摘要原文

Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base. Frequent updates and concurrent retrieval strain the system. Requests can share the work of updating and searching the knowledge base, but they still compete for limited inference resources. Sharing this work may therefore have little effect on end-to-end answer latency. We present ReTempo, a deadline-aware RAG serving system that exploits sharing to deliver more complete answers on time. ReTempo divides scans between a CPU and a data processing unit (DPU) by index partition to avoid redundant reads. To schedule updates, it predicts how each document's publication time affects the completion times of the requests that depend on it. For generation admission, it uses rolling-horizon optimization to account for interference among requests and upper-bound pruning to reduce decision overhead. In experiments with a 10-million-vector index, retrieval on physical hardware, and trace replay of model computation, ReTempo achieves end-to-end speedups of up to 16.66x over LangChain and 17.62x over RoutIR. Even when LangChain has the same heterogeneous shared retrieval capabilities, ReTempo achieves an average end-to-end speedup of 1.76x across three generation models and raises the on-time answer rate from 39.9% to 56.1%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xijiang Shen, Aoli Zhu, Yanbo Tan, Xiyuan Hu, Huailiang Tan
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
