---
title: "Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models"
description: "Masked Diffusion Language Models (MDLMs) enable highly parallel text generation, but parallel token updates often degrade coherence due to conditional independence assumptions during decoding."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.08309) · [PDF](https://arxiv.org/pdf/2612.08309)

## 一句话摘要

Masked Diffusion Language Models (MDLMs) enable highly parallel text generation, but parallel token updates often degrade coherence due to conditional independence assumptions during decoding.

## 为什么值得关注

待编辑增强。

## 摘要原文

Masked Diffusion Language Models (MDLMs) enable highly parallel text generation, but parallel token updates often degrade coherence due to conditional independence assumptions during decoding. We introduce CAPDEC (Correlation-Aware Parallel DECoding), a training-free and model-agnostic decoding algorithm that accounts for cross-token dependencies without additional forward passes. CAPDEC formulates parallel decoding as a joint optimization problem balancing token confidence and dependency-aware penalties derived from decoder hidden-state similarity. Across diverse benchmarks and architectures, CAPDEC consistently improves parallel generation quality while preserving efficiency. On ParallelBench, CAPDEC improves average scores by 11.7%-27.1% over standard decoding baselines. On LiveCodeBench, it improves pass@1 by 16.7%-140.0% and increases syntax-correct generation rates by up to 100.0%, with less than 2% throughput overhead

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

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Vadim Alperovich, Bulat Sharipov, Ilya Makarov, Georgy Mkrtchyan, Nikolay Bushkov, Stanislav Moiseev
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
