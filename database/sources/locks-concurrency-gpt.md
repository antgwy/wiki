<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c1913-12b0-83e9-855b-b516c8f370b9 -->

Database Locks and Concurrency Control（数据库锁与并发控制）

核心问题：多个事务同时访问和修改同一份数据时，数据库如何在保证正确性的前提下，尽可能提高并发性能？

本文以 MySQL 8.x InnoDB 为主要参考，同时涉及 PostgreSQL、Redis 分布式锁以及交易系统中的并发控制设计。

1. 为什么有了 MVCC，还需要锁？

MVCC（Multi-Version Concurrency Control，多版本并发控制）通过保存数据的多个版本，让读操作可以读取符合其快照可见性规则的历史版本，从而减少读写冲突。

但是，MVCC 解决了大量读写冲突，并没有消除写写冲突。

假设某个账户余额为 100 元，两个事务同时扣除 80 元：

时刻

	

Transaction A

	

Transaction B




T1

	

读取余额 100

	


T2

		

读取余额 100




T3

	

判断余额充足

	

判断余额充足




T4

	

写入余额 20

	


T5

		

写入余额 20




T6

	

扣款成功

	

扣款成功

最终余额为 20 元，但业务上却成功扣款了两次。这是典型的丢失更新（Lost Update）问题。

即便数据库已经通过写锁串行化了两条 UPDATE，如果应用程序使用的是之前读取的旧值计算结果，仍可能出现这种错误。

1.1 三种并发控制思想

机制

	

核心思想

	

冲突处理

	

适用场景




悲观并发控制 PCC

	

假设冲突容易发生

	

提前加锁，冲突时等待

	

库存扣减、账户转账




乐观并发控制 OCC

	

假设冲突较少

	

提交或更新时验证，冲突则失败

	

用户资料编辑、低冲突业务




MVCC

	

保留多个数据版本

	

普通读取访问可见版本，写入仍需协调

	

读多写少、事务快照读取

这三种机制并不互斥。InnoDB 和 PostgreSQL 都采用 MVCC 与锁相结合的方式，应用程序还可以在其上实现乐观并发控制。

MVCC 主要优化读取，悲观与乐观控制则提供不同的冲突协调方式。

面试回答：

MVCC 让普通读写尽可能不互相阻塞，而锁与冲突检测保证并发修改的正确性。

2. InnoDB 锁的分类
2.1 共享锁（S Lock）与排他锁（X Lock）

共享锁（Shared Lock）也叫读锁，排他锁（Exclusive Lock）也叫写锁。

S 锁：允许多个事务同时持有同一资源的共享锁，但不允许其他事务修改该资源。

X 锁：持有期间，其他事务不能获得同一资源的 S 锁或 X 锁。

锁兼容性矩阵（Lock Compatibility Matrix）：

已持有 ↓ / 请求 →	S 锁	X 锁


S 锁

	

✓ 兼容

	

✗ 冲突




X 锁

	

✗ 冲突

	

✗ 冲突

对应 SQL：

SQL
-- 普通快照读：通常不加 S 锁
SELECT * FROM accounts WHERE id = 1;

-- 共享锁
SELECT * FROM accounts WHERE id = 1 FOR SHARE;

-- 排他锁
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;

-- 旧版 MySQL 共享锁语法
SELECT * FROM accounts WHERE id = 1 LOCK IN SHARE MODE;

UPDATE、DELETE 等修改操作也会自动获取相应的排他锁。

注意：X 锁阻塞的是其他事务的冲突加锁操作，通常不会阻塞 MVCC 普通快照读。

2.2 行锁的本质：索引记录锁

这是 MySQL 面试中的高频考点。

InnoDB 的行锁并不是直接加在物理数据行上的，而是加在索引记录上的。

假设有表：

SQL
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    INDEX idx_name (name)
) ENGINE = InnoDB;

执行：

SQL
UPDATE users SET age = 25 WHERE id = 100;

通过主键 B+ 树直接定位 id = 100，只需要对相关索引记录加锁。

但是执行：

SQL
UPDATE users SET age = 25 WHERE age = 24;

由于 age 没有索引，数据库可能需要扫描整个聚簇索引。

有主键索引：精确定位

无合适索引：全表扫描

以 REPEATABLE READ 下的典型 UPDATE 为例。

这可能导致：

不相关的数据更新也被阻塞。

大量锁占用内存。

死锁概率增加。

并发吞吐量下降。

在 REPEATABLE READ 下，全表扫描可能锁住全部记录及相应间隙；READ COMMITTED 下，不满足条件的记录锁通常会在条件判断后释放。

如果通过二级索引进行排他加锁，还可能同时锁定对应的聚簇索引记录。即使表没有显式索引，InnoDB 也会使用内部聚簇索引实现记录锁。
MySQL Developer Zone
+1

面试陷阱：无索引导致大量行锁，不等于 InnoDB 自动将行锁升级为表锁。 InnoDB 不采用这种常规的锁升级机制。

2.3 意向锁（Intention Lock）

考虑一张有 100 万行的表：

事务 A 已经锁住第 500 行，事务 B 想给整张表加排他锁。

B 如何知道表中有没有已经被锁住的行？难道扫描 100 万条记录的锁状态？

意向锁就是为了解决不同粒度锁之间的协调问题。

IS（Intention Shared）：事务准备在表中的某些记录上获取 S 锁。

IX（Intention Exclusive）：事务准备在表中的某些记录上获取 X 锁。

意向锁本身属于表级锁，由 InnoDB 自动获取。

获取行级 X 锁之前，先在表级声明 IX 意向。

表级锁兼容性矩阵：

持有 / 请求

	

IS

	

IX

	

S

	

X




IS

	

✓

	

✓

	

✓

	

✗




IX

	

✓

	

✓

	

✗

	

✗




S

	

✓

	

✗

	

✓

	

✗




X

	

✗

	

✗

	

✗

	

✗

为什么 IX 与 IX 兼容？

因为两个事务可能分别修改不同的行。真正是否发生冲突，需要由行级锁判断。

2.4 表锁与行锁

特性

	

表锁

	

行锁




锁粒度

	

整张表

	

索引记录




并发能力

	

较低

	

较高




锁管理开销

	

较低

	

较高




冲突范围

	

大

	

小




典型场景

	

整表操作

	

OLTP 事务




死锁

	

某些使用方式也可能发生

	

多记录加锁时可能发生

SQL
LOCK TABLES users WRITE;

-- 操作整张表

UNLOCK TABLES;

通常不建议在高并发 OLTP 业务中使用显式表锁代替细粒度事务锁。

3. Record Lock、Gap Lock、Next-Key Lock

这是 InnoDB 锁机制最值得深入理解的部分。

假设索引中只有三个值：

SQL
CREATE TABLE t (
    id INT PRIMARY KEY
) ENGINE = InnoDB;

INSERT INTO t VALUES (10), (20), (30);

以下例子统一假设：

隔离级别为 REPEATABLE READ。

id 是唯一主键。

查询使用主键索引。

所有加锁查询均在尚未提交的显式事务中执行。

3.1 Record Lock（记录锁）

锁住已经存在的某条索引记录。

SQL
START TRANSACTION;

SELECT * FROM t WHERE id = 20 FOR UPDATE;

由于使用唯一索引进行等值查询，并且目标记录存在，因此只需要对 20 加记录锁。

其他事务不能修改或删除 20，但仍然可以插入 15、25 等其他值。

3.2 Gap Lock（间隙锁）

锁住索引记录之间的空隙，主要用于阻止新记录插入。

SQL
START TRANSACTION;

SELECT * FROM t WHERE id = 25 FOR UPDATE;

25 不存在，它位于 20 与 30 之间。

InnoDB 对区间 (20, 30) 加间隙锁，其他事务不能向这个区间插入新记录。

例如，插入 21、25、29 都需要等待。

但纯间隙锁本身不会禁止对边界记录 20、30 的修改。

3.3 Next-Key Lock（临键锁）

临键锁是记录锁和该记录之前的间隙锁的组合。

Next-Key Lock
=
Record Lock
+
Gap Lock
Next-Key Lock=Record Lock+Gap Lock

假设：

SQL
START TRANSACTION;

SELECT * FROM t WHERE id > 15 FOR UPDATE;

典型锁定范围包括：

(10, 20]

(20, 30]

(30, +∞)

最后一个区间由索引中的 supremum 伪记录表示。

即使查询条件为 id > 15，锁的范围也可能覆盖 11、12、13、14 等不满足查询条件的位置，因为间隙是由相邻索引记录划分的，而不是由任意 SQL 谓词边界划分的。
MySQL Developer Zone
+2

3.4 交互式理解三种锁
Record
Gap
Next-Key

WHERE id = 25

其他事务尝试执行以下操作：

INSERT id = 15

 允许

UPDATE id = 20

 允许

INSERT id = 25

 阻塞

UPDATE id = 30

 允许

INSERT id = 35

 允许

点击不同锁类型，观察插入和修改操作是否被阻塞。假设不存在其他约束或锁冲突。
3.5 三种锁总结

锁类型

	

锁定范围

	

阻止修改记录

	

阻止间隙插入




Record Lock

	

单条索引记录

	

是

	

否




Gap Lock

	

开区间 (a,b)

	

否

	

是




Next-Key Lock

	

半开半闭区间 (a,b]

	

是

	

是

两个重要的进阶考点：

Gap Lock 之间可以兼容。 不同事务可以同时持有同一间隙上的 gap lock，即使它们被标记为 S 或 X。间隙锁的主要作用是抑制插入，而不是让间隙本身互斥。

READ COMMITTED 通常不使用 Gap Lock。 普通查询和索引扫描的间隙锁通常被禁用，但外键检查和重复键检查等场景仍然可能使用。

实际锁范围还与索引唯一性、执行计划、复合索引条件及数据库版本有关，不能仅凭 WHERE 字符串机械判断。

4. Deadlock（死锁）
4.1 最小死锁示例

两个账户：

SQL
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    balance INT NOT NULL
);

INSERT INTO accounts VALUES (1, 1000), (2, 1000);

事务 A 和事务 B 分别执行：

时刻

	

Transaction A

	

Transaction B




T1

	

BEGIN

	

BEGIN




T2

	

UPDATE id=1，成功

	


T3

		

UPDATE id=2，成功




T4

	

UPDATE id=2，等待 B

	


T5

		

UPDATE id=1，等待 A




T6

	

形成死锁

	

形成死锁

完整 SQL：

SQL
-- Session A
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;

-- Session B
START TRANSACTION;
UPDATE accounts SET balance = balance - 200 WHERE id = 2;

-- Session A: 被 B 阻塞
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Session B: 形成死锁
UPDATE accounts SET balance = balance + 200 WHERE id = 1;
4.2 Wait-for Graph（等待图）

等待图中：

节点表示事务。

有向边 A → B 表示 A 正在等待 B 释放锁。

对于这里的事务锁等待模型，存在环意味着形成死锁。

InnoDB 默认开启死锁检测，会选择一个事务作为 victim（牺牲者），回滚整个事务并释放锁，让其他事务继续执行。

通常倾向于选择修改数据量较小、回滚代价较低的事务，而不一定是最后进入的事务。
MySQL Developer Zone
+1

Plain text
ERROR 1213 (40001):
Deadlock found when trying to get lock;
try restarting transaction

应用层应从事务起点重新执行，而不是只重试最后一条 SQL。

4.3 三个减少死锁的编程习惯

第一，统一加锁顺序。

例如，无论资金从哪个账户转到哪个账户，都先锁较小的账户 ID，再锁较大的账户 ID。

SQL
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
SELECT * FROM accounts WHERE id = 2 FOR UPDATE;

如此便不会在这两个资源之间形成循环等待。

第二，缩短事务。

不要在持锁期间执行用户交互、HTTP 请求、复杂计算、文件上传或支付网关调用。尽量将非数据库工作放在事务之外。

第三，使用合适的索引。

精确定位记录，减少不必要的扫描、加锁及锁范围重叠。

这些方法可以减少死锁，但复杂业务仍可能出现死锁，因此需要保留有界重试机制。
MySQL Developer Zone

4.4 如何查看死锁日志
SQL
SHOW ENGINE INNODB STATUS\G

重点查看 LATEST DETECTED DEADLOCK 部分：

找到参与死锁的各个事务，查看事务 ID 和正在执行的 SQL。

对照 HOLDS THE LOCK(S) 与 WAITING FOR THIS LOCK TO BE GRANTED，确定双方持有和等待的索引记录、锁模式以及间隙范围。

查看 WE ROLL BACK TRANSACTION，确认被回滚的事务，并反推 SQL 的索引选择与加锁顺序。

开启所有死锁的错误日志记录：

SQL
SET GLOBAL innodb_print_all_deadlocks = ON;
5. Lock Wait、Timeout 与生产环境问题
5.1 锁等待与死锁的区别

特性

	

Lock Wait

	

Deadlock




等待关系

	

单向或链式等待

	

循环等待




能否自然恢复

	

可以

	

不可以




解决方式

	

持有者释放锁或等待超时

	

回滚至少一个事务




MySQL 错误码

	

1205（超时后）

	

1213

InnoDB 的行锁等待超时默认是 50 秒，可以针对当前会话修改：

SQL
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';

SET SESSION innodb_lock_wait_timeout = 5;

超时后：

Plain text
ERROR 1205 (HY000):
Lock wait timeout exceeded;
try restarting transaction

特别注意两种错误的回滚范围：

死锁：通常回滚整个事务。

锁等待超时：默认只回滚当前 SQL 语句，而不是整个事务。

因此应用程序收到超时错误后，通常应显式执行 ROLLBACK，避免之前的操作仍然持有锁。
MySQL Developer Zone
+1

5.2 一个慢事务如何拖垮整个系统？

假设电商系统中，事务 A 锁住热门商品库存记录，然后调用外部支付接口，耗时 30 秒。

与此同时，每秒有大量用户请求购买该商品。

Lock Convoy：热点锁引发排队效应，并可能扩散至整个服务。

生产环境排查命令：

SQL
SHOW FULL PROCESSLIST;

-- 当前未结束的事务
SELECT * FROM information_schema.innodb_trx;

-- 当前持有及请求的锁
SELECT * FROM performance_schema.data_locks;

-- 锁等待关系
SELECT * FROM performance_schema.data_lock_waits;

-- 更易阅读的锁等待视图
SELECT * FROM sys.innodb_lock_waits;

建议监控以下指标：

指标

	

反映的问题




Lock wait duration

	

锁竞争耗时




Lock wait count

	

锁竞争频率




Deadlock rate

	

死锁发生频率




Transaction duration

	

是否存在长事务




Connection pool utilization

	

是否发生阻塞扩散




P95 / P99 latency

	

尾部延迟是否恶化




Transaction retry rate

	

是否出现重试放大

不要只监控平均 SQL 执行时间。对于交易系统，P99 和 P999 延迟通常更值得关注。

5.3 Metadata Lock（MDL，元数据锁）

MDL 用于保护表结构，防止一个事务使用某张表时，另一个事务突然删除表或修改字段。

SQL
-- Session A
START TRANSACTION;
SELECT * FROM users WHERE id = 1;
-- 长时间不提交

-- Session B
ALTER TABLE users ADD COLUMN email VARCHAR(255);
-- 等待 MDL

-- Session C
SELECT * FROM users WHERE id = 2;
-- 也可能被排队中的 DDL 阻塞

即使 A 执行的只是普通 SELECT，也可能持有元数据锁。等待排他 MDL 的 DDL 还可能导致后续查询排队。

这解释了为什么生产环境中一次简单的 ALTER TABLE 可能造成大量请求阻塞。

SQL
SELECT * FROM performance_schema.metadata_locks;

MDL 的等待超时由 lock_wait_timeout 控制，与 innodb_lock_wait_timeout 不同。
MySQL Developer Zone
+2

6. Optimistic Locking（乐观锁）

乐观锁通常不是数据库中的一种实际锁类型，而是一种基于条件验证的并发控制策略。

核心思想：读取时不长期持锁，更新时检查数据是否已被其他事务修改。

6.1 Version Column 实现
SQL
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    stock INT NOT NULL,
    version INT NOT NULL DEFAULT 0
);

INSERT INTO products VALUES (1, 10, 0);

第一步，读取数据：

SQL
SELECT stock, version
FROM products
WHERE id = 1;

返回：

Plain text
stock = 10
version = 0

第二步，执行带版本验证的更新：

SQL
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 1
  AND version = 0
  AND stock > 0;

第三步，检查 affected rows：

Python
Run
if affected_rows == 1:
    # 更新成功
else:
    # 数据已被修改或库存不足
    # 重新读取、重试或返回冲突
6.2 两个事务同时更新

时刻

	

Transaction A

	

Transaction B




T1

	

读取 stock=10, v=0

	


T2

		

读取 stock=10, v=0




T3

	

更新成功，stock=9, v=1

	


T4

	

COMMIT

	


T5

		

WHERE version=0




T6

		

affected rows=0




T7

		

重新读取 stock=9, v=1




T8

		

更新成功，stock=8, v=2

这个过程类似 CPU 中的 CAS（Compare-And-Swap）操作，但 SQL 版本检查并不代表底层实现是无锁的。

数据库执行 UPDATE 时仍需要获取排他锁。

6.3 乐观锁 vs 悲观锁

维度

	

乐观锁

	

悲观锁




读取时长期持锁

	

否

	

是




冲突处理

	

验证失败、重试

	

等待锁




低冲突场景

	

表现较好

	

可能有额外开销




高冲突场景

	

容易产生大量重试

	

可能更稳定，但存在排队




用户长时间编辑

	

适合

	

不适合




死锁

	

底层仍可能发生

	

可能发生




典型实现

	

Version / CAS

	

FOR UPDATE

典型乐观锁场景是用户编辑个人资料、修改文档、浏览商品后提交购物车。

用户可能在页面停留 10 分钟，不可能让数据库事务持锁 10 分钟。因此提交时再进行版本检查更合理。

6.4 热点竞争下的 Retry Storm

假设 100 个请求同时读取了 version=0，并尝试更新同一条记录。

第一轮只有一个成功，其他 99 个失败。如果所有失败者再次同时读取并重试，那么第二轮可能仍然只有一个成功。

同步重试下的更新竞争
简化模型：每轮恰好一个请求成功，所有失败请求立即进入下一轮。

第 1 轮

99 次失败

第 2 轮

98 次失败

第 3 轮

97 次失败

第 50 轮

50 次失败

第 100 轮

0 次失败

成功
失败重试
实际成功更新
100
极端模型下的更新尝试
5,050

对于 N 个同步竞争者，在上述理想化的最坏竞争模型中：

𝑁
+
(
𝑁
−
1
)
+
⋯
+
1
=
𝑁
(
𝑁
+
1
)
2
N+(N−1)+⋯+1=
2
N(N+1)
	​


有效业务量是 
𝑂
(
𝑁
)
O(N)，更新尝试次数却达到 
𝑂
(
𝑁
2
)
O(N
2
)。

解决方法包括指数退避（Exponential Backoff）、随机抖动（Jitter）、限制最大重试次数、请求排队，以及使用原子条件更新避免不必要的版本冲突。

对于极端热点资源，还可以按资源分区，采用单写者模型。

7. Application-Level Locks（应用层锁）

数据库面试经常从数据库锁延伸到 Java 并发、Redis、分布式系统设计。

7.1 为什么 synchronized 不够？

假设 Java 服务使用：

Java
public synchronized void buyTicket() {
    // Check inventory
    // Update inventory
}

synchronized 只能协调同一个 JVM 中竞争同一个 monitor 的线程。

如果服务部署了三个实例：

三个 JVM 可以同时持有各自的本地锁，无法实现跨进程互斥。

因此需要让竞争者共享同一个协调机制，例如数据库锁、Redis、ZooKeeper 或 etcd。

7.2 Redis 分布式锁

基本加锁命令：

redis
SET lock:ticket:1001 unique_token NX PX 5000

参数含义：

参数

	

含义




NX

	

Key 不存在时才写入




PX 5000

	

设置 5000ms 过期时间




unique_token

	

当前锁持有者的唯一标识

NX 和 TTL 必须在同一条原子命令中设置，不能先 SETNX 再 EXPIRE，否则进程可能在两条命令之间崩溃，留下无法自动释放的锁。

释放锁时也不能直接执行 DEL。

Lua
-- KEYS[1]: lock key
-- ARGV[1]: owner token

if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end

通过 Lua 脚本原子地检查持有者身份并删除锁，避免误删其他客户端获得的新锁。
Docs
+1

7.3 为什么 Redis 锁可能失效？

常见失效原因包括 GC Stop-the-World、网络延迟、进程调度暂停、TTL 设置过短，以及 Redis 异步复制过程中发生主从切换。

Watchdog 自动续期可以降低风险，但不能彻底消除上述问题。

7.4 Fencing Token（栅栏令牌）

更强的保护方式是给每次锁授权分配单调递增的令牌。

Plain text
A 获得锁：token = 101
A 暂停，锁过期

B 获得锁：token = 102
B 执行写入，资源记录 token = 102

A 恢复，尝试使用 token = 101 写入
资源端拒绝过期请求

例如，数据库侧可以验证令牌：

SQL
UPDATE resources
SET payload = ?,
    fencing_token = ?
WHERE id = ?
  AND fencing_token < ?;

核心前提是令牌分配具备可靠的单调性，并且受保护资源本身会原子地验证令牌。Redis 锁中的随机 owner token 并不是 fencing token。

7.5 Redlock 的争议

Redlock：尝试在多个独立 Redis 节点中取得多数锁，并要求获取锁的时间小于有效租期。

争议：依赖时间与故障模型假设，长时间进程暂停、时钟异常及过期客户端写入仍值得警惕。

工程结论：对于绝对不能出现重复写入的业务，应结合 fencing token、数据库条件更新或强一致协调服务，而不是仅依赖 Redis 租约锁。
Docs

7.6 Database Advisory Lock（数据库建议锁）

Advisory Lock 允许应用程序针对自定义资源名称或 ID 加锁，不要求该资源对应某条数据库记录。

MySQL：

SQL
SELECT GET_LOCK('ticket:1001', 5);

-- 返回 1 表示成功获取锁

SELECT RELEASE_LOCK('ticket:1001');

MySQL 的 GET_LOCK 是会话级锁，COMMIT 不会自动释放它。连接池环境中尤其要注意释放与连接归还的顺序。
MySQL Developer Zone

PostgreSQL：

SQL
BEGIN;

SELECT pg_advisory_xact_lock(1001);

-- 业务操作

COMMIT;
-- 事务级建议锁自动释放

PostgreSQL 也提供会话级 pg_advisory_lock() 和非阻塞的 pg_try_advisory_lock()。
PostgreSQL
+1

Advisory Lock 的局限是：所有访问者必须遵守相同的加锁协议。不遵守协议的普通 SQL 不会自动受到保护。

7.7 常见锁的作用范围

机制

	

协调范围

	

典型用途




Java synchronized

	

同 JVM、同 monitor

	

线程共享变量




C++ std::mutex

	

通常同进程

	

本地临界区




数据库行锁

	

同数据库锁管理域

	

事务数据修改




Advisory Lock

	

同数据库协调域

	

业务级资源互斥




Redis Lock

	

多进程、多服务

	

分布式任务协调




ZooKeeper / etcd

	

分布式集群

	

强一致协调、选主

8. 综合案例：两个人抢最后一张演唱会门票

这是将数据库锁、事务、并发控制与 System Design 串联起来的经典场景。

假设编号为 1001 的门票只剩一张。

SQL
CREATE TABLE tickets (
    id BIGINT PRIMARY KEY,
    status VARCHAR(20) NOT NULL DEFAULT 'available',
    buyer_id BIGINT NULL,
    version INT NOT NULL DEFAULT 0
);

INSERT INTO tickets (id) VALUES (1001);

业务不变量（Business Invariant）：

一张票在同一时刻最多只能被一个用户成功占有。

8.1 方案 A：Naive Check-Then-Act
Python
Run
ticket = db.query(
    "SELECT status FROM tickets WHERE id = 1001"
)


if ticket.status == "available":
    db.execute("""
        UPDATE tickets
        SET status = 'sold', buyer_id = ?
        WHERE id = 1001
    """, user_id)


    return "Purchase successful"

问题出现在检查与更新之间的时间窗口。

Plain text
时间     Buyer A                    Buyer B
-------------------------------------------------
T1       SELECT → available
T2                                  SELECT → available
T3       UPDATE buyer_id=A
T4       COMMIT
T5       返回购买成功
T6                                  UPDATE buyer_id=B
T7                                  COMMIT
T8                                  返回购买成功

最终数据库：buyer_id = B
业务结果：A 和 B 都认为购买成功

这是一种 TOCTOU（Time Of Check To Time Of Use）竞态条件。

即使给这段代码简单地添加 BEGIN 和 COMMIT，在 InnoDB 默认的 REPEATABLE READ 下，也不能保证消除此问题。

8.2 方案 B：悲观锁 SELECT FOR UPDATE
SQL
START TRANSACTION;

SELECT status
FROM tickets
WHERE id = 1001
FOR UPDATE;

-- 应用层检查是否 available
-- 如果不是，则 ROLLBACK

UPDATE tickets
SET status = 'sold',
    buyer_id = 101
WHERE id = 1001;

COMMIT;

并发执行过程：

Plain text
Buyer A                       Buyer B
-------------------------------------------------
BEGIN                         BEGIN
SELECT FOR UPDATE
→ available
→ 获取 X 锁
                              SELECT FOR UPDATE
                              → 等待
UPDATE status='sold'
COMMIT
→ 释放锁
                              → 获取锁
                              → 读取到 sold
                              ROLLBACK
成功                          失败

优点是能够在持锁期间完成多步骤业务验证。

缺点是所有竞争同一张票的用户需要等待，而且持锁时间直接影响并发能力。

8.3 方案 C：原子条件更新

对于简单状态转换，不需要先 SELECT 再 UPDATE。

SQL
UPDATE tickets
SET status = 'sold',
    buyer_id = 101
WHERE id = 1001
  AND status = 'available';

应用程序检查：

Python
Run
if affected_rows == 1:
    return "Purchase successful"
else:
    return "Ticket unavailable"

执行过程：

Plain text
Buyer A                       Buyer B
-------------------------------------------------
UPDATE WHERE available
→ 获取 X 锁
→ 更新成功
                              UPDATE WHERE available
                              → 等待 X 锁
COMMIT
                              → 重新判断条件
                              → status 已为 sold
                              → affected_rows = 0

成功                          失败

在这里，检查状态与更新状态被合并进同一条 SQL，消除了应用层 check-then-act 的竞争窗口。

这通常是简单库存扣减或单记录状态转换的首选方案。

如果是数量库存：

SQL
UPDATE inventory
SET stock = stock - 1
WHERE product_id = ?
  AND stock >= 1;

不需要为了单纯扣减库存而引入 version 字段，因为 stock >= 1 本身就是业务需要验证的条件。

8.4 方案 D：Unique Constraint（唯一约束兜底）

建立一张门票占有记录表：

SQL
CREATE TABLE ticket_claims (
    ticket_id BIGINT PRIMARY KEY,
    buyer_id BIGINT NOT NULL,
    request_id VARCHAR(64) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

用户抢票时：

SQL
INSERT INTO ticket_claims (
    ticket_id, buyer_id, request_id
)
VALUES (1001, 101, 'request-A');

另一个用户尝试：

SQL
INSERT INTO ticket_claims (
    ticket_id, buyer_id, request_id
)
VALUES (1001, 102, 'request-B');

如果 A 成功提交，B 会因为主键冲突而失败。

Plain text
ERROR 1062 (23000):
Duplicate entry ... for key 'PRIMARY'

这里存在两种不同的正确性保障：

PRIMARY KEY(ticket_id)：防止同一张票被多次占有。

UNIQUE(request_id)：帮助实现请求幂等，避免网络重试重复创建业务记录。

应用层仍需要正确处理重复键异常、查询原请求的结果，并在事务成功提交后才返回购买成功。

如果门票支持退票或预约过期，通常需要把当前有效占有记录与历史订单记录分开设计，而不是永远限制历史订单表只能存在一条记录。

8.5 四种方案交互式对比
Naive
悲观锁
原子更新
唯一约束

Buyer A

Buyer B

条件 UPDATE

1

—

更新成功，持有 X 锁

2

条件 UPDATE，等待

提交

3

重新检查 WHERE

affected rows = 1

4

affected rows = 0

购买成功

5

购买失败

成功购票人数
1
业务正确性
未超卖
8.6 性能与正确性比较

方案

	

防止超卖

	

数据库交互

	

热点吞吐量

	

适用场景




Naive

	

否

	

多次

	

无意义的高吞吐

	

不应使用




悲观锁

	

是

	

多次

	

受事务持锁时间影响

	

多步骤业务验证




Version OCC

	

是

	

通常多次

	

高竞争时重试较多

	

低冲突、长编辑周期




原子条件更新

	

是

	

一次核心 UPDATE

	

通常较好

	

库存扣减、状态转换




唯一约束

	

是

	

一次核心 INSERT

	

取决于索引及竞争

	

唯一资源占有

注意：上述方案的吞吐量是定性比较，不是实际压测结果。具体性能取决于事务长度、硬件、索引、持久化配置和竞争程度。

实际购票系统通常组合使用多种机制：

用户抢票请求
限流与幂等检查
原子条件更新库存
是否抢票成功
返回售罄
创建预约记录
唯一约束校验
提交短事务
事务外发起支付
支付结果
确认出票
释放预约库存
否
是
成功
失败或超时

库存更新与预约记录创建必须在同一个数据库事务中完成。支付回调和超时释放也需要幂等及合法的状态转换，避免迟到的支付回调造成重复出票。

Redis 可以挡住大量无效流量，但数据库约束才是最后一道业务正确性防线。

9. NOWAIT 与 SKIP LOCKED

MySQL 8.x 支持通过 NOWAIT 和 SKIP LOCKED 改变加锁读取的等待行为。

9.1 NOWAIT：无法加锁就立即失败
SQL
START TRANSACTION;

SELECT *
FROM tickets
WHERE id = 1001
FOR UPDATE NOWAIT;

如果目标记录已被其他事务锁住，不等待，直接返回错误。

Plain text
ERROR 3572 (HY000):
Statement aborted because lock(s) could not be
acquired immediately and NOWAIT is set.

适合不能接受长时间排队的低延迟服务。

9.2 SKIP LOCKED：跳过已被锁定的记录
SQL
SELECT *
FROM tickets
WHERE status = 'available'
FOR UPDATE SKIP LOCKED;

如果某些符合条件的记录已经被其他事务锁住，就跳过这些记录。

这意味着返回结果不一定是所有满足 WHERE 条件的数据，因此不适合要求完整查询结果的普通业务，但非常适合队列消费。
MySQL Developer Zone

9.3 Queue Worker 实战

创建任务表：

SQL
CREATE TABLE jobs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    payload TEXT,
    worker_id VARCHAR(64),
    lease_until DATETIME(6),
    INDEX idx_status_id (status, id)
);

多个 Worker 并发领取任务：

SQL
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

START TRANSACTION;

SELECT id, payload
FROM jobs
WHERE status = 'pending'
ORDER BY id
LIMIT 2
FOR UPDATE SKIP LOCKED;

-- 假设本次领取 id=1,2
UPDATE jobs
SET status = 'processing',
    worker_id = 'worker-A',
    lease_until = NOW(6) + INTERVAL 60 SECOND
WHERE id IN (1, 2);

COMMIT;

-- 在事务外执行耗时任务

三个 Worker 同时领取任务

对比三种模式：

模式

	

遇到已锁记录

	

典型用途




FOR UPDATE

	

等待

	

普通事务更新




FOR UPDATE NOWAIT

	

立即失败

	

快速失败、低延迟服务




FOR UPDATE SKIP LOCKED

	

跳过

	

并发任务队列

生产环境还需要处理 Worker 崩溃、任务租期过期、任务重领以及幂等执行。

SKIP LOCKED 本身不保证 Exactly Once，也不保证严格 FIFO，某些长期被锁定的任务甚至可能出现饥饿。

10. 常见面试误区

错误理解

	

正确理解




有了 MVCC 就不需要锁

	

写写冲突仍然需要协调




SELECT 一定会加 S 锁

	

普通快照读通常不加记录 S 锁




X 锁会阻塞所有 SELECT

	

通常不阻塞 MVCC 快照读




WHERE 没有索引就自动升级为表锁

	

通常是扫描并锁定大量索引记录




行锁只锁 WHERE 匹配的行

	

锁范围取决于执行计划、索引和隔离级别




Gap Lock 的 S 与 X 不兼容

	

纯间隙锁之间可以共存




乐观锁完全不使用数据库锁

	

最终 UPDATE 仍然需要协调并发写入




RR 可以防止所有并发异常

	

仍然可能出现 Write Skew 等异常




死锁意味着数据库出现 Bug

	

死锁是并发系统中的正常可能事件




锁等待超时一定回滚整个事务

	

InnoDB 默认通常只回滚超时语句




Redis 锁设置 TTL 后绝对安全

	

租约可能过期，旧客户端仍可能继续写入




加了 synchronized 就不会超卖

	

无法保护其他进程或 JVM 中的请求




SKIP LOCKED 保证任务只执行一次

	

任务执行仍需要幂等和故障恢复机制

11. 高频面试追问

Q1：为什么 MVCC 不能解决所有写写冲突？

历史版本可以隔离读取，但多个事务修改同一资源仍需要协调最终写入顺序。

Q2：行锁在什么时候释放？

事务中用于保护写入和锁定读取的锁通常在 COMMIT 或 ROLLBACK 时释放，部分锁在特定条件下可提前释放。

Q3：SELECT FOR UPDATE 是快照读还是当前读？

当前读，读取可用于加锁的当前记录版本，而不是简单沿用旧快照。

Q4：为什么 IX 和 IX 兼容？

两个事务可能修改同一张表中的不同记录，真正冲突由记录锁判断。

Q5：为什么查询不存在的数据也会加锁？

RR 下可能使用 Gap Lock，防止其他事务在目标间隙插入记录。

Q6：唯一索引一定不会产生 Gap Lock 吗？

不是，完整唯一键等值且命中已有记录才是典型的纯记录锁场景。

Q7：READ COMMITTED 能彻底避免死锁吗？

不能，写入不同记录的顺序仍可能形成循环等待。

Q8：两个事务同时持有 S 锁，再申请 X 锁，会怎样？

可能发生锁升级竞争并形成死锁。

Q9：为什么死锁后要重试整个事务？

InnoDB 会回滚死锁牺牲者的整个事务，之前的读取和写入必须重新执行。

Q10：乐观锁会产生 ABA 问题吗？

仅检查状态值可能无法识别 A→B→A 的变化；可靠的单调版本号可以解决这类问题。

Q11：Redis 分布式锁为什么需要唯一 token？

避免租约过期后，旧客户端误删新客户端持有的锁。

Q12：数据库锁与 mutex 有什么区别？

数据库事务锁由数据库管理，并与事务生命周期、回滚和隔离级别结合。

Q13：能不能用 SELECT COUNT(*) 判断库存，再插入订单？

仅靠普通读取不能避免并发竞争，应结合原子更新、适当锁定或数据库约束。

Q14：同一条 SQL 为什么可能产生死锁？

一条 SQL 可能访问多个索引记录、二级索引、外键及间隙，内部并非只有一个锁操作。

Q15：Lock 和 Latch 有什么区别？

Lock 保护事务级逻辑数据；Latch 是保护 B+ 树页面、缓冲池等内部结构的短生命周期同步机制。

12. 知识连接：锁、隔离级别与索引
12.1 Locks ↔ Isolation Levels

隔离级别

	

普通 SELECT

	

UPDATE / 锁定读

	

Gap Lock




READ UNCOMMITTED

	

可能读取未提交数据

	

仍需要锁

	

通常不用于普通搜索




READ COMMITTED

	

每次一致性读建立新快照

	

当前读并加锁

	

通常禁用，有例外




REPEATABLE READ

	

复用事务的一致性读快照

	

当前读并加锁

	

范围查询通常使用




SERIALIZABLE

	

特定事务模式下隐式共享锁定读

	

更严格的并发协调

	

通常使用

InnoDB 在 REPEATABLE READ 下通过两种不同机制处理读取稳定性：

Plain text
普通 SELECT
    └── MVCC Snapshot
        └── 同一快照下看不到后来插入的记录

SELECT ... FOR UPDATE
    └── Current Read
        └── Next-Key Lock / Record Lock
            └── 保护实际索引范围

所以面试官问：

MySQL 如何解决幻读？

不能只回答 Gap Lock，也不能只回答 MVCC。需要先区分普通快照读和锁定读。

同时，不同数据库对隔离级别的实现不同。例如 PostgreSQL 的 SERIALIZABLE 主要通过 SSI（Serializable Snapshot Isolation）检测危险依赖关系，并可能要求事务重试，而不是简单地依赖 MySQL 式间隙锁。

12.2 Locks ↔ Index Design

索引不仅影响查询速度，还直接影响并发控制。

假设订单表：

SQL
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT,
    status VARCHAR(20),
    created_at DATETIME
);

业务需要锁定用户未支付订单：

SQL
SELECT *
FROM orders
WHERE user_id = 1001
  AND status = 'pending'
FOR UPDATE;

三种索引设计：

索引设计

	

可能扫描及锁定范围




无相关索引

	

大量甚至全部订单




INDEX(user_id)

	

用户 1001 的全部相关索引记录




INDEX(user_id, status)

	

用户 1001 的 pending 订单范围

合适的复合索引不仅减少 I/O，还可能减少持有锁的数量、锁竞争范围、事务耗时及死锁概率。

分析步骤：

SQL
EXPLAIN
SELECT *
FROM orders
WHERE user_id = 1001
  AND status = 'pending'
FOR UPDATE;

再结合：

SQL
SELECT *
FROM performance_schema.data_locks;

EXPLAIN 查看访问路径，data_locks 查看实际锁状态。

13. 为什么 Trading Systems 尽量避免在 Hot Path 使用数据库锁？

在 Optiver、Jane Street、IMC 等交易公司面试中，考察重点往往不仅是数据库能否保证正确性，还包括能否设计具有确定性、低尾部延迟的并发系统。

13.1 数据库事务锁的问题

假设一个订单撮合请求需要经过：

Plain text
接收订单
    ↓
发送 SQL
    ↓
数据库连接池
    ↓
数据库获取锁
    ↓
等待其他事务释放
    ↓
修改订单簿
    ↓
WAL / 持久化
    ↓
事务提交
    ↓
返回结果

延迟来源可能包括网络 RTT、线程调度、数据库锁竞争、磁盘持久化、连接池排队和死锁重试。

其中最难控制的往往不是平均延迟，而是竞争发生时的尾部延迟。

13.2 Single Writer Principle（单写者原则）

交易系统常见的一种设计思路是：

与其让大量线程同时修改共享状态并竞争锁，不如让一个线程独占某一份可变状态。

传统共享状态模型

Single Writer + Event Queue

单写者拥有订单簿状态，其他线程通过事件队列提交请求，而不是直接竞争订单簿的锁。

简化撮合引擎伪代码：

C++
while (running) {
    OrderEvent event = queue.pop();

    switch (event.type) {
        case NEW_ORDER:
            orderBook.match(event.order);
            break;

        case CANCEL_ORDER:
            orderBook.cancel(event.orderId);
            break;
    }
}

只要 orderBook 由撮合线程独占，就不需要为订单簿中的每次修改获取 mutex。

13.3 单写者如何实现并行扩展？

可以按交易标的进行分区：

Plain text
Incoming Orders
      |
      v
Symbol-based Router
      |
      +-- Partition 1 --> Matching Engine 1
      |                   AAPL, MSFT
      |
      +-- Partition 2 --> Matching Engine 2
      |                   NVDA, AMD
      |
      +-- Partition 3 --> Matching Engine 3
                          TSLA, AMZN

不同分区可以并行执行，同一个订单簿内部保持确定的事件处理顺序。

但账户级风险限制、跨标的组合订单、全局资金约束仍可能需要跨分区协调。

13.4 常见低延迟技术

技术

	

解决的问题




Single Writer

	

避免共享状态写竞争




Lock-free Ring Buffer

	

减少线程之间的阻塞




Event Sequencing

	

保证确定的处理顺序




CPU Pinning

	

减少线程迁移




Cache Line Padding

	

避免 False Sharing




Memory Preallocation

	

减少动态内存分配




Batching

	

分摊系统调用及 I/O 成本




Append-only Journal

	

支持事件记录与恢复




Snapshot + Replay

	

重建内存状态




Backpressure

	

防止事件队列无限增长

一个典型的延迟量级对比（仅作为示意，非实测 benchmark）：

不同操作的典型延迟量级
对数刻度，实际数值随硬件与负载而变化。
热点锁的等待时间没有稳定的固定量级，严重竞争时可能远超图中的 10ms。
13.5 避免数据库锁不等于放弃一致性

单写者架构仍然必须解决：

订单确认前后的持久化保证。

主节点崩溃与故障恢复。

重复订单请求的幂等处理。

内存订单簿与事件日志的一致性。

主备切换时的双主问题。

队列满载时的限流与背压。

不能简单地将事件异步写入日志后立即确认所有订单，否则进程崩溃可能导致已经确认的订单丢失。

具体什么时候确认订单，要取决于系统所承诺的持久化与恢复语义。

面试中可以这样总结：

Traditional OLTP systems use database locks to coordinate concurrent access to shared state. Low-latency trading systems often avoid contention by changing the ownership model: each mutable state partition has a single writer, and concurrent requests are serialized through an event queue. This reduces lock contention and improves tail latency without giving up correctness.

14. 并发控制方案选择指南

这是一套工程选择启发式，而不是绝对规则。复杂业务往往需要将多个方案组合起来。

15. 面试前一分钟速记（Cheat Sheet）

概念

	

一句话记忆




MVCC

	

通过多版本减少读写冲突




S Lock

	

多个读锁兼容




X Lock

	

与其他记录读写锁互斥




IS / IX

	

协调表级锁与行级锁




Record Lock

	

锁索引记录




Gap Lock

	

锁记录之间的插入空间




Next-Key Lock

	

Record + preceding Gap




FOR UPDATE

	

当前读并获取排他锁




FOR SHARE

	

当前读并获取共享锁




NOWAIT

	

不等待，直接失败




SKIP LOCKED

	

跳过已锁记录




Deadlock

	

等待图形成环




Lock Timeout

	

等待超过规定时间




MDL

	

保护数据库对象结构




OCC

	

更新时验证版本




Atomic UPDATE

	

将条件判断与更新合并




Unique Constraint

	

由数据库强制维护唯一性




Redis Lock

	

带有效期的分布式互斥租约




Fencing Token

	

拒绝过期持有者的写入




Advisory Lock

	

应用自定义资源的协调锁




Single Writer

	

通过独占状态减少锁竞争




Latch

	

保护数据库内部数据结构

知识体系中的位置
Relational Database &SQL
Indexes & B+ Trees
Transactions & ACID
Isolation Levels
MVCC
Database Locks
Deadlocks & LockMonitoring
Optimistic Concurrency
Distributed Locks
System Design
Ticket Booking /Inventory
Low-latency TradingSystems

建议将这篇笔记与 Indexes and B+ Trees、Transactions and MVCC、Cinema Ticket Booking System、Operating Systems 中的 Deadlock 以及 Java/C++ 并发编程笔记建立双向链接。这几个主题在系统设计和交易公司技术面试中具有很强的关联性。

参考资料

以下为进一步阅读的技术文档：

MySQL 8.4 — InnoDB Locking

MySQL 8.4 — Locks Set by Different SQL Statements

MySQL — Locking Reads

MySQL 8.4 — Transaction Isolation Levels

MySQL 8.4 — Deadlock Detection

PostgreSQL — Explicit Locking

Redis — Distributed Locks

Martin Kleppmann — How to do distributed locking

本文 SQL 示例以 MySQL InnoDB 为主，已参考官方文档核对机制，但未在实际数据库实例中逐条执行验证。

最终需要掌握的不是锁的名称，而是如何识别共享资源、确定业务不变量、找出并发竞争窗口，并选择代价最低且能够保证正确性的并发控制机制。