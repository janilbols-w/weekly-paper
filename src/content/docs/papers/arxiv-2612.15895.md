---
title: "Beyond Speedups: Capability, Correctness, and Coverage in Agentic Kernel Generation"
description: "Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over reference baselines."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](http://arxiv.org/abs/2612.15895v1) · [PDF](https://arxiv.org/pdf/2612.15895v1)

## 一句话摘要

Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over reference baselines.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) agents can now generate high-performance kernels for GPUs and other accelerators, reporting ever-larger speedups over reference baselines. We argue that these speedups are an unreliable measure of progress. Baseline performance varies widely, so a speedup conveys little without knowing how strong the baseline is. Furthermore, a fast kernel may be quietly wrong, or fast only on the specific shape it was tuned for. Drawing on our experience building agentic kernel generation systems and, crucially, deploying their kernels into production inference on real hardware, we reframe agentic kernel generation around three first-class objectives that speedup alone cannot capture. Capability measures a kernel by its fraction of speed-of-light on the target hardware rather than its speedup over a baseline, correctness holds it to the intended production contract beyond the tested tolerance and input range, and coverage demands performance across shapes rather than a single tuned configuration. We describe Auto-KForge, our agentic kernel generation system, and use real failure cases from it to show methods that address each objective and the improvements they yield. We close with a call to build these objectives into generation systems and benchmarks that surface them alongside speedups.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ankita Nayak, Burak Bartan, Taras Sereda, Natalie Serrino
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
