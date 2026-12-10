# Normalization, from 1NF to 3NF
date: 2026-09
tags: relational design, MySQL

Normalization removes duplicated data so each fact is stored once and updates can't contradict each other.

- **1NF**: every column holds one atomic value; no repeating groups.
- **2NF**: no column depends on only part of a composite key.
- **3NF**: no column depends on another non-key column.

Rule of thumb: every non-key column should depend on "the key, the whole key, and nothing but the key". Denormalize later, on purpose, when read speed matters more.
