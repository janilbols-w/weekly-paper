---
title: "How Are Multi-Adapter LLM Serving Systems Evaluated? An Empirical Study of Baselines, Workloads and Artifacts in 62 Multi-LoRA Serving Papers"
description: "Low-rank adapters turn one base model into thousands of cheap task- or user-specific variants, and serving those variants concurrently on shared accelerators (multi-LoRA serving) has become its own systems problem."
---

**评分：60/100** · AI 基础设施 > 服务平台 > Serving Engine 与 Runtime

[论文原文](https://arxiv.org/abs/2611.35270) · [PDF](https://arxiv.org/pdf/2611.35270)

## 一句话摘要

Low-rank adapters turn one base model into thousands of cheap task- or user-specific variants, and serving those variants concurrently on shared accelerators (multi-LoRA serving) has become its own systems problem.

## 为什么值得关注

待编辑增强。

## 摘要原文

Low-rank adapters turn one base model into thousands of cheap task- or user-specific variants, and serving those variants concurrently on shared accelerators (multi-LoRA serving) has become its own systems problem. This paper is an empirical study of how the systems proposed for it since 2022 are evaluated. We code 62 systems against a fixed 25-field schema in two passes, audit their repositories, and ask what each was compared against, at what scale, on what workload, and whether it can be obtained. Four findings stand out. First, the baseline called "vLLM" in 27 papers is at least five different things: the engine's native multi-adapter path (17 papers), adapter weights merged into the model (6), the bare backbone (3), an inference engine beside a separate fine-tuning framework (3), and the authors' own model-swapping baseline (1); three papers run two of these. Throughput gains reported over "vLLM" range from a few percent to 57.9x and, because the baselines differ, cannot be ordered. Second, among the 47 systems that state it, the median main experiment uses 20 adapters; ten report some run with 1,000 or more. Third, we found no public request trace of language-model serving that carries adapter identifiers; the one public production dataset we found that records adapter use is for an image-generation service and gives only the number of adapters per request. Fourth, we could inspect a repository or artifact for 24 of 62 systems; the most-used research baseline has not changed since January 2024 and is archived. A census of 7,051 public LoRA adapters of seven base models gives a median rank of 16 and shows 1% of adapters receiving 30% of downloads. We release the coded corpus and the census and close with what a shared benchmark for this area must fix.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 6 |
| rigor | 17 |
| practical impact | 10 |
| reproducibility | 4 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: inference engine, llm serving, model serving
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Georgii Kliukovkin
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
