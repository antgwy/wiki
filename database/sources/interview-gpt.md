<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c203b-bcf4-83ea-8baa-99096be6fadd -->

数据库面试高频 15 问：Database Interview Q&A

这篇笔记以互联网大厂、Trading Firm、金融科技公司的 Software Engineer 技术面试为目标。重点不是背诵数据库定义，而是能够解释底层机制、推导性能瓶颈、分析并发场景，以及做出合理的工程决策。

保留原定的全部 15 道题，不做替换。关系型数据库默认以 MySQL InnoDB 为参考实现，涉及 PostgreSQL 时单独指出差异。最后五道题额外提供面试陷阱（Trap）。

难度

	

题号

	

考察内容




基础

	

Q1–Q3

	

SQL 执行、B+ 树、索引结构




进阶

	

Q4–Q5

	

索引设计与查询优化




核心

	

Q6–Q10

	

MVCC、事务、锁、并发控制




深入

	

Q11–Q13

	

Redis、缓存一致性、性能排查




系统设计

	

Q14–Q15

	

分库分表、订单与金融账本

每道题的参考回答按照约 60–90 秒的口述长度设计。涉及 SQL、图示和计算的部分可以作为白板补充。

Part I：SQL 执行与索引
Q1. 一条 SQL 查询从提交到返回结果，经历了什么？索引在哪个阶段发挥作用？

Interviewer: Walk me through what happens when a SQL query is executed. Where do indexes come into play?

参考回答：

我会把 SQL 执行分成三个核心阶段：解析、优化和执行。

首先，客户端通过连接将 SQL 发送给数据库。解析器进行词法、语法分析，生成语法树，并完成表名、字段名等语义解析。

然后，优化器根据表的统计信息、索引、数据分布以及查询条件，估算不同执行计划的成本。例如选择全表扫描还是索引扫描，选择哪个索引，以及多张表按照什么顺序进行 JOIN。

最后，执行器按照执行计划调用存储引擎接口。对于 InnoDB，存储引擎负责访问 B+ 树、Buffer Pool、磁盘数据页，并处理事务可见性和必要的锁。

例如：

SQL
SELECT name FROM users WHERE id = 10086;

假设 users 有 1 亿条记录，id 是主键。优化器可以选择主键索引点查，存储引擎沿 B+ 树访问大约 3–4 层，而不是扫描 1 亿条记录。如果相关页面已经在 Buffer Pool 中，甚至不需要访问磁盘。

所以，索引在优化阶段参与执行计划选择，在执行阶段真正用于定位数据。

高频追问： 如何知道数据库实际选择了哪个索引？

一句话回答： 使用 EXPLAIN 查看估算执行计划，使用 EXPLAIN ANALYZE 查看实际执行行数、循环次数和耗时，判断估算与真实执行是否存在偏差。

Q2. 为什么数据库索引使用 B+ 树，而不是哈希表或者普通二叉搜索树？

Interviewer: Why do databases use B+ trees instead of hash tables or binary search trees for disk-based indexes?

参考回答：

关键是磁盘数据库优化的目标不是单纯减少比较次数，而是减少数据页访问次数。

普通二叉搜索树每个节点最多有两个子节点，即使完全平衡，1 亿个元素也需要大约 27 层。如果节点分布在不同磁盘页上，随机 I/O 成本就会很高。

B+ 树是多路平衡搜索树，一个节点通常对应一个数据页。InnoDB 默认页大小是 16 KiB，内部节点主要存储索引键和子页指针，因此一个节点可以拥有数百甚至上千个子节点，显著降低树高。

假设每个内部节点的扇出为 1000，每个叶子页存储 100 条记录：

2 层：1000 × 100 = 10 万条记录。

3 层：1000² × 100 = 1 亿条记录。

4 层：1000³ × 100 = 1000 亿条记录。

这意味着 1 亿行的表在理想情况下只需要三层，实际树高取决于键长度、行大小和页面填充率。

哈希表虽然适合等值查询，但不天然支持有序范围扫描、前缀查询和排序。B+ 树的叶子节点按键排序并相互链接，找到范围起点后就可以沿叶子层顺序读取。

所以 B+ 树兼顾了点查询、范围查询、有序访问和较低的 I/O 成本。

平衡二叉树 · 1 亿元素
约 27 层
B+ 树 · 示例扇出 1000
约 3–4 层

高频追问： 为什么是 B+ 树而不是 B 树？

一句话回答： B+ 树把记录集中在叶子节点，使内部节点具有更大的扇出，并通过有序叶子链表实现高效范围扫描。

Q3. 什么是聚簇索引、二级索引和覆盖索引？

Interviewer: Explain clustered indexes, secondary indexes, and covering indexes in InnoDB.

参考回答：

在 InnoDB 中，表本身就是一棵聚簇索引 B+ 树。通常以主键作为索引键，其叶子节点存储完整的行记录。

二级索引则是独立的 B+ 树，叶子节点主要存储二级索引键和对应的主键值。

例如 users 表有主键 id，以及 email、name、age 字段，我们在 email 上建立二级索引。

如果查询：

SQL
SELECT age FROM users WHERE email = 'a@test.com';

数据库首先通过 email 索引找到 id，然后再通过 id 查询聚簇索引，才能获得 age。这个过程称为回表（Bookmark Lookup）。

假设两棵树都是三层，那么一次查询可能涉及两次树遍历，即大约六次逻辑页面访问。当然，根节点和热点页面通常已经缓存在内存里，不代表一定发生六次物理磁盘 I/O。

而如果我们只查询 email 和 id，二级索引本身就已经包含所有需要的数据，这就是覆盖索引（Covering Index）。

覆盖索引的主要价值是避免不必要的回表，特别适合高频查询和需要扫描大量结果的查询。

高频追问： 为什么推荐使用较短的主键？

一句话回答： 因为 InnoDB 的二级索引需要保存主键值，过长的主键会放大所有二级索引的存储、缓存和 I/O 开销。

Part II：索引设计与查询优化
Q4. 联合索引 (a,b,c)，哪些查询可以使用它？

Interviewer: Given a composite index on (a,b,c), tell me which of these queries can use the index and why.

参考回答：

联合索引可以理解为按照 a、b、c 依次进行字典序排序。

先按照 a 排序，a 相同时按照 b 排序，a 和 b 都相同时再按照 c 排序。

这决定了数据库最容易利用连续的最左侧字段进行索引定位。

例如下面的索引记录：

Plain text
(a, b, c)

(1, 1, 1)
(1, 1, 2)
(1, 2, 1)
(1, 2, 3)
(2, 1, 1)
(2, 1, 2)
(2, 2, 1)

如果查询 a=1 AND b=2，符合条件的记录是连续的，可以直接定位。

但如果只有 b=1，这些记录分散在不同的 a 分组里，就无法通过常规最左前缀查找直接定位到一个连续区间。

如果遇到范围条件，例如 a=1 AND b>2 AND c=3，通常可以利用 a、b 确定扫描区间，c 则用于进一步过滤，例如通过 Index Condition Pushdown 减少回表。

因此我会区分三个概念：索引定位、索引层过滤，以及覆盖索引。后面的字段无法缩小常规查找区间，不代表整个索引或者后面的字段完全失效。

现场判断题：

联合索引 (a,b,c) 自测

显示全部

1. {c[0]}

2. {c[0]}

3. {c[0]}

4. {c[0]}

5. {c[0]}

6. {c[0]}

7. {c[0]}

8. {c[0]}

高频追问： WHERE a=1 AND b IN (2,3) AND c=4 能用到 c 吗？

一句话回答： 可以，优化器可能将 IN 展开为多个等值查找范围，因此不能简单地认为所有范围形式的条件都会截断后续索引字段。

Q5. 为什么明明建了索引，MySQL 却不使用？

Interviewer: You created an index, but MySQL still performs a full table scan. Why?

参考回答：

我会先判断是索引无法有效定位数据，还是索引可以使用，但优化器认为使用它更贵。

第一类属于查询可索引性问题，也叫 Sargability。例如对索引字段使用普通函数、某些隐式类型转换、前导通配符，或者没有满足联合索引的最左前缀。

例如：

SQL
-- 普通 created_at 索引难以直接用于范围定位
SELECT * FROM orders
WHERE DATE(created_at) = '2026-11-29';

-- 改写为可索引的范围条件
SELECT * FROM orders
WHERE created_at >= '2026-11-29'
  AND created_at <  '2026-11-30';

第二类属于成本问题。假设一张表有 100 万行，而 status=1 匹配了 80 万行。如果 status 是非覆盖的二级索引，数据库需要扫描大量索引记录并进行大量回表。此时顺序扫描聚簇索引可能反而更便宜。

此外，统计信息过期、数据分布倾斜，以及字段之间的相关性，也可能让优化器错误估算成本。

我的排查方式是先看 EXPLAIN ANALYZE，比较估算行数和实际行数，然后检查 SQL、索引结构和统计信息，而不是直接使用 FORCE INDEX。

常见场景

	

原因或处理方式




YEAR(created_at)=2026

	

改成时间范围，或使用合适的函数索引




LIKE '%abc'

	

普通 B+ 树无法有效前缀定位




VARCHAR 字段与数字比较

	

可能发生列侧隐式类型转换




联合索引缺少首列

	

无法常规前缀定位，存在 skip scan 等例外




返回表中 80% 的记录

	

全表扫描可能更便宜




统计信息不准确

	

检查并更新统计信息

高频追问： OR 一定会导致索引失效吗？

一句话回答： 不一定，MySQL 可以使用 Index Merge 等执行计划，是否使用取决于每个分支的索引条件和整体成本。

Part III：事务、MVCC 与并发控制
Q6. 向一个聪明的实习生解释 MVCC。

Interviewer: Explain MVCC to a smart intern. How can readers and writers avoid blocking each other?

参考回答：

MVCC 是 Multi-Version Concurrency Control，多版本并发控制。核心思想是不要求所有事务都读取同一个最新版本，而是让每个事务根据自己的快照读取对自己可见的数据版本。

在 InnoDB 中，记录包含事务 ID 和指向 Undo Log 的回滚指针。当事务更新一行数据时，数据库通过 Undo Log 保存重建旧版本所需的信息，形成版本链。

假设账户余额最初是 100，事务 T1 将其修改为 80，但还没有提交。此时事务 T2 执行普通 SELECT。

T2 根据自己的 Read View 判断 T1 的修改不可见，于是沿着 Undo Log 版本链找到旧版本 100，不需要等待 T1 释放写锁。

在 READ COMMITTED 下，每次一致性读通常会创建新的 Read View，因此 T1 提交以后，T2 再次查询可以看到 80。

在 InnoDB REPEATABLE READ 下，事务通常在第一次一致性读时建立 Read View，之后继续使用这个快照，所以即使 T1 提交，T2 的普通 SELECT 仍然可以读到 100。

MVCC 主要解决读写之间的阻塞问题，但两个事务同时修改同一行仍然需要写锁协调。

示例中事务 101 尚未提交，事务 90 已经提交且对 T2 可见。

高频追问： Undo Log 什么时候可以清理？

一句话回答： 当历史版本不再被任何活跃快照或其他必要的事务操作依赖时，Purge 线程才能清理它，因此长事务可能造成历史版本持续积累。

Q7. 四种事务隔离级别分别解决什么问题？MySQL 和 PostgreSQL 有什么区别？

Interviewer: Explain the four isolation levels, their anomalies, and the differences between MySQL and PostgreSQL.

参考回答：

事务隔离级别控制一个事务能够观察到其他并发事务的哪些修改，以及数据库如何协调这些并发操作。

首先区分三个经典异常。

脏读是读到了其他事务尚未提交的数据。例如 T1 将余额从 100 改成 80，T2 读到 80，但 T1 最后回滚了。

不可重复读是同一个事务两次读取同一条记录，由于其他事务提交修改，分别读到了 100 和 80。

幻读则针对一个查询谓词的结果集合。例如两次查询 amount>100 的订单，第一次有 5 条，第二次因为其他事务插入了新记录而变成 6 条。

SQL 标准定义了四种隔离级别，但不同数据库的具体实现可以提供比标准更强的保证。

InnoDB 默认使用 REPEATABLE READ，通过 MVCC 保证普通一致性读的快照稳定，并通过 Next-Key Lock 等机制保护锁定读涉及的索引范围。

PostgreSQL 默认是 READ COMMITTED，它的 REPEATABLE READ 基于事务级快照，也可以避免普通快照读中的幻读，但仍可能发生 Write Skew，即写偏斜。

最高级别 SERIALIZABLE 要保证并发事务的最终效果等价于某种串行执行顺序。它不一定真的让事务逐个执行，但通常会增加阻塞、冲突检测或事务重试成本。

SQL 标准规定的最低隔离保证：

隔离级别	脏读	不可重复读	幻读


Read Uncommitted

	

允许

	

允许

	

允许




Read Committed

	

禁止

	

允许

	

允许




Repeatable Read

	

禁止

	

禁止

	

允许




Serializable

	

禁止

	

禁止

	

禁止

允许表示该隔离级别的标准最低保证不排除这种异常，并不代表所有数据库一定会发生。

数据库实现差异：

特性

	

MySQL InnoDB

	

PostgreSQL




默认隔离级别

	

RR

	

RC




READ UNCOMMITTED

	

支持脏读

	

实际按照 RC 执行




RC 快照

	

语句级

	

语句级




RR 快照

	

通常首次一致性读建立

	

首次非事务控制语句建立




RR 防止快照读幻读

	

MVCC

	

Snapshot Isolation




范围锁定机制

	

Gap / Next-Key Lock

	

不使用 InnoDB 式间隙锁




SERIALIZABLE

	

主要基于锁

	

SSI 可串行化快照隔离




序列化冲突处理

	

可能等待或回滚

	

可能抛出序列化失败，需要重试

高频追问： 为什么 REPEATABLE READ 不等于 SERIALIZABLE？

一句话回答： 快照稳定并不保证多个事务共同维护的业务约束始终成立，例如两个医生分别看到对方值班，然后各自取消值班，最终无人值班，这就是写偏斜。

Q8. 如何防止 Lost Update（丢失更新）？

Interviewer: Two concurrent requests update the same account balance. How do you prevent a lost update?

参考回答：

丢失更新通常发生在应用程序的 Read-Modify-Write 流程中。

假设余额为 100，两个事务都读取了 100。T1 在应用层计算扣除 20，得到 80；T2 计算扣除 30，得到 70。如果两个事务分别将计算结果写回数据库，最终余额可能是 70，而不是正确的 50。

数据库即使对 UPDATE 加了写锁，也不一定知道应用层传入的 70 是基于一个过期值计算出来的。

我会根据业务场景选择三种方案。

第一种是原子 SQL，直接让数据库执行 balance=balance-amount，避免应用层基于旧值计算。

第二种是悲观锁，在同一事务中先使用 SELECT FOR UPDATE 锁定记录，再读取、计算和更新。

第三种是乐观锁，通过 version 字段进行 Compare-and-Set。如果版本不匹配，说明数据已经被其他事务修改，本次更新失败，需要重新读取或者向上层返回冲突。

对于账户扣款，我通常优先考虑带业务条件的原子更新，并通过受影响行数判断结果。

两个事务分别扣款 20 和 30

错误：应用层覆盖写

正确：原子更新

方案一：原子更新

SQL
UPDATE accounts
SET balance = balance - 20
WHERE id = 1 AND balance >= 20;

检查受影响行数是否等于 1。

方案二：悲观锁

SQL
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;

-- 应用层检查余额并计算

UPDATE accounts
SET balance = balance - 20
WHERE id = 1;

COMMIT;

方案三：乐观锁

SQL
UPDATE accounts
SET balance = 80,
    version = version + 1
WHERE id = 1 AND version = 5;

如果受影响行数为 0，则当前版本已经发生变化，不能继续使用原来的计算结果。

高频追问： 高并发场景一定应该使用乐观锁吗？

一句话回答： 不一定，乐观锁适合低冲突场景；对于高冲突热点账户，大量失败重试可能比短事务悲观锁或串行化处理更加昂贵。

Q9. 什么是 Record Lock、Gap Lock 和 Next-Key Lock？

Interviewer: Suppose an index contains 10, 20, and 30. Draw the exact ranges locked by different queries.

参考回答：

InnoDB 的行锁本质上是索引记录锁。它不只是锁定抽象意义上的某一行，而是根据实际访问的索引记录和范围来加锁。

Record Lock 锁定已有的索引记录，例如锁定 id=20，但不锁定它前面的间隙。

Gap Lock 锁定两个索引记录之间的空隙，主要用于阻止其他事务在这个区间插入新记录。例如锁定 (20,30)，就会阻止插入 25。

Next-Key Lock 是 Record Lock 和其前方 Gap Lock 的组合，例如 (10,20]，既保护索引记录 20，又阻止在 10 和 20 之间插入数据。

假设当前隔离级别为 InnoDB REPEATABLE READ，id 是唯一主键，索引包含 10、20、30。

如果执行 WHERE id=20 FOR UPDATE，因为是已存在记录的唯一索引等值查询，通常只需要锁住 20。

如果执行 WHERE id=25 FOR UPDATE，25 不存在，就需要保护其应该插入的间隙 (20,30)。

如果执行 WHERE id>15 FOR UPDATE，则需要保护符合条件的索引记录、相关间隙以及最大值后面的范围，以防止新插入记录改变锁定查询的结果。

InnoDB 加锁范围演示
Record
Gap
Next-Key

WHERE id = 20 FOR UPDATE

锁定记录
禁止插入的间隙

Record Lock — 记录锁

其他事务不能更新或删除记录 20，但通常可以在相邻间隙插入 15 或 25。

完整的 Next-Key 区间划分：

Plain text
(-∞, 10]
(10, 20]
(20, 30]
(30, +∞)

上述范围按照给定的主键索引扫描场景推导。实际锁范围还与隔离级别、索引唯一性、执行计划有关，可以通过 performance_schema.data_locks 验证。

高频追问： READ COMMITTED 下还有 Gap Lock 吗？

一句话回答： 常规搜索和索引扫描通常不使用 Gap Lock，但外键约束检查和重复键检查等场景仍可能使用间隙相关的锁。

Q10. 数据库死锁如何产生、检测和预防？

Interviewer: Show me a database deadlock. How does InnoDB detect it, and what would you look for in a code review?

参考回答：

死锁是多个事务形成循环等待，任何一个事务都无法继续执行。

例如账户转账，事务 T1 先锁住账户 A，再尝试锁账户 B；与此同时，事务 T2 先锁住 B，再尝试锁 A。

此时 T1 持有 A 并等待 B，T2 持有 B 并等待 A，形成循环。

InnoDB 默认开启死锁检测，通过事务之间的等待关系构建 Wait-for Graph。如果检测到循环，就选择一个事务作为牺牲者并回滚，释放锁，让另一个事务继续执行。通常倾向于回滚修改数据量较小的事务，但不能依赖固定的牺牲者选择顺序。

在代码审查中，我主要检查四件事：多个资源是否按照固定顺序加锁、事务中是否包含耗时网络调用、SQL 是否因为缺少索引而扩大锁定范围，以及应用是否正确处理死锁异常。

例如账户转账可以规定始终按照 account_id 从小到大锁定两个账户，而不按照付款方和收款方的业务顺序加锁。

此外，应用需要能够对死锁失败的完整事务进行有限次数的重试，并保证重试不会重复产生业务副作用。

最小复现脚本：

Session A

	

Session B




BEGIN;

	

BEGIN;




锁定账户 1

	
	

锁定账户 2




尝试锁定账户 2，等待

	
	

尝试锁定账户 1，形成死锁

SQL
-- Session A
SELECT * FROM accounts
WHERE id = 1 FOR UPDATE;

-- Session B
SELECT * FROM accounts
WHERE id = 2 FOR UPDATE;

-- Session A: blocked
SELECT * FROM accounts
WHERE id = 2 FOR UPDATE;

-- Session B: deadlock detected
SELECT * FROM accounts
WHERE id = 1 FOR UPDATE;

高频追问： 如何定位生产环境中最近发生的死锁？

一句话回答： 使用 SHOW ENGINE INNODB STATUS 查看最近一次检测到的死锁，结合 performance_schema.data_locks、data_lock_waits 和业务 SQL 日志分析实时锁等待。

Part IV：Redis、缓存一致性与性能排查
Q11. Redis 和 MySQL 有什么区别？什么时候 Redis 是错误的选择？

Interviewer: Redis is much faster than MySQL. Why not just store everything in Redis?

参考回答：

Redis 和 MySQL 的区别不仅是速度，而是它们解决的问题不同。

Redis 主要提供基于内存的数据结构访问，适合低延迟、高吞吐的简单操作。MySQL 则提供关系模型、复杂查询、事务隔离、约束和持久化的数据管理能力。

典型情况下，同机房 Redis 请求可能只需要 0.1–1 ms，MySQL 简单索引查询可能需要 1–10 ms，涉及磁盘扫描的复杂查询可能超过 100 ms。这些是数量级参考，不是固定的性能保证。

但 Redis 的内存成本更高。例如有 1 亿条记录，每条有效数据 1 KB，仅原始数据就需要约 100 GB 内存，还没有计算对象、键、哈希表、内存碎片和复制开销。

Redis 虽然支持 RDB、AOF、MULTI/EXEC 和 Lua，但 Redis 事务没有传统关系型数据库那样的通用事务回滚机制，持久化和异步复制也可能存在数据丢失窗口。

因此对于 Session、限流计数器、排行榜、热点数据缓存，我会优先考虑 Redis。

对于金融账本、订单状态、账户余额等要求持久性、审计能力和严格业务约束的数据，我会优先使用事务型数据库作为事实来源。Redis 可以加速访问，但不能默认承担最终正确性责任。

典型访问延迟数量级
对数尺度，每向右移动一格约慢 10 倍
实际延迟受到网络 RTT、缓存命中率、数据大小、并发负载和存储设备影响。

高频追问： Redis 的 Lua 脚本不是可以保证原子性吗？

一句话回答： Lua 可以保证脚本执行期间不被其他命令交错执行，但不等于提供关系型数据库的事务回滚、跨系统一致性和同步持久化保证。

面试陷阱（Trap）：

Redis 完全在内存里，所以一定比 MySQL 快，而且使用 AOF 就能保证数据绝对不丢失。

错误原因：Redis 也有网络开销、大 Key 阻塞、持久化开销和故障转移风险。AOF 的 everysec 策略在某些崩溃场景下可能损失约一秒的数据，异步复制还存在独立的数据丢失风险。

Q12. 缓存显示 99，数据库显示 100，如何设计缓存一致性？

Interviewer: Your cache says 99, but the database says 100. Walk me through your consistency design.

参考回答：

我首先会明确数据库是 Source of Truth，Redis 是派生的加速层，然后确认业务可以接受多长时间的不一致。

对于普通商品信息，我会使用 Cache Aside 模式。读请求先查缓存，未命中再查询数据库，并将结果写入缓存，同时设置 TTL。

写请求先更新数据库并提交事务，成功后删除缓存，而不是直接更新缓存。删除比更新更容易避免多个写请求因为网络延迟和执行顺序不同而覆盖成旧版本。

不过这仍然不是强一致性方案。

例如数据库成功更新为 100，但删除 Redis 的请求失败，此时 Redis 会继续返回旧值 99。

我的处理方式是在数据库事务中同时写入一条 Outbox 事件，提交以后通过可靠的异步消费者重试缓存失效操作。也可以使用基于 Binlog 的 CDC 机制实现失效通知。

同时设置合理 TTL，例如普通商品信息设置 60 秒，降低异常情况下旧数据长期存在的风险。

对于资金余额、库存扣减和下单校验等关键操作，我不会使用普通缓存作为最终决策依据，而是直接在权威数据库中执行原子操作。

缓存一致性需要根据业务选择：允许短暂不一致的场景追求高性能；不允许错误决策的场景必须依赖权威状态。

Cache Aside 标准流程：

上半部分是缓存未命中的读取流程，下半部分是写入并使缓存失效的流程。

高级追问场景：即使先更新数据库再删除缓存，仍然可能不一致吗？

时序

	

读请求 R

	

写请求 W

	

缓存值




T1

	

缓存未命中

		

无




T2

	

从 DB 读取 99

		

无




T3

	

暂停执行

	

更新 DB 为 100 并提交

	

无




T4

		

删除缓存

	

无




T5

	

将旧值 99 写入缓存

		

99

这是典型的 stale cache refill（旧值回填）竞争条件。

可以使用带版本号的缓存写入、保留版本栅栏的 CAS 机制、读写协调、再次失效以及 TTL 等方式降低风险。其中版本控制必须能够识别已经发生的更新，不能只在缓存存在时比较版本。

缓存三大故障模式也要能够快速区分：

问题

	

本质

	

标准解决方案




缓存穿透 Penetration

	

查询不存在的数据

	

Bloom Filter、缓存空值




缓存击穿 Breakdown

	

单个热点 Key 失效

	

Singleflight、互斥重建、逻辑过期




缓存雪崩 Avalanche

	

大量 Key 同时失效或缓存服务故障

	

TTL 随机化、多级缓存、限流降级

高频追问： 延迟双删能不能彻底保证一致性？

一句话回答： 不能，它只能在特定延迟假设下减少旧值回填的概率，无法覆盖无界网络延迟、进程暂停和删除失败等所有情况。

面试陷阱（Trap）：

先更新 MySQL，再删除 Redis，就可以保证两个系统强一致。

错误原因：MySQL 和 Redis 是两个独立系统，数据库提交与缓存失效不是原子操作，而且存在并发回填、消息延迟和操作失败等问题。

Q13. 一张 5 亿行的表查询越来越慢，你的排查顺序是什么？

Interviewer: A production table has 500 million rows and queries are getting slower. What do you investigate, and in what order?

参考回答：

我不会直接建议分库分表，因为 5 亿行本身并不能说明数据库已经达到扩展极限。首先需要确认瓶颈是什么。

第一步，我会定位具体慢 SQL，通过 Slow Query Log、Performance Schema 和监控系统确认查询指纹、调用频率、P95/P99 延迟，以及是否集中发生在某个时间段。

第二步，使用 EXPLAIN 和受控的 EXPLAIN ANALYZE 检查执行计划，重点比较扫描行数和返回行数、索引选择、回表次数、JOIN 顺序、临时表以及排序开销。

例如一条查询扫描了 1000 万行，却只返回 20 行，扫描放大率是 50 万倍，这就提示可能存在严重的索引或查询设计问题。

第三步，检查索引和 SQL。判断是否缺少合适的联合索引，是否存在不可索引表达式、低效深分页、过多回表，或者统计信息过期。

第四步，检查数据库运行状态，包括 CPU、磁盘 I/O、Buffer Pool 命中率、连接池、锁等待、长事务和复制延迟。

最后才考虑架构层面的解决方案，例如归档冷数据、读写分离、分区表、增加资源或者分库分表。

我的原则是先定位查询层和资源层的瓶颈，再决定是否需要改变架构。

生产环境排查顺序

确认问题范围

P50/P95/P99、QPS、错误率、单条 SQL 还是全库变慢

找到高影响慢 SQL

Slow Query Log、SQL Digest、累计耗时、调用次数

检查实际执行计划

EXPLAIN ANALYZE、actual rows、loops、扫描放大

优化查询与索引

联合索引、覆盖索引、统计信息、分页方式

定位资源与并发瓶颈

CPU、IOPS、Buffer Pool、锁等待、长事务、连接池

进行架构级扩展

冷热分离、读副本、分区、垂直扩容、水平分片

具体案例：深分页优化

原始查询：

SQL
SELECT id, user_id, created_at
FROM orders
ORDER BY id
LIMIT 10000000, 20;

数据库可能需要读取并跳过前 1000 万条记录，再返回 20 条。

改成 Keyset Pagination：

SQL
SELECT id, user_id, created_at
FROM orders
WHERE id > :last_seen_id
ORDER BY id
LIMIT 20;

如果 id 是主键，数据库可以通过 B+ 树定位起始位置，然后顺序读取需要的记录。

返回 20 条记录的扫描成本对比
简化模型：无额外过滤，使用主键索引

OFFSET Pagination

10,000,020

Keyset Pagination

约 20 条

理论记录扫描量减少
约 50 万倍
不含 B+ 树起始位置查找、MVCC 可见性检查等开销，不代表实际耗时也减少 50 万倍。

高频追问： EXPLAIN 中出现 Using filesort 一定很糟糕吗？

一句话回答： 不一定，filesort 表示没有直接利用索引顺序完成排序，不代表一定发生磁盘排序，小结果集的内存排序成本可能很低。

面试陷阱（Trap）：

MySQL 单表超过 2000 万行就必须分库分表。

错误原因：没有这样的固定容量阈值。真正决定性能的是数据规模与访问模式、索引结构、工作集大小、硬件资源、并发量和延迟目标之间的关系。

另外，EXPLAIN ANALYZE 会实际执行查询，不能在繁忙生产环境中随意对高成本 SQL 使用。

Part V：分布式数据库与金融系统设计
Q14. 什么时候需要分库分表？如何选择分片键？分片之后什么最先出问题？

Interviewer: When would you shard a database? How do you choose the shard key, and what breaks first?

参考回答：

分片的本质是将数据和请求分布到多个独立的数据库实例，突破单个实例的存储容量和读写吞吐限制。

我通常不会因为单表行数达到某个阈值就分片，而是在查询、索引、归档、读副本和垂直扩容都不足以满足容量或写入 SLA 时考虑水平分片。

选择分片键时，我关注四个属性：高基数、数据分布均匀、请求分布均匀，以及与主要业务查询路径一致。

例如电商订单系统，大部分请求都是查询某个用户的订单，那么可以按照 user_id 做 Hash 分片，将同一用户的订单放在同一个数据库中。

假设有 5 亿条订单、16 个分片，理想均匀分布下，每个分片大约 3125 万条记录。如果总写入量是 16000 QPS，平均每个分片承担 1000 QPS。

但这只是假设分布均匀。如果某个用户或商家贡献了 30% 的请求，仍然会出现热点分片。

分片后的主要代价是跨分片 JOIN、全局排序与分页、全局唯一性约束、分布式事务以及扩容迁移。

所以分片键不是简单地找一个高基数字段，而是尽量让大多数业务操作都在单个分片内完成。

分片容量与热点模拟
总数据量 5 亿行，总写入量 16,000 QPS

分片数量

4
8
16
32
平均每个分片行数
3,125 万
均匀分布写入 QPS
1,000

单个热点用户的请求占比

10%

0%
25%
50%
热点分片 QPS
2,500
相对其他分片负载
2.8×
模拟假设：热点用户的所有请求进入同一分片，其他用户的请求均匀分布。

分片键选择对比：

分片键

	

优点

	

缺点




Hash(user_id)

	

用户查询局部化

	

超级用户可能成为热点




Hash(order_id)

	

订单分布较均匀

	

用户订单列表可能需要跨分片




created_at 范围

	

时间范围查询、归档方便

	

最新分片容易成为写入热点




region_id

	

地域访问局部化

	

地区负载不均




tenant_id

	

多租户数据隔离

	

大租户可能压垮单个分片

分片之后必须解决的问题：

问题

	

工程方案




跨分片 JOIN

	

数据共置、冗余字段、应用层聚合




全局 ID

	

Snowflake、UUID、号段分配




全局排序和分页

	

各分片有序查询 + K 路归并




分布式事务

	

尽量单分片，必要时使用 2PC 或业务补偿




热点分片

	

细粒度拆分、热点隔离、聚合写入




扩容迁移

	

逻辑分片、路由映射、增量同步与切换

高频追问： 从 16 个分片扩容到 32 个，直接修改 hash(id)%32 可以吗？

一句话回答： 不可以直接修改路由，否则约一半均匀分布的数据会映射到新位置，需要进行数据迁移，或者使用逻辑分片到物理实例的映射机制降低扩容成本。

面试陷阱（Trap）：

分成 16 个库，性能一定提升 16 倍。

错误原因：只有负载完全均匀、操作相互独立，并且没有共享资源瓶颈时，才可能接近线性扩展；跨分片查询、热点数据和协调开销都会降低扩展效率。

Q15. 如何设计订单、支付和资金账本的存储系统？为什么不用 Kafka 加最终一致性？

Interviewer: Design the storage layer for an order and payment ledger. How do you guarantee correctness, idempotency, and durability? Why not just use Kafka and eventual consistency?

这是整组问题中最适合 Trading Firm 和金融科技公司深入追问的一道题。它同时考察数据库事务、并发控制、消息系统和金融业务不变量。

参考回答：

我首先会明确系统的核心不变量，而不是先选择数据库。

对于资金账本，每一笔资金变动必须可追溯，借贷必须平衡，同一笔业务不能重复记账，账户不能在不允许透支的情况下被扣成负数。

因此，我会使用具有 ACID 事务和可靠持久化能力的关系型数据库作为核心账本。

账本采用复式记账和追加写设计。例如账户 A 向账户 B 转账 100 美元，在同一个数据库事务中记录 A 的余额变化 -100 和 B 的余额变化 +100，并更新相关账户余额，保证两笔分录同时成功或者同时失败。

并发扣款使用原子条件更新或行锁，幂等性则通过业务幂等键和数据库唯一约束保证，不能只依赖应用层先查询再插入。

对于订单和外部支付平台之间的协调，我会采用订单状态机、Transactional Outbox、幂等消息消费和定期对账。因为外部支付请求无法直接加入本地数据库事务。

Kafka 很适合事件传输、异步通知、数据分析和构建派生视图，但消息有序或者 Exactly-Once Processing 并不自动意味着资金扣款、余额检查和外部支付副作用也满足业务级 Exactly-Once。

最终一致性可以用于外围状态同步，但核心资金不变量必须有明确的事务边界和一致性保证。

1. 核心数据模型
SQL
accounts (
    account_id     BIGINT PRIMARY KEY,
    currency       CHAR(3),
    balance_minor  BIGINT,
    version        BIGINT
);

ledger_transactions (
    txn_id         BIGINT PRIMARY KEY,
    idempotency_key VARCHAR(128) UNIQUE,
    request_hash   VARCHAR(128),
    status         VARCHAR(20),
    created_at     TIMESTAMP
);

ledger_entries (
    entry_id       BIGINT PRIMARY KEY,
    txn_id         BIGINT,
    account_id     BIGINT,
    amount_minor   BIGINT,
    currency       CHAR(3),
    created_at     TIMESTAMP
);

outbox_events (
    event_id       BIGINT PRIMARY KEY,
    aggregate_id   BIGINT,
    event_type     VARCHAR(64),
    payload        JSON,
    created_at     TIMESTAMP
);

这里使用 BIGINT 保存最小货币单位。例如 100 美元保存为 10000 美分，避免二进制浮点数带来的精度误差。

也可以根据业务对精度和币种的要求使用 DECIMAL。正式系统还需要外键、非空约束、索引及币种精度管理，此处省略非核心 DDL。

2. 复式记账（Double-Entry Ledger）

以用户账户 A 向用户账户 B 转账 100 美元为例：

账户 A · 原余额
$500.00

− $100.00

转账后余额
$400.00
账户 B · 原余额
$200.00

+ $100.00

转账后余额
$300.00
交易 ID	账户	余额变动
TXN-001	A	

−10000


TXN-001	B	

+10000


分录净额	

0

转账前后总余额均为 $700.00

核心守恒条件：

∑
𝑖
=
1
𝑛
Δ
𝑖
=
0
i=1
∑
n
	​

Δ
i
	​

=0

这里以带符号的账户余额变化简化展示。同一币种的账务交易应满足平衡约束，实际会计系统还需要明确账户类型、借贷方向及跨币种分录规则。

需要注意，普通行级 CHECK 约束不能直接检查多行分录之和是否为零。这个不变量必须由受控记账入口、事务逻辑或数据库支持的适当约束机制维护。

3. 原子扣款与幂等性
SQL
BEGIN;

-- 1. 注册幂等键，由 UNIQUE 约束防止重复记账
INSERT INTO ledger_transactions
    (txn_id, idempotency_key, request_hash, status)
VALUES
    (1001, 'transfer-abc', :request_hash, 'PENDING');

-- 2. 按账户 ID 固定顺序加锁
SELECT account_id, balance_minor
FROM accounts
WHERE account_id IN (1, 2)
ORDER BY account_id
FOR UPDATE;

-- 3. 扣减付款账户，金额单位为美分
UPDATE accounts
SET balance_minor = balance_minor - 10000
WHERE account_id = 1
  AND balance_minor >= 10000;

-- 应用层必须检查 affected_rows = 1
-- 否则 ROLLBACK

-- 4. 增加收款账户余额
UPDATE accounts
SET balance_minor = balance_minor + 10000
WHERE account_id = 2;

-- 5. 写入平衡的账本分录
INSERT INTO ledger_entries
    (entry_id, txn_id, account_id,
     amount_minor, currency)
VALUES
    (1, 1001, 1, -10000, 'USD'),
    (2, 1001, 2,  10000, 'USD');

-- 6. 更新交易状态
UPDATE ledger_transactions
SET status = 'COMPLETED'
WHERE txn_id = 1001;

-- 7. 同事务写入待发布事件
INSERT INTO outbox_events (...)
VALUES (...);

COMMIT;

这是事务流程伪代码，省略了 ID 生成、时间字段默认值及错误处理代码。生产实现还必须验证金额为正、账户存在、币种匹配、账户状态合法，并检查相关更新是否成功。固定加锁顺序也需要结合实际索引访问路径确保，而不能单纯假设 ORDER BY 永远决定物理加锁顺序。

假设客户端发送了三次相同的支付请求：

Plain text
Request 1: idempotency_key = payment-001
Request 2: idempotency_key = payment-001
Request 3: idempotency_key = payment-001

数据库唯一约束只允许一次有效的业务记账。重复请求应读取已经存在的交易结果，并验证请求参数是否与首次调用一致。如果相同幂等键对应不同金额，应当拒绝，而不是返回错误的历史交易结果。

4. 外部支付与 Kafka 的职责边界
核心事务边界
异步事件传播
外部系统边界
5. 面试官可能继续追问的故障场景

故障场景

	

正确处理方式




DB 提交成功，Kafka 发送失败

	

Outbox 保留事件，后台可靠重试




Kafka 消息重复投递

	

消费者使用 event_id 或业务键幂等处理




支付成功，但 API 返回超时

	

查询原支付状态，使用原幂等键重试




支付回调晚于主动查询结果

	

状态机校验，防止已完成状态回退




扣款成功但 HTTP 响应丢失

	

使用相同幂等键获取原交易结果




数据库提交过程中崩溃

	

根据事务提交状态和 WAL/Redo Log 恢复




支付平台与内部账本金额不符

	

定期对账、差异隔离、补偿分录




已完成的账本记录需要纠正

	

新增冲正分录，不直接删除历史记录

高频追问： Kafka 已经支持 Exactly-Once Semantics，为什么还需要数据库幂等键？

一句话回答： Kafka 的 Exactly-Once 只覆盖其特定事务性消息处理边界，不会自动覆盖外部数据库提交、HTTP 调用和真实支付扣款，因此业务副作用仍需要独立的幂等机制。

面试陷阱（Trap）：

所有支付请求进入 Kafka，消费者按顺序扣款，就不会有并发问题，也不需要数据库事务。

错误原因：Kafka 主要保证单个 Partition 内的消息顺序，跨 Partition 不具有天然全局顺序；消费失败和重新投递可能重复执行外部副作用，跨账户转账也可能涉及多个分片或 Partition。

Kafka 可以成为事件溯源系统的一部分，但必须额外设计权威状态、并发协调、持久性、幂等性与不变量检查，不能用消息队列本身代替这些保证。

面试前一晚：10 行必背清单
Night Before the Interview

0/10

1. 延迟数量级

进程内 ns–μs；Redis 0.1–1 ms；MySQL 索引读 1–10 ms；大规模磁盘扫描 100 ms+。

2. B+ 树高度

InnoDB 默认 16 KiB 页；容量约为 F^(h−1) × L；扇出 1000、叶子 100 行，三层理想容量 1 亿行。

3. 索引与回表

聚簇索引叶子存完整行；二级索引叶子存主键；覆盖索引避免常规回表；联合索引按照字典序排列。

4. SQL 执行与优化

Parse → Optimize → Execute；EXPLAIN ANALYZE；比较 actual rows、loops 和扫描放大率。

5. MVCC 与隔离级别

RC 语句级快照、RR 事务级快照；背出四种隔离级别与三种异常的对应表，并理解写偏斜。

6. 锁与死锁

10/20/30：Record={20}，Gap=(20,30)，Next-Key=(10,20]；Wait-for Graph 检测循环；固定顺序加锁。

7. 原子更新与崩溃恢复

Atomic UPDATE、FOR UPDATE、Version CAS；WAL 先持久化日志再写数据页；Redo 恢复修改，Undo 回滚未完成事务。

8. 缓存模式

Cache Aside：先提交 DB，再删除缓存；Outbox/CDC 重试失效；穿透、击穿、雪崩的不同机制与解决方案。

9. 性能优化与分片

先慢 SQL、执行计划、索引，再资源和架构；5 亿行 ÷ 16 = 3125 万行；理解热点、跨库 JOIN、深分页。

10. 金融账本正确性

最小货币单位、复式记账、分录净额为零、唯一幂等键、ACID、Outbox、状态机、对账与冲正。

能够不看答案独立解释并举例，再勾选。
重置
最后：面试回答的通用方法

这 15 道题不应该逐字背诵，而应该形成一套可以迁移到其他数据库面试问题的回答框架。

普通候选人回答数据库是什么，优秀候选人解释数据库如何工作、什么情况下失效、为什么选择这个方案，以及如何验证它确实正确。

尤其是 Trading Firm 的面试，需要始终区分四组容易混淆的概念：

低延迟不等于高吞吐量。

原子性不等于持久性。

快照一致性不等于可串行化。

消息 Exactly-Once 不等于业务 Exactly-Once。

能够从底层数据页、索引和事务机制，一直推导到订单、支付、账本的系统设计，就形成了完整的数据库面试知识闭环。