---
title: "Online Task Adaptation through Learned Local Plasticity"
description: "We investigate whether neural networks can learn to adapt to new tasks through local plasticity."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > 缓存、换入换出与内存管理

[论文原文](https://arxiv.org/abs/2609.29281) · [PDF](https://arxiv.org/pdf/2609.29281)

## 一句话摘要

We investigate whether neural networks can learn to adapt to new tasks through local plasticity.

## 为什么值得关注

待编辑增强。

## 摘要原文

We investigate whether neural networks can learn to adapt to new tasks through local plasticity. We propose a Neural Cellular Automaton in which locally interacting cells maintain fast associative memories alongside their recurrent states. Each cell reads from its memory using keys derived from input features. Cells then update their recurrent states using input features, information from neighbouring cells, and memory readouts, eventually producing predictions. After observing a target, each cell uses its final state and local prediction error to generate values to be written to its memory. The memories are updated incrementally using recursive least squares, with accumulated key covariance regulating subsequent updates. The cost of these updates is independent of the number of recurrent steps. The recurrent dynamics and the memory read and write mechanisms are learned through prequential meta-training, after which adaptation modifies only the associative memories. On held-out CIFAR-100 superclasses, after a single pass over the support data, the proposed method achieves accuracy comparable to an independently meta-trained baseline that adapts the same memories using covariance-preconditioned gradient descent. By avoiding backpropagation during adaptation and the associated second-order derivatives during meta-training, the method roughly halves meta-training time and peak GPU memory and uses about a quarter of the GPU memory during adaptation. Its accuracy also remains stable across a wide range of adaptation batch sizes. These results demonstrate the potential of learned local plasticity for efficient online task adaptation.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 9 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: gpu memory
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Krsto Prorokovi\'c
- 发布：2026-12-24；更新：2026-12-24
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
