---
title: "What Matters When Distilling a Chest X-Ray Foundation Model into Compact Students? Transformer-to-Mamba and Transformer-to-CNN Distillation under Teacher-Familiar and Unseen Cohorts"
description: "Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.35144) · [PDF](https://arxiv.org/pdf/2612.35144)

## 一句话摘要

Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear.

## 为什么值得关注

待编辑增强。

## 摘要原文

Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: teacher-unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distillation (Clean-KD), patient-bank Fourier amplitude mixing with view-matched teacher targets (PB-FKD), and three-seed control experiments (No-KD, Photometric Jitter, Fourier + Clean Teacher, Random-Donor FDA), alongside three-seed ResNet-50 KD and native 518^2 teacher evaluation. Five findings emerge: (1) Clean-KD improves mean AUROC over No-KD on all five teacher-familiar panels (+0.85 to +2.44 pp) and raises VinDr AP (+4.08 pp), while lowering VinDr 3-seed LRAP (0.716 -> 0.645) and Macro>=30 AUROC (0.881 -> 0.871); (2) view-matched teacher targets improve mean AUROC over clean teacher targets on all six panels (+0.29 to +0.62 pp); (3) PB-FKD yields small, endpoint-specific shifts over Clean-KD on both backbones, and simpler Photometric Jitter exceeds PB-FKD on NIH and both manual and automatic MIMIC panels; (4) ResNet-50 outperforms MedMamba-S on 5 of 6 panels (+0.8 to +3.1 pp AUROC, smallest on unseen VinDr), and native 518^2 teacher evaluation rules out 224^2 downsampling as the cause of low teacher BRAX AUROC; and (5) MedMamba-S uses fewer parameters and GFLOPs than ResNet-50 and ConvNeXt-T, but is 2.8-3.9x slower on GPU and 23.2-24.0x slower on single-thread CPU at batch size 1. Overall, when distilling CXR foundation models under short budgets, target-view consistency and backbone choice matter far more than complex Fourier mixing.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
