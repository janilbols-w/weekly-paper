---
title: "BRACE: Distortion-Budgeted KV-Cache Communication and Repair for Efficient Multi-Agent LLM Serving"
description: "Multi-agent LLMs repeatedly prefill messages whose KV caches their senders have already computed."
---

**评分：42/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.17590) · [PDF](https://arxiv.org/pdf/2612.17590)

## 一句话摘要

Multi-agent LLMs repeatedly prefill messages whose KV caches their senders have already computed.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multi-agent LLMs repeatedly prefill messages whose KV caches their senders have already computed. Reusing those caches unchanged saves work but can change a receiver's answer under a different context. We present BRACE, built on a read-level distortion model that measures normalized, attention-weighted value error under cross-context KV reuse. We validate the model against executed repairs. Offline, BRACE trains a token scorer from sender-side statistics and fits a read-specific distortion predictor using context signatures and repair profiles. At runtime, it uses these estimates to choose text transfer or selective KV repair for each message read, minimizing estimated communication and recomputation cost under per-read and average predicted-distortion limits. In a Llama-3.1-8B debate, repairing only 10% of message tokens achieves 77.3% accuracy versus 77.7% with text prefill. In a loaded A100 prefill pool with the same model, BRACE raises peak SLO goodput by 1.73x against prefix-cached text and reduces p95 time to first token from 341 to 117 ms at 18.7 offered requests/s, a 66% reduction.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiangchen Li, Falong Fan, Saeid Ghafouri, Farhana Amin, Mona Moghadampanah, Harpreet Dhillon, Dimitrios S. Nikolopoulos
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
