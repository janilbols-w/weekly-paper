---
title: "Dataset-Level Metrics Mask Non-Determinism: A Fine-Grained Non-Determinism Evaluation in Diffusion Language Models"
description: "Diffusion language models (DLMs) have emerged as a promising paradigm for large language models (LLMs), yet the non-deterministic behavior of DLMs remains poorly understood."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2604.13413) · [PDF](https://arxiv.org/pdf/2604.13413)

## 一句话摘要

Diffusion language models (DLMs) have emerged as a promising paradigm for large language models (LLMs), yet the non-deterministic behavior of DLMs remains poorly understood.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion language models (DLMs) have emerged as a promising paradigm for large language models (LLMs), yet the non-deterministic behavior of DLMs remains poorly understood. Existing non-determinism evaluations for LLMs predominantly rely on dataset-level metrics under fixed inference configurations, providing limited insight into how model behavior varies across runs and evaluation conditions. In this work, we show that dataset-level metrics systematically mask non-determinism in LLaDA-family DLMs by aggregating sample-level prediction quality across different runs: configurations with similar aggregate performance can behave substantially differently on individual inputs. Distinguishing strict (fixed-protocol) non-determinism from system-induced and decoding-induced non-determinism, we conduct a fine-grained evaluation based on sample-level prediction differences across model-related factors (guidance scale, diffusion steps, Monte Carlo sampling), system-related factors (batch size, hardware, numerical precision), and fixed-protocol repetitions. Our analysis of two LLaDA-family checkpoints reveals that configuration-induced non-determinism is pervasive and structured, with code generation exhibiting markedly higher sensitivity to configuration changes than question answering. To characterize how non-determinism is distributed across factors, we introduce Factor Variance Attribution (FVA), an ANOVA-based diagnostic that contrasts between-factor and within-factor variation on the evaluated configuration grid. Our findings highlight the need for fine-grained, factor-aware evaluation to enable reliable non-determinism assessment of DLMs.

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

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhengyu Fang, Zhimeng Jiang, Huiyuan Chen, Xiaoge Zhang, Tianyi Li, Kaiyu Tang, Xiao Li, Jing Li
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
