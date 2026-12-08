---
title: "CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition"
description: "Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.06841) · [PDF](https://arxiv.org/pdf/2612.06841)

## 一句话摘要

Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult. Discrete hard-label rewards cannot capture the continuous and subjective nature of human affect, while unconstrained process rewards reinforce reasoning that is logically coherent but factually incorrect. We identify two interconnected failure modes: reasoning-answer inconsistency and coherent hallucination. To address them, we propose CARPO (Calibrated Affective Reasoning Policy Optimization), a GRPO-based reinforcement learning framework that anchors reasoning consistency in prediction correctness. Its core mechanism, correctness-anchored adaptive modulation, gates the consistency reward quadratically by classification evidence, so that coherence is credited in proportion to correctness rather than independently of it, and requires neither a learned reward model nor an external verifier. Two components supply the quantities this gate acts on. Hierarchical minimal-sufficient evidence distillation compresses free-text reasoning into quantifiable, causally grounded intermediate states, forming an information bottleneck. On these states, process self-consistency measures agreement among cue-level affect, candidate distributions, and the final prediction on the continuous valence-arousal (VA) manifold, while a peak penalty acts as an uncertainty calibrator that keeps plausible ambiguity instead of unwarranted certainty. Experiments on multiple benchmarks demonstrate that CARPO achieves state-of-the-art emotion recognition with competitive reasoning quality, with ablations showing that the correctness gate and the peak penalty each contribute to the imbalance-sensitive metrics.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haobo Liang, Changsheng Ma, Jiajie Jing, Baozhen An, Kai Li, Bin Hu, Minqiang Yang
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
