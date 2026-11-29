<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c16f1-90a4-83ea-9f59-1cae6507741d -->

Transactions, Isolation Levels, and MVCC

事务、隔离级别与多版本并发控制

数据库面试中，这一部分的核心不是背诵 ACID 和四种隔离级别，而是理解三个问题：

正确性（Correctness）： 多个事务同时执行，如何保证数据不会出错？

并发性（Concurrency）： 如何避免所有事务排队串行执行？

持久性（Durability）： 数据库进程崩溃、机器断电之后，为什么已经提交的数据仍然存在？

事务负责定义正确性的边界，隔离级别负责定义并发执行的语义，MVCC 和锁负责实现这些语义，WAL/Redo Log 则是实现崩溃恢复与持久性的关键机制。

1. ACID：事务到底保证了什么？
1.1 从银行转账理解事务

假设 Alice 有 1000 元，Bob 有 500 元。Alice 向 Bob 转账 100 元。

SQL
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 'Alice';

UPDATE accounts
SET balance = balance + 100
WHERE id = 'Bob';

COMMIT;

虽然数据库需要执行两条 SQL，但从业务角度看，这是一个不可分割的操作。

转账前后总金额均为 ¥1,500，扣款与入账必须共同成功。
1.2 ACID 四大特性

特性

	

通俗理解

	

缺失后的具体故障




Atomicity 原子性

	

要么全部成功，要么全部失败

	

Alice 扣款成功，Bob 未收到钱




Consistency 一致性

	

事务前后满足数据约束和业务不变量

	

余额变成负数，或者系统凭空多出 100 元




Isolation 隔离性

	

并发事务之间的影响受到控制

	

两笔交易同时读取余额，导致重复消费




Durability 持久性

	

已成功提交的数据在崩溃后仍然存在

	

转账显示成功，但断电重启后记录消失

1.3 ACID 的底层实现

特性

	

主要实现机制




原子性

	

Undo Log、事务回滚、事务提交状态




一致性

	

数据库约束、正确的业务逻辑，以及其他事务机制




隔离性

	

MVCC、行锁、间隙锁、SSI 等




持久性

	

WAL / Redo Log、fsync、崩溃恢复

注意：Consistency 并不是一个数据库可以自动完全实现的属性。数据库能够保证主键、外键、CHECK 等约束，但无法自动理解所有业务规则。

例如，数据库不知道一次转账的扣款与入账金额必须相同，除非应用逻辑或数据库约束明确表达了这一规则。

1.4 WAL 如何保证持久性？

WAL（Write-Ahead Logging，预写式日志）的核心规则：

在修改后的数据页写入持久存储之前，描述该修改的日志必须先持久化。

假设事务已经提交，但修改后的数据页仍然位于内存中，此时数据库突然断电：

内存中的脏页丢失。

已持久化的 WAL / Redo Log 仍然存在。

数据库重启，通过日志重放恢复数据。

这样就不必在每次提交时随机写入大量数据页，而可以主要依赖顺序日志写入，并通过 Group Commit 批量摊薄同步刷盘成本。

MySQL InnoDB 使用 Redo Log；PostgreSQL 使用 WAL。具体持久性还取决于同步提交配置、操作系统和存储设备是否正确兑现刷盘保证。

面试追问：为什么写入日志文件之后还需要 fsync？

因为普通 write() 可能只是将数据写入操作系统的 Page Cache。断电后缓存仍可能丢失，fsync() 才会请求将数据同步至持久存储。

2. 三种经典并发读异常

以下示例假设 T1、T2 是两个独立数据库连接上的事务。

2.1 Dirty Read（脏读）

定义：读取了其他事务尚未提交的数据。

初始状态：账户余额为 1000。

Step

	

Transaction T1

	

Transaction T2




1

	

BEGIN

	


2

	

UPDATE balance = 500

	


3

		

BEGIN




4

		

SELECT balance → 500




5

	

ROLLBACK

	


6

		

COMMIT

SQL
-- T1
BEGIN;
UPDATE accounts SET balance = 500 WHERE id = 1;

-- T2
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- 500

-- T1
ROLLBACK;

错误结果：T2 读取到了 500，但 T1 最终回滚，数据库中真正有效的余额仍然是 1000。

如果 T2 基于这个余额拒绝支付请求，就会产生错误的业务判断。

2.2 Non-repeatable Read（不可重复读）

定义：同一个事务中，两次读取同一行数据，得到不同结果。

初始状态：余额为 1000。

Step

	

Transaction T1

	

Transaction T2




1

	

BEGIN

	


2

	

SELECT balance → 1000

	


3

		

BEGIN




4

		

UPDATE balance = 800




5

		

COMMIT




6

	

SELECT balance → 800

	


7

	

COMMIT

	
SQL
-- T1
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- 1000

-- T2
BEGIN;
UPDATE accounts SET balance = 800 WHERE id = 1;
COMMIT;

-- T1
SELECT balance FROM accounts WHERE id = 1;
-- 800
COMMIT;

这里读取的两次结果都是已经提交的数据，因此不是脏读。

问题在于同一个事务没有获得稳定的数据视图。

2.3 Phantom Read（幻读）

定义：同一事务执行两次相同的范围或谓词查询，匹配的记录集合因为其他事务的修改而发生变化。

假设存在两个价格大于 100 的订单。

Step

	

Transaction T1

	

Transaction T2




1

	

BEGIN

	


2

	

SELECT COUNT(*) → 2

	


3

		

BEGIN




4

		

INSERT price = 150




5

		

COMMIT




6

	

SELECT COUNT(*) → 3

	


7

	

COMMIT

	
SQL
-- T1
BEGIN;
SELECT COUNT(*) FROM orders WHERE price > 100;
-- 2

-- T2
BEGIN;
INSERT INTO orders (id, price) VALUES (3, 150);
COMMIT;

-- T1
SELECT COUNT(*) FROM orders WHERE price > 100;
-- 3
COMMIT;
新增的 price = 150 记录进入原查询范围，形成幻读。
2.4 三种异常的区别

异常

	

核心问题

	

典型操作




脏读

	

读到了未提交的数据

	

UPDATE + ROLLBACK




不可重复读

	

同一行的内容发生变化

	

UPDATE + COMMIT




幻读

	

查询匹配的记录集合发生变化

	

INSERT / DELETE / UPDATE

面试速记：

脏读：数据不合法。

不可重复读：同一行变了。

幻读：满足条件的行集合变了。

幻读不一定由 INSERT 引起，UPDATE 也可能让一条原本不符合条件的记录进入查询范围。

3. 四种事务隔离级别（Isolation Levels）
3.1 SQL 标准隔离级别

下表描述 SQL 标准要求的最低隔离保证，而不是所有数据库的实际实现。

隔离级别

	脏读	不可重复读	幻读


READ UNCOMMITTED

	

 允许

	

 允许

	

 允许




READ COMMITTED

	

 防止

	

 允许

	

 允许




REPEATABLE READ

	

 防止

	

 防止

	

 允许




SERIALIZABLE

	

 防止

	

 防止

	

 防止

允许表示标准不要求防止该异常，并不意味着每种数据库一定会出现该异常。

隔离级别

	

中文

	

核心语义




RU

	

读未提交

	

可以读取未提交的数据




RC

	

读已提交

	

不读取其他事务未提交的数据




RR

	

可重复读

	

已读取的行保持稳定




SERIALIZABLE

	

可串行化

	

成功提交的事务结果等价于某个串行执行顺序

特别注意：SERIALIZABLE 的定义不仅是防止上述三种异常，还要防止其他无法用串行执行解释的并发异常，例如 Write Skew（写偏斜）。

3.2 不同数据库的实际实现

这是数据库面试中非常容易被追问的知识点。

特性

	

MySQL InnoDB

	

PostgreSQL

	

Oracle




默认隔离级别

	

RR

	

RC

	

RC




READ UNCOMMITTED

	

支持

	

实际按 RC 处理

	

不支持




RC 快照粒度

	

每次一致性读

	

每条普通查询语句

	

每条查询语句




RR 快照粒度

	

事务级

	

事务级

	

无独立 RR 级别




RR 普通查询幻读

	

防止

	

防止

	

不适用




SERIALIZABLE 主要机制

	

锁与 MVCC

	

SSI 与 MVCC

	

事务级快照与写冲突检查

依据各数据库官方文档，相同的隔离级别名称并不代表完全相同的并发语义。
PostgreSQL
+2

MySQL InnoDB 的 RR 为什么能够防止幻读？

需要区分两种读取方式。

① 快照读（Snapshot Read）

SQL
SELECT * FROM orders WHERE price > 100;

普通 SELECT 使用 MVCC，在同一个 RR 事务中复用一致性快照，因此其他事务新插入并提交的记录不会突然出现在该快照中。

② 当前读（Current Read）

SQL
SELECT * FROM orders
WHERE price > 100
FOR UPDATE;

锁定读、UPDATE 和 DELETE 需要访问可用于当前操作的记录版本。在 RR 下，InnoDB 通常利用 Next-Key Lock 保护扫描到的索引记录及其间隙，阻止其他事务向被保护的范围插入记录。
MySQL Developer Zone
+1

因此：

快照读主要依靠 MVCC 防止幻读。

范围锁定读主要依靠 Next-Key Lock 防止幻读。

混合使用快照读和当前读，可能观察到不同的数据状态，不能简单宣称 RR 下所有查询结果都完全一致。

PostgreSQL 的 RR

PostgreSQL 的 RR 实质上提供 Snapshot Isolation（快照隔离）。

它可以防止传统幻读，但仍然可能出现 Write Skew 等序列化异常。如果需要完整的可串行化保证，应使用 SERIALIZABLE。
PostgreSQL

Oracle 的 SERIALIZABLE

Oracle 没有单独命名为 REPEATABLE READ 的隔离级别。其 SERIALIZABLE 使用事务级一致性视图，并检查写入冲突，行为更接近 Snapshot Isolation，而不能直接等同于 PostgreSQL SSI 所提供的完整可串行化保证。

3.3 SERIALIZABLE 的代价是什么？

不是简单地将所有事务串行执行，而是要求执行结果可以被解释为某种串行顺序。

代价取决于实现：

锁实现：更多锁等待、范围锁、死锁和竞争。

乐观冲突检测：更多冲突跟踪、事务回滚和重试。

高并发热点：尾延迟可能明显增加。

长事务：扩大冲突窗口，增加资源占用。

因此隔离级别越高，不一定意味着性能越差，但在冲突密集型工作负载下，通常需要付出更高的并发控制成本。

4. MVCC：多版本并发控制
4.1 核心直觉

MVCC（Multi-Version Concurrency Control）的思想类似 Git 的版本管理。

当数据发生修改时，不立即彻底销毁旧版本，而是让新旧版本在一段时间内共存。

不同事务根据自己的快照决定应该看到哪个版本。

这样做的主要好处：

读事务不必等待写事务释放行锁，写事务也通常不必等待普通快照读完成。

MVCC 通过存储空间和版本管理成本，换取更高的读写并发能力。

4.2 PostgreSQL：Tuple Versions

PostgreSQL 更新一条记录时，通常会产生一个新的 Heap Tuple（堆元组版本），旧版本暂时保留在堆表中。

简化后的记录结构：

Plain text
Heap Tuple
├── xmin      创建该版本的事务 ID
├── xmax      删除/更新该版本的事务 ID 等信息
├── ctid      元组位置及更新链相关信息
└── data      实际列数据

假设事务 80 插入余额 1000，事务 120 将它修改为 800。

Plain text
旧 Tuple
+----------------------------+
| xmin = 80                  |
| xmax = 120                 |
| balance = 1000             |
+----------------------------+
              |
              v
新 Tuple
+----------------------------+
| xmin = 120                 |
| xmax = 0                   |
| balance = 800              |
+----------------------------+

这里的 xmax = 0 简化表示没有有效的删除标记。实际上，xmax 还可能涉及行锁和 MultiXact，不能仅凭它是否为零判断记录是否有效。

4.3 InnoDB：Undo Log 版本链

InnoDB 采用不同的存储方式。

聚簇索引中的记录主要保存当前版本，历史版本通过 Undo Log 重建。

记录中包含隐藏系统字段：

字段

	

大小

	

用途




DB_TRX_ID

	

6 Bytes

	

最近插入或修改记录的事务 ID




DB_ROLL_PTR

	

7 Bytes

	

指向相关 Undo Record




DB_ROW_ID

	

6 Bytes

	

必要时生成的隐藏行标识

其中 DB_ROW_ID 不是每张表都必须生成的字段。当没有合适的主键或非空唯一索引作为聚簇索引时，InnoDB 才需要生成隐藏行标识。

Plain text
Clustered Index Record
+-----------------------+
| balance = 800         |
| DB_TRX_ID = 120       |
| DB_ROLL_PTR ----------+----+
+-----------------------+    |
                             v
                       Undo Record
                       +-------------------+
                       | previous = 1000   |
                       | old trx_id = 80   |
                       | previous pointer  |
                       +-------------------+

如果当前版本对事务不可见，InnoDB 沿着 Undo 版本链向后查找，直到重建出一个可见版本。

4.4 Snapshot / Read View 如何判断可见性？

数据库不能只根据事务 ID 的大小判断一个版本是否可见。

原因是：事务 ID 的分配顺序与事务提交顺序不一定相同。

例如：

Plain text
Transaction 100: BEGIN ----------- COMMIT
Transaction 101:    BEGIN -- COMMIT

事务 101 虽然 ID 更大，却先提交。

因此快照需要同时记录事务 ID 边界和快照创建时仍在运行的事务集合。

InnoDB Read View

核心字段可以概括为：

字段

	

含义




m_ids

	

创建快照时的活跃读写事务 ID 集合




min_trx_id

	

活跃事务 ID 的下界




max_trx_id

	

创建快照时的未来事务 ID 边界




creator_trx_id

	

创建该 Read View 的事务 ID

不同源码版本中的字段名称有所区别，例如 m_up_limit_id 和 m_low_limit_id。

对于记录版本的事务 ID trx_id，简化判断流程如下：

如果当前记录版本不可见，则沿 Undo Log 查找更早的版本。此处省略删除标记等细节。
PostgreSQL Snapshot

PostgreSQL 快照也有类似的信息：

Plain text
Snapshot
├── xmin    活跃事务 ID 的下界
├── xmax    未来事务 ID 的边界
└── xip[]   创建快照时仍在运行的事务 ID

注意区分：

Tuple 的 xmin/xmax：某个记录版本的创建、更新或删除相关信息。

Snapshot 的 xmin/xmax：判断事务可见性的边界。

虽然字段名称相同，但意义不同。

4.5 完整例子：T1 更新，T2 读取旧版本

初始状态：

SQL
SELECT balance FROM accounts WHERE id = 1;
-- 1000

T2 使用 REPEATABLE READ，并且在 T1 修改前已经建立快照。

MVCC 执行过程
步骤 1 / 5

初始状态

数据库中存在已提交版本 V1，余额为 1000。

上一步
下一步

对应 SQL 交错执行过程：

Step

	

T1

	

T2（RR）




1

		

BEGIN




2

		

SELECT balance → 1000




3

	

BEGIN

	


4

	

UPDATE balance = 800

	


5

		

SELECT balance → 1000




6

	

COMMIT

	


7

		

SELECT balance → 1000




8

		

COMMIT

如果 T2 使用 RC，第 5 步仍然读到 1000，但第 7 步将读到 800。

4.6 RC 与 RR 的本质区别

对于 InnoDB 和 PostgreSQL 的普通一致性读取：

RC：Statement-level Snapshot，语句级快照。

RR：Transaction-level Snapshot，事务级快照。

事务级快照并不一定在执行 BEGIN 时立即创建，通常在第一次需要快照的操作时建立。InnoDB 也可以通过 START TRANSACTION WITH CONSISTENT SNAPSHOT 显式建立一致性快照。

4.7 为什么读不阻塞写？

传统基于锁的实现：

Plain text
Reader: 申请共享锁 S
Writer: 申请排他锁 X
结果：锁冲突，Writer 等待

MVCC：

Plain text
Reader: 读取可见的 V1
Writer: 创建新的 V2
结果：普通读写可以并行

但是 MVCC 并没有消除所有锁。

并发操作

	

一般行为




普通读 vs 普通读

	

不阻塞




普通快照读 vs 写

	

通常不阻塞




写 vs 写（同一行）

	

等待或冲突回滚




SELECT FOR UPDATE vs 写

	

可能阻塞




DDL vs DML

	

可能出现元数据锁或表锁等待

5. MVCC 的代价：历史版本、空间膨胀与长事务

MVCC 并不是免费的。它本质上是一种以空间和后台维护成本换取并发性能的机制。

5.1 Version Bloat（版本膨胀）

假设一个热点账户每秒被更新 1000 次，同时存在一个持续 10 分钟的旧快照。

这段时间内共产生：

1000
×
60
×
10
=
600
,
000
1000×60×10=600,000

次版本修改。

假设每次修改产生 200 Bytes 的额外版本数据，那么累计产生约 120 MB 的历史数据。

这只是用于理解数量级的简化估算，实际空间占用取决于数据库实现、记录大小、索引和垃圾回收进度。

历史版本过多会导致：

磁盘空间占用增加。

Buffer Pool / Shared Buffers 利用率下降。

查询需要检查更多版本。

索引膨胀和额外 I/O。

后台垃圾回收消耗 CPU 和 I/O。

查询尾延迟增加。

5.2 PostgreSQL：VACUUM

PostgreSQL 的 UPDATE 和 DELETE 不会立即物理删除旧 Tuple。

当确定旧版本不再被任何需要它的事务访问时，VACUUM 可以回收这些版本占用的空间。

Plain text
Heap Page

Before VACUUM:
[V1 dead][V2 dead][V3 live][V4 dead]

After VACUUM:
[ free ][ free ][V3 live][ free ]

PostgreSQL 中有三种常见维护机制：

机制

	

作用




VACUUM

	

回收不再需要的版本空间，供后续写入复用




Autovacuum

	

自动执行清理、统计信息更新等维护工作




VACUUM FULL

	

重写表，压缩空间，但需要较强的表锁

普通 VACUUM 通常不会直接将所有回收的空间归还给操作系统。另外，VACUUM 还负责冻结旧事务 ID，防止 Transaction ID Wraparound。
PostgreSQL

5.3 InnoDB：Purge

InnoDB 通过后台 Purge 机制清理不再需要的 Undo 记录和已标记删除的索引记录。

Plain text
Current Record
      |
      v
    Undo V3
      |
      v
    Undo V2
      |
      v
    Undo V1

假设已经不存在需要 V1 和 V2 的快照，Purge 就可以逐步清理相应历史数据。

如果存在旧 Read View，则相关历史版本可能仍然需要保留。

一个重要监控指标是：

SQL
SHOW ENGINE INNODB STATUS;

关注输出中的：

Plain text
History list length

该指标反映尚待清理的 Undo 历史积压情况，并不直接等于历史行版本的数量。长期持续增长可能意味着长事务阻碍清理，或者 Purge 的处理速度跟不上写入速度。
MySQL Developer Zone

5.4 为什么长事务特别危险？

典型的生产事故：

Plain text
10:00  一个报表事务建立 RR 快照
10:01  正常业务持续执行大量 UPDATE
11:00  报表事务仍未提交
12:00  历史版本不断积累
13:00  数据库空间、I/O 压力和延迟上升

即使报表事务是只读事务，只要它持有旧快照，也可能影响整个数据库的垃圾回收。

PostgreSQL 尤其需要关注 idle in transaction 的连接：应用已经不执行 SQL，但事务没有结束，并且可能仍持有快照或锁。

5.5 Snapshot Too Old

不同数据库处理过旧快照的策略不同。

数据库

	

典型行为




MySQL InnoDB

	

保留所需 Undo，可能导致历史版本积压




PostgreSQL

	

保留所需 Tuple，可能导致表膨胀和清理受阻




Oracle

	

所需 Undo 被覆盖后，查询可能报 ORA-01555

Oracle 的经典错误：

Plain text
ORA-01555: snapshot too old

表示数据库无法获得构造旧一致性视图所需的 Undo 数据。
Oracle Documentation

不能认为所有 MVCC 数据库都会在快照过旧时抛出相同错误。

5.6 生产环境需要监控什么？

指标

	

PostgreSQL

	

MySQL InnoDB




长事务

	

pg_stat_activity

	

information_schema.innodb_trx




历史版本积压

	

n_dead_tup 等

	

History list length




后台回收

	

Autovacuum

	

Purge




锁等待

	

pg_locks

	

performance_schema.data_lock_waits




空间膨胀

	

Heap / Index Bloat

	

Undo Tablespace / Table Size

工程实践：保持事务短小，不要在数据库事务内部等待用户输入、远程 HTTP 请求或耗时模型推理。

6. Lost Update（丢失更新）

丢失更新是实际工程中比脏读更加常见、也更加危险的并发问题。

6.1 丢失更新是如何发生的？

假设一个计数器初始值为 100，两个请求同时将它加 1。

应用程序使用 Read-Modify-Write 模式：

Python
Run
x = db.query("SELECT x FROM counters WHERE id = 1")
x = x + 1
db.execute("UPDATE counters SET x = ? WHERE id = 1", x)

在 READ COMMITTED 下，可能出现以下执行顺序：

Step

	

T1

	

T2




1

	

BEGIN

	

BEGIN




2

	

SELECT x → 100

	


3

		

SELECT x → 100




4

	

本地计算 100 + 1

	

本地计算 100 + 1




5

	

UPDATE x = 101

	


6

	

COMMIT

	


7

		

UPDATE x = 101




8

		

COMMIT

两个事务都成功提交了，但其中一次更新丢失。

注意：两次 UPDATE 即使没有同时执行，也会发生丢失更新，因为 T2 使用了之前读取的过期数据。

RC 防止了脏读，却没有自动保证应用层 Read-Modify-Write 的正确性。

6.2 解决方案一：Atomic UPDATE

将计算直接交给数据库完成：

SQL
UPDATE counters
SET x = x + 1
WHERE id = 1;

执行过程：

Plain text
T1: UPDATE x = x + 1   -- 100 → 101
T2: UPDATE x = x + 1   -- 等待 T1 释放写锁
T1: COMMIT
T2: 101 → 102
T2: COMMIT

数据库在 RC 下对同一行的修改进行并发协调，第二次 UPDATE 基于实际可更新的记录执行计算。

优点：简单、网络往返少、锁持有时间通常较短。

缺点：适用于能够直接用 SQL 表达的操作；复杂业务逻辑可能无法用单条 SQL 完成。

**适用场景：**计数器、库存增减、余额增减、额度扣减。

6.3 解决方案二：SELECT ... FOR UPDATE

悲观锁（Pessimistic Locking）。

SQL
BEGIN;

SELECT x
FROM counters
WHERE id = 1
FOR UPDATE;

-- 在应用层计算 new_x

UPDATE counters
SET x = :new_x
WHERE id = 1;

COMMIT;

执行过程：

Plain text
T1: SELECT FOR UPDATE → 100，获得行锁
T2: SELECT FOR UPDATE → 等待
T1: UPDATE x = 101
T1: COMMIT，释放锁
T2: 获得锁，读取 101
T2: UPDATE x = 102
T2: COMMIT

上述过程以 RC 下的典型行为为例。在 PostgreSQL RR 等更高隔离级别下，遇到快照之后的并发更新时也可能发生序列化失败，需要重试。

优点：锁定后可以安全地执行复杂业务计算。

缺点：锁等待、死锁、事务延迟增加。

特别注意：SELECT FOR UPDATE 必须和后续 UPDATE 位于同一个事务中。否则读操作结束后锁已经释放，保护机制失效。

6.4 解决方案三：Optimistic Locking

通过额外的版本号检测并发冲突。

表结构：

SQL
CREATE TABLE counters (
    id BIGINT PRIMARY KEY,
    x BIGINT NOT NULL,
    version BIGINT NOT NULL DEFAULT 0
);

先读取：

SQL
SELECT x, version
FROM counters
WHERE id = 1;

-- x = 100, version = 5

提交更新时验证版本：

SQL
UPDATE counters
SET x = 101,
    version = version + 1
WHERE id = 1
  AND version = 5;

执行过程：

事务

	

执行结果




T1

	

version = 5，更新成功，变为 6




T2

	

version = 5 已不成立，影响行数为 0

T2 必须重新读取最新数据，重新计算，然后重试。

这种机制类似于 CAS（Compare-And-Swap）。

注意：乐观锁不是完全没有数据库锁。实际执行 UPDATE 时，数据库仍然需要锁和内部并发控制；乐观体现在业务不预先锁定数据，而是在写入时验证冲突。

6.5 三种方案如何选择？

方案

	

冲突处理方式

	

优点

	

缺点




Atomic UPDATE

	

数据库内部协调

	

简单、高效

	

业务表达能力有限




悲观锁

	

提前加锁

	

适合复杂事务

	

等待、死锁




乐观锁

	

写入时检查版本

	

低冲突时性能好

	

高冲突时频繁重试

选择优先级：

能用单条原子 SQL 完成，就优先使用 Atomic UPDATE。

多步骤复杂操作且冲突概率高，考虑悲观锁。

冲突概率低，或者无法长时间持有事务，考虑乐观锁。

7. Isolation vs. Locking：隔离语义与实现机制

面试中需要明确区分四个概念。

7.1 Two-Phase Locking（2PL，两阶段锁协议）

2PL 将事务的加锁行为分为两个阶段：Growing Phase（增长阶段）允许获取新锁但不释放锁；Shrinking Phase（收缩阶段）允许释放锁但不能获取新锁。在覆盖所有相关冲突、包括谓词范围的前提下，2PL 可以保证 Conflict Serializability（冲突可串行化）。

Plain text
锁数量
  ^
  |               Lock Point
  |                  *
  |                /   \
  |              /       \
  |            /           \
  |__________/_______________\____> 时间
       Growing       Shrinking
       获取锁          释放锁

Strict 2PL（严格两阶段锁）进一步要求排他锁至少持有到事务提交或回滚，从而避免其他事务访问尚未提交的修改所导致的级联回滚。

主要缺点是锁竞争与死锁。

注意：2PL 是并发控制协议，2PC 是分布式提交协议，二者完全不同。

7.2 Serializable Snapshot Isolation（SSI）

PostgreSQL 的 SSI 建立在 Snapshot Isolation 之上。数据库允许事务使用快照并发执行，同时记录事务之间的读写反依赖关系。当检测到可能形成不可串行化执行的危险依赖结构时，数据库会中止相关事务，使应用重新执行。与传统范围锁不同，PostgreSQL SSI 使用的 SIReadLock 谓词锁主要用于记录依赖，并不直接阻塞普通写入。
PostgreSQL
+1

7.3 Write Skew（写偏斜）：为什么快照隔离不够？

假设医院要求至少有一名医生值班。

Plain text
doctor_id | on_call
----------+--------
Alice     | true
Bob       | true

两名医生分别申请下班。

T1：

SQL
BEGIN;

SELECT COUNT(*)
FROM doctors
WHERE on_call = TRUE;
-- 2，可以下班

UPDATE doctors
SET on_call = FALSE
WHERE doctor_id = 'Alice';

COMMIT;

T2：

SQL
BEGIN;

SELECT COUNT(*)
FROM doctors
WHERE on_call = TRUE;
-- 2，可以下班

UPDATE doctors
SET on_call = FALSE
WHERE doctor_id = 'Bob';

COMMIT;

假设两个事务在对方提交前完成读取。

T1 的快照

Alice 值班

Bob 值班

决定让 Alice 下班

T2 的快照

Alice 值班

Bob 值班

决定让 Bob 下班

两个事务均提交

0 人值班
违反至少有一名医生值班的业务约束

这个结果有三个特点：

没有脏读、不可重复读或幻读。

两个事务修改的是不同记录，没有直接的写写冲突。

最终结果却违反业务不变量。

这就是 Write Skew。

在 PostgreSQL RR 下，两笔事务可能都成功提交；在两个事务均使用 PostgreSQL SERIALIZABLE 的情况下，SSI 会拒绝导致不可串行化结果的执行。

7.4 Serializable 的两种实现思路

维度

	

基于锁的实现

	

SSI




主要策略

	

预防危险并发

	

检测危险并发




读写冲突

	

可能阻塞

	

通常允许继续，必要时回滚




范围保护

	

Range / Predicate Lock

	

谓词读取依赖跟踪




主要成本

	

锁等待、死锁

	

跟踪开销、回滚重试




代表

	

Strict 2PL、InnoDB 锁式机制

	

PostgreSQL SERIALIZABLE

面试标准回答：

SERIALIZABLE 是一种执行结果保证，不是要求物理上串行执行。数据库可以通过严格两阶段锁及范围锁来预防冲突，也可以像 PostgreSQL 一样，通过 MVCC 加 SSI 检测危险的读写依赖，并回滚相关事务来保证可串行化。

8. 实际系统如何选择隔离级别？
8.1 为什么大部分系统使用 RC 或 RR？

因为很多业务并不需要整个数据库事务达到最高隔离级别。

通常可以结合：

MVCC 提供一致性读取。

原子 SQL 保证局部更新正确性。

唯一索引保证记录唯一。

显式加锁保护关键资源。

乐观版本检查检测冲突。

这样能够将更严格的并发控制限制在真正重要的业务操作上。

业务场景

	

推荐起点

	

补充机制




商品信息浏览

	

RC

	

缓存




普通 CRUD

	

RC

	

唯一约束、乐观锁




一致性报表

	

RR

	

控制事务持续时间




库存扣减

	

RC

	

原子条件 UPDATE




电影票座位预订

	

RC

	

行锁、条件 UPDATE、唯一约束




支付和余额扣减

	

RC / 更强隔离

	

原子扣款、账本、幂等




跨行风险限额检查

	

SERIALIZABLE 或显式协调

	

事务重试、统一锁定资源

这里的隔离级别只是设计起点，真正的选择需要根据业务不变量进行验证。

8.2 支付系统中的 Double Spend

假设账户余额为 100 元，同时收到两笔 80 元的支付请求。

错误实现：

SQL
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1;

-- 应用层判断 balance >= 80

UPDATE accounts
SET balance = balance - 80
WHERE id = 1;

COMMIT;

并发过程：

Step

	

T1：支付 80

	

T2：支付 80




1

	

SELECT → 100

	


2

		

SELECT → 100




3

	

余额充足

	

余额充足




4

	

UPDATE → 20

	


5

	

COMMIT

	


6

		

UPDATE → -60




7

		

COMMIT

这里假设数据库没有禁止负余额的约束。

并发支付模拟器
初始余额（元）
每笔支付金额（元）
先读后扣款
原子条件扣款

Transaction 1

支付成功

−¥80

Transaction 2

支付成功

−¥80

最终余额
¥-60
实际支付总额
¥160

 两个请求都通过了旧余额检查，产生超额支付。

8.3 正确方案：Atomic Conditional UPDATE

将余额检查和余额扣减合并为一个原子操作。

SQL
BEGIN;

UPDATE accounts
SET balance = balance - 80
WHERE id = 1
  AND balance >= 80;

-- affected_rows = 1：扣款成功
-- affected_rows = 0：余额不足或账户不存在

-- 仅在扣款成功后写入账本

COMMIT;

当 T1 提交后，余额变成 20。T2 在 RC 下执行实际更新时，余额条件不再成立，因此不能继续扣款。

这说明一个设计原则：

不要将并发敏感的 Check-Then-Act 操作拆成无保护的独立步骤。

此外，可以增加数据库约束作为第二道防线：

SQL
CHECK (balance >= 0)
8.4 Ledger System（账本系统）

真正的金融系统不能只维护一张余额表。

通常还需要：

Plain text
accounts
├── account_id
├── balance
└── version

ledger_entries
├── entry_id
├── transaction_id
├── account_id
├── signed_amount
└── created_at

payment_requests
├── request_id
├── idempotency_key (UNIQUE)
└── status

一次内部转账应当在同一个数据库事务中完成：

Plain text
BEGIN
  ├── 检查幂等键
  ├── 原子扣减付款账户余额
  ├── 增加入款账户余额
  ├── 写入付款方账本记录
  ├── 写入收款方账本记录
  └── 写入支付状态
COMMIT

账本系统还需要维持以下业务不变量：

非授信账户余额不能为负。

同一币种内，一笔复式记账交易的分录金额应当平衡。

同一支付请求不能重复执行。

已提交账本记录不应被随意修改，应通过冲正记录纠错。

资金应当能够被审计和对账。

SERIALIZABLE 不能替代这些业务规则，也不能替代幂等机制。

8.5 Trading Firm 面试中的进阶场景：风险限额

假设一个交易账户的总风险敞口不能超过 $100,000，当前敞口为 $80,000。

两个交易线程同时准备提交新订单：

请求

	

读取当前敞口

	

新增敞口

	

独立检查




Order A

	

$80,000

	

$15,000

	

$95,000，允许




Order B

	

$80,000

	

$15,000

	

$95,000，允许

最终风险敞口达到 $110,000。

如果两个事务只是分别插入不同的订单记录，普通行级写冲突检测不一定能够发现这种错误。

这是一个典型的跨行约束与 Write Skew 问题。

一种可行的设计是将风险额度集中到一条可协调的风险状态记录：

SQL
UPDATE risk_limits
SET used_exposure = used_exposure + 15000
WHERE account_id = 1
  AND used_exposure + 15000 <= max_exposure;

其他方案包括 SERIALIZABLE 加事务重试、锁定统一的账户风险记录，以及专门的单写者风险控制服务。

对于低延迟交易系统，不应简单地对所有业务表使用最高隔离级别，而应该找到必须被串行协调的核心业务状态。

9. 常见误区与面试追问
9.1 十个常见误区

错误理解

	

正确理解




ACID 的一致性等于分布式 CAP 的一致性

	

ACID 关注事务前后的业务约束，CAP 关注分布式读写语义




COMMIT 必须立即将所有数据页写入磁盘

	

WAL 持久化后可以延迟刷脏页




RC 可以防止所有并发错误

	

RC 仍可能出现丢失更新、幻读等异常




RR 一定会出现幻读

	

PostgreSQL 和 InnoDB 的实现均超出了标准的最低要求




RR 就等于 SERIALIZABLE

	

RR 仍可能允许不可串行化的执行结果




MVCC 不需要任何锁

	

写写冲突、锁定读、DDL 等仍需要锁




RR 一定在 BEGIN 时建立快照

	

通常在第一次需要快照的操作时建立




SELECT FOR UPDATE 可以锁住所有满足业务条件的数据

	

保护范围取决于数据库、隔离级别、索引和查询方式




乐观锁不会使用数据库锁

	

实际 UPDATE 仍需要底层并发控制




SERIALIZABLE 意味着所有事务逐个运行

	

允许并行执行，只要求成功提交结果等价于串行执行

9.2 高频面试追问

面试问题

	

一句话回答




MySQL 和 PostgreSQL 的 RR 一样吗？

	

不一样；两者快照读都能防止传统幻读，但锁定读、并发更新和冲突处理语义不同。




MVCC 是一种隔离级别吗？

	

不是，它是一种实现并发控制和版本可见性的机制。




RC 和 RR 的核心区别是什么？

	

在典型 MVCC 实现中，RC 使用语句级快照，RR 使用事务级快照。




Undo Log 和 Redo Log 有什么区别？

	

Undo 用于回滚和构造历史版本，Redo 用于崩溃后的数据修改恢复。




为什么不能只用事务 ID 判断可见性？

	

因为事务 ID 分配顺序不等于提交顺序。




事务可以读取自己的未提交数据吗？

	

可以，通常称为 Read Your Own Writes，不属于脏读。




MVCC 能防止丢失更新吗？

	

不一定，取决于隔离级别、数据库实现和更新方式。




写偏斜和丢失更新有什么区别？

	

丢失更新通常涉及同一数据被覆盖，写偏斜可以发生在不同记录之间。




只读事务会影响数据库性能吗？

	

会，长时间持有的旧快照可能阻碍历史版本回收。




死锁如何处理？

	

数据库通常检测死锁并回滚受害事务，应用应处理错误并适当重试。




如何降低死锁概率？

	

固定加锁顺序、缩短事务、减少锁范围、使用合适索引。




SELECT FOR UPDATE 可以锁住不存在的记录吗？

	

InnoDB RR 可能通过 Gap Lock 保护相应间隙；PostgreSQL 普通行锁不会锁住不存在的行。




Serializable 会不会出现事务失败？

	

会，锁式实现可能发生死锁，SSI 可能发生序列化失败。




序列化失败后应该重试哪部分？

	

通常重新执行整个事务，包括之前的读取和业务判断。




2PL 和 2PC 有什么区别？

	

2PL 保证并发隔离，2PC 协调多个参与者的原子提交。

9.3 面试自测
数据库面试练习 · 1/5
答对 0 题

两个 RR 事务都读取相同快照，然后分别更新不同的行，导致跨行业务约束被破坏。这是什么异常？

A. Dirty Read
B. Lost Update
C. Write Skew
D. Non-repeatable Read
上一题
下一题
10. 与其他数据库和系统设计知识的联系
10.1 Indexes：为什么间隙锁与 B+ Tree 有关？

InnoDB 的行级锁实际上作用在索引记录上，而 Gap Lock 保护索引记录之间的间隙。

假设 B+ Tree 的叶子节点中存在以下索引键：

Plain text
10, 20, 30, 40

三种锁的区别：

Record Lock（记录锁）

锁住索引记录 20

Gap Lock（间隙锁）

阻止向 (10, 20) 插入新索引记录

Next-Key Lock（临键锁）

Record Lock + Gap Lock，保护 (10, 20]

完整的 Next-Key Lock 区间可表示为：

Plain text
(-∞, 10]
(10, 20]
(20, 30]
(30, 40]
(40, +∞)

这正是有序 B+ Tree 索引能够支持范围锁定的原因。
MySQL Developer Zone

为什么索引不仅影响查询性能，还影响并发性能？

考虑：

SQL
SELECT *
FROM orders
WHERE price BETWEEN 100 AND 200
FOR UPDATE;

如果存在合适的 price 索引，数据库可以定位相关索引范围并进行锁定。

如果没有合适索引，InnoDB 可能需要扫描大量聚簇索引记录，并在 RR 下锁定远超业务目标的记录或范围，严重影响其他事务。

这并不一定意味着数据库将行锁升级成了表锁，而可能只是扫描并锁定了大量索引记录。

补充规则：

完整唯一索引的等值查询，命中已有记录时通常只需要 Record Lock。

非唯一索引的范围锁定读通常需要 Next-Key Lock。

RC 下通常禁用普通搜索和扫描的 Gap Lock，但外键检查、重复键检查等存在例外。

因此，索引设计同时影响查询成本、加锁范围、死锁概率和事务吞吐量。

10.2 Local Transactions vs. Distributed Transactions

本地数据库事务可以保证一个数据库事务范围内的 ACID，但微服务通常涉及多个独立数据库或外部系统。

例如电影票预订：

Plain text
Booking Service
       |
       +---- Seat Inventory DB
       |
       +---- Order DB
       |
       +---- External Payment Gateway

一个本地 BEGIN ... COMMIT 无法直接保证三个独立系统共同提交。

机制

	

一句话理解

	

主要代价




2PC（Two-Phase Commit）

	

协调多个事务参与者先准备，再共同提交或回滚

	

协调成本、故障期间可能阻塞




Transactional Outbox

	

将业务数据与待发送事件写入同一个本地事务，再异步可靠投递

	

最终一致性、重复消息处理




Saga

	

将分布式业务拆成多个本地事务，失败时执行补偿操作

	

补偿复杂、中间状态可见

Outbox 和 Saga 都不等于跨服务的完整 ACID 事务。它们通常需要幂等、重试、状态机及对账机制配合。

11. 知识结构总览
12. 面试前一分钟速记

核心概念

	

必须记住的内容




ACID

	

原子性、一致性、隔离性、持久性




WAL

	

日志先于对应数据页持久化




三种读异常

	

脏读、不可重复读、幻读




RC

	

语句级快照




RR

	

事务级快照




MVCC

	

保留历史版本，通过快照判断可见性




InnoDB

	

Undo Log + Read View




PostgreSQL

	

Heap Tuple + xmin/xmax




垃圾回收

	

InnoDB Purge / PostgreSQL VACUUM




Lost Update

	

原子 UPDATE、悲观锁、乐观锁




Write Skew

	

不同记录的更新共同破坏业务约束




Next-Key Lock

	

Record Lock + Gap Lock




2PL

	

两阶段锁协议




SSI

	

快照隔离 + 危险读写依赖检测




SERIALIZABLE

	

执行结果等价于某种串行顺序




2PC

	

分布式原子提交协议

最值得记住的三句话：

Isolation defines correctness. MVCC improves concurrency. WAL enables durability and crash recovery.

隔离级别定义正确性边界，MVCC 提升并发能力，WAL 支持持久性与崩溃恢复。

对于交易系统和支付系统，最终需要保证的是业务不变量，而不仅仅是数据库没有出现经典的三种读异常。

13. 官方参考资料与 Wiki 关联页面

官方参考资料：

文档

	

推荐阅读内容




PostgreSQL — Transaction Isolation

	

RC、RR、Serializable、Write Skew




PostgreSQL — Routine Vacuuming

	

版本膨胀、VACUUM、事务 ID




MySQL — Transaction Isolation Levels

	

InnoDB 四种隔离级别




MySQL — InnoDB Locking

	

Record、Gap、Next-Key Lock




MySQL — Consistent Nonlocking Reads

	

快照读与当前读的区别




PostgreSQL — SSI

	

可串行化快照隔离实例




Oracle — Data Concurrency and Consistency

	

Undo、一致性读与隔离语义

建议在 Wiki 中建立以下双向知识关联：

Plain text
Databases
├── Relational Databases & SQL
├── Indexes & B+ Trees
├── Transactions, Isolation & MVCC  ← 本章
├── Database Storage & WAL
├── Query Execution & Optimization
└── Distributed Databases
    ├── Replication
    ├── Sharding
    └── Distributed Transactions

System Design
├── Cinema Ticket Booking System
├── Payment & Ledger System
└── Trading & Risk Management System

Operating Systems
├── Locks & Synchronization
├── Deadlock
└── Disk I/O & Page Cache

本文采用 InnoDB 和 PostgreSQL 作为主要实现模型，Oracle 作为隔离语义的对照。SQL 交错执行示例用于说明机制，未在实际数据库实例中运行；具体复现结果需要结合数据库版本、隔离级别、索引结构和事务配置判断。