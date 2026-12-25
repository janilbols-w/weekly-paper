---
title: "Train on the Grid You Ship: Quantization-Aware Scale Training for Exact, Code-Preserving Export of Native 4-bit LLMs"
description: "Open-weight LLMs increasingly ship directly in native 4-bit microscaling formats such as NVFP4 and MXFP4, often without full-precision weights."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2609.04526) · [PDF](https://arxiv.org/pdf/2609.04526)

## 一句话摘要

Open-weight LLMs increasingly ship directly in native 4-bit microscaling formats such as NVFP4 and MXFP4, often without full-precision weights.

## 为什么值得关注

待编辑增强。

## 摘要原文

Open-weight LLMs increasingly ship directly in native 4-bit microscaling formats such as NVFP4 and MXFP4, often without full-precision weights. Adapting only the per-block scales preserves the vendor's 4-bit codes, but native formats store scales on a fixed 8-bit grid. Because most learned scale updates are smaller than half a grid step, nearest rounding at export can erase much of what was learned. We propose quantization-aware scale training (QAST), which rounds updated scales onto the format's native grid in every forward pass so that the exported checkpoint matches the trained model bit for bit with every code preserved. We also introduce Scale-QLoRA, a low-rank correction to the block-scale plane that adapts a native release without full-precision weights and approaches full-precision LoRA with far fewer trainable parameters. Across dense and mixture-of-experts models up to 284B parameters, naive nearest-rounding export can lose much of the fine-tuning gain on fine NVFP4 scale grids (with smaller losses on power-of-two MXFP4 grids), whereas QAST exports are exact and allow task versions to switch in milliseconds by rewriting only the scale plane.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: microscaling, quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Tung-Ling Li, Jiale Huang, Lee-Chi Wang, Janaki Ram Gotei
- 发布：2026-09-07；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
