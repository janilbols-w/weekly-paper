---
title: "Learning Layer-Specific Ternary Thresholds via Hypernetwork Meta-Optimization"
description: "Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation sparsity found in modern neural architectures."
---

**评分：43/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.36638) · [PDF](https://arxiv.org/pdf/2612.36638)

## 一句话摘要

Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation sparsity found in modern neural architectures.

## 为什么值得关注

待编辑增强。

## 摘要原文

Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation sparsity found in modern neural architectures. A single static threshold is too aggressive for concentrated-weight layers and too conservative for diffuse ones, a tension that grows with architectural heterogeneity. We address this by learning layer-specific thresholds adaptively. Our learned adaptive quantization policy is implemented as a compact 4,610-parameter hypernetwork that maps real-time per-layer activation and gradient statistics to asymmetric, layer-specific ternary thresholds. Training stability is achieved via a temperature-controlled differentiable quantizer that maintains smooth gradient flow, with the overall pipeline trained via bilevel meta-optimization decoupling weight adaptation from threshold-policy learning. On CIFAR-10, CIFAR-100, and ImageNet, our method achieves up to 93.9%, 72.4%, and 78.3% top-1 accuracy, outperforming all evaluated ternary quantization-aware training baselines. Gains over the strongest baseline, Learned Step Size Quantization (LSQ), range from +3.7% on uniform CNNs to +4.9% on ConvNeXt and +4.8% on Transformer architectures, compressing the ternary-to-full-precision accuracy gap by 3-4x. These gains come at modest cost: the hypernetwork adds less than 0.3% to parameter count and 1.06-1.10x memory overhead, with roughly 30% additional training time per epoch, reducible to approximately half with fewer inner-loop steps and minimal accuracy loss. Relative to this overhead, our method offers a favorable accuracy-efficiency tradeoff for ternary deployment.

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

- taxonomy keywords: sparsity
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Cornelius Maroa Masese, Ali Hussein, Ashery Mbilinyi
- 发布：2026-12-23；更新：2026-12-23
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
