---
title: "Is Bias-Free Architecture Really Free?"
description: "Modern language models omit additive linear biases, rescale token norms without subtracting means, and encode token positions through coordinate rotations."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.14224) · [PDF](https://arxiv.org/pdf/2612.14224)

## 一句话摘要

Modern language models omit additive linear biases, rescale token norms without subtracting means, and encode token positions through coordinate rotations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern language models omit additive linear biases, rescale token norms without subtracting means, and encode token positions through coordinate rotations. Although unchanged next-token perplexity makes explicit biases appear redundant, we show that origin-fixing blocks satisfy threshold and positional constraints by maintaining a shared cross-token activation vector alongside elevated variance on offset-carrying coordinates. During pretraining, this shared vector supplies gate thresholds, rotary positional carriers, and unigram readout priors without harming next-token loss, while Softmax cancels uniform candidate shifts over a fixed unrotated set such as Softmax routers. At deployment, multi-token pooling breaks this cancellation through two distinct geometric effects: subtracting the corpus mean eliminates angular cone collapse across pooled passages, whereas equalizing channel standard deviations governs dot-product retrieval ranking across all 12 tested model-benchmark pairs. When block-compressed sparse attention feeds fine-grained Mixture-of-Experts layers, static key offsets distort low-bit block indexing upstream while sparse Softmax truncation shifts post-attention outputs across narrow expert-routing margins downstream. Calibrating lightweight external statistics at each interface yields separable, complementary gains across quantization bitwidths on a frozen 40-layer 35B sparse-expert model, while removing router input second-moment spikes during continual adaptation and isolating router centering from explicit zero-sum constraints in causal pretraining. Code is available at https://github.com/ckpassenger/BiasFree.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Ke Cheng, Xin Xu, Zhisheng Zhong, Yue Liu, Jun Zhang
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/ckpassenger/BiasFree](https://github.com/ckpassenger/BiasFree)
- 阅读深度：metadata
