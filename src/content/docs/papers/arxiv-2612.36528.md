---
title: "CueDuet: Distilling What to Say and How to Speak for Paralinguistic-Aware Spoken Dialogue"
description: "Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.36528) · [PDF](https://arxiv.org/pdf/2612.36528)

## 一句话摘要

Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speech language models have made substantial progress in spoken interaction, yet adapting response content and vocal delivery to paralinguistic cues remains challenging. Teacher-guided adaptation can transfer cue-informed dialogue behavior, but its supervision mixes general response capabilities with the local adjustments needed for paralinguistic cues. Moreover, appropriate wording alone does not ensure that the generated speech conveys a suitable vocal style. We propose CueDuet, a dual-stream on-policy distillation framework that addresses these complementary needs through teacher supervision on student-generated responses. For the text stream, a single teacher evaluates the same response prefix from cue-aware and cue-agnostic perspectives; divergence between its predictions determines where to emphasize supervision for paralinguistic adaptation. For the speech stream, a speech teacher adapted on expressive text--speech pairs conditions on the student's reply, guiding speech generation toward faithful content and an appropriate style. The evaluation covers emotion- and age-sensitive dialogue across three benchmarks and two architecturally distinct speech language models, comparing offline distillation and standard on-policy distillation baselines. Across both backbones, CueDuet improves cue-responsive content and vocal delivery over offline and standard on-policy distillation, with particularly strong gains in cue-grounded safety. Text-loss analyses show that CueDuet consistently concentrates supervision on cue-responsive positions throughout training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yun Hong, Yan Zhou, Yang Feng
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
