---
title: "Minimizing Queueing Externality for Prefill Routing in Disaggregated LLM Serving"
description: "In disaggregated LLM serving, prefill routing selects a prefill instance per request, trading cache affinity against load balance to minimize total Time To First Token (TTFT)."
---

**评分：46/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.41966) · [PDF](https://arxiv.org/pdf/2612.41966)

## 一句话摘要

In disaggregated LLM serving, prefill routing selects a prefill instance per request, trading cache affinity against load balance to minimize total Time To First Token (TTFT).

## 为什么值得关注

待编辑增强。

## 摘要原文

In disaggregated LLM serving, prefill routing selects a prefill instance per request, trading cache affinity against load balance to minimize total Time To First Token (TTFT). Existing policies incur high TTFT, primarily from long queueing time. This queueing time arises because every request acts as both a victim and a culprit of queueing delay. Once routed, a request waits behind the backlog left by earlier decisions, while its uncached tokens enlarge that backlog and delay later requests, creating a queueing externality. These policies, however, treat each request only as a victim, ignoring this externality. We present QuadDrift, a parameter-free prefill routing policy that treats each request as a culprit to minimize its modeled queueing externality. Specifically, QuadDrift selects the instance where the sum of squared backlogs increases the least, without predicting future arrivals. We prove that QuadDrift is throughput-optimal under a given cache state. Compared with baselines at their best per-workload settings, QuadDrift reduces P90 TTFT by up to 92.6% on GPU testbeds and serves 1.23x higher load or meets a 2.9x tighter SLO. In production across hundreds of GPUs, QuadDrift reduces P50, P90, and P99 TTFT by 28%, 49%, and 42% relative to the previous router.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zhenzheng Li (JD.com, Inc), Lianchen Jia (JD.com, Inc), Shaoyuan Huang (JD.com, Inc), Jiazuo Yu (Dalian University of Technology), Lian Liu (JD.com, Inc), Yudian Zhang (Peking University), Peng Du (JD.com, Inc), Wen Hu (JD.com, Inc)
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
