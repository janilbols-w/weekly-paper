---
title: "VeriSegue: Local RL and Cloud LLM Collaborative Verification Across RISC-V Processors and AI Accelerators"
description: "Pre-silicon verification of RISC-V processors and AI accelerators faces a trade-off between local throughput and deep-state reachability: local reinforcement-learning (RL) generators stall before multi-step preconditions, whereas one-way large language model (LLM) pipelines suffer from template ceilings, retry latency, hidden offsets, parameter collapse, and"
---

**评分：41/100** · LLM 高效推理 > Serving 与分布式推理 > 硬件感知与边缘推理

[论文原文](https://arxiv.org/abs/2611.38811) · [PDF](https://arxiv.org/pdf/2611.38811)

## 一句话摘要

Pre-silicon verification of RISC-V processors and AI accelerators faces a trade-off between local throughput and deep-state reachability: local reinforcement-learning (RL) generators stall before multi-step preconditions, whereas one-way large language model (LLM) pipelines suffer from template ceilings, retry latency, hidden offsets, parameter collapse, and

## 为什么值得关注

待编辑增强。

## 摘要原文

Pre-silicon verification of RISC-V processors and AI accelerators faces a trade-off between local throughput and deep-state reachability: local reinforcement-learning (RL) generators stall before multi-step preconditions, whereas one-way large language model (LLM) pipelines suffer from template ceilings, retry latency, hidden offsets, parameter collapse, and cold-reset restarting. We present VeriSegue, a closed-loop local-cloud framework pairing compact on-premise RL with execution-guided frozen-LLM reasoning. Grounded in our findings, this paradigm points to a promising direction across chip design and verification, keeping proprietary RTL and waveforms local for R&D privacy while uniting local speed with bounded cloud reasoning for stronger effectiveness. VeriSegue triggers handoff via control-flow velocity ($\gamma_{\mathrm{cf}}$) and returns deep contexts to local rollouts at zero extra cloud cost; Stage 2 integrates backward-slice CF-UCB scheduling, constructor synthesis (SynLib), hybrid formal/trace inversion (TraceSMT), and boundary batching under a three-oracle gate. Across five open-source RTL designs (RocketChip, SonicBOOM, Gemmini, AxCore, and unseen CVA6), eight LLMs, and Verilator/VCS, Stage-1 GRPO outperforms masked GenHuzz PPO on all five VCS metrics in 1.96x less time. Under equal wall-clock horizons, VeriSegue wins 5/5 seeds ($p=0.0079$) over FLAME on every target, lifting real RTL coverage by +20.2%-41.4% (+9.17 pp VCS Score), reaching 100% zero-shot CVA6 functional closure, and cutting accelerator cost by 4.1x-4.5x (9.0/10 AxCore defects). Differential triage exposes 20 new root causes (11 RTL bugs and live 0-day GEM-D8), 53 silent Gemmini escapes, and a formally checked 45 nm AxCore patch eliminating a -47.8 pp ImageNet-1K ResNet-18 collapse and 100% quantized-LLM NaN failure.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 14 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: accelerator
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Yiran He, Haihua Shen, Pei Chen, Shan Li, Huawei Li
- 发布：2026-11-28；更新：2026-12-01
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
