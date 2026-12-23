---
title: "GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck"
description: "While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.28435) · [PDF](https://arxiv.org/pdf/2612.28435)

## 一句话摘要

While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications.

## 为什么值得关注

待编辑增强。

## 摘要原文

While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant while preserving information relevant to the retain set. Motivated by this, we propose GFM-UIB, a framework for Graph Foundation Model Unlearning via Information Bottleneck. We propose an unlearning information bottleneck objective, which characterizes the trade-off between forgetting and utility preservation. To formalize forgetting, GFM-UIB minimizes the mutual information between the deleted data and the model representations, and constructs a contrastive proxy objective to provably control this mutual information, thereby providing a guarantee for reducing residual information leakage. To preserve utility, we retain the mutual information between the representations and the remaining data by anchoring the remaining nodes via knowledge distillation to prevent disruption of the representation space. To achieve efficient unlearning, we update only low-rank adapters in the affected domains, avoiding modification of the shared backbone. Extensive experiments on 7 datasets show that GFM-UIB outperforms 5 state-of-the-art graph unlearning baselines in both unlearning effectiveness and downstream utility preservation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junhua Shi, Qingyun Sun, Haonan Yuan, Jianxin Li
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
