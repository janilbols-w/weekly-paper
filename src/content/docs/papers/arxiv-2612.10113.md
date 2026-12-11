---
title: "SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions"
description: "An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](http://arxiv.org/abs/2612.10113v1) · [PDF](https://arxiv.org/pdf/2612.10113v1)

## 一句话摘要

An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it.

## 为什么值得关注

待编辑增强。

## 摘要原文

An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it. Clinicians often read several of these images together. However, existing generative models handle one modality or dimensionality at a time, and none generates a volume together with its en-face image. We present SynOphsis, a unified ophthalmic generative model built on a joint token space for 2D images and 3D volumes. Shape-specific patch embedders place the latents of one frozen autoencoder on a common token grid, so a single stochastic-interpolant transformer denoises a volume and its en-face image as one self-attention sequence. Conditioning is thus a mask over this sequence, so any subset of the images can condition the others. One checkpoint therefore covers eleven 2D modalities, three volume protocols, completion from sparse observations, and generation conditioned on a paired image, modality and device. In contrast, each conditioning baseline carries a module built for one task family. On the tasks these baselines support, SynOphsis keeps their volumetric reconstruction accuracy, and joint tokenization adds under 0.01% of the parameters. Our SiT-based 3D-aware architecture also improves volume generation, and given the same observed B-scans, SynOphsis exceeds the retrained 3D latent diffusion baseline by 3.39 dB PSNR on average. On held-out internal OCT volumes, SynOphsis lowers FVD from that baseline's 56.2 to 32.9, near the real-data floor of 29.5. A volume and en-face image that SynOphsis generates together show the same eye, matching through their vessels with AUROC 0.896, against 0.973 for acquired pairs. A disease classifier trained only on SynOphsis volumes matches one trained on as many acquired volumes in five of six evaluations. Adding SynOphsis volumes raises the classifier's internal AUROC from about 0.59 to 0.76-0.83 when acquired volumes are scarce.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuekai Xu, Zixuan Liu, Aaron Honjaya, Yue Wu, Linda Shapiro, Naoto Usuyama, Sheng Zhang, Guanghui Qin, Tristan Naumann, Aaron Lee, Hoifung Poon, Sheng Wang
- 发布：2026-12-06；更新：2026-12-06
- 来源：arXiv；Venue：未确认
- 代码：[https://github.com/ZucksLiu/SynOphsis](https://github.com/ZucksLiu/SynOphsis)
- 阅读深度：metadata
