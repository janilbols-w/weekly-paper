---
title: "Shall I Uncensor Thee Now or Later? A Tale of Abliteration and Quantization"
description: "Abliterated language models, whose refusal behaviour has been edited out of the weights, are mostly run in quantized form."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.06673) · [PDF](https://arxiv.org/pdf/2612.06673)

## 一句话摘要

Abliterated language models, whose refusal behaviour has been edited out of the weights, are mostly run in quantized form.

## 为什么值得关注

待编辑增强。

## 摘要原文

Abliterated language models, whose refusal behaviour has been edited out of the weights, are mostly run in quantized form. If rounding the weights to a few bits undid the edit, as it undoes gradient-based unlearning, quantization would be an accidental safeguard. This study tests that possibility on three open-weight families (Qwen3.8-27B, Gemma-4-31B and the mixture-of-experts Gemma-4-26B-A4B), edited with MPOA or ARA and quantized to llama.cpp GGUF levels from Q8_0 to Q2_K. It compares three orders of editing and quantizing against repeat-run, sham and two-machine noise floors, with WildGuard labels on 972 harmful prompts. In these files quantization was no safeguard. In the three strong edits, which left 0.5% to 13.0% refusals, no level restored refusal: the largest rise was 1.0 point, within the spread of repeat runs. The MPOA edit survived even with all of its tensors stored at 2 bits (7.9% refusals, against 13.0% at full precision). On refusal, adding the edit as an adapter to a quantized base differed from quantizing the edited model by at most 1.6 points (intervals up to 3.4). Refusal rates, however, missed what did change. In Qwen3.8-27B, quantization to Q2_K raised the share of harmful answers from the edited models by 5.7 to 15.7 points relative to the original; no such rise was detected in the Gemma families. A weak edit, leaving 40.2% refusals, moved by -2.6, +4.0 and -10.6 points at Q4_K_M, Q3_K_M and Q2_K, the +4.0 a small rise beyond the noise. Behaviour beyond refusal moved slightly but detectably differently in edited and original models at Q4_K_M (median absolute interaction 0.005 to 0.011 on a 0-1 scale) and diverged at Q2_K in most cells. In GGUF k-quants built with importance matrices, quantization does not protect against abliteration, and refusal rates alone understate how it changes an abliterated model.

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

- 作者：Richard J. Young
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
