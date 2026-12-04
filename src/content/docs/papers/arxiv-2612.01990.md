---
title: "RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding"
description: "Self-speculative decoding accelerates large language model inference with a low-cost drafter derived from the target model, avoiding separate training, storage, and deployment."
---

**评分：42/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.01990) · [PDF](https://arxiv.org/pdf/2612.01990)

## 一句话摘要

Self-speculative decoding accelerates large language model inference with a low-cost drafter derived from the target model, avoiding separate training, storage, and deployment.

## 为什么值得关注

待编辑增强。

## 摘要原文

Self-speculative decoding accelerates large language model inference with a low-cost drafter derived from the target model, avoiding separate training, storage, and deployment. Existing methods mainly target dense models and skip whole layers or modules, underusing the expert-level sparsity of mixture-of-experts models. Moreover, their speedup potential often diminishes as batch size grows. The key challenge is therefore to construct training-free sparse draft paths for MoE LLMs that adapt to both input context and speculative-round dynamics. We present RIVET, a training-free and lossless self-speculative decoding framework for MoE LLMs. RIVET constructs sparse draft paths through a three-level decision hierarchy: historical verifier feedback identifies low-impact FFN layers for later-round skipping, router statistics assign per-layer expert budgets, and router scores select the active experts. The full target model verifies these drafts with the standard speculative acceptance rule, preserving its output distribution. We evaluate RIVET across diverse generation tasks using end-to-end wall-clock measurements. RIVET achieves up to $1.55\times$ speedup over vanilla MoE autoregressive decoding and retains a larger fraction of its batch-one speedup as batch size increases.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yunhao Wang, Hongyu Zhao, Zhenjia Mo, Zihao Qiu, Yong Zhao
- 发布：2026-12-01；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
