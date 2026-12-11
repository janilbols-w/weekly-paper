---
title: "Can LLMs Survive Analog In-Memory Computing Without Retraining?"
description: "Analog in-memory computing (AIMC) could cut the energy of large language model (LLM) inference by computing matrix-vector products inside memory arrays, but its arithmetic is noisy, and whether a published checkpoint can be programmed into such hardware without retraining is unknown."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.13774) · [PDF](https://arxiv.org/pdf/2612.13774)

## 一句话摘要

Analog in-memory computing (AIMC) could cut the energy of large language model (LLM) inference by computing matrix-vector products inside memory arrays, but its arithmetic is noisy, and whether a published checkpoint can be programmed into such hardware without retraining is unknown.

## 为什么值得关注

待编辑增强。

## 摘要原文

Analog in-memory computing (AIMC) could cut the energy of large language model (LLM) inference by computing matrix-vector products inside memory arrays, but its arithmetic is noisy, and whether a published checkpoint can be programmed into such hardware without retraining is unknown. We address this with a pre-registered simulation study: 1,509 simulated chips, seven LLMs of 0.8 to 9 billion parameters, and five memory technologies (SRAM, CMOS, FeFET, ReRAM, PCM), evaluated on held-out GSM8K. We find that each model of 2B parameters or more has a sharp threshold in per-access read noise: accuracy is flat below it and collapses over a two- to three-fold rise. Measured on one technology, this threshold outperforms a single SNR threshold shared across models at predicting the survival class on all five: in an exploratory analysis it classifies 37 of 42 conditions above the accuracy floor correctly, against 29 (difference 8, 95 percent CI 1-15). It is also consistent with the lifetime failure of PCM, whose read noise grows as it drifts. At the centre of the read-noise range documented for each technology, 19 of 20 conditions with models of four billion parameters or more retain at least 90 percent of clean accuracy on SRAM, CMOS, FeFET and ReRAM, with no retraining. Whether they do so on a real array depends on its read noise: all of these models are predicted to survive if read noise one month after programming stays below about 1.45-2.09e-3 (exploratory), which covers most or all of the documented SRAM and CMOS ranges but only the lower part of the FeFET and ReRAM ranges. Models of similar size differ in threshold by up to a factor of two, the input-converter requirement (7-8 bits) is set by the models tolerance to quantisation, and the two largest autoregressive models fail silently, producing well-formed, terminated but wrong answers well before a gibberish detector would flag them.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Antonio Faria, Pedro G. Morais, Patrick Murray, Joao L. Vilaca
- 发布：2026-12-10；更新：2026-12-10
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
