---
title: "ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master"
description: "As AI accelerators evolve, so must the software that realizes their performance."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.36066) · [PDF](https://arxiv.org/pdf/2612.36066)

## 一句话摘要

As AI accelerators evolve, so must the software that realizes their performance.

## 为什么值得关注

待编辑增强。

## 摘要原文

As AI accelerators evolve, so must the software that realizes their performance. LLM agents can automate kernel optimization, yet their effectiveness on a particular accelerator depends on hardware-specific knowledge of what to optimize and how to realize it. We introduce ARTISAN, which acquires this knowledge through practice on a few expert kernels without updating model weights. Rather than imitating experts, ARTISAN uses expert-agent discrepancies to discover missed optimization decisions, measures their effects on hardware, and validates the resulting diagnostic tools and optimization guides through independent writer attempts. On 40 unseen Trainium 2 kernels, ARTISAN achieves 1.16-3.43x speedups over academic baselines with all kernels verified; it also adapts to Trainium 3 and Tenstorrent Wormhole and Blackhole. It achieves 1.58x and 1.71x speedups over the Trainium 2 and Trainium 3 vendor compilers, respectively, and improves four existing agentic optimization frameworks by 1.39-3.41x.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yufan Du, Xuanfei Ren, Shaojie Xiang, Jason Cong
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
