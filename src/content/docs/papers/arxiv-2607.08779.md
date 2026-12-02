---
title: "Signed Symmetric Quantization for Few-Bit Integers"
description: "The signed integer alphabet contains one more negative representable value than positive."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2607.08779) · [PDF](https://arxiv.org/pdf/2607.08779)

## 一句话摘要

The signed integer alphabet contains one more negative representable value than positive.

## 为什么值得关注

待编辑增强。

## 摘要原文

The signed integer alphabet contains one more negative representable value than positive. Yet, by convention, the standard symmetric quantizer takes its scale to be strictly positive, fixing the extra representable value on the negative tail and possibly clipping positive outliers. In this work, we show that such clipping is a non-trivial source of quantization error at few-bit precision. Asymmetric quantization can address this problem with a zero point, shifting the grid toward the observed data range; however, this flexibility is well-known to carry inference overhead. We therefore highlight signed symmetric quantization as a third option that retains the runtime profile of symmetric quantization without the overhead of the asymmetric format. In particular, the sign of the scale chooses which tail receives the extra representable value, toggling the polarity of the grid rather than shifting it with a zero point. The strictly positive convention is near-universal, but the choice of grid polarity has not yet been systematically analyzed; our theoretical analysis therefore offers three main results. First, we establish that placing the extra representable value on the dominant-outlier tail is conditionally bound-optimal on $\ell_2$ weight reconstruction error; the condition holds for 88-99% of weight groups across the pre-trained large language models (LLMs) we evaluated at low bit widths. Second, we derive a new closed-form sign rule that directly minimizes the exact $\ell_2$ weight reconstruction error at any fixed scale magnitude. Third, we show that negating the scale of a standard symmetric quantizer is analytically equivalent to a unit zero-point shift on the same alphabet. We empirically evaluate models from the Qwen3, Qwen3.5, and Llama3 families, and observe improvement in perplexity and downstream accuracy over the strictly positive absmax grid at no extra inference cost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ian Colbert, Eashan Dash, Pablo Monteagudo-Lago, Juan Amboage, Srinidhi N, Giuseppe Franco, Nicholas J. Fraser, Arun Ramachandran
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
