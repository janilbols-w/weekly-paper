---
title: "Evaluating Sovereign Enterprise Language Models with Ontology-Guided Distillation and Contextuality Auditing"
description: "For enterprise language models that must run within a tenant's perimeter, evaluation must distinguish use of domain knowledge from sensitivity to how a decision is elicited."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2607.11948) · [PDF](https://arxiv.org/pdf/2607.11948)

## 一句话摘要

For enterprise language models that must run within a tenant's perimeter, evaluation must distinguish use of domain knowledge from sensitivity to how a decision is elicited.

## 为什么值得关注

待编辑增强。

## 摘要原文

For enterprise language models that must run within a tenant's perimeter, evaluation must distinguish use of domain knowledge from sensitivity to how a decision is elicited. We examine these questions in two pilots. First, we adapt a Qwen3.6-27B student locally through supervised fine-tuning and direct preference optimization. With the same task-specific ontology slice supplied to both models, the student and GPT-5 at minimal reasoning effort each mention at least one target term on 36 of 40 held-out Vietnamese financial tasks. The paired bootstrap 95% interval for the difference in term-hit rates is [-10,+10] percentage points. Copying the question alone earns 26 of 40 hits. The comparison leaves the effect of training and statistical equivalence unresolved. Second, we apply a Contextuality-by-Default audit to repeated decisions on synthetic enterprise tasks using separate Qwen and Gemma endpoints. After correcting marginal disturbance on the expectation scale, the estimated contextuality degree is zero in all eight groups at each endpoint. Some groups still show substantial marginal shifts. Together the pilots document two ways an evaluation can overstate its result, by crediting a term mention as correct domain reasoning or by attributing prompt-dependent marginal shifts to residual contextuality.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Thanh Luong Tuan
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
