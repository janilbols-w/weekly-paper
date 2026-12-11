---
title: "VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation"
description: "Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications."
---

**评分：41/100** · LLM 高效推理 > Runtime 与内存效率 > 编译器与计算图优化

[论文原文](http://arxiv.org/abs/2612.15841v1) · [PDF](https://arxiv.org/pdf/2612.15841v1)

## 一句话摘要

Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications.

## 为什么值得关注

待编辑增强。

## 摘要原文

Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications. However, many LLM-generated designs are not synthesizable, making them unusable in chip design flows. Existing methods optimize LLMs for functional correctness or improve design quality, but do not directly fine-tune LLMs to produce synthesizable RTL, despite its importance. To bridge this gap, this work introduces VeriTune, the first synthesis-driven LLM alignment framework for RTL code gen- eration. VeriTune uses the synthesis engine as a deterministic, verifiable oracle to provide binary pass-or-fail feedback for preference alignment toward synthesizability, teaching a model the structural patterns to avoid by learning from its own synthesis failures. It further incorporates cross-model knowledge transfer to broaden this supervision beyond a single model's experience using other open-source models. We demonstrate the generalizability of VeriTune by applying it to three open-source LLMs: Qwen-2.5-7B, Qwen-2.5-Coder-7B, and Llama-3.1-8B. Experimental results show that VeriTune achieves up to 96.0% synthesis pass rate on a large-scale benchmark and 98.7% on VerilogEval, substantially outperforming existing methods.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: code generation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Saeid Rajabi, Chengmo Yang, Satwik Patnaik
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
