---
title: "LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity"
description: "Looped language models (LoopLMs) iterate a weight-shared Transformer block across multiple loop steps per token, and adaptive-depth decoding varies that depth per request or per token."
---

**评分：41/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.20507) · [PDF](https://arxiv.org/pdf/2612.20507)

## 一句话摘要

Looped language models (LoopLMs) iterate a weight-shared Transformer block across multiple loop steps per token, and adaptive-depth decoding varies that depth per request or per token.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped language models (LoopLMs) iterate a weight-shared Transformer block across multiple loop steps per token, and adaptive-depth decoding varies that depth per request or per token. Existing LLM serving systems schedule only at inter-token boundaries and treat each token as a black box. Preserving exact per-step semantics across diverse LoopLMs, depth modes, and step-indexed 2D KV policies forces prior systems into model-specific patches, while naive exact step batching still loses 36-76% of GPU time to coupled control, execution, and memory bubbles. We present LoopServe, a serving system that inserts a dedicated intra-token Step Layer below an unchanged Token Layer. Models bind their policies through a declarative loop specification, separating model diversity from one single-writer, host-owned Step State. Over this unified state, LoopServe coordinates a dedicated host Control Core, bucketed wave dispatch, and zero-copy 2D KV translation. Across four LoopLMs, LoopServe raises active-kernel GPU time to 77-90% and achieves 1.69x geomean capacity over unmodified fixed-depth vLLM under per-request depth, plus 1.38-1.80x under iso-accuracy early exit on dense models. Under identical adaptive criteria, it supports 2.0x geomean higher request rates than loop-sglang and 2.7x over patched vLLM at matched latency. The same system binds exact adaptive self-speculation in 15 LoopSpec lines, achieving 1.55x geomean capacity over fixed-depth vLLM and up to 23.8% higher saturation throughput than static self-speculation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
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

- 作者：Sukmin Cho, Jihoon Kim, Seungjae Moon, Sangjin Choi, Youngjin Kwon
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
