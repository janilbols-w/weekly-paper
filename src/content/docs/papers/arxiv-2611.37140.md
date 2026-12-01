---
title: "The Resolution Blind Spot: How Proxy Metrics and LLM-as-a-Judge Mask Forgetting and Reject Pareto-Superior Models in Low-Resource 7B Fine-Tuning"
description: "Practitioners adapting 7B-scale language models on consumer 8 GB GPUs routinely iterate through synthetic data generation, 4-bit QLoRA fine-tuning, and pairwise LLM-as-a-Judge evaluation."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2611.37140) · [PDF](https://arxiv.org/pdf/2611.37140)

## 一句话摘要

Practitioners adapting 7B-scale language models on consumer 8 GB GPUs routinely iterate through synthetic data generation, 4-bit QLoRA fine-tuning, and pairwise LLM-as-a-Judge evaluation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Practitioners adapting 7B-scale language models on consumer 8 GB GPUs routinely iterate through synthetic data generation, 4-bit QLoRA fine-tuning, and pairwise LLM-as-a-Judge evaluation. Through a forensic audit of a 10-checkpoint Chinese CS domain-adaptation pipeline (Qwen2.5-7B-Instruct) and a 24,170-chunk retrieval upgrade (bge-small to bge-large), we uncover a compound Resolution Blind Spot: (1) Open-ended proxies reward textbook style mimicry while masking statistically significant catastrophic forgetting on 1,359 uncontaminated objective CS/AI questions from C-Eval and CMMLU: all six chained r=8, effective-batch-1 adapters lose -2.43 to -3.75 percentage points (pp) vs. base (70.86% to 67.11%-68.43%, exact McNemar p <= 0.039; up to -12.3 pp on Computer Networks) and suffer up to -14.9 pp format-compliance drift. (2) Retraining fresh from base with r=16, effective batch 8, and a grounded LLM verification gate (2,794 verified pairs) completely eliminates forgetting (70.79% vs. base 70.86%, p=1.000; +2.87 pp over the deployed model, p=0.0084) and cuts prediction flips by 57% (230 to 99), yet a 144-item position-swapped LLM judge returns a 61:61 tie (p=1.000), causing rejection of the Pareto-superior model. (3) Exact binomial power analysis explains why: near model parity, position-flip rates climb from 11.8% to 21.5%, inflating the 80%-power MDE of N=144 to 13.1-13.7 pp (realistic +5 pp gains require N=983 prompts). (4) A parallel retrieval audit shows self-prefix testing falsely ranks bge-large -9.7 pp below bge-small, while 934 natural queries yield a null gap (p=0.5195) at 14.7x-15.9x compute cost. We release sft-audit, a lightweight CPU-only four-gate auditing toolkit.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuyang Zhang, Baosong Fan
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
