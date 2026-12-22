---
title: "Reducing KV Cache Restoration Stalls in LLM Serving"
description: "Overlapping KV cache restoration with inference is a common approach to hiding the latency of fetching KV caches from CPU memory in LLM serving."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.29939) · [PDF](https://arxiv.org/pdf/2612.29939)

## 一句话摘要

Overlapping KV cache restoration with inference is a common approach to hiding the latency of fetching KV caches from CPU memory in LLM serving.

## 为什么值得关注

待编辑增强。

## 摘要原文

Overlapping KV cache restoration with inference is a common approach to hiding the latency of fetching KV caches from CPU memory in LLM serving. However, we find that existing approaches suffer from substantial inference stalls, with mean time to first token (TTFT) reaching up to 24$\times$ that of ideal restoration. Our analysis reveals that these stalls stem from three sources: excessive copy submission overhead on the CPU, head-of-line blocking on the DMA engine, and resource contention on streaming multiprocessors (SMs). To address these bottlenecks, we propose Perry, a KV cache restoration engine that coordinates data movement across the CPU, DMA engine, and SMs. Perry isolates latency-critical model input transfers from bulk KV cache transfers and aggregates fine-grained copies into large DMA transfers followed by lightweight GPU-local scattering. Experimental results show that Perry reduces mean TTFT by 15%-96% and mean end-to-end latency by 5%-92% over state-of-the-art approaches, while achieving 95% of the available PCIe bandwidth.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hyunmok Choi, Younghun Go, Jaerim Park, Minchul Kang, Chuck Yoo, Gyeongsik Yang
- 发布：2026-12-21；更新：2026-12-21
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
