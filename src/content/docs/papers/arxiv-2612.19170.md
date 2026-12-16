---
title: "Hardware Hallucinations: When Code Agents Fabricate Hardware Facts"
description: "Code agents are increasingly used to generate architecture-specific code such as GPU kernels and SIMD implementations."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.19170) · [PDF](https://arxiv.org/pdf/2612.19170)

## 一句话摘要

Code agents are increasingly used to generate architecture-specific code such as GPU kernels and SIMD implementations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Code agents are increasingly used to generate architecture-specific code such as GPU kernels and SIMD implementations. However, their effectiveness is limited by the insufficient hardware knowledge encoded in foundation models. In these scenarios, foundation models frequently fabricate hardware properties when making hardware claims, while existing compiler- or unit-test-based approaches may fail to detect such errors, as incorrect hardware claims may neither violate compilation rules nor trigger observable failures under testing. Consequently, such claims are often discovered only after subsequent code generation has been built upon them, leading to costly but unnecessary token consumption during self-evolving repair. We observe that, unlike software bugs that require iterative refinement, hardware-related errors can be efficiently addressed through timely input of verified hardware knowledge into the claims. However, retrieval-augmented generation (RAG) is often triggered reactively after failures occur, and its queries can be guided by hallucinated assumptions, resulting in untimely and inefficient knowledge input. We first propose Hardware Hallucination, a systematic categorization of hardware-related agentic hallucinations, enabling efficient identification and retrieval of relevant hardware facts. Based on this, we propose Selective Fact Grounding (SFG), which monitors the agent workflow, selects high-risk hardware claims by measured risk, and injects verified hardware knowledge when it detects a conflict, reducing the erroneous claims that propagate into subsequent code and thereby reducing token consumption. Evaluations on Claude Code with multiple state-of-the-art foundation models show that SFG achieves up to 76.3% reduction of token consumption relative to test-and-fix, at comparable pass rates and with no significant speedup difference on jointly passed tasks.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yongjie Qian, Ke Gao, Yize Wu, Ling Li
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
