---
title: "Loop-Aware Compression for Looped Mixture-of-Experts: Pass-Stratified Expert Pruning and L2-Anchored Differentiable GGUF Block-Scale Distillation"
description: "In a looped mixture-of-experts language model, one set of weights must serve several passes through the same layers."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.43567) · [PDF](https://arxiv.org/pdf/2612.43567)

## 一句话摘要

In a looped mixture-of-experts language model, one set of weights must serve several passes through the same layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

In a looped mixture-of-experts language model, one set of weights must serve several passes through the same layers. We study how this constraint affects expert pruning and low-bit quantization in Inkling-2-Mini, a 26.4-billion-parameter multimodal model. At the exit of its shared core, the first and third passes share nine of their 32 highest-ranked experts, compared with 29 at an interior layer. We evaluate two ways to reduce memory use. LA-REAP combines pass-specific rankings with a quota for visual inputs. At 64 of 128 experts per layer, the tuned model reduces mean forward KL divergence from 0.5793 to 0.5193 relative to pooled contribution mass on the validation set used for selection. The gain comes from six synthetic interface prompts. On WikiText-2, divergence increases slightly from 0.3918 to 0.3954. LA-Quant retains all experts, assigns precision using measured sensitivity, and distills quantization scales with a penalty for departing from their initial values. Its 7.74 GB checkpoint passes 140 of 164 HumanEval problems, compared with 146 for an eight-bit reference. On a 200-item HellaSwag subset it scores 50.5%, compared with 66.5% for the same reference. On an RTX 3060, speculative decoding raises the mean decode rate across four prompts from 49.6 to 61.8 tokens per second. These results show how the choice of evaluation domain affects the apparent benefit of compression.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Muhammad Saim
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
