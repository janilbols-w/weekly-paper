---
title: "Can Pruning Improve Reasoning? Revisiting Long-CoT Compression with Capability in Mind for Better Reasoning"
description: "Long chain-of-thought (Long-CoT) reasoning improves accuracy in LLMs, yet its verbose, self-reflective style hinders effective distillation into small language models (SLMs)."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2505.14582) · [PDF](https://arxiv.org/pdf/2505.14582)

## 一句话摘要

Long chain-of-thought (Long-CoT) reasoning improves accuracy in LLMs, yet its verbose, self-reflective style hinders effective distillation into small language models (SLMs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Long chain-of-thought (Long-CoT) reasoning improves accuracy in LLMs, yet its verbose, self-reflective style hinders effective distillation into small language models (SLMs). We revisit Long-CoT compression through capability alignment and ask: \emph{Can pruning improve reasoning?} Unlike flat compression methods that equate predictability with redundancy, we show that core derivations are predictable yet essential, whereas self-checks and transition cues carry high entropy with little deductive value. We propose \textbf{Prune-on-Logic}, a structure-before-scoring framework over self-verified logic graphs, and its discourse-aligned extension \textbf{Prune-on-Logic+} to eliminate self-doubt triggers. Across entire chains, core reasoning, and verification, all-verification pruning consistently improves accuracy and efficiency across domains and scales. Prune-on-Logic+ outperforms unpruned SFT and prior compression baselines while strengthening existing scoring signals, establishing pruning as a structural strategy for SLM-aligned distillation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiahao Yuan, Shangziqi Zhao, Jinyang Wu, Zhenglin Wang, Zhiqing Cui, Hanqing Wang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
