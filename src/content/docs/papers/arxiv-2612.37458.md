---
title: "Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization"
description: "Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version."
---

**评分：49/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2612.37458) · [PDF](https://arxiv.org/pdf/2612.37458)

## 一句话摘要

Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem in CUDA kernel optimization, where the objective is physical, late gains amount to fractions of a percent, and spurious gains leave measurable traces. We present Lightspeed, an agentic kernel optimizer that treats the evaluator as part of the system under design. Lightspeed pins GPU clocks, accepts a change only after an interleaved paired comparison with a 3-sigma test, checks outputs against a float64 reference, restores device state before each reference run, and isolates every agent call in a sandbox. A language model steers a tree search over kernels, and each round targets the workload on which the parent kernel is slowest, with up to three separately judged edits that are recombined by code ownership. We also catalogue ten ways in which feedback was distorted during development, together with the safeguard that each one prompted. On a VAE ResNet block from SOL-ExecBench (20 workloads, RTX 5090), none of 15 comparisons of a kernel with itself was accepted, and searches steered by MCTS, combined with several manual edits, produced a kernel 2.14x faster than the fastest PyTorch implementation we could construct. In a later batch steered by a language model and seeded mostly with published kernels, six-hour searches outperformed the PyTorch reference on all 14 problems, by 4.24x in geometric mean. The search improves kernels rather than itself. We argue that such safeguards are a precondition for systems that do modify themselves, and we identify the experiments needed to test this claim.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 22 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: cuda kernel, kernel optimization
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Sicheng Zhao
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
