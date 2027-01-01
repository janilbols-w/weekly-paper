---
title: "Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory"
description: "Language models keep their weights fixed after pretraining and cannot absorb new documents on their own."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.48768) · [PDF](https://arxiv.org/pdf/2612.48768)

## 一句话摘要

Language models keep their weights fixed after pretraining and cannot absorb new documents on their own.

## 为什么值得关注

待编辑增强。

## 摘要原文

Language models keep their weights fixed after pretraining and cannot absorb new documents on their own. Continued fine-tuning and weight editing risk overwriting earlier skills and leave traces after deletion, and standard retrieval systems store readable text beside large dense indexes and external rerankers. Here we separate query routing and native reranking from payload storage to test how much performance comes from neural weights and how much comes from the surrounding index. Simeron Recall pairs Haar-rotated spherical codes, keyed lexical Bloom filters and frozen-model reranking with two interchangeable stores, an authenticated compressed vault and a phase-locked binary weight bank. Within linear weight superposition, Bussgang sign quantization lets wider binary weights outperform higher-precision banks at every fixed byte budget. Evaluated on SQuAD, Wikipedia, six official BEIR benchmarks, long-context retrieval and a million stored facts, the two backends expose a sharp storage boundary. Replacing the binary bank with the compressed vault preserves retrieval and question-answering accuracy in a much smaller file, while outperforming weighted SQLite full-text stores on four open embedders in both accuracy and same-CPU server latency with zero plaintext leaks. Prompt-bucketed reranking runs faster than gigabyte cross-encoders on compiled GPUs, though generic relevance prompts hurt counter-argument retrieval on ArguAna. Default bucketed writes and CPU scans remain slower than unencrypted single-row updates and larger graph indexes, and reranking dips slightly on an older seven-billion model.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Konstantinos Sarantinos, Gregory Sarantinos
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
