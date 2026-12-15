---
title: "The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient"
description: "Post-training pipelines chain supervised fine-tuning (SFT), reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD), yet how an update learned along one trajectory composes with a model advancing along another remains open."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.17722) · [PDF](https://arxiv.org/pdf/2612.17722)

## 一句话摘要

Post-training pipelines chain supervised fine-tuning (SFT), reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD), yet how an update learned along one trajectory composes with a model advancing along another remains open.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training pipelines chain supervised fine-tuning (SFT), reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD), yet how an update learned along one trajectory composes with a model advancing along another remains open. On Qwen3 models from 0.6B to 8B parameters, we transfer a fixed RLVR or OPD update from one source lineage, via merging or distillation, onto successive checkpoints of a peer lineage differing only in random seed. Transferred updates stay portable across lineages and preserve their teacher's problem-level signature across both gained and lost problems. Direct addition, however, depends sharply on recipient progress: the same RLVR or OPD update improves early checkpoints while degrading mature ones as the recipient's retained own update suppresses further gains. Once direct addition turns harmful, weight averaging overtakes same-size peer distillation and matches or exceeds TIES merging, whereas distilling from a larger teacher remains competitive. Decomposing accuracy into teacher-only and recipient-only strata explains this shift: as the recipient matures, teacher-only opportunity shrinks while recipient-only capability grows, and peer distillation forfeits items that weight averaging preserves. Post-training updates thus act as state-dependent operators whose utility depends jointly on the transferred update and the recipient's current capabilities. Code and analysis data are available at https://github.com/MasterZhou1/posttrain-arithmetic

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yufa Zhou, Yu Li
- 发布：2026-12-14；更新：2026-12-14
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/MasterZhou1/posttrain-arithmetic](https://github.com/MasterZhou1/posttrain-arithmetic)
- 阅读深度：metadata
