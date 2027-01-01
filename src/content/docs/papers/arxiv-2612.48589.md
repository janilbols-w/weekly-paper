---
title: "Universal 8 KB Codebooks for On-the-Fly Edge LLM Weight Synthesis"
description: "Single-batch autoregressive LLM decoding is severely memory-bandwidth bound, streaming gigabytes of weights from DRAM for one multiply-accumulate per byte."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.48589) · [PDF](https://arxiv.org/pdf/2612.48589)

## 一句话摘要

Single-batch autoregressive LLM decoding is severely memory-bandwidth bound, streaming gigabytes of weights from DRAM for one multiply-accumulate per byte.

## 为什么值得关注

待编辑增强。

## 摘要原文

Single-batch autoregressive LLM decoding is severely memory-bandwidth bound, streaming gigabytes of weights from DRAM for one multiply-accumulate per byte. Trading DRAM bandwidth for on-chip weight synthesis fits FPGAs and edge processors, where decompressed weights stream transiently from a tiny on-chip lookup table (LUT) straight into compute units. In this hardware-ML co-design study across Qwen2.5 (0.5B to 32B), we first show why common alternatives fail: cross-layer matrix regression collapses post-training (over 150,000 perplexity) due to inter-layer near-orthogonality, k-means indices are already 99.5% entropy-optimal (making rANS/Huffman hardware unnecessary), and zero-shot structured MLP pruning degrades 3B models far worse than vector quantization. We then introduce Universal 8 KB INT8 Vector-GPTQ (P0), a pipeline that applies a multiplier-free Block-64 Walsh-Hadamard "shaker" to erase weight outliers and folds sign symmetry into an antipodal 12-bit code, letting a single 8 KB INT8 dictionary synthesize every layer across the entire Transformer. On Qwen2.5-3B-Instruct, P0 compresses Transformer blocks 5.32x to 994.2 MiB--fitting inside a single 1 GiB edge-FPGA LPDDR4 bank--while retaining 72.5% ARC-Easy accuracy (-1.0%) and 9.11 WikiText-2 PPL (+0.99). We validate P0 across three setups: (i) live Intel MAX 10 DE10-Lite FPGA silicon (0-LSB bit-exact across 2.62M weights, 2,481 LEs; standalone Agilex 5 projections up to 13.43 tok/s); (ii) an Apple M4 Mac Mini (16 GB) Metal GPU, achieving 72.47 tok/s on 3B decoding (4.33x over FP16) and projecting 32B inference in 10.91 GiB; and (iii) SystemVerilog RTL synthesis, where frozen-P0 + rsLoRA boosts pass rate 1.5x over FP16 (6/15 vs. 4/15) while improving WikiText-2 PPL (8.46 to 8.41).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: int8, quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Mubarek Mohammed
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
