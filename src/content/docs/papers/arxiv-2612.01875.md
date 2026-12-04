---
title: "Time-Reversal On-Policy Distillation for Video LLMs"
description: "Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.01875) · [PDF](https://arxiv.org/pdf/2612.01875)

## 一句话摘要

Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition.

## 为什么值得关注

待编辑增强。

## 摘要原文

Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition. While they have become increasingly capable of recognizing objects, scenes, and individual actions in videos, understanding how these events unfold over time remains challenging. In particular, they often struggle to distinguish a video from the same video played backwards, revealing a weakness in their ability to capture temporal directionality. We observe that Video-LLMs encode temporal direction information in their intermediate hidden representations, yet fail to reliably express it in their predictions. To address this, we employ temporal reversal as a source of counterfactual supervision: by considering a video alongside its exact reversal, we encourage the model to distinguish predictions associated with the correct temporal ordering from those associated with the opposite ordering. We propose time-reversal on-policy distillation (TRoD), which trains a student to selectively amplify the direction-sensitive component of a frozen teacher's predictions while retaining their shared, direction-invariant information, without requiring directional labels, external rewards, or architectural changes. We provide theoretical analysis to explain how TRoD improves temporal directionality and demonstrate its effectiveness across multiple Video-LLMs, improving the average score across eight temporal benchmark measures.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Samyak Jha, Harshvardhan Saini, Junho Kim, James M. Rehg
- 发布：2026-12-02；更新：2026-12-03
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
