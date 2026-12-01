---
title: "Closed-Loop Multi-Stage Construction for Intelligent Radio Maps"
description: "Intelligent radio maps (IRMs) provide fine-grained spatial--spectral awareness for wireless network planning, spectrum sharing, and interference management."
---

**评分：38/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.34952) · [PDF](https://arxiv.org/pdf/2611.34952)

## 一句话摘要

Intelligent radio maps (IRMs) provide fine-grained spatial--spectral awareness for wireless network planning, spectrum sharing, and interference management.

## 为什么值得关注

待编辑增强。

## 摘要原文

Intelligent radio maps (IRMs) provide fine-grained spatial--spectral awareness for wireless network planning, spectrum sharing, and interference management. However, practical IRM construction in large-scale urban environments remains challenging due to sparse measurements, complex propagation effects, diverse 3D city morphologies, and limited computing resources. To address these issues, this paper proposes a closed-loop multi-stage framework for multi-scale 3D IRM construction in urban cities. In the initial stage, physics-aware environmental priors and sparse sensing measurements are integrated into a hybrid-conditioned diffusion transformer to generate a coarse IRM with uncertainty feedback. In iterative stages, an uncertainty-guided active sensing mechanism selects informative candidates based on an attention network, while newly acquired measurements are recursively incorporated into the inference step. A knowledge-distillation strategy is further introduced to reduce inference complexity and realize progressive IRM refinement with high computational efficiency. Moreover, we develop a comprehensive spectrum dataset covering diverse urban morphologies, height-aware blockages, mobile transmitters, and different receiver conditions. Extensive experiments show that the proposed framework outperforms representative baselines in inference accuracy, sensing-efficiency gain, and robustness, providing a practical real-time solution.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Chengxi Li, Wei Gong, Minghui Liwang, Li Li, Baoxian Zhang, Cheng Li, Jie Chen
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
