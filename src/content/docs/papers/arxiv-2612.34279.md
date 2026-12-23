---
title: "LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference"
description: "Deploying open-weight large language models on book-length documents, large codebases, and extended reasoning traces is central to modern AI workflows, yet standard Transformer attention scales quadratically in compute and linearly in memory, overwhelming commodity GPUs as inputs grow."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.34279) · [PDF](https://arxiv.org/pdf/2612.34279)

## 一句话摘要

Deploying open-weight large language models on book-length documents, large codebases, and extended reasoning traces is central to modern AI workflows, yet standard Transformer attention scales quadratically in compute and linearly in memory, overwhelming commodity GPUs as inputs grow.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying open-weight large language models on book-length documents, large codebases, and extended reasoning traces is central to modern AI workflows, yet standard Transformer attention scales quadratically in compute and linearly in memory, overwhelming commodity GPUs as inputs grow. Existing linear-time alternatives force a steep trade-off: state-space models require pretraining from scratch, while retrofit methods such as attention distillation or token pruning either demand costly backbone fine-tuning or sacrifice exact factual recall. LinTree bridges this gap with a plug-and-play linearization adapter that converts frozen open-weight models into constant-trunk-cost systems without modifying base parameters. Attached after the first layer, LinTree uses a query-guided hierarchical tree to compress long inputs into a fixed $256$-token prefix, keeping downstream backbone compute constant regardless of context length and supporting split-compute deployments. Phase-synchronized positional indexing and a local copy-pointer mechanism preserve token order and verbatim recall without retraining the trunk. Adapting a frozen 27B model takes $\sim 2.5$ hours ($1{,}000$ steps) on one 80GB GPU using $8$K-token sequences. Across Gemma-3-27B-IT, Mistral-7B, and Qwen3-14B variants, LinTree extrapolates to $128$K tokens: where full-context baselines exhaust memory or lose retrieval ability, it sustains high needle-in-a-haystack accuracy in under two seconds ($3.6\times$--$15.1\times$ faster), matches full-context single-document LongBench quality with lower perplexity, and resolves multi-hop and HashHop chains via iterative routing. Demo: https://huggingface.co/spaces/emfink/LinTreeGemma1B

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Elisabeth Fink
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
