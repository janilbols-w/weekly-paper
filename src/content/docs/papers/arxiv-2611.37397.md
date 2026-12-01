---
title: "BudgetGT: Distributed Full-Graph Transformer on Large Graphs with Budgeted Attention and Memory"
description: "Graph Transformers have attracted increasing attention for their ability to capture nonlocal dependencies."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.37397) · [PDF](https://arxiv.org/pdf/2611.37397)

## 一句话摘要

Graph Transformers have attracted increasing attention for their ability to capture nonlocal dependencies.

## 为什么值得关注

待编辑增强。

## 摘要原文

Graph Transformers have attracted increasing attention for their ability to capture nonlocal dependencies. However, pairwise attention makes training on large graphs costly. Although sparse attention reduces this burden, computational and memory demands can remain prohibitively high on a single GPU. An existing distributed system extends training capacity, but its sparse execution depends on graph connectivity conditions, which real-world large graphs often fail to satisfy. We present \textsc{BudgetGT}, a distributed full-graph training system that reduces attention cost and memory pressure without imposing graph connectivity conditions. To bound attention computation, we combine graph neighbors with random-walk candidates under a per-node budget, retaining local and multi-hop information without full neighborhood enumeration. A probe-guided controller adapts the budget split during training, eliminating the need for costly exhaustive searches on each dataset. To keep construction buffers and activations within GPU memory, we model phase-specific memory peaks and construction--computation overlap. A cost-based planner uses these estimates to select efficient edge-construction and activation-retention strategies for each workload and memory budget. On five graphs, \textsc{BudgetGT} achieves comparable or up to $30.4$ percentage points higher accuracy than the state-of-the-art system, and trains $2.2$--$5.6\times$ faster per epoch with up to an order of magnitude less GPU memory. Further experiments demonstrate the system's strong generality across backbones and effective memory scaling with additional GPUs, and confirm the controller's high allocation accuracy and the planner's effectiveness under diverse configurations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chu Zhao, Yuan Fang, Yuhai Zhao, Zhengkui Wang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
