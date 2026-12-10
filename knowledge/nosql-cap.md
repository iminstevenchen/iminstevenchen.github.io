# The CAP theorem, practically
date: 2026-11
tags: distributed systems

When a network partition happens, a distributed database must choose between **consistency** (every read sees the latest write) and **availability** (every request gets an answer).

- Cassandra leans toward availability, with tunable consistency per query (ONE, QUORUM, ALL).
- MongoDB with majority writes and reads leans toward consistency.

CAP only describes behavior during a partition; the rest of the time the real trade-off is usually latency versus consistency.
