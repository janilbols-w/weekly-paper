---
title: "Does Positional Encoding Matter for Semantic ID-based Generative Recommendation?"
description: "Semantic IDs have emerged as an effective representation for generative recommendation, where each item is represented by multiple discrete codes."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.40349) · [PDF](https://arxiv.org/pdf/2611.40349)

## 一句话摘要

Semantic IDs have emerged as an effective representation for generative recommendation, where each item is represented by multiple discrete codes.

## 为什么值得关注

待编辑增强。

## 摘要原文

Semantic IDs have emerged as an effective representation for generative recommendation, where each item is represented by multiple discrete codes. These codes are typically serialized along the user interaction sequence into a flattened token sequence for generative modeling. However, such a formulation couples two structurally different sources of positional variation: the sequential order of user interactions and the hierarchical order induced by residual quantization. We argue that these two structures should be modeled on their respective positional axes. Based on this insight, we propose SimPos, a simple structure-aware positional modeling method that replaces the Transformer backbone's positional encoding with separate interaction-level and residual-level attention biases, requiring no additional learnable parameters. Experiments on four real-world recommendation datasets with different backbones and residual tokenizers show that SimPos consistently outperforms existing positional encoding methods, with relative gains of up to +24.88% in Recall@5. These results indicate that positional encoding matters in semantic ID-based generative recommendation, and that directly inheriting it from the Transformer backbone is suboptimal. Our code and data are available at https://github.com/KevinC2015/SimPos.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuqing Liu, Huiyuan Chen, Jingru Cheng, Geo Zhang, Philip S. Yu
- 发布：2026-11-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/KevinC2015/SimPos](https://github.com/KevinC2015/SimPos)
- 阅读深度：metadata
