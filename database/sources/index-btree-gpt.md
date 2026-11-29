<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c13db-2b5c-83ea-b326-25a7c38d90e6 -->

Indexes and B+ Trees — 数据库索引与 B+ 树

核心面试问题：为什么 MySQL 的 InnoDB 使用 B+ 树作为索引结构，而不是二叉搜索树、红黑树或者哈希表？

本文以 MySQL InnoDB 为主要讨论对象，涉及的页大小、聚簇索引、回表、锁机制等均以 InnoDB 为背景。其他数据库引擎的具体实现可能不同。

1. 索引的本质：用空间和写入成本换取查询效率
1.1 直觉理解：一本书的目录与索引

假设你有一本 1000 页的计算机教材，需要找到所有关于 TCP 的内容。

**没有索引：**从第一页开始逐页翻阅，直到读完整本书。

**有索引：**在书末找到 TCP 对应的页码，直接翻到第 128、256、512 页。

**有序索引：**不仅可以查找 TCP，还可以快速查找某个字母范围内的全部术语。

**覆盖索引：**索引中已经包含你需要的完整信息，甚至不需要翻到正文。

数据库索引的原理类似。它是一种额外维护的数据结构，帮助数据库缩小搜索范围，减少需要访问的数据页数量。

1.2 为什么数据库特别在意磁盘 I/O？

数据库通常不是以单条记录为单位从磁盘读取数据，而是以 Page（页） 为单位。

InnoDB 默认页大小为 16 KiB。

不同存储介质的典型访问延迟数量级如下，具体数值取决于硬件、负载及缓存情况。

不同存储介质的随机访问延迟
对数尺度，示意数量级

内存 DRAM

100 ns

NVMe SSD

100 μs

SATA SSD

200 μs

机械硬盘 HDD

10 ms

一次 SSD 随机访问可能比一次内存访问慢约 1000 倍。

因此，数据库索引设计的首要目标并不是单纯减少 CPU 比较次数，而是减少昂贵的页访问，尤其是随机磁盘 I/O。

1.3 定量计算：1 亿条记录

假设一张订单表：

SQL
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    amount DECIMAL(12, 2),
    status VARCHAR(20),
    created_at DATETIME
);

假设：

参数

	

数值




记录数量

	

100,000,000




平均记录大小

	

200 B




数据页大小

	

16 KiB




平均每页有效记录数

	

70




B+ 树内部节点扇出

	

约 1000

执行以下查询：

SQL
SELECT * FROM orders WHERE id = 952700;

方案 A：全表扫描（Full Table Scan）

需要扫描的数据页约为：

100
,
000
,
000
70
≈
1
,
428
,
571
70
100,000,000
	​

≈1,428,571

包含约 23.4 GB 的数据页。

假设有效顺序读取速度为 1 GB/s，仅数据读取就需要约 23 秒，还没有考虑记录解析、条件判断等 CPU 开销。

方案 B：B+ 树主键索引

假设内部节点平均拥有 1000 个子节点：

树的层数

	

理论最大记录容量




1 层

	

70




2 层

	

70,000




3 层

	

70,000,000




4 层

	

70,000,000,000

因此在这组假设下，4 层 B+ 树即可容纳 1 亿条记录。

全表扫描
143 万页
B+ 树主键查询
4 页

如果每次随机磁盘读取耗时 100 μs，那么完全冷缓存情况下，4 次页读取约为 0.4 ms，不含其他执行开销。

而在实际数据库中，根节点和上层内部节点经常已经缓存在 Buffer Pool 中，因此可能只需要 1～2 次物理 I/O，甚至完全不需要访问磁盘。

注意：树高是逻辑页访问次数的参考，而不是必然发生的物理磁盘 I/O 次数。实际扇出也取决于键长度、页开销和填充率。

1.4 为什么不用红黑树？

对于 1 亿个键：

数据结构

	

查询复杂度

	

理论搜索层数




无序记录扫描

	

O(N)

	

1 亿次记录检查




平衡二叉搜索树

	

O(log₂ N)

	

约 27 层




B+ 树

	

O(logₘ N)

	

约 3～4 层

红黑树每个节点最多只有两个子节点，而 B+ 树一个内部节点可以包含数百甚至上千个子节点。

如果树节点分别位于不同磁盘页，红黑树可能产生大量随机 I/O。

面试记忆点：红黑树主要优化内存中的比较效率，B+ 树主要优化外部存储的页访问效率。

2. B 树与 B+ 树
2.1 结构区别
B-Tree
内部节点和叶子节点均可存放记录或记录指针。
B+ Tree
内部节点仅负责导航；完整索引记录集中于叶子层，叶子节点相互连接。

对比维度

	

B 树

	

B+ 树




数据存储位置

	

内部节点和叶子节点

	

叶子节点




内部节点

	

键、数据或记录指针、子节点指针

	

分隔键、子节点指针




键是否可能重复出现

	

通常不重复

	

分隔键可以在叶子层再次出现




点查询

	

可能在内部节点结束

	

通常到达叶子层




范围查询

	

需要树的有序遍历

	

定位起点后沿叶子链表遍历




同等页大小的扇出

	

通常较小

	

通常较大




查询路径长度

	

可能不同

	

逻辑路径长度较稳定

2.2 为什么数据库选择 B+ 树？

主要有三个理由。

第一，内部节点更紧凑，扇出更大。

假设键占 8 B，子节点指针占 8 B，暂时忽略页头等开销：

𝑚
≈
16384
8
+
8
=
1024
m≈
8+8
16384
	​

=1024

如果内部节点还存储 200 B 的完整记录，能够容纳的键数量则会显著下降。

更大的扇出意味着更低的树高，从而减少页访问。

第二，范围查询效率高。

SQL
SELECT *
FROM orders
WHERE id BETWEEN 10000 AND 10500;

B+ 树首先定位 10000 所在的叶子页，然后沿叶子链表继续扫描，直到超过 10500。

Plain text
             [10000 | 20000]
              /      |      \
             /       |       \
         Leaf A    Leaf B    Leaf C

        [9998,9999] <-> [10000,...] <-> [...]
                            |
                         查询起点
                            └───────────>
                               范围扫描

如果需要返回连续的 10,000 条记录，每页容纳 70 条，那么大致需要：

定位起点：4 次页访问。

继续扫描：约 142～143 个叶子页。

总计：约 146～147 次逻辑页访问，而不是为每条记录重新进行一次树搜索。

叶子链表提供的是逻辑顺序，物理磁盘页不保证完全连续，但有利于顺序访问和预读。

第三，天然支持有序查询。

SQL
SELECT *
FROM orders
ORDER BY id
LIMIT 100;

数据库可以直接按索引顺序读取记录，在合适的执行计划下避免额外排序。

这对金融交易系统中的时间范围查询、历史订单检索、分页等操作尤其重要。

2.3 手动演示 B+ 树插入与分裂

这里定义一个简化的 3 阶 B+ 树：

内部节点最多有 3 个子节点、2 个分隔键。

叶子节点最多存放 2 条索引记录。

分隔键采用右侧子树的最小键。

叶子溢出时进行分裂，将右叶最小键复制到父节点。

依次插入：

Plain text
10, 20, 30, 40, 50, 60, 70
B+ 树插入模拟器
步骤 1 / 6

10

20

30

40

50

60

70

插入 10，20。根节点同时是叶子节点，容量刚好用完。
上一步
重置
下一步

最终结构的 ASCII 图：

Plain text
                  [50]
                /      \
             [30]      [70]
            /    \     /   \
       [10,20] [30,40] [50,60] [70]
           <------> <------> <------>
                  Leaf level

这个例子展示了两个重要性质：

叶子分裂时，分隔键复制到父节点，原始记录仍然留在叶子层。

内部节点分裂可以递归向上传播，只有根节点分裂才会导致整棵树的高度增加。

真实 InnoDB 的页分裂策略比这个教学模型更加复杂，但核心思想一致。

3. 聚簇索引、二级索引与回表

Clustered Index、Secondary Index、Covering Index 是 MySQL 面试中的高频考点。

3.1 聚簇索引（Clustered Index）

在 InnoDB 中，表本身就是按照聚簇索引组织的一棵 B+ 树。

通常使用主键作为聚簇索引，叶子节点存储完整的行记录。

SQL
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    city VARCHAR(50),
    INDEX idx_age (age)
);

假设表中存在以下数据：

id

	

name

	

age

	

city




1

	

Alice

	

25

	

Shanghai




2

	

Bob

	

30

	

Beijing




3

	

Carol

	

25

	

Shenzhen




4

	

David

	

35

	

Shanghai

主键索引的叶子节点按照 id 排序，包含 id、name、age、city 等完整行数据。

SQL
SELECT * FROM users WHERE id = 3;

只需要搜索一次聚簇索引，即可获得完整记录。

一张 InnoDB 表只能有一个聚簇索引，因为完整行记录只能按照一种聚簇键顺序组织。

如果没有显式定义主键，InnoDB 会优先选择合适的非空唯一索引；如果仍然不存在，则生成隐藏的 6 字节行 ID 作为聚簇索引键。

3.2 二级索引（Secondary Index）

idx_age 是建立在 age 上的二级索引。

其叶子节点存储的是：

Plain text
(age, primary_key)

而不是完整的数据行。

SQL
SELECT * FROM users WHERE age = 25;

执行过程：

先搜索二级索引获得主键，再分别搜索聚簇索引获得完整记录。

第一次查找返回主键 1 和 3，但没有 name、city 等字段，因此必须再次查询聚簇索引。

这个过程叫作 回表（Index Lookup / Bookmark Lookup）。

3.3 回表的实际成本

继续使用 1 亿行的例子，假设聚簇索引和二级索引均为 4 层。

查询场景

	

逻辑页访问估算




主键查询一条记录

	

4




二级索引查询一条记录并回表

	

4 + 4 = 8




二级索引覆盖查询一条记录

	

4




二级索引命中 10,000 条并回表

	

约 40,000，加二级索引扫描成本

最后一种情况的简单估算为：

4
+
10000
×
4
=
40004
4+10000×4=40004

这里尚未计入额外的二级索引叶子页扫描，也没有考虑缓存、重复访问同一页、批量读取等优化。

特别是当主键分布比较随机时，大量回表可能导致大量随机 I/O。这也是优化器有时宁愿选择全表扫描的原因。

3.4 覆盖索引（Covering Index）

如果一条查询需要的所有列都已经包含在某个索引中，那么该索引就覆盖了这条查询。

例如：

SQL
-- 需要回表
SELECT name, city
FROM users
WHERE age = 25;

-- 覆盖索引，无需常规回表
SELECT id, age
FROM users
WHERE age = 25;

第二条 SQL 只需要 id 和 age，这两个字段已经存在于 idx_age 的叶子节点中。

如果希望第一条查询也能使用覆盖索引，可以创建：

SQL
CREATE INDEX idx_age_name_city
ON users (age, name, city);

现在索引叶子节点可以提供查询需要的所有字段。

在 MySQL 的 EXPLAIN 中，Extra: Using index 通常表示使用了覆盖索引。

需要注意，覆盖索引消除的是为了读取缺失字段而进行的回表；在某些 MVCC 可见性判断场景下，InnoDB 仍可能访问聚簇索引。

覆盖索引不是某种特殊的索引类型，而是某个索引与某条查询之间的关系。

4. 联合索引与最左前缀原则
4.1 联合索引如何排序？

创建联合索引：

SQL
CREATE INDEX idx_abc ON t (a, b, c);

它不是三个独立的索引，而是一棵按照 (a, b, c) 字典序排列的 B+ 树。

排序规则：

先比较 a，只有 a 相同时才比较 b，只有 a、b 都相同时才比较 c。

联合索引 (a, b, c) 的叶子记录
a 全局有序；b 仅在相同 a 的范围内有序；c 仅在相同 a、b 的范围内有序。

可以类比电话簿按照「姓氏 → 名字 → 出生日期」排序。

你知道姓氏，就能迅速缩小查找范围；只知道出生日期，则无法直接通过电话簿的排序结构定位。

4.2 哪些 WHERE 条件可以使用联合索引？

假设索引为 (a,b,c)：

查询条件

	

可直接用于索引定位的部分




WHERE a = 1

	

a




WHERE a = 1 AND b = 2

	

a, b




WHERE a = 1 AND b = 2 AND c = 3

	

a, b, c




WHERE b = 2

	

通常不能有效定位




WHERE c = 3

	

通常不能有效定位




WHERE a = 1 AND c = 3

	

a




WHERE b = 2 AND a = 1

	

a, b




WHERE a = 1 AND b > 2 AND c = 3

	

通常为 a, b




WHERE a > 1 AND b = 2

	

通常为 a

WHERE 中条件书写的顺序不重要，索引定义中的列顺序才重要。

对于：

SQL
SELECT *
FROM t
WHERE a = 1 AND c = 3;

数据库可以使用 a = 1 定位一段连续索引记录，然后检查其中的 c。

由于跳过了 b，符合 c = 3 的记录并不保证在这段索引中连续。

现代 MySQL 还可能使用 Index Condition Pushdown（ICP）、Skip Scan（跳跃扫描）等优化，所以不能简单地说不满足最左前缀就绝对不会使用索引。

4.3 交互练习：判断联合索引的使用情况
INDEX idx_abc (a, b, c)
WHERE a = 1
a

范围定位

b

未使用

c

未使用

定位前缀：a

a 构成最左前缀，可以直接定位所有 a=1 的连续记录。

4.4 等值在前，范围在后（Equality-then-range）

例如交易系统有一张成交记录表：

SQL
SELECT *
FROM trades
WHERE symbol = 'NVDA'
  AND side = 'BUY'
  AND trade_time >= '2026-01-01';

比较两种索引设计：

SQL
-- 方案 A
INDEX idx_a (symbol, trade_time, side);

-- 方案 B
INDEX idx_b (symbol, side, trade_time);

方案 B 通常更适合这条查询。

方案 A：范围条件位于中间

symbol

等值

trade_time

范围

side

后续过滤

需要扫描时间范围内的 BUY 和 SELL，再过滤 SELL。
方案 B：等值条件全部位于范围之前

symbol

等值

side

等值

trade_time

范围

直接定位 BUY 所对应的时间范围，减少扫描记录数量。
BUY
额外扫描的 SELL

如果满足时间范围的 NVDA 交易共有 100 万条，其中 BUY 占 40%：

索引

	

主要扫描范围




方案 A

	

约 100 万条




方案 B

	

约 40 万条

方案 B 可以减少约 60% 的索引记录扫描。

不过，等值列在前、范围列在后是常用设计原则，而不是脱离工作负载的绝对规则。还需要考虑其他查询的前缀复用、排序需求、字段选择性等因素。

4.5 ORDER BY 与联合索引

仍然假设索引 (a,b,c)，三个字段默认升序。

SQL 片段

	

能否利用索引顺序避免额外排序




ORDER BY a

	

可以




ORDER BY a, b

	

可以




ORDER BY a, b, c

	

可以




ORDER BY b, c

	

通常不可以




WHERE a=1 ORDER BY b, c

	

可以




WHERE a=1 AND b=2 ORDER BY c

	

可以




WHERE a=1 ORDER BY c

	

通常不可以




WHERE a>1 ORDER BY b

	

通常不可以




ORDER BY a DESC, b DESC

	

可以反向扫描




ORDER BY a ASC, b DESC

	

普通同向索引通常不可以

混合升降序可以通过匹配方向的索引解决，例如：

SQL
CREATE INDEX idx_ab
ON t (a ASC, b DESC);

以上表示索引具备提供相应顺序的能力，并不意味着优化器一定选择该执行计划。

4.6 分页查询的实际应用

普通深度分页：

SQL
SELECT *
FROM trades
ORDER BY id
LIMIT 1000000, 20;

即使存在主键索引，数据库通常仍需要遍历并跳过前面约 100 万条记录。

更好的方式是 Keyset Pagination（游标分页）：

SQL
SELECT *
FROM trades
WHERE id > 1000000
ORDER BY id
LIMIT 20;

数据库可以通过 B+ 树直接定位上一次分页结束的位置，然后读取后续 20 条记录。

假设一页 70 条记录，前者可能需要扫描约 14,286 个叶子页，而后者通常只需树搜索加少量叶子页访问。

5. 为什么建立了索引，查询却没有变快？

首先区分两种情况：

**索引无法有效定位：**查询条件与索引的排序方式不兼容。

**优化器主动放弃索引：**索引可以使用，但成本模型认为其他执行计划更便宜。

这两种情况经常被统称为“索引失效”，但它们不是一回事。

5.1 低选择性（Low Selectivity）
SQL
CREATE INDEX idx_status ON orders(status);

SELECT *
FROM orders
WHERE status = 'completed';

假设 1 亿条订单中，95% 的状态都是 completed。

使用二级索引可能需要扫描 9500 万条索引记录，并进行大量回表。全表扫描通常更划算。

选择性可以从两个角度理解：

列区分度
=
不同值数量
总行数
列区分度=
总行数
不同值数量
	​

谓词匹配比例
=
匹配行数
总行数
谓词匹配比例=
总行数
匹配行数
	​


列区分度越高，通常越适合索引；谓词匹配比例越低，通常越有利于索引查询。

但低区分度的列也不是不能建立索引。例如只有 0.01% 的订单状态为 failed，查询失败订单仍然可能非常适合使用该索引。

5.2 前导通配符 LIKE '%x'
SQL
CREATE INDEX idx_name ON users(name);

-- 可以使用普通 B+ 树范围定位
SELECT * FROM users WHERE name LIKE 'Ali%';

-- 通常无法进行普通范围定位
SELECT * FROM users WHERE name LIKE '%ice';

-- 同样的问题
SELECT * FROM users WHERE name LIKE '%lic%';

B+ 树按照字符串前缀排序。

Ali% 可以对应一段连续的字符串范围，而 %ice 可能匹配索引中的任意位置。

解决办法包括全文检索、倒排索引、针对后缀查询建立反转字符串索引等。具体选择取决于查询语义。

5.3 对索引列使用函数
SQL
CREATE INDEX idx_time ON orders(created_at);

-- 不利于普通索引定位
SELECT *
FROM orders
WHERE DATE(created_at) = '2026-11-29';

数据库通常无法直接用原始 created_at 的排序范围来处理 DATE(created_at)。

改写为：

SQL
SELECT *
FROM orders
WHERE created_at >= '2026-11-29 00:00:00'
  AND created_at <  '2026-11-30 00:00:00';

这种条件称为 SARGable（Search ARGument Able），即能够有效转换为索引搜索范围的条件。

其他常见例子：

SQL
-- 不利于普通索引
WHERE price * 2 > 100

-- 改写
WHERE price > 50

也可以根据需要建立函数索引或生成列索引。

5.4 隐式类型转换
SQL
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    account_no VARCHAR(20),
    INDEX idx_account (account_no)
);

以下查询有问题：

SQL
SELECT *
FROM accounts
WHERE account_no = 123456;

在 MySQL 中，字符串列与数字进行比较时可能触发数值转换，使普通字符串索引无法有效定位。

正确方式：

SQL
SELECT *
FROM accounts
WHERE account_no = '123456';

隐式转换并非一定导致索引失效，关键在于是否需要对索引列本身进行转换，以及转换后是否仍能利用原有排序关系。

5.5 小表扫描

假设一张配置表只有 50 行，全部存储在一个数据页中。

SQL
SELECT *
FROM config
WHERE config_type = 'system';

即使存在 config_type 索引，直接读取一个数据页也可能比搜索二级索引再回表更便宜。

优化器选择全表扫描并不一定意味着 SQL 写得不好。

5.6 OR 条件
SQL
SELECT *
FROM users
WHERE age = 25 OR city = 'Shanghai';

假设只有 age 建立了索引。

数据库即使快速找到了所有 age = 25 的用户，仍然需要查找其他所有可能满足 city = 'Shanghai' 的用户。

因此可能选择全表扫描。

如果 age 和 city 都有合适的索引，优化器可能使用 Index Merge 合并两个索引的结果。

也可以考虑改写为：

SQL
SELECT * FROM users WHERE age = 25

UNION ALL

SELECT * FROM users
WHERE city = 'Shanghai'
  AND (age <> 25 OR age IS NULL);

这里特意排除了第二部分中已经被第一部分返回的记录，避免重复结果，同时正确处理 NULL。

但是 UNION ALL 改写不保证更快，应该通过执行计划和实际耗时验证。

5.7 索引失效速查表

场景

	

原因

	

常用解决方案




低选择性

	

扫描和回表数量过大

	

联合索引、覆盖索引




LIKE '%x'

	

无法定位有序前缀

	

全文检索、反转索引




对列使用函数

	

难以构造原始键范围

	

改写条件、函数索引




隐式类型转换

	

可能改变索引列比较方式

	

保持参数类型一致




小表

	

全表扫描成本更低

	

通常无需优化




OR 包含无索引列

	

仍需要寻找其他匹配行

	

合适索引、Index Merge




联合索引跳列

	

不满足普通最左前缀

	

调整联合索引顺序




返回大量数据

	

随机回表成本过高

	

覆盖索引或扫描

6. 索引的代价：为什么不能给所有字段都建立索引？

索引是一种典型的 空间换时间、写入换读取 的设计。

6.1 写放大（Write Amplification）

假设订单表存在以下索引：

SQL
PRIMARY KEY (id)
INDEX idx_user (user_id)
INDEX idx_time (created_at)
INDEX idx_status (status)
INDEX idx_user_time (user_id, created_at)

执行一条 INSERT：

SQL
INSERT INTO orders
VALUES (10001, 2001, 99.99, 'pending', NOW());

数据库不仅需要写入完整数据行，还需要维护四棵二级索引 B+ 树。

业务层插入
1 行
需要维护的索引树
5 棵

假设系统每秒插入 10,000 条记录：

索引配置

	

每秒逻辑索引记录插入次数




只有主键

	

10,000




主键 + 2 个二级索引

	

30,000




主键 + 4 个二级索引

	

50,000




主键 + 10 个二级索引

	

110,000

这还没有计入页分裂、日志、事务管理等额外开销。

需要注意：逻辑索引更新次数不等于物理磁盘写入次数。Buffer Pool、批量刷盘、Redo Log 等机制可以合并或延迟物理写入。

6.2 UPDATE 是否需要维护所有索引？

不一定。

SQL
UPDATE orders
SET status = 'completed'
WHERE id = 10001;

这条 SQL 需要修改聚簇索引中的完整行记录，以及包含 status 的二级索引。

但如果 user_id、created_at 没有发生变化，通常不需要修改对应的二级索引键。

修改索引列的值，本质上往往涉及删除标记旧索引记录、插入新索引记录以及后续清理。

修改主键则更加昂贵，因为 InnoDB 的二级索引中也包含主键值。

6.3 页分裂（Page Split）

假设为了便于理解，一个数据页最多容纳 4 条记录。

Plain text
插入前：

Page 1: [10, 20, 30, 40]

插入 25：

Page 1: [10, 20, 25, 30, 40]  OVERFLOW

分裂后：

Page 1: [10, 20] <-> Page 2: [25, 30, 40]

父节点增加分隔键 25

页分裂可能产生新页分配、记录移动、父节点修改、额外日志，以及向上递归分裂。

6.4 UUID 与自增主键
自增主键：主要在右端插入
插入位置集中，缓存局部性好，通常减少中间页的随机分裂。
随机 UUID：插入位置遍布整棵树
随机插入可能命中已满的中间页，增加页分裂和缓存压力。

维度

	

BIGINT 自增主键

	

随机 UUIDv4




键大小

	

8 B

	

二进制 16 B，常见文本形式 36 字符




插入位置

	

主要在右端

	

随机分布




页分裂

	

通常较少

	

通常较多




缓存局部性

	

较好

	

较差




二级索引空间

	

较小

	

较大




分布式生成

	

需要额外协调或分配机制

	

容易独立生成




高并发插入

	

可能存在右端热点

	

插入位置更分散

如果一张 1 亿行的表有 5 个二级索引，将 8 B 的 BIGINT 主键替换为 16 B 的二进制 UUID，仅二级索引中的额外主键字节就约为：

10
8
×
5
×
(
16
−
8
)
=
4
 GB
10
8
×5×(16−8)=4 GB

这还没有考虑聚簇索引、内部节点和页利用率变化。

分布式系统中的折中方案包括 Snowflake ID、时间有序 UUIDv7、号段分配等。

自增主键也并非没有代价：极高并发下，右端页竞争可能成为热点。

6.5 碎片化（Fragmentation）

频繁插入、删除、更新、页分裂，可能使索引页的空间利用率下降，逻辑相邻的页在物理存储上也可能不连续。

假设某个索引实际保存 10 GB 有效数据：

平均页利用率

	

所需页空间




90%

	

11.1 GB




70%

	

14.3 GB




50%

	

20 GB

页利用率降低意味着更高的磁盘占用、缓存压力和潜在扫描成本。

6.6 实际工作中如何设计索引？

优先从真实查询出发，而不是从表字段出发。

SQL
-- 高频查询
SELECT order_id, amount, status
FROM orders
WHERE user_id = ?
ORDER BY created_at DESC
LIMIT 20;

第一选择通常是：

SQL
CREATE INDEX idx_user_time
ON orders (user_id, created_at);

如果这条查询非常高频，并且回表确实是瓶颈，再考虑扩展为覆盖索引。

SQL
CREATE INDEX idx_user_time_cover
ON orders (user_id, created_at, amount, status);

这里假设 order_id 是主键，已经隐含存在于二级索引中。

如果 (user_id, created_at) 已经存在，那么单独的 (user_id) 索引可能是冗余的，但删除之前仍然要检查唯一性约束、索引宽度和实际执行计划。

索引优化的目标不是让每个查询都使用索引，而是让整个数据库的读写工作负载达到更好的平衡。

7. B+ 树之外的索引结构
7.1 哈希索引（Hash Index）
将键通过哈希函数映射到桶中，直接寻找匹配记录。

哈希索引擅长精确等值查询，理想情况下平均查找复杂度为 O(1)。

SQL
WHERE id = 42

但哈希结果不保留原始键的顺序，所以不擅长：

SQL
WHERE id BETWEEN 100 AND 200

ORDER BY id

WHERE name LIKE 'Ali%'

另外还需要处理哈希冲突、扩容和数据页组织问题。

InnoDB 可以在 B+ 树之上自动建立 Adaptive Hash Index（自适应哈希索引），加速某些热点查询，但它并没有取代常规 B+ 树索引。

7.2 LSM Tree（Log-Structured Merge Tree）

LSM 树将随机写入转化为内存写入和批量顺序写入，适合写密集型存储系统。

典型实现中，写入先记录 WAL（Write-Ahead Log）以保证持久性，再写入内存中的有序 MemTable；内存表达到阈值后，批量刷盘形成不可变的有序 SSTable 文件；后台通过 Compaction 不断合并这些文件。它减少了前台随机写入，但读取可能需要查询多个层级或文件，因此通常配合 Bloom Filter、缓存等机制降低读放大。后台合并也会引入写放大、空间放大和尾延迟波动。典型代表包括 RocksDB、LevelDB，以及采用类似存储思想的 Cassandra。

7.3 位图索引（Bitmap Index）

适用于分析型数据库中低基数、经常组合过滤的字段。

例如：

行 ID

	

side

	

status




1

	

BUY

	

FILLED




2

	

SELL

	

FILLED




3

	

BUY

	

PENDING




4

	

BUY

	

FILLED




5

	

SELL

	

PENDING




6

	

BUY

	

FILLED

分别建立位图：

行 ID

1

2

3

4

5

6

side = BUY

1

0

1

1

0

1

status = FILLED

1

1

0

1

0

1

AND 运算结果

1

0

0

1

0

1

匹配结果：第 1、4、6 行。

查询：

SQL
SELECT *
FROM trades
WHERE side = 'BUY'
  AND status = 'FILLED';

可以通过高效的按位 AND 运算获得匹配位置。

假设存在 1 亿条记录，一个未压缩的单值位图占用：

100
,
000
,
000
8
=
12.5
 MB
8
100,000,000
	​

=12.5 MB

位图还可以进一步压缩，例如使用 Roaring Bitmap。

位图索引常用于 OLAP，但通常不是高频单行更新的传统 OLTP 系统的首选。

7.4 不同结构的选型

对比

	

B+ 树

	

Hash

	

LSM 树

	

Bitmap




等值查询

	

优秀

	

优秀

	

较好

	

适合特定过滤




范围查询

	

优秀

	

差

	

支持

	

依赖实现




有序遍历

	

支持

	

不支持

	

支持

	

非主要用途




随机高频写入

	

中等

	

依赖实现

	

优秀的典型场景

	

通常非首选




主要代价

	

页分裂、回表

	

冲突、扩容

	

Compaction

	

更新及位图空间




典型用途

	

关系数据库 OLTP

	

KV 查找

	

写密集型存储

	

OLAP 分析

8. 如何阅读 EXPLAIN 执行计划？

建立索引后，不能仅凭猜测判断它是否生效，需要检查执行计划。

SQL
EXPLAIN
SELECT order_id, amount
FROM orders
WHERE user_id = 1001
  AND created_at >= '2026-01-01'
ORDER BY created_at DESC
LIMIT 20;

假设存在：

SQL
INDEX idx_user_time (user_id, created_at)

以下为示意性的执行计划，并非实际数据库运行结果：

字段

	

示例值




table

	

orders




type

	

range




possible_keys

	

idx_user_time




key

	

idx_user_time




key_len

	

13




rows

	

240




filtered

	

100.00




Extra

	

Using index condition; Backward index scan

其中 key_len 的示例假设 user_id 为非空 BIGINT，created_at 为非空、无小数秒的 DATETIME。

面试中重点关注的 5 个字段

type：访问方式。 ALL 表示全表扫描，index 表示全索引扫描，range 表示索引范围扫描，ref 表示通过非唯一键等值查找，const 通常表示唯一键定位至多一行。一般而言搜索范围越小越好，但不能仅根据 type 判断性能。

key / possible_keys：实际使用的索引。 possible_keys 表示候选索引，key 才是实际选中的索引。key = NULL 表示没有选择索引访问路径。

key_len：用于访问的索引键长度。 可以辅助判断联合索引使用了哪些键部分，但需要考虑字段类型、字符集、NULL 标记和长度开销，不能仅凭一个数字机械推断。

rows / filtered：预计扫描量。 rows 是优化器估计需要检查的行数，filtered 是预计通过剩余条件过滤的百分比。估算输出行数可参考 rows × filtered / 100，但 LIMIT、JOIN 和执行过程可能改变实际数量。

Extra：额外执行操作。 Using filesort 表示需要额外排序，不一定真的使用磁盘文件；Using temporary 表示使用内部临时表；Using index 通常表示覆盖索引；Using index condition 表示索引条件下推 ICP，两者不是同一个概念。

8.1 type 常见等级

const

唯一键定位至多一行

eq_ref

JOIN 中唯一键等值查找

ref

非唯一索引等值查找

range

索引范围扫描

index

全索引扫描

ALL

全表扫描
示意典型访问范围，不代表实际耗时排名。
8.2 EXPLAIN 与 EXPLAIN ANALYZE

普通 EXPLAIN 给出优化器估计的执行计划。

SQL
EXPLAIN SELECT ...;

EXPLAIN ANALYZE 则实际执行查询并报告运行情况。

SQL
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 1001;

示例：

Plain text
-> Index lookup on orders using idx_user
   (user_id=1001)
   (cost=120 rows=200)
   (actual time=0.052..2.430 rows=1800 loops=1)

这里预计返回 200 行，实际返回了 1800 行，相差 9 倍。

较大的估算误差可能来自统计信息过时、数据倾斜、字段相关性等问题，并可能导致优化器选择不理想的 JOIN 顺序或访问方式。

在生产环境使用 EXPLAIN ANALYZE 时要注意，它会实际运行查询。

9. 常见面试误区与追问
9.1 高频误区

错误理解

	

正确理解




有索引就一定更快

	

查询返回大量记录时，全表扫描可能更快




索引越多越好

	

索引增加写放大、存储和缓存成本




B+ 树每层都需要一次磁盘 I/O

	

上层节点经常已缓存在 Buffer Pool 中




不满足最左前缀就完全不能使用索引

	

仍可能使用全索引扫描、ICP、Skip Scan




WHERE 中条件顺序决定索引是否生效

	

主要取决于索引列顺序，而非 SQL 书写顺序




遇到范围条件，后面的索引列完全失效

	

后续列仍可能用于过滤、覆盖等




Using filesort 一定发生了磁盘排序

	

也可能在内存中完成




type=index 表示查询性能很好

	

它可能需要扫描整棵索引的叶子层




NULL 值不能建立索引

	

InnoDB 支持对 NULL 值建立索引及 IS NULL 查询




主键索引和聚簇索引完全等价

	

在 InnoDB 中通常重合，但概念并不相同




DELETE 会立即释放所有磁盘空间

	

删除记录可能先被标记，空间通常留待复用




覆盖索引是一种特殊索引类型

	

它描述的是索引与查询之间的覆盖关系

9.2 高频面试追问

面试问题

	

一句话回答




索引能加速 UPDATE 吗？

	

能加速 WHERE 条件定位，但修改索引列本身会增加索引维护成本。




索引能加速 DELETE 吗？

	

能快速定位待删除记录，但仍需维护相关索引。




为什么不用红黑树？

	

扇出太低，在页式外部存储中可能产生更多随机 I/O。




为什么不用哈希表？

	

哈希不保留顺序，无法高效支持范围查询和有序遍历。




为什么 InnoDB 二级索引存主键而非物理地址？

	

聚簇记录发生物理移动时，通常无需同步更新所有二级索引中的行地址。




为什么推荐短主键？

	

所有二级索引都包含主键，短主键能降低空间占用并提高扇出。




为什么随机 UUID 不适合做高频写入表的主键？

	

键较长，随机插入降低局部性并可能增加页分裂。




一张表能有多个聚簇索引吗？

	

InnoDB 只能有一个，因为完整行记录只能按一种聚簇键组织。




B+ 树为什么一般只有 3～4 层？

	

内部节点扇出很大，记录容量随树高指数增长。




B+ 树一定比 B 树快吗？

	

不一定，但 B+ 树通常更符合数据库的页访问和范围查询需求。




联合索引一定要把区分度最高的列放在最前面吗？

	

不一定，应优先考虑查询前缀、等值和范围条件、排序及复用需求。




UNIQUE INDEX 与普通索引有什么区别？

	

唯一索引额外保证键值的唯一性，普通索引允许重复。




COUNT(*) 一定使用主键索引吗？

	

不一定，InnoDB 可能选择较小的可用二级索引进行扫描。




LIMIT 1 一定很快吗？

	

不一定，如果无法快速定位满足条件的记录，仍可能扫描大量数据。




两个单列索引等价于一个联合索引吗？

	

不等价，联合索引具有多列字典序，单列索引可能需要额外合并或排序。




索引是否全部存储在内存中？

	

否，InnoDB 索引持久化在存储中，访问过的页可以缓存在内存。




为什么索引会影响数据库锁？

	

索引决定搜索路径和扫描范围，进而影响加锁的索引记录及间隙。

10. 索引与事务、锁、分库分表的联系

这是从数据库基础面试进入系统设计面试的关键部分。

10.1 InnoDB 的行锁实际上是索引记录锁

考虑以下数据：

SQL
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    user_id BIGINT,
    balance DECIMAL(12, 2),
    INDEX idx_user (user_id)
);

事务 A：

SQL
BEGIN;

SELECT *
FROM accounts
WHERE id = 100
FOR UPDATE;

由于 id 是唯一主键，并且假设该记录存在，InnoDB 可以通过聚簇索引精确定位并锁定对应的索引记录。

如果事务 B 尝试：

SQL
UPDATE accounts
SET balance = balance - 100
WHERE id = 100;

事务 B 通常需要等待事务 A 释放冲突锁。

这就是 Record Lock（记录锁）。

需要注意，普通快照读通常通过 MVCC 实现，并不会像 SELECT ... FOR UPDATE 一样主动获得排他记录锁。

10.2 Record Lock、Gap Lock 和 Next-Key Lock

假设主键索引包含：

Plain text
10, 20, 30, 40, 50
Record Lock — 记录锁
锁住已存在的索引记录 30。
Gap Lock — 间隙锁
限制向 (20, 30) 间隙中插入新记录，不锁住两个端点记录本身。
Next-Key Lock — 临键锁
记录锁与前方间隙锁的组合，例如 (20, 30]。

假设事务隔离级别为 InnoDB 默认的 REPEATABLE READ。

事务 A：

SQL
BEGIN;

SELECT *
FROM accounts
WHERE id BETWEEN 20 AND 40
FOR UPDATE;

事务 B：

SQL
INSERT INTO accounts (id, user_id, balance)
VALUES (25, 1001, 5000);

事务 B 可能被阻塞，因为事务 A 的范围锁定读可以对相关索引范围施加 Next-Key Lock，阻止在这个范围内插入新记录。

这与防止当前读产生幻读（Phantom Read）有关。

精确的锁边界还取决于访问路径、唯一性、查询条件和数据库版本。在 READ COMMITTED 下，普通搜索和索引扫描一般不使用间隙锁，但外键检查、重复键检查等仍有例外。

10.3 为什么没有合适的索引可能导致锁范围扩大？
SQL
UPDATE accounts
SET balance = balance - 100
WHERE user_id = 1001;

如果 user_id 存在合适的索引，数据库可以定位对应记录，缩小搜索和加锁范围。

如果没有合适索引，数据库可能扫描大量甚至全部聚簇索引记录，并在扫描过程中获取更广泛的锁。

维度

	

有合适索引

	

无合适索引




搜索范围

	

较小

	

可能扫描整表




潜在加锁范围

	

较小

	

可能很大




并发事务阻塞

	

通常较少

	

可能较多




死锁风险

	

取决于访问顺序

	

大范围锁定可能增加风险

这不意味着 InnoDB 会因为没有索引而自动将行锁升级成表锁。

它仍然可能使用大量索引记录锁及间隙锁，只是效果上可能接近锁住整张表。

10.4 索引与电影院订票系统

以经典的电影院订票系统设计题为例，座位库存表可以设计为：

SQL
CREATE TABLE show_seats (
    show_id BIGINT NOT NULL,
    seat_id INT NOT NULL,
    status TINYINT NOT NULL DEFAULT 0,
    order_id BIGINT,
    hold_until DATETIME,

    PRIMARY KEY (show_id, seat_id),
    INDEX idx_expiry (status, hold_until)
);

约定：

Plain text
status = 0: AVAILABLE
status = 1: HELD
status = 2: SOLD

锁定一个座位：

SQL
UPDATE show_seats
SET status = 1,
    order_id = 90001,
    hold_until = NOW() + INTERVAL 5 MINUTE
WHERE show_id = 100
  AND seat_id = 25
  AND status = 0;

应用程序检查 affected rows：

返回 1：成功锁定座位。

返回 0：座位不存在或已经被其他用户锁定、购买。

假设 A 先获取锁并成功提交，B 在等待结束后重新判断更新条件。

这里有三个关键设计：

联合主键 (show_id, seat_id) 保证每个场次的每个座位具有唯一库存记录，并支持精确定位。

原子条件 UPDATE 结合事务与锁机制，防止两个用户同时成功锁定同一个座位。真正防止重复出售的是约束和事务设计，而不只是索引本身。

联合索引 (status, hold_until) 支持后台快速查找已过期的临时锁定座位：

SQL
SELECT show_id, seat_id
FROM show_seats
WHERE status = 1
  AND hold_until <= NOW();

正好符合等值条件在前、范围条件在后的索引设计原则。

10.5 索引与分片键（Sharding Key）

索引解决的是单个数据库内部如何快速找到数据，分片键解决的是数据位于哪一个数据库节点。

假设一个交易系统拥有 10 亿条成交记录，部署 4 个数据库分片。

Plain text
shard_id = hash(user_id) % 4

每个分片内部建立：

SQL
INDEX idx_user_time (user_id, trade_time)

查询某个用户的历史交易：

SQL
SELECT *
FROM trades
WHERE user_id = 1001
  AND trade_time >= '2026-11-01';

首先通过 user_id 定位到一个分片，再通过分片内 B+ 树定位时间范围。

但是以下查询：

SQL
SELECT *
FROM trades
WHERE symbol = 'NVDA'
ORDER BY trade_time DESC
LIMIT 100;

没有包含分片键 user_id，即使每个分片都建立了 symbol 索引，路由层仍可能需要查询全部分片，再合并结果。

这种操作叫作 Scatter-Gather（分散查询与聚合）。

10.6 交易系统如何选择分片键？

分片键

	

优点

	

缺点




user_id

	

用户订单和持仓查询方便

	

跨用户、按标的查询需要聚合




symbol

	

单个标的的交易集中

	

热门标的可能形成热点




trade_time

	

历史数据归档、时间查询方便

	

最新时间分片可能成为写入热点




order_id

	

订单点查询容易路由

	

用户历史订单可能分散

分片键还会影响分布式事务、数据倾斜、全局唯一性、跨分片 JOIN 等问题。

在电影院订票系统中，使用 show_id 作为分片键可以把同一场次的座位库存集中在一个分片内，方便单场次的库存一致性管理。但热门场次仍然可能形成单分片热点，需要排队、限流等机制配合。

11. 知识体系串联

建议在个人 Wiki 中将本章与以下知识页面建立双向链接：

关联页面

	

核心连接点




Operating Systems — Virtual Memory

	

页式管理、缓存局部性、随机访问成本




Data Structures — Balanced Trees

	

B 树、B+ 树、红黑树、哈希表




Relational Databases & SQL

	

WHERE、JOIN、ORDER BY、聚合与执行计划




Transactions & ACID

	

索引记录锁、间隙锁、MVCC




Storage Engines

	

Buffer Pool、WAL、Redo Log、LSM




System Design — Sharding

	

分片键、局部索引、全局查询




System Design — Cinema Booking

	

联合主键、原子更新、防止超卖




System Design — Trading Systems

	

高频写入、尾延迟、历史交易检索

12. 面试自测
Indexes & B+ Trees Quiz
0 / 8 已答
Question 1 of 8

1 亿条记录的 B+ 树有 4 层，查询一个主键一定需要几次物理磁盘 I/O？

A. 1 次
B. 4 次
C. 取决于缓存命中情况
D. 1000 次
上一题
下一题
13. 面试标准回答模板
30 秒版本：为什么 MySQL 使用 B+ 树？

数据库索引的核心目标是减少磁盘 I/O。B+ 树采用多路平衡搜索结构，一个内部节点可以存储大量分隔键和子节点指针，因此即使是上亿条记录，树高通常也只有三到四层。相比红黑树，它需要的页访问次数更少；相比哈希索引，它支持范围查询、排序和有序遍历。同时，B+ 树将完整索引记录集中在叶子层，通过叶子节点之间的链接高效完成范围扫描，因此非常适合关系数据库的存储访问模式。

60 秒版本：你会如何设计数据库索引？

首先分析业务中的高频查询，包括 WHERE 条件、JOIN 条件、ORDER BY 和返回字段。对于联合索引，我通常优先考虑连续的等值条件，然后是范围条件和排序需求，并遵循最左前缀原则。对于高频且回表成本较高的查询，可以考虑覆盖索引。

但索引不是越多越好，每个索引都会增加存储占用和写入维护成本。对于写密集型系统，还要关注主键长度、随机插入导致的页分裂、缓存局部性以及锁竞争。

最后，我会通过 EXPLAIN 和 EXPLAIN ANALYZE 验证实际执行计划、扫描行数、回表、排序及执行耗时，而不是仅凭理论判断索引设计是否合理。

英文面试版本

A B+ tree is well suited to database indexing because it minimizes page accesses rather than merely minimizing key comparisons. Its high fanout keeps the tree shallow, even for hundreds of millions of records. Internal nodes contain separator keys and child pointers, while index records are stored at the leaf level. Linked leaf pages make range scans and ordered traversal efficient.

In InnoDB, the clustered index stores the complete row, while secondary indexes contain the indexed columns and the primary key. A non-covering secondary-index lookup therefore requires an additional clustered-index lookup. When designing indexes, I consider the leftmost-prefix rule, equality and range predicates, covering opportunities, and the trade-off between read performance and write amplification.

14. 推荐参考资料

资料

	

重点阅读内容




MySQL — InnoDB Clustered and Secondary Indexes

	

聚簇索引、二级索引、主键组织




MySQL — Multiple-Column Indexes

	

联合索引与最左前缀




MySQL — Index Condition Pushdown

	

索引条件下推与回表优化




MySQL — EXPLAIN Output Format

	

执行计划字段




MySQL — InnoDB Locking

	

Record Lock、Gap Lock、Next-Key Lock




Database System Concepts

	

B+ 树、索引、外部存储




Designing Data-Intensive Applications, Chapter 3

	

B+ 树、LSM 树、存储引擎




CMU 15-445 Database Systems

	

Tree Indexes、Buffer Pool、Query Execution

本文中的性能数字、页容量、分裂过程和执行计划均为明确假设下的教学示例，而非实机基准测试结果。实际系统应根据数据库版本、数据分布、缓存命中率和工作负载进行验证。

最终记忆框架：

Plain text
为什么需要索引？
    → 减少扫描范围和磁盘 I/O

为什么选择 B+ 树？
    → 高扇出、低树高、有序叶子层

为什么会回表？
    → 二级索引存主键，不存完整行

如何避免回表？
    → 覆盖索引

如何设计联合索引？
    → 最左前缀、等值优先、范围与排序

为什么索引可能不生效？
    → 无法有效定位，或者成本不划算

为什么不能建立过多索引？
    → 写放大、页分裂、存储和缓存压力

如何验证索引？
    → EXPLAIN / EXPLAIN ANALYZE

索引如何影响系统设计？
    → 查询路径、锁范围、分片路由、读写吞吐

掌握这条逻辑链，比单独背诵几十条“索引失效规则”更有价值。因为面试官不断追问时，最终考察的是你能否从数据结构、存储成本、执行计划和并发控制四个层面解释数据库为什么这样工作。