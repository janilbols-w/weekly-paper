---
title: "DanceMoE: Collaborative MoE Inference at the Edge via Activation-Aware Expert Placement"
description: "提出面向多台 GPU 边缘服务器的协同 MoE 推理框架 DanceMoE，利用专家激活稀疏性和工作负载局部性，在显存约束下进行激活感知的专家放置，并用轻量迁移适应负载变化。评测报告其相对现有基线最高降低 30.6% 推理延迟，同时减少跨服务器通信。"
---

**评分：55/100** · LLM 高效推理 > 模型与算法效率 > MoE 路由与专家优化

[论文原文](https://arxiv.org/abs/2508.12851) · [PDF](https://arxiv.org/pdf/2508.12851)

## 一句话摘要

提出面向多台 GPU 边缘服务器的协同 MoE 推理框架 DanceMoE，利用专家激活稀疏性和工作负载局部性，在显存约束下进行激活感知的专家放置，并用轻量迁移适应负载变化。评测报告其相对现有基线最高降低 30.6% 推理延迟，同时减少跨服务器通信。

## 为什么值得关注

它把 MoE 专家放置从单机或同构假设扩展到协同边缘服务，直接处理显存容量与跨节点通信这两个部署瓶颈；对于关注隐私、时延或云端成本的分布式推理场景，提供了数据驱动的资源编排思路。

## 摘要原文

Mixture-of-Experts (MoE) have become a cornerstone for training and scaling large language models (LLMs), offering substantial gains in model capacity and efficiency through sparse expert activation. However, serving these models remains challenging in practice, particularly in resource-constrained edge environments, due to their large memory footprint and complex communication demands. While centralized cloud inference is common, it incurs high infrastructure costs, along with latency and privacy concerns. A few recent edge MoE works propose memory-efficient strategies but typically focus on single-device or homogeneous setups. This paper presents DanceMoE, an efficient MoE inference framework that enables activation-aware expert placement across collaborative, GPU-equipped edge servers. DanceMoE leverages the inherent sparsity of MoE models and workload locality to minimize cross-server communication and enable efficient expert placement under GPU memory constraints. It introduces a data-driven, activation-aware placement algorithm that balances local coverage and memory usage across servers, alongside a lightweight migration mechanism that adapts expert assignments under evolving workloads. We evaluate DanceMoE on modern MoE models and widely used datasets, demonstrating up to 30.6% lower inference latency, and substantial communication reduction compared to state-of-the-art baselines, showcasing the effectiveness of collaborative edge-based MoE inference. Our code is available at https://github.com/PointerA/DanceMoE.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 13 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: moe inference
- no quantitative claim in metadata
- code/artifact link detected
- 限制：摘要未给出具体模型、数据集、网络拓扑及专家迁移开销，最高延迟收益的适用边界尚不明确；方案依赖多台配备 GPU 的边缘服务器，对更异构或资源更弱的端侧环境仍需验证。

## 元数据

- 作者：Tian Wu, Jianqiang Zhong, Liming Wang, Liangkun Chen, Zijian Wen, Xiaoxi Zhang, Xu Chen, Jingpu Duan, Xianwei Zhang, Jinhang Zuo
- 发布：2026-12-08；更新：2026-12-08
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/PointerA/DanceMoE](https://github.com/PointerA/DanceMoE)
- 阅读深度：abstract
