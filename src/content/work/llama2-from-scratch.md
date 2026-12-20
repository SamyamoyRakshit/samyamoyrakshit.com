---
title: Llama 2, from scratch
short: Llama 2
kind: scratch
paper:
  title: "Llama 2: Open Foundation and Fine-Tuned Chat Models"
  authors: Touvron et al.
  year: "2023"
  url: https://arxiv.org/abs/2307.09288
summary: An 18.7M-parameter Bengali Llama 2, pre-trained from random weights on one laptop. It writes fluent, newspaper-style Bengali, and the facts in it are invented.
highlights:
  - Pre-trained an 18.7M-parameter Llama 2 from random weights on 737M tokens of Bengali web text from FineWeb-2, reading the data once in 44 h 06 m on one 16GB M1. On text it never trained on, it scored 0.4863 bits per byte (lower is better), 56.5% below a unigram baseline (1.1173) that knows only how common each token is.
  - Hand-wrote the four main changes Llama makes to GPT-2, following the Llama papers and Meta's reference code. RMSNorm normalizes without subtracting the mean, so it takes one pass instead of two. RoPE replaces GPT-2's learned positional embedding. Instead of adding a position vector to the input once, it rotates the queries and keys in every layer. SwiGLU adds a learned gate inside the feed-forward layer. Grouped-query attention lets 8 query heads share 2 key/value heads, so there are 4× fewer keys and values to hold in memory.
  - Wrote a sampler for the single pass. It cuts the 737M-token file into 256-token windows and reads them in shuffled order, so every token is seen once. Picking windows at random, as the GPT-2 rebuild did, would have skipped 36.6% of the text and read 26.6% of it twice or more.
specs:
  # Same convention as the other rebuilds: a tilde is a rounded magnitude, a
  # bare figure a measurement. 18,684,288 params and 737,133,647 tokens are
  # rounded; the run time and the bits per byte are as measured.
  - { label: Params, value: "~18.7M" }
  - { label: Tokens, value: "~737M" }
  - { label: Pre-trained, value: "44h 06m" }
  - { label: Bits/byte, value: "0.4863" }
year: "2026"
role: Everything — data pipeline, implementation, pre-training, evaluation
stack: [PyTorch, Python]
links:
  repo: https://github.com/SamyamoyRakshit/papers-from-scratch/tree/main/LLaMA
order: 5
featured: true
---

The write-up is already published: src/content/blog/llama2-from-scratch/ARTICLE.md.