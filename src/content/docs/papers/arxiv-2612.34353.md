---
title: "ImmuneCoT: Learning Reasoning Immunity via Privileged On-Policy Self-Distillation"
description: "Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.34353) · [PDF](https://arxiv.org/pdf/2612.34353)

## 一句话摘要

Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance.

## 为什么值得关注

待编辑增强。

## 摘要原文

Chain-of-thought (CoT) reasoning helps large language models (LLMs) solve complex problems, yet unsafe intermediate steps can steer subsequent reasoning toward harmful assistance. We introduce ImmuneCoT, an immune-inspired on-policy self-distillation (OPSD) framework that trains recovery through controlled exposure to corrupted reasoning prefixes. A frozen teacher initialized from the same base model provides two complementary supervision signals: Recognition conditions on the infected prefix to elicit drift-aware correction, whereas Response bypasses that prefix and anchors behavior to the original request. A Base-adjusted product of experts fuses these signals into token-level targets for the student's on-policy continuations, enabling recovery without privileged triggers at inference. Auxiliary benign examples provide self-tolerance training to limit indiscriminate refusal. We evaluate Qwen3-1.7B, Qwen3-4B, and DeepSeek-R1-Distill-Llama-8B on standard safety, over-refusal, and general-capability benchmarks, and assess Qwen3-4B under H-CoT mid-reasoning hijacking. Under H-CoT, ImmuneCoT achieves a safe recovery rate of 55.5% among cases that were safe before injection. On the subset where both ImmuneCoT and STAR-1 were initially safe, ImmuneCoT leads by 26.1 percentage points. On Qwen3-4B, ImmuneCoT also reduces HarmBench attack success from 30.9% to 6.2%, keeps over-refusal below 4% on both benign benchmarks, and limits the maximum observed capability decrease to 0.4 percentage points relative to Base. On the 8B model, MATH and HumanEval scores improve, while IFEval falls by 5.9 percentage points. These findings support learning recovery from corrupted reasoning states and highlight model-specific trade-offs in general capability.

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

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Ziyan Zhang (University of Electronic Science and Technology of China), Fengnian Yu (University of Electronic Science and Technology of China), Jinxv Chen (University of Electronic Science and Technology of China), Ping Kuang (University of Electronic Science and Technology of China)
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
