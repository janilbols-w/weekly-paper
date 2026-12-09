---
title: "FACT: High-throughput Constrained Decoding for Agent Function Call Serving via GPU Acceleration"
description: "In modern LLM serving systems, strict mode for agent function calls relies on constrained decoding to guarantee schema-valid tool invocations."
---

**评分：38/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.09790) · [PDF](https://arxiv.org/pdf/2612.09790)

## 一句话摘要

In modern LLM serving systems, strict mode for agent function calls relies on constrained decoding to guarantee schema-valid tool invocations.

## 为什么值得关注

待编辑增强。

## 摘要原文

In modern LLM serving systems, strict mode for agent function calls relies on constrained decoding to guarantee schema-valid tool invocations. However, existing constrained decoding backends suffer from low throughput in practical serving systems. A major reason is that constraint enforcement is performed through CPU-centric symbolic execution or per-request grammar processing, which forces the GPU to wait after each decode step, creating a GPU bubble. This situation becomes more severe under large-batch multi-schema workloads, where different requests may follow different function-call schemas. We therefore present FACT, a Function-call Agent Constrained decoding system with Throughput-oriented GPU acceleration. FACT is based on the observation that practical function-call schemas are bounded and highly regular, so they can be represented as tokenizer-aware Deterministic Finite Automata (DFAs) and enforced through parallel GPU table lookups. FACT combines a Compact Schema Builder, which precompiles schemas into compact GPU-resident DFA tables, with a GPU Batch Constraint Executor, which batches valid-token masking and DFA-state updates on the GPU. Under large-batch multi-schema function-calling workloads, evaluation results show that FACT increases Tokens Per Second (TPS) by $2.02\times$ on average, compared to prior state-of-the-art constrained-decoding backends. FACT also preserves 100.00% schema-valid outputs in the end-to-end function-call accuracy evaluation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziheng Qin, Jiuchen Shi, Zhiyuan Hu, Yuhui Li, Jiannong Cao
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
