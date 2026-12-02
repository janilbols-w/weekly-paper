---
title: "Do Time-Series Foundation Models Generalize Across Load? A Leakage-Safe Current-Signature Benchmark for Broken-Rotor-Bar Diagnosis"
description: "Time-series foundation models and large language models (LLMs) are increasingly proposed for machine fault diagnosis, but most reported gains come from evaluations in which training and test windows share recordings and operating conditions."
---

**评分：49/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2611.39203) · [PDF](https://arxiv.org/pdf/2611.39203)

## 一句话摘要

Time-series foundation models and large language models (LLMs) are increasingly proposed for machine fault diagnosis, but most reported gains come from evaluations in which training and test windows share recordings and operating conditions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Time-series foundation models and large language models (LLMs) are increasingly proposed for machine fault diagnosis, but most reported gains come from evaluations in which training and test windows share recordings and operating conditions. We present a leakage-safe benchmark for broken-rotor-bar diagnosis from stator current (motor current signature analysis, MCSA) on a public laboratory dataset (five severities, eight load levels, ten repetitions), in which every recording is assigned to a single split and generalization to unseen loads is tested explicitly. We compare a compact 1D CNN, the MOMENT foundation model (frozen and LoRA-adapted), an LLM fed with textual signal descriptors, and a learned bridge that maps MOMENT tokens into a small LLM (Qwen3-0.6B) answering typed multiple-choice questions. Within the training loads, nearly all methods classify every test recording correctly. Under load interpolation, the frozen foundation model is the bottleneck: the bridge on frozen MOMENT reaches 0.62 recording-level accuracy on the number of broken bars, whereas adapting MOMENT with LoRA raises the bridge to 0.82, statistically indistinguishable from the CNN (0.82; paired bootstrap difference +0.01, 95% CI [-0.04, 0.06]), at about 500 times the inference latency and with slightly worse calibration. Extrapolating from high to low load fails for every method (0.22-0.40). A spectral analysis links this failure to physical observability: the lower sideband at (1-2s)f separates healthy and four-bar rotors by 17 dB at 4 N m but only 2.4 dB at 0.5 N m, where it lies 0.5 Hz from the fundamental. We also specify a complete evaluation protocol for this question, including the experiments still in progress (leave-one-load-out, a slip-aligned classical MCSA baseline, a bridge-versus-rules ablation, paraphrase consistency and per-load calibration), and mark which results are already available.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 17 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Pedro Henrique Oliveira Silva (Universidade Federal de Juiz de Fora)
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
