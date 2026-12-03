---
title: "Quantization Everywhere with Rotated Fourier Surrogate"
description: "Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE)."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.00568) · [PDF](https://arxiv.org/pdf/2612.00568)

## 一句话摘要

Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE).

## 为什么值得关注

待编辑增强。

## 摘要原文

Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE). However, STE discards the structure of the quantization operator by replacing its derivative with an identity mapping, resulting in a mismatch between the forward and backward passes that can fundamentally limit the achievable quality of quantized models. To address this limitation, we introduce Rotated Fourier Surrogate (RFS), a unified framework that extends STE with a principled gradient estimator. RFS analytically reflects the structure of quantization while remaining stable and computationally efficient. We further provide rigorous theoretical guarantees for RFS, demonstrating well-conditioned gradients and favorable optimization properties. Moreover, RFS is plug-and-play and incurs negligible computational overhead with our optimized kernel. We extensively evaluate RFS across diverse quantization paradigms, spanning integer and floating-point quantization, weight and activation quantization, as well as quantization-aware training, quantization-aware distillation, and post-training quantization. Our experiments cover a broad spectrum of architectures, including large language models, diffusion language models, vision transformers, and convolutional neural networks, as well as diverse applications including generative recommendation, image classification, pre-training, and reasoning post-training. Across these diverse settings, RFS consistently improves upon strong state-of-the-art quantization baselines, demonstrating its broad applicability across quantization paradigms, model architectures, and applications.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tianyi Chen, Sihan Chen, Xiaoyi Qu, Dan Zhao, Ruomei Yan, Can Goksen, Zhou Fang, Jean-Pascal Billaud, Maziar Sanjabi, Jason Li, Philippe Lacaille, Zejun Huang, Kunyu Cai, Christina Huang, Anil Ramakrishna, Daqi Sun, Mingfu Liang, Chongyang Bai, Henry Ma, Zaiwei Zhang, Yanhui Guo, Dian Yu, Feng Qi, Ankit Peshin, Yufei Li, Zhou Wang, Zhe Xu, Kevin Huang, Brooke Bian, Luming Liang, Yuzhen Huang, Shike Mei, Yavuz Yetim, Liyuan Li, Chao Li, Gaoxiang Liu, Sandeep Pandey, Xi Liu, Frank Shyu, Luke Simon
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
