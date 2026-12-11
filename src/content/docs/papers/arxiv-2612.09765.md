---
title: "TableJEV: Evaluating and Adapting Typed-Decision Models for Tabular Classification"
description: "Typed-decision models such as JEV return scores for a fixed set of candidate classes, so classification does not require parsing a generated answer."
---

**评分：43/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.09765) · [PDF](https://arxiv.org/pdf/2612.09765)

## 一句话摘要

Typed-decision models such as JEV return scores for a fixed set of candidate classes, so classification does not require parsing a generated answer.

## 为什么值得关注

待编辑增强。

## 摘要原文

Typed-decision models such as JEV return scores for a fixed set of candidate classes, so classification does not require parsing a generated answer. We evaluate released open- and closed-source decision models on 12 tabular classification datasets in a zero-shot setting. We compare them with general-purpose and table-specialized large language models (LLMs), using gradient-boosted trees trained on each dataset as a supervised reference. We report AUC, average precision, macro-F1, and latency, and study model scale, input format, in-context demonstrations, reasoning mode, and supervised fine-tuning (SFT). Decision models have the highest mean scores among zero-shot models for both binary and multiclass tasks. The best model depends on the task type and metric, while trained trees perform better on most datasets. Balanced data augmentation (Data Aug) improves more dataset--metric pairs over StartLux-Decision before fine-tuning than the other SFT settings. These gains depend mainly on including training data from the target source. Excluding that source gives no average AUC improvement over the model before fine-tuning. Training on the larger T4 Filter dataset gives mixed results across tasks. Larger StartLux-Decision models perform better on average, and selected in-context examples improve AUC on the two tasks tested. AutoThink requires $25$--$108\times$ the latency of Instant without consistent gains in classification performance. We release the Data Aug SFT dataset, the fine-tuned TableJEV-SFT checkpoint, and the code and configurations at https://github.com/CatherineHao/TableJEV.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Zhi Tu, Jianing Hao, Shuai Fang, Lirong Gao, Yudong Chen, Zihua Xiong, Leilei Gan, Fei Wu, Sheng Guo
- 发布：2026-12-06；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/CatherineHao/TableJEV](https://github.com/CatherineHao/TableJEV)
- 阅读深度：metadata
