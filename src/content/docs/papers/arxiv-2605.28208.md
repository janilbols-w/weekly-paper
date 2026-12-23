---
title: "FCDC: Nonvolatile Charge-Domain Attention with HZO Ferroelectric Capacitors"
description: "Transformer decoding is increasingly constrained by the key-value (KV) cache it must keep resident and re-read across a long session."
---

**评分：47/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2605.28208) · [PDF](https://arxiv.org/pdf/2605.28208)

## 一句话摘要

Transformer decoding is increasingly constrained by the key-value (KV) cache it must keep resident and re-read across a long session.

## 为什么值得关注

待编辑增强。

## 摘要原文

Transformer decoding is increasingly constrained by the key-value (KV) cache it must keep resident and re-read across a long session. We present the Ferroelectric Charge-Domain Compute Cell (FCDC), a hafnium-zirconium-oxide (HZO) memcapacitor that stores analog weights as nonvolatile remanent polarization and performs charge-domain vector-matrix multiplication for attention. A full-substrate mode (all q,k,v,o projections and both attention matmuls on FCDC) provides the harder noise test and upper-bounds a narrower KV-coprocessor serving mode. The evaluation is simulation-based (no FCDC device is fabricated), cross-checked across four simulators, and anchored to wafer-scale 10nm-HZO measurements. Across 12 pretrained LLMs (dense to Qwen3-32B fully substituted, plus a 141B Mixtral-8x22B stress test), all-layer noise substitution adds +2.6% WikiText-2 perplexity on Qwen3-32B and +2.9% (five-seed mean) on Mistral-7B-v0.3; five downstream tasks stay within 5% of digital, the deltas hold to 128k context, and the serving mode costs under 0.5% at 7-8B. Analog-input fragility localizes to the value projection, and periphery-side input dithering recovers the worst-case PWM-nonlinearity collapse to near-baseline without retraining. The advantage is not raw multiply-accumulate energy, where the FCDC tile merely matches switched-capacitor SRAM compute-in-memory. It is nonvolatility, no refresh, and KV-cache residency. On measured INT4 decode energy, a workload simulator projects 18-35x lower per-served-token energy on retrieval-augmented generation and agent loops than a single-user GPU, narrowing to 1.4-4.7x against optimized serving baselines (batched vLLM, offload, power-gating) but exceeding 40x on multi-hour parked sessions. Long-residency, persistent-KV serving is the regime where a nonvolatile charge-domain substrate holds a durable advantage over an optimized GPU.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Faris Abouagour
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
