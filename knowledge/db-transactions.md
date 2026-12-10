# Transactions and ACID
date: 2026-10
tags: transactions, MySQL

A transaction groups statements so they succeed or fail together.

- **Atomicity**: all or nothing.
- **Consistency**: constraints hold before and after.
- **Isolation**: concurrent transactions don't see each other's half-finished work.
- **Durability**: once committed, it survives a crash.

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

Isolation levels (READ COMMITTED, REPEATABLE READ, SERIALIZABLE) trade correctness against concurrency; MySQL InnoDB defaults to REPEATABLE READ.
