---
title: "Clocked HRM: A Two-Timescale Hierarchical Reasoning Model"
description: "Language-model agents spend much of their time re-reading long, growing conversations."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.20623) · [PDF](https://arxiv.org/pdf/2612.20623)

## 一句话摘要

Language-model agents spend much of their time re-reading long, growing conversations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Language-model agents spend much of their time re-reading long, growing conversations. Serving them well requires three properties at once: decoding speed close to a dense Transformer, compatibility with prefix caching, and a compact summary of the past. We present Clocked HRM, the architecture behind Theia Eos. Clocked HRM splits the fast path into two stages with different views of the context: a first stage that reads the whole document with full attention, and a second stage that sees only a local window plus one final global layer. The stages are connected by a slow recurrent module with a fixed-size state, updated at clock ticks and at boundary tokens such as line breaks and role and tool-call markers, an idea inspired by the hierarchy of timescales in the cerebral cortex. This information barrier turns the slow module from an ignored component into a load-bearing one (disabling it increases the loss by 1.1-1.7 nats at the small scale and by 1.9 nats at 0.5B). In a single comparison at 0.5B parameters, Clocked HRM (with 5% more parameters than the baseline) improves on a dense Transformer by 0.005 bits per byte (about 0.7%) on multilingual text and code at equal training tokens, at the cost of 13% lower training throughput; at equal training time the dense model remains ahead. A trained checkpoint decodes at about 445 tokens/s with a 10k-token context on a single H100 GPU and works with prefix caching (97.7% cache hit rate on agent traces, time to first token reduced from 133 to 68 ms for a 13.6k-token prompt).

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

- taxonomy keywords: prefix caching
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yerzhigit Issa, Alua Makpyr, Nurdana Bakytzhan, Asylnur Isagali, Arlan Baikurazov, Makhambet Aldabergenov, Sanzhar Kali, Marua Makpyr
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
