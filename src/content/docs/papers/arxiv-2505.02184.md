---
title: "LASSI-EE: LLM-Based Automated Refactoring of Parallel Scientific Codes for Energy Efficiency"
description: "Energy efficiency is a critical objective for high-performance computing, yet optimizing scientific applications for energy has traditionally required deep expertise and substantial manual effort."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 能耗、成本与散热

[论文原文](https://arxiv.org/abs/2505.02184) · [PDF](https://arxiv.org/pdf/2505.02184)

## 一句话摘要

Energy efficiency is a critical objective for high-performance computing, yet optimizing scientific applications for energy has traditionally required deep expertise and substantial manual effort.

## 为什么值得关注

待编辑增强。

## 摘要原文

Energy efficiency is a critical objective for high-performance computing, yet optimizing scientific applications for energy has traditionally required deep expertise and substantial manual effort. This paper investigates whether large language models (LLMs) can generate energy-efficient parallel codes when guided by empirical execution feedback, and whether their optimizations adapt to the target application and architecture. We propose LASSI-EE, an automated refactoring framework integrating runtime power profiling, energy-aware prompting, self-correcting feedback loops, and an LLM-as-a-Judge for screening generated code. To quantify expected savings under LLM non-determinism, we introduce energy-reduction@k, a metric that accounts for all generation attempts, including failures. Across twenty-two scientific benchmarks and applications on NVIDIA A100 and AMD MI100 GPUs, compiled at full optimization, LASSI-EE achieves expected energy savings of 29% for a single attempt and 48% when selecting the best of three. Average reductions reach 34%-36% among passing energy-reducing refactorings, largely preserving or improving runtime without precision-reducing transformations.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: energy efficiency
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Matthew T. Dearing, Yiheng Tao, Xingfu Wu, Zhiling Lan, Valerie Taylor
- 发布：2026-12-02；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
