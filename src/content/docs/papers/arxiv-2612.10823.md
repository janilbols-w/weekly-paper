---
title: "TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs"
description: "Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823)

## 一句话摘要

Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the cost of degraded generation quality. We propose TinyLoop, a parameter-efficient framework that combines structured depth pruning with selective, weight-shared reuse of retained blocks to recover computational depth. Our key observation is that retained blocks exhibit different sensitivities to repeated execution. To exploit this heterogeneity, TinyLoop learns per-block execution counts through compute-aware loop allocation. We then fine-tune the looped student with intermediate feature distillation from the pretrained teacher to recover generation quality. We evaluate TinyLoop on DiT and JiT for class-conditional image generation and on Qwen-Image for text-to-image generation. Experiments show that TinyLoop reduces the parameter count of DiT-XL/2 by 49.6%, with FID-50K increasing from 2.27 to 2.76 on ImageNet $256\times256$.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu, Bo Li, Bin Li, Xuhui Fan, Chi-Man Pun, Xiaodong Cun
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
