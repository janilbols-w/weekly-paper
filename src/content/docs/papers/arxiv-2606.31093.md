---
title: "Omni-Flow: A Decoupled Inference Framework for Compound Multimodal Models"
description: "Modern large multimodal models have evolved into rapidly iterating compound systems dynamically composing encoders, language backbones, diffusion/flow-matching modules, and codecs."
---

**评分：43/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2606.31093) · [PDF](https://arxiv.org/pdf/2606.31093)

## 一句话摘要

Modern large multimodal models have evolved into rapidly iterating compound systems dynamically composing encoders, language backbones, diffusion/flow-matching modules, and codecs.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern large multimodal models have evolved into rapidly iterating compound systems dynamically composing encoders, language backbones, diffusion/flow-matching modules, and codecs. Existing frameworks remain limited by fixed-stage pipelines and engine-private state-compute coupling, struggling with dynamic orchestration (e.g., inter-stage cycles) while coupling model code to orchestration glue, state movement, and deployment topology. We present Omni-Flow, a decoupled multimodal inference framework separating orchestration, state, and computation into three framework-owned planes. Control Flow orchestrates and routes via a statically declared, dynamically driven workflow graph supporting branching and inter-stage cycles; Data Flow extracts KV caches, intermediate tensors, and weights from engine-private GPU memory for unified management across single-GPU sharing and cross-node heterogeneous resharding; and Compute Flow hierarchically reuses mature LLM engines, consolidates shared codec and diffusion runtimes, and isolates model-specific operators. Model authors provide only a declarative workflow graph, per-role compute hooks, and deployment config; Omni-Flow has onboarded 20 public models with zero core model-specific branches. Evaluation shows cross-process decoupling and global KV management retain 97.3%-99.8% of native SGLang throughput, while cross-node heterogeneous resharding achieves 5.0x-11.4x native bandwidth including packing overhead and up to 1.95x faster TTFT. End-to-end on Qwen3-Omni, Omni-Flow improves closed-loop speech throughput by 22.1% over SGLang-Omni (with equivalent streaming operators), raising uncached image+text throughput by 43.6% and cutting TTFA tail latency by 38.2%; on BAGEL, it lifts concurrent understanding throughput by 14.2% over vLLM-Omni, while same-GPU weight sharing frees 25.4 GiB of GPU memory and cuts long-context TTFT tail latency by 30.8%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Bin Xiao, Jingfu Dong, Changran Wang, Yitian Chen, Xiaoyu Zhao, Yuqi Peng, Jianping Lin, Yuchen Xie
- 发布：2026-09-25；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
