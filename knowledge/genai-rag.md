# Retrieval-augmented generation in practice
date: 2026-11
tags: RAG, LLM apps

RAG answers a question by first **retrieving** relevant passages from your own documents, then asking the model to answer **using only those passages**. It keeps answers current and lets you cite sources.

1. Split documents into chunks and embed them.
2. At question time, embed the question and fetch the nearest chunks.
3. Put the chunks in the prompt with clear instructions to cite and to say "I don't know".

What mattered most when I built Parent Navigator: chunk size, good metadata filters, and an evaluation set of real questions to catch wrong answers before users do.
