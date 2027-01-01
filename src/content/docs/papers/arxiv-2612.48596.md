---
title: "Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System"
description: "Agents now run long tasks in turns, one LLM reply after another, and every turn adds frontier-model tokens to the cost of a task."
---

**评分：40/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2612.48596) · [PDF](https://arxiv.org/pdf/2612.48596)

## 一句话摘要

Agents now run long tasks in turns, one LLM reply after another, and every turn adds frontier-model tokens to the cost of a task.

## 为什么值得关注

待编辑增强。

## 摘要原文

Agents now run long tasks in turns, one LLM reply after another, and every turn adds frontier-model tokens to the cost of a task. The frontier model alone solves the most tasks at the highest cost, and a small model alone is cheap but solves fewer of them. Our insight is that the two models should scale in opposite directions within each turn, the frontier model down and the small model up. We present TokenArb, a training-free serving system that raises the intelligence per dollar by offloading part of the frontier model's decode to small-model deployments with asymmetric test-time scaling. The frontier model opens each turn and keeps writing while it is uncertain. Then, the small model generates the remainder in several parallel attempts, and the first valid one is committed without a judge. TokenArb runs as a deployment overlay on any pair of frontier and small models that a provider already serves. Across two open-weight frontier models, two small models and two agentic benchmarks, TokenArb is 34-65% cheaper per task than the frontier model alone and solves 85.1-99.5% as many tasks, which corresponds to 1.4-2.9x as many solved tasks per dollar.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 10 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: offloading
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Jinwoo Park, Hyunjoon Cho, Eunjin Baek, Giseong Kim, Gwangin Kim, Kyeongmin Kim, Hyunwoo Ahn, Haseung Bong, Eunhoo Lee, Changsu Kim
- 发布：2026-12-31；更新：2026-12-31
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
