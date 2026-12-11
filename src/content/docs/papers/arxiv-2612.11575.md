---
title: "SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors"
description: "LLM inference is deterministic when the same model checkpoint, prompt, and seed always yield bit-identical tokens and log-probabilities across runs."
---

**评分：46/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.11575) · [PDF](https://arxiv.org/pdf/2612.11575)

## 一句话摘要

LLM inference is deterministic when the same model checkpoint, prompt, and seed always yield bit-identical tokens and log-probabilities across runs.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM inference is deterministic when the same model checkpoint, prompt, and seed always yield bit-identical tokens and log-probabilities across runs. This property underpins stable on-policy reinforcement learning, reproducible evaluation, and verifiable serving. In practice, however, non-determinism arises across every layer of the serving stack: scheduling, speculative decoding, and parallelism in the runtime; kernels and compilers; and the instruction sets and tensor cores of the hardware. As a result, existing determinism easily breaks whenever runtime features, model families, GPU generations, or hardware vendors change. What does it take to make determinism full-stack, agnostic to both runtime and hardware? We present SamePath, the first serving system to achieve bit-identical determinism for BF16 checkpoints across NVIDIA and AMD GPUs. SamePath enforces one invariant at every layer of the serving stack, where each output value is computed by the same arithmetic operations in the same order, regardless of how its request is batched, scheduled, or parallelized. Its three tiers, Family, Cross, and XV, trust progressively fewer hardware operations and so reach farther: Hopper and Blackwell, four NVIDIA generations, and NVIDIA with AMD. Across eight GPU types and four models, SamePath retains 60-81% of default non-deterministic throughput within a GPU family and up to 55% across vendors, outperforming SGLang's same-GPU deterministic mode by up to 2.6x (Family) and 2.0x (XV). Code will be released at https://github.com/Afterglow231/SamePath .

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 8 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Yifei Wang, Jianxing Qin, Hancheng Ye, Qinsi Wang, Tingjun Chen, Hai "Helen" Li, Danyang Zhuo, Yiran Chen
- 发布：2026-12-07；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/Afterglow231/SamePath](https://github.com/Afterglow231/SamePath)
- 阅读深度：metadata
