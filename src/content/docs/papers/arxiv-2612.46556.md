---
title: "Temperature-Conditional GFlowNets via Convex Doob Potentials"
description: "Generative Flow Networks (GFlowNets) are generative models that sample combinatorial objects with probability proportional to their reward."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.46556) · [PDF](https://arxiv.org/pdf/2612.46556)

## 一句话摘要

Generative Flow Networks (GFlowNets) are generative models that sample combinatorial objects with probability proportional to their reward.

## 为什么值得关注

待编辑增强。

## 摘要原文

Generative Flow Networks (GFlowNets) are generative models that sample combinatorial objects with probability proportional to their reward. Tempering the reward, that is, raising it to a power controlled by a temperature parameter, induces a family of target distributions, and a temperature-conditioned GFlowNet aims to amortize sampling from all of them within a single model. Existing approaches either feed the temperature directly into the policy network, which can cause numerical scaling problems, or only rescale the action scores, which limits expressiveness. Both tend to extrapolate poorly beyond the range of temperatures seen during training. We show that a temperature-conditioned GFlowNet can be derived as a Doob $h$-transform of a temperature-independent measure over future reward. Building on this insight, we propose the Doob GFlowNet. Experiments show that it improves the model's response to temperature within the training range and improves it substantially outside that range. To the best of our knowledge, we also present the first application of GFlowNets to classical error-correcting code generation, where GFlowNets generate codes that outperform a profile-matched PEG construction and are more diverse than those found by PPO and a genetic algorithm. Code is available at https://github.com/FJY08/doob-gflownets

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Junyu Fan, Tiago da Silva, Salem Lahlou
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/FJY08/doob-gflownets](https://github.com/FJY08/doob-gflownets)
- 阅读深度：metadata
