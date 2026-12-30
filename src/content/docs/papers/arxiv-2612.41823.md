---
title: "Will It Flip? Single-Run Detection of Answer Flips in Greedy LLM Inference"
description: "Repeated greedy inference with a large language model need not return the same answer."
---

**评分：42/100** · LLM 高效推理 > Serving 与分布式推理 > Batching 与请求调度

[论文原文](https://arxiv.org/abs/2612.41823) · [PDF](https://arxiv.org/pdf/2612.41823)

## 一句话摘要

Repeated greedy inference with a large language model need not return the same answer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Repeated greedy inference with a large language model need not return the same answer. Dynamic batching changes the order of non-associative floating-point reductions, and when the leading token candidates are nearly tied, the resulting perturbation can send a generation down a different path to a different final answer. This answer flipping is well documented but nearly invisible in aggregate accuracy, and the standard remedy, batch-invariant inference, must be applied to every query and slows all of them down. We introduce single-run flip detection, the task of identifying from one inference run the answers that would change if the query were run again. We measure each question's flip probability, the chance that two independent executions disagree. Likely causes of flipping, such as question ambiguity, question difficulty and low model confidence, each explain it only partly. We therefore compare single-run predictors that draw on the prompt, the reasoning trace and the model's hidden states. A simple probe on the final hidden state predicts flip probability best on average across four models and six benchmarks with discrete final answers, suggesting that a single run carries useful signal about which answers will change. Detection makes inference cheaper and more accurate, and evaluation more reliable. Among the 10% of questions the probe scores highest, flips are 3.5 times as frequent as in the full benchmark. On MMLU, re-running only the highest-scored questions with batch-invariant kernels halves the mean flip probability at 17% added latency, and giving them a 20% self-consistency budget recovers 47% of the oracle accuracy gain.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: dynamic batching
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Qitao Tan, KL Navaneet, Joymallya Chakraborty, Kushal Kumar, Nicolas Dormont, Abhishek Dan, Vidit Bansal
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
