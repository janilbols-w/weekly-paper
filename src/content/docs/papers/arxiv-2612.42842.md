---
title: "PinForge-QuasiQuant: GPU-Native DC-Centered Hadamard Lloyd-Max KV-Cache, Live 4K-16K transformers.Cache, and 36/36-Win Vector Compression"
description: "Key-value (KV) caches dominate memory capacity and bandwidth during long-context LLM decoding."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.42842) · [PDF](https://arxiv.org/pdf/2612.42842)

## 一句话摘要

Key-value (KV) caches dominate memory capacity and bandwidth during long-context LLM decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Key-value (KV) caches dominate memory capacity and bandwidth during long-context LLM decoding. On real WikiText-2 prose, we identify an extreme static channel bias in Layer 0 keys of both Qwen/Qwen2.5-1.5B (99.95% DC mean energy vs 53.04% median) and Qwen/Qwen2.5-7B-Instruct (99.78% in NF4 and native BF16 vs 47.63% median), and prove that subtracting the per-channel mean mu_K before orthogonal rotation reduces expected rotated key MSE by (1-f_DC)^-1 (450x-2,000x at Layer 0). We present PinForge-QuasiQuant, a strictly byte-packed, zero-training KV-cache codec pairing prompt-local FP16 mu_K subtraction (2 B/head/ch, half of KIVI's 4 B metadata), two-round staggered FWHT, Panter-Dite Gaussian Lloyd-Max quantization, and per-token FP16 MMSE scaling, accelerated by PyTorch MPS/CUDA, single-launch K-tiled Triton CUDA, and fused Apple MLX Metal kernels inside drop-in PinForgeKVCache (a Hugging Face Transformers Cache subclass). On live NVIDIA A100-SXM4-40GB with full native BF16 Qwen2.5-7B-Instruct weights, fused Triton CUDA achieves bit-exact packed parity across FP16/BF16 and processes 16,384 tok x 28 layers in 22.90 ms at 4-bit (4.48x vs PyTorch CUDA) and 24.10 ms at 2-bit (1.96x). Live native-BF16 PinForgeKVCache scales from 4K to 16,384 tokens, shrinking KV bytes from 899.45 MB to 233.17 MB (4-bit, 3.86x) and 120.96 MB (2-bit, 7.44x, saving 776.1 MB peak VRAM at 86.1% BF16 speed) with 5/5 (100%) live Passkey NIAH at 4K and 8K. On 8K native-BF16 WikiText-2, PinForge beats NeurIPS 2024 KVQuant-1%-Sparse at both bit widths using 8.5%-15.3% less RAM (4-bit KL -46.6%, p=1.21e-5; 2-bit PPL 3.72 vs 3.77) and cuts PolarQuant* KL by -52.9% (p=5.38e-17). We also report Tesla T4 7B (6.70x Triton), Apple MLX (101.4x, 75.0% vs 68.8% 2-bit RULER), 36/36 vector wins, a 0.908 ms live 16x index over 28,187 vectors, honest caveats, and six Ed25519 + RFC 6962 Merkle receipts.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Dico Angelo
- 发布：2026-12-29；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
