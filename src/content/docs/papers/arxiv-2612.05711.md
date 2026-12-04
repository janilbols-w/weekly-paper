---
title: "Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs"
description: "Pruning feed-forward neurons yields smaller dense LLMs, but published results confound methods with models, budgets, calibration and recovery."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.05711v1) · [PDF](https://arxiv.org/pdf/2612.05711v1)

## 一句话摘要

Pruning feed-forward neurons yields smaller dense LLMs, but published results confound methods with models, budgets, calibration and recovery.

## 为什么值得关注

待编辑增强。

## 摘要原文

Pruning feed-forward neurons yields smaller dense LLMs, but published results confound methods with models, budgets, calibration and recovery. We classify methods by neuron operation and benchmark 28 with public code, plus four controls, on six models, with authors' recipes and shared defaults. At equal feed-forward width, a least-squares refit of most selectors' kept neurons halves their mean zero-shot spread (15.1 to 7.8) and raises magnitude selection from below random to above refitted random, which still trails the best by 2.7-8.3 points on 7-8B models. For the best methods, MMLU degrades faster than zero-shot accuracy. Width pruning reduces batch-1 decode latency only with CUDA graphs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jose I. Mestre, Alberto Fernández-Hernández, Cristian Pérez-Corral, Vicent Navarro Arroyo, Manuel F. Dolz, Enrique S. Quintana-Ortí
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
