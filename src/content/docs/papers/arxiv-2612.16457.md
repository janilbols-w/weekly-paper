---
title: "Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving"
description: "Model-as-a-Service (MaaS) platforms serve large language models (LLMs) on shared GPU clusters under two service-level objectives (SLOs): time to first token (TTFT) and time per output token (TPOT)."
---

**评分：41/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](http://arxiv.org/abs/2612.16457v1) · [PDF](https://arxiv.org/pdf/2612.16457v1)

## 一句话摘要

Model-as-a-Service (MaaS) platforms serve large language models (LLMs) on shared GPU clusters under two service-level objectives (SLOs): time to first token (TTFT) and time per output token (TPOT).

## 为什么值得关注

待编辑增强。

## 摘要原文

Model-as-a-Service (MaaS) platforms serve large language models (LLMs) on shared GPU clusters under two service-level objectives (SLOs): time to first token (TTFT) and time per output token (TPOT). Production clusters link GPUs with a fast compute network but reach storage over a much slower one. Since inference leaves much of the compute network idle, recent systems also use it to transfer model weights. This traffic competes with inference for the same links. Inference traffic sustains the service rate of existing instances, while weight transfers expand serving capacity. Yet existing systems give inference strict priority, delaying capacity expansion and degrading overall SLO attainment. We present Unison, an SLO-aware network scheduler for scaling that dynamically reallocates bandwidth to maximize joint TTFT and TPOT attainment. Based on real-time system state, Unison estimates how each candidate bandwidth share affects ongoing service and when the new replica can become ready to accept requests. It updates the scaling bandwidth share online according to the predicted net increase in requests that meet both SLOs, and it reclaims bandwidth within milliseconds by bounding the number of in-flight RDMA bytes. We implement Unison on ModelExpress and evaluate it on four real-world burst traces. Compared with strict inference priority, Unison achieves up to $1.58\times$ the joint SLO attainment in colocated serving and up to $1.59\times$ in prefill-decode disaggregated serving. Unison also outperforms state-of-the-art baselines, improving joint SLO attainment by $1.33\times$ and $1.17\times$ in the two deployments, respectively.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: slo
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Junjie Chen, Yang Li, Huijun Shen, Hongyu Wang, Xiaoqian Liu, Anqi Shen, Bang Li, Jianfeng Tan, Guo Chen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
