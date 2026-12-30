---
title: "Efficient Serving of LLM Agents on MoE Models"
description: "With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.44757) · [PDF](https://arxiv.org/pdf/2612.44757)

## 一句话摘要

With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models.

## 为什么值得关注

待编辑增强。

## 摘要原文

With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models. However, since prior work addresses agentic workflows and MoE serving optimization separately, serving systems typically handle their bottleneck of expert data movement without exploiting higher-level agentic workflow behavior. We introduce the slice, an abstraction of an LLM request's role in an agentic workflow, and show that each slice prefers to activate its own block of experts. As the serving engine knows the slices of each request before generation, we propose a system that lets the slice rather than the request determine where each token is generated. Slice-aware request dispatch increases expert locality by steering each slice to a dedicated GPU pool. Since the expert working set of each pool is known before its requests arrive, the pool provisions it in advance to exploit the increased locality, both in the case of HBM backed by CPU DRAM and across HBM in a multi-GPU scenario. We implement our system in SGLang, and, under the same time-between-tokens (TBT) budget, it improves the decode throughput by up to 1.40x under expert parallelism, 1.45x with CPU DRAM offloading and 1.39x on single-GPU instances.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 5 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz, Kunle Olukotun, Srikant Bharadwaj, Ren\'{e}e St. Amant
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
