---
title: "Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving"
description: "Distributed large language model (LLM) serving increasingly adopts prefill--decode (PD) disaggregation, where prefill and decode phases are provisioned on separate instances."
---

**评分：46/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.14893) · [PDF](https://arxiv.org/pdf/2612.14893)

## 一句话摘要

Distributed large language model (LLM) serving increasingly adopts prefill--decode (PD) disaggregation, where prefill and decode phases are provisioned on separate instances.

## 为什么值得关注

待编辑增强。

## 摘要原文

Distributed large language model (LLM) serving increasingly adopts prefill--decode (PD) disaggregation, where prefill and decode phases are provisioned on separate instances. However, efficient routing remains challenging: prefill routing must balance KV-cache reuse and load distribution, while decode routing must handle unpredictable generation demands under limited memory capacity. We present Prism, a unified routing framework for PD-disaggregated LLM serving that derives two complementary routing signals from a single lightweight prefill-only forward pass. The pass extracts semantic representations for prefill routing and predicts output lengths for decode scheduling. Prism introduces a semantic-aware prefill router that maintains compact instance representations to jointly optimize cache affinity and load balance. It further develops a length-aware decode router that leverages predicted generation demands for memory-aware request placement across heterogeneous decoder instances, mitigating decode congestion. We evaluate Prism with two LLMs, two workloads, and three routing baselines. Compared with prefix-aware baselines, Prism significantly reduces routing overhead while maintaining effective KV-cache reuse. Under high-load serving scenarios, Prism reduces E2E P99 latency by up to 95.7% compared with existing routing approaches.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tiancheng Zhang, Yunfeng Zhao, Cheng Zhang, Xiaofei Wang
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
