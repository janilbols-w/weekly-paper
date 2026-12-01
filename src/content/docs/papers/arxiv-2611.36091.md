---
title: "TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models"
description: "TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.36091) · [PDF](https://arxiv.org/pdf/2611.36091)

## 一句话摘要

TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models.

## 为什么值得关注

待编辑增强。

## 摘要原文

TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models. However, this kind of TTS-synthetic SFT treats TTS models only as offline teachers and provides no feedback on the student's online generation, leaving the student's on-policy acoustic errors such as flattened emotion, unstable speaking rate, and inappropriate loudness uncorrected. We propose TAPD, a TTS-guided acoustic policy distillation framework that uses a frozen controllable TTS model as a lightweight acoustic teacher for speech LLM (student) post-training. After each student rollout, TAPD evaluates the cumulative speech prefix at each audio-chunk boundary and assigns the tail-region teacher-forcing NLL associated with the newly appended chunk as localized feedback. This feedback is mapped to the student's audio-token policy without requiring shared tokenization, output space, or teacher logits, enabling heterogeneous acoustic distillation. Experiments on multiple paralinguistic dimensions with two TTS teachers show that TAPD consistently achieves the best student-side average instruction-following rate. It outperforms matched TTS-synthetic SFT by 5.53 and 5.06 percentage points under the two teacher settings, respectively. Score validation and ablation studies further confirm the effectiveness of TTS-derived acoustic feedback, chunk-level credit assignment, and selective distillation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tianyu Peng, Yingzhuo Deng, Jiajun Zhang
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
