---
title: "Superposition and Dilution of Language-Model Watermarks under Multi-Teacher Distillation"
description: "Providers watermark the outputs of large language models partly so that a model distilled from those outputs inherits a detectable trace."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.19098) · [PDF](https://arxiv.org/pdf/2612.19098)

## 一句话摘要

Providers watermark the outputs of large language models partly so that a model distilled from those outputs inherits a detectable trace.

## 为什么值得关注

待编辑增强。

## 摘要原文

Providers watermark the outputs of large language models partly so that a model distilled from those outputs inherits a detectable trace. We ask what happens when a student is distilled from several watermarked teachers, each holding an independent secret key: do the watermarks superpose, and can each still be detected? We give a model in which the question has a sharp answer. Independent keys never interfere: in the student, teacher $i$'s signal is its single-teacher signal scaled by the weight $\alpha_i$ the student gives to teacher $i$. All $K$ watermarks therefore remain detectable, and the only cost is dilution, whose size depends on the watermark and on the student. (i) For red--green watermarks with bias $\delta$ and a common base model, a token-mixing student needs $\Theta(\log(1/\eta)/(\alpha_i^2\delta^2))$ tokens at false-positive rate $\eta$ and constant power; with $K$ equal teachers the cost is quadratic in $K$. (ii) For every watermark and every student in our class, $\Omega(\log(1/\eta)/(\alpha_i H))$ tokens are necessary, where $H$ is the per-token entropy; under token mixing, $\Omega(\log(1/\beta)/\alpha_i)$ are also necessary for miss rate $\beta$. (iii) When the per-token min-entropy is large, a distortion-free watermark (the Gumbel scheme) with a tail-count detector attains these bounds up to constants, so it dilutes linearly, not quadratically. (iv) A perfect student, which reproduces the mixture of the teachers' document distributions, does not superpose the watermarks but segregates them: each document carries one full-strength watermark, no detector finds teacher $i$ in a single document with probability much above $\alpha_i$, and the total cost is linear in $1/\alpha_i$ up to a logarithm. Thus $n$ student tokens can identify $\Theta(\sqrt{n})$ equally weighted red--green teachers under token mixing, up to logarithms, against nearly $n$ for Gumbel teachers.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jiayu Li
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
