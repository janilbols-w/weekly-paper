---
title: "Predictable Output Harmonics When Key Quantization Breaks RoPE Shift Invariance"
description: "Quantization error in language models is usually treated as noise to be made small."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.27635) · [PDF](https://arxiv.org/pdf/2612.27635)

## 一句话摘要

Quantization error in language models is usually treated as noise to be made small.

## 为什么值得关注

待编辑增强。

## 摘要原文

Quantization error in language models is usually treated as noise to be made small. We show that part of it is a signal of known form, and use it as a probe. Rotary position embeddings (RoPE) turn each key by an angle that grows with its position, but the quantizer rounds the key on a grid that does not turn. A quarter-turn of a rotary pair only swaps its two axes and flips a sign, so if the grid treats both axes alike, the rounding error repeats every quarter-turn. We prove that only every fourth harmonic of the rotation can then reach the output, whatever the network computes in between. The rule holds for any weights and gives the probe two dials and a switch. The rotation rate sets the frequencies at which the error appears in the output, the start angle sets its phase, and a grid that turns with the keys switches it off. In six language models from 1B to 7B parameters, when we slow one rotary pair, the twelve largest changes in the average 4-bit output spectrum fall exactly on the twelve computed frequencies. The same rules hold for 2-, 4- and 8-bit keys. The fast rotary pairs leave peaks at their own frequencies, and the logits reveal whether the quantizer treats its two axes alike. With one full-precision gradient, the same geometry forecasts, before the quantized model is run, where 4-bit keys change the answer (mean AUC 0.94 on inputs whose answer changes, against 0.51 for the size of the key error). An error that is usually minimized can thus serve as a built-in test signal for how a component acts on the output.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization, quantized
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhenyu Feng
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
