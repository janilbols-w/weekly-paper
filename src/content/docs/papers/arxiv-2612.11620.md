---
title: "What Learned KV-Cache Compensation Actually Repairs"
description: "Many methods that compress the key-value (KV) cache of a pretrained Transformer add a compact compensation for the tokens they discard, such as their mean key and value; the learned ones we designed help only if all compressed layers are calibrated jointly against the full model's predictions."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2612.11620) · [PDF](https://arxiv.org/pdf/2612.11620)

## 一句话摘要

Many methods that compress the key-value (KV) cache of a pretrained Transformer add a compact compensation for the tokens they discard, such as their mean key and value; the learned ones we designed help only if all compressed layers are calibrated jointly against the full model's predictions.

## 为什么值得关注

待编辑增强。

## 摘要原文

Many methods that compress the key-value (KV) cache of a pretrained Transformer add a compact compensation for the tokens they discard, such as their mean key and value; the learned ones we designed help only if all compressed layers are calibrated jointly against the full model's predictions. Fitted layer by layer, they give no gain, training-free compensations help little, and joint calibration also improves a published compensation, LESS, by 0.34 nats over its own layer-by-layer fit. We ask what this calibration repairs, using CalKV, which corrects the discarded tokens' mean key and value with two small networks. Given another document's statistics, it keeps 82-92% of its gain: the repair depends little on the discarded content, which explains why a recurrent state that stores 65 times more does no better, though the document's own statistics add a small, significant part (8-18% of the gain on all three models). Nor is it a fixed linear shift: in a direct measurement registered in advance, only 8% of the reduction CalKV makes in the hidden-state error of Qwen3-0.6B is linearly predictable from the full model's hidden states. The repair is cheap, leaves the model's weights untouched and applies broadly: on Qwen3-8B, without re-tuning, CalKV lowers the loss on tokens that depend on long context by 0.26 nats for RazorAttention at 25% of the cache, a gain that replicates on a fresh held-out set registered in advance and reaches 0.32 nats at 32K tokens, adds 1.2-1.8 points on RULER for RazorAttention and CAKE and 2.3 for KVzip, the strongest selector we tested, and carries over to Llama-3.1-8B and Llama-3.2-1B.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 5 |
| rigor | 5 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Satyam Rai
- 发布：2026-12-07；更新：2026-12-29
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
