---
title: "Tokenomics 1: The Arithmetic of Large Language Model Inference -- Roofline Limits, KV-Cache Economics, and What API Prices Reveal about Model Size"
description: "We derive, from first principles, the framework that sets the cost and speed of serving large language models, then invert it to ask what API prices reveal about closed-weight models."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.19087) · [PDF](https://arxiv.org/pdf/2612.19087)

## 一句话摘要

We derive, from first principles, the framework that sets the cost and speed of serving large language models, then invert it to ask what API prices reveal about closed-weight models.

## 为什么值得关注

待编辑增强。

## 摘要原文

We derive, from first principles, the framework that sets the cost and speed of serving large language models, then invert it to ask what API prices reveal about closed-weight models. A roofline decomposition of decoding into weight fetch, KV-cache fetch, and arithmetic yields the latency and cost-per-token curves of every serving regime; a critical batch size of about 300 S for a mixture-of-experts model of sparsity S; a context length beyond which decoding cannot be compute-bound at any batch size; and a memory-capacity limit that often binds first. We treat tensor, expert, and pipeline parallelism, showing that the training pipeline bubble vanishes in steady-state decode but reappears as latency and required concurrency. From the roofline we derive a ceiling on KV-cache bytes per token, 2N_act/(L R), about 3.3 kB at 100B active parameters and 200K context, and show that five released full- or latent-attention models exceed their own ceilings at 128K context by 24-170x, while a hybrid linear-attention design comes within about 5x. Inverting the framework, direct conversion of price to parameter count errs by 2.5-12x on models with disclosed sizes; calibration against an open-weight anchor is more robust but remains an order-of-magnitude bracket. At prices current in November 2026 it gives about 70B (Claude Sonnet 5.5, GPT-6.1 Sol) to 350B (GPT-6 Astra) active parameters. We read cache-hit discounts, long-context surcharges, and fast-mode premiums through the same framework, show that tokens per second depends on batch size and context length, and argue that reasoning-effort controls allocate inference tokens rather than change architecture.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Rajat Sainju
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
