---
title: "REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches"
description: "Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146)

## 一句话摘要

Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost.

## 为什么值得关注

待编辑增强。

## 摘要原文

Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost. Sparse attention and cache reuse reduce this cost; adapting models to these approximate states helps preserve generation quality. We propose REPRISE, which distills a frozen dense teacher into a student using sparse attention and reused caches. Selective replay exploits generation refreshes that overwrite historical generation KV, rebuilding only the cache computations required by selected predictions so later losses train prompt-cache construction. Inference combines sparse prompt attention with separate prompt and generation refresh schedules. We evaluate UltraLLaDA-8B on RULER and LongBench V1/V2. Under shared parallel decoding, REPRISE achieves 5.05$\times$ and 1.55$\times$ complete-generation speedups over Dual Cache on RULER 32K and LongBench V1 subsets, respectively, with an 8.59-point RULER score gain. In matched later-block tests with fixed trajectories and identical selected losses, selective replay matches the gradients of activation-checkpointed full-history reconstruction using only 8.7-17.6% of its update time and 22.4-46.6% of its peak GPU memory. REPRISE is available at https://anonymous.4open.science/r/REPRISE-1454/.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Qian Xu, Feng Zhang, Wenhao Li, Yuhao Shen, Jinyang Wu, Yifei Xia, Haofeng Xu, Kun Chen, Jun Zhang, Mengsi Lyu, Zhou You, Ruidi Zhu, Lingxiao Wang, Tiezhu Gao, Yonghua Lin, Zhuo Chen, Xiaoyong Du
- 发布：2026-12-22；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
