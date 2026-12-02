---
title: "Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies"
description: "Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water."
---

**评分：39/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2611.41246) · [PDF](https://arxiv.org/pdf/2611.41246)

## 一句话摘要

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water.

## 为什么值得关注

待编辑增强。

## 摘要原文

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water. A vision-language-action (VLA) policy has a vision-language model (VLM) and an action head that outputs the actions. The VLM can keep such history as text, and a written memory reaches the action head as text, like an instruction. It helps only if the head follows that text. We measure this on GR00T N1.7. An instruction that replaces the first one during an episode is mostly ignored. The policy completed the new task in 96 of 2160 episodes, and in 44 of these it finished the old task first. A second VLA policy, pi0.5, completed the new task in 18 of 2160. Our method, Heed, has two parts. One is an obedience reward for online reinforcement learning (RL). It pays for fulfilling the instruction currently in the policy's input, and the instruction is switched within one scene. The other is a memory of notes written by the VLM. GR00T N1.7 is released with a shortened VLM that keeps 16 of the 28 layers of its language model, and writing notes needs a complete one. With a public model of 28 layers in its place, four checkpoints solve 332 of 400 episodes, against 335 with the shortened one. With the best of five prompts, the notes give the state of the task correctly in 34 of 60 frames. Notes make the text input long. A 500-token note with no instruction lowers one released checkpoint from 82 to 33 of 100 episodes. A head fine-tuned with the complete VLM and without notes drops from 86 to 54 under the same note. Fine-tuned with notes of varying length, it solves 88 of 100. Our hypotheses: the obedience reward raises the share of switches the policy follows, and notes raise the success of an obedient head on memory tasks. The full paper's main evaluation uses the benchmark suites LocoManiLab and RobotAgentBench; LIBERO serves only for fast preliminary tests.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 9 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Mehmet Turan Yard{\i}mc{\i}
- 发布：2026-12-01；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
