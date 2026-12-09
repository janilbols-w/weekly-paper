---
title: "TranscribePsy-250M: Pareto-Optimal Multilingual Speech Recognition for On-Device Use"
description: "In this technical report, we introduce TranscribePsy-250M, a family of compact multilingual speech recognition models for on-device use."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.01891) · [PDF](https://arxiv.org/pdf/2612.01891)

## 一句话摘要

In this technical report, we introduce TranscribePsy-250M, a family of compact multilingual speech recognition models for on-device use.

## 为什么值得关注

待编辑增强。

## 摘要原文

In this technical report, we introduce TranscribePsy-250M, a family of compact multilingual speech recognition models for on-device use. TranscribePsy-250M-EU covers 25 European languages and uses CAFE, a feature distillation method with language-routed adapters. TranscribePsy-250M-EU-sub covers the eight languages of Multilingual LibriSpeech (MLS). We also release two on-device builds of each model: an 8-bit (Q8_0) GGUF model and a 6-bit palettized Core ML model for the Apple Neural Engine (ANE). All models are initialized by structured pruning of Parakeet-TDT-0.6B-v3 and trained by knowledge distillation on 564k hours of speech. TranscribePsy-250M-EU reaches a word error rate (WER) of 8.02 on the 16 English and multilingual test sets of the Open ASR Leaderboard, 6.58 on the MLS test sets of eight languages and 21.56 on the Common Voice v25 test sets of 24 languages, ahead of every model of similar size that we evaluate. TranscribePsy-250M-EU-sub lowers the first two to 7.50 and 5.87, and sets the new Pareto frontier of multilingual WER and model size on the official Open ASR Leaderboard. On six phones, the GGUF builds of both models run at a real-time factor of 0.026 to 0.075 and have lower latency and memory than all six other systems we compare. On the ANE, the Core ML build of TranscribePsy-250M-EU runs up to 403 times faster than real time. Compared with a state-of-the-art Core ML model, TranscribePsy-250M-EU-sub-coreml is better on every inference metric we measure. All models are released under the Apache 2.0 license.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tianchi Liu, Nicholas Moratelli, Mohammadreza Zolfaghari, Khurram Azeem Hashmi, Rishabh Jain, Louis Lu, Chang Dae Park, Pengfei Wei, Amril Nazir
- 发布：2026-12-02；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
