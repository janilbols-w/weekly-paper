---
title: "Cooperative Coevolution for Resource-Constrained Agentic LLM Post-Training"
description: "Tool-using large language model (LLM) agents produce long, multi-turn trajectories, making gradient-based post-training memory-intensive."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2608.02391) · [PDF](https://arxiv.org/pdf/2608.02391)

## 一句话摘要

Tool-using large language model (LLM) agents produce long, multi-turn trajectories, making gradient-based post-training memory-intensive.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tool-using large language model (LLM) agents produce long, multi-turn trajectories, making gradient-based post-training memory-intensive. Evolution strategies (ES) enable memory-efficient full-parameter post-training without backpropagation and can eventually match the performance of gradient-based reinforcement learning (RL). However, resource-constrained settings typically offer only a few GPUs, so the high GPU-hour requirements of ES translate into prohibitively long training times. To address this, we introduce Cooperative Parameter-subspace Evolution Strategy (CoPES), a cooperative coevolutionary method that evaluates perturbations from randomly regrouped parameter subspaces against the same model and weights these directions by their jointly standardized rewards to form one synchronous full-parameter update. Requiring less than one-eighth the theoretical GPU memory of full-parameter GRPO on Qwen3.5-4B math, CoPES recovers 92% of GRPO's validation-accuracy gain at 16 updates within GRPO's peak GPU-hour budget, versus 67% for standard ES. CoPES reaches 88% validation accuracy using about one-third of the A100 GPU-hours that standard ES needs to reach that level. At the 16-step checkpoint, it also outperforms standard ES and LoRA-based GRPO across all evaluated pass@k metrics on five math benchmarks. Reusing the Qwen3.5-4B math hyperparameters, CoPES improves pass@1 over both baselines across all five math benchmarks on Qwen3.5-9B and outperforms standard ES across all three multi-hop QA benchmarks at 4B. These results demonstrate an improved trade-off between memory requirements and training time for agentic LLM post-training under resource constraints. The code is open-sourced in https://github.com/MetaronWang/CoPES.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Zhiyuan Wang, Shengcai Liu, Jiahao Wu, Ning Lu, Hui Ouyang, Shaofeng Zhang, Haoze Lv, Ke Tang
- 发布：2026-08-03；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/MetaronWang/CoPES](https://github.com/MetaronWang/CoPES)
- 阅读深度：metadata
