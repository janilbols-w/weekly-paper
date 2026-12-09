---
title: "CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement"
description: "We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.09817) · [PDF](https://arxiv.org/pdf/2612.09817)

## 一句话摘要

We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms.

## 为什么值得关注

待编辑增强。

## 摘要原文

We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms. CMoE introduces coarse-grained structured sparsity into attention and feedforward layers of an LLM, allowing for efficient utilisation of high-speed data movement mechanisms used to move data to/from accelerators' local memories. CMoE partitions each weight matrix of a feedforward layer column-wise across E experts. A router activates k out of these E experts for each input token, thereby reducing compute and weight data movement by k/E. CMoE similarly adds a router to a multi-head attention layer, treating heads as experts, to achieve similar sparsity and reductions in compute and data movement. CMoE further introduces a logit biasing technique to encourage routers to repeat expert selections across consecutive tokens, amplifying data movement savings beyond the sparsity-induced baseline. Empirical evaluation using 1B-parameter LLaMA 2 and Falcon, at 50% and 75% sparsity levels, demonstrates the effectiveness of CMoE in realising compute and data movement savings with modest impact on model perplexity. These benefits and end-to-end inference-time speedups continue to be realised as model sizes vary from 250M to 13B parameters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: sparsity
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ga-Chun Lin, Toshiyuki Ichiba, Sameer Deshmukh, Takumi Honda, Takahide Yoshikawa, Tarek S. Abdelrahman
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
