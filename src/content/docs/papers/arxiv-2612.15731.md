---
title: "HeteroLLM: Efficient Deployment Framework for Fine-grained Disaggregated LLM Inference"
description: "Long-context techniques in agentic LLM workloads, such as sparse attention, retrieval-augmented generation (RAG), and recurrent models, introduce computational heterogeneity across fine-grained sub-computations, while emerging systems pair dense, compute-centric hardware (e.g., GPUs) with dataflow, SRAM-centric hardware (e.g., FPGAs)."
---

**评分：44/100** · LLM 高效推理 > Serving 与分布式推理 > Prefill-Decode 解耦

[论文原文](http://arxiv.org/abs/2612.15731v1) · [PDF](https://arxiv.org/pdf/2612.15731v1)

## 一句话摘要

Long-context techniques in agentic LLM workloads, such as sparse attention, retrieval-augmented generation (RAG), and recurrent models, introduce computational heterogeneity across fine-grained sub-computations, while emerging systems pair dense, compute-centric hardware (e.g., GPUs) with dataflow, SRAM-centric hardware (e.g., FPGAs).

## 为什么值得关注

待编辑增强。

## 摘要原文

Long-context techniques in agentic LLM workloads, such as sparse attention, retrieval-augmented generation (RAG), and recurrent models, introduce computational heterogeneity across fine-grained sub-computations, while emerging systems pair dense, compute-centric hardware (e.g., GPUs) with dataflow, SRAM-centric hardware (e.g., FPGAs). This motivates fine-grained disaggregated inference beyond the prefill-decode separation. Prior work demonstrates its potential, but relies on manual deployment that requires a significant amount of device-specific code, making it challenging to integrate into LLM serving frameworks and limiting it to specific heterogeneous systems. We present HeteroLLM, a framework that automates this deployment with (1) a Memory Processing Pipeline (MPP) programming abstraction for development with a Pythonic interface for deployment, (2) a modeling- and profiling-guided explorer that finds the optimal mapping while reducing unnecessary development, and (3) a unified runtime that dynamically schedules across devices. Compared to manual deployment, HeteroLLM requires $3.5\sim 63\times$ fewer lines of code while maintaining or improving the performance. It generalizes across three levels of integration, achieving up to $1.66\times$ speedup and $1.17\sim2.70\times$ energy reduction over GPU-centric baselines on a PCIe-connected GPU-FPGA system, up to $2.5\times$ speedup on Ethernet-connected AWS G6E + F2 instances, and up to $1.14\times$ speedup on the AWS Trainium heterogeneous ASIC.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: disaggregated inference, prefill-decode
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Zifan He, Rui Ma, Yang Wang, David Sun, Jason Cong
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
