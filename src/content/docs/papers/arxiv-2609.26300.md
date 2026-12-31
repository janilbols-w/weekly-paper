---
title: "CompKV: Compensation-Aware KV Selection for Long-Context LLM Inference"
description: "Despite their strong performance, large language models (LLMs) are bottlenecked by KV cache memory traffic during long-context inference."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2609.26300) · [PDF](https://arxiv.org/pdf/2609.26300)

## 一句话摘要

Despite their strong performance, large language models (LLMs) are bottlenecked by KV cache memory traffic during long-context inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

Despite their strong performance, large language models (LLMs) are bottlenecked by KV cache memory traffic during long-context inference. Sparse attention is widely used to accelerate LLM inference by computing exact attention over a selected subset of tokens. To recover the contribution of tokens excluded from exact attention, recent methods apply coarse-grained compensation to the omitted attention tail. However, existing methods typically select tokens based on attention mass and only then compensate for the unselected tokens. This decoupled design overlooks their interaction: selection should prioritize tokens that would leave the largest compensation error if omitted. To address this limitation, we introduce CompKV, a compensation-aware sparse attention framework that divides tokens into blocks and explicitly optimizes selection for the downstream compensation mechanism. Our theoretical analysis shows that the residual left by block-level mean compensation is governed by both block attention mass and within-block logit variation. We approximate this residual using compact block-level statistics, yielding a deployable selection criterion. We implement CompKV with GPU kernels shared by GPU-resident and CPU-offload deployments, and overlap Mean compensation and its data transfer with selection and exact attention. Experiments on RULER and LongBench-Pro show that CompKV performs best among the evaluated sparse methods. It also has the lowest single-layer attention latency, with speedups over full attention of up to 3.9$\times$ per layer with GPU-resident KV caches, and 6.8$\times$ under CPU offloading. Code is available at https://github.com/sangfor-ai-infra-research/CompKV.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv cache
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Zhen Huang, Ruizhe Yao, Danyi Liu, Xinrui Chen, Shuwei Li, Siru Zhong, Zijian Cao, Yushan Lai, Mingming Guo, Weijie Zheng, Haohuan Fu
- 发布：2026-09-22；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/sangfor-ai-infra-research/CompKV](https://github.com/sangfor-ai-infra-research/CompKV)
- 阅读深度：metadata
