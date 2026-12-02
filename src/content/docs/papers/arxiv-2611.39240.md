---
title: "Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models"
description: "The parameter scale of large language models (LLMs) makes compression a prerequisite for deployment."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.39240) · [PDF](https://arxiv.org/pdf/2611.39240)

## 一句话摘要

The parameter scale of large language models (LLMs) makes compression a prerequisite for deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

The parameter scale of large language models (LLMs) makes compression a prerequisite for deployment. Semi-structured pruning is a practical route, but existing methods decide sparsity at a coarse layer or matrix granularity, ignoring strong intra-matrix sensitivity variation and forcing sub-blocks of different importance into the same hardware pattern. This paper proposes a dynamic hybrid sparse pruning method featuring sensitivity-guided hybrid sparsity (SGHS). Semi-structured pruning is formulated as a sensitivity redistribution problem under a global sparsity constraint. A weight-level sparsity budgeting mechanism estimates matrix-level pruning tolerance from curvature statistics and converts the global target into matrix-specific budgets, and a sub-block pattern selection strategy scores sub-blocks from local saliency and mask-coverage evidence to assign heterogeneous N:M patterns within each matrix. Denser patterns are thus preserved where the model is sensitive without changing the compression target. Experiments on multiple LLMs and benchmarks show consistently lower perplexity degradation and higher zero-shot accuracy than competing post-training pruning approaches.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dinghao Li, Junhao Liu, Yao Zhou
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
