---
title: "Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs"
description: "Encoder-free omnimodal models use a shared model for audio-visual representation learning and language processing."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.33695) · [PDF](https://arxiv.org/pdf/2612.33695)

## 一句话摘要

Encoder-free omnimodal models use a shared model for audio-visual representation learning and language processing.

## 为什么值得关注

待编辑增强。

## 摘要原文

Encoder-free omnimodal models use a shared model for audio-visual representation learning and language processing. This end-to-end design adapts perceptual features to downstream tasks without coordinating separate modality networks. However, long sequences of raw audio and visual tokens make inference costly. Pruning could reduce this cost, but existing methods expect pre-encoded features and a clear encoder boundary; encoder-free models provide neither. We find that effective pruning must jointly consider modality ordering, which controls causal information flow, and depth-dependent token allocation, which follows changing token roles. These findings yield a training-free strategy that improves the accuracy-compute trade-off, retaining near-dense accuracy at roughly half the compute cost. They also allow for more effective adaptations of existing pruning methods to encoder-free models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hugo Malard, Michel Olvera, Prem Seetharaman, Slim Essid, Ga\"el Richard, Juan Pablo Bello, St\'ephane Lathuili\`ere
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
