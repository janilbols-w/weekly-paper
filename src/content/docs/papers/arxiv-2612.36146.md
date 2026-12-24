---
title: "Scale-aware Identifiers for Generative Recommendation"
description: "Generative recommendation predicts the next item by autoregressively generating its semantic identifier (SID), making SID construction critical to recommendation performance."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.36146) · [PDF](https://arxiv.org/pdf/2612.36146)

## 一句话摘要

Generative recommendation predicts the next item by autoregressively generating its semantic identifier (SID), making SID construction critical to recommendation performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Generative recommendation predicts the next item by autoregressively generating its semantic identifier (SID), making SID construction critical to recommendation performance. Existing hierarchical SID methods commonly use residual quantization (RQ), where each level selects a codeword and directly subtracts it from the residual. This update ignores the projection magnitude along the selected codeword and can produce non-orthogonal, non-minimum-norm residuals, leading to redundant decomposition across levels. Therefore, we propose Scale-aware Residual Quantization (SRQ), which computes projection magnitudes and subtracts the selected codeword with its corresponding scale, yielding an orthogonal, minimum-norm residual. To use the continuous magnitudes for autoregressive generation, we discretize them into quantile-based magnitude tokens. Together with codeword tokens, they form Scale-aware Identifiers for Generative Recommendation (SIGER). Moreover, SIGER can be integrated into two-stage training, unified tokenizer-recommender training, and LLM-based post-training. Analysis shows that SIGER improves residual orthogonality and codebook utilization, reducing SID collision from $5.26\%$ to $2.99\%$ with codeword tokens alone and to $0.04\%$ with $128$ magnitude bins. These identifier-level improvements translate into stronger recommendation performance: SIGER improves two-stage baselines by up to $9.6\%$ Recall@5 and $9.9\%$ NDCG@5, improves over unified baselines by up to $2.4\%$ NDCG@5 on Beauty and $8.0\%$ Recall@10 on Pet, and achieves the best performance on Office in the LLM-based setting. Further ablations on 2-level and code-only variants show that SIGER encodes semantic information more compactly and demonstrate the effectiveness of scale-aware decomposition.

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

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Peiyao Xiao, Juan Zha, Zheng Li, Huiyuan Chen, Chaosheng Dong, Xiaoyu Lu, Kaiyi Ji, Haiyang Zhang
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
