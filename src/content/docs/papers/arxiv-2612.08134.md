---
title: "Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache"
description: "Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.08134) · [PDF](https://arxiv.org/pdf/2612.08134)

## 一句话摘要

Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers. Visual-token pruning and multimodal KV-cache compression assume the image lives in the first. We ask where it actually lives. On Qwen3.5-0.8B (a Gated DeltaNet hybrid with early fusion) we alter one memory once, right after the last image token, and let the question and answer read the altered memory. A dataset-level ratio of task accuracy, anchored at a no-image run and an unaltered run, measures how much of the image's contribution each memory retains, with paired bootstrap intervals, on DocVQA, ChartQA, TextVQA and POPE. Removing the visual KV rows leaves at most 7% of the image's gain on the three reading tasks and 53% on POPE; removing the recurrent state leaves 66-97% while the convolution cache still passes on the last visual tokens, and 33-69% once it is cleared too. Both memories are robust to precision after reading: 4-bit KV with a 6-bit state keeps 96-101% of the gain at a 4.6-5.0x smaller simulated cache, and error feedback adds nothing measurable. At equal cost per visual token, 4-bit KV for every token keeps 98-100%, while keeping a quarter of the tokens at 16 bits keeps 31-48% on reading tasks. Clearing all three carriers returns the model to its no-image accuracy. The state also shapes the form of the answer: zeroing it changes the letter case of POPE answers, which flips the sign of a loss-based ratio while accuracy barely changes. A 100-sample check on Qwen3.5-4B agrees: without the visual KV rows at most 6% of the gain is left on reading tasks, and zeroing the state (convolution cache kept) loses none of it.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache, kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Minseok Shin
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
