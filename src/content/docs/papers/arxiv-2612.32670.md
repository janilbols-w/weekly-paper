---
title: "Multi-Agent Reinforcement Learning for MLIR Compiler Optimization"
description: "Machine learning-guided compiler optimization has gained increasing attention as an alternative to manually designed heuristics for exploring larger and hardware-dependent optimization spaces."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.32670) · [PDF](https://arxiv.org/pdf/2612.32670)

## 一句话摘要

Machine learning-guided compiler optimization has gained increasing attention as an alternative to manually designed heuristics for exploring larger and hardware-dependent optimization spaces.

## 为什么值得关注

待编辑增强。

## 摘要原文

Machine learning-guided compiler optimization has gained increasing attention as an alternative to manually designed heuristics for exploring larger and hardware-dependent optimization spaces. While reinforcement learning (RL) has been explored for individual compiler optimization problems, existing approaches largely formulate optimization decisions independently or within a single optimization space. In this paper, we introduce MARLIR, a new cooperative multi-agent reinforcement learning (MARL) formulation of compiler auto-tuning for MLIR-based compiler pipelines. MARLIR represents the compiler intermediate representation as a graph that captures control-flow and data-flow and uses a GNN to extract its features, which is then used by reinforcement learning agents to predict compiler optimization configurations. Different agent policies can be used for different classes of optimization problems, while a shared critic uses information from the wider program to guide training. The predicted configurations are applied through the compiler's existing transformation mechanisms and then compiled and executed. The measured execution time then directs the reward for training agents. The formulation supports multiple sequential optimization levels, specifically targeting MLIR's lowering pipeline. MARLIR is instantiated in the IREE compiler for tile-configuration prediction of contraction and convolution operations. Separate policies predict structure of the tiles for these operation classes, which are then materialized as IREE transform-dialect tuning specifications. Evaluation on machine learning workloads including AlexNet, VGG16, and ResNet18 demonstrates an end-to-end runtime improvement of up to 2.05x and 1.82x over IREE's baseline compiler configuration on CPUs and GPUs.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: compiler optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Prakanth Thilakaraj, Gihan R. Mudalige
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
