---
title: "MoSAIC-X: Architecture-Aware Scheduling of Tiled Neural-Network Kernels on GPUs via Solver-Calibrated Priority Search"
description: "GPU-accelerated neural network training decomposes computation into tiled matrix operations that form large task DAGs with thousands of interdependent kernels."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.35215) · [PDF](https://arxiv.org/pdf/2611.35215)

## 一句话摘要

GPU-accelerated neural network training decomposes computation into tiled matrix operations that form large task DAGs with thousands of interdependent kernels.

## 为什么值得关注

待编辑增强。

## 摘要原文

GPU-accelerated neural network training decomposes computation into tiled matrix operations that form large task DAGs with thousands of interdependent kernels. Scheduling these DAGs effectively requires balancing task priorities with GPU memory hierarchy constraints; yet classical heuristics use fixed rules that ignore architecture, exact solvers cannot scale, and neural schedulers sacrifice interpretability. This paper presents MoSAIC-X, a framework that learns compact, interpretable scheduling heuristics by calibrating against exact solver solutions. MoSAIC-X represents scheduling priority as a linear combination of five structural DAG features (upward rank, depth, fanout, indegree, and communication cost) and uses a staged stochastic search to find weights that minimize makespan, with the CP-SAT constraint solver providing optimal makespans as calibration references. Across PolyBench and MachSuite kernels, synthetic graph families, and Transformer training DAGs with up to 3,333 tasks, MoSAIC-X achieves the best or tied-best makespan on seven of eight community benchmarks, stays within 0.5 percent of verified optimal solutions, and reduces makespan by up to 12 percent over HEFT on communication-heavy workloads. Hardware validation on an NVIDIA RTX 500 Ada GPU confirms a measured speedup factor of 1.015 on a 901-task configuration. Compared to the 417-parameter neural scheduler DeepSoCS, MoSAIC-X achieves superior scheduling quality using just five interpretable parameters.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shiva Ahir, Hashmath Shaik, Alex Doboli, Nadeem Yaseen, Simona Doboli
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
