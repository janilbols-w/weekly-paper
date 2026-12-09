---
title: "MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training"
description: "In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time."
---

**评分：38/100** · AI 基础设施 > 服务平台 > 可观测性与 Benchmark

[论文原文](https://arxiv.org/abs/2612.11421) · [PDF](https://arxiv.org/pdf/2612.11421)

## 一句话摘要

In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time.

## 为什么值得关注

待编辑增强。

## 摘要原文

In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers are too heavy for continuous production use and lack end-to-end dependency context, whereas coarse stage-level models miss fine-grained overlap. We present MGraph, a system unifying lightweight runtime observability with multi-level dependency-graph modeling. Exploiting the static schedule of synchronous training, MGraph compiles job configurations and framework semantics into an all-rank dependency graph (PipelineIR and OperationIR). At runtime, it collects workload metrics, operation traces, kernel and call-stack traces (KernelIR), and hardware telemetry, aligning them onto the graph via semantic identities, submission order, and a shared clock. A single critical-path timing model separates execution time, host launch delays, and wait delays for bottleneck observation, root-cause diagnosis, and what-if simulation. Deployed in production training and daily development, MGraph has guided optimizations raising per-GPU effective TFLOPs by over 15% cumulatively, while pre-deployment simulation correctly predicts whether each change helps in all five evaluated comparisons. In two live production slowdowns, diagnosis isolates each fault to one machine, distinguishing GPU clock throttling from host-side interrupt stalls. With symmetric-rank pattern reuse, MGraph compiles 100K-GPU graphs in 41.8 s using 7.4 MB. In production runs, sampling every 20 steps adds under 0.1% overhead, and on-demand binding keeps single-step diagnosis to tens of seconds.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: observability
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang, Shaopu Song, Da Chen, Xingyi Han, Shun Yao, Xingchuan Gu, Yuze Wenren, Zhenhua Fan, Xiangjun Song, Zihang Ma, Gengxin Li, Songlin Li, Mingliang Tao, Huiyang Li, Lai Yuan, Xunhao Lai, Haohai Sun, Pengyu Zhao
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
