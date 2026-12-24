---
title: "Dedicated Results Without Dedicated GPUs: Whole-GPU Sharing with Dresha"
description: "The rise of large language models (LLMs) has made GPUs scarce."
---

**评分：42/100** · AI 基础设施 > 集群与资源系统 > GPU 调度与虚拟化

[论文原文](https://arxiv.org/abs/2612.37091) · [PDF](https://arxiv.org/pdf/2612.37091)

## 一句话摘要

The rise of large language models (LLMs) has made GPUs scarce.

## 为什么值得关注

待编辑增强。

## 摘要原文

The rise of large language models (LLMs) has made GPUs scarce. Two classes of workloads compete for them. Resident workloads include LLM inference and training, and burst tests include kernel tuning and smoke tests. Burst tests require accurate timing, correct results and fault isolation, so each test runs alone on a dedicated GPU. Tests must also start promptly, so teams reserve many GPUs, which remain mostly idle. To avoid this waste, tests could share GPUs with each other and with resident workloads, and even harvest their idle bubbles and unused memory. However, existing sharing mechanisms distort test results or severely slow down resident workloads. We present Dresha, a GPU-sharing layer between applications and the GPU driver that modifies neither. With stream-boundary switching, Dresha hands over the whole GPU between kernels or in idle bubbles without losing state, providing millisecond-scale exclusive windows with dedicated-GPU performance. An elastic isolation domain confines each test's faults to a private context and virtualizes reserved memory for on-demand, in-place reassignment. Finally, an SLO-aware co-scheduler budgets every window against each workload's target, keeping services within their SLOs. In our evaluation, test timings stay within 1% of dedicated GPUs at the median and resident workloads meet their targets.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu sharing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yicheng Xing, Dahu Feng, Luping Shi, Rong Zhao
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
