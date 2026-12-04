---
title: "Efficient Scheduling Exploration for Secure DNN Accelerators"
description: "Modern Deep Neural Networks (DNNs) are now deployed in domains such as autonomous driving, biomedical imaging, image recognition, and object detection, spurring the development of specialized hardware accelerators to meet stringent performance demands."
---

**评分：40/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.39711) · [PDF](https://arxiv.org/pdf/2611.39711)

## 一句话摘要

Modern Deep Neural Networks (DNNs) are now deployed in domains such as autonomous driving, biomedical imaging, image recognition, and object detection, spurring the development of specialized hardware accelerators to meet stringent performance demands.

## 为什么值得关注

待编辑增强。

## 摘要原文

Modern Deep Neural Networks (DNNs) are now deployed in domains such as autonomous driving, biomedical imaging, image recognition, and object detection, spurring the development of specialized hardware accelerators to meet stringent performance demands. In these settings, security is a first-order concern because model training is costly and both training and inference data may be sensitive. Although prior work has introduced protection mechanisms for DNN accelerators, two major inefficiencies remain. First, existing schemes often ignore tile-induced overlaps during computation, leading to redundant security operations and repeated data accesses. Second, they overlook the off-chip traffic caused by authentication metadata, which aggravates memory-bandwidth bottlenecks and degrades end-to-end performance. To address these challenges, we propose Seculor, a scheduling framework for secure and efficient DNN accelerators that exploits the deterministic structure of inference workloads. Seculor introduces a fusion-aware chunking scheme to remove redundant security computations and data accesses caused by tile overlaps. Additionally, it adopts a two-level hierarchical authentication strategy that uses tile-based verification for partial sums and chunk-based verification for feature maps to reduce off-chip metadata accesses. Seculor integrates with existing DNN accelerator architectures without substantial hardware changes. Across representative workloads and hardware configurations, Seculor improves performance by 50.2% on average and reduces the memory traffic of security metadata by 91.2% compared with state-of-the-art secure DNN execution approaches.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Wei Xuan, Rongliang Fu, Zihao Xuan, Libo Shen, Lang Feng, Yuzhong Jiao, Tsung-Yi Ho, Zhongrui Wang
- 发布：2026-11-29；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
