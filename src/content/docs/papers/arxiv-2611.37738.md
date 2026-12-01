---
title: "Scaling Engram Inference with Tiered CXL Memory and Cross-Block Execution"
description: "Engram replaces part of knowledge retrieval in large language models with sparse lookup, reserving more Transformer blocks for compositional reasoning."
---

**评分：47/100** · AI 基础设施 > 集群与资源系统 > 资源解耦

[论文原文](https://arxiv.org/abs/2611.37738) · [PDF](https://arxiv.org/pdf/2611.37738)

## 一句话摘要

Engram replaces part of knowledge retrieval in large language models with sparse lookup, reserving more Transformer blocks for compositional reasoning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Engram replaces part of knowledge retrieval in large language models with sparse lookup, reserving more Transformer blocks for compositional reasoning. However, scaling its embeddings poses two challenges: balancing memory capacity, cost, and access latency across Engram blocks, and hiding hidden-state-dependent Gate and Conv execution while limiting hidden-state differences. We present FlexEngram, a decode-focused framework with three mechanisms. First, block-wise disaggregated placement uses HBM for backbone state, host DRAM for Embedding outputs, CXL-DRAM for early Engram blocks' embeddings, and CXL-PCM for the rest. Sharing, batched reads, and reusable pinned buffers reduce delivery costs. Second, dependency-aware heterogeneous execution uses earlier hidden states to overlap Gate and Conv with backbone computation through CPU, GPU, or ASIC acceleration. The target block adds the resulting delta to its hidden state, while CUDA fusion reduces residual GPU overhead. Third, an adaptive scheduler predicts the minimum CPU-accelerated lookahead distance from Gate-Conv and transfer costs and observed block times. GPU and ASIC acceleration use one-block lookahead. On Qwen3-4B and Llama-3.1-8B-Instruct, FlexEngram improves average decode throughput by 3.15% over VanillaEngram and 3.23% over PoolingEngram. The scheduler achieves a 100% match between predicted and measured minimum lookahead distances across multiple workloads. Eight Engrams outperform two-module VanillaEngram in throughput. Across the three paths, each added Engram incurs 0.24% mean throughput loss, an 83.46% smaller decline than VanillaEngram, supporting larger conditional memory with minimal overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: cxl memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haojia Zhang, Hanzhi Xun, Yang Ou, Jiaqing Xu, Fangxu Lv, Zicong Wang, Wei Chen, Lizhou Wu, Mingche Lai
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
