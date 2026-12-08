---
title: "GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models"
description: "Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.06802) · [PDF](https://arxiv.org/pdf/2612.06802)

## 一句话摘要

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons.

## 为什么值得关注

待编辑增强。

## 摘要原文

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework in which a single observation-only 20-step forward-kinematics anchor--learned in 3,000 frozen-VLM steps without depth encoders or flow distillation--jointly guides high-precision contact manipulation, few-step flow generation, and adaptive execution. Injected via a zero-initialized additive residual, this 3D anchor sharpens contact precision and guides few-step denoising from the first Euler step; at inference, a lightweight CPU HorizonRouterMLP reuses the same anchor with the step-1 Euler draft to shorten horizons near contact and lengthen them in free space. Across SmolVLA and $\pi_{0.5}$, GRACE-VLA ranks first in overall success among five baselines on $\pi_{0.5}$ RoboMimic with negligible head overhead and improves four-seed Square success by +5.25 pp. On ToolHang's 1.25 mm per-side clearance, zero-shot LIBERO-calibrated HorizonRouterMLP sustains +13.50 pp over fixed $h=10$ across four SmolVLA seeds while cutting VLM calls by over a third, and on default-seed Clean LIBERO $\pi_{0.5}$ reaches 5.52x speedup and 211.1 Hz amortized throughput at 98.25% success rate (100% on LIBERO-Long) on a single RTX 4090.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhuolun Zhong, Yaolin Wang, Fengyuan Zuo, Minquan Zhang, Runchen Lin, Qixiang Jiang, Hao Li
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
