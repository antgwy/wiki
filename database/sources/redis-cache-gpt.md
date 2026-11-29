<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c1da6-1af4-83e9-a9db-de71a39045cb -->

Redis 与缓存一致性（Redis and Cache Consistency）

Redis 是数据库面试与系统设计面试中非常重要的交叉知识点。面试官通常不只是考察 Redis 命令，而是考察你能否理解缓存背后的性能收益、并发控制、数据一致性和分布式系统故障。

整个知识体系可以归纳为三个核心问题：

性能问题：如何减少数据库访问次数，提高系统吞吐量？

并发问题：如何处理热点数据、高并发请求和缓存失效？

一致性问题：如何保证缓存与数据库中的数据不会长期不一致？

1. 为什么需要缓存？
1.1 直觉理解

假设你在图书馆查阅资料：

本地缓存：资料已经放在自己桌上，伸手即可拿到。

Redis：资料在公共书架上，需要走几步获取，但所有人都能共享。

MySQL：需要通过图书馆索引查找并取出书籍。

磁盘全表扫描：没有索引，需要逐个书架寻找资料。

缓存的本质是利用空间换时间，将高频访问的数据保存在访问成本更低的存储介质中。

1.2 延迟阶梯（Latency Ladder）
典型访问延迟（对数尺度，越短越快）

CPU L1 Cache

1 ns

主内存 RAM

100 ns

进程内缓存

100 ns – 1 μs

Redis（同机房）

0.1 – 1 ms

MySQL 索引查询

1 – 10 ms

大型磁盘扫描

100 ms – 1 s+

数量级示意，并非固定性能基准；实际延迟取决于网络、硬件、数据大小、查询复杂度和系统负载。

存储层

	

主要解决的问题

	

局限性




CPU Cache

	

CPU 与内存的速度差异

	

容量极小




进程内缓存

	

消除网络访问

	

多实例一致性困难




Redis

	

跨进程共享缓存、降低数据库压力

	

网络开销、内存成本




MySQL

	

持久化、事务、关系查询

	

查询和并发控制成本




磁盘存储

	

大容量持久化

	

随机访问相对较慢

假设系统每秒有 50,000 次查询，Redis 缓存命中率达到 99%，则数据库只需要承担：

𝑄
𝑃
𝑆
𝐷
𝐵
=
50000
×
(
1
−
99
%
)
=
500
QPS
DB
	​

=50000×(1−99%)=500

数据库的读请求压力减少至原来的 1/100。

1.3 缓存的核心指标

指标

	

含义




Hit Rate

	

缓存命中率




Miss Rate

	

缓存未命中率




TTL

	

数据存活时间




Eviction Rate

	

内存淘汰速率




P99 Latency

	

99% 请求能够在该时间内完成




Memory Usage

	

缓存内存使用量




Staleness

	

缓存数据相对于真实数据的滞后程度

交易系统尤其需要关注 P99、P999 尾部延迟，而不是仅关注平均响应时间。

2. Redis 数据结构及经典应用场景

Redis 与普通 Key-Value 缓存的区别在于，Value 不仅可以是字符串，还可以是具有特定操作语义的数据结构。

2.1 数据结构速查表

数据结构

	

特点

	

经典应用

	

常用命令




String

	

字符串、二进制、整数

	

对象缓存、计数器

	

GET、SET、INCR




Hash

	

字段与值的映射

	

用户信息、商品属性

	

HSET、HGET




List

	

有序、允许重复

	

简单消息队列

	

LPUSH、BRPOP




Set

	

无序、元素唯一

	

共同好友、去重

	

SADD、SINTER




Sorted Set（ZSet）

	

唯一元素，按 score 排序

	

排行榜

	

ZADD、ZRANGE




Bitmap

	

按 bit 存储状态

	

每日签到

	

SETBIT、BITCOUNT




HyperLogLog

	

近似基数统计

	

独立访客 UV

	

PFADD、PFCOUNT




Geo

	

地理空间索引

	

附近商家

	

GEOADD、GEOSEARCH




Stream

	

带 ID 的消息流

	

异步消息消费

	

XADD、XREADGROUP

Redis 的数据类型选择应该根据访问模式、时间复杂度、内存成本及精确性要求决定。
Docs
+1

2.2 String：对象缓存与原子计数器
redis
SET product:1001 '{"name":"iPhone","price":5999}' EX 300
GET product:1001
TTL product:1001
EXPIRE product:1001 600

INCR page:views
INCRBY page:views 10

常见用途包括商品详情缓存、访问次数统计、分布式锁、限流和验证码。

面试追问：100 个线程同时执行 INCR，是否会发生丢失更新？

不会。单条 INCR 命令是原子操作。但如果拆成 GET → 加 1 → SET，则会产生并发竞争。

2.3 Hash：结构化对象存储
redis
HSET user:1001 name Alice age 25 city Shanghai
HGET user:1001 name
HINCRBY user:1001 age 1
HGETALL user:1001

与 String 存储完整 JSON 相比，Hash 可以直接读写单个字段，避免序列化和传输整个对象。

面试追问：缓存用户信息应该使用 String 还是 Hash？

如果主要整体读取，使用 String + JSON；如果经常单独修改、读取某个字段，Hash 通常更合适。

2.4 List：简单队列
redis
LPUSH tasks job1
LPUSH tasks job2
LPUSH tasks job3

BRPOP tasks 0

通过左侧插入、右侧弹出实现 FIFO 队列。

面试追问：为什么不直接使用 List 实现可靠消息队列？

因为普通 POP 操作会直接移除消息，消费者取出消息后崩溃可能导致消息丢失。需要额外的处理中队列与确认机制，或者直接使用 Streams。

2.5 Set：共同好友与去重
redis
SADD friends:A u1 u2 u3
SADD friends:B u2 u3 u4

SINTER friends:A friends:B

结果：

Plain text
u2
u3

面试追问：如何判断某个用户是否已经领取优惠券？

使用 Set 存储已领取用户 ID，通过 SADD 的返回值判断是否首次插入。但如果涉及实际优惠券资产，数据库仍应具有唯一约束。

2.6 Sorted Set：排行榜

ZSet 的每个 member 都关联一个 score，Redis 按 score 维护排序。

redis
ZADD leaderboard 100 Alice
ZADD leaderboard 250 Bob
ZADD leaderboard 180 Charlie
ZADD leaderboard 300 David

ZRANGE leaderboard 0 2 REV WITHSCORES

排行榜 Top 3

Score ↓
1

David

300

2

Bob

250

3

Charlie

180

redis
ZINCRBY leaderboard 200 Alice
ZREVRANK leaderboard Alice
ZSCORE leaderboard Alice

常见复杂度：

操作

	

时间复杂度




ZADD 单元素

	

O(log N)




ZSCORE

	

O(1)




ZRANK

	

O(log N)




ZRANGE

	

O(log N + M)

其中 M 是返回的元素数量。

面试追问：有 100 万名用户，需要实时获取积分最高的 10 名用户，应该使用什么结构？

使用 ZSet。它维护排序关系，不需要每次查询都对 100 万条数据重新排序。

底层经典实现是跳表（Skip List）与哈希表，小型 ZSet 可以采用紧凑编码以节约内存。

2.7 Bitmap：用户签到

假设每一位代表一天，1 表示已签到，0 表示未签到。

用户 1001 的七天签到记录
Day 1
1
Day 2
1
Day 3
0
Day 4
1
Day 5
0
Day 6
1
Day 7
1

签到次数：5 / 7

redis
SETBIT sign:1001:week1 0 1
SETBIT sign:1001:week1 1 1
SETBIT sign:1001:week1 3 1
SETBIT sign:1001:week1 5 1
SETBIT sign:1001:week1 6 1

GETBIT sign:1001:week1 2
BITCOUNT sign:1001:week1

100 万个连续状态只需要：

1000000
8
=
125000
 Bytes
8
1000000
	​

=125000 Bytes

即约 122 KiB，不包含 Redis 对象等额外开销。

面试追问：如果用户 ID 非常稀疏，例如最大 ID 达到 10 亿，还适合 Bitmap 吗？

不一定。Bitmap 的空间消耗取决于最大 bit offset，而不是实际元素数量。稀疏 ID 可以考虑重新映射或者使用 Set。

2.8 HyperLogLog：UV 统计

UV（Unique Visitors）表示独立访客数量。

redis
PFADD uv:today user1 user2 user3
PFADD uv:today user1 user4

PFCOUNT uv:today

Redis HyperLogLog 的主要特点：

每个 HLL 最多使用约 12 KB 的数据结构空间。

标准误差约为 0.81%。

支持多个统计集合的合并。

不能查询某个具体用户是否存在。

Docs
+1

面试追问：统计一天内 1 亿独立访客，使用 Set 还是 HLL？

如果允许近似结果，使用 HLL；如果需要精确人数或者查询指定用户是否访问过，则使用 Set 或其他精确去重方案。

2.9 Geo：附近的人
redis
GEOADD shops 121.4737 31.2304 shop1
GEOADD shops 121.4800 31.2350 shop2

GEOSEARCH shops

实际完整查询：

redis
GEOSEARCH shops FROMLONLAT 121.4737 31.2304 BYRADIUS 5 KM ASC WITHDIST

面试追问：如何实现附近 5 公里内的餐厅查询？

使用 Redis Geo 进行地理位置范围查询；复杂多边形、空间关系和地理分析则更适合专业空间数据库，例如 PostGIS。

3. Redis 底层原理
3.1 Redis 是单线程的吗？

准确来说：

Redis 核心命令执行主要采用单线程串行模型，但 Redis 整个进程并不是只有一个线程。

Client A
Client B
Client C

I/O Multiplexing

epoll / kqueue · 网络事件处理

主线程 Event Loop

GET

SET

INCR

ZADD

命令串行执行

内存数据结构

辅助线程 / 后台进程

异步释放内存

AOF fsync

RDB / AOF 重写

Redis 快的原因主要有：

内存操作：避免大多数磁盘随机 I/O。

高效数据结构：大量操作是 O(1) 或 O(log N)。

I/O 多路复用：单个事件循环可以管理大量网络连接。

串行命令执行：减少共享数据上的锁竞争和线程切换。

Pipeline：多个命令批量发送，减少网络往返次数。

Redis 4.0 已经引入部分后台线程；Redis 6.0 起支持多线程网络 I/O，但普通核心命令的执行仍主要是串行的。
Redis
+1

典型单实例在合适硬件、简单命令和充分并发下可以达到每秒数万至十几万次操作，但实际性能必须根据请求大小、网络、持久化策略和 P99 延迟进行压测。

3.2 Pipeline 为什么能提升性能？

假设一次网络往返 RTT 为 0.2 ms，忽略命令执行耗时：

Plain text
普通模式：

Client ── GET A ──> Redis
Client <── A ────── Redis
Client ── GET B ──> Redis
Client <── B ────── Redis

Pipeline：

Client ── GET A ──> Redis
       ── GET B ──>
       ── GET C ──>
Client <── A,B,C ── Redis

串行发送 100 条命令，网络等待约为 20 ms；使用一次 Pipeline，理想情况下网络往返部分可以减少至约 0.2 ms，另外仍有命令执行和数据传输开销。

注意：Pipeline 是网络优化手段，不保证整批命令的原子性。

3.3 持久化：RDB vs AOF

Redis 虽然主要在内存中存储数据，但也支持持久化。

RDB：快照

定期保存某一时刻的数据状态

AOF：追加日志

记录改变数据状态的写操作

比较项

	

RDB

	

AOF




原理

	

时间点快照

	

写操作日志




文件大小

	

通常较小

	

通常较大




恢复速度

	

通常较快

	

取决于文件大小和格式




数据丢失

	

最近一次快照后的修改

	

取决于 fsync 策略




主要开销

	

fork、写盘、COW

	

日志追加、fsync、重写




典型用途

	

备份、快速恢复

	

提高数据耐久性

相关配置：

conf
# RDB：满足时间与写入数量条件时生成快照
save 900 1
save 300 10

# AOF
appendonly yes
appendfsync everysec

AOF 的三种 fsync 策略：

策略

	

含义




always

	

每次写操作同步日志，开销较高




everysec

	

通常每秒同步一次，性能与耐久性折中




no

	

由操作系统决定何时同步

everysec 在典型崩溃场景下可能损失约一秒的数据，但不能将一秒理解为所有故障条件下的绝对保证。
Docs

面试追问：AOF 文件越来越大怎么办？

使用 AOF Rewrite，根据当前数据状态生成更紧凑的持久化表示，而不是永久保存所有历史操作。

例如对同一计数器执行一万次 INCR，重写后只需要保留能够恢复最终计数值的数据。

与数据库 WAL 的联系： AOF 和 WAL 都利用日志进行故障恢复，但不能简单画等号。MySQL redo log 涉及数据页持久化顺序、事务提交和崩溃恢复协议；Redis AOF 主要记录数据状态变化。

3.4 Redis 如何删除过期 Key？

Redis 主要结合两种策略。

惰性删除（Lazy Expiration）：访问 Key 时检查是否过期，过期则删除并返回未命中。

主动过期（Active Expiration）：后台周期性地检查一部分设置了 TTL 的 Key，并清理已过期数据。

redis
SET session:123 "user1001" EX 1800
TTL session:123
EXPIRE session:123 3600
PERSIST session:123

过期时间到了，并不意味着 Redis 一定在该毫秒立即完成物理删除，但客户端正常访问时不会再得到这个已过期 Key。
Docs

3.5 内存淘汰策略（Eviction）

过期删除和内存淘汰是两个不同概念：

Expiration：Key 超过自身 TTL。

Eviction：Redis 达到内存限制，需要移除数据。

conf
maxmemory 4gb
maxmemory-policy allkeys-lru

经典面试考察的八种淘汰策略：

策略

	

淘汰范围

	

选择规则




noeviction

	

不主动淘汰

	

拒绝需要增加内存的操作




allkeys-lru

	

所有 Key

	

最近最少使用




allkeys-lfu

	

所有 Key

	

最不经常使用




allkeys-random

	

所有 Key

	

随机




volatile-lru

	

设置 TTL 的 Key

	

最近最少使用




volatile-lfu

	

设置 TTL 的 Key

	

最不经常使用




volatile-random

	

设置 TTL 的 Key

	

随机




volatile-ttl

	

设置 TTL 的 Key

	

优先剩余 TTL 较短的 Key

Redis 的 LRU/LFU 是近似实现，而不是维护严格的全局 LRU/LFU 顺序。若采用 volatile 系列策略但没有可淘汰的带 TTL 的 Key，其行为类似 noeviction。
Docs
+1

LRU 和 LFU 的区别：

假设 A 在过去一小时被访问 10,000 次，但最近一分钟没有访问；B 只被访问过一次，就在刚才。

LRU 更倾向淘汰 A，LFU 更倾向淘汰 B。

对于具有长期访问热点的商品缓存，LFU 通常值得考虑。对于访问热点经常变化的系统，LRU 可能更合适。

3.6 Big Key 与 Hot Key

对比

	

Big Key（大 Key）

	

Hot Key（热点 Key）




本质

	

单个 Value 过大

	

单个 Key 访问频率过高




示例

	

100 MB JSON

	

每秒访问 5 万次的商品




CPU 影响

	

大对象处理阻塞

	

单分片 CPU 饱和




网络影响

	

单次传输数据量大

	

大量重复网络请求




解决方案

	

拆分、分页、异步删除

	

本地缓存、读副本、请求合并

大 Key 示例：100 MB 的 Value 通过 1 Gbps 网卡传输，仅理论网络传输时间就约为 0.8 秒，还不包括其他开销。

热点 Key 示例：Redis Cluster 有 10 个分片，但某个商品的全部请求都落到同一个 Key 上。增加分片不一定能够解决问题，因为单个 Key 仍然归属于一个 hash slot。

常用诊断命令：

Bash
redis-cli --bigkeys
redis-cli --memkeys
redis-cli --hotkeys
redis
MEMORY USAGE product:1001
SLOWLOG GET 10
INFO stats
INFO memory
SCAN 0 MATCH product:* COUNT 100
UNLINK product:large

--hotkeys 依赖 LFU 相关统计；UNLINK 将主要内存释放工作异步化。生产环境应避免随意执行 KEYS *、大规模 HGETALL 等可能长时间占用主线程的操作。

4. 缓存三大经典问题

这三个问题经常被放在一起考察，但根因完全不同。

缓存穿透（Penetration）

请求的数据根本不存在，缓存和数据库都未命中。

缓存击穿（Breakdown）

一个热点 Key 失效，大量并发请求同时回源。

缓存雪崩（Avalanche）

大量 Key 同时失效，或者整个缓存服务不可用。

4.1 缓存穿透（Cache Penetration）

用户请求一个数据库中不存在的商品，例如 product:99999999。

Plain text
t0  请求商品 99999999
t1  Redis 查询：不存在
t2  MySQL 查询：不存在
t3  返回空结果

t4  再次请求商品 99999999
t5  Redis 查询：仍然不存在
t6  MySQL 再次查询：不存在

重复 N 次，每次都访问数据库。
方案一：缓存空值（Negative Caching）
redis
SET product:99999999 "__NULL__" EX 60

应用程序需要区分：

Plain text
Redis nil       → 缓存未命中，需要查询数据库
Redis "__NULL__" → 已确认不存在，直接返回
Redis JSON      → 正常缓存命中

缺点是恶意用户可以不断生成不同的无效 ID，制造大量空值 Key。此外，如果商品后来被创建，需要主动清除对应空值缓存。

方案二：布隆过滤器（Bloom Filter）

在查询 Redis 和数据库前，先判断 Key 是否可能存在。

请求 product:123

Bloom Filter

0

1

0

1

1

0

0

1

0

1

1

0

直接返回不存在

继续查询 Redis / DB

Bloom Filter 的特点：

判断不存在：在数据正确维护的前提下，一定不存在。

判断存在：可能存在，也可能是假阳性。

普通 Bloom Filter 不支持直接删除单个元素。

假设要存储 1,000 万个合法商品 ID，允许 1% 的假阳性率。

所需空间近似为：

𝑚
=
−
𝑛
ln
⁡
𝑝
(
ln
⁡
2
)
2
m=−
(ln2)
2
nlnp
	​


约为 9,585 万 bit，即 11.43 MiB，最优哈希函数数量约为 7。

支持 Bloom Filter 的 Redis 部署可以使用：

redis
BF.RESERVE product:bloom 0.01 10000000
BF.ADD product:bloom 1001
BF.EXISTS product:bloom 1001

工程注意点： 新增商品时必须同步维护 Bloom Filter，否则合法商品可能被业务层错误拒绝。还应配合参数校验、用户限流和防滥用机制。

4.2 缓存击穿（Cache Breakdown / Thundering Herd）

假设某个爆款商品每秒收到 50,000 次请求，数据库查询并重建缓存需要 20 ms。

缓存过期后的 20 ms 内，理论上可能有约 1,000 个并发请求同时访问数据库。

没有防击穿机制
使用互斥重建后
方案一：互斥锁重建（Mutex Rebuild）

缓存未命中时，只允许一个请求访问数据库并重建缓存。

redis
SET lock:product:1001 request_uuid NX PX 3000

伪代码：

Python
Run
def get_product(product_id):
    key = f"product:{product_id}"


    value = redis.get(key)
    if value is not None:
        return decode(value)


    token = uuid()
    lock_key = f"lock:{key}"


    if redis.set(lock_key, token, nx=True, px=3000):
        try:
            # Double-check，防止重复重建
            value = redis.get(key)
            if value is not None:
                return decode(value)


            value = db.query(product_id)
            redis.set(key, encode(value), ex=300)
            return value
        finally:
            unlock_if_owner(lock_key, token)


    return retry_with_backoff_and_deadline(key)

注意等待线程必须设置重试上限和超时时间，不能无限递归或者无限等待。锁超时后也可能出现重复重建，需要根据业务处理旧结果覆盖问题。

方案二：逻辑过期（Logical Expiration）

不依赖 Redis 的物理 TTL 来立即删除热点数据，而是在 Value 中记录逻辑过期时间。

JSON
{
  "data": {
    "product_id": 1001,
    "price": 5999
  },
  "expire_at": 1796000000
}

当逻辑时间过期：

Plain text
请求 A：
发现数据过期 → 获取重建锁 → 异步刷新

请求 B：
发现数据过期 → 获取锁失败 → 返回旧数据

请求 C：
发现数据过期 → 获取锁失败 → 返回旧数据

刷新完成：
后续请求读取新数据

这也是 stale-while-revalidate 思路。

比较项

	

互斥重建

	

逻辑过期




是否等待

	

是

	

通常不等待




是否返回过期数据

	

通常不返回

	

可能返回




请求延迟

	

重建期间较高

	

较稳定




数据新鲜度

	

相对更好

	

较弱




适合场景

	

普通详情数据

	

高并发热点展示

逻辑过期通常还需要较长的物理 TTL、最大允许陈旧时间和刷新失败处理，不能让旧数据永久存在。

4.3 缓存雪崩（Cache Avalanche）

假设每天 00:00 批量加载 100 万条商品数据，并统一设置 TTL 为 24 小时。

Plain text
Day 1 00:00  100 万个 Key 写入 Redis
             所有 TTL = 86400 秒

Day 2 00:00  大量 Key 同时过期

Day 2 00:01  大量请求直接访问 MySQL
             数据库连接池耗尽

Day 2 00:02  查询超时、重试增加
             故障向上游传播
方案一：随机化 TTL（TTL Jitter）
Python
Run
ttl = 3600 + random.randint(0, 600)
redis.set(key, value, ex=ttl)

固定 TTL 与随机 TTL 的过期分布

示意：60 万个同一时刻写入的 Key
上下图纵轴独立缩放。随机 TTL 将集中失效摊到较长时间窗口。
方案二：多级缓存
Plain text
Browser Cache
      ↓
CDN Cache
      ↓
Local Cache（Caffeine）
      ↓
Redis Cluster
      ↓
MySQL

即使 Redis 短暂不可用，CDN 和本地缓存也能拦截部分请求。

如果是 Redis 整体宕机导致雪崩，随机 TTL 就没有作用，需要依赖高可用部署、限流、熔断、降级、请求合并、数据库回源并发限制和缓存预热。

4.4 三大问题总结

问题

	

根本原因

	

标准解决方案




穿透

	

请求的数据不存在

	

Bloom Filter、缓存空值




击穿

	

单个热点 Key 失效

	

Mutex、Singleflight、逻辑过期




雪崩

	

大量 Key 失效或缓存故障

	

随机 TTL、多级缓存、限流降级

记忆口诀：穿透是没有，击穿是一个，雪崩是一片。

5. 缓存一致性（Cache Consistency）

这是 Redis 面试中最重要的部分。

首先明确一个工程原则：

在经典 Cache-Aside 架构中，数据库是数据的唯一权威来源（Source of Truth），缓存是可以丢弃和重建的派生数据。通常追求最终一致性，而不是缓存与数据库时刻强一致。

5.1 三种经典缓存模式

Cache-Aside（旁路缓存）

应用程序自己管理缓存查询、回源、填充和失效。

Write-Through（同步写穿）

通过缓存抽象层同步写入后端，成功确认依赖后端写入。

Write-Behind（异步回写）

先接收缓存写入，再异步或批量写入数据库。

比较项

	

Cache-Aside

	

Write-Through

	

Write-Behind




管理者

	

应用程序

	

缓存抽象层

	

缓存抽象层




写入方式

	

写 DB、失效缓存

	

同步更新后端

	

异步更新后端




写入延迟

	

中等

	

相对较高

	

相对较低




数据一致性

	

最终一致

	

通常更及时，但并非天然强一致

	

存在异步延迟




数据丢失风险

	

较低

	

依赖后端提交

	

未落库写入存在风险




典型场景

	

商品、用户信息

	

频繁读写的托管缓存

	

可合并的计数、统计

Redis 本身不会自动把一个普通 SET 操作同步到 MySQL。Write-Through 和 Write-Behind 需要应用、框架或专门的数据同步层实现。

5.2 Cache-Aside 读取流程
Python
Run
def get_user(user_id):
    key = f"user:{user_id}"


    value = redis.get(key)


    if value is not None:
        return deserialize(value)


    value = mysql.query(user_id)


    redis.set(key, serialize(value), ex=300)


    return value
Plain text
Application
    |
    | GET user:1001
    v
  Redis
    |
    +-- Hit  --> 直接返回
    |
    +-- Miss --> MySQL SELECT
                     |
                     v
                 SET Redis
                     |
                     v
                  返回结果

这是互联网业务中最常见的缓存模式之一。
Docs
+1

5.3 更新数据为什么不直接更新缓存？

假设初始商品价格为 100 元，两个线程并发修改：

时间

	

线程 A

	

线程 B

	

DB

	

Redis




t0

	

—

	

—

	

100

	

100




t1

	

更新 DB = 120

	

—

	

120

	

100




t2

	

暂停

	

更新 DB = 150

	

150

	

100




t3

	

—

	

更新缓存 = 150

	

150

	

150




t4

	

更新缓存 = 120

	

—

	

150

	

120

最终 DB 为 150，Redis 为 120。

问题在于数据库写入顺序与缓存写入顺序可能不同。

此外，有些缓存需要进行复杂查询、关联和计算，如果每次数据库修改都重新计算缓存，会增加不必要的开销。

因此经典 Cache-Aside 更倾向于删除缓存，让后续读取重新构建。

5.4 先删除缓存，再更新数据库

这种方案存在非常典型的竞争问题。

时间

	

写线程 W

	

读线程 R

	

DB

	

Redis




t0

	

—

	

—

	

100

	

100




t1

	

DEL cache

	

—

	

100

	

空




t2

	

—

	

GET cache → Miss

	

100

	

空




t3

	

—

	

SELECT DB → 100

	

100

	

空




t4

	

—

	

SET cache = 100

	

100

	

100




t5

	

UPDATE DB = 120

	

—

	

120

	

100

结果：缓存中重新写入了旧数据，之后数据库更新完成，但没有进一步的缓存失效操作。

如果 TTL 为一小时，这份旧数据可能继续存在很长时间。

5.5 先更新数据库，再删除缓存（推荐默认方案）
SQL
BEGIN;

UPDATE products
SET price = 120
WHERE id = 1001;

COMMIT;

只有数据库事务成功提交后，才执行：

redis
DEL product:1001

标准流程：

Plain text
1. 更新 MySQL
2. 提交事务
3. 删除 Redis 缓存
4. 后续请求缓存未命中
5. 查询 MySQL 最新数据
6. 重建缓存

这样可以显著缩小不一致窗口，但不能彻底消除并发问题。

5.6 先更新数据库再删除缓存，仍然可能不一致吗？

可能。这是面试中最值得深入理解的竞争条件。

假设缓存恰好已经失效，读线程查到了旧数据，但在写入缓存前被暂停。

缓存一致性竞争模拟器
先删缓存，再更新 DB
先更新 DB，再删缓存
更新 DB、删除、延迟再删
MySQL
¥100
Redis
MISS

t0 / t5

缓存未命中
写线程 W
	初始：缓存已失效

读线程 R
	—
上一步
重置
下一步
时间
	
写线程
	
读线程



t0

	

初始：缓存已失效

	

—




t1

	

—

	

GET cache → Miss




t2

	

—

	

SELECT DB → 100




t3

	

UPDATE DB = 120，COMMIT

	

暂时挂起




t4

	

DEL cache

	

—




t5

	

—

	

恢复执行，SET cache = 100

这个问题被称为 stale cache fill（旧值回填）或 stale resurrection（旧数据复活）。

它通常需要旧读请求恰好跨越数据库更新和缓存删除，但网络延迟、线程调度、GC 暂停、数据库读副本延迟等因素都会使这种情况发生。

因此，不能回答“先更新数据库再删除缓存，就一定能够保证一致性”。

5.7 延迟双删（Delayed Double Delete）

经典方案：

Plain text
第一次删除缓存
      ↓
更新数据库并提交
      ↓
延迟一段时间
      ↓
第二次删除缓存

也可以采用更常用的 DB-first 变体：

Plain text
更新数据库并提交
      ↓
第一次删除缓存
      ↓
异步延迟
      ↓
第二次删除缓存

伪代码：

Python
Run
def update_product(product_id, new_price):
    db.update_and_commit(product_id, new_price)


    redis.delete(f"product:{product_id}")


    delayed_queue.publish(
        key=f"product:{product_id}",
        delay_ms=500
    )

假设旧读请求通常能在 100 ms 内完成，第二次删除可以设置为 500 ms，覆盖大部分旧值回填窗口。

但延迟双删存在三个缺点：

延迟时间难以准确选择。

第二次删除可能失败或丢失。

如果旧请求在第二次删除后才恢复，仍可能回填旧数据。

所以延迟双删是降低概率的工程补偿方案，不是严格的一致性协议。生产环境应使用可靠的延迟任务，而不是直接在 HTTP 请求线程中执行 sleep(500)。

5.8 如果数据库更新成功，但删除 Redis 失败怎么办？

这是另一个独立的失败场景。

Plain text
t0  DB = 100，Redis = 100
t1  UPDATE DB = 120
t2  COMMIT 成功
t3  Redis 网络异常
t4  DEL cache 失败
t5  后续请求仍然读取旧值 100

最简单的补偿方案是重试删除缓存。

但如果应用恰好在数据库提交之后、发送重试任务之前崩溃，失效事件仍然可能丢失。

更可靠的方案包括 Transactional Outbox 和 CDC。

5.9 Binlog 订阅与 Canal

CDC（Change Data Capture）通过捕获数据库已经提交的数据变化，驱动其他系统同步。

Application

UPDATE product SET price = 120

MySQL

事务提交 · Binlog

Canal / Debezium

订阅数据库变更事件

Kafka / Message Queue

持久化 · 重试 · 消费进度

Cache Invalidation Worker

DEL product:1001

Redis

旧缓存失效，后续按需重建

优势是应用不再是唯一负责删除缓存的组件，即使数据库事务提交后应用立即崩溃，CDC 仍有机会根据已经持久化的变更记录完成缓存失效。

需要处理的问题包括：

消息重复投递：删除缓存通常具有幂等性。

事件乱序：删除一般比直接更新缓存更容易处理。

消费延迟：需要监控 CDC lag。

消费失败：重试、死信队列和告警。

旧读请求回填：CDC 删除不能天然消除 stale fill 竞争。

Transactional Outbox 则是在更新业务数据的同一个数据库事务中插入一条事件记录，再由异步任务可靠地发送事件。

两种方式都可以解决业务数据库写入与消息发送之间的双写问题，但仍然需要考虑重复消费及缓存并发竞争。

5.10 TTL 是最后一道防线
redis
SET product:1001 '{"price":120}' EX 300

即使显式缓存删除和异步通知都失败了，TTL 仍然可以让旧缓存最终过期。

不过 TTL 只限制单次缓存条目的存活时间。如果系统持续从落后的数据库副本读取旧值并重新填充缓存，就可能延长整体不一致时间。

5.11 更严格的一致性：版本号与条件写入

如果业务要求更严格，可以为数据库记录加入单调递增的版本号。

SQL
UPDATE products
SET price = 120,
    version = version + 1
WHERE id = 1001;

缓存内容：

JSON
{
  "price": 120,
  "version": 42
}

如果一个旧读请求尝试写入 version 41，而缓存当前版本为 42，则拒绝写入。

需要注意：如果删除缓存时把版本号也一起删除，旧请求仍可能成功写入。因此更完整的设计需要保留独立的版本水位（high-water mark）或失效标记，并使用 Lua 原子地检查版本及执行写入。

这能进一步抑制旧数据回填，但涉及跨系统的版本传播和故障恢复，不能简单宣称它已经实现端到端线性一致性。

5.12 面试官真正接受的一致性答案

建议按照以下层次回答：

层次

	

回答




基础方案

	

Cache-Aside，先更新 DB 并提交，再删除缓存




并发问题

	

仍存在旧读请求回填旧值的竞争




删除失败

	

重试、可靠消息、Transactional Outbox




工业级解耦

	

订阅 Binlog，通过 CDC 驱动失效




兜底机制

	

合理 TTL、监控、数据校验




更严格要求

	

版本控制、读主库、条件写入




强一致业务

	

不依赖普通缓存决定关键业务状态

缓存一致性不是消除所有时刻的差异，而是根据业务需求控制差异出现的概率、持续时间和影响范围。
Redis
+1

6. Redis 在分布式系统中的应用
6.1 分布式锁（Distributed Lock）

单机程序可以通过 Mutex、ReentrantLock 等锁实现互斥，但多个应用实例运行在不同机器上时，进程内锁无法跨机器协调。

Server A

获取成功

Server B

获取失败

Server C

获取失败

Redis Lock

lock:order:1001 = UUID_A

TTL = 3000 ms

正确加锁：

redis
SET lock:order:1001 UUID_A NX PX 3000

参数含义：

参数

	

含义




NX

	

仅当 Key 不存在时设置




PX

	

设置毫秒级过期时间




UUID_A

	

当前锁持有者的唯一身份

不应该拆成两条命令：

redis
SETNX lock:order:1001 UUID_A
PEXPIRE lock:order:1001 3000

因为执行第一条命令后应用崩溃，锁可能没有过期时间。

正确释放锁

不能直接调用 DEL lock:order:1001，必须检查锁是否属于自己，并且检查与删除必须原子执行。

Lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
分布式锁失效场景

即使正确使用 SET NX PX 和 Lua，也不能保证所有故障条件下都严格互斥。

Plain text
t = 0s   A 获取锁，租约 3 秒
t = 1s   A 发生长时间 GC 暂停
t = 3s   A 的锁过期
t = 4s   B 获取锁，开始修改资源
t = 5s   A 恢复运行，继续修改资源

此时 A 和 B 都可能执行临界区操作。

UUID 可以防止 A 错误删除 B 的锁，但不能防止 A 在租约过期后继续修改业务资源。

另外，Redis 主从异步复制也可能产生以下情况：

Plain text
A 在 Redis Master 上获取锁
            ↓
锁尚未复制给 Replica
            ↓
Master 宕机
            ↓
Replica 晋升为新的 Master
            ↓
B 也成功获取同一把锁

这是 Redis 分布式锁的重要安全边界。
Docs
+1

Fencing Token（栅栏令牌）

为每次获得锁的客户端分配单调递增的令牌：

Plain text
A 获取锁 → Token 41
A 暂停

B 获取锁 → Token 42
B 写入资源 → 接受 42

A 恢复
A 尝试写入 → 拒绝 41

下游资源必须原子检查并拒绝比已接受版本更旧的 Token。

例如通过数据库条件更新：

SQL
UPDATE resource
SET value = 'new_value',
    fencing_token = 42
WHERE id = 1001
  AND fencing_token < 42;

Token 的生成也必须具备所要求的单调性和故障安全性。仅在存在异步故障转移的 Redis 上调用 INCR，未必能满足严格要求。

对于资金交易、关键状态机等 correctness-critical 场景，优先考虑数据库事务、唯一约束、条件更新，或者具有共识机制的协调服务。

6.2 限流（Rate Limiting）

常见限流算法：

算法

	

Redis 实现

	

特点




固定窗口

	

String + INCR

	

简单，存在窗口边界突发




滑动窗口日志

	

ZSet

	

精确，内存开销较高




滑动窗口计数

	

多窗口计数器

	

近似，空间开销低




令牌桶

	

Hash + Lua

	

允许一定程度突发流量




漏桶

	

计数与时间状态

	

更平滑地控制流量

ZSet 滑动窗口限流

要求：每个用户最近 10 秒最多允许 5 个请求。

每个请求以毫秒时间戳作为 score，以唯一请求 ID 作为 member。

核心步骤是删除过期记录、统计剩余请求数量、判断是否允许、插入当前请求。

这些操作必须原子执行，否则多个请求可能同时看到尚未达到限额，然后一起进入系统。

滑动窗口限流演示
历史请求记录固定，移动时间轴查看当前窗口内的请求数。
当前时间

12 秒

10 秒内请求上限

5 次

窗口内已有请求
7 / 5
新请求判定
REJECT

Lua 实现：

Lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local request_id = ARGV[4]

-- 删除窗口之外的请求
redis.call("ZREMRANGEBYSCORE", key, "-inf", now - window)

-- 检查当前请求数量
local count = redis.call("ZCARD", key)

if count >= limit then
    return 0
end

-- 记录当前请求
redis.call("ZADD", key, now, request_id)
redis.call("PEXPIRE", key, window)

return 1

调用：

redis
EVALSHA <script_sha> 1 rate:user:1001 1796000000000 10000 5 req_001

生产环境应采用可信且一致的时间来源、唯一请求 ID，并考虑 Redis 故障时选择 fail-open 还是 fail-closed。

滑动窗口日志的空间复杂度与窗口内保存的请求数有关，因此极高流量场景可能更适合令牌桶或近似滑动窗口计数。
Docs
+2

6.3 Session Store

如果应用有多个实例，将 Session 存在每个实例自己的内存中，会出现用户登录后切换实例导致 Session 丢失的问题。

redis
SET session:abc123 '{"user_id":1001}' EX 1800

所有服务器通过共享 Redis 查询 Session，应用实例可以更容易实现无状态化。

需要额外考虑 Session ID 的不可预测性、权限撤销、Redis 高可用性、淘汰策略和敏感数据保护。

6.4 消息队列：List vs Pub/Sub vs Streams

特性

	

List

	

Pub/Sub

	

Streams




消息保留

	

弹出前保留

	

不保留历史消息

	

支持保留和裁剪




离线消费者

	

可以后续取出未弹出消息

	

无法收到离线消息

	

支持后续读取




ACK

	

需要自行实现

	

不支持

	

支持




消费者组

	

不原生支持

	

不支持

	

支持




消息重放

	

不方便

	

不支持

	

支持




使用场景

	

简单任务队列

	

实时广播

	

可靠性要求更高的异步任务

Streams 示例：

redis
XADD orders * order_id 1001 status created
XADD orders * order_id 1002 status created

XGROUP CREATE orders workers 0 MKSTREAM

XREADGROUP GROUP workers worker1 COUNT 10 BLOCK 5000 STREAMS orders >

处理成功后：

redis
XACK orders workers 1796000000000-0

实际 ACK 时需要使用真实返回的消息 ID。

消费者处理失败时，可以通过 XPENDING 检查待确认消息，并通过 XAUTOCLAIM 等机制转移超时任务。

Streams 通常支持构建至少一次（At-least-once）消费语义，因此业务消费者仍然应该具有幂等性。它也不意味着消息已经获得了与数据库事务相同的持久化保证。

7. 什么情况下不应该使用缓存？

不是所有数据库查询都值得引入 Redis。

场景

	

例子

	

原因

	

更合适的方案




强一致资金路径

	

下单前检查可用资金

	

陈旧余额可能导致超额交易

	

数据库事务、权威风险状态




数据量小

	

20 条国家配置记录

	

Redis 网络成本可能高于本地读取

	

进程内不可变配置




写多读少

	

持续写入的交易审计日志

	

命中率低、失效频繁

	

直接持久化、批量写入




一次性查询

	

高度随机的历史搜索

	

几乎没有访问复用

	

数据库索引、查询优化




实时性极高

	

精确库存扣减、订单状态迁移

	

错误状态会影响业务正确性

	

原子状态更新、事务

交易公司面试需要特别理解的例子

假设账户实际可用资金为 10,000 美元。

Plain text
Redis 缓存余额：$10,000
数据库实际余额：$2,000

用户发起：$8,000 的买入订单

如果仅根据 Redis 缓存判断可用资金，就可能错误地接受这笔订单。

正确做法是由权威账户或风控系统原子完成资金检查与预留。

SQL
UPDATE accounts
SET available_balance = available_balance - 8000,
    reserved_balance = reserved_balance + 8000
WHERE account_id = 1001
  AND available_balance >= 8000;

检查受影响行数，结合事务和订单幂等键完成业务操作。

这不代表交易系统不能使用内存状态。低延迟交易系统经常将内存作为实时权威状态，但需要严格的单写者、事件日志、复制和故障恢复设计。这与普通 Redis Cache-Aside 完全不同。

8. 系统设计实战：50,000 QPS 商品详情页
8.1 需求与容量假设

假设电商商品详情服务具有以下特点：

指标

	

假设值




商品数量

	

100 万




峰值读请求

	

50,000 QPS




商品更新请求

	

100 QPS




单个缓存对象

	

2 KB




CDN 命中率

	

60%




本地缓存命中率

	

50%




Redis 命中率

	

99%




MySQL 查询延迟

	

5 ms

这里的命中率是每一层收到请求后的条件命中率，而不是相对于全部用户请求的比例。

8.2 多级缓存架构与容量计算
多级缓存容量计算器
入口 QPS

50,000

Client / Load Balancer
50,000 QPS

L0 · CDN Cache

进入请求

50,000 QPS

缓存命中率

60%

命中 30,000
回源 20,000

L1 · Application Local Cache

进入请求

20,000 QPS

缓存命中率

50%

命中 10,000
回源 10,000

L2 · Redis Cluster

进入请求

10,000 QPS

缓存命中率

99%

命中 9,900
回源 100
MySQL Primary / Read Replica
100 QPS

总读请求拦截率：99.80%

Redis 完全失效时的数据库读流量（未限流）

10,000 QPS

恢复示例参数

默认参数下：

𝑄
𝑃
𝑆
𝐴
𝑃
𝑃
=
50000
×
0.4
=
20000
QPS
APP
	​

=50000×0.4=20000
𝑄
𝑃
𝑆
𝑅
𝑒
𝑑
𝑖
𝑠
=
20000
×
0.5
=
10000
QPS
Redis
	​

=20000×0.5=10000
𝑄
𝑃
𝑆
𝑀
𝑦
𝑆
𝑄
𝐿
=
10000
×
0.01
=
100
QPS
MySQL
	​

=10000×0.01=100

最终，50,000 QPS 被减少为 100 次数据库读请求，数据库读负载下降了 99.8%。

加上假设中的 100 QPS 写请求，数据库大约承担 100 次读请求和 100 次写请求每秒，尚未计入缓存重建、后台任务等额外负载。

8.3 Redis 内存及网络估算

假设全部 100 万商品都进入 Redis：

𝑀
𝑒
𝑚
𝑜
𝑟
𝑦
=
1000000
×
2
 KB
≈
2
 GB
Memory=1000000×2 KB≈2 GB

考虑 Key、对象元数据、内存分配器、碎片等因素，可以初步预留 2.5–4 GB 的主节点内存，再通过压测和真实数据验证。

如果部署一份完整副本，数据相关内存需求还需要相应增加。

Redis 读取流量：

10000
×
99
%
×
2
 KB
≈
19.8
 MB/s
10000×99%×2 KB≈19.8 MB/s

约为 158 Mbps 的响应数据带宽，不包括协议开销、请求、复制等额外网络流量。

8.4 一次读取请求的完整流程
Plain text
1. Client 请求 GET /products/1001

2. CDN 检查可缓存的公共商品信息
   Hit  → 直接返回
   Miss → 请求应用服务器

3. Application 检查 Caffeine 本地缓存
   Hit  → 直接返回
   Miss → 查询 Redis

4. Redis GET product:1001
   Hit  → 回填本地缓存并返回
   Miss → Singleflight / Mutex

5. 仅允许有限的请求访问 MySQL
   SELECT * FROM products WHERE id = 1001

6. 将查询结果写入 Redis
   TTL = 300s + random jitter

7. 回填本地缓存
   TTL = 2~5s

8. 返回商品数据

不同缓存层应该有不同的 TTL 和失效策略。CDN 缓存只能用于适合共享的公共响应，个性化折扣、用户权限、实时库存等字段需要单独处理。

8.5 商品价格从 100 元修改为 120 元

假设商品当前状态：

Plain text
MySQL      : price = 100, version = 41
Redis      : price = 100, version = 41
Local Cache: price = 100, version = 41
CDN        : price = 100, version = 41

更新后的示例时间线：

示例事件时序，时间仅用于说明，不代表实际 SLA。

t = 0 ms：更新商品

管理员提交价格 120 元。

t = 5 ms：MySQL 事务提交

price = 120，version = 42；生成 Binlog。

t = 6 ms：删除 Redis 缓存

DEL product:1001。

t = 20 ms：CDC 读取变更事件

向缓存失效消费者投递 version 42。

t = 25 ms：清除应用本地缓存

通知相关应用实例，并对 CDN 发起失效操作。

t = 30 ms：新的应用缓存请求

未命中 Redis，查询 MySQL，获得 price = 120。

t = 35 ms：重建缓存

写入 Redis 和本地缓存，携带 version 42。

CDN 失效传播完成

后续公共详情请求读取新价格。

多级缓存最大的新增问题是：删除 Redis 并不等于删除所有缓存。

本地缓存可能通过 Redis Client Tracking、消息广播、短 TTL 等方式失效；CDN 则需要单独的 purge 或版本化策略。Redis 本身的失效通知机制也需要考虑断线和重新同步。
Docs
+1

结算时的最终价格必须由权威定价与订单服务重新确认，而不能直接相信商品详情页的缓存价格。

8.6 如果 Redis 故障怎么办？

默认容量估算中，Redis 需要拦截 10,000 QPS 中约 9,900 QPS。

一旦 Redis 全部不可用，数据库读请求可能瞬间从 100 QPS 上升到 10,000 QPS，即原来的 100 倍。

因此系统应该设置：

保护措施

	

目的




Redis 请求超时

	

防止线程长时间阻塞




熔断器

	

Redis 持续异常时避免无效调用




数据库回源限流

	

防止连接池与数据库被压垮




Singleflight

	

合并相同商品的查询请求




Stale Cache

	

允许非关键页面短暂返回旧数据




Redis 高可用

	

缩短缓存服务不可用时间




缓存预热

	

避免恢复时所有请求同时回源

缓存不是越多越好，也不是可用性越高越好。真正的设计目标是在缓存故障时，系统仍然能以受控方式运行。

9. 常见误区与高频面试追问
9.1 十个常见误区

错误理解

	

正确理解




Redis 所有操作都只有一个线程

	

核心命令执行主要串行，但网络 I/O 和后台任务可以并行




Redis 所有命令都是 O(1)

	

ZSet、集合运算、范围查询等具有不同复杂度




Redis 单线程就没有并发问题

	

多条命令、多个客户端以及跨系统操作仍会产生竞争




Redis 持久化后绝不丢数据

	

耐久性取决于 fsync、复制和具体故障




设置 TTL 后 Key 会立即被物理删除

	

使用惰性与主动过期结合




Redis Cluster 可以解决所有热点

	

单个热点 Key 仍可能集中在一个分片




先更新 DB 再删除缓存可以保证强一致

	

仍存在旧值回填和删除失败




延迟双删可以彻底解决缓存一致性

	

只能缓解特定时序的竞争




Redis 分布式锁绝对安全

	

租约过期、异步复制等可能破坏互斥




Lua 脚本等于数据库事务

	

Lua 防止其他命令在执行中插入，但不提供数据库式自动回滚和完整 ACID

9.2 高频面试问题速答

面试问题

	

一句话回答




为什么 Redis 比 MySQL 快？

	

主要进行内存操作，数据结构简单，避免大部分磁盘 I/O 和复杂事务查询成本。




Redis 是单线程的吗？

	

核心命令主要单线程执行，但网络 I/O 和后台任务可以使用多线程或后台进程。




Redis 为什么使用 I/O 多路复用？

	

用较少线程处理大量连接的就绪事件，减少阻塞和线程调度开销。




Cache-Aside 与 Read-Through 有什么区别？

	

Cache-Aside 由应用主动回源；Read-Through 由缓存抽象层在未命中时自动加载数据。




为什么删除缓存而不是更新缓存？

	

删除可避免并发写入顺序不一致以及不必要的缓存重建。




为什么先更新 DB 再删除缓存？

	

相比先删缓存，可以减少数据库仍为旧值期间被重新回填的风险。




删除缓存失败怎么办？

	

可靠重试、Outbox 或 Binlog CDC，并用 TTL 兜底。




Bloom Filter 会误判吗？

	

可能出现假阳性，但正确维护的普通 Bloom Filter 不会产生假阴性。




Pipeline 和 Lua 的区别？

	

Pipeline 优化网络往返；Lua 保证脚本执行期间其他命令不会插入。




Redis MULTI/EXEC 支持回滚吗？

	

不支持传统数据库式的执行错误自动回滚。




WATCH 的作用是什么？

	

实现乐观并发控制，监视 Key 发生变化时使事务执行失败。




Redis Cluster 如何分片？

	

根据 Key 计算 CRC16，并映射到 16,384 个 hash slot。




Redis Sentinel 和 Cluster 有什么区别？

	

Sentinel 主要提供主从监控和故障转移；Cluster 额外提供数据分片。




Redis 主从复制是同步的吗？

	

默认是异步复制，故障转移可能丢失尚未复制的写操作。




如何安全释放 Redis 锁？

	

使用唯一持有者标识，并通过 Lua 原子比较后删除。




锁过期但业务尚未完成怎么办？

	

可以续约，但关键资源仍需 fencing token 或权威事务保护。




Redis 可以实现 Exactly-once 消费吗？

	

单靠 Redis 消费确认不能保证端到端 Exactly-once，仍需业务幂等及事务协调。




缓存命中率越高越好吗？

	

不一定，还要考虑陈旧程度、内存成本、尾部延迟和业务正确性。

10. 与系统设计、锁和数据库的知识连接
10.1 秒杀系统：Redis + Lua 原子扣减库存

假设商品只有 100 件库存，却有 100,000 个并发购买请求。

如果使用传统的读后写方式：

Python
Run
stock = redis.get("stock:1001")


if stock > 0:
    redis.decr("stock:1001")

就会出现典型的 Check-Then-Act Race。

Plain text
库存 = 1

线程 A：读取库存 = 1
线程 B：读取库存 = 1

线程 A：DECR → 0
线程 B：DECR → -1

结果：超卖

使用 Lua 将检查和扣减合并为原子操作：

Lua
local stock = tonumber(redis.call("GET", KEYS[1]))

if not stock or stock <= 0 then
    return 0
end

redis.call("DECR", KEYS[1])

return 1

系统架构：

100,000 个购买请求

API Gateway

限流、防刷、参数校验

Redis + Lua

原子库存预扣减、请求去重

快速返回

售罄 / 重复购买
Message Queue
Order Service

MySQL

最终库存校验、订单事务

数据库最终库存校验：

SQL
UPDATE inventory
SET stock = stock - 1
WHERE product_id = 1001
  AND stock > 0;

真实秒杀系统还需要：

用户订单幂等键或唯一约束。

Redis 预扣减成功但消息发送失败的恢复机制。

订单超时未支付后的库存释放。

库存补偿、对账及异常修复。

防止 Redis 故障转移后预扣减状态丢失。

因此 Redis + Lua 可以在单个 Redis 主节点上保证检查和扣减原子执行，但不能单独保证整个分布式业务永不超卖。

10.2 与数据库锁的连接

锁类型

	

解决的问题

	

主要风险




Java Mutex / ReentrantLock

	

单进程线程竞争

	

死锁、锁竞争




MySQL 行锁

	

数据库事务并发冲突

	

死锁、事务等待




Redis Lock

	

跨应用实例协调

	

租约过期、故障转移




ZooKeeper / etcd Lock

	

基于共识服务协调

	

网络延迟、会话失效

核心区别在于锁保护的资源范围，以及故障发生时能否继续维护正确性。

Redis 锁不应该被简单视为 MySQL 行锁的替代品。数据库锁直接参与事务生命周期，而 Redis 锁通常是应用层租约。

10.3 与数据库日志的连接

MySQL Binlog、Redo Log 与 Redis AOF 容易被混淆。

日志

	

主要作用




MySQL Redo Log

	

InnoDB 崩溃恢复与耐久性




MySQL Undo Log

	

事务回滚与 MVCC 历史版本




MySQL Binlog

	

复制、CDC、时间点恢复




Redis AOF

	

Redis 写操作持久化与恢复




Redis RDB

	

Redis 时间点快照

缓存一致性通常订阅的是 MySQL Binlog，而不是直接读取 InnoDB Redo Log 或 Undo Log。

10.4 知识关系图

在个人技术 Wiki 中，这一篇很适合作为数据库与 System Design 之间的桥梁页面，与索引、事务隔离、MVCC、数据库锁、WAL 崩溃恢复以及电影院订票系统设计建立交叉链接。

11. Redis 生产环境监控指标

工业项目中，缓存系统是否健康不能只看 CPU 和内存。

指标

	

监控目的




keyspace_hits / misses

	

缓存命中率




instantaneous_ops_per_sec

	

实时吞吐量




used_memory / maxmemory

	

内存使用水位




mem_fragmentation_ratio

	

内存碎片情况




evicted_keys

	

内存淘汰数量




expired_keys

	

过期 Key 数量




connected_clients

	

客户端连接数




blocked_clients

	

阻塞命令等待情况




P95 / P99 / P999 Latency

	

尾部延迟




Replication Lag

	

主从复制延迟




CDC Consumer Lag

	

缓存失效事件延迟




DB Fallback QPS

	

缓存回源压力




Cache Rebuild Time

	

缓存重建耗时




Lock Wait Time

	

锁竞争情况




Stale Read Rate

	

数据不一致情况

常见诊断命令：

redis
INFO stats
INFO memory
INFO replication
INFO persistence

SLOWLOG GET 20
LATENCY LATEST
LATENCY DOCTOR

计算某一监控时间段的缓存命中率：

𝐻
𝑖
𝑡
𝑅
𝑎
𝑡
𝑒
=
Δ
ℎ
𝑖
𝑡
𝑠
Δ
ℎ
𝑖
𝑡
𝑠
+
Δ
𝑚
𝑖
𝑠
𝑠
𝑒
𝑠
HitRate=
Δhits+Δmisses
Δhits
	​


应该关注计数器在时间窗口内的增量，而不是只看 Redis 启动以来的累计命中率。

Redis 延迟问题经常来自慢命令、过期清理、内存淘汰、持久化任务、fork 和系统资源压力。
Docs

12. 面试前一分钟速记

知识点

	

必须记住




Redis 快的原因

	

内存、高效结构、I/O 多路复用、串行命令




String

	

缓存、计数器、锁




Hash

	

对象字段




List

	

简单队列




Set

	

去重、交集




ZSet

	

排行榜、滑动窗口




Bitmap

	

签到、布尔状态




HLL

	

近似 UV 统计




RDB

	

快照




AOF

	

写操作日志




过期策略

	

惰性删除 + 主动过期




淘汰策略

	

LRU、LFU、TTL、Random




缓存穿透

	

Bloom Filter + 空值缓存




缓存击穿

	

Mutex + 逻辑过期




缓存雪崩

	

随机 TTL + 多级缓存 + 降级




缓存一致性

	

DB-first + DEL + CDC + TTL




分布式锁

	

SET NX PX + UUID + Lua




锁的正确性

	

Fencing Token、权威状态校验




消息队列

	

Streams + ACK + 幂等




秒杀系统

	

Redis + Lua + MQ + DB 最终校验

核心面试题：如何保证 Redis 和 MySQL 的数据一致性？

一段适合在面试中直接回答的完整表述：

首先，我会明确业务是否真的需要强一致性。对于普通读多写少的业务，我采用 Cache-Aside 模式，以 MySQL 作为唯一权威数据源。读取时先查询 Redis，未命中再查询数据库并重建缓存；更新时先提交数据库事务，再删除缓存，而不是直接更新缓存，以避免并发写入乱序。

但这个方案仍存在旧值回填和缓存删除失败的问题。我会通过可靠消息、Transactional Outbox 或订阅 MySQL Binlog 实现缓存失效补偿，通过合理 TTL 兜底。对于更严格的数据新鲜度要求，可以增加版本号、条件写入和失效水位机制。

如果业务涉及账户余额、订单状态或者精确库存等关键数据，则不能仅依赖最终一致的缓存，而应由权威事务系统执行原子校验和状态更新。

13. 推荐参考资料

资料

	

阅读重点




Redis Data Types

	

数据结构与适用场景




Redis Persistence

	

RDB、AOF、fsync、重写




Redis Key Eviction

	

LRU、LFU、内存管理




Redis Cache-Aside

	

缓存模式与防击穿




Distributed Locks with Redis

	

分布式锁及故障边界




Redis Streams

	

消费者组与消息确认




Redis Rate Limiter

	

限流算法与实现




Canal GitHub

	

MySQL Binlog 订阅

本文的延迟、QPS、容量和故障时间线均采用明确的示例假设，而非特定 Redis 集群的实测结果。面试时应强调数量级估算和设计推导，生产部署时则需要通过压测验证。

最终需要建立的认知：Redis 解决的是数据访问效率问题，但引入缓存也意味着引入数据副本；只要存在多个数据副本，就必须面对一致性、并发竞争和故障恢复问题。这才是 Redis 在高级软件工程面试中的核心。