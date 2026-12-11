---
title: "KFC: A Language and Compiler for Overlapping Compute and I/O on Hybrid HBM-HBF GPUs"
description: "High Bandwidth Flash (HBF) adds terabyte-scale 3D NAND to the GPU package at HBM-class peak read bandwidth, letting LLM serving keep weights and spilled KV caches on package beyond HBM capacity."
---

**评分：38/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2612.15049) · [PDF](https://arxiv.org/pdf/2612.15049)

## 一句话摘要

High Bandwidth Flash (HBF) adds terabyte-scale 3D NAND to the GPU package at HBM-class peak read bandwidth, letting LLM serving keep weights and spilled KV caches on package beyond HBM capacity.

## 为什么值得关注

待编辑增强。

## 摘要原文

High Bandwidth Flash (HBF) adds terabyte-scale 3D NAND to the GPU package at HBM-class peak read bandwidth, letting LLM serving keep weights and spilled KV caches on package beyond HBM capacity. When both share the same flash banks, one KV write can stall an entire weight scan for milliseconds. The serving runtime knows which bank a write will lock, while only the kernel knows which tiles it still needs from that bank and which it can read earlier. Meanwhile, GPU compilers keep HBF reads in HBM-tuned pipelines, where deep prefetching exhausts GPU miss tracking and independent consumers re-fetch the same page. We present KFC, a compiler and scheduler that decouples an operator's logical I/O schedule from GPU buffers and flash bank placement. Operators declare tile transfers and their consumers once in a Python-embedded DSL. The compiler lowers this schedule to bounded rings in shared memory or HBM, filled by GPU SMs or base-die DMA, and retains each tile until its last consumer finishes. At launch, the scheduler uses the runtime's page-to-bank map to interleave commutative reads across banks and releases each write once the last tile needed from its target banks reaches staging, so writes overlap the rest of the scan without extra base-die SRAM or FTL changes. Using physical A100 measurements with calibrated HBF and serving simulation, KFC retains 98.3% of write-free read throughput under erases, and in six-stack H100 serving of the 229 GB MiniMax-M2.5 it cuts p99 TPOT by up to $2.69\times$ over sequential execution and p99 TTFT by up to $2.84\times$ over SlipStream.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: llm serving, serving runtime
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zhuoran Li, Wei Kong, Xuxiao Yang, Zhuohang Bian, Yibo Zhao, Ling Liang, Guangyu Sun, Teng Ma, Youwei Zhuo
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
