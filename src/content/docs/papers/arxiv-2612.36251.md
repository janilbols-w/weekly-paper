---
title: "LLM-PTP: A Transparent and Adaptive GPU+PIM Co-Design for LLM Inference"
description: "Large language model (LLM) inference exhibits strong phase asymmetry: prefill is largely compute-bound, whereas decoding is increasingly bottlenecked by memory-intensive KV-cache accesses."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.36251) · [PDF](https://arxiv.org/pdf/2612.36251)

## 一句话摘要

Large language model (LLM) inference exhibits strong phase asymmetry: prefill is largely compute-bound, whereas decoding is increasingly bottlenecked by memory-intensive KV-cache accesses.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language model (LLM) inference exhibits strong phase asymmetry: prefill is largely compute-bound, whereas decoding is increasingly bottlenecked by memory-intensive KV-cache accesses. GPU+PIM heterogeneous architectures are a promising solution, but existing designs still suffer from costly GPU-side layout adaptation, static offloading decisions that fail to track runtime dynamics, and weak support for online data-layout maintenance. To address these limitations, we propose LLM-PTP, a GPU+PIM co-design for LLM inference with transparent address management. LLM-PTP introduces a SRAM+ATU-based translation layer that decouples GPU requests from PIM physical organization and eliminates explicit GPU-side data reorganization. It further combines a layer-wise runtime-corrected scheduler with an Active/Shadow dual-table mechanism to support adaptive operator placement and low-disruption online remapping. Evaluations on gem5 show that LLM-PTP improves end-to-end decoding performance over PAISE by up to $4.3\%$ on GPT-2 and $4.0\%$ on Llama2-7B, while substantially reducing PIM ingress adaptation overhead and incurring negligible average overhead for online remapping. These results demonstrate that LLM-PTP provides a practical and efficient GPU+PIM architecture for long-context LLM inference.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gang Liu, Guizhe Zhang, Junyan Hu, Jianguo Chen, Lixin Duan
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
