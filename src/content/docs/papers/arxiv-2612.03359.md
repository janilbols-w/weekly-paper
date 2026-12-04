---
title: "RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval"
description: "Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.03359) · [PDF](https://arxiv.org/pdf/2612.03359)

## 一句话摘要

Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces.

## 为什么值得关注

待编辑增强。

## 摘要原文

Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline. Reward-source controls show that ecosystem feedback supplies most of the gain, while evaluations with nine dense encoders show transfer beyond the training embedding space. We deployed in two stages. A first launch introduced the semantic-profile path with a zero-shot generator and lifted the App Ads topline metric by 2.1% and conversion rate by 1.0%. A follow-up launch of the RLEF-trained generator, with an updated candidate ordering, added a further 2.79% and 0.8%, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo, Zhengyu Zhang, Jingjing Zhang, Tongyi Tang, Maksym Omelchenko, Abhinandan Kelgere Ramesh, Hongnan Wang, Wenqian Ye, Junlan Lu, Yang Cao, Pan Chen, Xinyue Zhu, Xiao Liu, Li Li, Liquan Huang, Aidong Zhang, Wenlin Chen, Qin Huang, Ellie Dingqiao Wen
- 发布：2026-12-03；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
