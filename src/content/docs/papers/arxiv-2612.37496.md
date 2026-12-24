---
title: "Scaling Graph Neural Bandits to Million-Molecule Virtual Screening"
description: "Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.37496) · [PDF](https://arxiv.org/pdf/2612.37496)

## 一句话摘要

Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening.

## 为什么值得关注

待编辑增强。

## 摘要原文

Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening. However, scaling graph-bandit methods to millions of molecules remains computationally challenging. Graph neural network phased elimination (GNN-PE) is theoretically grounded but repeatedly retrains its model and rescans the entire candidate pool for uncertainty-based exploration and confidence-based elimination. We introduce ScaleGNN-PE, which makes phased-elimination graph bandits practical at scale through two complementary compressions. Parameter-space compression reuses model parameters across episodes through warm-start fine-tuning, with optional parameter-efficient adaptation to reduce uncertainty-feature storage. Graph-domain compression replaces exhaustive pool scans with representatives selected via matrix-free pivoted Cholesky factorization. Together, they preserve GNN-PE's phased exploration--elimination structure while reducing redundant computation. We evaluate ScaleGNN-PE on QM9, ZINC, and million-scale screening tasks for a SARS-CoV-2 target (3CLPro) and two cancer targets (RTCB and 6T2W). On million-molecule libraries, ScaleGNN-PE reduces peak screening GPU memory by approximately $2\times$ with full fine-tuning and $330\times$ with last-layer tuning relative to Gaussian process (GP) baselines. Including preprocessing, 300 screening rounds take 6.9--9.2\,min, achieving $1.4$--$1.8\times$ speedups over GNN-SS and $2.6$--$3.5\times$ over GP baselines. Within 300\,s of screening on 3CLPro, full fine-tuning recovers 72.1 distinct top-5\% molecules on average, compared with 48.9 for GNN-SS and 4.5 for the best GP baseline using frozen GNN embeddings. ScaleGNN-PE remains feasible at scales where GNN-PE and GNN-UCB exhaust GPU memory, enabling phased-elimination graph bandits for million-molecule virtual screening.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch, Yan Liu, Jian Kang, Chong Liu
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
