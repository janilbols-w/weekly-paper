---
title: "Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput"
description: "Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine."
---

**评分：44/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.31832) · [PDF](https://arxiv.org/pdf/2612.31832)

## 一句话摘要

Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine. While building this system, we saw kernels that were 1.10 times faster in the harness cut end-to-end throughput by 55%, because one instruction form made the driver reserve 3 GiB of memory that would otherwise have held the KV cache. We present Assay, a system that raises the offline generation throughput of a model served by vLLM on one GPU and is designed to run unsupervised for weeks. Assay follows one rule: agents propose, code disposes. LLM agents choose what to try and produce candidates, kernels through an agentic evolutionary search and engine changes through a sandboxed optimizer agent, while deterministic code makes every measurement and every acceptance decision. Assay translates an end-to-end target into a time-weighted kernel speedup objective and validates candidates in a cheapest-first pipeline whose gates each answer an observed failure mode, from lost compiler fusion and hidden memory reservations to numerical drift and speedups produced by the candidate's own code. A sequential paired A/B test with a bar of 0.25% accepts small gains, and a crash-safe, quota-aware loop ranks work by expected gain per hour. Users can change the objectives and state new requirements while the loop runs, and roll back any accepted item. In a campaign that is still running, on Qwen3.5-4B served by vLLM on one RTX 5090, throughput reached 16,366 tokens/s, 1.92 times the original configuration, with text loss up by 0.002 nats per token and MMLU and GSM8K accuracy within 0.25 points of the original. Most of the gain came from two changes the user entered through the same gates; in its first 7.9 hours, the loop itself added a confirmed 13.3%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Sicheng Zhao
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
