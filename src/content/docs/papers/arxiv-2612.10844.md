---
title: "IPD: Iterative-Prompt Distillation for Online Domain Adaptation"
description: "Adapting a language model under a tight compute budget typically forces a choice between prompt optimization, which freezes weights and carries long searched instructions into every inference call, and online RL such as GRPO, which updates weights under a fixed prompt but requires costly multi-rollout exploration from binary rewards."
---

**评分：44/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.10844) · [PDF](https://arxiv.org/pdf/2612.10844)

## 一句话摘要

Adapting a language model under a tight compute budget typically forces a choice between prompt optimization, which freezes weights and carries long searched instructions into every inference call, and online RL such as GRPO, which updates weights under a fixed prompt but requires costly multi-rollout exploration from binary rewards.

## 为什么值得关注

待编辑增强。

## 摘要原文

Adapting a language model under a tight compute budget typically forces a choice between prompt optimization, which freezes weights and carries long searched instructions into every inference call, and online RL such as GRPO, which updates weights under a fixed prompt but requires costly multi-rollout exploration from binary rewards. We introduce Iterative-Prompt Distillation (IPD), an online self-distillation framework that internalizes evolving textual guidance into LoRA weights and discards all guidance at deployment. At each step, the student generates one rollout under a 6-token default prompt. Whenever it errs, a frozen snapshot of the same model conditioned on an evolving textual playbook or per-query feedback runs a single greedy pass to provide verified token-level supervision via a three-term KL loss. Across seven benchmarks on Qwen3-0.6B and Qwen3.5-4B, IPD raises three-domain accuracy by 13-15% with zero test-time prompt overhead, matches GRPO in half the time using 4.5-5.4x fewer rollouts, and matches one-round GEPA distillation at 15.9x lower cost, while aiding low-epoch SFT and surpassing GRPO at 2.8x lower cost on gold-free IFEval.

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
- 发布：2026-12-15；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
