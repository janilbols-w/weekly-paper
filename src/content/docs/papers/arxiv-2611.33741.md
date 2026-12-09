---
title: "FlashProve-Next: Verifiable Inference for Production LLM APIs"
description: "A client of a closed-weight LLM API cannot see what ran behind the reply."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.33741) · [PDF](https://arxiv.org/pdf/2611.33741)

## 一句话摘要

A client of a closed-weight LLM API cannot see what ran behind the reply.

## 为什么值得关注

待编辑增强。

## 摘要原文

A client of a closed-weight LLM API cannot see what ran behind the reply. FlashProve-Next lets the provider prove, after replying, that sampled parts of the execution agree with a committed checkpoint while the engine keeps serving native bf16, fp8, and mxfp4 weights. The provider commits to its trace first; the client draws a challenge selecting positions, layers, and weight blocks; a separate process proves one fixed circuit over those units linked to the full token transcript. Across three checkpoints from two model families (Qwen3-4B bf16 dense, gpt-oss-20b mxfp4 MoE with 32 experts, and Qwen3-30B-A3B-FP8 fp8 block-scaled MoE with 128 experts), all three share one static circuit_root and a fixed 8,388,608-byte proof container (8+8+8 dev draws, 128-256-token context), taking 50, 114, and 93 s in the Python prover's prove stage on one GPU. On Qwen3-4B behind live vLLM with full CUDA graphs, the post_commit response adds a 595 B receipt, live HTTP keeps 50.3% of baseline throughput, and proving takes 45-52 s per request (334-383x batch-amortized serving time, excluding witness prep). A CPU without weights verifies all 24 honest proofs in 283-391 ms (Rust) or 485-631 ms (WebAssembly), and a real Qwen3-4B proof ships for offline checking. On the released circuit, 13/14 dense cheats on Qwen3-4B and all targeted MoE, top-k, attention-sink, fp8-scale, and cross-family cheats are rejected; spot checking and coarse bands admit escapes (observed on Qwen3-4B int4 down_proj and up_proj, and a single tail MoE expert hit in 2/8 draws). Reply-token sampling is not checked. Lean 4 checks 998 declarations across 37 modules (903 deployed) giving verifier refinement and conditional soundness and masking reductions. Independent personal project, not affiliated with Anthropic.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, int4
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Liang Song
- 发布：2026-11-25；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/s-JoL/FlashProve-Next](https://github.com/s-JoL/FlashProve-Next)
- 阅读深度：metadata
