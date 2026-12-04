---
title: "Xing-Audio4.0-ASR Technical Report"
description: "Traditional Automatic Speech Recognition (ASR) focuses primarily on verbatim transcription, limiting its ability to support text normalization, disfluency removal, dialect translation, and contextual adaptation."
---

**评分：45/100** · LLM 高效推理 > 模型与算法效率 > 压缩、稀疏与蒸馏

[论文原文](https://arxiv.org/abs/2612.01575) · [PDF](https://arxiv.org/pdf/2612.01575)

## 一句话摘要

Traditional Automatic Speech Recognition (ASR) focuses primarily on verbatim transcription, limiting its ability to support text normalization, disfluency removal, dialect translation, and contextual adaptation.

## 为什么值得关注

待编辑增强。

## 摘要原文

Traditional Automatic Speech Recognition (ASR) focuses primarily on verbatim transcription, limiting its ability to support text normalization, disfluency removal, dialect translation, and contextual adaptation. We introduce Generative Speech Recognition (GSR), an instruction-following, audio-grounded paradigm with four progressive levels: Verbatim Transcription, Normalized Reformulation, Semantic Reformulation, and Speech-Grounded Structuring. Based on GSR, we present Xing-Audio4.0-ASR, a unified speech foundation model integrating a speech encoder, a Mixture-of-Experts (MoE) adapter, a CTC auxiliary branch, and a pretrained Large Language Model (LLM). We further propose Domino, a speculative decoding framework that accelerates autoregressive generation by 3.67x-7.98x through parallel block drafting and low-rank logit-space correction. Trained on a large-scale corpus covering 13 language and dialect categories and 60 regional varieties, Xing-Audio4.0-ASR adopts a three-stage pipeline involving ReCoT self-distillation, structured fine-tuning, and reinforcement learning with verifiable rewards. We evaluate the model using GSREval, public benchmarks, and internal telecommunications datasets, covering ASR, dialect translation, contextual understanding, summarization, speaker diarization, and turn state detection. Results demonstrate competitive performance, including 25.48% WER on GigaSpeechBench, 11.95% WER on WenetSpeech dialect subsets, 4.61%-5.90% DER on public meeting benchmarks, and up to 98.92% turn detection accuracy. Evaluation scripts and protocols will be released to support reproducible research.

## 质量评分

| 维度 | 得分 |
|---|---:|
| relevance | 12 |
| novelty | 6 |
| rigor | 13 |
| practical impact | 8 |
| reproducibility | 3 |
| credibility | 3 |

## 证据与限制

- taxonomy keywords: distillation
- quantitative claim detected
- no code link detected in metadata

## 元数据

- 作者：Bing Ma, Boqing Liu, Changhao Shan, Chao Wang, Guangmin Xia, Hang Lv, Hongjie Chen, Hui Zhang, Jian Kang, Jie Li, Jing Zhou, Kelan Kuang, Mengjie Du, Miao Liu, Pengyu Xu, Qihan Hu, Qing Wang, Wenxin Duo, Xuechao Zhu, Yan Yang, Yanbing Yang, Yi Liu, Yiming Zhou, Yongxiang Li, Yu Chen, Zhongjiang He
- 发布：2026-12-01；更新：2026-12-02
- 来源：arXiv RSS；Venue：未确认
- 代码：未发现
- 阅读深度：metadata
