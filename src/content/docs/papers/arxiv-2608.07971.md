---
title: "ElastiCo: Elastic Configuration and Interference-Aware Orchestration for GPU Clusters"
description: "GPU clusters provide the computing infrastructure for deep learning training and large language model inference."
---

**评分：43/100** · AI 基础设施 > 集群与资源系统 > GPU 调度与虚拟化

[论文原文](https://arxiv.org/abs/2608.07971) · [PDF](https://arxiv.org/pdf/2608.07971)

## 一句话摘要

GPU clusters provide the computing infrastructure for deep learning training and large language model inference.

## 为什么值得关注

待编辑增强。

## 摘要原文

GPU clusters provide the computing infrastructure for deep learning training and large language model inference. Static GPU allocations can leave substantial capacity underutilized when workloads use only part of a GPU's resources. Execution configurations affect both resource demand and throughput, creating opportunities for co-location whose benefits depend on the interference between jobs. We present ElastiCo, an elastic co-location framework that jointly selects job configurations and GPU placements for training and offline inference based on resource requirements and predicted interference. First, Resource Shape Transformation exposes each job as a family of feasible resource-performance configurations. Second, Elastic Shadow Pricing decomposes the resulting multi-resource allocation problem into per-job configuration selection subproblems via dynamic per-resource shadow prices. Third, Interference-Aware Co-location uses a predictor trained on hardware-counter and job-level features to estimate pairwise performance degradation under GPU sharing. We implement ElastiCo as native Kubernetes middleware with framework-dependent configuration interfaces and evaluate it on a 64-GPU testbed and through trace-driven simulations with up to 512 GPUs. ElastiCo reduces average job completion time (JCT) to 34% of Volcano's and increases cluster throughput to 2.02$\times$ that of Volcano, while raising GPU utilization from approximately 25% to 46%.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu sharing
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jinghao Wang, Yihang Zhou, Xiaoyang Sun, Chunming Hu, Tianyu Wo, Xu Wang, Albert Y. Zomaya, Renyu Yang
- 发布：2026-08-08；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
