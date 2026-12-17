---
title: "HelixLoop: Scaling Looped Transformers with Loop Transition Blocks"
description: "Looped Transformers scale effective depth by repeatedly applying a weight-shared stack."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.24497) · [PDF](https://arxiv.org/pdf/2612.24497)

## 一句话摘要

Looped Transformers scale effective depth by repeatedly applying a weight-shared stack.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers scale effective depth by repeatedly applying a weight-shared stack. Even with Attention Residuals, uniform looping suffers diminishing returns after a few passes, with abrupt readout shifts at shared exits while completed blocks remain static once written. Inserting linear recurrent mixers inside shared layers lowers loss, but can severely degrade exact associative recall. We introduce HelixLoop, separating unshared prelude and coda layers around an intact standard-attention core with a lightweight Loop Transition Block at each pass exit. Alongside Attention Residuals, these updates form a read-write dual stream that uses each pass increment and trajectory summary to rescale completed blocks and refine the final block while keeping every entry individually readable. Comparing local and recurrent boundary kernels in fixed-depth training reveals a core-depth memory trade-off, as compact cores benefit from recurrent state whereas deeper cores let zero-state local updates match quality at lower latency. Across 140M and 370M pretraining, HelixLoop surpasses uniform looped baselines at comparable parameter counts, preserves 100% four-pass 2k Passkey recall, and at 370M its 36-layer local variant nearly matches the validation loss of our strongest 48-layer ARLoop-SW baseline while cutting FLOPs by 22.6%, KV cache by 25%, and optimized decode latency by 14.4%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Muhan Xiao, Shijian Li
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
