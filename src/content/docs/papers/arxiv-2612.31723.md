---
title: "Big Model, Fixed GPUs: Multi-GPU LLM Inference That Fits, Runs Fast, and Stays Accurate"
description: "A team may need to run a large model on the GPUs it already has."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.31723) · [PDF](https://arxiv.org/pdf/2612.31723)

## 一句话摘要

A team may need to run a large model on the GPUs it already has.

## 为什么值得关注

待编辑增强。

## 摘要原文

A team may need to run a large model on the GPUs it already has. Which settings help the model fit, reduce request time, and preserve answer quality? We study this question for Qwen3.5-122B-A10B on eight NVIDIA A100 40GB GPUs, using prompts of 32K to 256K tokens and the RULER benchmark. We compare six groups of settings, from how work is shared across GPUs to precision and request concurrency. BF16 inference is demonstrated through 256K. At 128K, the initial layer-dispatched runner takes a median of 105.9 s per request; a tensor-parallel vLLM configuration with larger prefill chunks takes 7.23 s, about 15x faster. Increasing the chunk size alone loses no previously correct answer against default vLLM on 1,008 items. Lower precision provides more cache capacity, but its speed and quality effects differ. Int4 reduces request time by 9.5% against default BF16 while losing three correct answers on 360 items and failing the category-quality requirement. The results lead to a practical decision procedure: check memory and request admission, identify the phase that takes the time, and evaluate each change against the workload and accuracy it must support.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int4
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Luv Verma
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
