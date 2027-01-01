---
title: "Flow Map Credit Assignment for Diffusion Reinforcement Learning"
description: "Online reinforcement learning aligns diffusion and flow models to terminal rewards, but accurate step-level credit assignment remains noisy and costly."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.48168) · [PDF](https://arxiv.org/pdf/2612.48168)

## 一句话摘要

Online reinforcement learning aligns diffusion and flow models to terminal rewards, but accurate step-level credit assignment remains noisy and costly.

## 为什么值得关注

待编辑增强。

## 摘要原文

Online reinforcement learning aligns diffusion and flow models to terminal rewards, but accurate step-level credit assignment remains noisy and costly. We argue that step-level credit assignment should exploit the generative model's own trajectory structure, rather than relying on expensive trajectory groups. We propose Flow Map Policy Iteration (FMPI), an online framework that uses a flow map as a critic for diffusion alignment. By mapping any noisy state directly to its clean deterministic endpoint, a flow map satisfies the Bellman equation under terminal rewards and reduces policy evaluation to flow map distillation. This critic enables zeroth-order policy improvement via reverse-SDE perturbations, yielding standard policy gradients with step credit without prompt groups or value models. Our experiments show that FMPI converges faster, achieves stronger alignment than existing baselines, and jointly produces an aligned few-step flow map. Our results point toward a unified paradigm where online alignment and few-step distillation directly reinforce each other.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ke Hu, Lingxiao Yang, Chengru Song, Peiqin Sun
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
