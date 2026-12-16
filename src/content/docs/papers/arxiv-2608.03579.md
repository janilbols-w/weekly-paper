---
title: "Pin Once, Swap Light: Subspace-Aligned Centroid-Residual Training for Efficient Ultra-LoRA Serving"
description: "Modern multi-tenant Low-Rank Adaptation (LoRA) serving systems concurrently host tens to hundreds of LoRA adapters."
---

**评分：42/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2608.03579) · [PDF](https://arxiv.org/pdf/2608.03579)

## 一句话摘要

Modern multi-tenant Low-Rank Adaptation (LoRA) serving systems concurrently host tens to hundreds of LoRA adapters.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern multi-tenant Low-Rank Adaptation (LoRA) serving systems concurrently host tens to hundreds of LoRA adapters. Though powerful, this introduces a trade-off between serving efficiency and task performance: higher-rank adapters generally achieve better downstream task performance, but their GPU VRAM footprint and Host-to-Device (H2D) PCIe swapping overhead severely constrain scalability. Conversely, ultra-low-rank adapters ($r \le 4$) minimize both GPU VRAM footprint and PCIe transfer overhead, but suffer from downstream task performance degradation. To solve this problem, we propose Subspace-Aligned LoRA Training (SALT), a serving-aware hierarchical fine-tuning framework. Our solution operates in three phases. First, a provider trains high-capacity domain centroids on public data within the domain using a novel alignment regularizer that aligns in-domain task subspaces into a unified basis. Next, tenants fine-tune ultra-low-rank residual adapters on private data atop those frozen centroids. Finally, during inference, the provider pins the centroid in GPU VRAM and dynamically swaps in tenant residuals on demand. Across LLMs of varying scales, SALT largely recovers high-rank adapter performance using ultra-low-rank residuals while reducing the dynamically swapped per-tenant adapter footprint by up to 16x. Integrated into vLLM, SALT improves the serving throughput by up to 51% under PCIe bandwidth pressure and 28% under GPU VRAM constraints.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 8 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: multi-tenant
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiang Li, Pengcheng Wang, Huazheng Wang, Saurabh Bagchi
- 发布：2026-08-05；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
