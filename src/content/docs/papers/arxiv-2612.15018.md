---
title: "Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design"
description: "Denoising generative models have been proven effective in structure-based drug design (SBDD), yet aligning them with molecular properties via gradient guidance or direct preference optimization often suffers from biased value estimation, inefficient data utilization, and off-policy issues."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.15018) · [PDF](https://arxiv.org/pdf/2612.15018)

## 一句话摘要

Denoising generative models have been proven effective in structure-based drug design (SBDD), yet aligning them with molecular properties via gradient guidance or direct preference optimization often suffers from biased value estimation, inefficient data utilization, and off-policy issues.

## 为什么值得关注

待编辑增强。

## 摘要原文

Denoising generative models have been proven effective in structure-based drug design (SBDD), yet aligning them with molecular properties via gradient guidance or direct preference optimization often suffers from biased value estimation, inefficient data utilization, and off-policy issues. In this paper, we introduce RL4SBDD, a reinforcement learning framework that provides theoretical unification of existing alignment methods and formalization of their limitations. To address these limitations, we propose RL4SBDD-M, comprising (1) a reward-conditioned policy to avoid value estimations and fully leverage training data, (2) iterative self-distillation to mitigate the off-policy problem, and (3) a sampling strategy with mixed guidance and noise reduction to improve generation quality and efficiency. Optimizing for both binding affinity and synthesizability, RL4SBDD-M achieves a state-of-the-art success rate of 58.1\% on the CrossDocked2020 benchmark. With oracle-guided evaluation, this rises to 93.0\% within 50 generations, demonstrating promising potential for real-world therapeutic discovery. Code is available at https://github.com/PharMolix/RL4SBDD.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yizhen Luo, Jiashuo Wang, Suyuan Zhao, Zaiqing Nie
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/PharMolix/RL4SBDD](https://github.com/PharMolix/RL4SBDD)
- 阅读深度：metadata
