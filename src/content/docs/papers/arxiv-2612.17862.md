---
title: "Where Does 4-Bit Quantization Break the Safety of Vision-Language Models?"
description: "Vision-language models (VLMs) are widely deployed with 4-bit weights to satisfy memory constraints, but their safety is typically evaluated on unquantized 16-bit models."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.17862) · [PDF](https://arxiv.org/pdf/2612.17862)

## 一句话摘要

Vision-language models (VLMs) are widely deployed with 4-bit weights to satisfy memory constraints, but their safety is typically evaluated on unquantized 16-bit models.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-language models (VLMs) are widely deployed with 4-bit weights to satisfy memory constraints, but their safety is typically evaluated on unquantized 16-bit models. We investigate whether 4-bit quantization degrades visual representations or the language backbone's refusal mechanisms, and identify which multimodal inputs are most susceptible to failure. Across four VLMs and two safety benchmarks, post-training 4-bit methods (FP4, NF4, AWQ, and GPTQ) significantly increase unsafe response rates by up to 4.8 percentage points. Moreover, net safety changes obscure severe underlying verdict churn, flipping individual outcomes several times more often than stochastic baseline reruns. Component-level experiments show that safety loss is predominantly localized to the language backbone, while quantizing the vision encoder leaves safety largely unchanged in most models. Activation patching along the prompt agrees with this in Qwen and InternVL, where restoring 16-bit activations at text token positions repairs over 60\% of safe-to-unsafe flips, more than twice the recovery achieved at image positions. Degradation is also strongly input-dependent: typographic attacks where harmful instructions are embedded as text within image flip to unsafe 1.7 to 3.2 times more frequently than purely depicted visual harm. A residual-stream rotation and a LoRA adapter, fitted to match the 16-bit model without safety labels, bring the unsafe rate of FP4 Qwen back to the 16-bit level or below. Keeping 0.8B parameters of attribution-selected modules in 16-bit brings the unsafe rate close to the 16-bit level. General multimodal capability is preserved after these interventions.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Oitijhya Hoque, Tasinul Islam Ahon, Sheikh Azizul Hakim
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
