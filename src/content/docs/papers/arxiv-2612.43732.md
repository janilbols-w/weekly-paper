---
title: "CacheAdapter: Accelerating Diffusion Transformers via Step-Level Feature Distillation"
description: "Diffusion Transformers (DiTs) show exceptional generation quality, but their inference latency limits practical deployment."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43732) · [PDF](https://arxiv.org/pdf/2612.43732)

## 一句话摘要

Diffusion Transformers (DiTs) show exceptional generation quality, but their inference latency limits practical deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion Transformers (DiTs) show exceptional generation quality, but their inference latency limits practical deployment. While feature caching offers a training-free acceleration alternative, existing methods suffer from severe performance degradation due to discrepancies caused by feature reuse. In this paper, we observe that feature variations across consecutive denoising steps exhibit strong patterns. Leveraging this insight, we propose CacheAdapter, a lightweight framework that boosts baseline feature reuse by introducing a precise compensation term. Specifically, we train lightweight adapter modules via Step-Level Feature Distillation to capture the model's feature dynamics at skipped timesteps, explicitly mitigating reuse discrepancies. CacheAdapter is highly data- and compute-efficient: it trains on a small set of text prompts without requiring ground-truth images or videos, at a one-time cost of only a few GPU-hours per backbone and cache schedule. Experimental results show that CacheAdapter significantly enhances various state-of-the-art cache baselines with negligible overhead. For instance, it achieves a 5.82$\times$ acceleration on FLUX.1-dev (12B) and elevates the GenEval score from 61.4 to 64.8, while incurring a mere 0.3\% inference overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Fengyuan Sun, Hui Chen, Ao Wang, Dandan Zheng, Jingdong Chen, Jungong Han, Guiguang Ding
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
