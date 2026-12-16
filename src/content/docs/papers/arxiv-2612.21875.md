---
title: "IterSim: Rethinking Training Simulation in the Agent Era"
description: "In large-scale LLM training, every bit of GPU performance matters."
---

**评分：40/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.21875) · [PDF](https://arxiv.org/pdf/2612.21875)

## 一句话摘要

In large-scale LLM training, every bit of GPU performance matters.

## 为什么值得关注

待编辑增强。

## 摘要原文

In large-scale LLM training, every bit of GPU performance matters. Achieving high training performance increasingly requires labor-intensive optimizations at the kernel level. Coding agents are beginning to automate this process, but require frequent and inexpensive performance feedback. Training simulation can provide such feedback, yet existing simulators are designed primarily for configuration exploration rather than the continuous evaluation of evolving implementations. We present IterSim, a training simulator designed for agent-driven performance optimization. IterSim evaluates large-scale distributed training using a single physical GPU by emulating local kernel interactions, simulating remote GPU behavior, and adaptively reusing performance measurements across implementation changes. Across 35 training configurations on 32-256 H200 GPUs, IterSim achieves mean absolute percentage errors of 1.75% in step time and 0.66% in peak memory, using $126\times$ fewer GPU-hours than a state-of-the-art training emulator. Given a kernel optimization task targeting $1.5\times$ the original training throughput, a coding agent using IterSim reaches the target $7.24\times$ faster and consumes $155.6\times$ fewer GPU-hours than the same agent using a state-of-the-art simulator, with a final step-time prediction error of only 2.7% for the resulting implementation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yanru Li, Ting Sun, Xiaojie Huang, Zeyu Li, Junfeng Lin, Zongle Huang, Xingyi Li, Zhehao Lin, Guangrong He, ChonLam Lao, Mingyu Gao
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
