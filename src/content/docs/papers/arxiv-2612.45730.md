---
title: "What Does a Training Token Buy? Contextual Information Gain Beyond Perplexity Across Open Model Suites"
description: "A held-out loss can fall because a language model uses its context better, or because its expectations before it sees any context improve."
---

**评分：38/100** · AI 基础设施 > 训练与数据中心基础设施 > 分布式训练与 Checkpoint

[论文原文](https://arxiv.org/abs/2612.45730) · [PDF](https://arxiv.org/pdf/2612.45730)

## 一句话摘要

A held-out loss can fall because a language model uses its context better, or because its expectations before it sees any context improve.

## 为什么值得关注

待编辑增强。

## 摘要原文

A held-out loss can fall because a language model uses its context better, or because its expectations before it sees any context improve. A loss curve alone cannot tell the two apart, because the loss sums both contributions. We separate them by scoring each held-out token twice, once given its context and once under the model's own contextual marginal distribution, its next-token prediction averaged over reference contexts. The difference between the two surprisals, contextual information gain (CIG), is the pointwise mutual information between context and token under the model. We measure both terms on 790 public checkpoints from seven model families (14M to 12B parameters) and 206 held-out texts, and we judge every trend against each model's own checkpoint-to-checkpoint noise. Where learning rate and data mixture are documented to be constant, the loss is still falling at 173 times the Chinchilla-optimal budget. At matched training tokens, larger models improve faster per doubling on all four model-size ladders (same data, different sizes). An additive scaling form, by contrast, predicts no dependence on size. Late in training, only the 70M and 160M Pythia models degrade. Models learn the unconditional term early, since it supplies 40 to 54% of the fall in loss in the first thousand steps of twelve Pythia runs. Afterwards, against a reference that covers the evaluated vocabulary, it supplies under 3% in thirteen of fifteen runs. Against a small reference the same term appears to drift, yet this drift is a systematic error of the estimate, proportional to the share of evaluated tokens that the reference lacks. Finally, articles that predate the training corpus hold a per-token advantage over later articles, which we locate in the unconditional term. It appears within a thousand steps at every model size, and token counts without any model reproduce it.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 7 |
| practical impact | 8 |
| reproducibility | 2 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: checkpoint
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Anton Kovalev, Raphael Anaadumba, Nazim A. Belabbaci, Mohammad Arif Ul Alam
- 发布：2026-12-30；更新：2026-12-30
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
