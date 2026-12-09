---
title: "TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning"
description: "Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive."
---

**评分：45/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.11042) · [PDF](https://arxiv.org/pdf/2612.11042)

## 一句话摘要

Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive.

## 为什么值得关注

待编辑增强。

## 摘要原文

Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive. Data selection aims to reduce this cost while preserving downstream performance by selecting a compact training subset. However, existing methods often rely on costly procedures, whose overhead can offset or even exceed the savings from reduced fine-tuning. To reduce selection overhead while preserving the benefits of data selection, we introduce TAIL, an efficient task-specific fine-tuning data selection framework based on **T**oken-level **A**ttention-guided **I**n-context **L**earning. TAIL scores each candidate sample by comparing the target model's teacher-forced log-likelihood of a query response with and without the candidate as a demonstration. This forward-only comparison utilizes in-context learning as a probe to provide a lightweight token-level utility signal. Since response tokens differ in their dependence on the candidate demonstration and informativeness, TAIL further aggregates token-level utilities with attention-guided weights, emphasizing response tokens that attend more strongly to the candidate demonstration. Extensive experiments across various settings show that TAIL improves or matches downstream performance compared with state-of-the-art baselines. TAIL also substantially improves selection efficiency, achieving a 7.16$\times$ speedup in data selection and reducing peak GPU memory usage by 51.45\% in a representative setting.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Kaiyuan Tian, Linbo Qiao, Gongqingjian Jiang, Baihui Liu, Yifu Gao, Shanshan Li
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
