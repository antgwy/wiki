<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/c68223fc-af7e-4ec7-8e49-cf669cd8175b -->

Claude responded: Transactions, Isolation Levels, and MVCC: Interview Study Notes
Covering durability, fsync settings and crash recovery

Covering durability, fsync settings and crash recovery
Transactions, Isolation Levels, and MVCC: Interview Study Notes
1. ACID in plain terms
Letter	Meaning	What breaks without it	What provides it
Atomicity	All statements in a transaction take effect, or none do	Transfer $100 A→B: UPDATE A -100 runs, process crashes before UPDATE B +100. $100 vanishes.	Undo (InnoDB undo log; in PostgreSQL, abort just marks the txid aborted and the new tuple versions become invisible) plus WAL for crash recovery
Consistency	A commit moves the DB from one valid state to another valid state	CHECK (balance >= 0) isn’t enforced, so a transfer commits with balance = -50. Or a child row is committed with no parent (FK missing).	Constraints, FKs, triggers, plus the app’s own invariants. C is the odd one out: A, I, and D are DB mechanisms, while C is a property you get by declaring invariants and relying on A and I. It is unrelated to CAP “consistency”.
Isolation	Concurrent transactions behave as if they ran in some order	Two withdrawals both read balance 100, both write 20, and the account has paid out 160 (lost update).	Locks and/or MVCC
Durability	Once COMMIT is acknowledged, the data survives a crash	COMMIT returns OK, power fails, and the row is gone after restart.	WAL / redo log plus fsync
What actually provides durability
Write-ahead logging (WAL) rule: a log record describing a change must reach stable storage before the modified data page does. At commit, the log is forced to disk (fsync) before the client gets “OK”. Data pages are flushed lazily in the background (steal / no-force buffer policy).
Why this is fast: the log write is a sequential append, whereas flushing random data pages at every commit would be slow.
Group commit: many concurrent commits share one fsync.
Crash recovery (ARIES-style): analysis, then redo all logged changes (including those of uncommitted transactions), then undo the losers.
Knobs worth knowing:
InnoDB innodb_flush_log_at_trx_commit: 1 = fsync the redo log on every commit (durable). 2 = write to the OS cache on every commit and fsync about once per second (survives a mysqld crash but not an OS crash or power loss). 0 = write and flush about once per second. InnoDB also has a doublewrite buffer for torn pages, and sync_binlog=1 for the binlog.
PostgreSQL synchronous_commit=off can lose the last few hundred ms of commits but doesn’t corrupt data. fsync=off risks real corruption.
Hardware caveat: disks or SSDs with a volatile write cache that lie about flush will break durability. Use drives with power-loss protection.
Node loss: single-node fsync doesn’t survive losing the machine. You need synchronous or quorum replication for that.
2. The three read phenomena as two-transaction scripts

Setup: accounts(id=1, bal=100), orders(status) with 3 rows where status='open'.

Dirty read: reading uncommitted data

1. T1: UPDATE accounts SET bal = 0 WHERE id = 1;     -- not committed
2. T2: SELECT bal FROM accounts WHERE id = 1;        -- returns 0   <-- WRONG
3. T1: ROLLBACK;                                      -- bal is really 100

T2 saw (and may have acted on) a value that never officially existed.

Non-repeatable read: same row, two reads, different values

1. T1: SELECT bal FROM accounts WHERE id = 1;        -- 100
2. T2: UPDATE accounts SET bal = 50 WHERE id = 1; COMMIT;
3. T1: SELECT bal FROM accounts WHERE id = 1;        -- 50   <-- WRONG (within T1)
Phantom read: same predicate, different set of rows

1. T1: SELECT count(*) FROM orders WHERE status='open';   -- 3
2. T2: INSERT INTO orders(status) VALUES ('open'); COMMIT;
3. T1: SELECT count(*) FROM orders WHERE status='open';   -- 4   <-- WRONG

Phantoms are about the set of rows matching a predicate (inserts, deletes, or updates that move a row in or out of the predicate), not a change to a row you already read. Row locks alone can’t stop them, because you can’t lock a row that doesn’t exist yet.

Related anomalies the standard doesn’t name (interviewers love these):

Lost update: see §6.
Write skew: two transactions read overlapping data, then write different rows, breaking an invariant. Example: two on-call doctors each check “at least 2 on call” and each go off call. Both commit and zero are on call.
Dirty write: overwriting another transaction’s uncommitted write. Every level prevents it.
3. Isolation levels
The standard table (ANSI SQL-92)
Level	Dirty read	Non-repeatable read	Phantom
READ UNCOMMITTED	possible	possible	possible
READ COMMITTED	prevented	possible	possible
REPEATABLE READ	prevented	prevented	possible
SERIALIZABLE	prevented	prevented	prevented

The standard defines levels by phenomena, which is a known flaw. Berenson et al.’s 1995 “A Critique of ANSI SQL Isolation Levels” showed it ignores lost update and write skew and doesn’t fit snapshot isolation (SI) at all.

Honest caveats
MySQL InnoDB REPEATABLE READ (the default) largely prevents phantoms:
Plain SELECTs (consistent reads) use one snapshot (Read View) established at the first consistent read, so no phantoms.
Locking reads and writes (SELECT ... FOR UPDATE/SHARE, UPDATE, DELETE) read the latest committed data (“current read”) and take next-key locks (record lock plus gap lock) on scanned index ranges, which blocks concurrent inserts into the range.
Leak when mixing the two: T1 takes a snapshot, T2 inserts a row and commits, T1 runs UPDATE ... WHERE <matches new row>. The UPDATE touches the row via a current read, after which T1’s plain SELECT does see it.
InnoDB RR has no first-committer-wins error, so read-modify-write in app code can still lose updates.
PostgreSQL:
READ UNCOMMITTED behaves exactly like READ COMMITTED. Dirty reads are impossible in PG.
REPEATABLE READ is snapshot isolation. It has no phantoms (stronger than the standard demands) but allows write skew. Concurrent writers to the same row get ERROR: could not serialize access due to concurrent update (SQLSTATE 40001, “first updater wins”).
SERIALIZABLE is true serializability via SSI (since 9.1).
Oracle: only READ COMMITTED (default), SERIALIZABLE, and READ ONLY. Its “SERIALIZABLE” is really snapshot isolation, so write skew is possible.
SQL Server: default READ COMMITTED is lock-based unless READ_COMMITTED_SNAPSHOT is on. It also has a separate SNAPSHOT level.
What SERIALIZABLE really costs:
Lock-based (InnoDB, SQL Server): readers take shared locks, so more blocking, more deadlocks, and lower throughput. In InnoDB SERIALIZABLE, plain SELECTs become FOR SHARE when autocommit is off.
SSI (PostgreSQL): tracks read dependencies (SIREAD locks), uses extra memory, and produces false-positive aborts. In both cases the application must retry on 40001 or deadlock errors.
It is not “free correctness”. It is correctness you pay for with retries.
4. MVCC mechanics

Core idea: never overwrite a row in place for readers. Keep multiple versions, and give each transaction a snapshot that defines which versions it can see. Readers read old versions instead of waiting for locks.

PostgreSQL: versions live in the heap
Every tuple header has xmin (txid that created it) and xmax (txid that deleted or updated it, or locked it).
UPDATE = insert a new tuple version and set xmax on the old one. Old versions stay in the table until VACUUM.
Snapshot = (xmin, xmax, xip[]):
xmin: oldest still-active txid.
xmax: every txid ≥ this was not yet complete at snapshot time, so it’s invisible.
xip[]: txids in progress at snapshot time, which are also invisible.
Tuple visible if: its xmin committed and is visible to the snapshot, and its xmax is unset, aborted, or not visible to the snapshot. Commit status comes from pg_xact (the clog), cached in hint bits.
When the snapshot is taken: per statement in READ COMMITTED, and once at the transaction’s first query (not at BEGIN) in REPEATABLE READ.
Abort is cheap: no undo log, because the aborted txid just marks its tuples invisible.
InnoDB: latest version in place, old versions in undo
The clustered index record holds the newest version, plus hidden columns DB_TRX_ID (last-modifier trx id) and DB_ROLL_PTR (pointer into the undo log). The undo records form a version chain.
Read View = m_ids (active trx ids at creation), m_up_limit_id (min active id), m_low_limit_id (next trx id to be assigned), m_creator_trx_id.
Row version visible if: trx_id == creator, or trx_id < up_limit, or (trx_id < low_limit and trx_id ∉ m_ids). If not visible, follow DB_ROLL_PTR to the undo record, reconstruct the older version, and test again.
When the Read View is created: per statement in READ COMMITTED, and once at the first consistent read in REPEATABLE READ.
Worked example: T1 updates, T2 (earlier snapshot) reads

Row id=1, bal=100, written and committed by txn 90.


1. T2: BEGIN; SELECT bal FROM accounts WHERE id=1;   -- snapshot taken. Sees 100.
2. T1: BEGIN; UPDATE accounts SET bal=150 WHERE id=1; -- T1 gets id 100
3. T2: SELECT bal FROM accounts WHERE id=1;          -- ???
4. T1: COMMIT;
5. T2: SELECT bal FROM accounts WHERE id=1;          -- ???

PostgreSQL (T2 snapshot ≈ xmin=100, xmax=100, xip=[]):

Heap now has the old tuple (xmin=90, xmax=100, bal=100) and the new tuple (xmin=100, xmax=0, bal=150).
New tuple: its xmin=100 is ≥ snapshot.xmax, so the creator is “in the future” and it is invisible.
Old tuple: its xmin=90 is visible, and its xmax=100 is also ≥ snapshot.xmax, so the deletion is invisible. The old tuple therefore stays visible.
Step 3 returns 100. After T1 commits, step 5 still returns 100 under RR (snapshot is fixed), but 150 under READ COMMITTED (new snapshot per statement).

InnoDB (T2 Read View: up_limit=100, low_limit=100, m_ids={}):

The clustered record has trx_id=100, bal=150. Since 100 ≥ low_limit, it is invisible.
Follow DB_ROLL_PTR to the undo record, which rebuilds trx_id=90, bal=100. Since 90 < up_limit, it is visible.
Step 3 returns 100. Step 5 returns 100 under RR and 150 under RC.

Why T2 never blocked: it never asked for a lock. It just chose a version. T1 also never waited on T2. (Two writers to the same row still serialize on the row lock.)

5. The costs of MVCC nobody mentions
Version bloat:
PostgreSQL stores dead tuples in the table and in indexes (each index entry points at a specific tuple version). Update-heavy tables bloat both. HOT updates (no indexed column changed, free space on the same page) avoid new index entries.
InnoDB bloat shows up as undo log growth and delete-marked records.
Cleanup:
PostgreSQL VACUUM/autovacuum removes tuples no snapshot can see, updates the visibility map (which enables index-only scans), and freezes old xids. txids are 32-bit, so without freezing you hit wraparound, and PG will eventually refuse writes to protect data. Plain VACUUM mostly makes space reusable and rarely shrinks the file. VACUUM FULL rewrites the table under an exclusive lock, so people use pg_repack.
InnoDB purge threads delete undo records and delete-marked rows once no Read View needs them.
Long transactions pin old versions: cleanup can’t remove anything newer than the oldest active snapshot.
PostgreSQL: the xmin horizon is held back by long-running queries, idle in transaction sessions, abandoned replication slots, forgotten prepared transactions, and hot_standby_feedback. Result: tables and indexes grow, scans slow down.
InnoDB: history list length grows, undo tablespaces swell, and reads of hot rows walk long undo chains.
“Snapshot too old” failures:
Oracle ORA-01555: the undo needed to reconstruct your snapshot was overwritten.
PostgreSQL’s old_snapshot_threshold (removed in PG 17) deliberately errored out old snapshots to let cleanup proceed. On standbys, queries get canceling statement due to conflict with recovery when replay needs to remove rows the query still sees.
Smaller costs: per-tuple visibility checks (why count(*) in PG is slower than people expect), write amplification, and more complex failure modes.

Operational rule: watch the oldest transaction age (pg_stat_activity.xact_start, InnoDB history list length).

6. Lost update
Happening under READ COMMITTED (read-modify-write in application code)

-- items(id=7, stock=10)
1. T1: BEGIN; SELECT stock FROM items WHERE id=7;        -- 10
2. T2: BEGIN; SELECT stock FROM items WHERE id=7;        -- 10
3. T1: -- app computes 10 - 1 = 9
   T1: UPDATE items SET stock = 9 WHERE id=7; COMMIT;
4. T2: -- app computes 10 - 1 = 9 (stale!)
   T2: UPDATE items SET stock = 9 WHERE id=7; COMMIT;
-- Final: 9. Should be 8. T1's decrement is lost.

Each statement was individually fine. The bug is that the value was computed in the app from a stale read.

Three fixes

A. Atomic update in SQL


sql
UPDATE items SET stock = stock - 1 WHERE id = 7 AND stock > 0;  -- check rows affected = 1
Works at READ COMMITTED: T2 blocks on T1’s row lock, then re-evaluates against the newest committed version (PG’s EvalPlanQual) and applies stock - 1 to that.
Pros: simplest, shortest lock duration, highest throughput.
Cons: only works when the new value is expressible in SQL. Complex logic (external API calls, multi-row rules) doesn’t fit.

B. Pessimistic: SELECT ... FOR UPDATE


sql
BEGIN;
SELECT stock FROM items WHERE id=7 FOR UPDATE;   -- T2 waits here
UPDATE items SET stock = <computed> WHERE id=7;
COMMIT;
Pros: supports arbitrary app logic between read and write. The reader sees the latest committed value after waiting.
Cons: locks held across the whole transaction (including network round trips). Contention serializes work. Deadlock risk, so lock in a consistent order. NOWAIT / SKIP LOCKED help for queues. In PG RR/SERIALIZABLE, a concurrently modified row raises a serialization error instead of re-reading.

C. Optimistic: version check (compare-and-swap)


sql
UPDATE items SET stock = ?, version = version + 1
WHERE id = 7 AND version = ?;      -- 0 rows affected → someone else won, re-read and retry
Pros: no locks held while the user or service “thinks”. Great for stateless HTTP flows and low contention (JPA @Version).
Cons: retry storms under high contention. Every writer must follow the convention. Callers must handle conflict failures.

Also: PG RR or SERIALIZABLE turns lost updates into 40001 errors, so you retry instead of silently losing data. InnoDB RR does not do this for plain read-modify-write.

7. How is SERIALIZABLE implemented?

Strict two-phase locking (2PL): a transaction acquires shared locks to read and exclusive locks to write (growing phase), and releases none until commit or abort (that’s the “strict” part). Serial order = order of lock points. To stop phantoms it also needs predicate locks or index-range locks (InnoDB next-key locks, SQL Server key-range locks). Cost: readers block writers and vice versa, and deadlocks are handled by wait-for-graph detection or timeouts. It is pessimistic and simple to reason about, but contention is painful.

Serializable Snapshot Isolation (SSI, PostgreSQL ≥ 9.1): run on snapshot isolation (readers and writers don’t block), but track read-write antidependencies using non-blocking SIREAD locks. Cycles in the serialization graph require a “dangerous structure” of two consecutive rw-edges (T_in →rw T_pivot →rw T_out). When one is detected, abort one transaction with 40001. It is optimistic, has no read blocking, but produces false positives and needs retries.

What to say in the interview: “Two families. Pessimistic: strict 2PL with predicate or next-key range locks. Optimistic: SSI, which is snapshot isolation plus detecting dangerous rw-dependency structures and aborting. A third approach is actual serial execution on a single thread (VoltDB, Redis). In all cases the application must handle aborts and retries.”

8. Choosing a level in real systems

Why RC or RR dominate:

Defaults: PostgreSQL, Oracle, and SQL Server use RC. MySQL uses RR.
Lower overhead, fewer lock waits and serialization failures, no mandatory retry framework.
Apps are written with the targeted tools from §6 (atomic updates, FOR UPDATE, version checks, unique constraints) instead of paying for global serializability.
RC also gives each statement fresh data, which suits many OLTP flows.

What breaks if you pick too weak a level: double-spend in a payments system


-- wallets(id=1, balance=100). Two concurrent $80 payments at READ COMMITTED (or even PG/InnoDB RR).
1. T1: SELECT balance FROM wallets WHERE id=1;          -- 100
2. T2: SELECT balance FROM wallets WHERE id=1;          -- 100
3. T1: app: 100 >= 80 → approve
   T2: app: 100 >= 80 → approve
4. T1: UPDATE wallets SET balance = 20 WHERE id=1; COMMIT;
5. T2: UPDATE wallets SET balance = 20 WHERE id=1; COMMIT;
-- Both payments approved ($160 spent), balance shows 20 instead of -60. $80 created from nothing.

Fix: UPDATE wallets SET balance = balance - 80 WHERE id=1 AND balance >= 80 and check rows affected, plus CHECK (balance >= 0) as a backstop.

Write-skew variant (relevant to trading risk): a position limit “total exposure across accounts ≤ L”.


T1: SELECT sum(exposure) FROM positions WHERE desk='A';   -- ok, under limit
T2: SELECT sum(exposure) FROM positions WHERE desk='A';   -- ok, under limit
T1: INSERT INTO positions(desk, account, exposure) VALUES ('A', 1, 50); COMMIT;
T2: INSERT INTO positions(desk, account, exposure) VALUES ('A', 2, 50); COMMIT;
-- Limit breached. Row locks don't help, since they touch different rows.

Fixes: SERIALIZABLE with retry, or lock a single parent row (SELECT ... FROM desks WHERE desk='A' FOR UPDATE), or materialize the conflict in a shared counter row updated atomically.

Duplicate payment on retry: “check if idempotency_key exists, then insert” races at RC/RR. Use a UNIQUE constraint on the key. Unique indexes work regardless of isolation level.

9. Common misconceptions
“MVCC means no locks.” Writers still take row locks and block other writers on the same row. DDL takes heavy locks. FOR UPDATE and next-key locks exist. MVCC only means plain reads don’t block or get blocked.
“REPEATABLE READ is the same everywhere.” It isn’t (see below).
“SERIALIZABLE means transactions run one at a time.” It means the outcome is equivalent to some serial order. Execution is concurrent.
“Snapshot isolation is serializable.” It allows write skew. Oracle’s SERIALIZABLE and PG’s REPEATABLE READ are both SI.
“Wrapping read-modify-write in BEGIN/COMMIT makes it safe.” Not at RC: that’s the lost update in §6.
“READ UNCOMMITTED works in PostgreSQL.” It’s silently treated as READ COMMITTED.
“Commit means data pages are on disk.” Commit means the WAL/redo record is durable. Data pages are flushed later.
“The snapshot starts at BEGIN.” In PG it starts at the first query. In InnoDB it starts at the first consistent read (unless START TRANSACTION WITH CONSISTENT SNAPSHOT).
“Rollback undoes everything.” Sequences and auto-increment values are not rolled back, and external side effects (emails, HTTP calls) obviously aren’t.
“ACID consistency = CAP consistency.” Unrelated: ACID-C is invariant preservation, CAP-C is linearizability.
“Phantoms are only inserts.” Deletes and updates that change predicate membership also qualify.
Follow-up questions, one-line answers
Is REPEATABLE READ the same in MySQL and PostgreSQL? No. PG is snapshot isolation with first-updater-wins errors and no phantoms. InnoDB uses a snapshot for plain reads, current reads plus next-key locks for locking reads and writes, and does no write-conflict detection.
Does MVCC mean no locks at all? No, only that plain reads and writes don’t block each other.
Why don’t readers block writers? They read an old version (heap tuple or undo-reconstructed) rather than requesting a lock.
What happens if a writer hits a row another transaction has updated? It waits for that transaction. Under RC it re-evaluates against the new version. Under PG RR/SERIALIZABLE it errors with 40001.
Why doesn’t PostgreSQL need an undo log? Old versions already live in the heap. Abort just marks the txid aborted.
How does PG tell if xmin committed? It checks pg_xact (clog), cached in hint bits on the tuple.
What is write skew? Two transactions read overlapping data and write disjoint rows, jointly violating an invariant (on-call doctors).
What does a gap lock protect? The interval between index records, preventing inserts into it (phantom prevention).
Deadlock vs serialization failure? Both abort a transaction and both require the app to retry the whole transaction.
How do you reduce deadlocks? Short transactions, consistent lock ordering, access via indexes, and retry on error.
Why is count(*) slow in PG? Every tuple needs a visibility check. Index-only scans depend on the visibility map being fresh.
What happens to uncommitted transactions at crash? InnoDB redoes everything and undoes the losers. PG treats in-flight txids as aborted via clog.
Why does a long idle-in-transaction session hurt? Its old snapshot stops cleanup, causing bloat.
Does READ COMMITTED guarantee a consistent view across statements? No. Each statement gets a new snapshot.
10. Connections
Indexes and locks
InnoDB locks live on index records. A next-key lock = record lock + gap lock on the gap before the record. Unique-index equality on an existing row takes only a record lock (no gap). Range scans and non-unique lookups take next-key locks.
No usable index → locks everything scanned. A locking read with a predicate on an unindexed column scans the clustered index and locks every row it touches (often effectively a table lock), a classic RR gotcha.
Secondary index locks also lock the clustered record.
InnoDB RC disables gap locking for searches (except FK and duplicate-key checks), which is one reason many shops run RC.
PostgreSQL: SSI predicate (SIREAD) locks attach to index pages for index scans and to the relation for seq scans, so a seq scan means coarser locks and more false positives. Unique indexes and exclusion constraints enforce invariants independent of isolation level. Each tuple version has its own index entries (mitigated by HOT).
Distributed transactions (depth elsewhere)
2PC: a coordinator runs prepare then commit across participants for atomic commit. It blocks if the coordinator dies while participants are prepared, and it’s slow (PG PREPARE TRANSACTION, XA).
Outbox: write the state change and an event row in the same local transaction, then a relay publishes the event. It gives at-least-once delivery, so consumers must be idempotent.
Saga: a chain of local transactions with compensating actions for rollback. There is no isolation between steps, so intermediate states are visible and compensations must be semantic.
Related: Spanner and CockroachDB offer serializable (or stronger) distributed transactions using consensus plus clock or timestamp ordering.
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