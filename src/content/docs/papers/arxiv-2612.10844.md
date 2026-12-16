---
title: "IPD: Iterative-Prompt Distillation for Online Domain Adaptation"
description: "Adapting a general-purpose language model to a vertical domain under tight budgets forces a trade-off: prompt optimization refines input instructions while keeping weights frozen and inflating test-time prompts, whereas online RL such as GRPO fixes the prompt and relies on sparse rewards over costly output rollouts."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10844) · [PDF](https://arxiv.org/pdf/2612.10844)

## 一句话摘要

Adapting a general-purpose language model to a vertical domain under tight budgets forces a trade-off: prompt optimization refines input instructions while keeping weights frozen and inflating test-time prompts, whereas online RL such as GRPO fixes the prompt and relies on sparse rewards over costly output rollouts.

## 为什么值得关注

待编辑增强。

## 摘要原文

Adapting a general-purpose language model to a vertical domain under tight budgets forces a trade-off: prompt optimization refines input instructions while keeping weights frozen and inflating test-time prompts, whereas online RL such as GRPO fixes the prompt and relies on sparse rewards over costly output rollouts. This paper introduces Iterative-Prompt Distillation (IPD), an input-side online learning framework that turns evolving textual guidance into lightweight LoRA updates. Rather than exploring in output space, IPD revises concise rules and demonstrations from student errors; conditioned on this guidance, a frozen copy of the model acts as a teacher only on mistakes, exposing a dense token-level signal distilled into LoRA before all guidance is discarded at deployment. A first-order Taylor analysis confirms consistently positive gain where 1-bit RL rewards are noisy. Across six benchmarks on Qwen3-0.6B and Qwen3.5-4B, IPD lifts three-domain accuracy by 13-15% with zero inference overhead, matches GRPO in half the time with 4.6-5.3x fewer rollouts, and improves downstream fine-tuning.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yuhang Wu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
