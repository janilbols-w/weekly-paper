---
title: "It's the Cache Layer, Not the Issuer: Measuring LLM KV-Cache Restore from NVMe SSDs"
description: "LLM serving stores the key-value (KV) cache of long prompts on NVMe SSDs and restores it into GPU memory on a cache hit, which adds to time to first token (TTFT)."
---

**评分：39/100** · LLM 高效推理 > Runtime 与内存效率 > Attention 与 KV Cache

[论文原文](https://arxiv.org/abs/2610.21241) · [PDF](https://arxiv.org/pdf/2610.21241)

## 一句话摘要

LLM serving stores the key-value (KV) cache of long prompts on NVMe SSDs and restores it into GPU memory on a cache hit, which adds to time to first token (TTFT).

## 为什么值得关注

待编辑增强。

## 摘要原文

LLM serving stores the key-value (KV) cache of long prompts on NVMe SSDs and restores it into GPU memory on a cache hit, which adds to time to first token (TTFT). Today a restore can deliver the cache at about half the drives' raw read rate or less, and it needs GPU staging memory as large as the restored prefix. Recent work blames the host CPU issuing the I/O and moves I/O issuing onto the GPU, but whether the issuer is the cause has not been measured. We measure restore in vLLM with LMCache on one NVMe SSD and on two in RAID-0. The time lost against a raw read of the same bytes is host work done once per stored object, about 65 $\mu$s. It does not change with more I/O threads or more drives, and it reappears in LMCache's server mode and in SGLang's HiCache. The staging requirement has a different cause: staging is released only when the whole restore has finished. Two changes to the cache layer remove both: storing each layer in long strips while matching prefixes at the original granularity, and copying data out of a small, fixed set of buffers as each read returns, then reusing them. With the host still issuing every I/O, a restore then adds at most 5% more to TTFT than the raw read takes, its staging shrinks from the whole prefix to about one layer of it, and with a long new input the TTFT it adds falls by 73-96% against the best LMCache configuration. The remedy is to change the cache layer, not who issues the I/O; GPU-issued I/O may be warranted when the GPU itself computes which blocks to read, as in decoding with sparse attention.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 16 |
| novelty | 6 |
| rigor | 5 |
| practical impact | 7 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: kv-cache
- no quantitative claim in metadata
- no code link detected in metadata

## 元数据

- 作者：Dingsen Shi, Jiahao Zhang, Liqiang Lv, Boming Huang, Yanbo Dai, Ying He, Donger Chen, Harry Fu, Wang Feng, Song Fu
- 发布：2026-10-15；更新：2026-12-22
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
