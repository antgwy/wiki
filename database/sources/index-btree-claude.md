<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/483d2fad-142f-4473-9ddf-2468f9c3cf9b -->

Claude responded: Indexes and B+ Trees: Interview Study Notes
Checking the filesort cases for multi-range queries

Checking the filesort cases for multi-range queries
Indexes and B+ Trees: Interview Study Notes

Glossary: 聚簇索引 = clustered index · 回表 = “return to table” (the extra PK lookup) · 覆盖索引 = covering index · 最左前缀 = leftmost prefix · 索引下推 = index condition pushdown (ICP) · 页分裂 = page split

1. Intuition and cost model
The book analogy
No index: to find “B+ tree” in a 1,000-page book, you read up to 1,000 pages. That is a full table scan, O(N).
With an index: the back-of-book index is sorted, so you binary-search it (about 10 steps), get a page number, and jump there.
Clustered vs secondary (preview): the book’s content ordered by chapter is the clustered order. The back-of-book index is a secondary index whose entries are “pointers” (page numbers, i.e. PKs).
The unit of cost is the page, not the row

Disks and buffer pools move pages (InnoDB: 16 KB; Postgres: 8 KB). The goal of an index is to minimize pages touched.

Worked numbers: 100M rows, 16 KB pages
Quantity	Value
Row size (say)	~200 B
Rows per leaf page	16384 / 200 ≈ 80
Leaf pages	100M / 80 ≈ 1.25M pages ≈ 20 GB
Internal fanout (bigint key + ~6 B pointer ≈ 14–20 B/entry)	textbook 16384/14 ≈ 1,170; with overhead and fill factor, ~700–1,000. Use ~1,000.
Tree height	1.25M leaves → ~1,250 level-2 pages → 2 → root = 4 levels (3 if fanout ≥ 1,250)
Upper-level footprint	Top 3 levels ≈ 1,250 pages ≈ 20 MB, so they are always in the buffer pool

Point lookup: 4 page touches, but only ~1 physical read, because the leaf is the only page likely not cached.

NVMe ≈ 0.1 ms. HDD ≈ 10 ms.

Full scan: 1.25M pages, 20 GB.

Storage	Scan time for 20 GB	Point lookup	Ratio
HDD (150 MB/s seq, 10 ms random)	~133 s	~10–40 ms	~3,000–10,000×
SATA SSD (500 MB/s)	~40 s	~0.1–0.4 ms	~100,000×
NVMe (3 GB/s)	~7 s (CPU-bound at ~5–10M rows/s → 10–20 s)	~0.1 ms	~100,000×

Why not a binary tree on disk? log₂(100M) ≈ 27 levels means ~27 I/Os. A B+ tree is log₁₀₀₀(N) ≈ 3–4. Fanout is the whole game: the tree is wide and shallow so that one page read eliminates ~99.9% of the search space.

Capacity of a height-3 InnoDB tree (the famous interview number): 1,170 × 1,170 × 16 rows/leaf (1 KB rows) ≈ 22M rows. With 200 B rows (80 per leaf) it is ≈ 110M rows.

Range query: find the first leaf (4 reads), then follow the leaf chain. 1,000 matching rows ≈ 13 leaf pages.

2. B-tree vs B+ tree
	B-tree	B+ tree
Where is data (row or row pointer)?	In every node (internal and leaf)	Only in leaves
Internal nodes hold	keys + data + child pointers	keys (separators) + child pointers only
Keys duplicated?	No, each key appears once	Yes, separator keys in internal nodes also appear in leaves
Leaf level	Not linked	Linked list (InnoDB: doubly linked)
Search cost	Variable; may stop at an internal node	Always root→leaf, uniform latency
Fanout	Lower (data eats page space)	Higher (only keys in internal nodes)
Range scan	In-order traversal, bouncing up and down the tree	Find the start leaf once, then walk the leaf chain sequentially
Why databases chose B+
Higher fanout. Internal pages hold only keys. With 200 B rows in the internal nodes, a B-tree node holds ~80 entries vs ~1,000, so 100M rows takes ~5 levels instead of ~4. A level can be an extra disk read for every lookup.
Range scans and ORDER BY are sequential. Leaf-chain traversal reads adjacent pages (good for read-ahead), with no re-descending.
Uniform lookup cost gives predictable latency.
Internal nodes are small, so more of them stay cached.
Order-3 B+ tree: inserting 10, 20, 30, 40, 50, 60

Definition used here: each internal node has ≤ 3 children (≤ 2 keys), and each leaf holds ≤ 2 keys. (Definitions of “order” vary between textbooks, so state yours in an interview.)


Insert 10, 20:             [10 20]

Insert 30 -> leaf would hold 3 keys -> SPLIT, COPY smallest key of right leaf (30) up
                              [30]
                             /    \
                       [10 20] <-> [30]

Insert 40 -> goes to right leaf, fits: [30 40]
Insert 50 -> [30 40 50] overflows -> split into [30] | [40 50], COPY 40 up
                          [30 | 40]            (root now full: 2 keys, 3 children)
                         /    |    \
                  [10 20] <-> [30] <-> [40 50]

Insert 60 -> [40 50 60] overflows -> split [40] | [50 60], copy 50 up
             root would be [30 | 40 | 50] (4 children) -> INTERNAL split:
             middle key 40 is MOVED up (not copied), new root, height grows by 1

                              [40]
                           /        \
                      [30]            [50]
                     /    \          /    \
              [10 20] <-> [30] <-> [40] <-> [50 60]     <-- leaf chain

Rules to state out loud:

Leaf split copies the separator up (the key stays in the leaf because leaves hold the data).
Internal split moves the separator up.
Only a root split increases height, so the tree grows upward and all leaves stay at the same depth. It is always balanced.
Search 50: root (50 ≥ 40 → right) → [50] (50 ≥ 50 → right) → leaf [50 60].
Range 20..50: descend to leaf [10 20], then follow links across [30], [40], [50 60] and stop at the first key > 50.
Deletes: borrow from a sibling if underfull, otherwise merge (the reverse of a split).
3. Clustered vs secondary indexes (InnoDB)
The model
Clustered index = the table. InnoDB stores rows in a B+ tree keyed by the PK, and leaf pages contain the full row.
If there is no PK, InnoDB uses the first UNIQUE NOT NULL index, otherwise a hidden 6-byte row ID.
Secondary index leaves store (indexed columns, PK), not a physical row address. So if a row moves (page split, PK-preserving update), secondary indexes don’t need updating.

Secondary idx(user_id)               Clustered (PK = id)
 leaf: (user_id=42, id=9001) ------->  root -> internal -> leaf: id=9001 | user_id=42 | status | amount | ...
        (user_id=42, id=9077) ------->  (another full root->leaf descent)
Cost of a non-covering lookup (回表)

sql
SELECT amount FROM orders WHERE user_id = 42;   -- idx(user_id) only
Descend the secondary tree: 3 levels (~170K leaf pages; 100M entries × ~25 B ≈ 2.7 GB). Upper levels are cached, so ~1 read.
Entries for user 42 are contiguous in the leaf. Suppose 50 entries, so 50 PKs.
For each PK: a full clustered descent (4 levels, ~1 physical read for a random leaf). 50 random reads.

Total ≈ 1 + 50 random page reads. A covering index needs ≈ 1–2.

Matching rows	Approx. random reads	Cold HDD	NVMe @ 0.1 ms
1	~2	~20 ms	0.2 ms
50	~51	~0.5 s	5 ms
10,000	~10,000	~100 s	~1 s
1,000,000 (1%)	~1M	~3 h worst case	~100 s

That is why the optimizer abandons an index when too many rows match, and a full scan (~7–133 s) wins. Interview folk rule: “above roughly 10–30% of the table, scan.” The physics is harsher on a cold HDD, where break-even is around 0.01% of rows, because random I/O is ~100× slower than sequential per page. In practice caching, SSDs and optimizer cost constants (Postgres random_page_cost default 4, often set to ~1.1 on SSD) move it. Say “it’s a cost-based decision, and the break-even depends on I/O type and cache state.”

Covering index (覆盖索引)

An index is covering for a query if every column the query needs (SELECT, WHERE, ORDER BY) is in the index. Remember secondary indexes silently include the PK.


sql
-- Needs amount, which isn't in idx(user_id): 回表 per row
SELECT amount FROM orders WHERE user_id = 42;

ALTER TABLE orders ADD KEY idx_user_amount (user_id, amount);
-- Now answered from the index alone; EXPLAIN Extra: "Using index"
SELECT id, amount FROM orders WHERE user_id = 42;      -- id comes free (it's the PK)
SELECT COUNT(*) FROM orders WHERE user_id = 42;        -- also covered
SELECT * almost never gets covered, which is one reason to avoid it.
Trade-off: the wider the index, the more space and write cost.
Postgres differences: all indexes point to heap TIDs (no clustered PK by default). The index-only-scan equivalent depends on the visibility map being fresh. INCLUDE (col) adds payload columns to a B-tree without making them part of the key.
Side effects of the InnoDB design
A fat PK (UUID-as-CHAR(36), composite of 3 columns) gets copied into every secondary index entry, bloating all of them.
Lookups by PK are the fastest (one descent).
4. Composite indexes and the leftmost-prefix rule

An index on (a, b, c) is one B+ tree sorted by a, then b within equal a, then c within equal (a, b). It is like a phone book sorted by (last name, first name, city). You can seek by last name, or last+first, but not by first name alone.


sql
KEY idx_abc (a, b, c)
Query	Uses index?	Why
WHERE a=1	✅ seek on a	leftmost column
WHERE a=1 AND b=2	✅ seek on a, b	prefix (a,b)
WHERE a=1 AND b=2 AND c=3	✅ seek on all three	full key
WHERE b=2	❌ no seek	leftmost column missing; equal b’s are scattered across the tree. (Possible full index scan if covering; MySQL 8 may use skip scan, Postgres 18 added B-tree skip scan, both only when a has few distinct values.)
WHERE a=1 AND c=3	⚠️ seek on a only	b is skipped, so c is not sorted within the a range. c is filtered inside that range, evaluated at the index level via ICP (“Using index condition”) before 回表
WHERE c=3	❌	same as b
WHERE b=2 AND a=1	✅ same as (a,b)	WHERE-clause order is irrelevant; the optimizer reorders. Only index column order matters.
The equality-then-range rule

Columns after the first range condition cannot be used for seeking.


sql
WHERE a=1 AND b>5 AND c=3     -- seek on a (eq), range on b; c only filtered (ICP)
-- Better index for this query: (a, c, b)  -> seek a=1,c=3 then range on b

Design rule: equality columns first, then the range column, and then (if they help ORDER BY) the sort column. LIKE 'abc%' and BETWEEN count as ranges. IN (...) acts like several equalities (multiple seeks).

ORDER BY with idx(a,b,c): no filesort when index order = requested order
Query	Sort avoided?
WHERE a=1 ORDER BY b	✅
WHERE a=1 ORDER BY b, c	✅
WHERE a=1 AND b=2 ORDER BY c	✅ (a, b are constants, so c is ordered)
WHERE a=1 ORDER BY b DESC	✅ backward index scan
ORDER BY a, b, c LIMIT 10 (no WHERE)	✅ reads 10 entries and stops
WHERE a=1 ORDER BY c	❌ filesort (b in between is not constant)
WHERE a>5 ORDER BY b	❌ filesort (range on a breaks b ordering)
ORDER BY b	❌
ORDER BY a ASC, b DESC	❌ in MySQL 5.7; ✅ in 8.0 only with a matching (a ASC, b DESC) index
WHERE a IN (1,2) ORDER BY b	❌ typically (each a-value is ordered by b separately, not globally)

Trading-style example: idx(symbol, ts) serves WHERE symbol='AAPL' AND ts BETWEEN x AND y ORDER BY ts entirely from the index, with a sequential leaf walk.

5. When indexes fail or are skipped
Cause	Example (table orders, 100M rows)	Why / fix
Low selectivity	WHERE status = 1 when 95% of rows have status 1	Index matches ~95M rows → 95M 回表 lookups > scan. The optimizer picks a full scan, correctly. Put the column behind a selective one in a composite index, or use a partial index (Postgres).
Leading wildcard	WHERE name LIKE '%son'	B+ tree is ordered by prefix; there is no seek key. LIKE 'son%' is a range and works. Fix: full-text index, trigram (pg_trgm), or store a reversed column.
Function on column	WHERE DATE(created_at) = '2026-01-01'	The index stores created_at, not DATE(created_at). Rewrite: created_at >= '2026-01-01' AND created_at < '2026-01-02'. Or create a functional/expression index (MySQL 8.0.13+, Postgres). Same for WHERE id + 1 = 10 (rewrite id = 9).
Implicit type conversion	phone VARCHAR(20) indexed; WHERE phone = 13800000000 (a number)	MySQL casts the column to a number for every row, so the index is unusable. Quote the literal. The reverse (INT column, string literal) is fine because the constant is converted. Also charset/collation mismatch in joins (utf8 vs utf8mb4).
Small table	200-row lookup table	The whole table is 2–3 pages. Scanning is cheaper than index descent + 回表. The optimizer is right.
OR conditions	WHERE user_id = 5 OR amount > 1000 with an index only on user_id	The amount branch needs a scan, so the whole query does. Fix: index both (MySQL may use index_merge union) or rewrite as UNION. (a=1 OR a=2 on the same column becomes IN, which is fine.)

Bonus: !=, NOT IN (poor selectivity); leading column missing from a composite; stale statistics (ANALYZE TABLE); SELECT * defeating covering.

6. Index costs

Every secondary index is another B+ tree you must maintain on every write.

INSERT into a table with k secondary indexes = 1 clustered insert + k secondary inserts = k+1 tree modifications (random leaf pages), each with redo log entries.
Worst-case page-write amplification: one 200 B row with 5 secondary indexes can dirty 6 different 16 KB pages, ~96 KB, i.e. ~500× the logical row (mitigated by dirty-page batching; the doublewrite buffer writes pages twice).
UPDATE:
A non-indexed column changes the clustered record (in place if it fits, plus an undo log record).
An indexed column: delete-mark the old index entry and insert a new one in each affected index.
Updating the PK moves the row and rewrites all secondary indexes.
DELETE: delete-marks entries in every index; purge is later and space is not returned immediately.
Page splits:
A full leaf receiving an insert splits in half, so you pay 2 page writes and parent update, with latch contention.
Random keys (UUIDv4, hashes) split mid-tree constantly. Steady-state leaf fill ≈ ln 2 ≈ 69%, so ~30% wasted space, a larger working set, and a lower buffer-pool hit rate.
Append-only keys (auto-increment, timestamps) hit the rightmost leaf. InnoDB splits at the insertion point, so old pages stay ~15/16 full.
Fragmentation: deletes and random inserts leave sparse pages. Fix with OPTIMIZE TABLE or ALTER TABLE ... ENGINE=InnoDB (rebuild); Postgres: REINDEX.
Space + memory: each index duplicates its columns plus the PK. More indexes means competition for buffer pool and cache. Redundant indexes ((a) is a prefix of (a,b)) are pure waste.
InnoDB change buffer softens secondary index writes by batching changes to non-unique indexes when pages aren’t in memory. It doesn’t remove the cost.
Why “index everything” loses

Reads speed up, but writes slow down roughly linearly with the index count, the buffer pool thrashes, the optimizer has more plans to evaluate (and may pick a worse one), and most indexes end up unused. Audit with sys.schema_unused_indexes (MySQL) or pg_stat_user_indexes (Postgres). Index for the actual query workload, with the fewest composite indexes that cover it.

7. Beyond B+ trees

Hash indexes. O(1) expected equality lookup, but a hash destroys order, so there are no range scans, no ORDER BY, no prefix matching, no leftmost-prefix tricks. They also suffer from collisions and resize cost (extendible/linear hashing) and have poor locality. They lost for general use because (1) workloads need ranges and ordering, and (2) a B+ tree with cached upper levels is already ~1 physical I/O per lookup, so hashing’s asymptotic edge is tiny. Where hashes still win: in-memory structures (e.g. order_id → order maps in a matching engine), MySQL MEMORY engine, InnoDB’s adaptive hash index (automatically built over hot B+ tree pages), and Postgres hash indexes (WAL-logged since v10; rarely better than B-tree).

LSM trees (write-optimized). Writes go to an in-memory sorted memtable (plus a WAL for durability). When full, it is flushed as an immutable sorted file (SSTable), and background compaction merges files into larger sorted levels. All writes are sequential, so ingest throughput is very high. Reads must check the memtable and several SSTables (mitigated by per-file Bloom filters and indexes). The trade-off is the RUM triangle: LSM trades read amplification and write amplification from compaction (leveled compaction often 10–30×) for fast ingest and good compression. Used in RocksDB, LevelDB, Cassandra, HBase and MyRocks. Heuristic: B+ tree for read-heavy/point-lookup OLTP; LSM for write-heavy, ingest-heavy or log/time-series workloads.

Bitmap indexes (analytics). For a low-cardinality column (status, region, gender), keep one bitmap per distinct value with one bit per row. WHERE region='EU' AND status='active' OR ... becomes bitwise AND/OR over compressed bitmaps (RLE or Roaring), which is very fast for counts and multi-predicate filters in read-mostly data warehouses (Oracle, Druid-style engines). They are bad for OLTP because updating one row can lock/rewrite a whole bitmap segment. Related: columnar storage with zone maps/min-max pruning, inverted indexes (search), R-tree/GiST (spatial).

8. Reading EXPLAIN (MySQL)

sql
EXPLAIN SELECT amount FROM orders
WHERE user_id = 42 AND created_at >= '2026-01-01'
ORDER BY created_at;
-- type=range  key=idx_user_created  key_len=14  rows=120  Extra: Using index condition
type (best → worst): system/const > eq_ref > ref > range > index (full index scan) > ALL (full table scan). ALL on a big table is the red flag.
key / possible_keys / key_len: which index was chosen. key_len shows how many columns of a composite index are actually used. Example: (a INT NOT NULL, b INT NOT NULL) → 4 means only a, 8 means both. A nullable column adds 1 byte.
rows and filtered: the optimizer’s estimated rows examined (rows × filtered% ≈ rows surviving). Big rows vs a tiny result is a sign of a bad index. Use EXPLAIN ANALYZE (MySQL 8.0.18+, Postgres) for actual numbers, and ANALYZE TABLE if estimates are way off (stale stats).
Extra, good signs: Using index (covering, no 回表), Using index condition (ICP: filter pushed into the index).
Extra, bad signs: Using filesort (sort not satisfied by index order; not necessarily on disk, it may be an in-memory sort), Using temporary (temp table for GROUP BY/DISTINCT/UNION), Using join buffer (join column has no usable index).
9. Common misconceptions and follow-ups
Misconceptions
“More indexes = faster.” Reads maybe; writes, memory and the optimizer get worse (see §6).
“Each column in WHERE having its own index = a composite index.” No. MySQL may merge them (index_merge) but it’s usually far worse than one composite index in the right column order.
“The order of conditions in the WHERE clause matters.” No. The optimizer reorders. The column order inside the index matters.
“If an index exists, the optimizer will use it.” The optimizer is cost-based. Low selectivity, tiny tables and bad stats lead to scans.
“A B+ tree is O(log₂ N) deep.” It’s log of base ~1000, so 3–4 levels for 100M rows, with the top levels cached.
“Using filesort means sorting on disk.” It means “a sort not satisfied by index order.” It’s often in memory.
“NULLs aren’t indexed.” They are in MySQL and Postgres (Oracle’s B-tree skips all-NULL entries).
“The PK is just another index.” In InnoDB the PK is the table, and it is embedded in every secondary index.
“Deleting rows shrinks the index.” No. Space is reused but not returned, and fragmentation persists until rebuild.
“A unique index is slower than a normal one.” Barely. Uniqueness is checked during the same descent; the real cost is that it can’t use the change buffer.
Follow-up questions, one-line answers
Does an index speed up UPDATE? Yes for locating rows via WHERE (and locking only those rows); no for the write itself, which gets slower if the updated columns are indexed.
UUID vs auto-increment PK, why do interviewers care? Random UUIDv4 inserts hit random leaves (page splits, ~69% fill, whole index hot in cache), and the 16–36 B key is copied into every secondary index. Auto-increment appends to the right edge. Auto-inc downsides: leaks volume, rightmost-leaf contention, collisions across shards. Compromise: time-ordered IDs (UUIDv7, ULID, Snowflake).
How many rows can a 3-level B+ tree hold? ~1,170² × rows-per-leaf: ~22M at 1 KB rows, ~110M at 200 B rows.
Why not a hash index or a binary tree? Hash: no ranges or ordering. Binary tree: ~27 levels = ~27 I/Os.
Is leftmost prefix about the WHERE order? No, about the index definition; the optimizer reorders predicates.
Does LIKE 'abc%' use an index? Yes, it’s a range scan. '%abc' isn’t.
What’s ICP? Index condition pushdown: the storage engine checks extra conditions on index columns before doing 回表, so fewer clustered lookups.
Why is a secondary index entry the PK rather than a row address? Row movements (splits, rebuilds) don’t require updating every secondary index.
How do you know an index is unused? sys.schema_unused_indexes / pg_stat_user_indexes; drop after observing a full workload cycle.
How do you add an index to a huge table safely? Online DDL (ALGORITHM=INPLACE, gh-ost/pt-osc) or CREATE INDEX CONCURRENTLY (Postgres).
10. Connections: locking and sharding
Index choice and transactions/locking (InnoDB preview)
InnoDB locks index records, not “rows.” A lock is placed on the index entries it scans. Locking via a secondary index also locks the matching clustered-index record.
No usable index → lock a lot. UPDATE orders SET x=1 WHERE amount=10 with no index on amount scans the clustered index, and under REPEATABLE READ locks every record scanned, which is effectively a table lock. A missing index is therefore a concurrency bug, not just a performance bug.
Next-key lock = record lock + gap lock on the gap before the record. Under REPEATABLE READ, range scans (WHERE a BETWEEN 10 AND 20 FOR UPDATE) lock the gaps so no one can insert a phantom row in the range. A unique-index equality hit on an existing row takes only a record lock; a non-unique index or a miss takes gap locks. READ COMMITTED mostly drops gap locks (more concurrency, phantoms allowed).
Deadlocks: two transactions reach the same rows via different index paths (secondary then PK, vs PK then secondary) and acquire locks in opposite orders. Make access paths consistent.
Postgres: MVCC with row locks in tuple headers, no gap locks; SERIALIZABLE (SSI) uses predicate locks on index pages.
Index choice and sharding keys (system design)
A shard key is the cluster-level “leftmost prefix”. Queries that include the shard key route to one shard; others scatter-gather across all shards. Same logic as WHERE b=? on (a,b,c).
Hash sharding: even load, but kills range scans on the key. Range sharding: range scans work, but monotonic keys (timestamp, auto-inc) create a hotspot on the last shard, the cluster-scale version of the rightmost-leaf hotspot.
Secondary indexes in a sharded DB: local indexes (each shard indexes its own rows) mean cheap writes but reads on a non-shard-key column hit all shards. Global indexes (partitioned by the indexed value) mean single-shard reads but writes touch 2+ shards (distributed transaction or async/eventual).
Composite shard keys: e.g. (tenant_id, id) for tenant isolation. Cassandra’s partition key + clustering columns is exactly “hash on (a), sorted on (b, c).” Spanner/CockroachDB keep a range-sharded sorted keyspace, so the PK is the table, the same clustered model as InnoDB.
ID generation: auto-increment doesn’t work across shards (collisions), so use Snowflake/UUIDv7-style IDs that are roughly time-ordered (good B+ tree locality) but globally unique.
Trading-systems angle: (symbol, ts) composite indexes make per-instrument time-range queries sequential leaf walks. For time-series ingest consider append-friendly keys and LSM or partitioned tables. Hot-path lookups (order ID → order) live in in-memory hash maps, not B+ trees.





just now