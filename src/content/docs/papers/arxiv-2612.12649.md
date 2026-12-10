---
title: "RADI: Reasoning Anchor Guided Implicit Chain-of-Thought Distillation for Conversational Stance Detection"
description: "Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through contextual and pragmatic cues across multiple conversational turns."
---

**评分：49/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12649) · [PDF](https://arxiv.org/pdf/2612.12649)

## 一句话摘要

Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through contextual and pragmatic cues across multiple conversational turns.

## 为什么值得关注

待编辑增强。

## 摘要原文

Conversational stance detection (CSD) remains challenging as targets are often referenced indirectly, while stances are implicitly conveyed through contextual and pragmatic cues across multiple conversational turns. Although the Chain-of-Thought (CoT) prompt enables large language models (LLMs) to perform multi-step reasoning, unconstrained reasoning may fail to follow the structured decision process required by CSD. Moreover, explicit rationale generation incurs substantial inference overhead. To this end, we propose RADI, a Reasoning Anchor guided implicit CoT DIstillation framework for CSD. We first design a structured CoT prompt that decomposes CSD into three reasoning stages to guide a teacher LLM in producing task-aligned rationales. From quality-filtered teacher outputs, we extract hidden states at the boundaries of the three reasoning stages and the final answer position as four compact reasoning anchors. We then align these anchors with progressively deeper student layers, transferring stage-wise reasoning and final decision information into the student's internal representations. Together with output-level logit distillation and ground-truth label supervision, this approach enables the student to predict stances directly without generating explicit rationales at inference time. Extensive experiments on the MT-CSD and C-MTCSD datasets demonstrate that RADI outperforms baselines in in-target stance detection and achieves competitive performance in cross-target scenarios, highlighting its generalization to unseen targets while eliminating inference-time CoT overhead. Code is available at https://github.com/HFUT-ACCLab/RADI-CSD.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Kunjie Qian, Hui Ma, Xiaodong Zhang, Jinpeng Hu, Zenglin Shi
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/HFUT-ACCLab/RADI-CSD](https://github.com/HFUT-ACCLab/RADI-CSD)
- 阅读深度：metadata
