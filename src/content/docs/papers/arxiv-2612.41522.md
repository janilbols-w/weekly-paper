---
title: "Nyx: Sub-Second Non-Interactive Homomorphic LLM Inference on a Single GPU"
description: "Fully homomorphic encryption (FHE) enables an untrusted GPU server to run language models on private prompts without hardware trust assumptions, yet non-interactive encrypted generation on a frozen 8B model has remained far below one token per second on a single GPU."
---

**评分：40/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.41522) · [PDF](https://arxiv.org/pdf/2612.41522)

## 一句话摘要

Fully homomorphic encryption (FHE) enables an untrusted GPU server to run language models on private prompts without hardware trust assumptions, yet non-interactive encrypted generation on a frozen 8B model has remained far below one token per second on a single GPU.

## 为什么值得关注

待编辑增强。

## 摘要原文

Fully homomorphic encryption (FHE) enables an untrusted GPU server to run language models on private prompts without hardware trust assumptions, yet non-interactive encrypted generation on a frozen 8B model has remained far below one token per second on a single GPU. We present Nyx, the first single-GPU, zero-round FHE inference engine to exceed one token per second on unmodified Llama-3.1-8B-Instruct with per-client keys and 128-bit security. Starting from a single-B200 Perseus baseline at 4.92 s/tok (214 bootstraps, 9.48 TB logical traffic/tok), two algorithmic redesigns accelerate the 32-layer decoder 7.0x to 676.3 ms: factoring batch-1 projections into a 16x smaller subring (D=4,096, d_num=2) with late-conjugation BSGS cuts projections 25.2x with zero full-ring rotations, while bootstrap collapse shrinks refreshes from 214 to 66 per token. To close the loop with zero client round-trips, Nyx pairs CKKS concentration with a TFHE programmable-bootstrap descent and quarter tournament in one 28,643-node CUDA graph (268.9 ms, 17.1x faster than CutMax, deterministic tie-breaking). End-to-end, Nyx reaches 945.65 ms/tok (1.057 tok/s) on one NVIDIA B200 with 7.70 GB per-client evaluation keys (5.8x smaller than Bel-0) and 57.2 kB/tok compact 17-bit LWE outputs (146.2x smaller than audited transcripts). Every key clears 128-bit HE-Standard security (BDGL16 >= 129.3 bits; MATZOV >= 133.5 bits on all TFHE and subring keys), and we prove that early end-of-sequence termination creates a 420-request IND-CPA key-recovery oracle. We further integrate 32-layer batched 128-token encrypted prefill (46.9 s on one B200) with a 7.07 ms in-VRAM KV handoff, completing joint 128->32 generation in 80.6 s with 79/79 verbatim BF16 parity. Across 25,600 live FP64-audited tokens, Nyx records zero glitches and beats plaintext BF16 in free-running FP64 parity (67.18% vs. 65.68%).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Sunghyeon Jo
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
