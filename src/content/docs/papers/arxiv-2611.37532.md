---
title: "Anatomy of a Data Pipeline in Deep Learning Training"
description: "Modern Deep Learning (DL) training runs on deeply layered software stacks that make the journey of data from storage to an accelerator hard to understand."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2611.37532) · [PDF](https://arxiv.org/pdf/2611.37532)

## 一句话摘要

Modern Deep Learning (DL) training runs on deeply layered software stacks that make the journey of data from storage to an accelerator hard to understand.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern Deep Learning (DL) training runs on deeply layered software stacks that make the journey of data from storage to an accelerator hard to understand. Performance problems are therefore often attributed to data movement, and mitigation strategies are designed for it without analyzing where time actually goes. To better characterize the end-to-end performance and resource utilization of diverse modern DL pipelines, we study these pipelines across four domains of Natural Language Processing (NLP), Computer Vision, Medical Imaging, and Speech, using 11 open-weight models of varying size and type. We base our study on widely used open-source frameworks centered on PyTorch as the runtime, using high-performance NVIDIA H100 GPUs and NVMe SSDs. Our findings show that storage is not the bottleneck. It accounts for at most 7% of per-batch latency, and raw NVMe throughput exceeds end-to-end training throughput by 30-203$\times$ outside NLP and orders of magnitude in NLP. Bottlenecks instead depend on the domain. NLP training is compute-bound with Llama-3.2-3B reading under 50 KiB/s of training data from disk while keeping an H100 busy. By contrast, in Medical Imaging, decoding takes up to 83% of per-batch latency. We also find inefficiencies across the open-source deep learning software ecosystem. For example, multiprocessing dataloaders grow host (CPU) memory by 137 GiB at 48 workers and epoch boundaries stall training for up to 65 seconds. Furthermore, on NVMe SSDs, small checkpoints such as SegResNet's and 3D-UNet's (0.05 GiB) can be written every step at under 9% throughput cost, while Llama-3.2-3B's 18 GiB checkpoint written every 100 steps keeps 89% of throughput asynchronously but only 70% synchronously. We distill these results into domain-specific guidance for deploying and improving resource-efficient DL systems.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 15 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jens Birk Andersen, Vivek Shah, Javier Gonz\'alez, Pinar T\"oz\"un
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
