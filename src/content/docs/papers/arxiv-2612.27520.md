---
title: "Measuring the Communication Demands of Mixture-of-Experts Inference"
description: "As the balance of artificial intelligence workloads shifts from training toward inference, understanding the communication demands of distributed model serving has become crucial."
---

**评分：39/100** · LLM 高效推理 > Serving 与分布式推理 > 并行与通信

[论文原文](https://arxiv.org/abs/2612.27520) · [PDF](https://arxiv.org/pdf/2612.27520)

## 一句话摘要

As the balance of artificial intelligence workloads shifts from training toward inference, understanding the communication demands of distributed model serving has become crucial.

## 为什么值得关注

待编辑增强。

## 摘要原文

As the balance of artificial intelligence workloads shifts from training toward inference, understanding the communication demands of distributed model serving has become crucial. Large language models (LLMs) are commonly deployed across multi-GPU serving systems, where the model architecture and parallelization strategy determine the communication demand. However, distributed inference deployments are relatively recent and often proprietary, limiting access to communication traces and leaving their networking characteristics less understood. This paper characterizes the communication footprint of aggregated and disaggregated LLM inference across large models on NVIDIA A100 and B200 GPUs. We provide three key analyses: (i) how prefill dominates collective communication volume while decode generates most collective calls in disaggregated serving; (ii) how parallelization changes collective algorithm selection and can generate 2.28x as many calls with only 10.1% more bytes; and (iii) how KV-cache transfers exhibit a disproportionate number of copy operations relative to data volume, with Qwen3-235B transferring 33% fewer bytes than DeepSeek-V3 but issuing approximately 22x more copy operations. Our findings highlight the heterogeneous communication requirements of distributed serving and motivate phase- and parallelism-aware communication algorithms in future inference systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: collective communication, distributed inference
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jason Miller, Alex Lozano, Haoxiang Huang, Amro Awad, Noa Zilberman
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
