---
title: "HetRL: Efficient Reinforcement Learning for LLMs across Heterogeneous Accelerators and Networks"
description: "As large language models (LLMs) continue to scale and new accelerators are released even more frequently, there is an increasing demand for LLM post-training in heterogeneous environments to fully leverage underutilized accelerators across generations and vendors, thereby alleviating the shortage of homogeneous high-end GPUs within a single availability zone"
---

**评分：43/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2512.12476) · [PDF](https://arxiv.org/pdf/2512.12476)

## 一句话摘要

As large language models (LLMs) continue to scale and new accelerators are released even more frequently, there is an increasing demand for LLM post-training in heterogeneous environments to fully leverage underutilized accelerators across generations and vendors, thereby alleviating the shortage of homogeneous high-end GPUs within a single availability zone

## 为什么值得关注

待编辑增强。

## 摘要原文

As large language models (LLMs) continue to scale and new accelerators are released even more frequently, there is an increasing demand for LLM post-training in heterogeneous environments to fully leverage underutilized accelerators across generations and vendors, thereby alleviating the shortage of homogeneous high-end GPUs within a single availability zone. However, achieving high-performance reinforcement learning (RL) training for LLMs on such computing resources remains challenging, as the workflow involves multiple models and tasks with complex computational and data dependencies. In addition, existing communication libraries fail to provide a unified solution for efficient data transfer between accelerators from different vendors. In this paper, we present HetRL, a distributed system for efficient RL training in infrastructures with heterogeneous accelerators and networks. HetRL formulates RL training scheduling in heterogeneous environments as a constrained joint optimization problem and provides two complementary approaches for addressing this problem: (1) a hybrid scheduling algorithm that efficiently identifies near-optimal solutions, and (2) an integer linear programming (ILP)-based scheduling algorithm that obtains optimal solutions, enabling flexible trade-offs between solution optimality and efficiency. To enable cross-vendor accelerator communication, we present HetComm, a communication library that provides a unified solution by abstracting away underlying hardware configuration and management and achieves high performance through device-direct RDMA. Our extensive evaluation, consuming 20,000 GPU-hours and 5,000 accelerator-hours on custom AI chips, shows that HetRL achieves up to 10.76x the throughput of state-of-the-art systems, with average speedups of 3.2x over verl and 1.73x over StreamRL across a wide range of workloads and settings.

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

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yongjun He, Zhenkun Cai, Shuai Zhang, Boran Han, Xiyuan Zhang, Jiading Gai, Haozheng Fan, Yida Wang, Youngsuk Park, Bernie Wang, Huzefa Rangwala, George Karypis
- 发布：2026-12-09；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
