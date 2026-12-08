---
title: "Sangam: Efficiently Serving Diffusion LLMs with the AR Stack"
description: "Diffusion language models (dLLMs) can commit multiple output positions per model invocation, but globally bidirectional attention prevents exact autoregressive (AR) KV caching."
---

**评分：41/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](https://arxiv.org/abs/2607.04206) · [PDF](https://arxiv.org/pdf/2607.04206)

## 一句话摘要

Diffusion language models (dLLMs) can commit multiple output positions per model invocation, but globally bidirectional attention prevents exact autoregressive (AR) KV caching.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion language models (dLLMs) can commit multiple output positions per model invocation, but globally bidirectional attention prevents exact autoregressive (AR) KV caching. Approximate caching techniques such as Fast-dLLM and dKV-Cache recover KV reuse by alternating between cache-refreshing prefills and cache-reusing decodes. This makes AR serving mechanisms relevant, but exposes important differences: dLLM decodes are block-sized, prefills recur during a request, and bidirectional attention prevents the chunked prefill used to control prefill-decode interference in AR serving. We present Sangam, a serving system for cached dLLMs. Sangam introduces a deficit token-budget scheduler that prioritizes in-flight decodes and admits whole, indivisible prefills after sufficient budget accumulates across iterations, providing amortized control over prefill-decode interference without chunking. Sangam also extends conditional disaggregation by applying the same deficit scheduler to overflow prefills on decode-role workers, protecting their concentrated decode batches from interference. On LLaDA-8B and Dream-7B, Sangam reduces p99 latency by 19% over dLLM-Serve's scheduling policy on decode-heavy workloads; deficit-protected conditional disaggregation reduces p99 latency by 27-35% over eager overflow at high load. On block-causal LLaDA2.0-mini, deficit scheduling achieves p99 end-to-end latency within 4% of chunked stall-free batching on average without using the chunking mechanism. Sangam is available at https://github.com/UT-InfraAI/sangam.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefill-decode
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Nitin Kedia, Saurabh Agarwal, Myungjin Lee, Aditya Akella
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/UT-InfraAI/sangam](https://github.com/UT-InfraAI/sangam)
- 阅读深度：metadata
