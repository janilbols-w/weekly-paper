---
title: "AdaExplore: Failure-Driven Adaptation and Diversity-Preserving Search for Efficient Kernel Generation"
description: "Recent large language model (LLM) agents have shown promise in using execution feedback for test-time adaptation."
---

**评分：50/100** · LLM 高效推理 > Runtime 与内存效率 > Kernel 与算子融合

[论文原文](https://arxiv.org/abs/2604.16625) · [PDF](https://arxiv.org/pdf/2604.16625)

## 一句话摘要

Recent large language model (LLM) agents have shown promise in using execution feedback for test-time adaptation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Recent large language model (LLM) agents have shown promise in using execution feedback for test-time adaptation. However, robust self-improvement remains far from solved: most approaches still treat each problem instance independently, without accumulating reusable knowledge. This limitation is particularly pronounced in domain-specific languages such as Triton, which are underrepresented in LLM pretraining data. Their strict constraints and non-linear optimization landscape further make naive generation and local refinement unreliable. We propose AdaExplore, an agent framework that enables self-improvement via accumulated execution feedback for performance-critical kernel code generation through two complementary stages: failure-driven adaptation and diversity-preserving search, jointly improving correctness and optimization performance without additional fine-tuning or external knowledge. In the adaptation stage, the agent synthesizes tasks and converts recurring failures into a reusable memory of validity rules, helping subsequent generations remain within the feasible set. In the search stage, the agent organizes candidate kernels as a tree and alternates between small local refinements and larger structural regeneration, allowing it to explore the optimization landscape beyond local optima. Experiments on kernel runtime optimization benchmarks validate these gains: AdaExplore achieves $2.90 \pm 0.22\times$ and $1.70 \pm 0.16\times$ mean speedups over three runs on KernelBench Level-2 and Level-3, respectively, within 100 steps and using GPT-5-mini, and continues to improve with additional computation. Our implementation is publicly available at https://github.com/StigLidu/AdaExplore.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kernel generation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Weihua Du, Jingming Zhuo, Yixin Dong, Andre Wang He, Weiwei Sun, Zeyu Zheng, Manupa Karunaratne, Ivan Fox, Tim Dettmers, Tianqi Chen, Yiming Yang, Sean Welleck
- 发布：2026-09-09；更新：2026-12-16
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/StigLidu/AdaExplore](https://github.com/StigLidu/AdaExplore)
- 阅读深度：metadata
