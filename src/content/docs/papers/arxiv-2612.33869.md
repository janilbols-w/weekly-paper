---
title: "Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs"
description: "LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E)."
---

**评分：46/100** · LLM 高效推理 > Serving 与分布式推理 > Batching 与请求调度

[论文原文](https://arxiv.org/abs/2612.33869) · [PDF](https://arxiv.org/pdf/2612.33869)

## 一句话摘要

LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E).

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E). For examples, document summarization often requires prompt processing to complete quickly (i.e., TTFT), while tool-using agents can be sensitive to the completion latency of each tool invocation (i.e., E2E). Existing schedulers typically rank waiting requests by either arrival order (FCFS), deadline (EDF), or job size (SJF), therefore, cannot directly address heterogeneous TTFT and E2E SLOs. We proposed and developed Urgency, a scheduler that prioritizes requests with the smallest slacks: the remaining SLO time margin after accounting the predicted remaining processing time. We prioritize requests whose SLOs can still benefit from expedited service and also proposed a bounded aging scheme for the requests missed SLOs to prevent starvation. In addition, Urgency uses an E2E-aware proactive preemption to reclaim capacity for urgent requests. To effectively compute slacks, we developed a lightweight closed-form predictor to efficiently estimate the remaining prefill or/and decode processing time based on the visible states to the predictor. The predictor achieves within 9% median error across all measured configurations and loads. We implement Urgency in vLLM and compare it with FCFS, EDF, EDF-P, SJF, and SJF-P on mixed-service workloads. Our evaluation shows that Urgency improves average TTFT SLO attainment by up to 12 percentage points over the best baseline and reduces average p99 E2E violation time by 76.6-100% compared with SJF and SJF-P.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: request scheduling
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Haoyu Gong, Zhaokang Ke, David Du
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
