# Choosing the right NoSQL store
date: 2026-10
tags: Redis, MongoDB, Cassandra, Neo4j

Pick the database from the shape of the data and the queries, not the hype.

- **Redis** (key-value, in memory): caches, sessions, rate limits, queues, leaderboards. Very fast; size limited by memory.
- **MongoDB** (documents): records whose fields vary, nested JSON, fast iteration on schemas.
- **Cassandra** (wide-column): huge volumes of writes spread across many machines, like time-series events. Design tables around each query.
- **Neo4j** (graph): when the relationships are the point, like networks, recommendations or "how is A connected to B".

A single system can use several of these, each for the job it does best.
