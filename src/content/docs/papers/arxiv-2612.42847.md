---
title: "CompactRaman: Efficient and Accurate Raman Prediction with Tabular Foundation Models"
description: "Tabular foundation models (TFMs) predict from labelled examples without dataset-specific training, which makes them attractive for Raman spectroscopy."
---

**评分：38/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.42847) · [PDF](https://arxiv.org/pdf/2612.42847)

## 一句话摘要

Tabular foundation models (TFMs) predict from labelled examples without dataset-specific training, which makes them attractive for Raman spectroscopy.

## 为什么值得关注

待编辑增强。

## 摘要原文

Tabular foundation models (TFMs) predict from labelled examples without dataset-specific training, which makes them attractive for Raman spectroscopy. However, spectra contain many correlated channels, and the resulting wide tables increase GPU memory use, while compressing them may discard predictive information. We examine whether a single linear projection can provide a suitable input for a frozen TFM. We present CompactRaman, which combines principal component analysis (PCA) or partial least squares (PLS) with a frozen TabPFN predictor, and evaluate it on a diverse collection of Raman classification and regression datasets. Both variants require less peak GPU memory than raw spectra on every evaluated target. PCA also achieves the highest average classification accuracy and the lowest average regression error among the compared methods, while PLS is more accurate for bacterial identification. These results show that a simple linear projection can reduce the memory demands of frozen TFMs while improving average predictive performance.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Charalampos Davalas, Georgios Levantinos, Anastasios Dimitriou, Nikolaos Papanikolaou, Georgios Th. Papadopoulos, Dimitrios Michail
- 发布：2026-12-29；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
