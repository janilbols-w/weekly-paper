---
title: "Causally De-duplicated On-Policy Distillation"
description: "Distilling long-form reasoning into smaller language models is essential for affordable deployment, but standard on-policy distillation supervises every downstream disagreement, repeatedly charging one upstream error and wasting teacher computation."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.08461) · [PDF](https://arxiv.org/pdf/2612.08461)

## 一句话摘要

Distilling long-form reasoning into smaller language models is essential for affordable deployment, but standard on-policy distillation supervises every downstream disagreement, repeatedly charging one upstream error and wasting teacher computation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Distilling long-form reasoning into smaller language models is essential for affordable deployment, but standard on-policy distillation supervises every downstream disagreement, repeatedly charging one upstream error and wasting teacher computation. We aim to identify the student decision that causally governs eventual success and focus supervision there while retaining the student's own training distribution. We introduce Causally De-duplicated On-Policy Distillation (CD-OPD), which measures how teacher repairs at individual steps change final verifier success and learns a minimum-norm linear predictor over student representations to locate the highest-impact step. During training, CD-OPD applies the standard reverse-KL loss only at the predicted positive-effect step in the original student trajectory; repaired branches provide causal credit but never serve as training targets. With a Qwen3-1.7B student, CD-OPD raises average Avg@16 accuracy from 27.7% to 34.4% across eight mathematical reasoning benchmarks and average pass@1 from 52.9% to 58.2% across HumanEval+, MBPP+, and LiveCodeBench, while using 0.49 times the teacher-processed tokens and 0.73 times the training FLOPs of full OPD. These results show that causal de-duplication can improve selective distillation across mathematics, code, model scales, and model families without abandoning on-policy training.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Meijia Chen, Chen Zhao, Meimei Zhang, Xiaoyu Deng, Haoliang Zhang, Yixue Liu, Nyutian Long, Yang Lin, Xander Zhang
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
