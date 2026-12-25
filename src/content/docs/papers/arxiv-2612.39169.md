---
title: "MARPLE: Large Language Models Are Scalable Robot Policy Learners"
description: "Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations."
---

**评分：39/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169)

## 一句话摘要

Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations.

## 为什么值得关注

待编辑增强。

## 摘要原文

Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for learning robot policies through next-waypoint prediction. MARPLE uses synchronous Euclidean distance (SED) to select waypoints that preserve the timing of demonstrated motions. By expressing absolute end-effector poses and joint targets as numerical text, MARPLE can learn jointly from robot demonstrations and vision-language data using the model's native vocabulary and language modeling head. At inference, Previous-Action Drafting (PAD) reuses tokens from the previous action for speculative decoding without additional training or a separate draft model. After three epochs of joint fine-tuning, a single 27B model achieves success rates of 93.5% on LIBERO, 76.4% on RoboTwin Clean, and 55.8% on RoboCasa-GR1. PAD accelerates action generation by up to $8.95\times$. At 9B, a jointly trained policy outperforms specialists on all five evaluations, with a mean gain of 2.1 percentage points. Adding 3B tokens of real-world demonstrations and vision-language data improves all five scores further, bringing the mean gain over specialists to 4.3 points.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 14 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: draft model, speculative decoding
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Shijie Lian, Dongnan Gui, Bin Yu, Zhaolong Shen, Xiaopeng Lin, Zheng Chang, Jiazhen He, Changti Wu, Yao Zhang, Haishan Liu, Kai Hu, Yichao Du, Mao Zhang, Zhirui Zhang, Laurence Tianruo Yang, Jingdong Wang, Kai Chen
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
