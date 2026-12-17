---
title: "Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization"
description: "LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners."
---

**评分：48/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.23217) · [PDF](https://arxiv.org/pdf/2612.23217)

## 一句话摘要

LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners.

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edit history of every kernel is hard to read. Staged agents follow a preset order and cannot track a bottleneck that moves as the kernel is optimized. We propose decision ownership, which gives each of these decisions a clear owner. We implement this principle in MEAKO, Mixture of Expert Agents for Kernel Optimization. Tuning decisions are divided into optimization directions, and each direction belongs to one expert, which bundles the related changes within its direction into one edit, using its own profile filter, playbook, and private memory. Search decisions belong to an LLM router: at each step it reads the profiles and lineages of the candidate kernels, selects one from the dynamic pool, and hands it off across directions to the experts that address its measured bottleneck. A rule-based progress monitor controls the exploration mode. On KernelBench with an NVIDIA A100 GPU, under an evaluation protocol that closes known loopholes, MEAKO reaches a geometric mean speedup of 3.23x over PyTorch across all three levels, 1.28x to 1.54x that of existing agent frameworks, and it also leads them at equal cost.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Lin Gao, Ziqi Liu, Zhe Xiao
- 发布：2026-12-16；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
