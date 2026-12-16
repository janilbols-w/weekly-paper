---
title: "PinBeat: Optimizing AI Kernel Performance with Power-Centric Execution Planning"
description: "Modern AI workloads often hit GPU power limits before reaching peak compute throughput or memory bandwidth, forcing the GPU to throttle its clock frequency."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.20682) · [PDF](https://arxiv.org/pdf/2612.20682)

## 一句话摘要

Modern AI workloads often hit GPU power limits before reaching peak compute throughput or memory bandwidth, forcing the GPU to throttle its clock frequency.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern AI workloads often hit GPU power limits before reaching peak compute throughput or memory bandwidth, forcing the GPU to throttle its clock frequency. In this regime, a kernel with fewer cycles is not necessarily faster; performance depends on both cycle count and operating frequency. Existing deep learning compilers and kernel libraries, however, take a cycle-centric view and optimize for cycle count alone. While cycle count is set by the slowest hardware compute and memory pipeline, power draw, which determines frequency, aggregates activity across all pipelines. As a result, cycle-centric approaches cannot reason about both and often pick kernels that are faster on paper but slower in practice. We present PinBeat, a power-centric kernel optimization and execution system. Its cycle-power cost model accounts for cycle count alongside average and transient power draw, letting an analytical planner optimize for actual execution time without costly on-device autotuning. PinBeat decouples kernel scheduling from operator computation and hardware details, enabling the planner to generalize across operators and GPU generations. After planning, a dynamic in-kernel scheduler executes the chosen plan while adapting at runtime to each GPU instance's physical SM layout. Compared to state-of-the-art libraries and compilers on NVIDIA GB200 and Rubin GPUs, PinBeat improves operator performance by 1.28x on average (up to 5.55x) and reduces end-to-end prefill latency by 1.17x on average (up to 1.42x).

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 16 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Ruofan Wu, Shangdao Li, Jae-Won Chung, Bhargava Gopireddy, Shlok Agarwal, Zephan Sanghani, Jeff J. Ma, Helen Ngo, Deepak Narayanan, Sachin Idgunji, Mosharaf Chowdhury
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
