---
title: "Tetris: Accelerating Composable Test-Time Scaling on GPU-PIM Systems via Adaptive Mapping, Control, and Memory Management"
description: "Test-time scaling (TTS) enhances large language model (LLM) reasoning by spending additional inference-time computation to explore reasoning paths."
---

**评分：46/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2611.38943) · [PDF](https://arxiv.org/pdf/2611.38943)

## 一句话摘要

Test-time scaling (TTS) enhances large language model (LLM) reasoning by spending additional inference-time computation to explore reasoning paths.

## 为什么值得关注

待编辑增强。

## 摘要原文

Test-time scaling (TTS) enhances large language model (LLM) reasoning by spending additional inference-time computation to explore reasoning paths. Specifically, verifier-free TTS leverages LLM-internal signals to guide path expansion, merge, and early termination, and is increasingly adopted in coding and agentic applications. However, composing these actions within a request reshapes its workload and KV-cache state. While hybrid GPU-PIM systems have been proposed to accommodate the heterogeneous compute and bandwidth requirements of verifier-free TTS, prior systems often leverage a static GPU/PIM mapping or coarse-grained remapping, suffering from suboptimal workload split, frequent KV-cache allocation/reclamation, and synchronization stalls at reasoning boundaries. In this paper, we propose Tetris, an adaptive GPU-PIM architecture with three TTS-aware mechanisms: action-boundary online mapping to rebalance evolving workloads, controller-local KV-state management, and speculative metadata preparation to overlap control coordination with inference. Across three MoE models and six TTS frameworks, Tetris reaches an 8.89x speedup over optimized GPU execution and averages 2.78x over AttAcc and 1.87x over tuned ORCHES at matched action boundaries.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: memory management
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Shengxuan Qiu, Haochen Huang, Tenghao Zhao, Meng Li
- 发布：2026-11-28；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
