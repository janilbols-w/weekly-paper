---
title: "ShadowSched: Optimizing LLM Scheduling Continually with In-Production Shadow Simulation"
description: "This paper provides the first large-scale characterization of deployed intra-cluster LLM request scheduling policies at Alibaba Bailian, one of the world's largest model-as-a-service providers."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > Batching 与请求调度

[论文原文](https://arxiv.org/abs/2612.14428) · [PDF](https://arxiv.org/pdf/2612.14428)

## 一句话摘要

This paper provides the first large-scale characterization of deployed intra-cluster LLM request scheduling policies at Alibaba Bailian, one of the world's largest model-as-a-service providers.

## 为什么值得关注

待编辑增强。

## 摘要原文

This paper provides the first large-scale characterization of deployed intra-cluster LLM request scheduling policies at Alibaba Bailian, one of the world's largest model-as-a-service providers. We find a missing requirement for policy development: each cluster's policy must be customized and validated continually, at production scale. However, manual development is slow and small-scale testbeds cannot faithfully reproduce online performance, so policy updates lag behind production. We present ShadowSched, which continually autotunes per-cluster policies on full-scale, CPU-based simulated clusters, addressing two challenges. First, simulation-only validation is unreliable: deviations from production can yield policies that hurt online serving. ShadowSched validates policies via in-production shadow simulation, replicating gateway requests to simulated clusters to check fidelity and compare candidates. This is practical: LLM requests are GPU-heavy, so off-path CPU simulation costs little. To evaluate many policies and hyperparameters without gateway overhead, it searches offline on recorded traces and shadow-simulates only the top-K online. Second, frequent model, hardware, and engine changes require rapid simulator iteration with cluster-wide fidelity, and offline search needs fast simulation. Its modular, fast simulator models cluster-wide control flow and localizes errors per module, so coding agents can recalibrate it and ShadowSched can autotune policies (e.g., 52 CPU-minutes offline plus 6 hours online), each within a day. ShadowSched has been deployed at Bailian for one month across multiple thousand-GPU clusters serving models up to 2.4T parameters. Over multi-day runs, its shadow simulation matches online mean latency within 8%, and its policies outperform human-tuned ones (e.g., 13% and 27% lower mean and P90 latency); they are now rolled out to similar clusters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: request scheduling
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiahao Wang, Kaixi Zhang, Shitong Chen, Xingda Wei, Sijie Shen, Jinyu Gu, Chenguang Fang, Wenyuan Yu, Rong Chen
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
