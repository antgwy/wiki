<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/f8f28496-ac26-403c-9205-eea55fb0bee3 -->

Claude responded: The Database Interview: 15 Questions with Model Answers
Reviewing the deadlock-handling and cache-consistency answers in the interview set

Reviewing the deadlock-handling and cache-consistency answers in the interview set
The Database Interview: 15 Questions with Model Answers

Swaps: none. All 15 of your questions are high-frequency, so I kept them as written.
Traps are given for the 5 hardest: Q9, Q10, Q12, Q14, Q15.
Numbers assume InnoDB (MySQL 8.0) unless stated.

TIER 1: WARM-UP (Q1-Q4)
Q1. How does a query execute, and where do indexes fit?

Interviewer: “Walk me through what happens between SELECT ... FROM orders WHERE user_id = 42 leaving the client and rows coming back.”

Model answer:
“Four stages. The parser turns SQL text into an AST, and the resolver checks that tables, columns and privileges exist. The optimizer is cost-based. It enumerates access paths (full scan, which index, range or point), join orders and join algorithms (nested loop, hash join since 8.0.18). It prices each using table statistics: row counts, index cardinality, and in 8.0 optional histograms. It picks the cheapest plan. The executor runs that plan with the iterator model: each operator pulls rows from its child, and the leaf operators call the storage engine, InnoDB, through the handler API. The result streams to the client.

Indexes matter at the optimizer step. They don’t change what the query means, only the cost of the access path. On a 10M-row orders table, with no index on user_id the plan is a full clustered-index scan reading about 10M rows. With an index the plan is a B+ tree descent of about 3 page reads, then about 50 row lookups for that user. The optimizer estimates that 50 from index statistics, which InnoDB samples from 20 index pages by default. That’s why bad statistics produce bad plans. I verify with EXPLAIN, looking at type, key, rows and Extra.”

Follow-up: “The optimizer picked a bad plan. What do you do?” Run ANALYZE TABLE (or build a histogram) so estimates are fixed first, then fix the index, and use FORCE INDEX only as a last resort.

Q2. Why B+ tree and not a hash table or plain BST for disk indexes?

Interviewer: “Why does every relational database use B+ trees for indexes?”

Model answer:
“The cost model on disk is the number of page reads, not comparisons. InnoDB’s page is 16KB. A BST has fanout 2, so 20M keys means about 24 levels, which is 24 dependent random I/Os. A B+ tree node is a whole page. Internal nodes hold only keys and child pointers, about 8 bytes for a bigint key plus 6 for a pointer, so about 14 bytes each. That gives a fanout of 16384/14 ≈ 1,170. With 1KB rows, a leaf holds about 16 rows. Height 3 therefore covers 1170 × 1170 × 16 ≈ 22M rows. The root and second level stay in the buffer pool, so a point lookup on 20M rows costs 1 or 2 real disk reads.

Why B+ and not B-tree: data lives only in the leaves, so internal nodes are denser and the tree is shallower. Leaves are chained in a doubly linked list, so range scans and ORDER BY are sequential I/O. A hash index gives O(1) point lookups but no ranges, no ordering and no prefix matching. It’s also awkward to grow on disk. InnoDB does build an in-memory adaptive hash index on hot pages, because hashing is great as an accelerator, just not as the primary structure.”

Follow-up: “So why do LSM trees exist?” They turn random writes into sequential ones (memtable, then SSTables, then compaction), which suits write-heavy loads, and the price is read and space amplification.

Q3. Clustered vs secondary index; what’s a covering index?

Interviewer: “What’s the difference between a clustered and a secondary index in InnoDB? What does ‘covering’ mean?”

Model answer:
“In InnoDB the table is the primary key B+ tree. The clustered index’s leaf pages hold the full rows, ordered by PK. A secondary index is a separate B+ tree whose leaf entries are (indexed columns, primary key value). So a lookup by a secondary index is two tree walks: find the PK in the secondary tree, then go to the clustered tree to fetch the row. That second step is the ‘back-to-table’ lookup, and on a cold cache it’s a random I/O per row.

A covering index contains every column the query needs, so the secondary tree alone answers it and the lookup is skipped. EXPLAIN shows Using index. Example: with an index on (user_id, created_at), SELECT created_at FROM orders WHERE user_id = 42 never touches the clustered tree. Because the PK is stored in every secondary index, a fat PK, say a 36-char UUID string, bloats every index. A random PK like UUIDv4 also causes page splits and fragmentation. An auto-increment or time-ordered PK appends to the right edge.”

Follow-up: “Why does the secondary index store the PK and not a row pointer?” Rows move on page splits, and storing the PK means no secondary index needs updating when that happens. The cost is a second tree lookup and larger secondary indexes.

Q4. Index (a,b,c): which queries hit it?

Interviewer: “You have INDEX(a,b,c). I’ll call out queries and you tell me how much of the index each uses.”

Model answer: “Rule: columns are used left to right, equalities extend the prefix, the first range condition ends the seekable prefix, and WHERE order doesn’t matter because the optimizer reorders it.” Rapid fire:

a=1: uses a
a=1 AND b=2: uses a,b
b=2 AND a=1 AND c=3: all three (order in WHERE is irrelevant)
b=2 or b=2 AND c=3: no seek, because it skips the leftmost column. The index may still be scanned in full if it covers the query. MySQL 8.0.13+ can use skip scan when a has few distinct values.
a=1 AND c=3: seeks on a only. c is filtered inside the index via index condition pushdown (the Using index condition flag) but is not seeked.
a>5 AND b=2: range on a ends the prefix. b is only filtered, not seeked.
a=1 AND b>2 AND c=3: seeks a,b, and c is filtered via ICP.
a=1 ORDER BY b: no filesort, because the index is already ordered by b within a=1. a=1 ORDER BY c: filesort, because b is skipped.
a=1 AND b=2 ORDER BY c: no filesort.
a LIKE 'ab%': range seek. a LIKE '%ab': no.

Follow-up: “How do you choose column order?” Equality-filtered columns first, then the range or ORDER BY column last. Among equalities, order by how many queries use the column as the leading filter, then by selectivity.

TIER 2: CORE MECHANISMS (Q5-Q8)
Q5. When does MySQL refuse to use an index?

Interviewer: “You added the index and EXPLAIN still shows type: ALL. Why?”

Model answer:
“I go through a mental checklist.

Function or expression on the indexed column. WHERE DATE(created_at) = '2026-11-01' or WHERE id + 1 = 5 can’t use the B+ tree order. Rewrite as created_at >= '2026-11-01' AND created_at < '2026-11-02'.
Implicit type conversion. If phone is VARCHAR and I write phone = 13800000000, MySQL casts the column to a number for every row, which is a function on the column. The reverse, int_col = '123', is fine, because only the constant is converted once.
Collation or charset mismatch in a join, such as utf8 against utf8mb4. The column on one side gets converted and loses its index.
Leading wildcard, LIKE '%foo'.
Leftmost-prefix violation (Q4), or OR where one branch has no index.
Cost-based refusal. If the predicate matches a large fraction of the table (a rough rule of thumb is 20-30%), a sequential scan is cheaper than that many random back-to-table lookups. The optimizer is right to ignore the index.
Stale statistics, which fix themselves after ANALYZE TABLE.

I diagnose with EXPLAIN and, when the cause is unclear, optimizer_trace, which prints the cost it computed for each candidate.”

Follow-up: “Why does varchar_col = 123 skip the index but int_col = '123' doesn’t?” The comparison converts the column side to a number on every row in the first case, and only the literal once in the second.

Q6. Explain MVCC like I’m a smart intern.

Interviewer: “Readers don’t block writers in InnoDB. How?”

Model answer:
“Instead of one copy of each row, the database keeps a chain of versions, and each reader looks at the chain through a frozen ‘snapshot’.

In InnoDB every clustered-index row carries two hidden fields: DB_TRX_ID, the ID of the transaction that last modified it, and DB_ROLL_PTR, a pointer into the undo log. When I update a row, InnoDB changes it in place and writes the previous version into the undo log. Old versions form a linked list through those pointers.

When a transaction does its first consistent read, it builds a read view: the list of transaction IDs active right now, the lowest of them, and the next ID to be assigned. For each row, the engine checks the row’s DB_TRX_ID. If that ID is below the lowest active ID, the change was committed before my snapshot. If it’s my own ID, I see my own change. If it’s in the active list or above the high-water mark, the change is invisible, so I follow the roll pointer to the previous version and repeat. Under REPEATABLE READ the read view is created once and reused. Under READ COMMITTED it’s rebuilt for every statement. A background purge thread deletes undo records once no read view can need them.

PostgreSQL differs. It writes a new tuple in the heap with xmin/xmax, leaves the old one in place, and VACUUM cleans up later.”

Follow-up: “What does a long-running transaction cost you?” It pins the oldest read view, so purge can’t proceed, the history list length and undo tablespace grow, and reads walk longer chains. In PostgreSQL it blocks vacuum and causes table bloat.

Q7. Four isolation levels, anomalies, and MySQL vs PostgreSQL.

Interviewer: “List the isolation levels and exactly what each allows.”

Model answer:
“By the SQL standard:

Level	Dirty read	Non-repeatable read	Phantom
READ UNCOMMITTED	allowed	allowed	allowed
READ COMMITTED	no	allowed	allowed
REPEATABLE READ	no	no	allowed (by standard)
SERIALIZABLE	no	no	no

Real engines differ from the table in ways that matter.

MySQL InnoDB, default REPEATABLE READ. Plain SELECT uses the snapshot, so no phantoms there. Locking reads and writes (FOR UPDATE, UPDATE, DELETE) are ‘current reads’: they see the latest committed data and take next-key locks, which blocks phantoms for those statements. But a snapshot read followed by an UPDATE in the same transaction can touch rows inserted after the snapshot. SERIALIZABLE turns every plain SELECT into SELECT ... FOR SHARE, which is pessimistic and lock-heavy.

PostgreSQL, default READ COMMITTED. Read Uncommitted is treated as Read Committed. Its REPEATABLE READ is really snapshot isolation. It has no phantoms, but it allows write skew. If two concurrent transactions update the same row, the second gets a serialization error (40001) instead of overwriting, so lost updates are prevented. PostgreSQL’s SERIALIZABLE is SSI, which tracks read-write dependencies and aborts one transaction on a dangerous cycle. It’s optimistic, so the application must retry.”

Follow-up: “Give me an example of write skew.” Two on-call doctors each check ‘at least 2 on call’ (true), and each takes themselves off. Both commit, leaving zero on call. Snapshot isolation allows it, and only SERIALIZABLE or an explicit lock on a shared row prevents it.

Q8. How do you prevent a lost update?

Interviewer: “Two requests read balance = 100. One adds 10, one subtracts 20. How do you make sure the final balance is 90?”

Model answer:
“The bug is read-modify-write in application code: both read 100, one writes 110, the other writes 80, and one update is lost. Options, in order of preference:

Atomic statement. UPDATE account SET balance = balance + 10 WHERE id = ?. InnoDB takes a row lock and does a current read, so the two statements serialize and give 90. Add AND balance >= 20 for the debit, so the check and the write are one atomic step.
Pessimistic lock. SELECT balance ... FOR UPDATE, compute, then UPDATE. This holds the row lock for the whole transaction.
Optimistic version check. UPDATE account SET balance = ?, version = version + 1 WHERE id = ? AND version = ?. If affected rows is 0, someone else got there first, so re-read and retry.
Engine-level. PostgreSQL REPEATABLE READ or SERIALIZABLE aborts the second writer with a serialization failure, so the app must retry.

Use 1 whenever the logic fits in SQL. Use 3 for low contention, such as editing a document. Use 2 for high contention, where optimistic retries would thrash.”

Follow-up: “Does MySQL REPEATABLE READ prevent lost updates by itself?” No. A plain SELECT then UPDATE value=? loses updates. Only the atomic-expression or locking approaches protect you.

TIER 3: LOCKS AND CONCURRENCY (Q9-Q10)
Q9. Row lock, gap lock, next-key lock: draw the ranges on 10/20/30.

Interviewer: “Index values 10, 20, 30. Draw what gets locked for different queries under REPEATABLE READ.”

Model answer:
“InnoDB locks index records, not rows. A record lock covers one index entry. A gap lock covers the open interval between two entries and blocks inserts there. A next-key lock is a record lock plus the gap before it, so it covers (prev, cur]. It’s what prevents phantoms under REPEATABLE READ.


 -∞ ──(  gap1  ]── 10 ──(  gap2  ]── 20 ──(  gap3  ]── 30 ──(  gap4  ]── +∞
     (-∞,10]          (10,20]          (20,30]          (30,+∞)
Unique index, id = 20 (exists): record lock on 20 only. The next-key degrades because uniqueness already prevents phantoms.
Unique index, id = 25 (doesn’t exist): gap lock on (20,30). Inserting 21..29 blocks.
Non-unique index, c = 20: next-key lock (10,20], plus a gap lock (20,30) on the following gap. That stops anyone inserting another c = 20 row. The matching PK entries get record locks too.
Unique index, id >= 20: record lock on 20, then (20,30] and (30,+∞). Nothing above 20 can be inserted.
id > 15 AND id < 25: effectively nothing in 10..30 can be inserted.

Gap locks don’t conflict with each other. They only conflict with inserts, through the insert-intention lock. They exist only in REPEATABLE READ and SERIALIZABLE. Under READ COMMITTED there are no gap locks, which is why many high-concurrency shops run RC.”

Follow-up: “How can gap locks cause a deadlock?” Two transactions both SELECT ... FOR UPDATE on a missing key and both get the shared-style gap lock, then both INSERT into it. Each insert waits on the other’s gap lock.

Trap: “InnoDB locks the rows that match the WHERE.” Wrong on two counts. It locks index records, and if the WHERE column has no index, the scan walks the whole clustered index and takes next-key locks on every record it visits. That is effectively a table lock, and it’s a classic production outage.

Q10. Deadlock: how it happens, detection, prevention.

Interviewer: “You see error 1213 in production. What’s happening, and how do you stop it from recurring?”

Model answer:
“A deadlock is a cycle in the wait-for graph. T1 updates row A then wants B. T2 updated B and wants A. Neither can proceed.

Detection. InnoDB checks the wait-for graph whenever a transaction has to wait (innodb_deadlock_detect=ON). It picks a victim, usually the transaction that has modified the fewest rows, and rolls back that entire transaction with error 1213. That is different from a lock wait timeout (error 1205, innodb_lock_wait_timeout = 50s default), which rolls back only the statement. PostgreSQL waits deadlock_timeout (1s), then runs the cycle check and aborts the transaction that ran it.

Diagnosis. SHOW ENGINE INNODB STATUS, section LATEST DETECTED DEADLOCK, shows both transactions’ statements and which locks each held and wanted.

Prevention in code review:

Consistent lock order. Sort IDs before a batch update. Always lock account rows in ascending ID order.
Short transactions. No network calls or user think-time inside a transaction.
Index the WHERE columns, so each statement locks fewer records.
Avoid gap-lock patterns (check-then-insert). Use INSERT ... ON DUPLICATE KEY or run READ COMMITTED.
Retry on 1213, the whole transaction, with backoff. Deadlocks cannot be eliminated entirely, so retrying is mandatory.

For a hot row, detection cost grows with the number of waiters, so some systems turn detection off, set a short timeout, and queue writes to that row in the application.”

Follow-up: “Can two single-statement transactions deadlock?” Yes. An UPDATE through a secondary index locks the secondary entry then the PK entry, while another statement locks them in the opposite order.

Trap: “Just raise innodb_lock_wait_timeout” or “a deadlock is a lock timeout.” A timeout is a different failure. Raising it makes things worse, because blocked transactions hold locks longer. A second weak answer is “retry only the failed statement.” After a deadlock the whole transaction is gone, so the app must re-run all of it.

TIER 4: SYSTEMS AND DESIGN (Q11-Q15)
Q11. Redis vs MySQL: when is Redis the wrong answer?

Interviewer: “Why not just store everything in Redis? It’s faster.”

Model answer:
“Redis is wrong whenever the requirement is durability, strong consistency, or rich querying.

Durability. RDB snapshots lose everything since the last snapshot. AOF with appendfsync everysec can lose about 1 second. always fsyncs every write and gives up a lot of the speed advantage. Replication is asynchronous, so if the primary crashes after acking a write and a replica is promoted, that acknowledged write can be gone. For account balances, that’s disqualifying.
Transactions. MULTI/EXEC is atomic in execution but has no rollback. A failing command in the middle doesn’t undo the earlier ones. Cluster mode also forbids multi-key operations across slots.
Querying. No joins, no secondary indexes in the relational sense, no ad hoc analytics.
Size and cost. Everything lives in RAM, which is more than 10x the cost per GB of SSD.
Single-threaded commands. One KEYS * or O(N) command on a big structure stalls every client.

Redis is the right answer for caches, rate limiters, sessions, leaderboards (ZADD is O(log N)), and short-lived locks. A point read takes about 100µs, against 1ms or more for a MySQL read that misses the buffer pool.”

Follow-up: “Redis acks your write, then the primary dies. Is the write there?” Maybe not. Replication is async, and WAIT narrows the window but doesn’t guarantee durability.

Q12. Cache and DB consistency: cache says 99, DB says 100.

Interviewer: “Walk me through your cache design so this doesn’t happen, or heals quickly when it does.”

Model answer:
“Cache-aside. Read: check the cache; on a miss, read the DB and SET the cache with a TTL. Write: update the DB, then delete the cache key. I delete instead of updating because of concurrent writers. W1 sets DB=99, W2 sets DB=100, W2 sets cache=100, then W1 sets cache=99. The cache is now wrong permanently. A delete is idempotent and order-insensitive.

Order matters. If I delete the cache first and then update the DB, a reader can slip in between. It misses, reads old 99 from the DB, and repopulates the cache with 99 after my write lands. DB-then-delete leaves a much smaller window. A reader would have to read the DB before my commit and write the cache after my delete. Reads are usually faster than writes, so that’s rare.

Hardening:

TTL as a backstop, such as 60s, so any stale entry is bounded.
Reliable invalidation. If the delete fails after the DB commit, the entry is stale until TTL. Subscribe to the binlog (Canal or Debezium) and issue the deletes from there, with retries.
Delayed double delete (delete again after about 500ms) for the race above.
Stampede protection. Single-flight or a mutex per key, TTL jitter against avalanche, and null-caching against penetration.
Strict reads go to the DB. For checks like ‘is there enough balance to debit’, never use the cache. Read the primary.”

Follow-up: “Why not write-through?” It needs the cache and DB updated atomically, which is a distributed transaction you don’t have. It’s still racy under concurrent writers, and it fills the cache with keys nobody reads.

Trap: “Update the DB, then update the cache” (shown above), or “use 2PC between Redis and MySQL to guarantee consistency.” Cache-aside is honestly eventual consistency bounded by TTL. Claiming strict consistency from a cache means the candidate hasn’t thought through the races.

Q13. 500M-row table, queries slowing down: debugging sequence.

Interviewer: “A table has grown to 500M rows. Latency is up. What do you do, in order?”

Model answer:
“I measure before I change anything.

Scope it. Is it one query or everything? What changed: data growth, a deploy, a plan flip? Pull the slow query log or performance_schema digests (pt-query-digest) and rank by total time.
EXPLAIN ANALYZE the worst offender. Check type (ALL or range), key, estimated vs actual rows, and Extra (filesort, temporary table, Using index).
Fix the access path. Missing or wrong-order index, function on column, type mismatch (Q5), a covering index for the hot query. If estimates are far off, ANALYZE TABLE.
Check the memory story. Table size: 500M × 200B ≈ 100GB. A 200B row gives about 80 rows per 16KB page, so about 6M leaf pages, and fanout 1,170 puts the clustered tree at 4 levels (3 levels tops out around 110M rows). The depth isn’t the problem. The working set versus innodb_buffer_pool_size is. If the hot data no longer fits, every query goes to disk. Check buffer pool hit rate and iostat.
Check contention. Long transactions and history list length, lock waits, replication lag, metadata locks from DDL.
Fix query shape. LIMIT 1000000, 20 reads and discards a million rows. Use keyset pagination (WHERE id > :last ORDER BY id LIMIT 20). Also kill SELECT *, N+1 query patterns and giant IN lists.
Reduce the data. Archive cold rows. Partition by date so pruning skips partitions.
Scale out only then. Read replicas, cache, and sharding last (Q14).”

Follow-up: “EXPLAIN says rows=100 but the query scanned 5M. Now what?” Estimate and actual disagree, which means stale or skewed statistics. ANALYZE TABLE, add a histogram, and compare again with EXPLAIN ANALYZE.

Q14. Sharding: when, by what key, and what breaks first?

Interviewer: “When would you shard, and what goes wrong?”

Model answer:
“When: last. First I exhaust indexing, caching, read replicas, archiving, partitioning and a bigger box. I shard when a single primary can’t absorb the write rate, or when the data (past roughly 1-2TB) makes backup, restore and online DDL unmanageable.

Key: high cardinality, present in nearly every query, evenly distributed, and aligned with the transaction boundary. For an e-commerce system I’d shard by user_id, so ‘my orders’ and a user’s whole transaction stay on one shard. A merchant’s view needs a different path: an async-replicated copy or lookup table keyed by merchant_id. I use hash over logical shards (say 1,024 mapped onto 8 physical nodes), because with hash % N, going from N to N+1 moves N/(N+1) of the keys. Moving whole logical shards doesn’t.

What breaks, roughly in order:

Cross-shard queries and secondary-key lookups. Joins become app-side joins, broadcast tables or denormalization. Unique constraints on non-shard-key columns, like email, need a lookup table.
Distributed transactions. Avoid them by design. Otherwise use sagas or 2PC.
Global IDs. Per-shard auto-increment collides. Use Snowflake: 41 bits of timestamp, 10 bits of worker, 12 bits of sequence, which is 4,096 IDs per millisecond per worker. Or use segment allocation.
Pagination and sorting. ORDER BY ... LIMIT 20 OFFSET 1000 needs 1,020 rows from every shard and then a merge.
Hot shards. One giant merchant or celebrity user skews the load. Salt the key or give that entity a dedicated shard.
Resharding. Double-write, backfill, verify and cut over.”

Follow-up: “Why not range-shard by created_at?” All new writes hit the newest shard, which is a permanent hot spot.

Trap: “Shard early so we can scale,” then “shard by order_id” or by timestamp, then “we’ll just join across shards.” Early sharding multiplies operational cost for a problem you don’t have. A key chosen for write spread rather than query pattern makes every user-facing read a scatter-gather.

Q15. Design the storage for an order/payment ledger.

Interviewer: “Design the storage for payments. Why not Kafka plus eventual consistency?”

Model answer:
“Requirements: money is never created or destroyed, balances never go negative, retries never double-charge, and an acknowledged payment is never lost.

Model. An append-only, double-entry ledger. Each transfer inserts one debit and one credit entry that sum to zero. Entries are never updated or deleted, and corrections are new reversing entries. Account balances are a derived, row-locked cache of the sum, updated in the same transaction.

One local ACID transaction on a single primary: insert both entries, then UPDATE account SET balance = balance - :amt WHERE id = :a AND balance >= :amt, and check that affected rows = 1. Durability settings: innodb_flush_log_at_trx_commit=1, sync_binlog=1, plus semi-sync or consensus-based replication (Group Replication or Raft) so a commit is acknowledged only once it’s on at least two nodes. That gives RPO = 0. For multi-account transfers, lock accounts in ascending ID order (Q10).

Idempotency. The client sends an idempotency_key. It goes into the same transaction as the ledger entries, under a UNIQUE constraint. A retry hits a duplicate-key error and returns the stored result. If the commit succeeded but the response was lost, the retry gets the original answer. I never do check-then-insert, because two concurrent retries both pass the check. Provider callbacks get the same treatment, with a unique provider_txn_id and a conditional state transition: UPDATE payments SET status='SUCCESS' WHERE id=? AND status='PENDING'.

Events go out through the outbox pattern. The event row is inserted in the same transaction, and a relay publishes it to Kafka at-least-once. Consumers are idempotent. A reconciliation job compares ledger sums to balances and to provider statements.

Why not Kafka + eventual consistency as the source of truth. Two concurrent debits both validate against a stale balance and overdraft the account, and you can’t unsend the money. Kafka has no constraints, so it can’t enforce balance >= 0 or uniqueness atomically with the check. It has no read-your-writes, so the user can retry a payment that already happened. Its exactly-once guarantee covers Kafka-to-Kafka processing, not the external side effects of a payment. Kafka belongs downstream of the DB, as the propagation channel.”

Follow-up: “Isn’t an event-sourced log with a single sequencer used in trading?” Yes, and it’s valid. One single-writer sequencer per partition serializes decisions, and it works because the validation state lives with the sequencer and the log is durably replicated. What fails is validating against eventually consistent replicas.

Trap: “Kafka gives exactly-once, so I don’t need idempotency keys, and any overdraft gets fixed by reconciliation.” Reconciliation detects the loss after the money has left. A Redis-based idempotency lock is also weak, because the lock expires and isn’t durable, whereas the unique constraint commits atomically with the data.

NIGHT-BEFORE CHECKLIST (reproduce from memory)
Page math: InnoDB page 16KB (PostgreSQL 8KB). Fanout ≈ 16384 / (8-byte key + 6-byte pointer) ≈ 1,170. Height 3 at 1KB rows ≈ 1170² × 16 ≈ 22M rows. At 200B rows (80 per page), height 3 ≈ 110M and height 4 ≈ 128B.
Clustered vs secondary: the table is the PK tree. Secondary leaves store the PK, so a lookup costs two tree walks. Covering index = Using index. UUIDv4 PKs split pages and bloat every secondary index.
Leftmost prefix on (a,b,c): equalities extend the prefix, the first range ends seeking, the rest is ICP-filtered. ORDER BY must continue the index, and a=1 ORDER BY c filesorts.
Index killers: function on column, implicit cast (VARCHAR column vs numeric literal), collation mismatch, leading %, OR with an unindexed branch, low selectivity (roughly more than 20-30% of the table), stale stats.
MVCC: hidden DB_TRX_ID and DB_ROLL_PTR into undo. A read view holds the active-ID list, the lowest active ID and the next ID. RR builds one view per transaction, RC one per statement. Purge needs no live view. PostgreSQL uses xmin/xmax plus vacuum.
Isolation table: RU permits dirty, non-repeatable and phantom reads. RC permits non-repeatable and phantom. RR (standard) permits phantom only. SERIALIZABLE permits none. MySQL’s default is RR, PostgreSQL’s is RC. PostgreSQL RR = snapshot isolation (write skew possible, lost updates blocked), and its SERIALIZABLE = SSI with retries.
Locks on 10/20/30: next-key = (prev, cur]. Unique hit = record lock. Unique miss = gap lock. Non-unique c=20 = (10,20] + gap (20,30). No index = every scanned record locked. Gap locks only exist in RR/SERIALIZABLE and don’t conflict with each other.
Deadlock: error 1213 rolls back the whole transaction, victim = fewest rows modified. Error 1205 (50s timeout) rolls back one statement. Fix with sorted lock order, short transactions, indexed WHERE, and retry.
Lost update: atomic SET x = x + n, FOR UPDATE, or a version-column CAS. Check affected rows = 1.
Cache-aside: write the DB, then delete the cache key (never update it, never delete first). TTL backstop, binlog-driven invalidation, single-flight against stampede, TTL jitter against avalanche, null-caching against penetration, and strict reads from the DB. Ledger: double-entry, UNIQUE idempotency key in the same transaction, outbox to Kafka, commit with fsync on at least 2 nodes. IDs: Snowflake = 41 + 10 + 12 bits, 4,096 per ms per worker.
Claude works directly with your codebase
Install







just now