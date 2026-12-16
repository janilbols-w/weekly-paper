---
title: "Grammar-as-a-Drafter: More Tokens per Speculative Decoding Step on Grammar-Constrained Structured Outputs"
description: "Speculative decoding accelerates LLM generation by verifying multiple drafted tokens in one target forward pass, yet under grammar-constrained structured outputs (JSON schemas, regular expressions, tool-call formats) the drafter does not see the grammar and wastes proposals on deterministic keys, delimiters, and indentation that the grammar engine already kn"
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2611.28349) · [PDF](https://arxiv.org/pdf/2611.28349)

## 一句话摘要

Speculative decoding accelerates LLM generation by verifying multiple drafted tokens in one target forward pass, yet under grammar-constrained structured outputs (JSON schemas, regular expressions, tool-call formats) the drafter does not see the grammar and wastes proposals on deterministic keys, delimiters, and indentation that the grammar engine already kn

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding accelerates LLM generation by verifying multiple drafted tokens in one target forward pass, yet under grammar-constrained structured outputs (JSON schemas, regular expressions, tool-call formats) the drafter does not see the grammar and wastes proposals on deterministic keys, delimiters, and indentation that the grammar engine already knows. We present Grammar-as-a-Drafter (GaaD), which merges grammar-forced tokens (out-degree 1 in the grammar automaton) with any model or lookup drafter's proposal into a single draft row of width K (which can exceed the drafter's proposal length K_M): agreeing drafts are promoted to GRAMMAR, disagreeing proposals are truncated, and grammar tokens fill the remaining slots. The verify step accepts GRAMMAR drafts without computing their logits, composing with any drafter without adding kernels or compilation on the critical path. Evaluated across three engines on TPU v7x (vllm-torchtpu and an independent Rust serving runtime) and NVIDIA A100-80GB GPU (upstream vLLM) with MTP, DFlash, and n-gram drafters, GaaD raises average acceptance length on the JSON character-profile benchmark from 1.30-2.06 to 3.64-5.43 and decodes 2.66-2.81x faster at batch size 1 and 1.14-1.70x faster at batch size 64 (2.59-2.70x in Rust up to 397B parameters, retaining 2.29-2.38x at high concurrency; 2.24x over MTP at B=1 and 1.23x at B=64 on A100). Across real-world JSON Schema suites (JSONSchemaBench, BFCL v4, and GSM8K JSON) under both greedy and sampled (T=0.6) decoding, GaaD preserves downstream task accuracy while delivering 1.05-1.58x speedups in Rust on TPU and 1.06-1.15x on A100, and we quantify tokenization drift when grammar-masked greedy decoding chooses non-canonical tokenizations of forced text.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：John Zhang, Silky Arora
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
