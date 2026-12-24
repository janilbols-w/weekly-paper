---
title: "FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning"
description: "Open vision-language models (VLMs) show strong performance and generalization as robot policies on embodied benchmarks such as LIBERO, LIBERO-Pro, RoboDojo, and RoboLab-120."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.36461) · [PDF](https://arxiv.org/pdf/2612.36461)

## 一句话摘要

Open vision-language models (VLMs) show strong performance and generalization as robot policies on embodied benchmarks such as LIBERO, LIBERO-Pro, RoboDojo, and RoboLab-120.

## 为什么值得关注

待编辑增强。

## 摘要原文

Open vision-language models (VLMs) show strong performance and generalization as robot policies on embodied benchmarks such as LIBERO, LIBERO-Pro, RoboDojo, and RoboLab-120. However, they often think too much: more than 3,200 reasoning tokens per decision on average, which leads to over 4 s of latency per action even when served on a GB300. In this report, we present FlashRobo, a general framework that lets an open VLM policy reason and act in near real time. FlashRobo has three components: a post-training recipe for efficient reasoning, a recipe for training a dedicated draft model for multi-token prediction, and a decode megakernel extended to two GPUs. Post-training cuts the generated tokens per episode to 0.66x those of the base policy while raising the success rate by 4.4 points, both on average over four benchmarks and two budgets, the draft model raises the acceptance length from 3.2 to 4.06, and the megakernel runs a decoding step in 4.6 ms against 8.2 ms for SGLang. Together, they bring the thinking time per LIBERO decision from 18.2 s to 1.3 s: the VLM policy runs at about 1 Hz, and half of its decisions on LIBERO take under 0.75 s with full chains of thought. We release the whole pipeline, so that it can be applied to any open VLM.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Xiyuan Yang, Lingjie Chen, Pinxin Liu, Shentao Yang, Tianxin Wei, Chenyue Li, Xuying Ning, Yuejia Li, Jing Lyu, Jianshu Zhang, Bingxuan Li, Rui Pan, Hanghang Tong, Jingrui He, Zhenyu Liao
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
