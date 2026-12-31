---
title: "Task-Based double-precision linear algebra on Tenstorrent Blackhole"
description: "Accelerators designed for machine learning often have no double-precision (fp64) units."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.47031) · [PDF](https://arxiv.org/pdf/2612.47031)

## 一句话摘要

Accelerators designed for machine learning often have no double-precision (fp64) units.

## 为什么值得关注

待编辑增强。

## 摘要原文

Accelerators designed for machine learning often have no double-precision (fp64) units. In this paper, we study how to use four Tenstorrent Blackhole chips for linear algebra with fp64-level accuracy, with the StarPU task-based runtime system. We present a StarPU driver for these chips, the first published one to our knowledge, which copies data directly between them over their Ethernet links. On top of it, we build Cholesky, LU and QR factorizations, in which the CPU factorizes the diagonal blocks and the panels in fp64, and the chips compute the matrix products. As the matrix units of the chips have a low precision, but are exact on small integers, we emulate the fp64 products with an existing method of mixed-precision numerical linear algebra, the Ozaki scheme II, which replaces each of them by several exact products of matrices of small integers, and combines their results. The task model lets several products share the conversions to these integers, and overlaps the work of the CPU with that of the chips. The Cholesky factorization of a matrix of order $n=65\,536$ runs at 15.1\,TFlop/s, 18 times faster than OpenBLAS on the 8 cores of the host, with a relative error of $4\cdot10^{-15}$, whereas the LU and QR factorizations are 12 and 19 times faster than OpenBLAS at $n=32\,768$. An ablation study shows which optimizations matter: together, they make the Cholesky factorization 3.2 times faster than our first version. With our implementations and on our machine, emulation is also 1.2 to 9.4 times faster than the usual mixed-precision approach, an fp32 factorization followed by iterative refinement, and its time does not depend on the condition number. Last, we evaluate sparse matrix products, a conjugate gradient and a sparse Cholesky factorization, for which the chips perform well on large three-dimensional problems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: low precision
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Camille Coti
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
