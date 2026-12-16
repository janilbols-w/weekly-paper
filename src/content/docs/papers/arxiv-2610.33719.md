---
title: "From Memory Savings to Decoding Speedups: Lossless Compression of LLM Weights and KV Cache"
description: "Large language model (LLM) decoding is bottlenecked by memory capacity and bandwidth, which are largely consumed by model weights and the key-value (KV) cache."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2610.33719) · [PDF](https://arxiv.org/pdf/2610.33719)

## 一句话摘要

Large language model (LLM) decoding is bottlenecked by memory capacity and bandwidth, which are largely consumed by model weights and the key-value (KV) cache.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) decoding is bottlenecked by memory capacity and bandwidth, which are largely consumed by model weights and the key-value (KV) cache. Lossless compression can shrink both without changing the output. Yet, we find that existing methods that mostly target consumer GPUs fall short of delivering decoding speedups on datacenter GPUs with high-bandwidth memory (HBM). Decompressing data in formats optimized for compression ratio requires more 32-bit integer operations per byte than datacenter GPUs can sustain at full HBM bandwidth, making decoding slower than without compression. In addition, the variable-size KV pages after compression break the fixed-size paging assumption that serving systems rely on to avoid fragmentation. We present ZipFusion, an LLM serving system that compresses both weights and the KV cache losslessly. Its unified Nibble encoding enables lightweight decompression within the GPU's integer throughput limit, allowing fused GEMM and attention kernels to decompress data on the fly and translate reduced memory traffic into proportional speedups. To preserve paging for the compressed KV cache, ZipFusion packs compressed KV pages into two-size slabs and shares slabs across layers via CUDA virtual memory. Evaluated across dense and mixture-of-experts (MoE) models on H100 and GB200 GPUs, ZipFusion compresses weights by $\sim$25% and the KV cache by $\sim$22% while preserving bit-exact outputs. It expands maximum batch size by up to 3.3$\times$, improving peak decode throughput by up to 3.33$\times$ and online SLO goodput by 2.6--13.7$\times$ over uncompressed SGLang. Compared with the best-performing lossless compression baseline, ZipFusion achieves up to 3.91$\times$ higher peak decode throughput.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yuetao Chen, Peng Wang, Hong Xu
- 发布：2026-10-27；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
