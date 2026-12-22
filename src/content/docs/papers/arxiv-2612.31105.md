---
title: "Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving"
description: "Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches."
---

**评分：48/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.31105) · [PDF](https://arxiv.org/pdf/2612.31105)

## 一句话摘要

Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches. However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding. We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape. Our system predicts candidate acceptance and decoding-round cost to jointly select batch-wide drafting depth and per-request verification lengths, balancing expected token progress against speculation overhead. Fixed-shape verification, position-consistent token selection, and committed-prefix state management support reproducible execution across decoding rounds. On an NVIDIA H200 GPU with Qwen3-32B, our system reduces mean end-to-end latency by 37.9-59.6% and mean time per output token by 25.0-47.2% relative to CoRun across 1-5 QPS. In a representative workload, it improves forward-execution decode efficiency by 1.53x. Tests across varying batching and speculation conditions show identical output token sequences and selected-token log probabilities. These results demonstrate that otherwise padded fixed-shape capacity can improve serving efficiency while preserving reproducibility in the evaluated configurations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jaeyeong Park, Changjo Lee, Myeonggyun Han
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
