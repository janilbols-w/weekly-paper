---
title: "TRAIL: Trajectory-Retrieval-Augmented Speculative Inference for Efficient Vision-Language-Action Models"
description: "Vision-Language-Action (VLA) Models have become the mainstream solution for robot control, but suffer from slow inference speeds."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 推测解码

[论文原文](https://arxiv.org/abs/2603.17573) · [PDF](https://arxiv.org/pdf/2603.17573)

## 一句话摘要

Vision-Language-Action (VLA) Models have become the mainstream solution for robot control, but suffer from slow inference speeds.

## 为什么值得关注

待编辑增强。

## 摘要原文

Vision-Language-Action (VLA) Models have become the mainstream solution for robot control, but suffer from slow inference speeds. Existing VLA optimization methods inherit LLM token-domain approaches (such as retrieval-augmented Inference and speculative decoding), forming a token-to-trajectory optimization paradigm. However, VLAs interact directly with the environment based on trajectories rather than tokens, raising the question of whether such token-to-trajectory optimization logic is optimal. In this paper, we reveal that optimizing VLAs should start with trajectories under the trajectory-to-token paradigm. Under this paradigm, we identify the fragmented reuse potential of trajectories and propose TRAIL, a trajectory-Retrieval-Augmented Speculative Inference framework. It incorporates a trajectory database, reuses retrieved trajectories to reduce inference costs, and leverages trajectory kinematics to delineate the reuse-inference boundary and validate trajectories for regulating output distribution. Experimental results demonstrate that TRAIL attains a speedup of up to 5.13x in simulation benchmarks and 3.89x in real-world scenarios, while sustaining high accuracy, showcasing the promising potential of the trajectory-to-token optimization paradigm for VLA models.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 9 |
| practical impact | 12 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: speculative decoding
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Zihao Zheng, Zhihao Mao, Xinhao Sun, Jiayu Chen, Maoliang Li, Hailong Zou, Zhaobo Zhang, Xuanzhe Liu, Donggang Cao, Hong Mei, Xiang Chen
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
