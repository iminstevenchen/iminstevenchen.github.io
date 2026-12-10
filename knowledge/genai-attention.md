# How transformers pay attention
date: 2026-09
tags: transformers, LLMs

Each token is turned into three vectors: a **query**, a **key** and a **value**. A token's query is compared with every key; the scores go through a softmax and decide how much of each value to mix into that token's new representation.

- Multiple attention **heads** learn different relationships at once (syntax, coreference, position).
- Because every token can look at every other token, transformers train in parallel, unlike RNNs.
- The cost grows with the square of the sequence length, which is why context windows are a design constraint.

Paper: [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (Vaswani et al., 2017).
