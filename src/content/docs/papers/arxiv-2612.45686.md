---
title: "What Survives Preemption? Validating LLM Post-Training Recovery Across Accelerators"
description: "A preempted LLM post-training job can wait minutes for GPUs while another pool has capacity."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.45686) · [PDF](https://arxiv.org/pdf/2612.45686)

## 一句话摘要

A preempted LLM post-training job can wait minutes for GPUs while another pool has capacity.

## 为什么值得关注

待编辑增强。

## 摘要原文

A preempted LLM post-training job can wait minutes for GPUs while another pool has capacity. A checkpoint may load on available hardware even if the learner cannot tell which saved responses and teacher scores belong in its next update. We present NextUpdate, a system that validates which trainer state and in-flight work a learner can reuse in supervised fine-tuning (SFT), reinforcement learning with GRPO, and on-policy distillation. Its two-queue scheduler compares the work candidate victims could preserve, then revisits placement as pools offer capacity. An optional allocation rule checks whether the offered devices can sustain the job's original warm training rate. We evaluate NextUpdate on NVIDIA A100, H100 and GB200 GPUs, AMD MI350X, Google TPU v7 and MTIA Iris, with models up to 35B parameters. SFT met its quality targets on all four accelerator families. In five matched SFT restarts, one MI350X sustained 1.40 to 1.71 times the warm rate of one H100. In four paired H100 restarts, reusing completed rollouts shortened the mean time to train on all 64 outstanding groups by 28% relative to regeneration on the same engine. In three five-minute SFT trials with inputs prestaged and the home GPU unavailable for the first half, moving completed 48 updates versus 16 by waiting in each trial.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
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

- 作者：Loki Chen, Li Han, Tianyi Chen, Gregory B. Rehm, Hongye Xie, Song Yang, Mingfu Liang, Tej Choudhary, Xi Liu
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
