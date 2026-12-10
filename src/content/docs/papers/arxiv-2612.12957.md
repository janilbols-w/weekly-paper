---
title: "Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving"
description: "Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957)

## 一句话摘要

Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent.

## 为什么值得关注

待编辑增强。

## 摘要原文

Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware combinations, overlooking opportunities for deployment-specific optimization. To this end, we introduce QScientist, the first fully automated agentic framework that discovers novel quantization schemes specialized to the deployment at hand and co-designs quantization with its underlying GPU kernels to fully leverage native hardware primitives. Without human intervention, QScientist surpasses the Pareto frontier of SoTA quantization methods on different downstream benchmarks, and consistently discovers genuinely novel quantization strategies across diverse GPU-model pairs. For instance, in a 4-hour exploration, QScientist discovers quantization schemes that, at matching downstream accuracy, outperform SoTA MACaQ by 1.26$\times$ on the RTX PRO 6000 and NVIDIA's NVFP4 by 1.23$\times$ on the H200 served with vLLM. QScientist enables practitioners to automatically obtain deployment-specific quantization schemes, without having to rely on generic solutions or costly manual co-design. More broadly, our results highlight the potential of autonomous agents to optimize critical infrastructure components, such as LLM serving quantization, showcasing the full RSI (Recursive Self-Intelligence) potential of these agents.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 8 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, Yiren Zhao
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
