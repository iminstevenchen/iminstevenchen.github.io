# The bias–variance trade-off
date: 2026-09
tags: fundamentals, model selection

A model's error on new data comes from three places: **bias** (the model is too simple to capture the pattern), **variance** (it is so flexible that it memorizes noise in the training set) and irreducible noise.

- High bias: training and validation error are both high. Try a richer model or better features.
- High variance: training error is low but validation error is high. Add data, regularize, or simplify.

Regularization (L1, L2, early stopping, dropout) is the everyday tool for trading a little bias for a lot less variance.
