---
title: "KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models"
description: "Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2612.06719) · [PDF](https://arxiv.org/pdf/2612.06719)

## 一句话摘要

Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer. We present KANRoute, a retrofit that adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained model. The layer learns a correction to the router scores so that top-p routing stops earlier on easy tokens, while the selected experts keep their original weights and a single threshold sets the quality and computation trade-off at inference time. On Qwen3-30B-A3B, interpolated to a matched five percent perplexity increase, KANRoute runs 6.15 of 8 experts per token, against 7.24 for the best training-free baseline, and it saves the most decoding energy of all methods tested. On an NVIDIA Jetson AGX Orin embedded platform, at about a two percent perplexity increase, it saves 12.0% and 11.3% of the energy per token on Qwen1.5-MoE-A2.7B and OLMoE-1B-7B at batch size 1, and 23.1% and 13.4% at batch size 8, more than every baseline. On an NVIDIA A100 GPU, it removes up to 23%, 36% and 50% of the experts on Qwen3-30B-A3B, Gemma-4-26B-A4B and ERNIE-4.5-21B-A3B at a five percent perplexity increase, and saves up to 13.6%, 19.6% and 32.0% of the decoding energy per token.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: expert routing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Walaa Amer, Fadi Kurdahi
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
