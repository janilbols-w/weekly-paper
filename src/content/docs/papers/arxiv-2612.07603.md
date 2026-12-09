---
title: "Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving"
description: "Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state."
---

**评分：45/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.07603) · [PDF](https://arxiv.org/pdf/2612.07603)

## 一句话摘要

Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hybrid language models replace most attention layers with linear-attention or state-space layers that carry a fixed-size recurrent state. In serving, this state is the scarce resource: prefix caching needs copies of it, and engines either reserve several full-precision state slots per request, which caps concurrency while memory sits idle, or compress the running state, which costs up to 11 points of reasoning accuracy. We show that this dilemma comes from giving one precision to two different uses of the state. A running state is rewritten at every token, so its rounding errors accumulate in proportion to a head's memory length; a resting state, held as a snapshot or a cached prefix, is rounded once, and we prove that the recurrence contracts this error and bounds it per output channel when the state is quantized along its value axis. StateTier therefore runs exact and rests compressed: each request owns a single fp32 running state, every resting copy is an int8 checkpoint allocated on demand, and one elastic memory pool is shared by running states, checkpoints and the KV cache. On production hybrid models from two architecture families, StateTier preserves fp32 accuracy and delivers up to 2.2x the serving throughput of the best exact configuration of SGLang, with no calibration data and no memory split to tune.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Runguo Li (University of Illinois Urbana-Champaign, Urbana, IL, USA), Dezhen Lu (University of T\"ubingen, T\"ubingen, Germany), Lingxiang Gao (Swan College, Central South University of Forestry, Technology, China)
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
