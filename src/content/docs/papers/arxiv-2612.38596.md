---
title: "KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration"
description: "Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.38596) · [PDF](https://arxiv.org/pdf/2612.38596)

## 一句话摘要

Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding. Natively trained sparse attention (NSA, MoBA) requires costly pretraining or fine-tuning, while datacenter distillation (D-LSA) targets multi-GPU BF16 serving at 1M-10M scale using hundreds of millions of tokens, leaving single-GPU quantized KV-cache deployment underexplored. We present KVQSA, a zero-backbone-training framework for retrofitting lightweight Query-Selective Attention (QSA) block-routing heads onto frozen dense and hybrid LLMs. KVQSA freezes 100% of base weights, adds compact routing projections ( 47.71 tok/s from 8K to 1M tokens, achieving 5.18x GPU-KV decode and 1.63x prefill speedups at 1M in 24.43 GB VRAM, and up to 48.89x speedup under PCIe host-KV offloading at 512K. Across 1,058 paired questions (260 long-context: LongBench-v2, InfiniteBench En.MC, RULER-128K; 798 reasoning/coding: GPQA Diamond, MMLU, LiveCodeBench), KVQSA stays closely aligned with dense attention (99.3%-99.5% relative retention), with small bidirectional trade-offs (-3.0 pp on GPQA Diamond to +2.0 pp on LongBench-v2 Code Repo and LiveCodeBench).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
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

- 作者：Zixing Wang, Zhuo Chen, Di Chai, Leye Wang
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
