---
title: "Where Cross-Modal Reasoning Distillation Hurts, and How to Undo It"
description: "Distilling the chain-of-thought of a text-only language model into a vision-language model is a mainstream way to strengthen multimodal reasoning."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.44510) · [PDF](https://arxiv.org/pdf/2612.44510)

## 一句话摘要

Distilling the chain-of-thought of a text-only language model into a vision-language model is a mainstream way to strengthen multimodal reasoning.

## 为什么值得关注

待编辑增强。

## 摘要原文

Distilling the chain-of-thought of a text-only language model into a vision-language model is a mainstream way to strengthen multimodal reasoning. Its two known side effects, worse perception and more hallucination, are accepted as the price of the reasoning gained. This judgment has never been tested: existing work reports only benchmark totals, which hide whether the gain is real and where the cost falls, and the tools behind these totals are themselves biased. We ask three questions: Is the gain real? Where does the cost fall, and why? Can the cost alone be removed while the reasoning is kept? We first repair two evaluation tools in wide use: the answer extractor misses concise models' answers, and the hallucination matcher under-counts hallucination. Repaired, they show no measurable gain on any of five benchmarks, while the cost is paid in full. The cost has three parts, each with its own cause and remedy. (i) Unstated answers: forcing a conclusion at inference recovers them, with no weight changed. (ii) Hallucination: mostly the cost of length, not of reasoning; a teacher with shorter traces removes it. (iii) Perception cost: it falls only on questions that require the image, because a teacher that cannot see takes away the sight the student already had. Interpolating the distilled weights back toward the original ones, with no training, recovers most of the lost accuracy while keeping most of the reasoning habit; we call this behavior-preserving interpolation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Xin Ren, Jun Huang, Yanlang Zheng
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
