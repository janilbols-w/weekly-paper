---
title: "MUSE: Multi-Level Memory with Selective Runtime Injection for Scientific Coding Agents"
description: "Historical experience can guide scientific coding at multiple levels, but task-level retrieval may miss implementation lessons that become relevant during execution."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2610.38332) · [PDF](https://arxiv.org/pdf/2610.38332)

## 一句话摘要

Historical experience can guide scientific coding at multiple levels, but task-level retrieval may miss implementation lessons that become relevant during execution.

## 为什么值得关注

待编辑增强。

## 摘要原文

Historical experience can guide scientific coding at multiple levels, but task-level retrieval may miss implementation lessons that become relevant during execution. We introduce MUSE, a memory management framework combining multi-level memory with selective runtime injection for scientific coding agents. MUSE builds global, approach-level, and implementation-level memory from historical trajectories. At initialization, the agent receives global memory and problem-matched approach-level memory. During execution, current interactions are used to retrieve implementation-level memory. An LLM gate selects relevant experience and generates specific review advice, or skips injection. Across four benchmarks spanning numerical problem solving, kernel optimization, and scientific software repair, MUSE achieves the highest score on all six metrics. Paired tests confirm significant gains over the memory-free agent on every benchmark and over strong baselines on PDE solving, KernelBenchX, and KernelGenBench-MS correctness. Decoupled ablations support the multi-level design and gated review advice, while kernel transfer and DeepSeek-V4.1-Flash runs extend these gains across benchmarks and backbones. Code is available at https://github.com/hr-jin/MUSE.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory management
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Haoran Jin, Defu Lian, Xiting Wang, Hong Xie
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/hr-jin/MUSE](https://github.com/hr-jin/MUSE)
- 阅读深度：metadata
