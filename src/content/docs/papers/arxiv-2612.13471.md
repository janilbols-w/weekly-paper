---
title: "nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models for Maternal and Perinatal Health Prediction"
description: "Maternal and perinatal prediction in low-resource settings often has few labeled records to learn from and limited compute to deploy on."
---

**评分：46/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.13471) · [PDF](https://arxiv.org/pdf/2612.13471)

## 一句话摘要

Maternal and perinatal prediction in low-resource settings often has few labeled records to learn from and limited compute to deploy on.

## 为什么值得关注

待编辑增强。

## 摘要原文

Maternal and perinatal prediction in low-resource settings often has few labeled records to learn from and limited compute to deploy on. We present nanoMaternalPFN, a family of lightweight tabular foundation models with three configurations of 357K, 830K and 2.75M parameters, pretrained on synthetic tasks and predicting from labeled context records with frozen weights. We evaluate two Tiny checkpoints, pretrained on a generic prior and on a 70% maternal-informed prior mixture, against single-estimator TabPFN v2 on eight retrospective tasks from seven source cohorts, with 16-64 labeled records per task. Both Tiny checkpoints had AUROC close to TabPFN v2: +0.41 points for Tiny Generic (cohort-level 95% CI -3.42 to +4.23) and -0.05 points for Tiny Mix70 (95% CI -2.54 to +2.43). TabPFN v2 achieved higher observed accuracy and lower Brier score and calibration error. On the same x86-64 CPU under PyTorch, Tiny Generic ran warmed predictions in 6.01 ms versus 66.38 ms, reached a first prediction in 1.20 s versus 3.22 s, and used 283 MiB versus 527 MiB of peak memory. Run with ONNX Runtime, with predictions unchanged, it needed 0.34 s and 121 MiB from a 1.45 MB checkpoint. These results support few-label ranking at low CPU cost, not clinical risk estimation. Code and evaluation evidence: https://github.com/HELPMUMCHATBOT/nanoMaternalPFN

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Jeremiah Adepoju, Thanni Adewuyi, Qahhar Okenla, Sandra Oko-Oba, Lily Aimas-Love, Ephraim Usani, Azeemah Bayero, Abiodun Adereni
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/HELPMUMCHATBOT/nanoMaternalPFN](https://github.com/HELPMUMCHATBOT/nanoMaternalPFN)
- 阅读深度：metadata
