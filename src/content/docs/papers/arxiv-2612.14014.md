---
title: "BitExact LLM: Cross-Hardware Bit-Identical BF16 Inference with Cryptographic Execution Receipts"
description: "Standard LLM inference drifts when batch size, KV-cache layout, kernel selection, or hardware changes because IEEE-754 floating-point addition is non-associative."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.14014) · [PDF](https://arxiv.org/pdf/2612.14014)

## 一句话摘要

Standard LLM inference drifts when batch size, KV-cache layout, kernel selection, or hardware changes because IEEE-754 floating-point addition is non-associative.

## 为什么值得关注

待编辑增强。

## 摘要原文

Standard LLM inference drifts when batch size, KV-cache layout, kernel selection, or hardware changes because IEEE-754 floating-point addition is non-associative. Even batch-invariant floating-point kernels pin reduction schedules within one GPU family rather than guaranteeing identical outputs across different GPUs and CPUs. We present BitExact LLM, an execution and verification engine that makes cross-hardware reproducibility an explicit contract. BitExact decomposes unmodified BFloat16 (BF16) weights bit-for-bit into three signed 8-bit integer limbs plus a sparse residual, executes linear projections and transformer nonlinearities using overflow-checked fixed-point and integer arithmetic, and samples tokens via a deterministic integer Gumbel-max rule. Generations emit compact (~2.5-3.7 KB) float-free bitexact.receipt.v1 attestations (optional Ed25519 signature over an RFC 6962 SHA-256 Merkle root of per-token int64 logit digests), paired with bitexact.trace.v1 layer commitments ($O(\log L)$ interactive bisection depth; $O(1)$ single-layer dispute replay given a committed int64 witness) and a SHA-256 hash-chained SQLite WORM ledger. Across seven public BF16 checkpoints (Llama-3.2-1B, Llama-3.1-8B, Qwen2.5-1.5B/7B-Instruct, Qwen3-1.7B/4B-Instruct-2507/8B), BitExact reconstructs BF16 weights bit-for-bit, achieves 0-bit logit and token divergence across H100 Triton, H100 cuBLAS, and x86_64 CPU verification, and stays $137\times$ to $5,015\times$ closer in mean logit error to FP32 than standard BF16 (100.0% top-1 agreement). We also report eager decode throughput (2.57-7.14 tok/s on H100), historical vLLM plugin measurements, and formal Amdahl lower bounds on limb reduction.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yu Mao
- 发布：2026-12-08；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/mynotwo/bitexact-llm](https://github.com/mynotwo/bitexact-llm)
- 阅读深度：metadata
