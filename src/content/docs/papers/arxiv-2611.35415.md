---
title: "Scaling Dataset Distillation to Large Vision-Language Models with Language-Label Mixing"
description: "Dataset distillation for pre-trained models seeks a small synthetic set on which a lightweight head fitted on a frozen backbone matches a head fitted on the full training set."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.35415) · [PDF](https://arxiv.org/pdf/2611.35415)

## 一句话摘要

Dataset distillation for pre-trained models seeks a small synthetic set on which a lightweight head fitted on a frozen backbone matches a head fitted on the full training set.

## 为什么值得关注

待编辑增强。

## 摘要原文

Dataset distillation for pre-trained models seeks a small synthetic set on which a lightweight head fitted on a frozen backbone matches a head fitted on the full training set. Existing methods use one-hot labels, which ignore how classes relate, and remain well below full-data accuracy at one image per class. We distill through large vision-language models (VLMs) such as Qwen3-VL and DeepSeek-VL2, whose language models supply class semantics but which provide neither a global image embedding nor a text embedding aligned with visual features. Our method, Language-Label Mixing Dataset Distillation (LLM-DD), pools the visual tokens at the input of the language model without executing the decoder, and supervises a closed-form ridge adapter with targets that mix language-derived class anchors with orthogonal label codes. We show that language guidance adds no cost to the closed-form solve, which depends on the language model only through a class-level kernel. On ImageNet-100 with one image per class, LLM-DD is within 2.41 points of full-data training, compared with 5.6 points for the strongest prior method. Compared with gradient matching on the encoder parameters of the same VLMs, it is more accurate, up to 21.5x faster, and transfers better to unseen encoders.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Bincheng Peng, Guang Li, Ping Liu, Takahiro Ogawa, Miki Haseyama
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
