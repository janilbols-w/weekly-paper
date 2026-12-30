---
title: "Noise-tolerant Interest-Chain Distillation from Heterogeneous Evidence for LLM-based Recommendation Systems"
description: "Large language models (LLMs) have shown remarkable potential in recommendation through explicit reasoning over user behaviors."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.42006) · [PDF](https://arxiv.org/pdf/2612.42006)

## 一句话摘要

Large language models (LLMs) have shown remarkable potential in recommendation through explicit reasoning over user behaviors.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) have shown remarkable potential in recommendation through explicit reasoning over user behaviors. Meanwhile, accurately capturing the evolution of user interests remains challenging, as heterogeneous interactions may obscure stage-specific preferences, and evidence supporting individual interest states does not necessarily justify their transitions. To address these issues, we propose a noise-tolerant interest-chain distillation framework for LLM-based recommendation systems. Specifically, a Heterogeneous Evidence Profiling method is developed to organize interaction histories into temporal stages by jointly considering temporal, semantic, and feedback cues. Furthermore, a Noise-tolerant Interest-Chain Distillation method is proposed to decouple stage-specific interest inference from inter-stage evolution reasoning, while employing recommendation-guided assessment and uncertainty-aware local refinement to obtain reliable interest chains. Moreover, a Lightweight Interest-Chain Reasoning module is designed to distill the teacher LLM's reasoning capabilities into compact state and edge generators, enabling efficient interest-chain generation without repeated teacher reasoning. Extensive experiments and further analyses on MovieLens-1M and Amazon-Book demonstrate consistent improvements over existing competitive baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jing Gao, Zhi Cai, Ji-ao Zhang, Fangyuan Luo, Heng Deng, Fuzhen Li, Zhixiang Yang, Youru Li
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
