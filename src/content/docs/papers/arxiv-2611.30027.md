---
title: "Faster than FP8 Without FP4 Hardware: 4-bit KV-Cache Decoding on Hopper GPUs"
description: "Hopper GPUs (H100, H200, H20) are widely deployed for LLM inference but have no FP4 hardware, and on them the 4-bit KV caches that vLLM ships decode more slowly than FP8."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2611.30027) · [PDF](https://arxiv.org/pdf/2611.30027)

## 一句话摘要

Hopper GPUs (H100, H200, H20) are widely deployed for LLM inference but have no FP4 hardware, and on them the 4-bit KV caches that vLLM ships decode more slowly than FP8.

## 为什么值得关注

待编辑增强。

## 摘要原文

Hopper GPUs (H100, H200, H20) are widely deployed for LLM inference but have no FP4 hardware, and on them the 4-bit KV caches that vLLM ships decode more slowly than FP8. We show that this is a property of current kernels, not of the formats. At full memory bandwidth an H200 can issue only about 7 thread instructions per byte, and NVBit counts show that vLLM's 4-bit kernels execute 2--6$\times$ that. Before the runs, this budget predicted that FlashInfer's NVFP4 kernel would keep its H200 time on an H100 (same issue rate, 30\% less bandwidth) while FP8 slows down; both held. A kernel that cuts the instruction count to about the budget and overlaps loading with decoding is 1.10--1.48$\times$ faster than the fastest FP8 kernels we found (TensorRT-LLM's XQA and FlashAttention-4's native FP8) at 11 shapes with the best split count per shape (1.00--1.47$\times$ with the fixed split rule of our vLLM plugin). Because every E2M1 value is exactly an E4M3 value, K and V can also run on FP8 tensor cores; regrouping NVFP4's non-power-of-two block scale to one scale per 32-dimension step raises the margin to 1.22--1.76$\times$. In vLLM on Llama-3.1-8B, decode steps are 1.12--1.64$\times$ faster than FlashInfer FP8 at batch 8 and above and the cache holds 1.63$\times$ the tokens; on Qwen3-32B one H200 sustains at least 1.20$\times$ FP8's request rate in a test fixed in advance. Accuracy losses against BF16 KV above about 3.5 points are excluded on five models. The speed gains are for decode-dominated serving. At 120K tokens our 4-bit cache loses 15 points against BF16 KV, about as much as vLLM's default FP8 path.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp4, fp8
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jian Zhang
- 发布：2026-12-01；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
