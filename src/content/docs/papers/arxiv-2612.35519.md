---
title: "OmegaLoop: Towards Scalable Deep Looping in Language Models"
description: "Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.35519) · [PDF](https://arxiv.org/pdf/2612.35519)

## 一句话摘要

Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters.

## 为什么值得关注

待编辑增强。

## 摘要原文

Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accuracy without incurring excessive latency. To address these challenges, we introduce OmegaLoop, a unified recipe for training looped LLMs. OmegaLoop is built on the insight that intermediate states across loops can not only lay the foundation for progressively accurate predictions, but also be reused to accelerate decoding. To support incremental refinement across loops while keeping cross-loop transitions lightweight for decoding acceleration, we propose Cross-Loop Residual (CLR) updates, which extend standard pre-norm residuals across loops via an identity residual stream. We complement CLR with a Stochastic Loop Training strategy that distributes supervision across all loop depths within each batch, encouraging monotonic accuracy gains as depth increases. Together, these techniques enable an Aggressive Speculative Decoding (ASD) scheme in which shallow loops serve as early verifiers to guide subsequent drafting. To further reduce decoding latency, we introduce Shift-Residual Parallel (SRP) decoding, which extends CLR with the token-shifting mechanism of the Parallel Loop Transformer. SRP preserves parallel efficiency while matching the prediction quality of sequential looping. We validate OmegaLoop on a mixture-of-experts (MoE) model with 4.8B total and 0.46B active parameters pretrained on 100B tokens, and justify our design choices through extensive ablation studies.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jingbo Zhou, Huan Ma, Xinjiang Lu, Yihao Lv, Zhenghai Chen, Peixu Wang, Hua Wu, Haifeng Wang
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
