---
title: "KernelBenchX: A Comprehensive Benchmark for Evaluating LLM-Generated GPU Kernels"
description: "LLM-based Triton kernel generation has attracted significant interest, yet a fundamental empirical question remains unanswered: where does this capability break down, and why?"
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2605.04956) · [PDF](https://arxiv.org/pdf/2605.04956)

## 一句话摘要

LLM-based Triton kernel generation has attracted significant interest, yet a fundamental empirical question remains unanswered: where does this capability break down, and why?

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM-based Triton kernel generation has attracted significant interest, yet a fundamental empirical question remains unanswered: where does this capability break down, and why? We present KernelBenchX, a benchmark comprising 176 tasks across 15 categories for evaluating semantic correctness and hardware efficiency, and systematically compare five representative methods. Our results reveal that correctness varies substantially across task categories: 83.3% of Fusion tasks fail across all five methods, whereas 28 of 36 Math tasks are solved by at least one method. Iterative refinement improves Call success but does not consistently translate into better performance: across GEAK iterations, the Call rate increases from 43.8% to 53.4%, while average speedup drops from $1.26\times$ to $1.16\times$. Across methods, 35.0% of the 655 complete strict timings are slower than the PyTorch eager baseline. Quantization remains particularly challenging, with zero successes across 6 tasks despite non-trivial Call rates, suggesting persistent difficulties in modeling numerical precision and quantization semantics. These findings highlight three priorities for future kernel generation: handling global coordination across fused operations, explicitly modeling numerical precision, and incorporating hardware efficiency into the generation process. The code is available at https://github.com/BonnieW05/KernelBenchX

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel generation, triton kernel
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Han Wang, Jintao Zhang, Kai Jiang, Haoxu Wang, Jianfei Chen, Jun Zhu
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/BonnieW05/KernelBenchX](https://github.com/BonnieW05/KernelBenchX)
- 阅读深度：metadata
