---
title: "Physics-based Analytical+Neural Model of Current-based CiM Arrays for Rapid DNN Accuracy Evaluation and Design Space Exploration"
description: "Compute-in-Memory (CiM) has shown immense promise for Deep Neural Network (DNN) accelerators, but hardware non-idealities arising from parasitic resistances, device nonlinearities, variability, and drift can impair inference accuracy."
---

**评分：41/100** · AI 基础设施 > 集群与资源系统 > 网络、RDMA 与互联

[论文原文](https://arxiv.org/abs/2612.14123) · [PDF](https://arxiv.org/pdf/2612.14123)

## 一句话摘要

Compute-in-Memory (CiM) has shown immense promise for Deep Neural Network (DNN) accelerators, but hardware non-idealities arising from parasitic resistances, device nonlinearities, variability, and drift can impair inference accuracy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Compute-in-Memory (CiM) has shown immense promise for Deep Neural Network (DNN) accelerators, but hardware non-idealities arising from parasitic resistances, device nonlinearities, variability, and drift can impair inference accuracy. Optimizing CiM designs, therefore, requires extensive cross-layer design space exploration (DSE), demanding fast and accurate evaluation tools. Existing non-ideality evaluation frameworks for current-based CiM offer either speed or rigor, but not both. To address this gap, this work presents PHASE, a physics-based hybrid analytical-neural framework for fast and accurate evaluation of crossbar non-idealities, enabling rapid DSE of current-based CiM. PHASE centers on a sensitivity-based analytical framework (SCOPE), initialized using a data-free, reduced-order Physics-Informed Neural Network with analytical reconstruction (ROPE). PHASE avoids iterative circuit simulations and labeled training data while capturing layout-aware interconnect parasitics and nonlinear memory-cell behavior. Comprehensive validation for SRAM-, RRAM- and FeFET-based arrays shows that PHASE closely matches the rigorous framework of [1], while achieving a 24.5x average DNN inference speedup and outperforming alternative modeling approaches in accuracy and runtime. Leveraging its computational efficiency, we demonstrate the capabilities of PHASE in enabling rapid cross-layer DSE across operating conditions, layout choices, and memory technologies, including process variations, conductance drift, and multilevel storage.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: interconnect
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Saptashwa Bhattacharjee, Sumeet Kumar Gupta
- 发布：2026-12-09；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
