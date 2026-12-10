---
title: "From Unstructured Sparsity to Structured Execution for Sparse-Dense Matrix Multiplication on CPUs"
description: "General-purpose Sparse-dense Matrix Multiplication, or SpMM, is a fundamental kernel in scientific computing and deep learning."
---

**评分：48/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.13422) · [PDF](https://arxiv.org/pdf/2612.13422)

## 一句话摘要

General-purpose Sparse-dense Matrix Multiplication, or SpMM, is a fundamental kernel in scientific computing and deep learning.

## 为什么值得关注

待编辑增强。

## 摘要原文

General-purpose Sparse-dense Matrix Multiplication, or SpMM, is a fundamental kernel in scientific computing and deep learning. We propose BRIK, a tuning-free approach for SpMM on CPUs. BRIK uses the Hierarchical Bitmap Indexed Tiles, or HiBIT, format to expose local sparsity structure and transform irregular sparse data into structured SIMD execution. It reorganizes the sparse matrix into two complementary execution views that favor either output reuse or dense-input reuse. Rather than executing both kernels and selecting the fastest, BRIK analytically estimates which reuse strategy is expected to perform better from the matrix structure, data-movement estimates, and hardware characteristics. It retains only the selected execution view. BRIK further adapts execution by selecting the available SIMD implementation and effective thread count without autotuning or search-space exploration. We evaluate BRIK across diverse sparse workloads and multiple CPUs. HiBIT achieves the highest compression among all evaluated formats across the sparsity range, while BRIK achieves speedups of 1.45 to 5.53 times over the evaluated baselines. Its analytical selector chooses the faster execution view in 85.52 percent of cases. These results show that BRIK converts irregular sparsity into efficient structured CPU execution without trial-based tuning.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Habib Aouinti (TARAN), Nesrine Sfar (TARAN), L{\'e}o Pradels (TARAN), Olivier Sentieys (TARAN)
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
