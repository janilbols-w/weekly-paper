---
title: "REFILL: Post-Answer Cache Completion with Pixel Pre-Pruning for Efficient Multi-Turn Vision-Language Models"
description: "High-resolution vision-language models process numerous visual tokens, making inference computationally expensive."
---

**评分：52/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.14464) · [PDF](https://arxiv.org/pdf/2612.14464)

## 一句话摘要

High-resolution vision-language models process numerous visual tokens, making inference computationally expensive.

## 为什么值得关注

待编辑增强。

## 摘要原文

High-resolution vision-language models process numerous visual tokens, making inference computationally expensive. Visual token pruning reduces this cost, but many methods focus on single-turn inference. In multi-turn interactions, users may ask different questions about the same image. Reusing a cache pruned for the first question may prevent access to information needed later, while recomputing the visual context incurs repeated computation. We propose REFILL, a training-free method that separates first-answer computation from reusable visual key-value (KV) cache preparation. REFILL applies resolution-corrected pixel pruning before visual encoding and selects question-relevant tokens at an intermediate language-model layer for the first answer. Afterward, it completes the retained pool's upper-layer KV cache from stored hidden states, allowing subsequent questions to select different subsets. Across six benchmarks on InternVL3, InternVL3.5, and Qwen2.5-VL, REFILL speeds up the first answer by 1.39-1.43x on InternVL and 1.16-1.17x on Qwen2.5-VL in GPU time, excluding CPU preprocessing, while keeping six-task mean accuracy within 1.2 points of inference without visual-token pruning on first and later turns. In document dialogs with accumulated history, completion significantly improves later-turn accuracy over reusing the visual cache pruned for the first question in five of six model-task pairs, by 3.4-22.1 points. Completion adds computation, but its latency can be hidden when sufficient idle time and spare GPU capacity are available between turns.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Minyoung Lee, Ki-Seok Chung
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/lmo970901/REFILL](https://github.com/lmo970901/REFILL)
- 阅读深度：metadata
