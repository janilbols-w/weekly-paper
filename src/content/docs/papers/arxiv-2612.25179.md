---
title: "AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration"
description: "Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal."
---

**评分：40/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2612.25179) · [PDF](https://arxiv.org/pdf/2612.25179)

## 一句话摘要

Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal. Common frameworks make such migration practical, yet backend-specific implementations can introduce legitimate numerical differences under finite-precision arithmetic. Meanwhile, similar losses may conceal internal faults whose effects propagate through subsequent computations. Reliable diagnosis must distinguish permissible drift from material errors and separate their sources from downstream effects. We introduce AlignDiag, the first staged multi-source diagnostic framework for training migration. It builds a contract-grounded evidence library that distinguishes noise, permitted drift, and controlled faults while preserving their provenance and lineage. Building on this structured evidence, a semi-automated procedure selects role-aware rules without using evaluated metrics to define labels. With these rules fixed, AlignDiag automatically detects material divergence, localizes multiple error sources through iterative intervention, and uses targeted replay to verify their effects on downstream computations. Across our experiments, we organize 5,861 comparison pairs into 844 controlled groups covering expected variation and injected faults. Overall, AlignDiag achieves 98.61% accuracy distinguishing drift from faults. In prospective evaluations across GPU and NPU platforms, AlignDiag recovers injected source sets and validates endpoint recovery through joint interventions and individual withdrawals. When all sources are initially visible, multi-source localization reduces scans by 36.0% over a one-at-a-time strategy while preserving complete source recovery.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tianyi Zhou, Zhixin Wang, Junwei Chen, Siyuan Feng
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
