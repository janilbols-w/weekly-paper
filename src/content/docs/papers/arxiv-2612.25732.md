---
title: "Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO"
description: "Communication-efficient model parallelism is essential for enabling collaborative reinforcement learning (RL) of large language models over low-bandwidth networks."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.25732) · [PDF](https://arxiv.org/pdf/2612.25732)

## 一句话摘要

Communication-efficient model parallelism is essential for enabling collaborative reinforcement learning (RL) of large language models over low-bandwidth networks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Communication-efficient model parallelism is essential for enabling collaborative reinforcement learning (RL) of large language models over low-bandwidth networks. Unlike supervised training, online RL relies on the policy to generate its own training data, making aggressive communication compression particularly challenging. We investigate compression of activations and activation gradients throughout pipeline-parallel group relative policy optimization (GRPO). While hybrid quantization preserves learning at moderate compression ratios, more aggressive compression degrades rollout quality and substantially reduces reward variation. To overcome this limitation, we learn orthogonal coding bases that concentrate activation energy into high-precision coordinates and refine them to preserve next-token predictions. At 11.46x payload compression, our learned basis produces nine times as many informative reward groups as the original basis before the first policy update. In 300-step experiments on Qwen2.5-Math-1.5B with four simulated pipeline stages, our approach achieves 62.4% MATH-500 avg\@8 accuracy, compared with 21.2% using the original basis and 63.0% with uncompressed GRPO. A packed systems test achieves a 2.81x speedup in rollout generation and training forward and backward passes under emulated 20 Mbit/s links.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Paul Janson, Eugene Belilovsky
- 发布：2026-12-17；更新：2026-12-17
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
