---
title: "E-SMAD: A Simple yet Effective Ensemble of Student Models for Adversarial Defense"
description: "Deep Neural Networks (DNNs) are vulnerable to carefully crafted adversarial examples (AEs) that can cause incorrect predictions, posing serious security risks."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2611.41272) · [PDF](https://arxiv.org/pdf/2611.41272)

## 一句话摘要

Deep Neural Networks (DNNs) are vulnerable to carefully crafted adversarial examples (AEs) that can cause incorrect predictions, posing serious security risks.

## 为什么值得关注

待编辑增强。

## 摘要原文

Deep Neural Networks (DNNs) are vulnerable to carefully crafted adversarial examples (AEs) that can cause incorrect predictions, posing serious security risks. While knowledge distillation has been explored as a defense, single-model distillation often suffers from limited robustness. In this paper, we propose E-SMAD (Ensemble of Student Models for Adversarial Defense), a defense method that distills a teacher into multiple student models using label-wise temperature scaling. By assigning different temperatures to non-ground-truth classes, each student learns complementary decision boundaries, and their ensemble stabilizes predictions. We evaluate E-SMAD on MNIST, Fashion-MNIST, and CIFAR-10 under FGSM, BIM, PGD, and C&W attacks. Experimental results demonstrate that E-SMAD reduces attack success rates (ASR) across multiple attacks while maintaining high clean accuracy. Besides, E-SMAD demonstrates strong robustness across different datasets and attack methods compared with competing defense methods. By combining structured knowledge distillation with ensemble inference, E-SMAD provides a simple and effective defense method for security-critical AI applications.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Muhammad Luqman Naseem, Yamin Hu, Yujiang Liu, Zhijian Chen, Wenjian Luo
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
