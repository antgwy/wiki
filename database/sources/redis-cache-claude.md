<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/0bab5fce-f3a5-455b-adfd-d620d0a06af2 -->

Claude responded: Redis and Cache Consistency: Interview Study Notes
Drafting the Lua stock-deduction script for the seckill case

Drafting the Lua stock-deduction script for the seckill case
Redis and Cache Consistency: Interview Study Notes
1. Why cache: the latency ladder
Layer	Typical latency	Throughput scale	What problem it solves	What it costs you
CPU L1/L2 / main RAM	~1 ns / ~100 ns	n/a	(reference points)	n/a
In-process cache (Caffeine, Guava, HashMap)	~10-100 ns	millions/s per core	Zero-network reads for tiny, very hot data	Per-instance copies diverge; bounded by heap/GC; lost on restart
Redis (same AZ)	~0.1-1 ms round trip (server-side op is µs; the rest is network + client)	~100k ops/s per instance, ~1M with pipelining	Shared across app instances; much larger than the heap; protects the DB	Network hop, new failure mode, consistency problem
MySQL indexed read	~0.1-0.5 ms engine time if in buffer pool; ~1-5 ms end to end under load; more if cold	~5-20k simple QPS per node	Source of truth; durable, transactional	Row locks and connection limits; scales vertically
Disk scan / unindexed query	100 ms to seconds (SSD ~100 µs per random 4K read; HDD ~5-10 ms per seek)	tens of QPS	Ad-hoc analytics	Do not serve user traffic with this
Cross-region call	50-150 ms	n/a	n/a	Why CDN and edge caches exist

Ratios to remember: local to Redis is ~1,000-10,000x. Redis to MySQL is ~5-20x. Together a miss can be ~1,000,000x slower than an in-process hit.

Effective latency: T = h·T_cache + (1−h)·(T_cache + T_db). With a 1 ms cache, 5 ms DB and 95% hit ratio, T ≈ 1.2 ms. At 80% hit ratio T ≈ 2 ms. More importantly, DB load goes from 5% to 20% of traffic, a 4x difference. Hit ratio protects the database, not just latency.

Capacity framing: at 50k QPS and 95% hit ratio the DB sees 2.5k QPS. At 80% it sees 10k QPS and falls over.

2. Redis data structures as interview material
Type	One-liner	Canonical use case	Key commands
String	Binary-safe bytes (max 512 MB), also integers	Cache of serialized object, counters, locks, tokens	SET k v EX 60 NX, GET, INCR, INCRBY
Hash	Field→value map under one key	Object with partial updates (user profile, cart)	HSET, HGET, HINCRBY, HGETALL
List	Linked list of quicklist/listpack nodes	Simple queue, recent-N timeline	LPUSH, RPOP, BRPOP, LRANGE, LTRIM
Set	Unordered unique members	Dedup, tags, mutual friends, lottery	SADD, SISMEMBER, SINTER, SPOP, SRANDMEMBER
Sorted Set (ZSet)	Unique members ordered by a double score (skiplist + hash table)	Leaderboard, delayed queue, sliding-window rate limit	ZADD, ZINCRBY, ZREVRANGE ... WITHSCORES, ZRANK, ZRANGEBYSCORE
Bitmap	String treated as a bit array	Daily sign-ins / DAU (1 bit per user)	SETBIT, GETBIT, BITCOUNT, BITOP AND
HyperLogLog	Probabilistic cardinality in a fixed 12 KB, ~0.81% standard error	UV counting	PFADD, PFCOUNT, PFMERGE
Geo	ZSet whose score is a 52-bit geohash	Nearby drivers/stores	GEOADD, GEOSEARCH ... BYRADIUS
Stream	Append-only log with consumer groups	Lightweight reliable queue	XADD, XREADGROUP, XACK

Selection questions an interviewer would ask:

String vs Hash for a user object? String-JSON is simplest and fastest for read-whole/write-whole. Hash is better when you update single fields (HINCRBY user:1 points 5) and don’t want to rewrite the whole blob. Caveat: older Redis has no per-field TTL (added in 7.4), and big hashes become big keys.
Leaderboard, top 100, ties broken by earliest achiever? ZSet. ZINCRBY lb 10 uid, ZREVRANGE lb 0 99 WITHSCORES. For ties, encode score = points × 2^k + (MAX_TS − ts). It must stay under 2^53 because scores are doubles.
DAU for 100M users, and “active 7 days in a row”? Bitmap per day: SETBIT dau:20261129 <uid> 1. 100M bits = 12.5 MB per day. Streak: BITOP AND tmp dau:d1 ... dau:d7, then BITCOUNT tmp.
UV of a page; can you list the visitors? HLL gives the count at 12 KB flat but cannot list or remove members. Use a Set only if you need exact counts or membership, since cost is O(N) memory.
List as a message queue? It works for toy cases, but there is no ack, so a consumer crash loses the message. Use BLMOVE for a reliable-queue pattern, or Streams.
Mutual friends? SINTER friends:A friends:B. SMEMBERS on a huge set blocks the server, so use SSCAN.

Encodings (extra credit): small collections use compact listpack (older: ziplist, intset) and switch to hashtable/skiplist/quicklist past thresholds. This is why many small hashes are more memory-efficient than many strings.

3. Redis internals in brief
3.1 Single-threaded event loop and why it’s still fast
Command execution is single-threaded. One thread, epoll-based I/O multiplexing, handling tens of thousands of connections.
Why that’s fast: (1) data lives in RAM, so ops take ~µs; (2) no locks or context switches on the hot path; (3) purpose-built structures (SDS strings, skiplist, listpack); (4) a simple text protocol (RESP); (5) the bottleneck is usually network I/O, not CPU.
Not purely single-threaded: Redis 4+ has lazy-free background threads (UNLINK, FLUSHALL ASYNC). Persistence uses fork() child processes and a background fsync thread. Redis 6+ can use I/O threads (io-threads) for socket read/write and parsing, but command execution remains single-threaded. This gives atomicity of every command and Lua script for free.
Consequence: one slow command (KEYS *, HGETALL on a million-field hash, big DEL) blocks every client. Use SCAN and UNLINK.
3.2 Persistence: RDB vs AOF
	RDB (snapshot)	AOF (append-only log)
Mechanism	fork() child writes a point-in-time snapshot (copy-on-write)	Logs every write command; appendfsync always / everysec / no
Data loss on crash	Everything since the last snapshot (minutes)	everysec: ~1 s; always: ~0 but slow
Restart speed	Fast (compact binary)	Slower (replay), mitigated by RDB-preamble hybrid (default)
File size	Small	Larger; BGREWRITEAOF compacts it
Cost	fork() can stall for tens to hundreds of ms on very large heaps; COW memory spike under heavy writes	Disk I/O; always caps throughput

Typical answer: pure cache → no persistence or RDB only (the DB is the truth). Redis as primary store (sessions, queues) → AOF everysec + RDB. Replication is asynchronous, so even with AOF, failover can lose acknowledged writes.

3.3 Expiration: lazy + active
Lazy: a key past its TTL is deleted when accessed.
Active: hz (default 10) times per second, sample ~20 keys with TTLs per DB, delete expired ones, and repeat if >25% of the sample was expired, with a CPU time cap per cycle.
Why both: lazy alone leaks memory on never-read keys; active alone can’t scan everything.
Replicas don’t expire keys on their own. The master sends DEL.
Gotcha: many keys with the same TTL cause an active-expiry burst that can add latency spikes, which is another reason to jitter TTLs.
3.4 Memory eviction (maxmemory + maxmemory-policy)
Policy	Evicts from	How
noeviction (default)	nothing	Writes fail with OOM error
allkeys-lru	all keys	Approximate LRU (samples maxmemory-samples, default 5)
allkeys-lfu	all keys	Approximate frequency (better for stable hot sets)
volatile-lru / volatile-lfu / volatile-ttl / volatile-random	only keys with a TTL	Keys without TTL are never evicted
allkeys-random	all keys	Random

Rule: pure cache → allkeys-lru or allkeys-lfu. Redis mixing cache with must-keep data (locks, sessions) → volatile-lru, and make sure cache keys all carry TTLs. If nothing is evictable under volatile-*, it behaves like noeviction and writes start failing.

3.5 Big keys and hot keys

Big key (rule of thumb: String >10 KB, collection >5,000 elements, or hundreds of MB):

Problems: blocking DEL/HGETALL, network saturation, slow replication and migration, memory imbalance across cluster nodes.
Detect: redis-cli --bigkeys, MEMORY USAGE key.
Fix: split (e.g. cart:{uid}:{id % 16}), compress, page with HSCAN/SSCAN, delete with UNLINK, or in chunks.

Hot key (e.g. one flash-sale SKU taking 100k QPS):

Problem: a key lives on exactly one slot/shard, so Cluster doesn’t spread it. One node’s CPU/NIC saturates.
Detect: redis-cli --hotkeys (needs an LFU policy), proxy or client-side stats.
Fix: (1) local in-process cache with a short TTL; (2) replicate the key as key:{0..N-1} and read a random one; (3) read replicas; (4) pre-warm and never let it expire.
4. The three classic failure modes
4.1 Cache penetration (key exists in neither cache nor DB)

t0    attacker/bug requests id=-1, id=999999999, random ids at 10k QPS
t0+   Redis GET -> miss -> MySQL SELECT -> 0 rows -> nothing cached
t0+   every request repeats the full path -> DB at 10k QPS -> saturates

Fixes (layered):

Validate input (id range, format) and authenticate.
Cache the empty result: SET product:999999 "" EX 60. Use a short TTL, and be aware random keys can pollute memory.
Bloom filter in front: preload all valid IDs. BF.EXISTS products 999999 says “definitely not” → reject without touching Redis or DB. No false negatives, small false-positive rate. Sizing: ~9.6 bits/element for 1% FPR with ~7 hashes, so 100M IDs ≈ 120 MB. Standard Bloom filters don’t support deletion (use a Counting Bloom or Cuckoo filter).
Rate-limit / blacklist abusive IPs.
4.2 Cache breakdown / thundering herd (one hot key expires)

12:00:00.000  hot key product:1001 TTL expires (5k QPS on this key)
12:00:00.001  first request misses, starts DB query (~50 ms rebuild)
12:00:00.001-.050  ~250 concurrent requests also miss -> 250 identical DB queries
              -> DB spike, p99 explodes, may cascade

Fix A: Mutex rebuild (consistency-leaning)


v = GET product:1001
if v is nil:
    if SET lock:product:1001 <uuid> NX PX 3000 == OK:   # winner
        v = db.query(); SET product:1001 v EX 1800+jitter
        release lock (Lua compare-and-delete)
    else:
        sleep 50ms; retry GET                           # losers wait, then hit cache

Always double-check the cache after acquiring the lock. In-process equivalents are Go singleflight and Caffeine LoadingCache, which coalesce loads per key per instance.

Fix B: Logical expiry (availability-leaning). Store {data, expireAt} with no physical TTL. On read: if expireAt has passed, try the mutex, and the winner rebuilds asynchronously while everyone (including the winner) returns the stale value now. Users never block, at the cost of brief staleness. This is AP over CP.

Also: pre-warm and proactively refresh known hot keys; don’t expire them at all and update on write.

4.3 Cache avalanche (many keys expire together, or Redis dies)

00:00  batch job loads 1M product keys, all EX 3600
01:00  all expire within the same second -> traffic that was 95% cache hits becomes 100% DB
       (or: Redis primary dies at 01:00 -> same effect)

Fixes:

Jittered TTL: TTL = base + random(0, 10-20% of base).
Multi-level cache: Caffeine (short TTL) → Redis → DB; a Redis outage degrades instead of killing the DB.
High availability: Sentinel or Cluster with replicas; multi-AZ.
Protect the DB: rate limiting, circuit breaker, request coalescing, graceful degradation (serve defaults/stale).
Warm-up before a launch or restart.
	Penetration	Breakdown	Avalanche
Scope	Nonexistent keys	One hot key	Many keys / whole cache
Cause	Misses never cacheable	TTL expiry under high concurrency	Synchronized TTL or cache outage
Core fix	Bloom filter / null cache	Mutex / logical expiry	Jitter / multi-level / HA
5. Cache consistency patterns

Principle: the cache is eventually consistent with the database. The DB is the source of truth, and the engineering goal is to minimize and bound the staleness window, not eliminate it.

5.1 The patterns compared honestly
Pattern	Flow	Pros	Cons	Fits
Cache-Aside (app-managed)	Read: cache → miss → DB → populate. Write: DB, then invalidate cache	Simple; cache failure isn’t fatal; only caches what’s read	Stale window; cold-miss latency; races (below)	Default for most apps
Read-Through	App talks only to the cache layer; it loads from DB on miss	Cleaner app code; load logic centralized (Caffeine LoadingCache)	Needs a cache provider/library that supports it; Redis alone doesn’t load from DB	Libraries, platforms
Write-Through	Write goes to cache, which synchronously writes the DB	Cache and DB consistent after each write; reads are always warm	Write latency = cache + DB; caches data that may never be read	Read-heavy, consistency-sensitive
Write-Behind (write-back)	Write to cache, async batch flush to DB	Fastest writes; coalescing; absorbs bursts	Data loss if cache dies before flush; DB lags; complex ordering/recovery	Counters, likes, view counts, metrics

Cache-Aside vs Read-Through in one line: who loads on a miss. In Cache-Aside the application does; in Read-Through the cache layer does. Both are lazy loading.

5.2 Delete vs update the cache on write

Delete, don’t update. Updating risks out-of-order overwrites:


A: DB price=100        B: DB price=200
B: SET cache 200
A: SET cache 100       <- cache permanently stale at 100, DB is 200

Deleting is idempotent and lazy. It also avoids recomputing derived values on every write that nobody reads.

5.3 Order of operations: the debate

Delete cache, then update DB (worse):


T1 (writer): DEL cache
T2 (reader): GET cache -> miss -> SELECT DB -> old v1
T1 (writer): UPDATE DB -> v2
T2 (reader): SET cache v1        <- stale until TTL

The window is wide: it spans the whole DB write (ms), and readers are very likely to land in it.

Update DB, then delete cache (standard):


T1 (reader): GET cache -> miss -> SELECT DB -> v1   (slow read)
T2 (writer): UPDATE DB v2; DEL cache
T1 (reader): SET cache v1        <- stale until TTL

The race that still remains. It needs a read to start before the write commits, finish after the delete, and happen during a cache miss. Reads are usually faster than writes, so it is rare, but it happens at scale. A second failure mode: the DB update succeeds but DEL fails (network, crash) → stale until TTL.

5.4 Standard mitigations
Delayed double delete: DEL cache → UPDATE DB → wait (read latency + margin, ~0.5-1 s) → DEL cache again (async). Weaknesses: the sleep is a guess, and with read replicas the delay must exceed replication lag or a replica read repopulates stale data.
Binlog subscription (Canal / Debezium / Maxwell → Kafka → consumer deletes the key): decouples invalidation from the write path, retries until success (at-least-once, idempotent DEL), catches all writers (including ad-hoc SQL and other services), and keys the topic by primary key for ordering. It still has the stale-repopulate race, so pair it with a TTL and, if needed, a short delay.
TTL as the backstop: always set a jittered TTL (e.g. 5-30 min) so any missed invalidation self-heals. It bounds staleness; it doesn’t prevent it.
Retry queue for failed deletes (MQ with retries and a dead-letter queue).
Versioned writes / leases: store a version and populate via a Lua compare-and-set (only set if newer). Facebook’s memcache “leases” work similarly: a miss hands out a token, and a DEL invalidates it, so a late SET is rejected.
For must-be-fresh paths: read from the DB (or route the writer’s own reads to the primary for a short window, i.e. read-your-writes).
5.5 The answer interviewers accept

“I use Cache-Aside: read cache, on miss read DB and populate with a jittered TTL; on write, update the DB first, then delete the cache entry (never update it, to avoid out-of-order overwrites). Residual race: a slow reader can repopulate an old value, so I drive invalidation from the binlog (Canal → MQ → retrying delete) rather than from app code, and keep a TTL as the backstop. The cache is eventually consistent, the DB is the source of truth, and anything needing strong consistency bypasses the cache.”

6. Redis in distributed roles
6.1 Distributed lock

SET lock:order:123 <uuid> NX PX 30000        # acquire (atomic: NX + expiry together)
-- release: must be atomic and only by the owner (Lua)
if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end
Never SETNX then EXPIRE as two commands (crash in between = a lock that never expires). Never DEL blindly (you may delete someone else’s lock).
Renewal: Redisson’s watchdog extends the lock (default 30 s lease, renewed every ~10 s).
Failure caveats (the interview point):
TTL expires while the holder is paused (GC, slow I/O). Two holders, and a mutual-exclusion violation.
Failover: replication is async. The primary grants the lock, dies before replicating, a replica is promoted, and a second client gets the same lock.
Redlock (majority of 5 independent masters) narrows this but is contested (Kleppmann vs antirez) because it depends on bounded clock drift and pauses.
Fencing tokens: a monotonically increasing token checked by the protected resource is the real safety mechanism; Redis locks don’t provide one.
Rule: a Redis lock is fine for efficiency (avoid duplicate work). For correctness use a DB constraint/optimistic lock, or a consensus system (ZooKeeper/etcd) plus fencing.
6.2 Rate limiting
Fixed window: INCR rl:u1:<minute> + EXPIRE. Simple, but allows up to 2x the limit across a window boundary.
Sliding window with ZSet (do it atomically in Lua):

lua
-- KEYS[1]=rl:user1  ARGV: now_ms, window_ms, limit, unique_member
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1]-ARGV[2])
if redis.call('ZCARD', KEYS[1]) < tonumber(ARGV[3]) then
  redis.call('ZADD', KEYS[1], ARGV[1], ARGV[4])
  redis.call('PEXPIRE', KEYS[1], ARGV[2])
  return 1
end
return 0

Accurate, but memory is O(requests in window). Token bucket in Lua is the O(1) alternative.

6.3 Session store

SET session:<sid> <json> EX 1800 (or a Hash). Sliding expiry by EXPIRE on each access; logout = DEL; “kick user” is easy. This makes app servers stateless. Persistence (AOF everysec) matters if losing sessions is unacceptable.

6.4 Message queue: List/Pub-Sub vs Streams
	List (LPUSH/BRPOP)	Pub/Sub	Streams
Persistence	Yes (with AOF/RDB)	No (fire-and-forget)	Yes
Ack / redelivery	No (consumer crash = lost msg; BLMOVE helps)	No	Yes: XACK, XPENDING, XAUTOCLAIM
Consumer groups	No	No	Yes
Replay	No	No	Yes (by ID)

XADD orders * uid 42 sku 1001
XGROUP CREATE orders g1 $ MKSTREAM
XREADGROUP GROUP g1 c1 COUNT 10 BLOCK 2000 STREAMS orders >
XACK orders g1 <id>

Streams are fine for lightweight pipelines. They are RAM-bound and lack Kafka’s partitioned scale and retention, so use Kafka/RocketMQ for heavy or critical messaging.

7. When NOT to cache
Case	Example	Why
Strong-consistency money path	Debiting an account: check balance → deduct	A stale cached balance causes overdraft. Use SELECT ... FOR UPDATE / transaction in the DB. (Caching the displayed balance is fine.)
Tiny datasets	A 50-row config/country table	DB buffer pool already serves it from RAM in sub-ms; Redis adds a hop and a failure mode. Load in-process at startup.
Write-heavy, low-reuse data	GPS pings written every second, audit log rows	Each write invalidates; hit ratio ≈ 0; you pay cache overhead for no benefit.

Rule of thumb: cache when read:write is ≳10:1, the hot set fits memory, and a few seconds of staleness is acceptable. If you can’t state the staleness SLA, don’t cache yet.

8. Worked scenario: product page at 50k QPS

Browser -> CDN (static assets, optional cached HTML for anonymous users)
        -> App server local cache (Caffeine, ~10k entries, TTL 5-10 s)
        -> Redis Cluster (TTL 30 min + jitter, mutex or logical expiry on hot SKUs)
        -> MySQL (primary + replicas)

Read path numbers:

Local hit ~100 ns. Assume 70% of requests stop here.
Redis ~0.5 ms: the remaining 30% = 15k QPS to Redis. Assume 99% hit.
MySQL ~3 ms: 1% of 15k = ~150 QPS. Comfortable, and the mutex makes sure a hot-key expiry doesn’t turn into hundreds of simultaneous queries.
Per-instance local TTL of 10 s with 20 app instances means a hot key costs Redis only ~2 reads/s.

Price update timeline:


t=0       Ops: UPDATE product SET price=89.00 WHERE id=1001; COMMIT (MySQL primary)
t≈10-50ms Canal (acting as a MySQL replica via binlog) reads the row change
t≈50-100ms -> Kafka topic (keyed by product id, so ordering is preserved)
t≈100ms   Consumer: DEL product:1001 in Redis (idempotent, retried until success)
t≈100-200ms Broadcast (Pub/Sub or Kafka) -> every app instance evicts its local entry
          CDN: purge the page/API path if cached (or keep price out of CDN-cached content)
next read Local miss -> Redis miss -> mutex -> read MySQL (primary, or replica after lag) -> SET with TTL
Typical staleness: sub-second to a couple of seconds. Worst case is bounded by the local TTL (~10 s) if a broadcast is lost, and by the Redis TTL (~30 min) if a delete is lost.
Replica lag trap: if the rebuild reads a lagging replica, it can re-cache the old price. Mitigate with a short delayed second delete, reading the primary for recently invalidated keys, or a versioned set.
Checkout is a money path: it re-reads price from the DB inside the order transaction. The cached price is display only.
9. Common misconceptions and follow-ups
Misconceptions
“Redis is single-threaded.” Command execution is. I/O threads (6.0+), lazy-free threads, background fsync and fork children exist.
“Redis is fast just because it’s in RAM.” Also: efficient structures, no lock contention, epoll event loop, simple protocol. Memcached is in RAM too.
“Delete-cache-then-update-DB is safer.” It has the wider race window. Update DB, then delete cache.
“Update the cache on write for freshness.” Concurrent writers can overwrite out of order, leaving stale data until TTL.
“A TTL solves consistency.” It only bounds staleness.
“Bloom filter ‘yes’ means it exists.” A “no” is certain and a “yes” is probabilistic; standard filters can’t delete.
“A Redis lock (even Redlock) is always safe.” Pauses, failover and clock assumptions break it; use fencing tokens for correctness.
“Redis Cluster fixes hot keys.” A key lives in one slot, so it doesn’t.
“AOF means Redis is as durable as MySQL.” everysec can lose ~1 s, and async replication can lose acknowledged writes on failover.
“MULTI/EXEC is a DB transaction.” Isolated and queued, but there is no rollback on runtime errors.
Follow-up questions, one-line answers
Is Redis single-threaded? Command execution yes; networking I/O optionally multi-threaded, plus background threads and fork for persistence.
Cache-Aside vs Read-Through? In Cache-Aside the app loads from the DB on a miss; in Read-Through the cache layer does.
How do you keep cache and DB consistent? Update DB then delete cache, binlog-driven invalidation with retries, TTL backstop, strong-consistency paths read the DB.
Why delete rather than update the cache? It avoids out-of-order overwrites and wasted writes for keys that are never read.
RDB vs AOF? RDB: compact, fast restart, loses minutes. AOF: ≤~1 s loss with everysec, bigger and slower to replay. Hybrid is the default.
How does Redis expire keys? Lazy on access plus periodic active sampling; replicas wait for the master’s DEL.
allkeys-lru vs volatile-lru? The first evicts any key (pure cache); the second only keys with TTLs (mixed workloads), and acts like noeviction if none have TTLs.
Why a skiplist for ZSet? Simple, O(log N), cheap range queries and rank, easier than a balanced tree to implement and reason about.
Cluster basics? 16,384 hash slots, CRC16(key) mod 16384; hash tags {...} colocate keys; clients follow MOVED/ASK; multi-key ops need same-slot keys.
Sentinel vs Cluster? Sentinel: HA for one primary (failover), no sharding. Cluster: sharding plus failover.
Pipelining vs transactions? Pipelining batches round trips (no atomicity); MULTI/EXEC queues commands atomically (no rollback); Lua gives atomic conditional logic.
KEYS * vs SCAN? KEYS is O(N) and blocks the server; SCAN is cursor-based and incremental (may return duplicates).
DEL vs UNLINK? UNLINK frees memory in a background thread, so it’s non-blocking on big keys.
What if Redis goes down? Fail open to the DB with rate limiting and circuit breakers, serve local cache or degraded content, then warm up gradually on recovery.
10. Connections
10.1 System design: seckill / flash-sale inventory (Redis + Lua)

The DB can’t absorb 100k QPS of stock decrements on a hot row (row-lock contention caps you at hundreds to low thousands TPS). Pre-load stock into Redis, decrement atomically, and queue orders for async DB processing.


lua
-- KEYS[1]={1001}:stock  KEYS[2]={1001}:bought  ARGV[1]=uid     ({1001} hash tag => same slot)
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then return 2 end   -- already bought
local s = tonumber(redis.call('GET', KEYS[1]))
if s == nil or s <= 0 then return 0 end                               -- sold out
redis.call('DECR', KEYS[1])
redis.call('SADD', KEYS[2], ARGV[1])
return 1                                                              -- success

Flow: return 1 → send order message to MQ → worker creates the order → DB guard UPDATE stock SET n=n-1 WHERE id=1001 AND n>0 as the final line of defense. Handle failures with idempotent order IDs, an INCR rollback, and periodic Redis↔DB reconciliation. Lua is atomic because the single-threaded executor runs it uninterrupted.

10.2 Locks

Everything in §6.1 applies: SET NX PX + Lua release, watchdog renewal, and the pause/failover caveats. Compare with the alternatives: DB optimistic lock (version column), pessimistic SELECT ... FOR UPDATE, and ZooKeeper/etcd with fencing. Choose by whether the lock protects efficiency or correctness.

10.3 Databases: binlog-driven invalidation
MySQL binlog_format=ROW records row changes. Canal masquerades as a replica via the dump protocol, and Debezium/Maxwell work similarly.
Partition the Kafka topic by primary key to preserve per-row ordering. Make the consumer idempotent (DEL is), retry on failure, and monitor lag.
Know the trade-off: it is more robust than app-level invalidation, but adds infrastructure and still has a (smaller) stale-repopulate window, hence the TTL.
Related facts: the InnoDB buffer pool (commonly 60-75% of RAM) is itself a cache, and the MySQL query cache was removed in 8.0 because invalidating it on every table write didn’t scale. That’s the same consistency problem in miniature.
Numbers and one-liners to memorize
Local ~100 ns · Redis ~0.5 ms · MySQL ~3 ms · scan 100 ms+
Redis ~100k ops/s per instance · 16,384 slots · HLL 12 KB / 0.81% · 1% Bloom ≈ 9.6 bits/element
Everysec AOF ≈ ≤1 s loss · Redisson watchdog 30 s / renew 10 s
Update DB → delete cache → binlog retry → TTL backstop. Cache is eventually consistent; DB is the truth.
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