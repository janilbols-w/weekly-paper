---
title: "Two-Matrix Transformation: Post-Training Quantization for Dual-Valued Networks"
description: "Post-training quantization is widely used to compress large neural networks, and rotation-based methods such as QuaRot, SpinQuant, and FlatQuant are effective for real-valued transformer models."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.31600) · [PDF](https://arxiv.org/pdf/2612.31600)

## 一句话摘要

Post-training quantization is widely used to compress large neural networks, and rotation-based methods such as QuaRot, SpinQuant, and FlatQuant are effective for real-valued transformer models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training quantization is widely used to compress large neural networks, and rotation-based methods such as QuaRot, SpinQuant, and FlatQuant are effective for real-valued transformer models. Dual-valued (hypercomplex) networks use dual-number arithmetic for parameter efficiency, but they raise two PTQ questions that are absent in real-valued models: how to define a FlatQuant-style transformation in dual algebra, and how to quantize the coupled real and dual branches. We introduce Two-Matrix Transformation (TMT), a post-training quantization method that extends FlatQuant as a dual-linear reparameterization with learnable matrices $P_r$ and $Q_d$. On dual BERT W3A3, quantizing the real and dual branches with separate activation quantizers is the single largest factor, adding 9.11 Avg-5 points over a joint quantizer (95% CI 8.99-9.24). On top of this branch-aware quantizer, attention-only TMT reaches 81.17 Avg-5 under task-standard metrics, improving over direct-inverse FlatQuant by 2.38 points (95% CI 2.08-2.69); QuaRot- and SpinQuant-style baselines remain competitive within limited-seed uncertainty.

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

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Vasiliy Alekseev, Egor Maximov, Aleksandr Prutko, Vadim Abronin, Alexander Potemkin, Mikhail Bakulin, Maxim Gordeev, Aleksandr Zuev, Aleksei Goncharov
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
