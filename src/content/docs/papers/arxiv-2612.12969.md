---
title: "SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking"
description: "On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction."
---

**评分：41/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12969) · [PDF](https://arxiv.org/pdf/2612.12969)

## 一句话摘要

On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction. However, we find that OPD can cause safety degradation: initially aligned models become substantially more compliant with harmful queries, even when trained on benign task data. Existing safety-preserving methods have primarily been developed for supervised fine-tuning (SFT), where similar safety degradation has been observed. We demonstrate that directly adapting representative methods to OPD provides limited safety protection or sacrifices downstream utility, mainly due to the shift from token-likelihood optimization on fixed demonstrations in SFT to teacher-student distribution matching along student-generated trajectories in OPD. To address this challenge, we propose Safety-Preserving On-Policy Distillation (SP-OPD), which uses a safety reference objective to assess the local safety impact of token-level KL terms and selectively masks safety-conflicting terms under supervision budgets. By connecting risk assessment to the current student's distillation updates, SP-OPD suppresses safety-conflicting learning signals while retaining most task supervision. Experiments across multiple domains and distillation methods demonstrate that SP-OPD mitigates safety degradation while preserving downstream utility gains and improves the safety-utility trade-off over representative baselines.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yichen Sun, Qirui Liu, Yan Wang, Xuekun Zhang, Jianan Lin, Linbo Jiang, Zhixuan Chu, Kui Ren
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
