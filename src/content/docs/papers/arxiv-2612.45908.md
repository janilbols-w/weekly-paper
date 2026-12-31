---
title: "ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation"
description: "Recent video generation models have advanced substantially in visual fidelity and motion modeling, yet generated videos still suffer from semantic and temporal inconsistencies."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.45908) · [PDF](https://arxiv.org/pdf/2612.45908)

## 一句话摘要

Recent video generation models have advanced substantially in visual fidelity and motion modeling, yet generated videos still suffer from semantic and temporal inconsistencies.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recent video generation models have advanced substantially in visual fidelity and motion modeling, yet generated videos still suffer from semantic and temporal inconsistencies. This limitation has motivated Reflective Video Generation (RVG), a paradigm that introduces explicit reflection and correction into the generation process. We introduce ReKey-Bench to evaluate RVG. It comprises 400 video cases and 784 keyframe evaluation samples, covering keyframe verification, rectification, and downstream video improvement. Evaluation of existing vision-language models (VLMs) on ReKey-Bench reveals that they may overlook visual errors or produce rectifications that violate the keyframe plan. To address these limitations, we propose ReKey, an agent framework for evidence-grounded keyframe reflection. We train its reflection agent through on-policy self-distillation, providing a frozen teacher with question-answer-evidence (QAE) as privileged context. ReKey achieves gains of 13.3 points in keyframe verification F1 and 15.9 points in keyframe rectification score over Qwen3.5 on ReKey-Bench, while also improving downstream video generation and achieving consistent gains on T2V-CompBench and VBench-2.0.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xinghua Lou, Junjie Wang, Yitong Hong, Gezhong Pan, Yifan Yang, Yunxin Li, Xin Tao, Baotian Hu, Zhuotao Tian
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
