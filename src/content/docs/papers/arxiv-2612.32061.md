---
title: "MobiDraft-DiT: Speculative Decoding for Diffusion Transformers on Mobile SoCs"
description: "On mobile systems-on-chip (SoCs), text-to-image generation with diffusion transformers (DiTs) incurs high latency."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.32061) · [PDF](https://arxiv.org/pdf/2612.32061)

## 一句话摘要

On mobile systems-on-chip (SoCs), text-to-image generation with diffusion transformers (DiTs) incurs high latency.

## 为什么值得关注

待编辑增强。

## 摘要原文

On mobile systems-on-chip (SoCs), text-to-image generation with diffusion transformers (DiTs) incurs high latency. Speculative decoding can reduce this latency by drafting several denoising steps ahead and running the full target model on multiple latent representations in parallel to verify the drafts. On mobile SoCs, however, conventional speculative decoding performs redundant verification and leaves the GPU idle during denoising. We present MobiDraft-DiT, a speculative decoding framework for diffusion transformers on mobile SoCs. MobiDraft-DiT uses risk-based selective verification to choose which denoising steps to verify and reuses cached residuals to reduce verification computation. Its three-phase strategy schedules drafting and direct cached sampling to minimize total denoising cost. MobiDraft-DiT schedules GPU drafting and NPU verification graphs to overlap and uses shared buffers to exchange latent representations and hidden states. On the SM8650, MobiDraft-DiT achieves up to a 2.96x denoising speedup over Target-only in MNN-Diffusion and ONNX Runtime, with comparable generation quality. On the SM8750, it denoises a 256x256 image in 1.88 s using 100-step PixArt-{\Sigma} with a classifier-free guidance scale of 1.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tianen Song, Xiao Zhang, Yan Li, Mengbai Xiao, Dongxiao Yu
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
