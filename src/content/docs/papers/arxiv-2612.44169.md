---
title: "Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill"
description: "Prefill-decode (PD) disaggregation eliminates interference between prefill and decode, improving the overall throughput of online serving systems."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.44169) · [PDF](https://arxiv.org/pdf/2612.44169)

## 一句话摘要

Prefill-decode (PD) disaggregation eliminates interference between prefill and decode, improving the overall throughput of online serving systems.

## 为什么值得关注

待编辑增强。

## 摘要原文

Prefill-decode (PD) disaggregation eliminates interference between prefill and decode, improving the overall throughput of online serving systems. Meanwhile, executing prefill and decode on heterogeneous hardware to meet SLAs reduces inference cost. For prefill on PCIe-only GPU clusters, pipeline parallelism reduces communication and improves throughput compared with tensor parallelism, but introduces pipeline bubbles. Splitting long prompts into chunks can reduce these bubbles, but overly small chunks lead to queuing under heavy load. Therefore, the chunk size is critical yet difficult to choose under changing traffic. Existing dynamic chunking methods, such as SGLang, model dense self-attention costs and cannot adapt to open-source hybrid models with recurrent state and sparse attention. Moreover, inference engines often couple the execution chunk with recurrent-state checkpointing. Smaller chunks can therefore increase state-cache pressure, evict reusable prefixes, and amplify future recomputation. To this end, we present a two-timescale scheduler that decouples execution granularity from state-persistence granularity. A fast load-aware controller selects the execution chunk, while a slower checkpoint-stride controller manages recurrent-state persistence. We implement our techniques within SGLang on an 8-GPU PCIe cluster serving both dense (Qwen2.5-14B) and MoE (GLM-5.3-Flash) models. Our method outperforms fixed chunk sizes and SGLang's dynamic chunking method.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint, checkpointing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Pengyu Li, Lei Tong, Hao Xiang, Chaoyu Guan, Hang Yao
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
