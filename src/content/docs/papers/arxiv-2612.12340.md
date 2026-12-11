---
title: "Residual-Aware Sparsification and Pruning: Protecting Principal Subspaces During Sparsification or Pruning"
description: "提出免训练的残差感知稀疏与剪枝方法 RASP：先保留权重矩阵的低秩主成分，再只对残差施加掩码，以减少通道级稀疏对主导奇异方向的破坏。论文给出由残差奇异值尾部控制的误差界，并在 Llama、Gemma 评测及 H100 投影基准中展示生成质量和稀疏内核延迟收益。"
---

**评分：56/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.12340) · [PDF](https://arxiv.org/pdf/2612.12340)

## 一句话摘要

提出免训练的残差感知稀疏与剪枝方法 RASP：先保留权重矩阵的低秩主成分，再只对残差施加掩码，以减少通道级稀疏对主导奇异方向的破坏。论文给出由残差奇异值尾部控制的误差界，并在 Llama、Gemma 评测及 H100 投影基准中展示生成质量和稀疏内核延迟收益。

## 为什么值得关注

RASP 把精度保护机制与稀疏权重加载、低秩修正内核结合，为已有剪枝或激活稀疏方案提供可插拔增强路径；它尤其适合需要在不再训练模型的前提下权衡显存流量、推理质量与内核效率的场景。

## 摘要原文

Linear layers account for much of the parameter count and memory traffic in large language models (LLMs). Pruning and activation sparsity methods reduce these costs, but channel-level masks can disrupt dominant singular directions of the original projection. We propose Residual-Aware Sparsification and Pruning (RASP), a training-free wrapper that protects a low-rank principal component and confines sparsification to the residual. For each targeted weight matrix W = Lr + Rr, RASP replaces direct masking WM with Lr + RrM. The resulting linear approximation error is bounded by the residual singular-value tail, providing an explicit rank-controlled trade-off. At 50% equivalent sparsity, RASP improves average generation scores by up to 7.33 points over GRIFFIN, 7.93 over WANDA, and 2.10 over TEAL across the evaluated Llama and Gemma models. On Gemma 2 9B IT, TEAL+RASP also exceeds dense inference on four individual generation benchmarks. A custom sparse kernel combines sparse weight loading with a low-rank correction and reduces latency by ap- proximately 40%-46% relative to the dense baseline in an H100 projection benchmark. Code is available at https://github.com/PrizmalAi/RASP.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 18 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 11 |
| reproducibility | 7 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning, sparsity
- no quantitative claim in metadata
- code/artifact link detected
- 限制：收益取决于低秩阶数、掩码方法和专用稀疏内核；摘要中的性能证据包含 H100 线性投影基准，尚不足以证明完整服务链路在不同批量、序列长度和硬件上的端到端收益。

## 元数据

- 作者：Jonathan Pilault, Atah Nuh Mih, Filip Grigorov, Zhan Su
- 发布：2026-12-08；更新：2026-12-09
- 来源：arXiv RSS；Venue：未确认
- 代码：[https://github.com/PrizmalAi/RASP](https://github.com/PrizmalAi/RASP)
- 阅读深度：abstract
