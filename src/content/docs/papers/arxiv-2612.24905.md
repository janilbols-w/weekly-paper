---
title: "FlashFix: Live Failure Recovery for Distributed Training via Node Hot-Swapping"
description: "This paper presents FlashFix, a failure recovery system for large-scale training that fails over to hot standbys instead of restarting the job."
---

**评分：42/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.24905) · [PDF](https://arxiv.org/pdf/2612.24905)

## 一句话摘要

This paper presents FlashFix, a failure recovery system for large-scale training that fails over to hot standbys instead of restarting the job.

## 为什么值得关注

待编辑增强。

## 摘要原文

This paper presents FlashFix, a failure recovery system for large-scale training that fails over to hot standbys instead of restarting the job. Existing systems reduce the cost of either checkpointing training state or restarting the training job. Yet each failure still leaves tens of thousands of GPUs stalled for minutes. FlashFix avoids both costs by keeping up-to-date training replicas on the standby nodes that operators already provision, and by failing over to them. To keep the replicas up to date, FlashFix uses SmartNICs to mirror reduced gradients to the standbys off the GPUs' critical path, so that each standby applies the same optimizer updates as the training nodes. A failure that interrupts a step, however, can leave the standby and the surviving nodes with inconsistent training state. FlashFix exploits the reversibility of optimizers such as Adam to undo the interrupted step and return all nodes to a consistent state. It hot-swaps the standby into the running job, repairing only the peer connections affected by the failure. Training thus resumes at full capacity without restoring a checkpoint or restarting the job. Across six vision and language models, FlashFix recovers from a failure in 0.4-14.1s, 3.2-38$\times$ faster than existing systems, while adding less than 4% overhead to failure-free training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 20 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint, checkpointing, distributed training
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Gohar Irfan Chaudhry, Ankit Bhardwaj
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
