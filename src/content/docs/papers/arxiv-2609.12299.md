---
title: "Argus: A GPU Tooling Framework for Automating Cross-Layer Performance Analysis"
description: "Modern GPU kernels increasingly exploit specialized hardware and asynchronous execution through software pipelining and warp specialization."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2609.12299) · [PDF](https://arxiv.org/pdf/2609.12299)

## 一句话摘要

Modern GPU kernels increasingly exploit specialized hardware and asynchronous execution through software pipelining and warp specialization.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern GPU kernels increasingly exploit specialized hardware and asynchronous execution through software pipelining and warp specialization. Analyzing their performance often requires repeatedly modifying kernels, collecting and correlating measurements from profilers at different abstraction levels, and using intermediate results to guide subsequent runs. These workflows remain largely manual and difficult to automate. We present Argus, a programmable framework for automating cross-layer GPU performance analysis. Argus aligns measurements across profilers using code regions and exposes kernel transformations, compilation, profiling, and analysis as composable tasks. Users can configure built-in workflows or write custom adaptive workflows in Python. Together, these capabilities enable Argus to derive metrics that individual profilers do not directly provide, including asynchronous operation latency and region criticality. On NVIDIA Hopper GPUs, Argus automates microbenchmarking to reveal asynchronous memory transfer saturation and shape-dependent Tensor Core concurrency limits. It guides optimization of FlashAttention and six Liger kernels with up to 1.37 times speedup over their best auto-tuned configurations, and fits performance models to tune multi-GPU communication-computation overlap, outperforming PyTorch's asynchronous tensor parallelism by up to 10.4 percent. An LLM-based kernel optimization agent achieves a 9.3 percent higher geometric-mean speedup with Argus than with standard profilers alone.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jianzhu Yao, Yue Guan, Srivatsan Ramesh, Yuanwei Fang, Jian Jiao, Boda Li, Yueming Hao, Xinwei Qiang, Pramod Viswanath, Yufei Ding, Bill Yoshimi, Alexey Loginov, Shane Nay, Adnan Aziz
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
