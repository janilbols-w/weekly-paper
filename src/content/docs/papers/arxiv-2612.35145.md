---
title: "PTQ4SAM3D: Post-Training Quantization for 3Dfying Anything Model"
description: "Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment."
---

**评分：50/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.35145) · [PDF](https://arxiv.org/pdf/2612.35145)

## 一句话摘要

Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment. Post-Training Quantization (PTQ) offers a promising solution, yet existing methods exhibit considerable performance degradation. Our investigation reveals two distinctive quantization challenges: distributional heterogeneity within the Mixture-of-Transformers architecture and nonuniform geometric sensitivity to quantization errors. To address these challenges, we propose PTQ4SAM3D, an architecture- and geometry-aware PTQ framework. Cross-Stream Reparameterization (CSR) reconciles the distinct scaling requirements of the shape and pose streams and balances heterogeneous query and key distributions through equivalent transformations at no additional inference cost. Geometry-Preserving Reconstruction (GPR) incorporates geometric information into block-wise reconstruction to prioritize boundary feature fidelity and preserve local feature contrasts. Extensive experiments across two datasets demonstrate the consistent superiority of PTQ4SAM3D across varying quantization precisions and baselines. Our GPU acceleration engine further achieves up to 1.72x end-to-end speedup over FP16 inference on the NVIDIA RTX 5090.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Wenlun Zhang, Yunshan Zhong, Zihao Ding, Zhen Xu, Xinghao Lu, Kentaro Yoshioka
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
