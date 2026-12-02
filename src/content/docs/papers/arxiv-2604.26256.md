---
title: "DORA: A Scalable Asynchronous Reinforcement Learning System for Language Model Training"
description: "Reinforcement learning (RL) has become a critical paradigm for large-scale post-training of LLMs in industrial settings, yet it faces a structural long-tail dilemma: rollout efficiency is bottlenecked by the longest trajectories, which are often the most valuable for RL training."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2604.26256) · [PDF](https://arxiv.org/pdf/2604.26256)

## 一句话摘要

Reinforcement learning (RL) has become a critical paradigm for large-scale post-training of LLMs in industrial settings, yet it faces a structural long-tail dilemma: rollout efficiency is bottlenecked by the longest trajectories, which are often the most valuable for RL training.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reinforcement learning (RL) has become a critical paradigm for large-scale post-training of LLMs in industrial settings, yet it faces a structural long-tail dilemma: rollout efficiency is bottlenecked by the longest trajectories, which are often the most valuable for RL training. Existing approaches alleviate this dilemma at the cost of either system overhead (e.g., re-prefill in partial-rollout methods) or algorithmic compromises (e.g., discarded long trajectories in replication-based methods). Both approaches implicitly assume that all rollout instances must synchronize around a single policy version, creating an unavoidable batch barrier. We propose DORA (Dynamic ORchestration for Asynchronous Rollout), which breaks this assumption by maintaining multiple policy versions concurrently within the rollout cluster to solve the skewed generation problem without algorithmic compromise. DORA combines three mechanisms: multi-version streaming training that decouples trajectory completion from batch barrier, a centralized load-balancing orchestrator that re-partitions resources across versions, and nearly zero-re-prefill migration that transfers KV-Cache directly across same-version instances. Experiments on open-source benchmarks show that DORA achieves up to 2.12x end-to-end throughput improvement and 8.2x rollout-stage acceleration over synchronous training while preserving convergence parity. In real-world production deployment with thousands of accelerators, DORA achieves up to 6.2x rollout speedup, successfully training an approximately 500B-parameter MoE model (i.e., LongCat-Flash-Thinking) competitive with state-of-the-art open-source LLMs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Tianhao Hu, Xiangcheng Liu, Yuchun Miao, Youshao Xiao, Hongyu Zang, Yang Zheng, Xuan Huang, Jinrui Ding, Yufei Zhang, Yu Yang, Yi-Kai Zhang, Yueqing Sun, Chengcheng Han, Xiandi Ma, Qi Gu, Wei Wang, Yerui Sun, Yuchen Xie, Xunliang Cai
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
