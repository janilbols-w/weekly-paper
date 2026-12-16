---
title: "EROW: Scrubbing-Resilient On-Device Watermarking for Classification and Language Models"
description: "On-device machine learning models face growing risks of extraction and unauthorized redeployment, which puts the intellectual property of model owners at risk."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.20735) · [PDF](https://arxiv.org/pdf/2612.20735)

## 一句话摘要

On-device machine learning models face growing risks of extraction and unauthorized redeployment, which puts the intellectual property of model owners at risk.

## 为什么值得关注

待编辑增强。

## 摘要原文

On-device machine learning models face growing risks of extraction and unauthorized redeployment, which puts the intellectual property of model owners at risk. Black-box watermarking addresses this problem by embedding ownership evidence which is verified by model queries. However, for many already-deployed models, owners retain only serialized inference-only artifacts without access to gradients or training information. This constraint creates the need for a post-deployment watermarking technique. Existing methods address this need through model rooting and closed-form parameter editing. Yet adversaries can exploit the same editing approach for watermark scrubbing. An adversary can disrupt existing watermarks through output-layer refitting or pruning while preserving domain utility. To improve resilience against such scrubbing attacks, we propose Edit-only Representation-entangled On-device Watermarking (EROW), which extends existing closed-form editing from the output space to the internal representation space. During this process, EROW entangles the representations between watermark and domain tasks. Consequently, an adversary struggles to disrupt such watermark representations while preserving those essential to domain utility. EROW introduces a structurally flexible auxiliary correction to support different internal structures. Although solved as an independent module, the correction can subsequently be merged into the edited layer through a function-preserving reparameterization. Experimental results show that refitting reduces most evaluated baselines' watermark success rates to below 25% (and below 10% in most cases), whereas EROW remains verifiable under the standard attacks in all 12 classification settings and after head refitting on both main language models, with a minimum WSR of 85.77% while retaining competitive embedding efficiency.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: pruning
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Yaxin Xiao, Haoyang Li, Yulin Jin, Kun Fang, Xiaoyu Xu, Qingqing Ye, Haibo Hu
- 发布：2026-12-15；更新：2026-12-15
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
