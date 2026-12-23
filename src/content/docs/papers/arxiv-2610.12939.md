---
title: "Surfing the Activation Wave: Analyzing the Information and Geometry of LLM Hidden States for Speculative Decoding"
description: "Speculative decoding methods such as EAGLE3 condition the draft model on hidden states from a few target-model layers, typically chosen by fixed, position-based rules."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2610.12939) · [PDF](https://arxiv.org/pdf/2610.12939)

## 一句话摘要

Speculative decoding methods such as EAGLE3 condition the draft model on hidden states from a few target-model layers, typically chosen by fixed, position-based rules.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding methods such as EAGLE3 condition the draft model on hidden states from a few target-model layers, typically chosen by fixed, position-based rules. Selecting layer sets is combinatorial, so exhaustive search is infeasible even for moderately deep models. We study multi-layer selection using matrix entropy as a measure of informativeness, analyzing per-layer entropy and entropy under hidden-state concatenation, and use centered kernel alignment (CKA) across depth as a diagnostic of representational structure. We propose ELSI, a beam-search procedure that selects layer sets with high joint entropy, together with token-entropy filtering, which removes hidden states of low predictive-entropy tokens to stabilize the selection statistics. On Qwen3-4B-Instruct-2507, three-layer ELSI sets improve accepted tokens over the default $[2, N//2, N-3]$ rule by 1.6--2.2%. On both Qwen3-4B-Instruct-2507 and Llama-3.1-8B-Instruct, a single entropy-selected layer improves over the final-layer EAGLE2 baseline by 2.8--6.0% and stays within 1.5% of EAGLE3 while using one hidden state instead of three. The benefit of additional layers is model-dependent: on Llama, three-layer sets do not improve on EAGLE3 on average. On Qwen, depth-spread defaults and ELSI each place one layer in every regime of the entropy profile, which is consistent with the defaults remaining competitive.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Raghavv Goel, Sudhanshu Agrawal, Mukul Gagrani, Risheek Garrepalli, Mingu Lee
- 发布：2026-10-12；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
