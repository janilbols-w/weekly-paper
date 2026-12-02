---
title: "IndexServe: Disaggregating the Indexer as a Service for Efficient Sparse-Attention LLM Serving"
description: "Sparse attention reduces attention computation by attending to only a small subset of historical tokens."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.41127) · [PDF](https://arxiv.org/pdf/2611.41127)

## 一句话摘要

Sparse attention reduces attention computation by attending to only a small subset of historical tokens.

## 为什么值得关注

待编辑增强。

## 摘要原文

Sparse attention reduces attention computation by attending to only a small subset of historical tokens. However, the indexer introduced to score all historical tokens still requires HBM storage that grows linearly with sequence length. In long-context serving scenarios, we find that the index state's growing memory demand exhausts HBM at low request concurrency, limiting the batch sizes and leading to low serving throughput. We present IndexServe, an indexer-as-a-service system that disaggregates the indexer's HBM storage and selection computation from its original serving engine. Our key insight is that index selection requires no model weights, allowing a separate index service to pool index memory and computation across multiple inference instances. Disaggregating the indexer is challenging because remote selection lies on the critical path of every sparse-attention layer, while the shared service must handle dynamically growing indexes of varying lengths. To tackle these challenges, IndexServe leverages direct device-to-device communication and builds a graph-compatible runtime to minimize remote selection overhead, while introducing PagedIndex and length-aware dynamic scheduling to enable efficient index allocation and scheduling across the shared service. As a result, IndexServe removes the last context-growing state from the serving engine's HBM, enabling larger batches and higher throughput. Evaluated on Ascend A3 with DeepSeek-V3.2 and GLM-5.1, IndexServe's peak output throughput is 2.46-10.35 times that of vLLM, SGLang, and ECHO.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuzheng Wang, Yilong Luo, Junhao Hu, Tiancheng Hu, Wenbo Wu, Wenpin Jiao, Zhongzhe Hu, Tao Xie
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
