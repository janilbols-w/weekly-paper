---
title: "Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule"
description: "Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.36359) · [PDF](https://arxiv.org/pdf/2612.36359)

## 一句话摘要

Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up.

## 为什么值得关注

待编辑增强。

## 摘要原文

Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up. Recent work proposes better statistical tests for this keep-or-discard decision. We argue that the first problem is that nobody measures how noisy the score is, and we measure it in four ways. First, we re-run one production LLM distillation-and-quantization pipeline, unchanged, thirty times in each of sixteen settings (480 runs): run-to-run spread varies 3.7-fold across settings, and the improvement the pipeline's own authors were chasing cannot be distinguished from this noise. Second, we read the source code of 26 systems: sixteen of eighteen deployed agent loops keep a change after a single run, and none enforces a noise estimate in code. Third, we replay eleven decision rules on the measured runs. A five-run Welch t-test reaches 0.180 power at half a standard deviation where the best valid e-process we tried reaches 0.099, and under a true null with unequal variances it averages 0.047 false-accept (nominal 0.05); taking an external noise estimate from three runs breaks the corrected e-process in eleven of sixteen settings. Fourth, we evaluate the same frozen weights 3,627 times on seven NVIDIA GPU models. Scores move in whole questions, two GPUs that are each perfectly repeatable still disagree by twenty, and running inputs one at a time removed the drift in the four cases we tested. Finally, when we replay a hundred decisions, even Welch accepts falsely at least once in about half of loops. We recommend three things. Before trusting any comparison, re-run the unchanged pipeline at least ten times on the hardware the loop will use, to learn how much the score moves on its own. Decide with a test that estimates the noise from the runs themselves, such as a Welch t-test, rather than one handed a noise level from outside. Report a loop's gain only from runs taken after it stops.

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

- 作者：Brian Jalaian, Venkat R. Dasari
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
