---
title: "Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment"
description: "Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.45238) · [PDF](https://arxiv.org/pdf/2612.45238)

## 一句话摘要

Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling.

## 为什么值得关注

待编辑增强。

## 摘要原文

Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a novel variational framework that reformulates RL for dLLMs as a distribution matching problem. DGA bypasses the explicit computation of sequence log-probabilities by leveraging a learned energy function to model the relative quality of samples. The optimization is decoupled into two stages: (1) contrastive energy ranking to capture global reward structures, and (2) weighted diffusion alignment to update the policy using energy-informed weights. Empirically, DGA achieves the highest empty-cell accuracy on Sudoku and the best Pass@1 among the evaluated dLLM RL methods on Countdown, GSM8K, MATH500 (256 tokens) and MBPP. DGA also achieves shorter wall-clock training time than Diffu-GRPO and d-TreeRPO under the evaluated hardware configurations while using direct sampling at inference. DGA offers a novel variational perspective for dLLM alignment. Our code is available at https://github.com/waltstephen/DGA

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: parallel decoding
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yijia Fan, Jing Yang, Mingyu Liu, Kaitong Cai, Jian Wang, Keze Wang, Jusheng Zhang
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/waltstephen/DGA](https://github.com/waltstephen/DGA)
- 阅读深度：metadata
