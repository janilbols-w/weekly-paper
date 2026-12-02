---
title: "SparseEngine: Sparse-First Inference Engine"
description: "SparseEngine 从稀疏方法的 KV 表示与计算需求出发设计统一生命周期接口，并以 Chain Cache 和可控前缀缓存裁剪支持跨请求状态复用。摘要称其覆盖四类共 15 种方法，在保持方法质量的同时，KV 驱逐场景吞吐最高提升 10 倍以上、同并发下解码比 vLLM 快 2.5 倍以上，智能体基准端到端加速超过 2 倍。"
---

**评分：56/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2609.39068) · [PDF](https://arxiv.org/pdf/2609.39068)

## 一句话摘要

SparseEngine 从稀疏方法的 KV 表示与计算需求出发设计统一生命周期接口，并以 Chain Cache 和可控前缀缓存裁剪支持跨请求状态复用。摘要称其覆盖四类共 15 种方法，在保持方法质量的同时，KV 驱逐场景吞吐最高提升 10 倍以上、同并发下解码比 vLLM 快 2.5 倍以上，智能体基准端到端加速超过 2 倍。

## 为什么值得关注

现有推理引擎通常围绕稠密 KV cache 设计，接入不同稀疏注意力方法会产生表示和状态管理碎片。以稀疏为一等抽象可把算法能力接入通用服务基础设施，并让长会话中的历史状态复用和选择性裁剪成为可组合能力。

## 摘要原文

Long-context LLM agents accumulate tool outputs and reasoning traces across turns, increasing KV-cache memory, limiting concurrency, and slowing decoding. Sparse inference reduces these costs, but engines tied to specific layouts or workflows struggle to support heterogeneous cache representations, metadata, and update rules. The central challenge is to accommodate this diversity while preserving shared scheduling, capacity management, and cache reuse. We introduce SparseEngine, a ground-up, sparse-first inference engine whose shared lifecycle contract combines fine-grained hooks and method-owned cache management to preserve control over KV representations, computation, and state transitions within shared serving infrastructure. It supports 15 cache methods spanning dynamic sparsity, KV eviction, compression, and quantization across diverse architectures, including hybrid attention models. The contract also enables cross-request management: Chain Cache resumes eviction-based methods across turns from compacted KV and method metadata without prefix reconstruction; Prefix Cache Pruning reclaims KV from application-selected regions while preserving logical-prefix matching. Evaluations show that SparseEngine closely preserves reference-method quality. On 128K-token inputs, it delivers 9.8-12.1x vanilla vLLM's aggregate decode throughput with KV eviction at each configuration's largest successfully tested batch and over 2.5x with dynamic sparsity at matched concurrency. Multi-turn agent replay achieves up to 2.24x end-to-end speedup over full attention. The code is available at https://github.com/CURRENTF/SparseEngine.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 7 |
| rigor | 7 |
| practical impact | 16 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparse inference, sparsity
- quantitative claim detected
- code/artifact link detected
- 限制：摘要只给出最高收益，未展开各方法、模型、序列长度与并发配置下的完整分布。系统需要稀疏方法适配其生命周期接口，且跨请求缓存与裁剪策略的收益依赖工作负载中的历史复用和稀疏模式。

## 元数据

- 作者：Jitai Hao, Quansheng Gu, Qiang Huang, Jun Yu
- 发布：2026-09-30；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/CURRENTF/SparseEngine](https://github.com/CURRENTF/SparseEngine)
- 阅读深度：abstract
