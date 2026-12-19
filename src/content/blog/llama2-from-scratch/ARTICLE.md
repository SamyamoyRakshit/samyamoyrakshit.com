---
title: 'Pre-training a Bengali Llama 2 From Scratch on a 16GB M1 Mac: RMSNorm, RoPE, SwiGLU and GQA, Built by Hand'
description: 'An 18.7M-parameter Llama 2 pre-trained from random weights on 737M tokens of Bengali web text, in 44 hours on one M1. It writes like a Bengali newspaper and invents its facts.'
pubDate: 2026-12-20
tags: [Llama, pytorch, from-scratch, nlp, bengali]
cover: ./images/llama_cover.png
coverAlt: '44 h 06 m of pre-training on one 16GB M1 Mac: 18.7M parameters, 737M tokens, 11,250 steps, from random weights on Bengali web text. On the right, the decoder stack: token embeddings with no position table go in at the top, through eight blocks of RMSNorm, grouped-query attention with RoPE, RMSNorm and SwiGLU, and a final RMSNorm and an untied output layer predict the next token.'
draft: false
---

**No CUDA, no 2T tokens, no `from_pretrained`.** An 18.7M-parameter Llama 2, written in plain PyTorch from the two Llama papers and Meta's [`model.py`](https://github.com/meta-llama/llama/blob/main/llama/model.py), and pre-trained from random weights on Bengali web text on a single 16GB M1. It read 737M tokens once, in 44 hours. It writes like a Bengali newspaper, and most of what it says is invented.

[Source on GitHub](https://github.com/SamyamoyRakshit/papers-from-scratch/tree/main/LLaMA)


## 1 Start with the result

The model was scored on 2.86M tokens it never trained on, from [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2)'s own Bengali test split:

| model | loss (nats per token) | perplexity | bits per byte |
|---|---|---|---|
| uniform: all 8,192 tokens equally likely | 9.0109 | 8,192 | 1.2911 |
| unigram: how common each token is, no context | 7.7981 | 2,436 | 1.1173 |
| **this Llama, after 11,250 steps** | **3.3940** | **29.8** | **0.4863** |

The loss is the average of −ln p over every true next token: how surprised the model was, in nats. Perplexity is e to the loss, 29.8: on average the model is as unsure as a fair pick among 30 tokens, out of 8,192. Bits per byte is the same surprise divided by the size of the text in UTF-8, so it doesn't depend on how the tokenizer cut the text. The scored text is 2,863,872 tokens, the 11,187 full 256-token windows of the test set's 2,863,931, and 28,835,900 bytes, about 10 bytes per token (`<|endoftext|>` counts 0 bytes: it is a marker, not text). Every row converts the same way:

$$
\text{bits per byte} = \frac{\text{loss}}{\ln 2} \times \frac{2{,}863{,}872 \text{ tokens}}{28{,}835{,}900 \text{ bytes}}
$$

Dividing by ln 2 = 0.6931 turns nats into bits.

**The uniform row** guesses p = 1/8,192 for every token, whatever the text says:

| | calculation | result |
|---|---|---|
| loss | −ln(1/8,192) = ln 8,192, the same for every token | 9.0109 |
| perplexity | e<sup>9.0109</sup> | 8,192 |
| bits per byte | 9.0109 / 0.6931 = 13 bits per token (8,192 = 2<sup>13</sup>), × 2,863,872 / 28,835,900 | 1.2911 |

**The unigram row** knows how common each token is, and nothing else. Count every id in the 737,133,647 training tokens, add 1 to each count so no id gets p = 0 (51 ids never appear), and divide by the new total. This is Laplace, or add-one, smoothing. Adding 1 to all 8,192 counts adds the vocabulary size, 8,192, to the total:

$$
p = \frac{\text{count} + 1}{737{,}133{,}647 + 8{,}192} = \frac{\text{count} + 1}{737{,}141{,}839}
$$

For the full stop that is 32,593,663 / 737,141,839 = 0.0442. Some of the results:

| rank by count | token | id | count in training text | p | −ln p, nats |
|---|---|---|---|---|---|
| 1st | `।`, the Bengali full stop | 275 | 32,593,662 | 0.0442 | 3.12 |
| 2nd | `,` | 44 | 14,988,551 | 0.0203 | 3.90 |
| 3rd | newline (`\n`) | 10 | 10,199,189 | 0.0138 | 4.28 |
| 4,001st | `াপ্ত`, the tail of প্রাপ্ত ("received") | 1,848 | 34,484 | 0.0000468 | 9.97 |

The four rows are only examples. The loss averages over the test set: each of the 2,863,872 scored tokens adds −ln p of its own id to the loss, whatever came before it. A full stop adds 3.12 nats every time it appears, and `াপ্ত` adds 9.97. (A nat is the unit of −ln p, with the natural log; with log₂ the same surprise is counted in bits.) Grouped by id:

| token | times in the test set | × −ln p | loss added, nats |
|---|---|---|---|
| `।` | 124,561 | 3.1187 | 388,468 |
| `,` | 58,650 | 3.8955 | 228,471 |
| `\n` | 39,316 | 4.2805 | 168,292 |
| `াপ্ত` | 136 | 9.9700 | 1,356 |
| … 8,110 more ids: 8,114 of the 8,192 appear in the test set, 4 are shown above | | | … |
| **total: 8,114 distinct ids** | **2,863,872** | | **22,332,797** |

Each row is just times × −ln p: 124,561 full stops × 3.1187 nats each = 388,468 nats. The total is summed in code from unrounded p, so adding up rounded rows would drift by a few nats. The other 78 ids never occur in the test set, so they add nothing. (They are not the same as the 51 ids missing from the training text: training text and test set are counted separately.)

| | calculation | result |
|---|---|---|
| loss | 22,332,797 nats / 2,863,872 tokens | 7.7981 |
| perplexity | e<sup>7.7981</sup> | 2,436 |
| bits per byte | 7.7981 / 0.6931 = 11.25 bits per token, × 2,863,872 / 28,835,900 | 1.1173 |

**The model** converts the same way: 3.3940 / 0.6931 = 4.897 bits per token, × 2,863,872 / 28,835,900 = 0.4863. That is 1 − 0.4863 / 1.1173 = **56.5% below the unigram row**. The unigram already knows which tokens are common, so the gap between them is what 8 layers learned from context.

Its single top guess was the true next token 37.2% of the time, and the true token was among its top 5 guesses 58.2% of the time.

None of this compares with the [GPT post](https://samyamoyrakshit.com/blog/gpt2-from-scratch/)'s 0.6545 bits per byte. That model read Bengali Wikipedia; this one read web text, a different distribution with a different test set.

Here is what the number buys. Given the prompt কলকাতা (Kolkata), at temperature 1.0 and top-k 40, with seed 42:

> কলকাতা মেট্রোর কাছে একটি লোঞ্জের নীচে বাস দাঁড়ালে তার পর সেখান থেকে বেরিয়ে যেতে হয় বলে অভিযোগ পুলিশের। অভিযোগটি খতিয়ে দেখে ব্যবস্থা নেওয়া হবে বলে জানান তিনি।
>
> এক পুলিশ আধিকারিক বলেন, ‘‘বাসের উপর চাপ থাকায় যাত্রী না থাকায় লোঞ্জ চালানো সম্ভব হচ্ছিলনা। আমাদের অনুরোধে পুলিশ যাত্রীকে ছেড়ে দিই। এর ফলে আমরা যাত্রীদের আরও খারাপের দিকে নিয়ে যেতে পেরেছি।’’
>
> *Police complain that when a bus stops under a "lonj" near the Kolkata Metro, then [someone] has to get out from there. He said the complaint would be looked into and action taken. / A police officer said, "With the pressure on the bus and no passengers, running the lonj was not possible. At our request the police let the passenger go. As a result we were able to take the passengers further towards the worse."*

**The form is mostly right.** It reads like a Bengali news report: a claim credited at the end of the sentence (বলে অভিযোগ পুলিশের, "so the police complain"), reported speech (বলে জানান তিনি, "he said that"), Bengali quote marks and a paragraph break.

**The meaning is not.** লোঞ্জ ("lonj") isn't a word, and the last sentence makes no sense. The grammar slips once too: in পুলিশ যাত্রীকে ছেড়ে দিই, দিই is the first-person "I let go", but the subject is the police. At 18.7M parameters, grammar and register come long before facts and logic, and even the grammar isn't finished.

**It stopped on its own.** The sample has 79 new tokens, not the 80 asked for: the model wrote `<|endoftext|>`, the marker that ends every document in its training text, and generation stopped there.

That is what to expect at this size. Llama 2's smallest model is 360 times larger and read 2T tokens; this one read 737M. So the result is not the main subject of this post. The main subject is the four parts Llama changed inside GPT's decoder block: RMSNorm, RoPE, SwiGLU and GQA. The KV cache isn't a change, but it gets a section too: GQA exists to make the KV cache smaller, so it can't be understood without it. Each gets a section, worked through with numbers small enough to check on paper: RMSNorm ([section 3](#3-rmsnorm-fix-the-size-skip-the-centring)), RoPE ([4](#4-rope-turn-q-and-k-instead-of-adding-a-position)), SwiGLU ([5](#5-swiglu-a-gate-times-a-value)), the KV cache ([6](#6-the-kv-cache-why-generation-repeats-work)) and GQA ([7](#7-gqa-share-the-keys-and-values-keep-the-queries)). The training run is [section 10](#10-training-44-hours-on-one-m1).

---

## 2 From GPT-2 to Llama 2

The [GPT post](https://samyamoyrakshit.com/blog/gpt2-from-scratch/) built GPT-2. Llama keeps its shape: a stack of pre-norm decoder blocks, each a causal self-attention and a feed-forward network, each added back to a residual stream. What Llama swaps is the parts:

| | GPT-2 (previous post) | Llama 2 (this post) | section |
|---|---|---|---|
| norm | LayerNorm | RMSNorm | [3](#3-rmsnorm-fix-the-size-skip-the-centring) |
| positions | a learned table, added to the input once | RoPE: q and k turned by their position, in every layer | [4](#4-rope-turn-q-and-k-instead-of-adding-a-position) |
| feed-forward | GELU, 2 matrices | SwiGLU, 3 matrices | [5](#5-swiglu-a-gate-times-a-value) |
| attention | 8 query heads, 8 key/value heads | 8 query heads, 2 key/value heads (GQA) | [6](#6-the-kv-cache-why-generation-repeats-work), [7](#7-gqa-share-the-keys-and-values-keep-the-queries) |
| output layer | tied: the token table, transposed | its own matrix | [8](#8-around-the-blocks) |
| biases, dropout | yes, 0.1 | none | [8](#8-around-the-blocks) |
| tokenizer | byte-level BPE, 8,192 tokens, trained on Wikipedia | the same code and size, retrained on web text | [9](#9-data-737m-tokens-of-bengali-web-text) |
| size here | 6 blocks × 256 wide, 6,901,760 parameters | 8 blocks × 384 wide, 18,684,288 parameters | [8](#8-around-the-blocks) |

Here it is at the size that fits a 16GB M1, with আমি ভাত খাই ("I eat rice") going in at the top:

<style>
  /* Presentation attributes on each element are the always-works layer (plain
     hex, survives any renderer that strips this block). These rules re-style the
     same elements through the site tokens. CSS beats a presentation attribute,
     so on the site the diagram themes with the ThemeToggle. */
  .dgm{background:var(--code-bg, oklch(0.97 0.0022 95));border:1px solid var(--rule, oklch(0.868 0.0038 95));border-radius:14px;padding:20px 14px;overflow-x:auto;margin:1.6rem 0}
  .dgm svg{display:block;width:100%;height:auto;margin:0 auto}
  .dgm text{font-family:var(--f-mono, ui-monospace,SFMono-Regular,Menlo,monospace)}
  .dg-xink{fill:var(--ink, oklch(0.23 0.023 258))}
  .dg-xmut{fill:var(--ink-muted, oklch(0.42 0.021 258))}
  .dg-xaccent{fill:var(--accent, oklch(0.47 0.175 268))}
  .dg-xamberfg{fill:var(--tint-amber-fg, oklch(0.445 0.09 65))}
  .dg-xskyfg{fill:var(--tint-sky-fg, oklch(0.435 0.114 250))}
  .dg-xvioletfg{fill:var(--tint-violet-fg, oklch(0.44 0.145 300))}
  .dg-xmintfg{fill:var(--tint-mint-fg, oklch(0.42 0.081 168))}
  .dg-node{fill:var(--paper-sunken, oklch(0.902 0.0034 95));stroke:var(--rule, oklch(0.868 0.0038 95))}
  .dg-amber{fill:var(--tint-amber-bg, oklch(0.942 0.042 85));stroke:var(--tint-amber-fg, oklch(0.445 0.09 65))}
  .dg-sky{fill:var(--tint-sky-bg, oklch(0.933 0.033 245));stroke:var(--tint-sky-fg, oklch(0.435 0.114 250))}
  .dg-violet{fill:var(--tint-violet-bg, oklch(0.933 0.031 300));stroke:var(--tint-violet-fg, oklch(0.44 0.145 300))}
  .dg-mintbox{fill:var(--tint-mint-bg, oklch(0.933 0.035 165));stroke:var(--tint-mint-fg, oklch(0.42 0.081 168))}
  .dg-hole{fill:none;stroke:var(--rule-strong, oklch(0.615 0.006 95))}
  .dg-skysolid{fill:var(--tint-sky-fg, oklch(0.435 0.114 250));stroke:var(--tint-sky-fg, oklch(0.435 0.114 250))}
  .dg-flow{stroke:var(--ink-muted, oklch(0.42 0.021 258))}
  .dg-mem{stroke:var(--accent, oklch(0.47 0.175 268))}
  .dg-tie{stroke:var(--tint-amber-fg, oklch(0.445 0.09 65))}
  .dg-group{stroke:var(--rule-strong, oklch(0.615 0.006 95))}
  .dg-ahflow{fill:var(--ink-muted, oklch(0.42 0.021 258))}
  .dg-ahmem{fill:var(--accent, oklch(0.47 0.175 268))}
  /* On a phone, scroll the diagram rather than shrink it, as in the earlier
     posts: this viewBox is 700 wide, and fitting it into a 358px column scales
     the 10.5-15px labels down to 5-7px. The container already scrolls. */
  @media (max-width: 40rem){
    .dgm svg{min-width:620px}
  }
</style>
<figure class="dgm">
  <svg viewBox="0 0 700 900" width="700" height="900" style="max-width:100%;height:auto" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" role="img" aria-label="Llama 2 as built here. Bengali text is cut into token ids by a byte-level BPE tokenizer, GPT's code retrained on this corpus, and looked up in a token table; there is no position table. 8 decoder blocks follow. Each applies RMSNorm, then grouped-query attention with 8 query heads and 2 key/value heads, where RoPE turns q and k by their position and the causal mask lets a token see only the tokens before it; then RMSNorm and a SwiGLU feed-forward. Each sub-layer is added back to the residual stream. A final RMSNorm and an untied output layer give scores over 8,192 tokens for the next token at every position. Tags mark where each change comes from: Llama 1 section 2.2 for RMSNorm, RoPE and SwiGLU, Llama 2 section 2.2 for GQA, and Meta's checkpoint for the untied output layer.">
    <defs><marker id="dgahL-flow" viewBox="0 0 9 9" refX="7.5" refY="4.5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path class="dg-ahflow" d="M0,0 L9,4.5 L0,9 z" fill="#464e59"/></marker><marker id="dgahL-res" viewBox="0 0 9 9" refX="7.5" refY="4.5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path class="dg-ahmem" d="M0,0 L9,4.5 L0,9 z" fill="#324ebb"/></marker></defs>
    <rect class="dg-node" x="170" y="14" width="340" height="50" rx="12" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="340" y="37" fill="#161d28" font-size="15" font-weight="600" text-anchor="middle">আমি ভাত খাই</text>
    <text class="dg-xink" x="340" y="55" fill="#161d28" font-size="11" font-weight="400" text-anchor="middle">“I eat rice”</text>
    <text class="dg-xmut" x="528" y="36" fill="#464e59" font-size="11" font-weight="400" text-anchor="start">UTF-8 text,</text>
    <text class="dg-xmut" x="528" y="51" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">3 bytes per letter</text>
    <path class="dg-flow" d="M340,64 L340,88" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-mintbox" x="170" y="90" width="340" height="64" rx="12" fill="#d4f1e3" stroke="#0b5b44" stroke-width="1.4"/>
    <text class="dg-xmintfg" x="340" y="112" fill="#0b5b44" font-size="14" font-weight="600" text-anchor="middle">Byte-level BPE tokenizer</text>
    <text class="dg-xmintfg" x="340" y="131" fill="#0b5b44" font-size="12.5" font-weight="400" text-anchor="middle">আমি · ␣ভাত · ␣খাই</text>
    <text class="dg-xmintfg" x="340" y="147" fill="#0b5b44" font-size="11" font-weight="400" text-anchor="middle">ids 2558 · 6599 · 7760</text>
    <text class="dg-xaccent" x="150" y="118" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">GPT's BPE, retrained</text>
    <text class="dg-xmut" x="150" y="133" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">not SentencePiece</text>
    <text class="dg-xmut" x="528" y="118" fill="#464e59" font-size="11" font-weight="400" text-anchor="start" letter-spacing=".02em">(B, T) ids</text>
    <text class="dg-xmut" x="528" y="133" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">T ≤ 256</text>
    <path class="dg-flow" d="M340,154 L340,178" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-sky" x="170" y="180" width="340" height="64" rx="12" fill="#d7ecfe" stroke="#0f538d" stroke-width="1.4"/>
    <text class="dg-xskyfg" x="340" y="202" fill="#0f538d" font-size="14" font-weight="600" text-anchor="middle">Token embedding</text>
    <text class="dg-xskyfg" x="340" y="219" fill="#0f538d" font-size="11" font-weight="400" text-anchor="middle">tok_embeddings 8,192 × 384</text>
    <text class="dg-xskyfg" x="340" y="234" fill="#0f538d" font-size="11" font-weight="400" text-anchor="middle">no position table, no dropout</text>
    <text class="dg-xaccent" x="150" y="206" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Llama 1 §2.2</text>
    <text class="dg-xmut" x="150" y="221" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">positions → RoPE</text>
    <text class="dg-xmut" x="528" y="216" fill="#464e59" font-size="11" font-weight="400" text-anchor="start" letter-spacing=".02em">(B, T, 384)</text>
    <rect class="dg-group" x="170" y="270" width="340" height="398" rx="14" fill="none" stroke="#868581" stroke-width="1.3" stroke-dasharray="5 4"/>
    <text class="dg-xvioletfg" x="528" y="292" fill="#603995" font-size="12" font-weight="700" text-anchor="start" letter-spacing=".12em">DECODER BLOCK × 8</text>
    <text class="dg-xmut" x="528" y="309" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">8 copies, own weights</text>
    <path class="dg-flow" d="M340,244 L340,304" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <path class="dg-mem" d="M340,286 H192 V448 H328" fill="none" stroke="#324ebb" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" marker-end="url(#dgahL-res)"/>
    <circle class="dg-ahmem" cx="340" cy="286" r="3.2" fill="#324ebb"/>
    <rect class="dg-violet" x="215" y="306" width="250" height="30" rx="9" fill="#ece5fb" stroke="#603995" stroke-width="1.4"/>
    <text class="dg-xvioletfg" x="340" y="326" fill="#603995" font-size="14" font-weight="600" text-anchor="middle">RMSNorm</text>
    <text class="dg-xaccent" x="150" y="318" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Llama 1 §2.2</text>
    <text class="dg-xmut" x="150" y="333" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">RMSNorm, pre-norm</text>
    <path class="dg-flow" d="M340,336 L340,350" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-violet" x="215" y="352" width="250" height="72" rx="10" fill="#ece5fb" stroke="#603995" stroke-width="1.4"/>
    <text class="dg-xvioletfg" x="340" y="373" fill="#603995" font-size="14" font-weight="600" text-anchor="middle">Grouped-query attention</text>
    <text class="dg-xvioletfg" x="340" y="390" fill="#603995" font-size="11" font-weight="400" text-anchor="middle">8 q heads · 2 k,v heads · 48 dims</text>
    <text class="dg-xvioletfg" x="340" y="410" fill="#603995" font-size="11" font-weight="400" text-anchor="middle">RoPE turns q, k by position</text>
    <text class="dg-xaccent" x="150" y="370" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Llama 2 §2.2</text>
    <text class="dg-xmut" x="150" y="385" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">GQA</text>
    <text class="dg-xaccent" x="150" y="400" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Llama 1 §2.2</text>
    <text class="dg-xmut" x="150" y="415" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">RoPE, not added</text>
    <rect class="dg-xvioletfg" x="530" y="372" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-violet" x="538" y="372" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="546" y="372" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="554" y="372" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="562" y="372" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-xvioletfg" x="530" y="380" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="538" y="380" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-violet" x="546" y="380" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="554" y="380" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="562" y="380" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-xvioletfg" x="530" y="388" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="538" y="388" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="546" y="388" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-violet" x="554" y="388" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-violet" x="562" y="388" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-xvioletfg" x="530" y="396" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="538" y="396" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="546" y="396" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="554" y="396" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-violet" x="562" y="396" width="7" height="7" rx="1.5" fill="#ece5fb" stroke="#603995" stroke-width="0.6"/>
    <rect class="dg-xvioletfg" x="530" y="404" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="538" y="404" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="546" y="404" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="554" y="404" width="7" height="7" rx="1.5" fill="#603995"/>
    <rect class="dg-xvioletfg" x="562" y="404" width="7" height="7" rx="1.5" fill="#603995"/>
    <text class="dg-xmut" x="580" y="384" fill="#464e59" font-size="11" font-weight="400" text-anchor="start">causal mask</text>
    <text class="dg-xmut" x="580" y="399" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">token t sees 0…t</text>
    <path class="dg-flow" d="M340,424 L340,436" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <circle class="dg-node dg-mem" cx="340" cy="448" r="10" fill="#dfdfdc" stroke="#324ebb" stroke-width="1.6"/>
    <path class="dg-mem" d="M335,448 H345 M340,443 V453" fill="none" stroke="#324ebb" stroke-width="1.8" stroke-linecap="round"/>
    <text class="dg-xmut" x="528" y="452" fill="#464e59" font-size="11" font-weight="400" text-anchor="start" letter-spacing=".02em">(B, T, 384)</text>
    <path class="dg-flow" d="M340,458 L340,482" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <path class="dg-mem" d="M340,470 H192 V628 H328" fill="none" stroke="#324ebb" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" marker-end="url(#dgahL-res)"/>
    <circle class="dg-ahmem" cx="340" cy="470" r="3.2" fill="#324ebb"/>
    <rect class="dg-violet" x="215" y="484" width="250" height="30" rx="9" fill="#ece5fb" stroke="#603995" stroke-width="1.4"/>
    <text class="dg-xvioletfg" x="340" y="504" fill="#603995" font-size="14" font-weight="600" text-anchor="middle">RMSNorm</text>
    <path class="dg-flow" d="M340,514 L340,528" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-violet" x="215" y="530" width="250" height="76" rx="10" fill="#ece5fb" stroke="#603995" stroke-width="1.4"/>
    <text class="dg-xvioletfg" x="340" y="551" fill="#603995" font-size="14" font-weight="600" text-anchor="middle">SwiGLU feed-forward</text>
    <text class="dg-xvioletfg" x="340" y="568" fill="#603995" font-size="11" font-weight="400" text-anchor="middle">SiLU(x·w1) ⊙ (x·w3) → w2</text>
    <text class="dg-xvioletfg" x="340" y="584" fill="#603995" font-size="11" font-weight="400" text-anchor="middle">384 → 1,024 → 384</text>
    <text class="dg-xvioletfg" x="340" y="598" fill="#603995" font-size="10.5" font-weight="400" text-anchor="middle">3 matrices, no bias</text>
    <text class="dg-xaccent" x="150" y="558" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Llama 1 §2.2</text>
    <text class="dg-xmut" x="150" y="573" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">SwiGLU, not GELU</text>
    <text class="dg-xmut" x="528" y="560" fill="#464e59" font-size="11" font-weight="400" text-anchor="start">gate × value,</text>
    <text class="dg-xmut" x="528" y="575" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">element by element</text>
    <path class="dg-flow" d="M340,606 L340,616" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <circle class="dg-node dg-mem" cx="340" cy="628" r="10" fill="#dfdfdc" stroke="#324ebb" stroke-width="1.6"/>
    <path class="dg-mem" d="M335,628 H345 M340,623 V633" fill="none" stroke="#324ebb" stroke-width="1.8" stroke-linecap="round"/>
    <path class="dg-flow" d="M340,638 L340,690" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-violet" x="170" y="692" width="340" height="40" rx="11" fill="#ece5fb" stroke="#603995" stroke-width="1.4"/>
    <text class="dg-xvioletfg" x="340" y="717" fill="#603995" font-size="14" font-weight="600" text-anchor="middle">Final RMSNorm</text>
    <path class="dg-flow" d="M340,732 L340,756" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-amber" x="170" y="758" width="340" height="50" rx="12" fill="#f9eacd" stroke="#754812" stroke-width="1.4"/>
    <text class="dg-xamberfg" x="340" y="780" fill="#754812" font-size="14" font-weight="600" text-anchor="middle">Output layer, untied</text>
    <text class="dg-xamberfg" x="340" y="797" fill="#754812" font-size="11" font-weight="400" text-anchor="middle">384 → 8,192, its own weights</text>
    <text class="dg-xaccent" x="150" y="776" fill="#324ebb" font-size="11" font-weight="600" text-anchor="end">Meta's checkpoint</text>
    <text class="dg-xmut" x="150" y="791" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="end">not tied to the table</text>
    <text class="dg-xmut" x="528" y="788" fill="#464e59" font-size="11" font-weight="400" text-anchor="start" letter-spacing=".02em">(B, T, 8192)</text>
    <path class="dg-flow" d="M340,808 L340,832" fill="none" stroke="#464e59" stroke-width="1.8" stroke-linecap="round" marker-end="url(#dgahL-flow)"/>
    <rect class="dg-node" x="170" y="834" width="340" height="50" rx="12" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="340" y="856" fill="#161d28" font-size="14" font-weight="600" text-anchor="middle">Next token, at every position</text>
    <text class="dg-xink" x="340" y="874" fill="#161d28" font-size="12" font-weight="400" text-anchor="middle">আমি→␣ভাত · ␣ভাত→␣খাই</text>
    <text class="dg-xmut" x="528" y="856" fill="#464e59" font-size="11" font-weight="400" text-anchor="start">train: cross-entropy</text>
    <text class="dg-xmut" x="528" y="871" fill="#464e59" font-size="11" font-weight="400" text-anchor="start">generate: sample, append</text>
  </svg>
</figure>

Each tag on the left says where a change comes from. Inside the block, the code is two lines:

```python
def forward(self, x, rope):
    x = x + self.attention(self.attention_norm(x), rope)   # tokens look at earlier tokens
    x = x + self.feed_forward(self.ffn_norm(x))            # each token on its own
    return x
```

The module names follow Meta's checkpoint, so one block's weights are `layers.0.attention_norm.weight`, `layers.0.attention.wq.weight` … `wo.weight`, `layers.0.ffn_norm.weight` and `layers.0.feed_forward.w1.weight`, `w3`, `w2`, the same keys as Llama 2's.

### 2.1 Shapes through one block

One micro-batch: 32 sequences (B) of 256 tokens (T), 384 numbers per token.

| step | shape |
|---|---|
| `x` in | (32, 256, 384) |
| `attention_norm(x)` | (32, 256, 384) |
| `wq`, then split into 8 heads | (32, 256, 384) → (32, **8**, 256, 48) |
| `wk`, `wv`, then split into 2 heads | (32, 256, 96) → (32, **2**, 256, 48) |
| `rope(q)`, `rope(k)` | same shapes; each of the 24 pairs in a head is turned by its position |
| attention, causal, each k,v head shared by 4 q heads | (32, 8, 256, 48) |
| merge the heads, `wo`, add to `x` | (32, 256, 384) |
| `ffn_norm`, then `w1` and `w3` side by side | (32, 256, 1024), twice |
| `silu(gate) * value`, then `w2`, add to `x` | (32, 256, 1024) → (32, 256, 384) |

In and out are the same shape, so blocks stack: the output of `layers[0]` is the input of `layers[1]`.

### 2.2 Llama 1, Llama 2, Llama 3

Everything in the block except GQA comes from the first Llama paper (2023, §2.2), which took each part from an earlier paper: pre-norm with RMSNorm from GPT-3 and Zhang & Sennrich, SwiGLU from PaLM and Shazeer, RoPE from GPT-Neo and Su et al. Llama 2 kept all three and changed three things: 40% more training data (2T tokens), twice the context (4,096 tokens), and grouped-query attention in its 34B and 70B models; its 7B and 13B models still use plain multi-head attention. Llama 3 then used GQA at every size, with 8 key/value heads.

This model is small, but it uses GQA anyway, with Llama 3 8B's ratio of 4 query heads per key/value head (32 to 8 there, 8 to 2 here). Sections 6 and 7 explain why that ratio matters.

---

## 3 RMSNorm: fix the size, skip the centring

### 3.1 Why normalize, and along which direction

In a deep network each layer's output is the next layer's input. If every layer makes the numbers a little bigger, after many layers they explode; a little smaller, and they vanish. A norm resets each vector to a standard size before every sub-layer, so every layer sees inputs on the same scale.

A batch can be normalized along two directions. Two tokens with four features each:

```
               feature 1   feature 2   feature 3   feature 4
token A            1           2           3           4        ← LayerNorm and RMSNorm:
token B            5           6           7           8          one row (one token) at a time
                   ↑
                   BatchNorm: one column (one feature) at a time, across the batch
```

BatchNorm, the default in image models, normalizes each column across the batch. So a token's output depends on what else happens to be in the batch:

| token A = [1, 2, 3, 4], next to | BatchNorm output for A | LayerNorm | RMSNorm |
|---|---|---|---|
| [5, 6, 7, 8] | [−1, −1, −1, −1] | [−1.34, −0.45, 0.45, 1.34] | [0.37, 0.73, 1.10, 1.46] |
| [1, 1, 1, 1] | **[0, 1, 1, 1]** | same | same |

```
BatchNorm(x_j) = (x_j − mean(column j)) / sqrt(var(column j) + eps) · gamma_j + beta_j
```

Depending on the batch is a problem for a language model. Generation runs one token at a time, a batch of one: PyTorch's BatchNorm refuses it in training mode (`Expected more than 1 value per channel when training`), and in eval mode it switches to averages saved during training, so training and inference compute different things. LayerNorm and RMSNorm look only at the token's own row, so the same token gives the same output in any batch, of any size.

### 3.2 LayerNorm minus two things

```
LayerNorm(x) = (x − mean(x)) / sqrt(var(x) + eps) · gamma + beta
RMSNorm(x)   =  x            / sqrt(mean(x²) + eps) · weight
```

On x = [1, 2, 3, 4]:

| | what it computes | output |
|---|---|---|
| LayerNorm | mean 2.5, standard deviation 1.118 | [−1.34, −0.45, 0.45, 1.34]: mean 0, std 1 |
| RMSNorm | RMS = √((1 + 4 + 9 + 16) / 4) = √7.5 = 2.739 | [0.37, 0.73, 1.10, 1.46] |

RMSNorm drops the mean subtraction and the shift `beta`. LayerNorm moves the numbers so they centre on 0 and then rescales them; RMSNorm only rescales.

### 3.3 Why dropping the mean is fine

Zhang & Sennrich (2019) tested which part of LayerNorm actually helps training. Fixing the **size** of the activations does; centring them barely matters. Both norms fix the size:

| input | RMSNorm | LayerNorm |
|---|---|---|
| [1, 2, 3, 4] | [0.37, 0.73, 1.10, 1.46] | [−1.34, −0.45, 0.45, 1.34] |
| × 10 | same | same |
| × 100 | same | same |
| + 10 → [11, 12, 13, 14] | [0.88, 0.96, 1.04, 1.12]: changed | same |

Multiply x by 10 and its RMS grows by 10 too, so the 10 cancels: (10x) / (10 · rms(x)) = x / rms(x). The one thing LayerNorm does that RMSNorm doesn't is ignore a shift, and that turned out not to matter.

What survives the norm is the **direction**. [3, 4], [6, 8] and [30, 40] point the same way at three sizes, and RMSNorm maps all three to [0.85, 1.13]. [4, −3] points another way and comes out as [1.13, −0.85]. The norm throws away each token's size and keeps its direction, which is the part the next layer reads.

There is no `beta` either. In LayerNorm, `beta` lets the model put back an offset that the centring took away. RMSNorm never centres (for [1, 2, 3, 4] its output's mean is 0.91), so there is nothing to put back.

Why square, then mean, then root:

| step | why |
|---|---|
| square | −4 and +4 both count as big. The plain mean of [−4, 4] is 0, "small"; its RMS is 4. |
| mean | a per-number average, so it doesn't grow with the vector's length |
| root | back to the original units |

It is also cheaper: one pass over the vector instead of two (LayerNorm needs the mean before it can take the variance), and half the parameters. Measured on the M1 at this model's shape, (32, 256, 384), both written op by op as in this repo: LayerNorm 7.39 ms, RMSNorm 4.03 ms. PyTorch's fused kernels, `nn.LayerNorm` and `nn.RMSNorm`, take about 0.5 ms each, so inside one kernel the saved pass matters far less than fusing does.

### 3.4 The weight is gamma

Without a learned scale, every token would leave the norm with length exactly √384 and every feature equally loud. `weight` lets the model choose how loud each feature is. It starts at all 1s. Suppose training learns [1, 1, 2, 0.5]:

```
normalized   [0.37, 0.73, 1.10, 1.46]
× weight     [1,    1,    2,    0.5 ]
output       [0.37, 0.73, 2.19, 0.73]     ← feature 3 louder, feature 4 quieter
```

`weight` is LayerNorm's `gamma` under the name PyTorch, Meta and Hugging Face all use, so the checkpoint key reads `layers.0.attention_norm.weight` as in Llama 2's own checkpoint. It gets no weight decay: decay pulls a parameter toward 0, which for a scale only shrinks the signal.

### 3.5 The code, and why the sum runs in fp32

```python
def forward(self, x):                      # x: (B, T, 384)
    x_fp32 = x.float()
    rms_inv = torch.rsqrt(x_fp32.pow(2).mean(dim=-1, keepdim=True) + self.eps)   # (B, T, 1)
    return (x_fp32 * rms_inv).type_as(x) * self.weight
```

| piece | what it does |
|---|---|
| `dim=-1` | averages along the last dimension, the 384 numbers of one token, so tokens never mix |
| `keepdim=True` | keeps the result (B, T, 1) instead of (B, T), so it broadcasts back across the 384 |
| `rsqrt(v)` | 1/√v in one operation: multiplying by it replaces a root and a divide |
| `eps` | 1e-5, so an all-zero token gives 0 instead of 0 · 1/√0 = NaN |

By hand, one sequence of two tokens with 2 numbers each, x = [[3, 4], [6, 8]], shape (1, 2, 2):

```
mean(x²)     [[12.5], [50.0]]                  (1, 2, 1): one number per token
rsqrt        [[0.2828], [0.1414]]              1/√12.5, 1/√50
x · rsqrt    [[0.85, 1.13], [0.85, 1.13]]      token 2 was twice token 1; now they're equal
```

The `.float()` matters on a GPU that trains in bf16. bf16 keeps fp32's range but only 8 significant bits, about 3 decimal digits, so above 256 only every second whole number exists:

```
torch.tensor(257., dtype=torch.bfloat16)   →  256.0
256 + 1, in bf16                           →  256
1 + 1 + 1 + …, a thousand times, in bf16   →  stalls at 256
```

`mean(x²)` is a sum of 384 squares here and of 4,096 in Llama 2 7B, so RMSNorm upcasts to fp32 for the sum and returns its input's dtype. The norms are a tiny share of the compute, so the fp32 is free. This run trained in fp32 throughout, because the M1 emulates bf16 and runs it 1.7× slower, so on the M1 the line does nothing. It is insurance, as in Meta's code.

### 3.6 Where it sits: pre-norm

| | post-norm (Transformer 2017, BERT) | pre-norm (GPT-2, Llama) |
|---|---|---|
| one sub-layer | x = Norm(x + F(x)) | x = x + F(Norm(x)) |
| the residual stream | squeezed through a norm at every layer | a clean sum: x_L = x_0 + F_1 + … + F_L |
| deep stacks | need careful warmup | train stably |

Llama 1 §2.2: *"we normalize the input of each transformer sub-layer, instead of normalizing the output."* The norm feeds the sub-layer, and the add goes straight onto x. Nothing then normalizes the stream before the output layer, so there is one more RMSNorm after the last block: 2 × 8 + 1 = 17 norms in this model, 6,528 parameters in all.

---

## 4 RoPE: turn q and k instead of adding a position

This section builds on [*Let's understand Positional Encoding from High School Physics*](https://samyamoyrakshit.com/blog/positional-encoding-from-high-school-physics/), which explains the Transformer's sinusoidal positional encoding (PE) as clock hands turning at different speeds. RoPE uses the same clock. What changes is what it does with it.

### 4.1 Symbols first

| symbol | what it is | size here |
|---|---|---|
| m | position of the token that is **looking** (the query side) | 0 … 255 |
| n | position of the token **being looked at** (the key side) | 0 … 255 |
| x_m | the vector of the token at position m, from the embedding table | 384 numbers |
| p_m | PE's position vector for position m: one row of its sin/cos table | 384 numbers |
| W_Q, W_K | learned matrices that make queries and keys. One pair per head, shared by every token at every position | 48 × 384 each |
| q, k | the query of the token at m, the key of the token at n | 48 numbers each |

Why does x have 384 numbers but q only 48? Each of the 8 heads reads the **whole** token (384 in) and squeezes it into its own small space (48 out): head_dim = 384 / 8 = 48. In code, `wq` is one `Linear(384 → 384)`: the 8 heads' 48 × 384 matrices stacked, with the output cut into 8 pieces of 48.

A toy with 4 numbers per token and 2 heads, so head_dim = 2. The weights are made up:

```
x_cat = [1, 2, 3, 4]

head 1:  W_Q1 = [[1, 0, 1, 0],          q1 = [1 + 3,          2 + 4] = [4, 6]
                 [0, 1, 0, 1]]

head 2:  W_Q2 = [[1, 1, 1, 1],          q2 = [1 + 2 + 3 + 4,  1 − 4] = [10, −3]
                 [1, 0, 0, −1]]

in code, one matrix:  wq · x_cat = [4, 6, 10, −3]  →  cut into  [4, 6] | [10, −3]
```

Both heads use every number of "cat"; each mixes them its own way and keeps 2. Keys are made the same way, with W_K.

### 4.2 What goes wrong when the position is added

In the Transformer and in GPT, p is **added** to x at the input, before W_Q and W_K. The attention score between the token at m and the token at n is the dot product of its q and k:

```
score = qᵀ k
      = (W_Q (x_m + p_m))ᵀ  W_K (x_n + p_n)
      = (x_m + p_m)ᵀ  A  (x_n + p_n)              A = W_Qᵀ W_K, the two learned matrices in one
```

Multiply it out and there are four pieces:

| piece | compares | depends on |
|---|---|---|
| x_mᵀ A x_n | word with word | no position |
| x_mᵀ A p_n | word m with the place of n | n alone: an absolute place |
| p_mᵀ A x_n | the place of m with word n | m alone: an absolute place |
| p_mᵀ A p_n | place with place | the gap m − n, **only if** A is an exact rotation |

With numbers: one pair at speed 0.1, A = I, "cat" x_m = (1, 0) looking at a word x_n = (0, 1), and p = (sin, cos) as in PE. The same two words, the same gap of 3, at two places in a sentence:

| piece | 5 → 2 | 105 → 102 |
|---|---|---|
| word, word | 0 | 0 |
| word, place | 0.199 | −0.700 |
| place, word | 0.878 | −0.476 |
| place, place | 0.955 | 0.955 |
| **score** | **2.032** | **−0.220** |

The place-with-place piece holds at 0.955, which is cos 0.3, a function of the gap alone. The two middle pieces move with the absolute positions, and they drag the score with them. A rule like "look 3 tokens back" should score the same at both places, and here it doesn't.

### 4.3 Why training can't fix it

The PE post showed that PE's table already contains a rotation: the row for position pos + k is the row for pos turned by a matrix that depends only on k. So the clock was there in 2017. The problem is where it sits. p is added to x *before* the learned W_Q and W_K, so every score passes through A, and the place-with-place piece stays relative only if A is itself an exact rotation.

A is learned, one number at a time, so training can get close to a rotation but never exactly onto one. For "look 3 back" at speed 0.1, the exact matrix is S = [[0.955, −0.296], [0.296, 0.955]], with each pair written (cos, sin), the order RoPE uses. Leave one number of it 0.096 off:

| m → n, gap 3 | exact S | S with 0.296 → 0.200 |
|---|---|---|
| 10 → 7 | 1.00 | 0.94 |
| 25 → 22 | 1.00 | 1.03 |
| 110 → 107 | 1.00 | 0.97 |

One small error, and the score depends on *where* the two tokens are. To stay relative, A would have to be an exact rotation in every head of every layer, and nothing in the loss steers it there.

RoPE's answer is to stop hoping training finds a rotation and **apply one**. It is computed from cos and sin, so it is always exact, and it is applied *after* W_Q and W_K, so no learned matrix sits between the rotation and the dot product.

<figure class="fig fig--credit">

![Score for a gap of 3 as the query position slides from 0 to 255. The PE curve, with a learned A that keeps only the sine part, swings between about 0 and 0.98: 0.095 at 5 → 2, 0.616 at 105 → 102. The RoPE line stays flat at 0.587.](images/rope_pe_vs_rope.png)

<figcaption>

The same "look 3 back" at every position in the window, one pair at speed 0.1. Dashed: PE's place-with-place piece with a learned A that is far from a rotation (it keeps only the sine part), 0.095 at 5 → 2 and 0.616 at 105 → 102. Solid: RoPE on the pair worked through in [4.5](#45-turning-one-pair), q = (0.8, 0.6) and k = (1, 0), 0.587 everywhere. PE's score swings with the position; RoPE's never moves. *Source: Image by Author.*

</figcaption>

</figure>

### 4.4 The speeds: one clock hand per pair

RoPE cuts each 48-number q and k into 24 pairs. Pair i is a clock hand with its own speed:

$$
\theta_i = 10000^{-2i/48}, \qquad i = 0, 1, \ldots, 23
$$

This is PE's ω_i, with head_dim (48) where PE has d_model. The hand of pair i at position m points at the angle m · θ_i:

| pair i | θ_i, radians per token | tokens per full turn | where the hand is at position 255 |
|---|---|---|---|
| 0 | 1 | 6.3 | 40.6 turns |
| 1 | 0.681 | 9.2 | 27.6 turns |
| 5 | 0.147 | 42.8 | 6.0 turns |
| 9 | 0.0316 | 198.7 | 1.3 turns |
| 10 | 0.0215 | 291.6 | 0.87 turn |
| 15 | 0.00316 | 1,987 | 46° |
| 23 | 0.000147 | 42,807 | 2.1° |

<figure class="fig fig--credit">

![Heatmap of cos(m · θ_i) for 256 positions down and 24 pairs across. Pairs 0 to 9 on the left flicker between red and blue as the position grows; pairs 10 to 23 on the right change slowly or barely at all. A dashed line after pair 9 separates the 10 pairs that finish at least one full turn from the 14 that never do.](images/rope_angle_table.png)

<figcaption>

The whole `cos` table of this model, 256 positions × 24 pairs. Fast pairs on the left flicker from token to token; slow pairs on the right barely change over 256 tokens. *Source: Image by Author.*

</figcaption>

</figure>

Fast pairs tell neighbours apart: tokens 5 and 6 differ by a whole radian in pair 0. Slow pairs tell far-apart tokens apart without wrapping round: pair 15 sits at 0.32 radians at token 100 and 0.63 at token 200.

**Naming trap:** in the code and the config, `theta` (`rope_theta: 10000.0`) is the **base**, not an angle. It is a hyperparameter: Llama 2 uses 10,000, Llama 3 500,000. The speeds θ_i are the tensor `inv_freq`.

### 4.5 Turning one pair

A turn happens in a plane, and a plane needs two numbers, which is why RoPE works on pairs. Pair i of q at position m, written (a, b), is turned by α = m · θ_i:

$$
\begin{bmatrix} a' \\ b' \end{bmatrix} =
\begin{bmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{bmatrix}
\begin{bmatrix} a \\ b \end{bmatrix}
\qquad
\begin{aligned}
a' &= a\cos\alpha - b\sin\alpha \\
b' &= a\sin\alpha + b\cos\alpha
\end{aligned}
$$

One pair, (a, b) = (0.8, 0.6), at m = 5 with θ = 0.1, so α = 0.5 radians (cos 0.5 = 0.8776, sin 0.5 = 0.4794):

```
a′ = 0.8 × 0.8776 − 0.6 × 0.4794 = 0.4144
b′ = 0.8 × 0.4794 + 0.6 × 0.8776 = 0.9101
```

(0.8, 0.6) becomes (0.4144, 0.9101): still length 1, the arrow 0.5 radians further round.

These are the same cos and sin numbers PE uses. The Transformer's `PositionalEncoding(d_model=48)` holds RoPE's `sin` table in its even columns and its `cos` table in its odd ones, to within 8e-6. The difference is the operation. PE puts the numbers *into* a vector and adds it to the word, once. RoPE uses them to *turn* q and k, in every layer. Nothing is added.

If nothing is added, how does a token know where it is? From its row. Tokens arrive in order, so row m of q *is* position m, and RoPE turns row m with row m of its table. Position 0 is turned by 0 radians, so it comes out unchanged.

### 4.6 Why only the gap survives

The dot product of two arrows is |q| · |k| · cos(the angle between them). Turn q by mθ and k by nθ. Had both turned by the same amount, the angle between them would not change, like two clock hands carried round together. Only the difference, (m − n)θ, changes it.

<figure class="fig fig--credit">

![Two unit-circle panels. Left, m = 5 and n = 2: q at (0.414, 0.910), k at (0.980, 0.199). Right, m = 105 and n = 102: q at (0.147, −0.989), k at (−0.714, −0.700). The arrows point in completely different directions in the two panels, but the angle between them is 0.9435 radians in both, and q·k is 0.5870 in both.](images/rope_same_gap.png)

<figcaption>

One pair at speed 0.1. Faint arrows: q = (0.8, 0.6) and k = (1, 0) before turning. Add 100 to both positions and the arrows swing round, but the angle between them stays put. *Source: Image by Author.*

</figcaption>

</figure>

| m, n | q turned by m · 0.1 | k turned by n · 0.1 | q · k |
|---|---|---|---|
| 5, 2 | (0.414, 0.910) | (0.980, 0.199) | **0.587** |
| 105, 102 | (0.147, −0.989) | (−0.714, −0.700) | **0.587** |

The vectors look nothing alike, and the score is identical. Check it with angles: q starts at 0.6435 radians (36.87°), k at 0. The gap adds (5 − 2) × 0.1 = 0.3 radians, so the angle between them is 0.9435, and cos 0.9435 = 0.587.

In algebra: R(m) is the matrix that turns pair i by m·θ_i, 24 small 2 × 2 turns down the diagonal of a 48 × 48 matrix. Turning back by m and then forward by n is a single turn by n − m, so R(m)ᵀ R(n) = R(n − m), and

$$
q_m \cdot k_n = \big(R(m)\,W_Q x_m\big)^{\top} \big(R(n)\,W_K x_n\big) = (W_Q x_m)^{\top}\, R(n-m)\, (W_K x_n)
$$

Content on the outside, only the gap in the middle. The cancellation never looks inside W_Q, W_K or x, so it holds for whatever weights training learns. A random 48-number q and k, through this repo's `RotaryEmbedding`, score −1.5298 at positions (5, 2), at (105, 102) and at (255, 252).

### 4.7 Any length, and behind versus ahead

PE's pairs, (sin, cos), always sit on the unit circle. Real q and k pairs don't: (5, 6) has length √61 = 7.81. A turn moves a point along its own circle, whatever its radius: turned by 1 radian, (5, 6) becomes (−2.35, 7.45), still 7.81 long. Write any pair as r · (cos φ, sin φ); turning it by α gives r · (cos(φ + α), sin(φ + α)).

**RoPE turns q/k pairs of any length r; a turn keeps r, so the same identity holds, scaled by r.** A pair's length says how loudly that pair speaks in the score, and RoPE never touches it. Only the angle carries position.

RoPE can also tell behind from ahead, which PE's place-with-place piece can't (cos(−x) = cos x). The content gives q and k their own starting angles φ_q and φ_k, so one pair scores |q| · |k| · cos(φ_q − φ_k + (m − n)θ), which isn't symmetric in m − n. With the numbers above, the key 3 tokens behind scores 0.587 and the key 3 tokens ahead scores 0.942. In Llama the causal mask hides every key ahead anyway.

### 4.8 What is still learned

RoPE forces every score to depend on content and gap only. It does not choose which gap a head cares about. W_Q and W_K still do that, by choosing which way q and k point.

**"Look 3 back", one pair at θ = 0.1.** W_Q only has to point q 0.3 radians clockwise of k: q = (0.955, −0.296), k = (1, 0). The score by gap:

| gap m − n | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| query at position 10 | 0.955 | 0.980 | 0.995 | **1.000** | 0.995 | 0.980 | 0.955 |
| query at position 110 | 0.955 | 0.980 | 0.995 | **1.000** | 0.995 | 0.980 | 0.955 |

The peak sits at gap 3 everywhere in the sentence. Point all 24 pairs of a head the same way (pair i offset by 3 · θ_i) and the peak is 24.0, and much sharper:

<figure class="fig fig--credit">

![Score summed over 24 pairs, against the gap from −10 to 10. The solid curve, with every pair of q pointing 3 steps behind k, peaks at 24.0 at a gap of 3 and falls to about 19 at gaps 0 and 6. The dashed curve, with no offset, is symmetric around 0. The left half, keys ahead of the query, is shaded as hidden by the causal mask.](images/rope_look_back.png)

<figcaption>

A head that looks 3 tokens back, built from 24 pairs. Solid: every pair of q starts 3 steps behind k. Dashed: no offset, the mirror-image curve PE would give. *Source: Image by Author.*

</figcaption>

</figure>

In one line: PE hopes training learns an exact rotation matrix. RoPE *is* the rotation, so training only has to learn a direction.

### 4.9 Where it sits, and the code

- **After W_Q and W_K, never before.** Turned before, the score would be x_mᵀ R(m)ᵀ A R(n) x_n: the learned A between the two turns again, as in [4.3](#43-why-training-cant-fix-it).
- **On q and k, never v.** Position only has to decide *who attends to whom*, which is the q · k score. v is what gets passed along once that is decided. Turning v by its own position would put absolute position into the output, with nothing to cancel it.
- **In every layer.** RoPE adds nothing to the residual stream, so a layer sees position only by turning its own q and k. Each turn costs 4 multiplies and 2 adds per pair.
- **One table for all 8 layers,** built once in [`llama.py`](https://github.com/SamyamoyRakshit/papers-from-scratch/blob/main/LLaMA/models/llama.py) and passed to every block, as Meta builds one `freqs_cis`. The angles depend on the position and the pair, not on the layer.
- **No parameters.** `cos` and `sin`, 256 × 24 each, are buffers registered with `persistent=False`: they move to the GPU with the model, but they aren't saved in the checkpoint, and loading rebuilds them from the config.

```python
# __init__: the angle table, built once
inv_freq = 1.0 / theta ** (torch.arange(0, head_dim, 2).float() / head_dim)   # θ_i: (24,)
m = torch.arange(max_seq_len).float()                                         # positions: (256,)
angles = torch.outer(m, inv_freq)                                             # row m, column i: m · θ_i
self.register_buffer("cos", angles.cos(), persistent=False)                   # (256, 24)
self.register_buffer("sin", angles.sin(), persistent=False)

# forward: x is q (B, 8, T, 48) or k (B, 2, T, 48)
T = x.shape[-2]
cos, sin = self.cos[:T], self.sin[:T]                # rows 0 … T−1: one per position
pairs = x.float().unflatten(-1, (-1, 2))             # (B, H, T, 24, 2)
a, b = pairs[..., 0], pairs[..., 1]                  # first and second number of each pair
out = torch.stack((a * cos - b * sin, a * sin + b * cos), dim=-1)
return out.flatten(-2).type_as(x)                    # back to (B, H, T, 48)
```

By hand, with head_dim 4 (2 pairs, speeds [1, 0.01]) and two positions:

```
x = [[1, 2, 3, 4],        position 0: angles 0, 0       → unchanged: [1, 2, 3, 4]
     [5, 6, 7, 8]]        position 1: angles 1, 0.01

unflatten:  [5, 6, 7, 8] → [[5, 6], [7, 8]]      a = 5, 7    b = 6, 8

pair (5, 6), turned 1 rad:     (5 · 0.540 − 6 · 0.841,  5 · 0.841 + 6 · 0.540) = (−2.35, 7.45)
pair (7, 8), turned 0.01 rad:  (6.92, 8.07)                                       slow pair: barely moved

out = [[1, 2, 3, 4], [−2.35, 7.45, 6.92, 8.07]]
```

Meta's `model.py` writes each pair as a complex number a + ib and multiplies it by e^{iα} = cos α + i sin α. Multiplied out, that is the same two lines. Written with real cos and sin, as in Karpathy's [llama2.c](https://github.com/karpathy/llama2.c), it needs no complex dtypes on the M1's GPU, and it matches Meta's version to 2e-7.

**One trap: which two numbers make a pair.** Meta's code pairs neighbours, (0, 1), (2, 3), and so on, and so does this one. Hugging Face's [`LlamaForCausalLM`](https://github.com/huggingface/transformers/blob/main/src/transformers/models/llama/modeling_llama.py) pairs number i with number i + 24 instead. Either works if training uses it from the start, but weights trained with one are wrong under the other. Read with Hugging Face's pairing, this model's trained wq and wk raise the loss on 128 validation windows from 3.37 to 5.54 nats. Permuting their rows fixes it: checked on the tiny config, Hugging Face's class with the rows permuted matches this model's logits to 2.38e-07.

### 4.10 Past 256 tokens

The table has 256 rows, one per position, so a 257-token input fails, and generation crops its context to the last 256 tokens. When the window slides, each kept token's position drops by 1, but the gaps between them stay the same, and gaps are all the score sees.

Going beyond the training length is hard for the slow pairs. Pair 0 went round 40 times in training and has seen every angle it can show. Pair 15 never got past 46°; at token 1,000 it would point at 181°, an angle no q or k ever met in training. Every fix used by bigger models slows the slow pairs so their angles stay inside what training saw: a bigger base from the start (Llama 3's 500,000), Position Interpolation (divide every position by the stretch factor), and YaRN (leave the fast pairs alone, slow the slow ones).

| | sinusoidal PE (Transformer) | RoPE (Llama) |
|---|---|---|
| the clock | θ_i = 10000^(−2i/d), sin and cos | the same |
| d in the formula | d_model | head_dim, 48 here |
| operation | **add** p_m to the word | **turn** q and k |
| when | before W_Q, W_K | after W_Q, W_K |
| where | once, at the input | in every attention layer |
| relative position | possible, if training finds an exact rotation | guaranteed |
| behind vs ahead | same score for +k and −k | can differ |
| vector length | changed by the addition | never changed |
| learned parameters | 0 | 0 |

---

## 5 SwiGLU: a gate times a value

The feed-forward network (FFN) is the per-token half of every block: attention mixes tokens, and the FFN works on each token on its own. GPT's FFN is two matrices with GELU between them. Llama's is three matrices, and two of them multiply:

$$
\mathrm{FFN}(x) = w_2\big(\,\mathrm{SiLU}(x\,w_1) \odot (x\,w_3)\,\big), \qquad \mathrm{SiLU}(z) = z \cdot \sigma(z)
$$

where ⊙ multiplies element by element. x·w1 through SiLU is the **gate**: how much gets through. x·w3 is the **value**: what gets through.

### 5.1 SiLU, a smooth ReLU

```
ReLU(z) = max(0, z)
GELU(z) = z · Φ(z)                    Φ = the normal CDF (BERT, GPT-2)
SiLU(z) = z · σ(z) = z / (1 + e^(−z))
```

| z | −4 | −2 | −1 | 0 | 1 | 2 | 4 |
|---|---|---|---|---|---|---|---|
| ReLU | 0 | 0 | 0 | 0 | 1 | 2 | 4 |
| GELU | −0.000 | −0.046 | −0.159 | 0 | 0.841 | 1.954 | 4.000 |
| **SiLU** | −0.072 | −0.238 | −0.269 | 0 | 0.731 | 1.762 | 3.928 |

<figure class="fig fig--credit">

![Left: ReLU, GELU and SiLU from −4 to 4. All three follow z for large z; ReLU is flat 0 for negative z, while SiLU dips to its lowest point at (−1.28, −0.28) and returns toward 0. Right: Swish with β = 0, a straight line z/2; β = 1, SiLU; and β = 10, almost ReLU.](images/swiglu_activations.png)

<figcaption>

SiLU is a smooth ReLU that lets small negatives through. It is Swish with β = 1. *Source: Image by Author.*

</figcaption>

</figure>

- **For big z,** all three give about z.
- **For negative z,** ReLU outputs 0 with a gradient of 0, so a unit stuck there stops learning. SiLU lets a little through (its lowest point is −0.278, at z = −1.28) and keeps a gradient.
- **Sigmoid is back, as a knob.** Sigmoid failed as an activation because its slope vanishes for big inputs. In SiLU it is only a volume knob, σ(z) between 0 and 1, and z itself still goes through. At z = 5, sigmoid's slope is 0.0066 and SiLU's is 1.027.
- **Two names, one function.** The GELU paper (2016) called it SiLU. Ramachandran et al. (2017), letting an automated search at Google Brain try out activation functions, found Swish_β(z) = z · σ(βz): β = 0 gives the straight line z/2, β → ∞ gives ReLU, and β = 1 gives SiLU. PyTorch calls it `F.silu`, "also known as the swish function". The *Swi* in SwiGLU is Swish with β = 1.

### 5.2 Gate and value

In SiLU, z · σ(z), the same number z is both the gate and the value. The gated linear unit (GLU, Dauphin et al. 2017) splits them with a **second weight matrix**, V, the same size as W. V is a full matrix, not a bias:

```
GLU(x) = σ(x W) ⊙ (x V)

gate  = σ(x W)    how much gets through
value = x V       what gets through
```

Shazeer (2020) kept the structure, swapped the activation on the gate, and dropped the biases:

| variant | gate | FFN |
|---|---|---|
| ReLU (the 2017 Transformer) | | max(0, x W1) W2, 2 matrices |
| GLU | σ | (σ(x W) ⊙ x V) W2 |
| Bilinear | none | (x W ⊙ x V) W2 |
| ReGLU | ReLU | (max(0, x W) ⊙ x V) W2 |
| GEGLU | GELU | (GELU(x W) ⊙ x V) W2 |
| **SwiGLU** | **Swish₁ = SiLU** | **(SiLU(x W) ⊙ x V) W2**, 3 matrices |

### 5.3 One unit by hand

x = [1, 2], with 2 hidden units:

```
W (gate)  = [[1,  1], [0.5, −1]]   →   a = x W = [ 2, −1]
V (value) = [[1,  0], [1,    2]]   →   b = x V = [ 3,  4]
```

| unit | gate a | SiLU(a) | value b | SiLU(a) · b | a ReLU FFN would give |
|---|---|---|---|---|---|
| 1 | 2 | 1.762 | 3 | **5.285** | ReLU(2) = 2 |
| 2 | −1 | −0.269 | 4 | **−1.076** | ReLU(−1) = **0**, dead |

Then w2 maps the hidden units (1,024 in this model, 2 here) back to d_model.

- **Unit 2 isn't dead.** It passes a small negative, and its gradient isn't 0.
- **How much and what are separate.** a sets the volume and b sets the content, and both change with every input.

<figure class="fig fig--credit">

![Two heatmaps of one hidden unit's output over the gate a and the value b, each from −5 to 5. Left, a ReLU FFN: the colour changes only from left to right, so the output ignores b. Right, SwiGLU: positive in the top right, negative in the bottom right, near zero along both axes; two marked points show (2, 3) giving 5.28 and (−1, 4) giving −1.08.](images/swiglu_gate.png)

<figcaption>

One hidden unit. Left: ReLU(a) depends on the gate alone, in vertical bands. Right: SiLU(a) · b flips sign with b and shuts when either a or b is near 0. The unit computes a product of two features of x, which one ReLU unit can't. *Source: Image by Author.*

</figcaption>

</figure>

The code is one line, and the names are Meta's:

```python
self.w1 = nn.Linear(384, 1024, bias=False)      # gate
self.w3 = nn.Linear(384, 1024, bias=False)      # value
self.w2 = nn.Linear(1024, 384, bias=False)      # down, back to d_model

return self.w2(F.silu(self.w1(x)) * self.w3(x)) # (B, T, 1024) → (B, T, 384)
```

**Trap:** `w2` is the down projection, not the value; the value is `w3`. Hugging Face names the same three `gate_proj`, `up_proj` and `down_proj`.

### 5.4 Why the hidden width is 1,024

A third matrix costs parameters, so the hidden layer shrinks to keep the total the same:

```
2 matrices, hidden 4d:       2 · d · 4d    = 8d²
3 matrices, hidden d_ff:     3 · d · d_ff  = 8d²     →   d_ff = 8d / 3 = ⅔ · 4d
```

| | d_model | ⅔ · 4 · d_model | d_ff | FFN parameters per layer |
|---|---|---|---|---|
| this model | 384 | 1,024 exactly | **1,024** | 3 × 384 × 1,024 = **1,179,648**, the same as a GELU FFN 384 → 1,536 → 384 |
| Llama 2 7B | 4,096 | 10,922.7 | **11,008** | rounded up to a multiple of 256 by Meta's `multiple_of` |

The compute stays the same too, since each matrix is used once per token. The FFN is three quarters of every block here: 1,179,648 of its 1,549,056 parameters.

### 5.5 Does it help?

Shazeer (2020), Table 1, held-out log-perplexity on T5's pre-training task (lower is better):

| FFN | 65,536 steps | 524,288 steps |
|---|---|---|
| ReLU (baseline) | 1.997 | 1.677 |
| GELU | 1.983 | 1.679 |
| Swish | 1.994 | 1.683 |
| GLU | 1.982 | 1.663 |
| Bilinear | 1.960 | 1.648 |
| ReGLU | 1.953 | 1.645 |
| **SwiGLU** | **1.944** | **1.636** |
| GEGLU | 1.942 | 1.633 |

The gate is the win. Swapping ReLU for Swish alone barely moves the result (1.997 → 1.994); adding the gate does (→ 1.944). Even Bilinear, a gate with no activation at all, beats every plain FFN. GEGLU is a hair better than SwiGLU here (1.942 against 1.944); Llama 1 took SwiGLU from PaLM. As for why it works, the paper's own explanation is one sentence: *"We offer no explanation as to why these architectures seem to work; we attribute their success, as all else, to divine benevolence."*

---

## 6 The KV cache: why generation repeats work

This section is about inference, not the architecture. The code here has no KV cache yet ([6.5](#65-our-code-has-no-cache-yet)). It comes first anyway, because the problem it creates is the reason for GQA in [section 7](#7-gqa-share-the-keys-and-values-keep-the-queries).

### 6.1 One token at a time

Training sees the whole 256-token window in one pass. Generation can't: token 5 doesn't exist until token 4 has been picked. So the sampler loops: run the model, take the last position's scores, pick a token, append it, repeat.

At every step, in every layer, the newest token needs three things:

| what | for | needed again later? |
|---|---|---|
| its own **q** | to ask "which tokens matter to me?" | **no**: later tokens ask with their own q |
| the **k** of every token so far | to score each one | **yes**, at every later step |
| the **v** of every token so far | to mix in what they say | **yes**, at every later step |

So k and v are worth keeping and q never is. Without a cache, every step computes k and v again for the whole context; with one, each token's k and v are computed once, stored, and read back.

<figure class="fig fig--credit">

![Two 7 × 7 grids for generating "The cat sat on the mat .". Left, without a cache: step 1 computes 1 k,v; step 2 computes 2; up to step 7, which computes 7, in orange, 28 in all. Right, with a cache: each step computes only the new token's k,v, in dark blue, and reads the earlier ones from the cache, in light blue, 7 in all.](images/kv_steps.png)

<figcaption>

Generating 7 tokens: 1 + 2 + … + 7 = 28 k,v computations without a cache, 7 with one. For n tokens that is n(n+1)/2 against n: 32,896 against 256 for a full window here. *Source: Image by Author.*

</figcaption>

</figure>

**Why caching is exact.** Token 2's k and v depend only on tokens 0 to 2, because the causal mask hides everything after it. Adding token 5 can't change them, so the k and v computed at step 3 are exactly what a full re-run would compute at step 7. In BERT, with no causal mask, every old token's output changes when a new token arrives, so there is nothing to cache.

**Why training has no cache.** All 256 tokens go through in one pass and the causal mask does the hiding, so each k and v is already computed exactly once. The next batch is new text, with nothing to reuse.

### 6.2 One sentence, end to end

A toy small enough to count by hand. Inference only, one user, one layer, the sentence "I like to eat rice":

| step t | the model sees | and predicts |
|---|---|---|
| 1 | I | like |
| 2 | I like | to |
| 3 | I like to | eat |
| 4 | I like to eat | rice |

- **Width d = 3:** every token is a vector of 3 numbers (384 in this model).
- **Weights:** wq, wk, wv and wo, each 3 × 3 = 9 numbers, 36 in all. They were trained, saved in the checkpoint, and now sit fixed in GPU memory. The FFN's w1, w2 and w3 are weights too, more of them than attention's, and they behave like wq; they're left out to keep the toy small.
- **Math** counts multiply-adds. One token through one 3 × 3 matrix costs 9, through all 4 matrices 36.
- **Memory read** counts the numbers the GPU copies from its memory into its compute units during a step. The 36 weights are copied at every step.

Making q, k and v (x × wq, x × wk, x × wv) is weight math. *Using* them is two matrix multiplies:

```
no cache: all t tokens ask
1)  Q (t × 3)       ×  Kᵀ (3 × t)  →  scores (t × t)     cost  t × t × 3  =  3t²
2)  scores (t × t)  ×  V (t × 3)   →  output (t × 3)     cost  t × t × 3  =  3t²
                                                         total             6t²

cache: only the newest token asks
1)  q (1 × 3)       ×  Kᵀ (3 × t)  →  scores (1 × t)     cost  1 × t × 3  =  3t
2)  scores (1 × t)  ×  V (t × 3)   →  output (1 × 3)     cost  1 × t × 3  =  3t
                                                         total             6t
```

So one query meeting one token costs 6: 3 for q · k, and 3 for weighting that token's v.

**Without a cache,** each step feeds the whole sentence again and keeps nothing:

| step | tokens fed | weight math | attention math (t × t grid) | **math** | **memory read** |
|---|---|---|---|---|---|
| 1 | I | 1 × 36 = 36 | 1 × 1 × 6 = 6 | **42** | 36 weights + 1 × 3 = **39** |
| 2 | I like | 2 × 36 = 72 | 2 × 2 × 6 = 24 | **96** | 36 + 2 × 3 = **42** |
| 3 | I like to | 3 × 36 = 108 | 3 × 3 × 6 = 54 | **162** | 36 + 3 × 3 = **45** |
| 4 | I like to eat | 4 × 36 = 144 | 4 × 4 × 6 = 96 | **240** | 36 + 4 × 3 = **48** |
| **total** | | | | **540** | **174** |

- The memory read is the weights plus 3 numbers per token vector fed in. k and v are rebuilt from those vectors, never read.
- **Rebuilt** means k_I = x_I × wk and v_I = x_I × wv are computed again at steps 2, 3 and 4, with the same result every time.
- Only the last row of the grid is new. The other rows redo the previous step's work.

**With a cache,** each step feeds only the newest token, and the old k and v come from the cache:

| step | token fed | weight math | attention math (1 row) | **math** | **memory read** | cache after |
|---|---|---|---|---|---|---|
| 1 | I | 36 | 1 × 6 = 6 | **42** | 36 + 3 + 0 = **39** | 6 numbers |
| 2 | like | 36 | 2 × 6 = 12 | **48** | 36 + 3 + 6 = **45** | 12 |
| 3 | to | 36 | 3 × 6 = 18 | **54** | 36 + 3 + 12 = **51** | 18 |
| 4 | eat | 36 | 4 × 6 = 24 | **60** | 36 + 3 + 18 = **57** | 24 |
| **total** | | | | **204** | **192** | |

- The memory read is the weights, plus the new token's 3 numbers, plus 6 per old token: its stored k and v.
- **The cache after step 2** holds k_I, v_I, k_like and v_like: 4 vectors × 3 numbers = 12.
- **Step 2's attention:** q_like meets [k_I, k_like], 2 × 3 = 6, and then the scores weight [v_I, v_like], another 6. There is no q_I row: its job was to predict "like", and that was done at step 1.

**Only k and v are stored.** Everything else is used once and dropped:

| thing | stored? |
|---|---|
| k, v | **yes**: this is the cache |
| q | no: only the newest token's q is needed, once |
| scores, q · k | no: used at once by the softmax |
| output, scores × v | no: passed on to wo and the FFN |

Step 4, side by side:

<figure class="dgm">
  <svg viewBox="0 0 700 414" width="700" height="414" style="max-width:100%;height:auto" font-family="ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" role="img" aria-label="Step 4 of generating I like to eat rice, with one layer and 3 numbers per token. Without a cache, all 4 tokens go through the weights again, costing 144 multiply-adds, and the 4 by 4 grid of query-key scores is filled, costing 96, of which only the last row is new: 240 in all. With a cache, only the newest token eat goes through the weights, costing 36; the keys and values of I, like and to are read from the cache; one row of 4 scores costs 24: 60 in all. Both predict rice.">
    <defs><marker id="dgahK-flow" viewBox="0 0 9 9" refX="7.5" refY="4.5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path class="dg-ahflow" d="M0,0 L9,4.5 L0,9 z" fill="#464e59"/></marker><marker id="dgahK-res" viewBox="0 0 9 9" refX="7.5" refY="4.5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse"><path class="dg-ahmem" d="M0,0 L9,4.5 L0,9 z" fill="#324ebb"/></marker></defs>
    <text class="dg-xvioletfg" x="175" y="26" fill="#603995" font-size="12" font-weight="700" text-anchor="middle" letter-spacing=".12em">NO CACHE</text>
    <text class="dg-xmut" x="175" y="44" fill="#464e59" font-size="11" font-weight="400" text-anchor="middle">step 4 re-feeds all 4 tokens</text>
    <text class="dg-xaccent" x="525" y="26" fill="#324ebb" font-size="12" font-weight="700" text-anchor="middle" letter-spacing=".12em">WITH A CACHE</text>
    <text class="dg-xmut" x="525" y="44" fill="#464e59" font-size="11" font-weight="400" text-anchor="middle">step 4 feeds only “eat”</text>
    <path class="dg-group" d="M350,14 V400" fill="none" stroke="#868581" stroke-width="1" stroke-dasharray="4 4"/>
    <rect class="dg-node" x="51.0" y="62" width="56" height="26" rx="7" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="79.0" y="80" fill="#161d28" font-size="12" font-weight="600" text-anchor="middle">I</text>
    <rect class="dg-node" x="115.0" y="62" width="56" height="26" rx="7" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="143.0" y="80" fill="#161d28" font-size="12" font-weight="600" text-anchor="middle">like</text>
    <rect class="dg-node" x="179.0" y="62" width="56" height="26" rx="7" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="207.0" y="80" fill="#161d28" font-size="12" font-weight="600" text-anchor="middle">to</text>
    <rect class="dg-node" x="243.0" y="62" width="56" height="26" rx="7" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="271.0" y="80" fill="#161d28" font-size="12" font-weight="600" text-anchor="middle">eat</text>
    <text class="dg-xink" x="175" y="108" fill="#161d28" font-size="11.5" font-weight="600" text-anchor="middle">wq, wk, wv, wo: 4 tokens × 36 = 144</text>
    <text class="dg-xmut" x="175" y="123" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="middle">k, v of I, like, to rebuilt again</text>
    <text class="dg-xmut" x="111" y="158" fill="#464e59" font-size="9.5" font-weight="600" text-anchor="end">k →</text>
    <text class="dg-xmut" x="134.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">I</text>
    <text class="dg-xmut" x="168.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">like</text>
    <text class="dg-xmut" x="202.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">to</text>
    <text class="dg-xmut" x="236.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">eat</text>
    <text class="dg-xmut" x="111" y="144" fill="#464e59" font-size="9.5" font-weight="600" text-anchor="end">q ↓</text>
    <text class="dg-xmut" x="111" y="187.0" fill="#464e59" font-size="10" font-weight="400" text-anchor="end">I</text>
    <rect class="dg-node" x="118" y="167" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-hole" x="152" y="167" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <rect class="dg-hole" x="186" y="167" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <rect class="dg-hole" x="220" y="167" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <text class="dg-xmut" x="111" y="221.0" fill="#464e59" font-size="10" font-weight="400" text-anchor="end">like</text>
    <rect class="dg-node" x="118" y="201" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-node" x="152" y="201" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-hole" x="186" y="201" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <rect class="dg-hole" x="220" y="201" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <text class="dg-xmut" x="111" y="255.0" fill="#464e59" font-size="10" font-weight="400" text-anchor="end">to</text>
    <rect class="dg-node" x="118" y="235" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-node" x="152" y="235" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-node" x="186" y="235" width="32" height="32" rx="4" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.2"/>
    <rect class="dg-hole" x="220" y="235" width="32" height="32" rx="4" fill="none" stroke="#868581" stroke-width="1.1" stroke-dasharray="3 3"/>
    <text class="dg-xmut" x="111" y="289.0" fill="#464e59" font-size="10" font-weight="400" text-anchor="end">eat</text>
    <rect class="dg-amber" x="118" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="152" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="186" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="220" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <text class="dg-xmut" x="261" y="221.0" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">rows 1–3:</text>
    <text class="dg-xmut" x="261" y="235.0" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">redo of</text>
    <text class="dg-xmut" x="261" y="249.0" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">steps 1–3</text>
    <text class="dg-xamberfg" x="261" y="289.0" fill="#754812" font-size="10.5" font-weight="600" text-anchor="start">new</text>
    <text class="dg-xink" x="175" y="316" fill="#161d28" font-size="11.5" font-weight="600" text-anchor="middle">scores, then × V: 4 × 4 × 6 = 96</text>
    <text class="dg-xmut" x="175" y="332" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="middle">dashed: hidden by the mask, still multiplied</text>
    <rect class="dg-amber" x="75" y="352" width="200" height="40" rx="10" fill="#f9eacd" stroke="#754812" stroke-width="1.4"/>
    <text class="dg-xamberfg" x="175" y="377" fill="#754812" font-size="13" font-weight="700" text-anchor="middle">math 144 + 96 = 240</text>
    <rect class="dg-node" x="497.0" y="62" width="56" height="26" rx="7" fill="#dfdfdc" stroke="#d4d3d1" stroke-width="1.4"/>
    <text class="dg-xink" x="525" y="80" fill="#161d28" font-size="12" font-weight="600" text-anchor="middle">eat</text>
    <text class="dg-xink" x="525" y="108" fill="#161d28" font-size="11.5" font-weight="600" text-anchor="middle">wq, wk, wv, wo: 1 × 36 = 36</text>
    <text class="dg-xmut" x="525" y="123" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="middle">only the new token</text>
    <text class="dg-xmut" x="461" y="158" fill="#464e59" font-size="9.5" font-weight="600" text-anchor="end">k →</text>
    <text class="dg-xmut" x="484.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">I</text>
    <text class="dg-xmut" x="518.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">like</text>
    <text class="dg-xmut" x="552.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">to</text>
    <text class="dg-xmut" x="586.0" y="158" fill="#464e59" font-size="10" font-weight="400" text-anchor="middle">eat</text>
    <rect class="dg-sky" x="468" y="167" width="32" height="32" rx="4" fill="#d7ecfe" stroke="#0f538d" stroke-width="1.2"/>
    <rect class="dg-sky" x="502" y="167" width="32" height="32" rx="4" fill="#d7ecfe" stroke="#0f538d" stroke-width="1.2"/>
    <rect class="dg-sky" x="536" y="167" width="32" height="32" rx="4" fill="#d7ecfe" stroke="#0f538d" stroke-width="1.2"/>
    <rect class="dg-skysolid" x="570" y="167" width="32" height="32" rx="4" fill="#0f538d" stroke="#0f538d" stroke-width="1.2"/>
    <text class="dg-xskyfg" x="461" y="187.0" fill="#0f538d" font-size="10" font-weight="600" text-anchor="end">k, v cache</text>
    <text class="dg-xmut" x="611" y="181.0" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">3 read,</text>
    <text class="dg-xmut" x="611" y="195.0" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="start">1 stored</text>
    <text class="dg-xmut" x="461" y="289.0" fill="#464e59" font-size="10" font-weight="400" text-anchor="end">q of eat</text>
    <rect class="dg-amber" x="468" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="502" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="536" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <rect class="dg-amber" x="570" y="269" width="32" height="32" rx="4" fill="#f9eacd" stroke="#754812" stroke-width="1.2"/>
    <text class="dg-xamberfg" x="611" y="289.0" fill="#754812" font-size="10.5" font-weight="600" text-anchor="start">new</text>
    <text class="dg-xink" x="525" y="316" fill="#161d28" font-size="11.5" font-weight="600" text-anchor="middle">one row, then × V: 4 × 6 = 24</text>
    <text class="dg-xmut" x="525" y="332" fill="#464e59" font-size="10.5" font-weight="400" text-anchor="middle">cache after: 4 tokens × 6 = 24 numbers</text>
    <rect class="dg-amber" x="425" y="352" width="200" height="40" rx="10" fill="#f9eacd" stroke="#754812" stroke-width="1.4"/>
    <text class="dg-xamberfg" x="525" y="377" fill="#754812" font-size="13" font-weight="700" text-anchor="middle">math 36 + 24 = 60</text>
  </svg>
</figure>

| | no cache | cache |
|---|---|---|
| math at step 4 | 240 | 60: 4× less, the context length |
| math over 4 steps | 540 | 204 |
| math per step grows like | t² | t |
| memory read over 4 steps | 174 | 192 |
| predicts | "rice" | the same "rice" |

- **The memory read barely changes.** The 36 weights are copied at every step either way. The cache reads slightly more: 6 numbers per old token (its stored k and v) instead of 3 (its raw vector).
- **The cache costs storage.** It holds 6 numbers per token until the sentence ends: 24 after step 4.
- **The cache's size equals the attention math, at every step:** 12 and 12 at step 2, 24 and 24 at step 4. One counts numbers stored and the other multiply-adds, but every stored number is used in exactly one multiply-add: each k number once in q · k, each v number once in weighting v.
- **The bottleneck moves.** With the cache, step 4 reads 57 numbers to do 60 multiply-adds. Without it, 48 numbers for 240 multiply-adds: busier, but mostly redoing old work. [6.4](#64-the-new-bottleneck-the-gpu-waits-on-memory) explains why that ratio is the whole story.

**With a batch of 32 users,** the weights are still copied once per step and shared: the 32 newest tokens meet wq in one multiply. Math is ×32, and so is the cache, because each user has their own sentence. In this model that multiply is (32 × 384) × (384 × 384) → (32 × 384), with one wq per layer, 8 in the checkpoint.

### 6.3 What the cache costs: memory

```
cache per token = 2 × layers × k,v heads × head_dim × bytes per number
                  ↑
                  k and v
```

Worked out for Llama 2 7B, in fp16 (2 bytes), with 1 KiB = 1,024 bytes:

```
per token = 2 × 32 layers × 32 k,v heads × 128 head_dim × 2 bytes
          = 524,288 bytes
          = 512 KiB

one 4,096-token sequence = 512 KiB × 4,096 = 2,097,152 KiB = 2 GiB
```

| model | layers | k,v heads | head_dim | dtype | per token | one full sequence |
|---|---|---|---|---|---|---|
| **this model** (GQA) | 8 | 2 | 48 | fp32 | 6 KiB | 1.5 MiB at 256 tokens |
| this model, if MHA | 8 | 8 | 48 | fp32 | 24 KiB | 6 MiB |
| Llama 2 7B (MHA) | 32 | 32 | 128 | fp16 | 512 KiB | **2 GiB** at 4,096 |
| Llama 2 70B (GQA) | 80 | 8 | 128 | fp16 | 320 KiB | 1.25 GiB |
| Llama 2 70B, if MHA | 80 | 64 | 128 | fp16 | 2.5 MiB | **10 GiB** |

The sizes are per sequence: a batch of b sequences holds b caches. The cache grows with context length *and* with batch size, while the weights stay fixed:

<figure class="fig fig--credit">

![Llama 2 7B's KV cache in GiB against tokens in the context, up to 4,096, for batch sizes 1, 8 and 32. Batch 1 ends at 2 GiB, batch 8 at 16 GiB, batch 32 at 64 GiB. A dotted line marks the model's own weights at 12.6 GiB; batch 32 crosses it at 803 tokens.](images/kv_growth.png)

<figcaption>

Llama 2 7B in fp16 is 12.6 GiB of weights. A batch of 32 sequences at 4,096 tokens needs 64 GiB of cache, five times the model. Memory, not math, decides how many users one GPU can serve. *Source: Image by Author.*

</figcaption>

</figure>

### 6.4 The new bottleneck: the GPU waits on memory

**Compute-bound or memory-bound.** A GPU multiplies far faster than it can fetch numbers from its memory. An A100 does 312 TFLOPS in bf16 against about 2 TB/s of memory bandwidth: in the time it fetches one number, it can do about 150 multiply-adds. So the ratio that decides a step's speed is **numbers fetched per multiply-add**:

- well below 1/150 ≈ 0.01: the fetching finishes first and the GPU is busy computing. **Compute-bound**, which is what a GPU is built for.
- near 1: the math finishes first and the GPU sits waiting for numbers. **Memory-bound.**

**From the toy to symbols.** Replace the toy's numbers with letters:

| symbol | means | toy | this model |
|---|---|---|---|
| d | width, `d_model`: the length of one token vector | 3 | 384 |
| d² | numbers in one d × d matrix, and the multiply-adds to push one token through it | 9 | 147,456 |
| n | tokens so far | t | up to 256 |
| b | sequences in the batch | 1 | 1 (the sampler) |

Constants are dropped: the 4 matrices (36 becomes d²) and the 2 in "q · k plus weighting v" (6 per token becomes d). One decoding step with the cache, in one layer:

| | math | memory read |
|---|---|---|
| weights (wq, wk, wv, wo; the FFN too) | b · d²: each sequence pushes 1 token through d × d (toy: 36) | **d²**: read once, shared by the whole batch (toy: 36) |
| KV cache | b · n · d: q · k and weighting v (toy: 6t) | **b · n · d**: every sequence reads its own (toy: 6 per old token) |

$$
\frac{\text{memory}}{\text{math}} \approx \frac{d^2 + b\,n\,d}{b\,d^2} = \frac{1}{b} + \frac{n}{d}
$$

Shazeer (2019) derived this ratio when he proposed MQA. It has two terms:

- **1/b is the weights.** One fetch of the weights is shared by all b users in the batch, so each user's share is 1/b. With b = 1, one fetch serves one user: 1. With b = 32, one fetch serves 32 users: 0.03. **Batching fixes it.**
- **n/d is the cache.** Each sequence's cache is its own, never shared, so batching doesn't help, and longer contexts make it worse. In Shazeer's words: *"When n≈d or b≈1, the ratio is close to 1, causing memory bandwidth to be a major performance bottleneck on modern computing hardware."*

**The cache created this problem.** Without a cache, every step pushes all n tokens through the weights and fills the whole n × n grid:

| | math | memory read |
|---|---|---|
| weights | b · **n** · d²: all n tokens through d × d (toy: 36t) | d²: still read once, shared |
| attention | b · **n²** · d: every q against every k, then the scores × V (toy: 6t²) | b · n · d: each sequence's n token vectors; k and v are rebuilt, not read |

$$
\frac{\text{memory}}{\text{math}} \approx \frac{d^2 + b\,n\,d}{b\,n\,d^2} = \frac{1}{b\,n} + \frac{1}{d}
$$

Each weight fetched is now used b · n times instead of b times. With GPT-2 small's sizes, d = 768 and n = 1,024, and a batch of b = 32:

| | memory / math | value | means |
|---|---|---|---|
| no cache | 1/(bn) + 1/d | **0.0013** | 1 fetch per ~750 multiply-adds: **compute-bound** |
| KV cache | 1/b + n/d | **1.36** | more than 1 fetch per multiply-add; fetching takes ~200× longer than the math: **memory-bound** |

The cache still wins, because each step does n times less math. The GPU is less busy, but every step ends much sooner. Being memory-bound is the price of not recomputing. And since n/d is the cache's size divided by the math, the only way to shrink it is a smaller cache, which is what [section 7](#7-gqa-share-the-keys-and-values-keep-the-queries) does.

### 6.5 Our code has no cache yet

Generation here reruns the whole cropped context for every new token, as the GPT sampler it reuses does. Three reasons not to add a cache yet: the Llama 2 paper doesn't include one (it lives in Meta's inference code, not in the architecture); at 18.7M parameters and 256 tokens, a 200-token sample takes a few seconds anyway; and it would touch RoPE, attention, the block, the model and the sampler.

A sketch of the attention change was checked against the full forward pass: prefill 3 tokens, then decode 3 more one at a time, largest error 4.8e-07. Two mistakes are easy to make, and each was measured against the same full pass:

| mistake | largest error |
|---|---|
| none | 4.8e-07 |
| `is_causal=True` while decoding one token | **1.04** |
| RoPE without the position offset | **0.13** |

- **`is_causal`:** PyTorch's [`scaled_dot_product_attention`](https://docs.pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html) aligns its causal mask to the top-left. With 1 query and 4 keys, it lets the query see **key 0 only**. A single new token must see every cached key, so decoding needs `is_causal=False`.
- **The position offset:** `rope` uses rows `cos[:T]`, positions 0 … T−1. A lone new token at position 5 would get position 0's turn; it needs rows `start_pos … start_pos + T − 1`.
- **The cache stores k after RoPE,** so stored keys never need turning again. That is also why the sampler's crop stops working: a slid window would leave cached keys carrying their old turns. Meta's `generate` simply stops at the maximum length.

GQA, on the other hand, is in the model, because it changes the weights. A cache added later would be 4× smaller for it: 6 KiB per token instead of 24.

---

## 7 GQA: share the keys and values, keep the queries

### 7.1 One knob, three layouts

Multi-head attention (MHA), multi-query attention (MQA) and grouped-query attention (GQA) all have the same query heads. They differ only in how many **key/value heads** those queries share, a single knob, `num_kv_heads`:

| `num_kv_heads` | layout | here |
|---|---|---|
| equal to `num_heads` | MHA: every q head has its own k,v head | 8 |
| 1 | MQA: all q heads share one | 1 |
| anything between | GQA: q heads form groups, one k,v head per group | **2: this model** |

The GQA paper puts it the same way: *"GQA-1 … is equivalent to MQA, while GQA-H … is equivalent to MHA."*

<figure class="fig fig--credit">

![Three panels of 8 query heads, q0 to q7, above their key/value heads. MHA: 8 k,v heads, one line per query head, cache 24 KiB per token. GQA, this model: 2 k,v heads, q0 to q3 joined to kv0 and q4 to q7 to kv1, cache 6 KiB per token. MQA: one k,v head joined to all 8 query heads, cache 3 KiB per token.](images/gqa_heads.png)

<figcaption>

This model's 8 query heads under each layout. Think of 8 readers in a library: in MHA each has their own catalogue, in GQA there is one catalogue per table of 4, and in MQA one for the whole room. *Source: Image by Author.*

</figcaption>

</figure>

### 7.2 Shared keys don't mean the same answer

Every q head still asks its own question. Two q heads sharing one k,v head, 3 tokens, head_dim 2, RoPE left out:

```
shared keys:      k0 = [1, 0]    k1 = [0, 1]    k2 = [1, 1]

head A   q = [2, 0]   scores q·k/√2 = [1.41, 0,    1.41]   →  weights [0.446, 0.108, 0.446]
head B   q = [0, 2]   scores q·k/√2 = [0,    1.41, 1.41]   →  weights [0.108, 0.446, 0.446]
```

The keys are the same and the questions differ, so the attention differs. What sharing takes away is the heads' ability to *offer* different keys and values. They can still *ask* differently, which is why the quality loss is small.

### 7.3 Where the parameters go

wq and wo don't change; only wk and wv shrink, to 48 numbers per k,v head. A matrix from 384 to m holds 384 × m numbers:

```
384 → 384  =  384 × 384  =  147,456     wq and wo always; wk, wv in MHA (8 heads × 48)
384 → 96   =  384 × 96   =   36,864     wk, wv in GQA (2 heads × 48)
384 → 48   =  384 × 48   =   18,432     wk, wv in MQA (1 head × 48)

attention per layer:
MHA  =  4 × 147,456                 =  589,824
GQA  =  2 × 147,456  +  2 × 36,864  =  368,640
MQA  =  2 × 147,456  +  2 × 18,432  =  331,776
```

The rest of the model (embeddings, FFN, norms, output layer) is 15,735,168 parameters in all three, so:

| layout | whole model |
|---|---|
| MHA | 15,735,168 + 8 × 589,824 = 20,453,760 |
| **GQA, this model** | 15,735,168 + 8 × 368,640 = **18,684,288** |
| MQA | 15,735,168 + 8 × 331,776 = 18,389,376 |

Llama 2's own comparison of the three kept the sizes equal, by widening the FFN's hidden layer 1.33× for MQA and 1.3× for GQA. This model doesn't; its GQA version is simply 1.77M parameters (8.7%) smaller than the MHA one:

```
(589,824 − 368,640) per layer × 8 layers  =  1,769,472  ≈  1.77M
1,769,472 / 20,453,760 (the MHA model)    =  8.7%
```

### 7.4 Which q head reads which k,v head

The group size is `num_heads // num_kv_heads` = 4, and q head h reads k,v head h // 4:

```
q head     0  1  2  3  4  5  6  7
k,v head   0  0  0  0  1  1  1  1
```

In `forward`, q is (B, 8, T, 48) while k and v are (B, 2, T, 48), and one flag does the pairing:

```python
y = F.scaled_dot_product_attention(q, k, v, is_causal=True, enable_gqa=True)   # (B, 8, T, 48)
```

`is_causal=True` applies the mask that lets token t see tokens 0 … t. `enable_gqa=True` lets 8 q heads use 2 k,v heads, by the h // 4 rule, with no copy in our code; whether PyTorch copies inside depends on the backend, and its reference implementation does. Meta's code does it the other way: `repeat_kv` copies each k,v head 4 times so the head counts match, then runs plain attention. Both give the same output, but only if the copies come out in the right order:

| copy | order of k,v heads | output |
|---|---|---|
| `k.repeat_interleave(4, dim=1)`, = Meta's `repeat_kv` | 0 0 0 0 1 1 1 1 | the same as `enable_gqa` |
| `k.repeat(1, 4, 1, 1)` | 0 1 0 1 0 1 0 1 | **wrong**: q head 1 reads k,v head 1 |

The copy is never what gets cached. Meta stores the 2 heads and repeats them after reading, so the memory saving stays.

### 7.5 What it buys, and what it costs

**It buys a smaller cache.** The cache stores only k,v heads, so it shrinks by `num_heads / num_kv_heads`:

<figure class="fig fig--credit">

![Horizontal bars for the KV cache of one 4,096-token sequence in Llama 2 70B, fp16: MHA with 64 k,v heads 10 GiB, GQA with 8 k,v heads (the real Llama 2 70B) 1.25 GiB, MQA with 1 k,v head 0.16 GiB.](images/gqa_cache_70b.png)

<figcaption>

Llama 2 70B, one 4,096-token sequence: 10 GiB of cache as MHA, 1.25 GiB as the GQA it really is, 0.16 GiB as MQA. *Source: Image by Author.*

</figcaption>

</figure>

The memory-bound term from [6.4](#64-the-new-bottleneck-the-gpu-waits-on-memory) shrinks by the same factor:

$$
\frac{\text{memory}}{\text{math}} \approx \frac{1}{b} + \frac{n}{d} \cdot \frac{\text{k,v heads}}{\text{q heads}}
$$

| d = 768, 12 q heads, n = 1,024, b = 32 | k,v heads | memory / math |
|---|---|---|
| MHA | 12 | 1.36 |
| GQA | 4 | 0.48 |
| MQA | 1 | 0.14 |

All three are still above the ~0.01 line, so decoding stays memory-bound. But each step reads about 3× (GQA) or 10× (MQA) fewer numbers for the same math, and a memory-bound step's time falls with its reads. Shazeer's Table 2 measured it on a TPUv2: decoding cost per output token fell from **46** microseconds with multi-head to **3.8** with multi-query, 12× less. And Llama 2's Appendix A.2.1, testing a 30B model on 8 × A100 80 GiB: *"The MHA variant triggers an out-of-memory error at a batch size of 1024 for a context of 256 tokens and at a batch size of 128 for 2k context, whereas MQA and GQA have successful runs in those settings."*

At b = 1, as in this repo's sampler, the 1/b term is 1 whatever the heads, so GQA hardly speeds up a single sample. It pays off when one GPU serves many users with long contexts.

**It costs a little quality:**

| source | MHA | GQA | MQA |
|---|---|---|---|
| Shazeer 2019, WMT14 English → German, BLEU | 26.7 | | 26.5 |
| GQA paper, T5-XXL, average score (time per sample) | 47.2 (1.51 s) | **47.1 (0.28 s)** | 46.6 (0.24 s) |
| Llama 2 A.2.1, 30B on 150B tokens, mean of 11 benchmarks | 44.15 | **44.28** | 43.76 |

The last row is my unweighted mean of the paper's Table 18; the paper itself gives no average, only that *"the GQA variant performs comparably to the MHA baseline on most evaluation tasks and is better than the MQA variant on average."* GQA ≈ MHA > MQA, by a little. Llama 2 chose GQA over MQA *"based on the ablation results and ease of scaling inference"*. Its largest models are served on 8 A100s with tensor parallelism, the heads split across the GPUs. A single k,v head can't be split 8 ways, so MQA would have to copy it onto every GPU, and its cache would end up as big as GQA's anyway.

| model | q heads | k,v heads | layout |
|---|---|---|---|
| Llama 2 7B / 13B | 32 / 40 | 32 / 40 | MHA |
| Llama 2 70B | 64 | 8 | GQA |
| Llama 3 8B / 70B | 32 / 64 | 8 | GQA |
| Mistral 7B | 32 | 8 | GQA |
| PaLM | | 1 | MQA |
| **this model** | **8** | **2** | **GQA**, groups of 4 |

### 7.6 Training or inference?

**Both: GQA is part of the architecture.** wk and wv are 384 → 96 from step 0, so the model learns to share from the start. In training, the only gain is the smaller wk and wv, since there is no cache. The payoff is at inference, through the 4× smaller cache.

So it can't be switched on at inference. Query heads trained with their own k,v heads would be handed k,v heads they never learned to use, and the output falls apart. An existing MHA model can be converted, as the GQA paper does: average the k and v projection matrices within each group (for 8 → 2, the new k head 0 is the mean of the old heads 0 to 3), then train on for 5% of the original pre-training compute.

---

## 8 Around the blocks

### 8.1 Where 18,684,288 parameters live

| part | parameters | share |
|---|---|---|
| token table `tok_embeddings`, 8,192 × 384 | 3,145,728 | 16.8% |
| 8 blocks × 1,549,056 | 12,392,448 | 66.3% |
| final RMSNorm | 384 | 0.002% |
| output layer `output`, 384 → 8,192 | 3,145,728 | 16.8% |
| **total** | **18,684,288** | |

One block is 1,549,056: two RMSNorms of 384, attention 368,640 (wq 147,456 + wk 36,864 + wv 36,864 + wo 147,456) and the FFN 1,179,648 (w1, w3 and w2, 393,216 each). The blocks are two thirds of the model; the other third is the two 8,192-row tables at either end. There is no position table to count: RoPE's cos and sin are rebuilt from the config, so the checkpoint holds 75 tensors, 1 + 8 × 9 + 2.

### 8.2 An untied output layer

GPT-2 uses one table twice: `wte` turns ids into vectors, and its transpose turns vectors back into scores. Llama keeps two separate tables:

| | tied (GPT-2) | untied (Llama, here) |
|---|---|---|
| matrices | `wte`, used twice | `tok_embeddings` + `output` |
| parameters at 8,192 × 384 | 3,145,728 | 6,291,456 |
| share of this model | | 33.7%, 16.8% each |

Neither Llama paper discusses it, but Meta's checkpoint has both `tok_embeddings.weight` and `output.weight`, so this model follows the checkpoint. Tying would have saved 3,145,728 parameters, 16.8% of the model.

### 8.3 No dropout, no biases

Meta's `model.py` has no dropout layer and no bias in any Linear, and neither does this model. Llama reads its 2T-token corpus about once, so there is almost nothing to overfit, and dropout would only slow learning by throwing away signal. This run reads each token once ([9.3](#93-every-token-read-exactly-once)), and its train and validation losses end 0.0012 apart ([10.2](#102-the-run)): the same situation.

### 8.4 Init, and the loss at step 0

Neither paper gives an initialization, and Meta's `model.py` only runs a trained model. This one uses Hugging Face's: every Linear and Embedding weight drawn from N(0, 0.02), RMSNorm weights at 1, and none of GPT-2's 1/√N scaling on the layers before each residual add.

A model that knows nothing should spread its bet evenly over 8,192 tokens, for a loss of ln 8,192 = **9.0109**. The run's first logged loss was **9.0847**, a little above. The logits at the start are small but not exactly 0: the final norm's output has an RMS of 1, and each output weight is N(0, 0.02), so a logit's standard deviation is √384 × 0.02 = 0.39 (measured: 0.391). Logits spread with a small σ cost about σ²/2 = 0.076 nats on top of ln V, and 9.0109 + 0.076 = 9.087. A first loss far above that would mean a bug: the wrong init, or a missing norm before the output layer.

---

## 9 Data: 737M tokens of Bengali web text

### 9.1 The corpus

The text is FineWeb-2's Bengali subset, `ben_Beng`: Common Crawl pages, already language-identified, deduplicated and cleaned by Hugging Face. [`prepare_corpus.py`](https://github.com/SamyamoyRakshit/papers-from-scratch/blob/main/LLaMA/scripts/prepare_corpus.py) streams it from the Hub, so the ~24 GB of parquet files never land on disk, and passes each document through a `keep_doc` filter. My filter isn't part of the repo, so a fresh clone keeps every document and will get different numbers from the ones in this post.

| | documents | text |
|---|---|---|
| train, from FineWeb-2's 5 train files | 1,421,188 | 7.48 GB |
| validation, from FineWeb-2's own test split | 5,576 | 28.9 MB |

The validation set is FineWeb-2's own test split, not a slice of the training text, so no document is in both. Unlike the GPT post's Wikipedia corpus, newlines are kept: 97% of the validation documents have at least one, so the model learns paragraph breaks, and its samples have them. Every document ends with `<|endoftext|>`.

### 9.2 GPT's tokenizer code, retrained

Llama 2 uses a 32,000-token SentencePiece BPE that splits numbers into single digits and falls back to bytes for unknown characters. This model instead reuses the [byte-level BPE code written by hand for the GPT post](https://github.com/SamyamoyRakshit/papers-from-scratch/tree/main/GPT/bpe), unchanged, and retrains it on this corpus, so its merges are new: code I can read, rather than a library. It is a deliberate deviation.

- **8,192 tokens:** 256 bytes, 7,935 learned merges and `<|endoftext|>`. Measured on a FineWeb-2 sample, 16,384 tokens would give 11.46 bytes per token against 10.15: only 11.4% fewer tokens, for twice the parameters in the token table and the untied output layer.
- **It learned on a sample:** every 58th document, 24,504 documents, about 130 MB, in 200 seconds. The 7.48 GB file doesn't fit in 16 GB of RAM. BPE's merges are the most frequent pairs, and those are the same in 130 MB as in 7.48 GB: the validation text, which the tokenizer never saw, compresses to 10.09 bytes per token against 10.14 for the training text.
- **Why every 58th document and not the first 130 MB:** the training text isn't shuffled. FineWeb-2's files are grouped by crawl, and the first file starts with the 2013–2017 crawls, so the first 130 MB would come from a few old crawls only. Every 58th document spreads the sample evenly over all 5 files and every crawl, like reading every 58th page of a book to get a page from every chapter.
- **No unknown token:** byte-level BPE can encode any text. ইনস্টাগ্রামে ("on Instagram") becomes 4 tokens, a made-up word 5, and both decode back exactly.

Encoded once into raw `uint16` files: 737,133,647 training tokens and 2,863,931 validation tokens.

### 9.3 Every token read exactly once

GPT's batch sampler draws each 256-token window from a random position, with replacement. That was fine for GPT, which read its data ten times over. This run reads the file once: 11,250 steps × 256 windows = 2,880,000 windows, about the number of windows in the file. Drawn at random, each token would fall in about 1.004 windows on average, and the counts would follow a Poisson distribution:

| a token is read | random windows (GPT) | shuffled windows (here) |
|---|---|---|
| never | **36.6%** | 0% |
| once | 36.8% | 100% |
| twice or more | **26.6%** | 0% |

With random draws, a third of the data would never be read and a quarter would be read twice. So this model has its own `WindowSampler`: the file is cut into fixed windows, one every 256 tokens (2,879,428 of them), and each pass visits them in a fresh shuffled order seeded by the pass number. Covering them all takes 11,248 steps; the run rounds up to 11,250, so the last 572 windows, about 2 steps, open a second shuffled pass. Window k depends only on the seed and k, so a run resumed from a checkpoint reads exactly the windows the unbroken run would have.

---

## 10 Training: 44 hours on one M1

### 10.1 The recipe

The optimizer and schedule are Llama 2's §2.2. Sizes are scaled to fit the M1 and a ~48-hour budget:

| | Llama 2 7B (paper) | here |
|---|---|---|
| layers, width, heads | 32, 4,096, 32 q / 32 k,v | 8, 384, 8 q / 2 k,v |
| head_dim, FFN hidden | 128, 11,008 | 48, 1,024 |
| context | 4,096 | 256 |
| vocabulary | 32,000, SentencePiece BPE | 8,192, byte-level BPE |
| parameters | 7B | 18.7M |
| tokens per step | 4M (Llama 1, Table 2) | 65,536: 8 micro-batches of 32 × 256 |
| optimizer | AdamW, β (0.9, 0.95), eps 1e-5, weight decay 0.1, clipping at 1.0 | the same |
| learning rate | 3e-4, 2,000 warmup steps, cosine down to 10% | 6e-4, 500 warmup steps, cosine down to 10% |
| training text | 2T tokens from public sources | 737M tokens of Bengali web text, one pass |
| hardware | A100s, 184,320 GPU-hours | one 16GB M1, 44 h 06 min, fp32 |

The learning rate is GPT-3's for its 125M model, as in the GPT post: small models take a higher rate than 7B ones. The run is about 39 tokens per parameter, past the ~20 that Chinchilla calls compute-optimal, which is what Llama does on purpose: Llama 1's 7B model *"continues to improve even after 1T tokens"*, and a small model trained longer is cheaper to use afterwards.

### 10.2 The run

<figure class="fig fig--credit">

![Left: training loss at every step, starting near 9.08 and falling steeply, with validation loss every 500 steps on top of it, from 5.0975 at step 500 to 3.3940 at step 11,250. Right: the learning rate rising linearly to 6e-4 at step 500, then following a cosine down to 6e-5; tick marks show 265 clipped steps, almost all in the first 1,000.](images/pretrain_base_run.png)

<figcaption>

The base run: 11,250 steps, 737M tokens. Validation loss improved at all 23 evaluations, so the last checkpoint is the best one. *Source: Image by Author, from the run's TensorBoard logs.*

</figcaption>

</figure>

| step | tokens seen | train loss, mean of the last 500 steps | val loss | perplexity |
|---|---|---|---|---|
| 500 | 32.8M | 6.7054 | 5.0975 | 163.6 |
| 1,000 | 65.5M | 4.5905 | 4.3120 | 74.6 |
| 2,000 | 131.1M | 4.0120 | 3.9500 | 51.9 |
| 4,000 | 262.1M | 3.6980 | 3.6729 | 39.4 |
| 6,000 | 393.2M | 3.5523 | 3.5416 | 34.5 |
| 8,000 | 524.3M | 3.4681 | 3.4596 | 31.8 |
| 10,000 | 655.4M | 3.4149 | 3.4081 | 30.2 |
| 11,250 | 737.3M | 3.3952 | **3.3940** | 29.8 |

- **Train ≈ validation from step 2,000 on.** In a single pass, every training window is new when it is read, so the training loss is itself a loss on unseen text. There is nothing to overfit. The early gap is only the averaging: the train column is the mean of the 500 steps before each evaluation, so at step 500 it still carries the 9.08 of step 1, while validation is measured at that step. From step 2,000 the two stay within 0.07, and they end at 3.3952 and 3.3940. The GPT post, after ten passes over its data, ended with train 4.3765 against validation 4.4166.
- **Still falling at the end:** 3.4081 → 3.3940 over the last 1,250 steps, at the lowest learning rate. More tokens would help, and the file is used up.
- **Clipping is a warmup thing.** 265 of the 11,250 steps had their gradient clipped, 212 of them in the 500-step warmup, the last at step 6,553. Over the last 1,000 steps the median gradient norm was 0.55, well under the 1.0 limit.
- **Slower than planned.** A 30-minute test ran 12.8 s per step, and the config planned about 41 hours. The run averaged 14.1 s per step, 4,643 tokens a second with the evaluations included, and took 44 h 06 min.

<figure class="fig fig--credit">

![TensorBoard's train/grad_norm panel for the base run: about 0.9 at step 1, a dip to about 0.3 near step 100, spikes above 1.0 during the 500-step warmup, then settling near 0.5 by step 3,000 and rising slowly to 0.55 at step 11,250.](images/tb_grad_norm.png)

<figcaption>

The gradient norm of every step, before clipping. It passes the 1.0 limit while the warmup raises the learning rate, settles near 0.5, and drifts up to 0.55 as the learning rate falls. *Source: Image by Author, from TensorBoard.*

</figcaption>

</figure>

### 10.3 Run it yourself

From the repo root, after `uv sync`:

```bash
python -m LLaMA.scripts.prepare_corpus           # stream FineWeb-2 ben_Beng → train.txt, val.txt
python -m LLaMA.scripts.train_tokenizer          # byte-level BPE, 8,192 tokens, on every 58th doc
python -m LLaMA.scripts.prepare_data             # encode once → train_8k.bin, val_8k.bin, ~25 min
caffeinate -s python -m LLaMA.scripts.pretrain   # ~44 h on an M1
python -m LLaMA.scripts.evaluate                 # loss, perplexity, bits per byte, accuracy
python -m LLaMA.scripts.generate --prompt "কলকাতা"
python -m LLaMA.scripts.app                      # the same sampler in a browser, http://127.0.0.1:7860
```

`caffeinate -s` keeps the Mac awake for the whole run. Sampling settings live in [`configs/generate.yaml`](https://github.com/SamyamoyRakshit/papers-from-scratch/blob/main/LLaMA/configs/generate.yaml), whose defaults (200 tokens, no seed) give a new sample every run. The samples in this post used `seed: 42` and `max_new_tokens: 80`; the greedy one used `temperature: 0` and 60 tokens. Each run writes a folder with `best.pt`, `last.pt` and a frozen copy of its config; `--resume path/to/last.pt` continues one, and refuses if the tokenizer or the training data have changed since.

---

## 11 What it learned, and what it didn't

**It learned the register.** Everything it writes reads like a news report. With an empty prompt, generation starts from `<|endoftext|>`, so the model begins a document of its own choosing. With seed 42, 80 tokens:

> সিবিআইয়ের ‘চূড়ান্ত’ তদন্ত শেষ করে তাঁর রিপোর্টই বের হচ্ছে। সেই রিপোর্টে উঠে এল চাঞ্চল্যকর তথ্য। সিজিও কমপ্লেক্সে ঢোকার আগেই পুলিশ তাঁকে জানান, তিনি ওই জায়গায় যাওয়ার পথেই আছেন। আর তা জানার পরে তিনি দ্রুত তাঁর সঙ্গে যোগাযোগ করেন। তাঁর বিরুদ্ধে গ্রেফতারি পরোয়ানা জারি হয়েছে।
>
> গত কয়েক দিনে সিবিআই সূত্রে খবর, সিজিও কমপ্ল
>
> *With the CBI's "final" investigation done, its report is coming out. The report has turned up sensational information. Before he entered the CGO Complex, the police told him he was on his way to that place. After learning that, he quickly got in touch with him. An arrest warrant has been issued against him. / In the last few days, CBI sources say, the CGO Compl…*

Each sentence is fluent news Bengali, with the right honorific pronouns (তাঁর, তাঁকে) and the right set phrases (সূত্রে খবর, "sources say"). The paragraph as a whole is not about anything: who "he" is changes from sentence to sentence. It ends mid-word only because the 80 tokens ran out.

**It didn't learn facts or logic.** Names, numbers and events in every sample are made up, even when they read like news. At 18.7M parameters and 737M tokens, that is the expected result, not a bug in the sampler.

**Greedy decoding loops.** At temperature 0, always taking the single most likely token, the কলকাতা prompt gives a plausible headline and then repeats it:

> কলকাতা: করোনা সংক্রমণ রুখতে এবার কড়া পদক্ষেপ করল রাজ্য সরকার।
> করোনা সংক্রমণ রুখতে কড়া পদক্ষেপ করল রাজ্য সরকার। … করোনা সংক্রমণ রুখতে কড়া পদক্ষেপ করল রাজ্য সরকার।
>
> *Kolkata: the state government has now taken strict steps to curb the corona infection. (The same headline, three times in 60 tokens.)*

Feeding the model its own most likely text makes that text more likely again. Sampling with top-k 40, as GPT-2's own samples did, breaks the loop.

---

## 12 Where it falls short, and what's next

- **It stopped while still learning.** Validation loss improved at every evaluation, and the training file is used up. The next gain is more data, not a second pass over the same 737M tokens.
- **256 tokens of context.** Llama 2 reads 4,096. On the M1, attention's memory grows with the square of the context, as measured in the GPT post, and RoPE's slow pairs never complete a turn in 256 tokens.
- **No KV cache.** Every generated token reruns the whole context ([6.5](#65-our-code-has-no-cache-yet)). GQA would make a cache 4× smaller, but there isn't one yet.
- **A base model only.** It continues text; it doesn't follow instructions. Llama 2-Chat's supervised fine-tuning and RLHF (§3 of the paper) are not part of this replication.
- **The tokenizer deviates.** 8,192 byte-level BPE tokens instead of 32,000 SentencePiece ones, and numbers are not split into digits.
- **No benchmark evaluation.** This post measures held-out loss and accuracy, and reads samples, nothing more.

The next step is a larger run on a rented GPU, where the speed tricks the M1 can't use start to pay: bf16, and FlashAttention through the same `scaled_dot_product_attention` call this code already makes. A bigger model there can also afford the 16,384-token vocabulary.

---

## 13 Closing

Llama's block is GPT's block with each part swapped for one that does the same job more cheaply, or better at the same cost. A norm that fixes the size and skips the centring. A position that turns q and k instead of being added to the word. A gate times a value instead of a fixed curve. Fewer key/value heads, so the cache that makes generation fast stays small. None of them changes what the model is. Each changes what it costs, how well it learns, or what training can get wrong. RoPE is the clearest case: the 2017 encoding already had the rotation inside it, and Llama moved it to the one place where no learned matrix can break it.

At 18.7M parameters and 44 hours on a laptop, the result is a fluent writer of Bengali news with nothing true to say, which is the honest result at this size. The code is on GitHub, one module per file, with every deviation from the paper flagged in [`configs/base.yaml`](https://github.com/SamyamoyRakshit/papers-from-scratch/blob/main/LLaMA/configs/base.yaml).

---

## 14 References

1. Touvron, H., Lavril, T., Izacard, G., et al. (2023). *LLaMA: Open and Efficient Foundation Language Models.* [arXiv:2302.13971](https://arxiv.org/abs/2302.13971). §2.2: pre-normalization, SwiGLU, RoPE.
2. Touvron, H., Martin, L., Stone, K., et al. (2023). *Llama 2: Open Foundation and Fine-Tuned Chat Models.* [arXiv:2307.09288](https://arxiv.org/abs/2307.09288). §2.2, Table 1, Appendix A.2.1.
3. Meta. [`llama/model.py`](https://github.com/meta-llama/llama/blob/main/llama/model.py): the reference architecture, `repeat_kv`, `freqs_cis` and the KV cache.
4. Zhang, B., Sennrich, R. (2019). *Root Mean Square Layer Normalization.* NeurIPS. [arXiv:1910.07467](https://arxiv.org/abs/1910.07467)
5. Su, J., Lu, Y., Pan, S., et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding.* [arXiv:2104.09864](https://arxiv.org/abs/2104.09864)
6. Shazeer, N. (2020). *GLU Variants Improve Transformer.* [arXiv:2002.05202](https://arxiv.org/abs/2002.05202). Table 1.
7. Shazeer, N. (2019). *Fast Transformer Decoding: One Write-Head is All You Need.* [arXiv:1911.02150](https://arxiv.org/abs/1911.02150). §2.4, Tables 1 and 2.
8. Ainslie, J., Lee-Thorp, J., de Jong, M., et al. (2023). *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints.* EMNLP. [arXiv:2305.13245](https://arxiv.org/abs/2305.13245)
9. Dauphin, Y. N., Fan, A., Auli, M., Grangier, D. (2017). *Language Modeling with Gated Convolutional Networks.* ICML. [arXiv:1612.08083](https://arxiv.org/abs/1612.08083)
10. Ramachandran, P., Zoph, B., Le, Q. V. (2017). *Searching for Activation Functions.* [arXiv:1710.05941](https://arxiv.org/abs/1710.05941)
11. Xiong, R., Yang, Y., He, D., et al. (2020). *On Layer Normalization in the Transformer Architecture.* ICML. [arXiv:2002.04745](https://arxiv.org/abs/2002.04745)
12. Chen, S., Wong, S., Chen, L., Tian, Y. (2023). *Extending Context Window of Large Language Models via Positional Interpolation.* [arXiv:2306.15595](https://arxiv.org/abs/2306.15595); Peng, B., Quesnelle, J., Fan, H., Shippole, E. (2023). *YaRN.* [arXiv:2309.00071](https://arxiv.org/abs/2309.00071)
13. Llama Team, AI @ Meta (2024). *The Llama 3 Herd of Models.* [arXiv:2407.21783](https://arxiv.org/abs/2407.21783)
14. Hoffmann, J., Borgeaud, S., Mensch, A., et al. (2022). *Training Compute-Optimal Large Language Models.* [arXiv:2203.15556](https://arxiv.org/abs/2203.15556)
15. Hugging Face. [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2): the `ben_Beng` subset, its train files and test split.
16. Karpathy, A. [llama2.c](https://github.com/karpathy/llama2.c): RoPE with real cos and sin, and a reference training loop.
17. Hugging Face. [`modeling_llama.py`](https://github.com/huggingface/transformers/blob/main/src/transformers/models/llama/modeling_llama.py): the initialization used here, and the logits checked against.
18. Vaswani, A., et al. (2017). *Attention Is All You Need.* NeurIPS. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
