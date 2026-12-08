---
title: "HopFormer: Sparse Graph Transformers with Explicit Receptive Field Control"
description: "Graph Transformers typically rely on explicit positional or structural encodings and dense global attention to incorporate graph topology."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2602.02268) · [PDF](https://arxiv.org/pdf/2602.02268)

## 一句话摘要

Graph Transformers typically rely on explicit positional or structural encodings and dense global attention to incorporate graph topology.

## 为什么值得关注

待编辑增强。

## 摘要原文

Graph Transformers typically rely on explicit positional or structural encodings and dense global attention to incorporate graph topology. In this work, we examine whether either is necessary by studying graph Transformer behavior through the lens of small-world properties. We introduce HopFormer, a graph Transformer that injects structure exclusively through head-specific n-hop masked sparse attention, without positional encodings or architectural modifications. HopFormer provides explicit and interpretable control over receptive fields while enabling sparse attention whose cost scales with mask sparsity. Through node-level and graph-level benchmarks, we systematically evaluate how existing methods and HopFormer perform across different small-world regimes. We find that existing graph Transformers often perform well only in specific structural regimes and degrade in others, whereas HopFormer maintains consistently strong performance by explicitly controlling each head's receptive field. These findings challenge the necessity of increasingly complex graph Transformer designs and highlight sparsity-controlled attention as a simple and efficient alternative.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Sanggeon Yun, Raheeb Hassan, Ryozo Masukawa, Sungheon Jeong, Mahdi Imani, Mohsen Imani
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
