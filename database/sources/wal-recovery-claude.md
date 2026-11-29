<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/45976920-3d67-4fe7-a87f-c71329f3fc90 -->

Claude responded: Write-Ahead Logging and Crash Recovery: Interview Study Notes
Building worked examples for the ARIES undo and redo cases

Building worked examples for the ARIES undo and redo cases
Write-Ahead Logging and Crash Recovery: Interview Study Notes
1. Mental model

The WAL rule (precise form):

Write-ahead rule: a dirty data page may be written to disk only after every log record describing changes to that page is durable (pageLSN <= flushedLSN at the moment of the page write).
Force-log-at-commit rule: a transaction is committed only when its commit record, and therefore all its earlier records, is durable.

These two rules let the buffer manager use the fast policy, steal / no-force:

Steal: dirty pages of uncommitted transactions may be written to disk (needs undo info in the log).
No-force: pages of committed transactions need not be written at commit (needs redo info in the log).

Data pages are random-write and expensive to flush at commit. The log is a sequential append, so it is the only thing flushed synchronously. Everything else is deferred and reconstructible from the log.

Crash timeline without WAL: transfer $20 from A to B, with A=100 on page P7 and B=50 on page P9.


t0  T1: A: 100 -> 80 (buffer pool, P7 dirty)
t1  T1: B: 50 -> 70  (buffer pool, P9 dirty)
t2  Background writer flushes P7 (A=80) to disk
t3  Power loss. P9 never written.
    Disk: A=80, B=50 -> $20 vanished. T1 never committed, and nothing on disk says
    "undo A". Atomicity is broken.

The mirror image is that COMMIT is acknowledged, both pages are still in RAM, and power is lost. Durability is broken.

With WAL: the log records <T1, P7, A: 100->80> and <T1, P9, B: 50->70> are flushed before P7 can be flushed (at t2, the buffer manager sees pageLSN(P7) > flushedLSN and forces the log first). After the crash, recovery finds T1 has no commit record, so it undoes A to 100. If T1 had a durable commit record, it would redo B to 70.

2. Redo vs undo

Log record anatomy (ARIES-style, physiological): <LSN, txnID, prevLSN, pageID, operation, undo info (before-image or inverse op), redo info (after-image or op)>.

prevLSN chains a transaction’s records backwards, so rollback walks the chain without scanning the log.
Physiological means physical to a page (names the page) but logical within it (“insert tuple at slot 5”). This keeps records small but makes them non-idempotent, which is why section 8’s LSN check exists.
	Redo	Undo
Purpose	Reapply a change that may not have reached the data page	Reverse a change of a transaction that didn’t commit
Information used	After-image / forward operation	Before-image / inverse operation
Normal operation	Never runs; the record is only generated	Never runs unless rollback
Runtime rollback (ROLLBACK, deadlock victim)	No	Yes; walks prevLSN chain, writes CLRs
Crash recovery	Yes, for everything in the redo window	Yes, only for loser transactions
Exists because of	No-force	Steal

Classic confusion: “redo is for committed transactions, undo for uncommitted.” That is wrong for ARIES. Redo repeats all history (section 3) and ignores commit status. Undo is applied to the result of that repeat. Also, PostgreSQL has no undo log. An abort just marks the xid aborted, and its tuple versions stay invisible until vacuum. PostgreSQL’s WAL is redo-only. InnoDB has both a redo log and an undo log, and the undo log pages are themselves protected by redo.

Worked example: T1 updates balance on page P7 from 100 to 80.


LSN 10  T1 BEGIN
LSN 20  T1 UPDATE P7.balance  undo:100  redo:80   prevLSN=10
LSN 30  T1 COMMIT
Crash scenario	Disk P7	Redo	Undo	Final
A. Before LSN 30 durable, P7 not flushed	100, pageLSN<20	Applies (→80, pageLSN=20)	T1 is a loser: restore 100, write CLR(LSN 40, undoNext=10), END	100
B. Before LSN 30 durable, P7 was flushed (steal)	80, pageLSN=20	Skipped (pageLSN ≥ 20)	Restore 100	100
C. After LSN 30 durable, P7 not flushed (no-force)	100	Applies → 80	None (T1 committed, END written)	80
D. After LSN 30 durable, P7 flushed	80, pageLSN=20	Skipped	None	80
B is why undo info must exist: without it, disk holds an uncommitted 80 forever.
C is why redo info must exist: the client was told “committed” but the page never made it.
If the commit record was in the log buffer but not yet fsynced at crash time, the client was never acknowledged, so treat it as A or B. This is correct.
In A, if LSN 20 itself weren’t durable, then P7 can’t have been flushed (WAL rule), so the disk state is just 100 and no one can tell the transaction existed.
3. The three phases of ARIES recovery

Bookkeeping structures:

Transaction table (ATT): txnID → {status (running/committing/aborting), lastLSN}
Dirty page table (DPT): pageID → recLSN, where recLSN is the LSN of the first record that dirtied the page since it was last flushed. It is a lower bound on where redo for that page must start.
Master record: a fixed disk location pointing to the LSN of the last completed checkpoint’s BEGIN_CHECKPOINT.

Phase 1: Analysis (forward scan from the last checkpoint; reads log only, no data pages)

Initialize ATT and DPT from the END_CHECKPOINT snapshot, then scan forward to the end of the log.
Any record for a transaction → add or update its ATT entry (lastLSN). Commit record → status = committed. End record → remove from ATT.
Any update/CLR on a page not in the DPT → add it with recLSN = this LSN.
Outputs:
RedoLSN = min(recLSN in DPT), where redo begins.
Losers = ATT entries not committed. Committed ones just get an END record.
The DPT, used to skip needless page reads in redo.

Phase 2: Redo (forward scan from RedoLSN)
For each update or CLR record, skip if any of these hold:

The page isn’t in the DPT.
recLSN(page) > record.LSN.
After reading the page, pageLSN >= record.LSN.

Otherwise reapply the change and set pageLSN = record.LSN. Checks 1 and 2 avoid I/O, and only check 3 needs the page.

Why repeat history, including losers?

It restores the exact crash-time state, so undo runs against a known, consistent state and not some mixture of flushed and unflushed pages.
It is required for fine-grained locking. A page may contain changes from a loser T1 and a winner T2 (different rows). You cannot “redo only committed” or “skip T1’s page” without losing T2’s changes.
It handles CLRs from rollbacks that were in progress at crash time uniformly.
It makes redo one simple rule (compare LSNs) with no commit-status logic.

Phase 3: Undo (backward, losers only)

Maintain a ToUndo set of the lastLSNs of all losers. Repeatedly take the largest LSN, so undo proceeds in reverse global log order.
For an update record: undo it, write a CLR whose undoNextLSN = record.prevLSN, then continue with prevLSN.
For a CLR: don’t undo it. Jump to undoNextLSN.
When a transaction’s chain is exhausted, write END.

CLRs and not undoing twice:
A CLR is a redo-only record describing an undo action. Its undoNextLSN points to the next record that still needs undoing. Example: T1 has updates at LSN 10, 20, 30.


Undo 30 -> CLR 40 (undoNext=20)
Undo 20 -> CLR 50 (undoNext=10)
*** crash during recovery ***
Restart: Analysis -> T1 loser, lastLSN=50
         Redo    -> repeats CLR 40 and CLR 50 (pages return to the post-undo state)
         Undo    -> lastLSN=50 is a CLR, so jump to undoNext=10, undo only LSN 10

Records 20 and 30 are never undone again, and the log doesn’t grow unboundedly across repeated crashes. Without CLRs, a crash during undo would re-undo already-undone changes, which can double-apply inverse operations (e.g. increments).

4. Checkpoints

Purpose: bound recovery work. Without checkpoints, redo starts at the beginning of time, and log files can never be recycled.

What a fuzzy checkpoint writes (ARIES): a BEGIN_CHECKPOINT record, then an END_CHECKPOINT record containing a snapshot of the ATT and DPT as of begin, then an update to the master record. It does not need to flush all dirty pages synchronously. Dirty pages continue to be flushed by background writers, and transactions keep running.

Sharp (consistent) checkpoint: stop or quiesce activity, flush all dirty pages, then write the record. Recovery starts exactly at the checkpoint with no real redo. But it stalls the system for seconds to minutes on a large buffer pool, which is unacceptable for OLTP.

Real systems (both are fuzzy in spirit):

PostgreSQL: a checkpoint records a redo pointer, flushes all pages that were dirty at that point (spread out over checkpoint_completion_target × checkpoint_timeout, default 0.9 × 5 min), then writes the checkpoint record. Triggers are checkpoint_timeout (5 min default) or max_wal_size (1 GB default). After a checkpoint, the first modification of each page writes a full-page image (full_page_writes) to protect against torn pages.
InnoDB: continuous fuzzy checkpointing. The checkpoint LSN advances to the oldest dirty page’s LSN (the min recLSN). The redo log is circular (innodb_redo_log_capacity, default 100 MB in 8.0.30+, commonly set to GBs). If the checkpoint can’t keep up with the log write rate, InnoDB forces aggressive flushing and eventually stalls writers (sync flush).

The trade-off:

Recovery time ≈ (WAL bytes since redo start) ÷ replay rate. Replay rate is roughly 50–300 MB/s if pages are cached, much slower if each record needs a random page read (cold cache, partly mitigated by recovery prefetch in newer PostgreSQL).
Illustrative: 10 MB/s WAL rate × 5 min = ~3 GB → recovery on the order of tens of seconds to a couple of minutes. Checkpoint every 30 min = ~18 GB → minutes to tens of minutes.
Costs of frequent checkpoints:
I/O bursts from flushing dirty pages.
Write amplification: hot pages get written to disk repeatedly instead of coalescing many updates into one write.
Full-page-image storms in PostgreSQL. If a random-update workload touches 100k distinct pages per interval, that’s ~800 MB of extra WAL per checkpoint, and more checkpoints means more such bursts.
Costs of infrequent checkpoints: long recovery, more WAL disk space retained, and a larger burst when the checkpoint finally flushes.
Typical tuning is to pick a recovery-time target (e.g. under 2 min), then size max_wal_size or the redo capacity so checkpoints are timer-triggered rather than size-triggered.
5. Commit durability and fsync

Exact path of COMMIT:

The transaction’s log records are already in the log buffer (memory), with LSNs assigned.
Append the commit record, getting commitLSN.
Ensure flushedLSN >= commitLSN: write() the buffer to the OS file, then fsync() / fdatasync() (or O_DSYNC / O_DIRECT + flush) so the device persists the bytes.
Release locks, then acknowledge the client.

Data pages are not part of this path.

Why fsync is expensive: it is a synchronous barrier that must reach non-volatile media and defeat volatile write caches. Typical latencies:

7.2k RPM HDD: ~8 ms (about one rotation), so ~120 fsyncs/s.
Cloud network block storage: ~0.5–2 ms.
Consumer NVMe without power-loss protection: ~0.5–several ms (must flush the cache).
Enterprise NVMe with power-loss-protection capacitors: ~20–100 µs.

Filesystem metadata updates can add extra journal writes, so log files are preallocated and fdatasync is preferred.

Durability knobs:

Setting	Behavior	What can be lost	When acceptable
PG synchronous_commit=on (default)	Wait for local WAL flush (plus sync replicas, if configured)	Nothing acknowledged	Default for money/orders
PG remote_apply / remote_write	Wait for standby apply / standby OS write	remote_write: committed data could be lost if standby OS and primary both fail	Stronger or weaker replica guarantee, per risk
PG synchronous_commit=local	Local flush only, ignore sync standby	Failover may lose recent commits	Mixed-criticality workloads
PG synchronous_commit=off	Return before WAL flush; WAL writer flushes every wal_writer_delay (200 ms)	Up to ~3× that delay (~600 ms) of acknowledged commits on crash; no corruption	Session data, event ingestion, metrics, re-playable loads
PG fsync=off	Never fsync	Possible corruption	Throwaway bulk load into a scratch cluster only
InnoDB innodb_flush_log_at_trx_commit=1	write + fsync at every commit	Nothing	Default, ACID
=2	write to OS cache at commit, fsync ~once per second	~1 s of commits on OS crash / power loss; survives mysqld crash alone	Replicated setups where the OS/power-loss window is tolerable
=0	Write and fsync ~once per second	~1 s of commits even on mysqld process crash	Rarely a good idea

Also set sync_binlog=1 in MySQL when the binlog matters (replication/PITR). Otherwise a crash can leave the binlog and the engine disagreeing.

Acceptable when: the data is derivable, re-ingestable, or low-value, or when durability is provided by another mechanism (synchronous replication to N peers). Not acceptable for committed orders, fills, balances, and similar. Relaxed commit trades recency for latency and throughput, while consistency is preserved because WAL ordering still holds.

Trading-firm angle: latency-critical paths often avoid disk fsync in the hot path and get durability from in-memory replication across nodes plus asynchronous journaling. The question to ask is which failures you must survive (process, host, rack) and what ack point is acceptable.

6. Group commit

Mechanism: the first committer becomes the leader and starts the fsync. While it is in flight, other committers append their commit records to the buffer and wait. When the fsync returns, everyone whose commitLSN <= flushedLSN is released together. The next fsync then covers all commit records that accumulated meanwhile. Durability per transaction is unchanged: each waits for an fsync that covers its record. Only the cost is shared.

Batch size follows Little’s law: commits per fsync ≈ arrival rate × fsync time.

Throughput example, 1 ms fsync (cloud/SSD-class), at most 1,000 fsyncs/s:

Concurrent committers	Commits per fsync	Fsyncs/s	Max TPS (fsync-bound)
1 (serial)	1	1,000	~1,000
10	~10	~1,000	~10,000
100	~100	~1,000	~100,000 (CPU/locks bound well before this)

20,000 TPS example: 20,000 × 0.001 s = ~20 commits per fsync, with fsyncs still at ~1,000/s.

HDD example, 8 ms fsync: about 125 fsyncs/s, so 1 client gets ~125 TPS. 100 clients get up to ~12,500 TPS.

Latency cost: a commit waits for the in-flight fsync to finish and then for its own, so average commit latency is roughly 1–2× fsync time. Knobs to widen batches artificially are PostgreSQL commit_delay / commit_siblings and MySQL binlog_group_commit_sync_delay. MySQL’s binlog group commit has three stages (flush → sync → commit), and the commit order matches the binlog order.

Takeaway: the fsync rate is bounded by the device. TPS is bounded by how many commits you can pack into each fsync.

7. Logging in replication

Core idea: the WAL is a totally ordered, durable record of every change. Shipping it to another node and replaying it produces a copy of the state.

Physical replication (PostgreSQL streaming replication, Aurora, and most storage-level replication): ship the WAL bytes, which are redo records naming pages and offsets. The replica runs the redo path continuously. A PostgreSQL hot standby is essentially “crash recovery that never finishes.” The replica is byte-for-byte identical, so the same major version and architecture are required, it replicates the whole cluster (no per-table filtering), and a failover is just promotion. Costs: replay is typically single-threaded and can lag, and long-running read queries on the replica can conflict with replay (recovery conflicts). There’s no undo to run, because aborted transactions are simply invisible via commit-status records.

Logical replication (PostgreSQL logical decoding with wal_level=logical, publications and subscriptions; MySQL row-based binlog; Debezium CDC): decode the log into row-level changes (“insert/update/delete on table X, key K”) and apply them as SQL-level operations on the subscriber. This supports per-table filtering, cross-version and cross-engine targets, different schemas, and feeding Kafka. Costs: needs primary keys or replica identity, DDL is often not replicated automatically, higher overhead, and apply-side conflicts are possible. MySQL replication uses the binlog (logical), which is distinct from InnoDB’s redo log (physical, engine-internal).

What the replica replays: committed and in-flight changes arrive in log order. Visibility is controlled by commit/abort records (MVCC), not by withholding the data.

“The log is the database”: the tables are a cache of the log’s latest state. Aurora makes this almost literal. The compute node sends only redo records to storage nodes, and the storage layer materializes pages on demand from the log, with no page flushing or checkpointing from the compute layer. Point-in-time recovery is the same idea: base backup + archived WAL replayed to a target LSN or timestamp.

8. LSNs and page LSNs: why redo is idempotent
LSN = monotonically increasing log position. In PostgreSQL it is a 64-bit byte offset in the WAL stream (e.g. 0/16B3748). InnoDB’s is a similar byte-count. SQL Server uses a three-part VLF:block:slot number.
pageLSN lives in the page header: the LSN of the last log record applied to that page.
Modification protocol: append the log record (get its LSN) → modify the page under its latch → set pageLSN = LSN.
Write-ahead enforcement: before writing a page to disk, make sure flushedLSN >= pageLSN, flushing the log first if not.
Redo check: if (page.pageLSN >= record.LSN) skip; else { apply; page.pageLSN = record.LSN; }

Why this is needed: physiological records like “insert tuple at slot 5” are not idempotent on their own. Applying one twice would insert twice. The LSN comparison makes re-application safe. A page that already contains the effect carries a pageLSN ≥ the record, so redo skips it. Since LSNs are totally ordered and each page’s changes apply in LSN order, you can crash during recovery and rerun redo from the same starting point any number of times.

Related details:

The DPT’s recLSN gives the earliest place redo must look for each page, and the min over the table is where redo starts.
A page that’s not in the DPT was flushed after its last change, so nothing needs redoing, which saves the read.
Torn pages: pageLSN does not protect against a partial page write (e.g. an 8 KB page written as 4 KB sectors, with half old and half new). Systems add full-page images (PostgreSQL) or a doublewrite buffer (InnoDB) so recovery can restore a clean base page before applying redo.
9. Misconceptions and follow-up questions

Misconceptions

“WAL writes everything twice, so it’s slower.” The log write is a cheap sequential append. Data-page writes are deferred, batched, and coalesced, so many updates to a hot page cost one eventual write. The alternative, force at commit, means random writes on the critical path.
“Redo is for committed transactions, undo for uncommitted.” ARIES redoes everything (repeating history) and then undoes losers. Redo doesn’t consult commit status.
“COMMIT returned, so my data page is on disk.” Only the commit log record is durable. The page may sit dirty in RAM for minutes (case C in section 2).
“A checkpoint is a commit” or “a checkpoint flushes only committed data.” Checkpoints are independent of transaction boundaries and flush dirty pages regardless of commit status (steal).
“If fsync returned, it’s durable.” Only if the hardware honors flush. Volatile write caches without power-loss protection can lie. Also, PostgreSQL’s 2018 “fsyncgate” showed that after a failed fsync the kernel may drop dirty pages and a retry can falsely succeed, so PostgreSQL now PANICs on fsync failure (data_sync_retry=off).
“Redo log and undo log are the same thing.” InnoDB has both, with different jobs. PostgreSQL has no undo log at all.
“Group commit weakens durability.” It doesn’t. Each transaction still waits for an fsync that covers its own record.
“synchronous_commit=off can corrupt the database.” No. It can lose the most recent acknowledged commits, but the database stays consistent. fsync=off is the dangerous one.
“WAL protects against disk failure.” A single disk holding both log and data dies with both. You need replication or backups.

Likely follow-ups (one-line answers)

If WAL is on disk, why write data pages at all? The log is unbounded and ordered by time, not organized for reads, and replaying it all would make recovery infinitely long. Checkpointing pages is what allows the log to be truncated.
Why not use no-steal/force and skip logging complexity? Force makes commit do random page I/O, and no-steal pins all dirty pages of uncommitted transactions, so a big transaction can’t exceed memory.
Does COMMIT returning mean my data page is on disk? No, only the commit record is durable.
WAL vs filesystem journaling, same idea? Same principle (log intent first, apply in place later). But ext4’s default journals only metadata and gives no transaction-level atomicity or undo, so databases still need their own WAL plus fsync.
What if the system crashes during recovery? Recovery is idempotent (pageLSN checks plus CLRs), so you just restart it.
How does recovery know where to start? The master record points to the last checkpoint, then analysis computes the redo start from the DPT.
When can WAL files be recycled? Once they are older than the checkpoint redo point and no consumers need them (archiver, replication slots, standby). A stuck replication slot is the classic cause of pg_wal filling the disk.
Why are CLRs redo-only? An undo action must never itself be undone. Its job is to record that the undo happened and where undo should resume (undoNextLSN).
How does PostgreSQL abort without undo? It marks the xid aborted in pg_xact, so its tuples are invisible, and vacuum reclaims them later.
What does rollback at runtime use? The in-memory (or cached) prevLSN chain of the transaction’s own records, writing CLRs as it goes.
10. Connections

Transactions / MVCC: InnoDB’s undo log has a double life.
The undo log serves rollback (restore the old image) and MVCC (a consistent read walks the row’s roll pointer, DB_ROLL_PTR, back through undo records to reconstruct the version visible to its read view). Purge threads can remove undo records only once no read view needs them. A long-running transaction therefore blocks purge, and the history list length grows. Undo pages are ordinary pages protected by redo. PostgreSQL stores old versions in the heap instead, and vacuum cleans them up.

Storage engines: LSM trees as log-structured storage.
In RocksDB or LevelDB, writes go to a WAL + memtable, the memtable flushes to an immutable sorted SSTable, and the WAL segment is dropped once its memtable is flushed. The WAL only protects the memtable, while the SSTables are themselves the durable data. In a B-tree engine, the WAL protects in-place updates to pages. Both rely on append-only logging for the write path.

System design (one line each):

Kafka: the partition log is the primary data store. Durability comes mostly from replication (acks=all plus min.insync.replicas) rather than per-message fsync.
Raft: a log entry counts as committed once persisted on a majority, and nodes must fsync log entries and term/vote state before replying, which is the WAL rule applied to consensus.
Event sourcing: events are the source of truth and current state is a projection. Snapshots play the role of checkpoints, and replay is redo.
30-second answer for the whiteboard

“WAL means a page can’t hit disk before the log records describing it are durable, and a commit isn’t acknowledged until its commit record is fsynced. That lets the buffer pool be steal/no-force. After a crash, ARIES runs analysis to rebuild the transaction table and dirty page table from the last checkpoint, redo to repeat all history, skipping any record where pageLSN >= record LSN, and undo to roll back losers, writing CLRs so a crash during undo never undoes the same change twice. Fsync cost is amortized by group commit, checkpoints bound recovery time, and the same log stream feeds replication.”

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