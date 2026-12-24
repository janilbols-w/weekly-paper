---
title: "HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent"
description: "On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models."
---

**评分：47/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.37194) · [PDF](https://arxiv.org/pdf/2612.37194)

## 一句话摘要

On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models.

## 为什么值得关注

待编辑增强。

## 摘要原文

On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher distributions from the student's partial context can be inaccurate and propagate errors during on-policy training. To address both issues, we propose hindsight-informed on-policy distillation (HI-OPD), which pairs standard OPD supervision as an imitation term with calibrated turn-level hindsight credit from the teacher based on the complete trajectory and outcome as a progress term and balances them through a dynamic imitation weight. In the early stage of training, the imitation term dominates so the student improves by imitating the teacher; as the student grows stronger and samples effective actions more frequently, the imitation weight reduces imitation and the progress term takes the lead. Building on the more reliable supervision provided by the teacher from complete trajectory information, the dynamic imitation weight of HI-OPD improves the student's basic capability while preserving its own exploration space. Across Qwen3-0.6B, 1.7B, and 4B on ALFWorld, WebShop, and ScienceWorld, HI-OPD outperforms reinforcement learning (RL) and OPD baselines overall and surpasses the 30B teacher across all three benchmarks at 4B. Ablations and analyses further verify its effectiveness.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yufei Chen, Yukun Zhao, Lingyong Yan, Shuaiqiang Wang, Dawei Yin, Pengjie Ren, Zhumin Chen, Maarten de Rijke, Zhaochun Ren
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
