---
title: "An Evaluation of the Universal Brain Model on the EEG-FM-Compass Benchmark"
description: "The Universal Brain Model (UBM) was pretrained on brain recordings from five modalities."
---

**评分：41/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.20103) · [PDF](https://arxiv.org/pdf/2612.20103)

## 一句话摘要

The Universal Brain Model (UBM) was pretrained on brain recordings from five modalities.

## 为什么值得关注

待编辑增强。

## 摘要原文

The Universal Brain Model (UBM) was pretrained on brain recordings from five modalities. Its utility for electroencephalography (EEG) decoding depends on how well its representations transfer across acquisition systems, task paradigms, and calibration protocols. To our knowledge, this is the first independent systematic evaluation of UBM-Base for EEG decoding. Using EEG-FM-Compass, we evaluated the publicly released checkpoint on 13 datasets spanning nine paradigms. We compared full fine-tuning and linear probing for UBM-Base and REVE-Base on identical partitions and retained the published scores for 20 other methods. We ranked models by their better score in each setting when both strategies were available. Among 14 EEG foundation models, UBM-Base achieved the best mean rank in both cross-subject (2.92) and within-subject few-shot evaluation (3.00). Among all 22 methods, UBM-Base ranked first overall (mean rank 5.88), first in cross-subject evaluation, and third in few-shot evaluation. For UBM-Base, full fine-tuning outperformed linear probing in 19 of 25 settings. On six classification datasets, we compared the frozen pretrained UBM-Base encoder with a frozen, randomly initialized encoder of the same architecture. Pretraining improved linear probing in all 12 comparisons, with a median gain of 10.36 percentage points in balanced accuracy. The advantage of UBM-Base over specialist decoders depended on the calibration protocol.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dingkun Liu, Zhu Chen, Zelong Yu, Yuheng Chen, Qifeng Li, Yaozhi Wen, Dongrui Wu
- 发布：2026-12-15；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
