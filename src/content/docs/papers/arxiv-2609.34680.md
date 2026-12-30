---
title: "QuantForge: Intervention-Driven Algorithm Discovery for MXFP4 Post-Training Quantization"
description: "Post-training quantization (PTQ) lowers LLM memory and compute without retraining, yet 4-bit MXFP4 (W4A4) makes algorithm design far harder: shared scales, weight--activation interactions, and cross-layer drift couple across stages."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2609.34680) · [PDF](https://arxiv.org/pdf/2609.34680)

## 一句话摘要

Post-training quantization (PTQ) lowers LLM memory and compute without retraining, yet 4-bit MXFP4 (W4A4) makes algorithm design far harder: shared scales, weight--activation interactions, and cross-layer drift couple across stages.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training quantization (PTQ) lowers LLM memory and compute without retraining, yet 4-bit MXFP4 (W4A4) makes algorithm design far harder: shared scales, weight--activation interactions, and cross-layer drift couple across stages. LLM-driven program search offers a promising way to design such quantizers, but end-to-end perplexity ranks code without showing why an edit failed or what to change next. We propose QuantForge, an LLM-driven framework for automated quantization algorithm discovery. It uses the original BF16 model as a local reference to distinguish competing explanations of quantization errors through controlled experiments. Resulting findings---including those from unsuccessful candidates---become explicit requirements for subsequent revisions, verified on live outputs. Across 48 paired decisions with identical evidence, enforcing findings lifts perplexity-improving revisions from 15/48 to 28/48. Under a matched 60-call GPTQ budget, QuantForge beats four-island OpenEvolve on 3/3 seeds with under half the full evaluations ($14.1\%$ lower Llama-3.1-8B degradation). Over 81 autonomous rounds from bare GPTQ, QuantForge discovers HiRes, whose one-code activation rounding compensates for weight error and which leads all six held-out 3B--32B models on seven-task degradation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qiulin Shang, Zhoutong Wu, Jie Hu, Kun Yuan
- 发布：2026-09-28；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
