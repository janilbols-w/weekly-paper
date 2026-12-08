---
title: "Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training"
description: "Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model."
---

**评分：45/100** · AI 基础设施 > 服务平台 > 多租户、SLO 与可靠性

[论文原文](https://arxiv.org/abs/2612.07153) · [PDF](https://arxiv.org/pdf/2612.07153)

## 一句话摘要

Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model.

## 为什么值得关注

待编辑增强。

## 摘要原文

Post-training workflows such as SFT, DPO, and GRPO differ in control flow as well as in loss, yet existing systems fix this control flow inside trainers, and each parameter-efficient task usually receives its own deployment of the base model. We present Twinkle, a Training-as-a-Service infrastructure for multi-tenant LLM post-training on NVIDIA GPUs and Huawei Ascend NPUs. Twinkle treats training operations rather than training loops as the unit of execution, so each algorithm is a client program over the same operations. It represents each tenant's adapter and training state as a logical resource over a shared, resident base model. Three tenants sharing a 284B-parameter model on 32 NPUs use 65.9% less device memory, with a 4.9% increase in update time, and a client-driven GRPO loop learns on par with veRL. Twinkle is the core training infrastructure at China Merchants Bank and backs a training service, where LoRA training of a 27B model costs the platform about USD 2.8 per million tokens, against the USD 4.10 that Tinker charges. Code is available at https://github.com/modelscope/twinkle.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 9 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: multi-tenant
- no quantitative claim in metadata
- code/artifact link detected

## 元数据

- 作者：Yuze Zhao, Peixiang Tan, Yunlin Mao, Kaiwen Wei, Jinghan Hu, Jialin Li, Lingchen Cai, Yingda Chen, Meiqing Zhang
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/modelscope/twinkle](https://github.com/modelscope/twinkle)
- 阅读深度：metadata
