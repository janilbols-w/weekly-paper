---
title: "DepthPivot: Moving the Prefill-Decode Boundary in LLM Serving"
description: "Prefill-Decode (PD) disaggregation is used to run the two phases of LLM serving on separate GPU pools, but each request is handed off to the decode pool only after the final model layer."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](https://arxiv.org/abs/2612.07221) · [PDF](https://arxiv.org/pdf/2612.07221)

## 一句话摘要

Prefill-Decode (PD) disaggregation is used to run the two phases of LLM serving on separate GPU pools, but each request is handed off to the decode pool only after the final model layer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Prefill-Decode (PD) disaggregation is used to run the two phases of LLM serving on separate GPU pools, but each request is handed off to the decode pool only after the final model layer. Thus, prompt computation is entirely performed on the prefill GPUs, which become a queueing bottleneck under bursty workloads, while decode GPUs retain spare capacity. Existing systems reorder requests, redirect them, or split prompts by tokens, but none considers splitting a single request across the GPU pools by layer. We present DepthPivot, which moves the handoff boundary to an intermediate layer based on the current load of both GPU pools, so decode GPUs run the remaining layers alongside ongoing decoding. Specifically, an online controller adapts the split to the load of both prefill and decode GPU pools, and a decode-side scheduler chooses the chunk size for the remaining prompt computation based on the Time-Per-Output-Token (TPOT) margins of active decode requests. We implement DepthPivot on vLLM and evaluate it on production-derived and synthetic traces across two 4-GPU testbeds and models ranging from 4B to 24B; across 19 settings, it improves global Service-Level-Objective (SLO) attainment over the strongest baseline by a median of 23 and up to 44 percentage points. We will release the source code to support reproducibility and further investigations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: prefill-decode
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Hao Zhou, Long Zhou, M\"em\"edhe Ibrahimi, Sebastiano Miano, Xin Zhang, Zheng Zhang, Francesco Musumeci, Massimo Tornatore
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
