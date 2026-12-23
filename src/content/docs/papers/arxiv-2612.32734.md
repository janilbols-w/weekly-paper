---
title: "TrustRTL: Trustworthy RTL Code Generation Through Domain-Specific LLM Unlearning"
description: "Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](https://arxiv.org/abs/2612.32734) · [PDF](https://arxiv.org/pdf/2612.32734)

## 一句话摘要

Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation. Yet, once an RTL-specialized LLM is fine-tuned, removing the influence of specific training records remains challenging: retraining is costly, while existing unlearning methods substantially degrade RTL generation quality because they suppress design-specific content and reusable hardware description language (HDL) structures alike. To address this issue, we propose TrustRTL, a domain-specific LLM unlearning framework for RTL code generation. TrustRTL integrates (i) an abstract syntax tree (AST)-guided scaffold-semantics separation mechanism that preserves reusable hardware structures during unlearning and (ii) reference-anchored token unlearning (RATU), a residual-aware optimization strategy that selectively removes the influence of designated records while preserving model utility. Together, these components enable effective forgetting without requiring retained training data. Extensive experiments on three code LLMs, i.e., DeepSeek-Coder, Qwen2.5-Coder, and CodeLlama, show that TrustRTL effectively removes the influence of the forgotten data while preserving the compilability and functional correctness of generated RTL. Compared with existing unlearning methods, TrustRTL achieves a better trade-off between forget quality and model utility, approaching retain-only retraining.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yiwen Liang, Qiufeng Li, Shikai Wang, Weidong Cao
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
