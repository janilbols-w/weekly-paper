---
title: "What Sets the Serving Speed of Looped Language Models? Measurements and Optimizations Graded by Exactness"
description: "Looped language models apply one block of layers many times per token, so a serving engine pays every per-layer overhead once per loop; we measure serving for Ouro and Huginn-0125 in an open-source engine and grade our optimizations from bitwise-identical changes to those that require an accuracy check."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](https://arxiv.org/abs/2611.05150) · [PDF](https://arxiv.org/pdf/2611.05150)

## 一句话摘要

Looped language models apply one block of layers many times per token, so a serving engine pays every per-layer overhead once per loop; we measure serving for Ouro and Huginn-0125 in an open-source engine and grade our optimizations from bitwise-identical changes to those that require an accuracy check.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models apply one block of layers many times per token, so a serving engine pays every per-layer overhead once per loop; we measure serving for Ouro and Huginn-0125 in an open-source engine and grade our optimizations from bitwise-identical changes to those that require an accuracy check. At batch 1, fusing all loop submissions leaves Ouro throughput at 0.99x on an RTX 5090; the 5689 small kernels per token are a large part of the cost, and fusing them behind rounding fences raises throughput 1.11-1.59x at 1 to 128 requests while 1014/1014 requests remain identical. An approximate fusion is not consistently faster, and it crossed our GSM8K accuracy rule on a small subset though not on the full split, so we do not ship it. On random-token bursts on a standalone GH200, Huginn's released defaults avoid dead KV slots and serve 1.77-3.16x faster than the base engine and Ouro's 1.65-2.15x (1.29-2.01x on offline ShareGPT and Alpaca prompts); on a second GH200 system Ouro agent sessions gain 1.91-3.21x (with prefix-cache hits left by our warm-up in both arms), while Huginn's noise and prefix-reuse changes stay within one point on all 1319 GSM8K test questions; packed prefill, -0.99 points for Ouro and -0.61 for Huginn on the same questions, meets that rule only on point estimates. Position-keyed noise still leaves 20 of 128 GPU full hits different, while loop fusion delays prefill admission and a 64-graph cache prevents eager fallbacks in burst, session and PD runs. Two of ten Poisson sweeps of Ouro's defaults aborted, and the cause is open. Under prefill-decode disaggregation ExactLoop reaches 3.3x the base throughput on 2048-token prompts with peer error handling disabled, and 3.1x in two of three runs with it enabled. Its transfer budget, holding one request and filled in one step, cuts the commit tail from about one second under the earlier budget to 16 ms (base: 2.8 s).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefill-decode
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Dezhen Lu, Runguo Li, Zixiang Ni, Yuchen Tang, Xingquan Kong, Jiaxing Yang, Jiarui Guo, Lingxiang Gao
- 发布：2026-11-04；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
