---
title: "Deploying Qwen3-1.7B on iPhone with Apple Core AI: A Static W8 Implementation and Same-Device Profile Evaluation"
description: "Apple's public coreai-models repository contained no Qwen3-1.7B preset at the audited commit."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.35585) · [PDF](https://arxiv.org/pdf/2612.35585)

## 一句话摘要

Apple's public coreai-models repository contained no Qwen3-1.7B preset at the audited commit.

## 为什么值得关注

待编辑增强。

## 摘要原文

Apple's public coreai-models repository contained no Qwen3-1.7B preset at the audited commit. We implement a version-pinned static iOS path with per-tensor W8 K-means-palettized transformer projections, a separately INT8-quantized tied embedding, FP16 compute, fixed KV state, a 4,096-token context, and h16p ahead-of-time compilation with Neural Engine-preferred compute. The selected W8 mechanism achieved 0.996598 mean and 0.959625 minimum logit cosine on a frozen holdout, 98.37% top-1 agreement, and a 0.003167 mean NLL delta relative to frozen uncompressed-reference outputs. On an iPhone 15 Pro running iOS 27, the historical W8 artifact completed four six-case suites. An Instruments trace recorded 547 MPSGraph program intervals and 547 Apple Neural Engine Prediction intervals, supporting ANE participation in the traced run. A separate public W8 rebuild also passed a six-case device suite. We compare this Static-W8 profile with a Dynamic-INT4 profile on the same device using a frozen 300-example CMRC2018 subset. Static-W8 scored 59.33 EM / 81.70 F1 and Dynamic-INT4 scored 57.67 EM / 81.42 F1; both paired confidence intervals included zero. Dynamic-INT4 used less storage and peak process memory and decoded faster, while Static-W8 reached the first token sooner and completed the near-4K prefill workload in less time. Because the profiles differ in several coupled design choices, these measurements compare deployable configurations rather than isolated precision or compute-unit effects.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 4 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4, int8, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yi Shi, Mengni Wu
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
