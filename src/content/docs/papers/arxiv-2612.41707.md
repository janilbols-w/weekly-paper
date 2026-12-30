---
title: "The Speed--Accuracy--Diversity Trilemma in Diffusion Language Models"
description: "Discrete diffusion language models (dLLMs) decode tokens in parallel, but lose accuracy under few-step generation."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.41707) · [PDF](https://arxiv.org/pdf/2612.41707)

## 一句话摘要

Discrete diffusion language models (dLLMs) decode tokens in parallel, but lose accuracy under few-step generation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Discrete diffusion language models (dLLMs) decode tokens in parallel, but lose accuracy under few-step generation. Recent reinforcement learning (RL) and self-distillation recover strong parallel accuracy. We uncover a sharp cross-decoding reversal: under sequential decoding, post-trained models lose distinct solutions and trail base models at large budgets. We provide the first formal proof of a Speed-Accuracy-Diversity Trilemma in factorized dLLMs. Independent parallel sampling makes competing solutions collide, yielding a closed-form capacity inequality linking speed, accuracy, diversity, and coordination. This bound unifies diverse phenomena, explaining sequential reversal and why KL anchoring preserves diversity at the cost of collisions. We introduce a pass-rate-free coverage metric cDV@m and evaluate ten checkpoints plus controlled code and math runs. Both unregularized RL and entropy-penalized self-distillation raise single-shot Pass@1 by pruning diversity, cutting cDV@m by up to 57.5%. To break this barrier without pruning, our bound yields two criteria: architectural cross-token coordination, or establishing conditional independence before parallel unmasking. To realize the latter on frozen bases, we propose training-free serial-early parallel-terminal (SE-PT) scheduling and online entropy-gated H-Gated. With explicit boundaries across six code models, SE-PT recovers 76.5%-92.1% of the parallel-sequential gap. In free generation on DiffuCoder-7B, H-Gated reaches near-sequential accuracy at 1.61x speedup with 95% base diversity.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 8 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation, pruning
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Rongyao Cai, Tian Zhou, Linxiao Yang, Wenwei Wang, Bingqing Peng, Kexin Zhang, Hang Yu, Liang Sun
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
