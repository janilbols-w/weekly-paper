---
title: "RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech"
description: "Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup."
---

**评分：51/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.36890) · [PDF](https://arxiv.org/pdf/2612.36890)

## 一句话摘要

Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup.

## 为什么值得关注

待编辑增强。

## 摘要原文

Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrained acceptance-maximization problem and derives the optimal acceptance criterion within a KL divergence budget. We further train the draft model through distillation on target-generated trajectories to align the model under inference-time contexts. Experiments show that RAPID achieves up to 1.96x speedup over target-only inference and a better speed-quality trade-off than prior relaxation methods. We release our code for the research community at https://github.com/slpr-lab/RAPID.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- quantitative claim detected
- code/artifact link detected

## 元数据

- 作者：Seungbeom Kim, Junwon Moon, Hoseong Ahn, Yoonji Park, Kyuhong Shim
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/slpr-lab/RAPID](https://github.com/slpr-lab/RAPID)
- 阅读深度：metadata
