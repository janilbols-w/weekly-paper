---
title: "Downshift: Dynamic KV Cache Quantization to Avoid Preemption in LLM Serving"
description: "LLM serving engines batch requests on a GPU and cache each request's attention keys and values (KV) so later decode steps can reuse them."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.18060) · [PDF](https://arxiv.org/pdf/2612.18060)

## 一句话摘要

LLM serving engines batch requests on a GPU and cache each request's attention keys and values (KV) so later decode steps can reuse them.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM serving engines batch requests on a GPU and cache each request's attention keys and values (KV) so later decode steps can reuse them. Bursty arrivals and unpredictable generation lengths can fill the KV cache midway through decoding, even when the requests fit at admission. Today's engines, such as vLLM, cannot adapt the KV cache to such a burst. They fix one KV datatype for the whole engine at startup and specialize their decode kernels and CUDA graphs to it, so they can absorb a burst only by preempting running requests, which stalls them. Static KV cache quantization avoids some preemptions, but it lowers output quality even at light load and can still exceed the decode latency limit due to high arithmetic intensity. We argue that an LLM serving engine should treat the KV datatype as a system primitive that it can change for running requests. We present Downshift, which adapts the KV precision of running requests to memory pressure and decode latency. Its nested INT8 format frees memory blocks in place by dropping low-order bits, down to INT4 or 2-bit codes, within one decode step, and its mixed-precision attention kernel keeps decoding the whole batch under the same CUDA graph. As pressure subsides, Downshift writes new KV pages at higher precision. Optional deferred verification uses spare compute to check provisional tokens against the INT8 base. We implement Downshift on vLLM 0.26. Across five models and three workloads on RTX PRO 6000, H100 and H200, Downshift reduces the latency service-level objective (SLO) miss rate by 54% and 89% compared to static FP8 KV and BF16 KV, respectively. On the agentic workload with Qwen3-8B, Downshift cuts the SLO miss rate from 27% with FP8 offloading to 1% under the same host-memory budget. With alternating bursts and light load, Downshift with deferred verification preserves INT8 outputs while meeting the SLO for 99.6% of requests.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: fp8, int4, int8, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tianle Zhou, Yang Zhang, Tianyu Wu, Zhuohan Wang, William Nixon, Zhaoyuan Su, Juncheng Yang
- 发布：2026-12-14；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
