---
title: "SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs"
description: "Deploying small language models (0.8B-8B-A1B) on mobile devices is constrained by LPDDR5 bandwidth, RAM/storage budgets, and uneven CPU/GPU kernel coverage."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.46551) · [PDF](https://arxiv.org/pdf/2612.46551)

## 一句话摘要

Deploying small language models (0.8B-8B-A1B) on mobile devices is constrained by LPDDR5 bandwidth, RAM/storage budgets, and uneven CPU/GPU kernel coverage.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deploying small language models (0.8B-8B-A1B) on mobile devices is constrained by LPDDR5 bandwidth, RAM/storage budgets, and uneven CPU/GPU kernel coverage. Extreme ternary (TQ2_0) and 1-bit (Q1_0) formats work on 35B-class MoEs but fail on 0.8B-2B dense models and narrow-expert MoEs (Ling-3.0-tiny). Auditing llama.cpp (b12774) shows ARM64 online CPU_REPACK accelerates 4-bit formats (Q4_0, Q4_K), whereas Q2_K and TQ2_0 lack ARM64 repack kernels, creating a decode-versus-prefill split. We present SLIM-Q, an empirical study pairing tied-embedding compression (Q6_K -> Q4_K) and script-scoped zero-dequantization BPE-closure pruning with optional role-asymmetric quantization (keeping full-attention, boundary, and ffn_down layers in Q4_0/Q4_K while quantizing interior DeltaNet or MoE gate/up experts to Q2_K). On a 200-case suite, SLIM-Q-4M reduces Qwen3.5-2B GGUF size by 16.4% (1020.7 MiB) at 83.0% accuracy with +18.5% x86 decode (+17.4% Pixel 7 Pro, -4.8% wall time); SLIM-Q-24R reaches 820.0 MiB (-32.9%) at 80.0% accuracy and +30.6% Pixel 7 Pro decode, trading prefill (59.20 vs. 97.67 t/s; 70.66 t/s with our NEON q2_K_8x8 kernel). On F16-origin public benchmarks (WikiText-2 BPB, BFCL-200, MMLU-300), ZH+EN BPE-closure pruning is near-lossless (0/500 discordant on SLIM-Q-4M, 1/500 on SLIM-Q-24R, <=+0.0011 BPB) while cutting GPU wall time by 19.2%-21.2%. Composing pruning orthogonally, pruned IQ4_XS (982.0 MiB) reaches 72.5% BFCL-200 and 46.3% MMLU-300 (vs. F16 70.5%/38.7%), and pruned Q4_0 (980.9 MiB) reaches 63.0%/44.0%, both beating SLIM-Q-4M (1060.9 MiB, 47.0%/40.7%) at ~80 MiB smaller size. At ~850 MiB, SLIM-Q-24R beats pruned IQ3_M on BFCL-200 (50.5% vs. 39.5%, p=0.0071) while trailing on MMLU-300 (25.0% vs. 39.3%, p=7.5e-5).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wei Zhang
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
