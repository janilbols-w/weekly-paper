---
title: "Diversity-Aware Reverse Kullback-Leibler Divergence for Large Language Model Distillation"
description: "Reverse Kullback-Leibler (RKL) divergence has recently emerged as the preferred objective for large language model (LLM) distillation, consistently outperforming forward KL (FKL), particularly under large vocabularies and significant teacher-student capacity mismatch, where RKL focuses learning on dominant modes rather than enforcing dense alignment."
---

**评分：46/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2604.00223) · [PDF](https://arxiv.org/pdf/2604.00223)

## 一句话摘要

Reverse Kullback-Leibler (RKL) divergence has recently emerged as the preferred objective for large language model (LLM) distillation, consistently outperforming forward KL (FKL), particularly under large vocabularies and significant teacher-student capacity mismatch, where RKL focuses learning on dominant modes rather than enforcing dense alignment.

## 为什么值得关注

待编辑增强。

## 摘要原文

Reverse Kullback-Leibler (RKL) divergence has recently emerged as the preferred objective for large language model (LLM) distillation, consistently outperforming forward KL (FKL), particularly under large vocabularies and significant teacher-student capacity mismatch, where RKL focuses learning on dominant modes rather than enforcing dense alignment. However, RKL introduces a structural limitation that drives the student toward overconfident predictions. We first analyze RKL by decomposing its gradients into target and non-target components, and show that non-target gradients consistently push the target logit upward even when the student already matches the teacher, thereby reducing output diversity. Also, RKL provides weak supervision over non-target classes, leading to poor tail alignment. We thus propose diversity-aware RKL (DRKL), which removes this gradient effect and strengthens non-target supervision while retaining the optimization benefits of RKL. Experiments across datasets and model families show that DRKL consistently outperforms FKL, RKL, and other strong distillation objectives, achieving a superior fidelity-diversity trade-off. Our code is available at https://github.com/lhchau/drkl-diversity-aware-kl.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Hoang-Chau Luong, Dat Ba Tran, Lingwei Chen
- 发布：2026-11-30；更新：2026-11-30
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/lhchau/drkl-diversity-aware-kl](https://github.com/lhchau/drkl-diversity-aware-kl)
- 阅读深度：metadata
