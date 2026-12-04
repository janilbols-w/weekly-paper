---
title: "Scaling Mixture-of-Experts Image Generators with Better Representations"
description: "Sparse mixture-of-experts (MoE) architectures let language models grow to trillions of parameters while activating only 3-10% of them per token."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.41781) · [PDF](https://arxiv.org/pdf/2611.41781)

## 一句话摘要

Sparse mixture-of-experts (MoE) architectures let language models grow to trillions of parameters while activating only 3-10% of them per token.

## 为什么值得关注

待编辑增强。

## 摘要原文

Sparse mixture-of-experts (MoE) architectures let language models grow to trillions of parameters while activating only 3-10% of them per token. Visual generators have not followed: most state-of-the-art models remain dense, and when experts are added while each token activates the same number of them, the gains eventually plateau. We call this the Sparsity Ceiling. The experts remain utilized, so routing collapse does not explain this plateau; instead, we argue that it stems from the semantically weak representations learned from reconstruction or denoising alone, which leave the experts little to specialize on. We introduce Repr-MoE, which grounds the generator in pretrained visual knowledge, either by aligning the denoiser's intermediate features with a frozen vision encoder or by generating in a semantic latent space, while retaining standard top-K routing. With stronger representations, Repr-MoE breaks the Sparsity Ceiling: on ImageNet 256x256, increasing the expert count from 256 to 1024 reduces unguided FID by up to 23%. Paired with multi-head latent experts and the MuonH optimizer, Repr-MoEs match the guided FID of dense models with about half the per-image FLOPs, reach the final FIDs of PixelDiT and RAE in 4.1x fewer epochs, and achieve state-of-the-art FIDs of 1.32 without guidance and 0.98 with guidance after 80 epochs. In text-to-image generation, a pixel-space Repr-MoE that activates only 10% of its 11.2B parameters outperforms strong pixel-space baselines on GenEval, DPG and Qwen-Image-Bench (QBench) at both 512 and 1024 resolution, and is comparable on GenEval and QBench to latent-space models that activate 2-18x as many parameters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Junchen Liu, Wei Xiong, Ruofan Liang, Xuanchi Ren, Zian Wang, Yifan Lu, Sanja Fidler, Jialiang Wang, Shalini De Mello, Haithem Turki
- 发布：2026-11-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
