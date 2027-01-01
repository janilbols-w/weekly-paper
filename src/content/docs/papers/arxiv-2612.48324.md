---
title: "Learning from Failures: Verified Edit Distillation for Diffusion Language Models"
description: "Post-training of diffusion language models usually trains the model to reconstruct a complete correct response."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.48324) · [PDF](https://arxiv.org/pdf/2612.48324)

## 一句话摘要

Post-training of diffusion language models usually trains the model to reconstruct a complete correct response.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training of diffusion language models usually trains the model to reconstruct a complete correct response. Learning from a correction of the model's own failed output is harder, because the correction usually differs from the failure in length. Standard masked SFT supervises tokens at fixed positions, so it must treat the correction as a whole new response and cannot express which tokens to keep and which to change. We propose Verified Edit Distillation (VEDI), a post-training method that uses execution-verified teacher repairs of the model's own failed programs. VEDI aligns each failure with its repair, accounting for insertions and deletions, and trains one backbone to predict where to edit and to reconstruct only the edited region. Inference uses the original sampler, with no teacher or repair stage. We evaluate VEDI on four diffusion language models, two variable-length (FlexMDM 8B, DreamOn 7B) and two fixed-length (Dream-Coder 7B, DiffuCoder 7B). On the variable-length models, VEDI improves over Base on all five benchmarks, by up to 12.7 HumanEval+ points. Trained on the same failures and repairs, VEDI exceeds full-rewrite SFT by 6.3 and 5.0 HumanEval+ points, respectively, and matches or exceeds it on MBPP+. On the fixed-length models, VEDI is again the best trained method on all five benchmarks. Controlled comparisons indicate that the gain depends on a real student failure, an edit target written for that failure, and edit-location supervision that reaches the shared backbone. Code is available at https://github.com/oy6uns/vedi.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Sungho Bae, Hyunwoo Park
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/oy6uns/vedi](https://github.com/oy6uns/vedi)
- 阅读深度：metadata
