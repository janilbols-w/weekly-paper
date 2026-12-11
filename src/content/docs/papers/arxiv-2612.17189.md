---
title: "Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models"
description: "Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](http://arxiv.org/abs/2612.17189v1) · [PDF](https://arxiv.org/pdf/2612.17189v1)

## 一句话摘要

Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy, which safeguards a layer if even a single metric strongly opposes its removal. Building on this foundation, we propose CoVeR (Copula-Veto based Restoration), a framework grounded in the copula function to conservatively safeguard essential representations. Furthermore, CoVeR reconstructs the excised layer dynamics by training an adaptive low-rank module, integrating residual learning and non-linear activations to ease optimization and ensure expressive power. Validated on LLaMA2 and Qwen3 across 20-60% sparsity, CoVeR consistently achieves state-of-the-art or competitive accuracy with $\sim 4\times$ reduction in trainable parameters compared to standard baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Miyeon Kim, Yoonseo Chung, Richeng Xuan, Soo Kyung Kim, Hyunsoo Cho
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
