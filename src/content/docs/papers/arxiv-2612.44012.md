---
title: "QwenQPU: A Large Language Model with an Internal Quantum Processing Unit"
description: "We used weight-space programming to build QwenQPU, a language model with a classical quantum circuit simulator encoded in the weights of four standard Qwen layers."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.44012) · [PDF](https://arxiv.org/pdf/2612.44012)

## 一句话摘要

We used weight-space programming to build QwenQPU, a language model with a classical quantum circuit simulator encoded in the weights of four standard Qwen layers.

## 为什么值得关注

待编辑增强。

## 摘要原文

We used weight-space programming to build QwenQPU, a language model with a classical quantum circuit simulator encoded in the weights of four standard Qwen layers. Without gradient training, these layers store complex amplitudes in recurrent memory, apply gates and compute event probabilities over successive forward calls. On 48 supplied circuits, the same checkpoint solved 4 tasks with access to the simulator disabled and all 48 with access enabled, at an absolute tolerance of $5\times10^{-5}$ for both requested probabilities. Qiskit also solved all 48 matched requests with lower latency. The compiler specifies where each amplitude resides, allowing us to verify the stored states to a normalized infidelity below $7.1\times10^{-12}$. In a separate one-qubit experiment, reversing the sign of one stored amplitude shifted the output probability from 14.64% to 85.36%, as predicted.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xi Zhao, Jianhong Lv, Xuejun Zhang, Qisen Wu, Xiangxu Mu, Jingbo Wang, Ximo Wang, Yunlong Yu, Ji-Qian Qin
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
