<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/af519afd-c92b-475d-8733-36ca154f630b -->

Claude responded: Database Locks and Concurrency Control: Interview Study Notes
Checking the lock compatibility and gap-lock cases

Checking the lock compatibility and gap-lock cases
Database Locks and Concurrency Control: Interview Study Notes

Reference engine: MySQL 8.0 / InnoDB at REPEATABLE READ (RR), the default, unless noted. Postgres differences are called out where interviewers pivot.

1. Why locks exist even with MVCC (the map)

MVCC solves reader-writer conflicts, not writer-writer conflicts. Readers use a snapshot built from undo/old row versions, so a plain SELECT never blocks and is never blocked. Two transactions that want to modify the same row still need mutual exclusion, or one overwrites the other (lost update). Locking reads (FOR UPDATE) and anything that must read the latest committed data (not the snapshot) also need locks.

Approach	Mechanism	Who uses it	Best when
Pessimistic / lock-based	Acquire locks before touching data; hold to commit (strict 2PL)	InnoDB writes and FOR UPDATE; SQL Server and DB2 reads, by default	High contention, short transactions, cost of conflict is high
Optimistic	No locks while working; validate at write time (version/CAS), retry on conflict	App-level version columns, Postgres SSI, HTTP ETags, CAS in memory	Low contention, long think-time, read-heavy
MVCC snapshots	Readers see a consistent version; writers create new versions	InnoDB, Postgres, Oracle	Mixed read/write workloads; it complements locking rather than replacing it

Real databases combine them: InnoDB uses MVCC for plain reads and pessimistic row locks for writes. Postgres uses MVCC plus row locks for writes, and optimistic-style conflict detection (SSI) for SERIALIZABLE.

2. Lock taxonomy (InnoDB)
2.1 Shared (S) vs exclusive (X)
S: “I’m reading, nobody may modify.” SELECT ... FOR SHARE (8.0 name; older: LOCK IN SHARE MODE)
X: “I’m modifying.” SELECT ... FOR UPDATE, UPDATE, DELETE, INSERT

Compatibility matrix (✓ = can be granted together; rows are held locks, columns are requested):

	X	IX	S	IS
X	✗	✗	✗	✗
IX	✗	✓	✗	✓
S	✗	✗	✓	✓
IS	✗	✓	✓	✓

Memorize: S+S is fine, and everything else with X conflicts. Intention locks conflict only with full-table S/X.

2.2 Row locks are really index-record locks

InnoDB stores rows in the clustered (PK) index, and locks attach to index records.

Lock via a secondary index: it locks the secondary index record and the corresponding PK record.
No usable index on the WHERE column: InnoDB scans the clustered index and locks every record it examines.

sql
-- users(id PK, email, status)   -- NO index on status
BEGIN;
UPDATE users SET flag=1 WHERE status='banned';   -- full scan
-- Under RR: next-key locks on every PK record + the supremum.
-- Effectively a table lock: other sessions block on UPDATE/DELETE/INSERT.
RR: locks are held on all scanned rows and gaps until commit. This is the “table-scan lock disaster.”
RC: non-matching rows have their locks released after the WHERE is evaluated, so it is less catastrophic. It still causes waits and deadlocks during the scan.
Fix: add an index on the filter column. What you lock is what you scan.
2.3 Intention locks (IS / IX)
What: table-level locks taken automatically before row locks. A row S lock requires table IS; a row X lock requires table IX.
Why: so a table-level lock request (LOCK TABLES ... WRITE, some DDL) can detect “someone holds row locks in this table” with one O(1) check, instead of scanning every row lock.
IX and IX are compatible, so many writers coexist. Intention locks never block row operations; they only block full-table S/X.
2.4 Table locks vs row locks
Row locks (InnoDB): fine-grained, high concurrency, memory overhead per lock. No lock escalation in InnoDB (SQL Server escalates).
Table locks: LOCK TABLES t WRITE, MyISAM’s only mode, plus the AUTO-INC lock (a short-held, statement-scoped table lock for auto-increment allocation, tunable via innodb_autoinc_lock_mode).
3. Record, gap, and next-key locks

Setup: a unique index on id with values 10, 20, 30, isolation RR.

Lock	Covers	Notation
Record lock	The index record itself	X,REC_NOT_GAP
Gap lock	The open interval between records; blocks inserts into it	X,GAP
Next-key lock	Record + gap before it: half-open (prev, rec]	X (default mode)
Example 1: WHERE id = 20 FOR UPDATE (exists, unique index)

→ Record lock on 20 only. No gap lock, because a unique-index equality hit can’t have phantoms. Inserting 15 or 25 is allowed.

Example 2: WHERE id = 25 FOR UPDATE (does not exist)

→ Gap lock on (20, 30). (Technically a next-key lock on 30 degraded to a gap lock.) Inserts of 21..29 block. Record 30 itself is not locked, and updates of 20 and 30 still work.

Example 3: WHERE id > 15 FOR UPDATE

→ Next-key locks: (10, 20], (20, 30], (30, +∞) (the supremum pseudo-record).

Rows 20 and 30 are locked.
Gap (10,20) is locked, so inserting 11 blocks even though 11 < 15. This is a classic gotcha.
Everything above 30 is blocked, so appends are blocked.
Record 10 is not locked.

Facts to know:

Non-unique index with WHERE x = 20: next-key (10,20] plus gap (20,30).
Gap locks don’t conflict with each other. Two transactions can hold the same gap lock. They only block inserts (insert-intention locks).
Gap locks exist only at RR and SERIALIZABLE. READ COMMITTED disables them (except for FK and duplicate-key checks).
Purpose: prevent phantoms for locking reads and keep replication/binlog statement-safe.
4. Deadlocks
4.1 Minimal two-transaction deadlock

sql
CREATE TABLE acct (id INT PRIMARY KEY, bal INT);
INSERT INTO acct VALUES (1,100),(2,100);

T1: BEGIN;
T2: BEGIN;
T1: UPDATE acct SET bal = bal - 10 WHERE id = 1;   -- T1 holds X on 1
T2: UPDATE acct SET bal = bal - 10 WHERE id = 2;   -- T2 holds X on 2
T1: UPDATE acct SET bal = bal + 10 WHERE id = 2;   -- T1 WAITS for T2
T2: UPDATE acct SET bal = bal + 10 WHERE id = 1;   -- cycle! T2 gets:
    ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction

Second classic (gap-lock deadlock): both run SELECT * FROM t WHERE id=25 FOR UPDATE (both get the gap lock, compatible). Then both INSERT (25). Each insert-intention waits on the other’s gap lock, so there’s a deadlock.

4.2 Detection and victim
When a lock request must wait, InnoDB adds an edge to the wait-for graph (T1 → T2 means “T1 waits for T2”). A cycle means deadlock, detected immediately, not after the 50s timeout (innodb_deadlock_detect=ON, default).
Victim: the transaction with the smallest “weight” (roughly rows inserted/updated/deleted), i.e. cheapest to roll back. The entire transaction is rolled back, error 1213, and the app must retry the whole transaction.
On extreme hot-row workloads, detection itself becomes costly. Some turn it off (innodb_deadlock_detect=OFF) and rely on the lock-wait timeout.
4.3 Three prevention habits
Consistent lock ordering. Always touch rows in the same order (e.g. ORDER BY id; transfer locks lower account id first).
Short transactions. Don’t hold locks across network calls or user input. Commit fast.
Proper indexes. Fewer scanned rows means fewer locks and a smaller conflict surface.

Plus: always write retry logic for 1213; deadlocks are normal, not bugs. Lowering to READ COMMITTED also cuts gap-lock deadlocks.

4.4 Reading SHOW ENGINE INNODB STATUS → LATEST DETECTED DEADLOCK
Who and what: two TRANSACTION blocks, each showing the SQL statement it was running when the cycle closed.
Holds vs waits: for each, HOLDS THE LOCK(S) and WAITING FOR THIS LOCK TO BE GRANTED show the index (PRIMARY or a secondary index) and lock mode: X,REC_NOT_GAP = record lock, X = next-key, X,GAP = gap, ...INSERT_INTENTION = waiting to insert. This tells you whether it’s an ordering problem or a gap problem.
Victim: the final line *** WE ROLL BACK TRANSACTION (n) names the victim.

Tips: SET GLOBAL innodb_print_all_deadlocks=ON logs every deadlock to the error log. In 8.0, performance_schema.data_locks / data_lock_waits show live locks.

5. Lock waits and timeouts in production
innodb_lock_wait_timeout (default 50s) → ERROR 1205: Lock wait timeout exceeded. By default only the statement is rolled back, not the transaction (innodb_rollback_on_timeout=OFF), so the app may keep holding other locks.
“One slow transaction blocks the world”: a transaction updates a hot row, then stalls (network call, GC pause, forgotten COMMIT, a debugger on a prod session). Every other transaction wanting that row queues. Queued requests hold connections, the pool exhausts, the app threads block, and the whole service looks down while the DB shows low CPU. Diagnose: information_schema.innodb_trx (oldest trx_started), sys.innodb_lock_waits (who blocks whom), then kill the blocker. Prevent: short transactions, a timeout on app-side calls inside transactions, a lower innodb_lock_wait_timeout for OLTP, and alerts on transaction age.
Metadata locks (MDL): every statement takes a shared MDL on its table, held until the transaction ends. ALTER TABLE needs an exclusive MDL. A single idle-in-transaction session that once read the table makes the ALTER wait, and then all new queries on that table queue behind the waiting ALTER (visible as “Waiting for table metadata lock”). A routine DDL becomes an outage. Mitigations: set lock_wait_timeout for DDL sessions, kill old transactions before DDL, use online schema change tools (gh-ost, pt-online-schema-change). Postgres analog: ACCESS EXCLUSIVE lock queue; use SET lock_timeout.
6. Optimistic locking with a version column

sql
-- add: version INT NOT NULL DEFAULT 0
SELECT id, qty, version FROM item WHERE id = 7;      -- version = 12 (no lock held)
-- ...user think time, HTTP round trips...
UPDATE item
   SET qty = qty - 1, version = version + 1
 WHERE id = 7 AND version = 12;
-- affected_rows = 1 → success
-- affected_rows = 0 → someone else changed it: reload and retry, or surface conflict to user

Correctness: the UPDATE does a current read and takes a brief X row lock, so the check and write are atomic.

Beats SELECT ... FOR UPDATE when:

The read-modify-write spans long user think-time (edit forms, multi-step checkouts). Holding row locks for minutes would pile up waiters and exhaust connections.
The read and the write happen in different requests/transactions (stateless web).
Contention is low and conflicts are rare.

Failure mode under hot contention: N clients read version 12, one wins, N−1 fail and retry, then N−2 of those fail again. This is a retry storm: wasted work, rising latency, load amplification, potential starvation. Fixes: exponential backoff + jitter, bounded retries, switch the hot path to an atomic UPDATE qty = qty - 1 WHERE qty > 0 or pessimistic lock, or shard the hot counter.

7. Application-level equivalents
Redis distributed lock

SET lock:order:42 <random-token> NX PX 30000     # acquire: only if absent, 30s TTL
# release: compare-and-delete atomically (Lua), never plain DEL
if redis.call("get", KEYS[1]) == ARGV[1] then return redis.call("del", KEYS[1]) else return 0 end

Why the lock can be lost:

TTL expires while the holder is paused (GC, slow I/O). Another client acquires, and now two holders exist.
Async replication: the master dies before replicating the key, a replica is promoted, and a second client acquires.
Releasing without the token check deletes someone else’s lock.

Redlock (3 lines): acquire on a majority of N=5 independent Redis masters within a bounded time. Kleppmann’s critique: it depends on timing/clock assumptions and has no fencing token, so a paused client can still write. Antirez’s rebuttal: bounded drift is a reasonable assumption. Safe practice: use a fencing token (monotonic number checked by the resource) for correctness, and treat Redis locks as efficiency locks, not correctness guarantees.

Database advisory locks
MySQL: SELECT GET_LOCK('invoice:42', 5); / RELEASE_LOCK('invoice:42') (session-scoped, released on disconnect).
Postgres: pg_advisory_lock(key), pg_try_advisory_lock(key), pg_advisory_xact_lock(key) (auto-release at transaction end).
Pros: lock lives with the data, released automatically if the client crashes (no TTL guesswork), no extra infrastructure. Cons: ties up a connection; session-level locks break under transaction-pooling proxies (PgBouncer); shared DB bottleneck.
Why synchronized fails across processes

synchronized / ReentrantLock / std::mutex are in-process memory constructs. Two app instances (pods, VMs), a cron job, or an admin script each have their own memory, so they don’t see each other’s lock. Cross-process exclusion needs a shared arbiter: the database (row lock, advisory lock, unique constraint), Redis/ZooKeeper/etcd, etc.

8. Worked scenario: the last concert ticket

sql
CREATE TABLE tickets (
  id INT PRIMARY KEY, event_id INT, seat VARCHAR(8),
  status ENUM('available','sold') NOT NULL DEFAULT 'available',
  buyer_id INT NULL,
  INDEX idx_event_status (event_id, status)
);
(a) Naive: oversell

sql
-- both buyers run:
SELECT status FROM tickets WHERE id = 1;            -- both see 'available' (snapshot read, no lock)
UPDATE tickets SET status='sold', buyer_id=? WHERE id = 1;

A: SELECT → available
B: SELECT → available
A: UPDATE ... buyer 101; COMMIT
B: UPDATE ... buyer 202 (was blocked until A committed, then overwrites); COMMIT

Both are told “success”; the final state shows buyer 202. Check-then-act race / lost update. Plain SELECT takes no lock, and MVCC does not help.

(b) Pessimistic lock

sql
BEGIN;
SELECT status FROM tickets WHERE id = 1 FOR UPDATE;   -- B blocks here until A commits
-- app: if status = 'available' ...
UPDATE tickets SET status='sold', buyer_id=? WHERE id = 1;
COMMIT;

Correct: B then reads sold and reports failure. Cost: buyers serialize per ticket and hold a lock across 2 round trips plus app logic. For “give me any available seat,” avoid all buyers queueing on one row:


sql
SELECT id FROM tickets WHERE event_id=9 AND status='available' LIMIT 1 FOR UPDATE SKIP LOCKED;
(c) Atomic conditional UPDATE (optimistic in spirit)

sql
UPDATE tickets SET status='sold', buyer_id=? WHERE id = 1 AND status = 'available';
-- affected_rows = 1 → you got it; 0 → sold out / lost the race

One statement, one round trip. The row lock is held only for that statement, and the check is atomic with the write. Highest throughput of the three, and no read step to go stale.

(d) Unique constraint as the final guard

sql
CREATE TABLE sales (ticket_id INT PRIMARY KEY, buyer_id INT NOT NULL);
INSERT INTO sales (ticket_id, buyer_id) VALUES (1, ?);   -- 2nd buyer: ERROR 1062 duplicate key

Correct regardless of bugs, missing locks, multiple services, or a manual script. Caveat: concurrent duplicate inserts take locks and can themselves deadlock under contention. Handle 1062 as “lost” and 1213 with retry.

Comparison
Approach	Correct?	Throughput	Notes
(a) Naive	✗ oversell	High (wrongly)	Never ship
(b) FOR UPDATE	✓	Lowest; lock held across round trips	Fine for multi-step logic; use SKIP LOCKED for “any ticket”
(c) Atomic UPDATE	✓	Best	Needs single-statement conditions; check affected_rows
(d) Unique constraint	✓	Good	Defense in depth: use with (c), not instead of it

Production answer: (c) for the hot path, (d) as the invariant, plus a held status with an expiry for the cart/payment window.

9. Common misconceptions
“MVCC means no locks.” Readers don’t block, but writers lock rows, and locking reads exist.
“InnoDB locks rows.” It locks index records. No index → scan → locks everything scanned.
“A SELECT inside a transaction protects the row.” Plain SELECT is a non-locking snapshot read; you need FOR UPDATE/FOR SHARE (or an atomic write).
“REPEATABLE READ prevents all anomalies in InnoDB.” Snapshot reads hide phantoms, but current reads (UPDATE, FOR UPDATE) see the latest data, mixing the two surprises people. Write skew is still possible without locking reads.
“Deadlocks are bugs you can eliminate.” They’re an expected outcome of concurrency. Reduce them, and always retry.
“A lock timeout rolls back my transaction.” Default is statement-level rollback only; earlier locks are still held.
“FOR UPDATE on a nonexistent row does nothing.” It takes a gap lock that blocks inserts (RR).
“Gap locks block each other.” They don’t; they block inserts. That’s why two gap-lock holders can deadlock on insert.
“Optimistic is always faster.” Only at low contention; hot rows cause retry storms.
“A Redis SET NX lock is a mutex.” TTL expiry plus failover means it’s not safe for correctness without fencing.
“InnoDB detects deadlock after the 50s timeout.” Detection is immediate via wait-for graph; 50s is the non-deadlock wait limit.
Follow-up questions (one-line answers)
FOR SHARE vs FOR UPDATE? S allows other readers but blocks writers; X blocks both locking readers and writers.
NOWAIT vs SKIP LOCKED? NOWAIT errors immediately if the row is locked; SKIP LOCKED silently skips locked rows (queues; not for consistent reads).
What’s an insert-intention lock? A gap-lock variant signalling “I’ll insert here”; it waits on others’ gap locks but not on other insert-intentions at different positions.
Why does READ COMMITTED reduce deadlocks? No gap/next-key locks, and non-matching rows are unlocked after scan.
Does SERIALIZABLE use locks in InnoDB? Yes: plain SELECT is implicitly FOR SHARE (with autocommit off).
Strict 2PL? Acquire locks as you go, release none until commit/rollback.
Does InnoDB escalate locks? No (SQL Server does).
Postgres row locking differences? Lock state lives in the tuple header (xmax), no gap locks, readers never block; FOR NO KEY UPDATE is a weaker X; SERIALIZABLE uses SSI (abort on dangerous structure).
Find the blocker now? sys.innodb_lock_waits, performance_schema.data_locks, information_schema.innodb_trx.
Hot counter? Atomic UPDATE c = c + 1, shard into N rows and sum, or buffer in memory and flush.
How to prevent lost updates? Atomic UPDATE SET x = x + ?, version column, or FOR UPDATE.
LIMIT without an index on FOR UPDATE? It may scan and lock far more than LIMIT rows.
10. Connections
Locks ↔ isolation levels
Level	Plain SELECT	Locking behavior (InnoDB)
READ UNCOMMITTED	Reads dirty data	Writes still take X record locks
READ COMMITTED	Fresh snapshot per statement	Record locks only; no gap locks; non-matching rows unlocked
REPEATABLE READ (default)	One snapshot per transaction	Next-key + gap locks for locking reads/writes
SERIALIZABLE	Implicit FOR SHARE	Next-key locks everywhere; most blocking

Higher isolation in InnoDB means more locking, and more locking means more waits and deadlocks.

Locks ↔ index design
Locks follow the index the optimizer chooses. A selective, covering index shrinks the locked set.
A unique index avoids gap locks on equality hits; a non-unique index adds gap locks.
Composite index column order affects which ranges get next-key locked.
Missing index → table-scan lock disaster. Wrong index chosen (stale stats) → surprising lock ranges.
Secondary-index locks also lock PK records; two queries using different indexes on the same row can deadlock via different acquisition orders.
Why trading systems avoid DB locks in the hot path
Latency tails: lock waits, deadlock victims, and retries make p99/p999 unbounded; the DB round trip alone costs milliseconds against microsecond budgets.
Single-writer principle: partition state by instrument/account so one thread owns each partition. No locks, no contention, deterministic order. Orders flow through a sequencer / ring buffer (LMAX Disruptor style) or an Aeron/Kafka-style log.
State in memory (order books, positions, risk limits), updated by CAS or by the single owner thread. State is recoverable by replaying a journal/event log.
The database is off the hot path: asynchronous persistence, audit, post-trade, reconciliation, and reporting. Idempotency keys and sequence numbers provide dedup instead of lock-based exclusion.
The interview line: “Locks buy correctness by making threads wait; trading systems buy correctness by making conflicts impossible through partitioning and sequencing.”
Appendix: SKIP LOCKED queue worker

sql
CREATE TABLE jobs (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  status ENUM('queued','running','done') NOT NULL DEFAULT 'queued',
  payload JSON, locked_by VARCHAR(64), locked_at DATETIME NULL,
  INDEX idx_status_id (status, id)          -- index is essential: avoids scan + over-locking
);

-- Worker claim step (short transaction):
BEGIN;
SELECT id, payload FROM jobs
 WHERE status = 'queued'
 ORDER BY id
 LIMIT 10
 FOR UPDATE SKIP LOCKED;                    -- skips rows other workers already hold
UPDATE jobs SET status='running', locked_by='worker-7', locked_at=NOW()
 WHERE id IN (/* ids returned above */);
COMMIT;                                     -- release locks BEFORE doing the work

-- ...process jobs outside the transaction...
UPDATE jobs SET status='done' WHERE id = ?;

-- Reaper for crashed workers:
UPDATE jobs SET status='queued', locked_by=NULL
 WHERE status='running' AND locked_at < NOW() - INTERVAL 10 MINUTE;

Workers never block each other, and each job is claimed by exactly one worker. The tradeoff is that SKIP LOCKED gives an intentionally inconsistent view (fine for queues, wrong for reports). Available in MySQL 8.0.1+ and Postgres 9.5+.

Claude works directly with your codebase
Install







1 minute ago