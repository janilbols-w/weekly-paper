---
title: "DAM: Accelerating Out-of-Core GNN Training by Co-Optimizing Feature Access Shaping and NVMe Command Formation"
description: "Offloading node feature tables to solid-state drives (SSDs) enables billion-scale out-of-core (OOC) graph neural network (GNN) training on a single server, but sparse per-row SSD reads remain a primary bottleneck."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](http://arxiv.org/abs/2612.16987v1) · [PDF](https://arxiv.org/pdf/2612.16987v1)

## 一句话摘要

Offloading node feature tables to solid-state drives (SSDs) enables billion-scale out-of-core (OOC) graph neural network (GNN) training on a single server, but sparse per-row SSD reads remain a primary bottleneck.

## 为什么值得关注

待编辑增强。

## 摘要原文

Offloading node feature tables to solid-state drives (SSDs) enables billion-scale out-of-core (OOC) graph neural network (GNN) training on a single server, but sparse per-row SSD reads remain a primary bottleneck. Existing OOC systems use multiple SSDs to increase aggregate read bandwidth. Coalescing adjacent reads via greedy merging can raise utilization without adding SSDs, yet faces two barriers: (i) random feature placement and neighbor sampling leave few contiguous reads per mini-batch, and (ii) larger NVMe reads can lose throughput under unfavorable request sizes or misaligned boundaries. We present DAM, an OOC GNN system that co-optimizes NVMe command formation and feature access shaping using a measured SSD bandwidth profile. First, to avoid suboptimal merges, a device-aware read policy partitions contiguous SSD reads into high-throughput NVMe read commands. Second, to expose profitable multi-row reads, DAM applies this policy to offline feature placement and online window-wise sampling across an accumulator window. Finally, a pipelined execution engine overlaps GPU-SSD and CPU-GPU feature transfers with training. Compared with the strongest baseline, DAM increases SSD read bandwidth by 22.4-152.7%, reduces epoch time by 26.5-73.8%, and preserves model accuracy.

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

- taxonomy keywords: offloading
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gongqingjian Jiang, Zhiquan Lai, Menghan Jia, Lizhi Zhang, Liyang Wu, Kaiyuan Tian, Dongsheng Li
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
