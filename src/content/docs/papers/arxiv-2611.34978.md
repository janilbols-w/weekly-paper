---
title: "ROSS: Dual-Plane Simulation for Efficient and Accurate LLM Serving Systems"
description: "Modern large language model (LLM) serving systems expose a large and evolving design space spanning parallelism strategies, scheduling policies, and resource budgets, making system-level simulation a cost-effective tool for evaluating these choices."
---

**评分：50/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.34978) · [PDF](https://arxiv.org/pdf/2611.34978)

## 一句话摘要

Modern large language model (LLM) serving systems expose a large and evolving design space spanning parallelism strategies, scheduling policies, and resource budgets, making system-level simulation a cost-effective tool for evaluating these choices.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern large language model (LLM) serving systems expose a large and evolving design space spanning parallelism strategies, scheduling policies, and resource budgets, making system-level simulation a cost-effective tool for evaluating these choices. Existing simulators rely on either simulator-side abstractions or full-runtime replay, sacrificing either fidelity or efficiency. We trace this to a \emph{computation--control asymmetry}: model execution is compute-intensive yet predictable, whereas serving control is lightweight but highly state-dependent. ROSS decouples these concerns into two planes. A \emph{data plane} predicts per-iteration latency via a stage-wise regression model that captures the resolved effects of asynchronous CPU--GPU overlap without reconstructing fine-grained dependencies. A \emph{control plane} invokes the serving framework's load-balancing, scheduling, and memory-management modules over simulated state without simulator-side re-implementation or full-runtime replay. Evaluated across NVIDIA H200/B200, seven models (up to 671B parameters) and two serving frameworks (vLLM, SGLang), ROSS achieves below 6\% median error for workload end-to-end duration and time per output token (TPOT), and over $11\times$ single-instance speedup over real execution. In two case studies, ROSS conducts a 228-candidate configuration search in 70 minutes on a CPU server, avoiding 262.4 B200 GPU-hours of exhaustive hardware evaluation, and identifies an SGLang post-generation bottleneck whose fix reduces workload end-to-end duration by 35.8\% at high concurrency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 13 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ye Cao, Bohan Zhao, Yongchao He
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
