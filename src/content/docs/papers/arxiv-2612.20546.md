---
title: "Fisher-Hessian Based Mixed-Format Quantization"
description: "Large Language Models (LLMs) achieve remarkable performance but remain challenging to deploy due to their massive parameter scale."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.20546) · [PDF](https://arxiv.org/pdf/2612.20546)

## 一句话摘要

Large Language Models (LLMs) achieve remarkable performance but remain challenging to deploy due to their massive parameter scale.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large Language Models (LLMs) achieve remarkable performance but remain challenging to deploy due to their massive parameter scale. While 4-bit quantization offers a promising solution, existing methods typically adopt a single-format (e.g., INT4) paradigm, which is suboptimal under heterogeneous weight distributions. In this work, we identify that uniform INT4 format and non-uniform FP4 exhibit complementary representational properties, and that enforcing a single format leads to a representation mismatch that is not effectively addressed by existing techniques.To address this issue, we propose Fisher-Hessian Based Mixed-Format Quantization (FH-MFQ), a framework that adaptively selects quantization formats at the channel level. Our method is based on a novel Fisher-weighted Hessian formulation that captures both parameter importance and inter-parameter dependencies, providing a principled criterion for format selection. Notably, FH-MFQ can be seamlessly integrated into existing quantization pipelines as a plug-and-play module, further enhancing their performance.Experiments on LLaMA-2 and LLaMA-3 demonstrate that FH-MFQ consistently outperforms INT4, FP4, and recent mixed-format methods across perplexity and zero-shot tasks, achieving up to 1.19 perplexity improvement on WikiText2. Our code will be available upon acceptance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, int4, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yutong Liu, Wen Li, Cairong Zhao, Guosheng Hu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
