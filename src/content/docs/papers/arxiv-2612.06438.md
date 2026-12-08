---
title: "The NullSpace Attack: Adversarial Perturbations Hiding in Error Codes, a Cryptographic Defense, and a Case Study on Spacecraft Systems"
description: "It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links."
---

**评分：40/100** · LLM 高效推理 > 模型与算法效率 > 量化与低精度

[论文原文](https://arxiv.org/abs/2612.06438) · [PDF](https://arxiv.org/pdf/2612.06438)

## 一句话摘要

It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links.

## 为什么值得关注

待编辑增强。

## 摘要原文

It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links. The naive conjecture is that the code's integrity check, which can identify modifications that push a message outside the codespace, helps protect the ML models from adversarial attacks. We show that this is not only false, but that the algebraic structure of the codes can in fact guide an adversary. We introduce the NullSpace attack, a class of adversarial perturbations generated from a modified Projected Gradient Descent (PGD) algorithm that preserves mathematical properties, such as lying in the null space of a parity-check matrix. This allows attackers to perform adversarial attacks while passing syndrome verification. We prove that any combination of static linear integrity functions, public or hidden, is vulnerable. To address this, we propose a defense which we call Adversarial-ML-Resistant Channel Coding (AMRCC), a keyed cryptographic interleaver leveraging a Fisher-Yates shuffle that sits between quantization and encoding. Security of the detector's decision reduces to its robustness to random bit flips and to pseudorandom function (PRF) indistinguishability. We empirically demonstrate the attack, defense, and key-randomized certified robustness on simulated satellite downlinks and low-Earth-orbit (LEO) federated learning constellations with experiments using NASA's SMAP/MSL models and datasets and ETSI standardized DVB-S2 LDPC codes. Against attackers who do not see the frame, results show that AMRCC reduces success at equal information weight from 100% to less than 5% on 46 of 50 evaluated anomaly-configuration cells with zero link-budget overhead.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 7 |
| rigor | 11 |
| practical impact | 5 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: quantization
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Jude Ramanan
- 发布：2026-12-07；更新：2026-12-07
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
