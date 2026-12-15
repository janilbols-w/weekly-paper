---
title: "From Heuristics to Graph Neural Networks: A Systematic Experimental Benchmark of Modularity-Based Graph Clustering"
description: "Community detection in complex networks is often framed as modularity maximization."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.18459) · [PDF](https://arxiv.org/pdf/2612.18459)

## 一句话摘要

Community detection in complex networks is often framed as modularity maximization.

## 为什么值得关注

待编辑增强。

## 摘要原文

Community detection in complex networks is often framed as modularity maximization. Over two decades, research has split into two largely separate communities: classical combinatorial heuristics that use only graph structure, and deep graph neural networks (GNNs) that include node attributes through continuous modularity relaxations. Because each community mostly tests against methods from its own paradigm, key trade-offs in solution quality, ground-truth recovery, scalability, and parameter sensitivity remain unclear. Here we benchmark 17 representative clustering algorithms from seven paradigms across attributed real-world networks, topology benchmarks with up to 3.3 billion edges, and synthetic graphs with controlled noise. Across three protocols covering default parameters, hardware acceleration, and hyperparameter tuning, we find that classical heuristics (VieClus and Leiden) lead in pure modularity and scalability without tuning. Conversely, GNNs recover ground-truth communities better when informative node attributes exist, but require careful tuning and large GPU memory.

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

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Adil Chhabra, Kenneth Langedal, Christian Schulz
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
