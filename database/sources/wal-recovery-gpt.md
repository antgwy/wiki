<!-- model: GPT Plus (ChatGPT web UI; Thinking effort raised x2 via Ctrl+Shift+M before send; model selector label not exposed in snapshot — recorded honestly per batch guide); conversation: https://chatgpt.com/c/6b0c1b63-8a3c-83e9-92be-221834c9d43c -->

Write-Ahead Logging (WAL) and Crash Recovery

数据库面试核心专题：预写日志、Redo / Undo、ARIES、Checkpoint、持久化与故障恢复。

理解 WAL 的关键，是将数据库的两个操作区分开来：记录数据发生了什么变化（Logging），以及真正将修改后的数据写入磁盘（Page Flushing）。 两者不必同时发生。

本文以 ARIES 作为经典恢复算法参考，以 MySQL InnoDB 和 PostgreSQL 作为工程实践参考。三者共享许多核心思想，但具体的日志结构和恢复流程并不完全相同。

1. WAL：为什么必须先写日志，再写数据？
1.1 直觉理解

假设你负责管理一家银行的账本。

每次转账时，你不必立即翻开所有相关账户的账本并修改余额，而是先在一本流水记录中写下：

A 账户扣除 20 元。

B 账户增加 20 元。

本次交易已确认完成。

只要流水记录可靠保存，即使银行突然停电，恢复营业后也可以根据流水记录重新修改账本。

数据库中的 WAL（Write-Ahead Logging，预写日志）就是这个流水记录。

数据库不需要在每次事务提交时把所有修改过的数据页写回磁盘，只需要保证恢复这些修改所需的日志已经持久化。数据页可以稍后批量写回，从而减少随机 I/O，提高事务吞吐量。

1.2 WAL 的两条核心规则

规则一：日志先于数据页持久化。

在一个修改后的数据页写入持久化存储之前，描述该页修改、且恢复所需的 WAL 日志必须已经持久化。

用 LSN（Log Sequence Number，日志序列号）表示：

flushedLSN
≥
pageLSN
flushedLSN≥pageLSN

规则二：日志先于事务提交确认。

在严格持久化模式下，数据库向客户端返回 COMMIT 成功之前，该事务的提交日志以及此前必要的 WAL 必须已经持久化。

flushedLSN
≥
commitLSN
flushedLSN≥commitLSN

第一条规则保障恢复能力，第二条规则保障 ACID 中的 Durability（持久性）。

1.3 没有 WAL 会发生什么？

假设 A 和 B 两个账户分别存储在不同的数据页中。

初始状态：

账户

	

余额




A

	

100




B

	

100




总金额

	

200

事务 T1 将 20 元从 A 转入 B。

没有 WAL 的故障时间线

如果没有任何可靠的恢复记录，数据库甚至无法判断 A 的 80 是合法余额，还是一个只执行了一半的事务所产生的余额。

而有了 WAL，恢复程序就可以判断事务是否提交，并进行 Redo 或 Undo，使数据库回到正确状态。

1.4 WAL 为什么能够提升性能？

传统数据库的数据页通常是 8 KB 或 16 KB，事务可能同时修改分散在多个位置的数据页。

写入类型

	

特点




数据页写入

	

可能涉及大量随机写入




WAL 写入

	

主要是连续追加写入




数据页刷盘

	

可以延迟、合并、批量执行




WAL 刷盘

	

可以使用 Group Commit 合并

WAL 将事务提交路径上的大量随机写，转化为较少的顺序日志写和持久化同步操作。

即使在 SSD 上，这种批量写入和减少同步次数的方式也依然有性能价值。

2. Redo Log 与 Undo Log
2.1 两者的本质区别

记忆口诀：

Redo：把应该发生的修改重新做一遍。

Undo：把不应该保留的修改撤销掉。

对比维度

	

Redo Log

	

Undo Log




中文名称

	

重做日志

	

回滚日志




核心作用

	

恢复修改

	

撤销修改




记录内容

	

如何重现修改

	

如何逆转修改




ACID 对应

	

Durability

	

Atomicity




正常运行时

	

生成日志、持久化日志

	

生成日志、维护历史版本




事务主动回滚时

	

记录回滚产生的修改（如 InnoDB）

	

执行回滚




崩溃恢复时

	

重建修改

	

撤销未提交事务




InnoDB MVCC

	

不直接提供历史版本

	

提供历史版本

上述是典型的 InnoDB / ARIES 类恢复思想。ARIES 可以在同一条更新日志记录中保存 redo 和 undo 信息，不一定需要两个独立的日志文件。

2.2 为什么需要同时支持 Redo 和 Undo？

数据库缓冲池存在两种重要的管理策略。

策略

	

含义

	

恢复要求




STEAL

	

未提交事务修改的脏页也允许刷盘

	

需要 Undo 或等价机制




NO-STEAL

	

不允许未提交事务的修改刷盘

	

无需撤销磁盘上的未提交修改




FORCE

	

提交时强制写入全部修改的数据页

	

通常无需重做已提交的数据修改




NO-FORCE

	

提交时不强制写入全部数据页

	

需要 Redo

经典的高性能数据库采用 STEAL + NO-FORCE 策略。

STEAL 允许数据库在内存不足时淘汰脏页；NO-FORCE 允许事务提交时不等待大量数据页写入磁盘。

因此，ARIES 既需要 Redo，也需要 Undo。

2.3 具体例子：余额从 100 修改为 80
SQL
BEGIN;

UPDATE account
SET balance = balance - 20
WHERE id = 1;

COMMIT;

为了便于理解，假设简化后的日志如下：

Plain text
LSN 10: BEGIN T1
LSN 20: UPDATE T1, Page P1
        before = 100
        after  = 80
LSN 30: COMMIT T1
LSN 40: END T1

其中：

before = 100 是用于 Undo 的信息。

after = 80 是用于 Redo 的信息。

COMMIT 表明事务的提交状态。

END 表明事务相关的收尾工作完成。

实际日志不一定直接保存完整的修改前后值，也可能保存物理差异、操作信息等。

下面通过不同崩溃位置来观察恢复过程。

交互演示：不同崩溃位置的恢复结果
提交前，数据页未刷盘
提交前，数据页已刷盘
提交后，数据页未刷盘
提交后，数据页已刷盘
更新日志尚未持久化
崩溃时磁盘余额
100
已持久化日志 LSN
20

Analysis

未提交事务（Loser）

Redo

100 → 80

Undo

80 → 100

恢复完成后的余额
100

这个例子中最值得注意的是：ARIES 的 Redo 阶段甚至可能重做一个未提交事务，然后在 Undo 阶段再撤销它。

这不是多余操作，而是 ARIES 的核心设计思想：Repeating History（重复历史）。

3. ARIES：经典数据库崩溃恢复算法

ARIES 全称为 Algorithm for Recovery and Isolation Exploiting Semantics，由 C. Mohan 等人在 1992 年提出，是数据库恢复算法的重要理论基础。

ARIES 的三个恢复阶段是：

Analysis（分析）

重建事务表、脏页表，确定恢复范围

Redo（重做）

向前扫描日志，恢复崩溃前的历史状态

Undo（撤销）

沿事务日志链向后扫描，撤销未提交事务

数据库恢复至一致状态

3.1 ARIES 的关键数据结构

名称

	

含义




LSN

	

日志记录的唯一、有序位置




pageLSN

	

数据页已经应用的最新日志位置




prevLSN

	

同一个事务的上一条日志位置




lastLSN

	

某个事务最新一条日志的位置




recLSN

	

某个脏页可能需要重做的最早日志位置




flushedLSN

	

日志已持久化到的位置




undoNextLSN

	

下一条需要撤销的日志位置




Transaction Table (TT)

	

事务表




Dirty Page Table (DPT)

	

脏页表

注意最容易混淆的一对：

pageLSN：这个页面已经执行到哪里。

recLSN：这个页面最早可能从哪里开始需要恢复。

3.2 第一阶段：Analysis

Analysis 阶段需要回答两个问题：

哪些事务在崩溃时尚未完成？哪些数据页可能没有完整地写入磁盘？

恢复程序读取最近一次成功完成的 checkpoint 的位置，从该位置向前扫描持久化日志，重建事务表和脏页表。

例如，有以下日志：

Plain text
LSN 10: BEGIN T1
LSN 20: UPDATE T1, P1, 100 → 80
LSN 30: BEGIN T2
LSN 40: UPDATE T2, P2, 200 → 230
LSN 50: COMMIT T1
LSN 60: END T1
LSN 70: UPDATE T2, P3, 50 → 40

-------- CRASH --------

假设这些日志均已持久化，且相关页面可能尚未刷盘。

恢复后的 Transaction Table：

Transaction

	

Status

	

lastLSN




T2

	

Recovery aborting

	

70

T1 已经完成，不需要 Undo。

恢复后的 Dirty Page Table：

Page

	

recLSN




P1

	

20




P2

	

40




P3

	

70

计算 Redo 的起始位置：

RedoLSN
=
min
⁡
𝑝
∈
𝐷
𝑃
𝑇
recLSN
(
𝑝
)
=
20
RedoLSN=
p∈DPT
min
	​

recLSN(p)=20

注意：Analysis 重建的 DPT 可能是保守估计，表中的页面不一定真的仍然是脏页，因此 Redo 阶段还需要检查磁盘上的 pageLSN。

3.3 第二阶段：Redo

Redo 从最小的 recLSN 开始，按照日志顺序向前扫描。

ARIES 不仅恢复已提交事务，还恢复未提交事务的历史修改以及之前执行过的回滚操作。

为什么？

因为数据库允许未提交的脏页刷盘。崩溃发生时，磁盘上可能混合着已提交、未提交以及部分回滚后的数据。

通过重复历史，ARIES 可以先重建崩溃前日志所描述的状态，然后在一个确定的状态上撤销未提交事务。
Transactions Lab
+1

对于上面的例子，如果所有数据页都没有刷盘：

LSN

	

Redo 操作




20

	

P1：100 → 80




40

	

P2：200 → 230




70

	

P3：50 → 40

Redo 完成时：

Plain text
P1 = 80
P2 = 230
P3 = 40

注意，T2 虽然没有提交，它的修改仍然可能被重做。

3.4 第三阶段：Undo

Undo 阶段沿未完成事务的日志链反向撤销操作。

T2 的日志链：

Plain text
LSN 70 ──prevLSN──> LSN 40 ──prevLSN──> LSN 30
UPDATE P3           UPDATE P2           BEGIN T2

回滚顺序：

顺序

	

撤销记录

	

恢复结果




1

	

LSN 70

	

P3：40 → 50




2

	

LSN 40

	

P2：230 → 200

最终结果：

P1 · T1
80
已提交，保留
P2 · T2
200
未提交，撤销
P3 · T2
50
未提交，撤销

如果有多个需要回滚的事务，经典 ARIES 会优先处理待撤销日志中 LSN 最大的记录，再沿各事务的日志链继续回滚。

3.5 如果数据库在 Undo 过程中再次崩溃怎么办？

这是 ARIES 最经典的面试追问之一。

假设 T2 有两条更新记录，数据库已经撤销了第一条，但还没有撤销第二条，又发生了一次崩溃。

如何避免重复撤销第一条？

答案是 CLR（Compensation Log Record，补偿日志记录）。

Undo 本身也是一种数据修改，因此 Undo 操作也需要写日志。

Plain text
LSN 40: UPDATE T2, P2, 200 → 230
LSN 70: UPDATE T2, P3, 50 → 40

---------- 第一次崩溃 ----------

LSN 80: ABORT T2

LSN 90: CLR T2
        Redo action: P3, 40 → 50
        undoNextLSN = 40

---------- 第二次崩溃 ----------

第二次恢复时：

Analysis 发现 T2 仍未完成回滚。

Redo 可以重放 LSN 90 的 CLR，保证已执行过的撤销操作不丢失。

Undo 根据 undoNextLSN = 40，直接撤销 LSN 40，不再撤销 LSN 70。

写入新的 CLR，随后结束 T2。

CLR 如何跳过已经撤销的日志

CLR 是 redo-only 的日志记录。它可以被重做，但不能再被 Undo。 这使得已持久化的回滚进度能够跨越多次系统崩溃。
Transactions Lab
+2

3.6 三个阶段速记

阶段

	

扫描方向

	

核心任务




Analysis

	

向前

	

找到未完成事务和可能未刷盘的页




Redo

	

向前

	

重复历史，包括未提交事务




Undo

	

向后

	

撤销未完成事务，生成 CLR

4. Checkpoint：为什么不需要从第一条日志开始恢复？
4.1 Checkpoint 的直觉

假设数据库已经运行了一年，累计产生了 100 TB 的 WAL。

如果每次数据库崩溃，都必须从第一条日志开始重放，那么恢复可能需要数天。

Checkpoint（检查点）就是数据库在运行过程中建立的恢复基准。它通过记录恢复元数据、推进数据页持久化进度等方式，减少崩溃后需要处理的日志范围。

但是，Checkpoint 不等于提交所有事务，也不一定意味着所有脏页已经刷盘。

4.2 Sharp Checkpoint 与 Fuzzy Checkpoint

对比

	

Sharp Checkpoint

	

Fuzzy Checkpoint




中文

	

精确检查点

	

模糊检查点




基本机制

	

建立一个明确的持久化边界

	

允许检查点与事务并发执行




脏页处理

	

通常集中刷写

	

可以渐进刷写，ARIES 检查点本身不强制刷全部脏页




事务运行

	

通常需要暂停或限制更新

	

可以继续运行




前台延迟

	

容易产生明显尖峰

	

通常更加平滑




恢复复杂度

	

较低

	

较高




适用场景

	

简单存储引擎

	

高并发数据库

经典 ARIES 的 Fuzzy Checkpoint 大致执行以下操作：

Plain text
1. 写入 BEGIN_CHECKPOINT 日志
2. 获取 Transaction Table 快照
3. 获取 Dirty Page Table 快照
4. 写入 END_CHECKPOINT 日志及相关元数据
5. 持久化检查点日志
6. 更新 master record，指向新检查点

假设日志位置如下：

Plain text
LSN 100: UPDATE P1
LSN 200: UPDATE P2
LSN 300: BEGIN_CHECKPOINT
LSN 310: UPDATE P3
LSN 320: END_CHECKPOINT
LSN 400: UPDATE P4
LSN 500: CRASH

检查点中的 DPT：

Page

	

recLSN




P1

	

100




P2

	

200




P3

	

310

那么：

Plain text
Analysis 从 LSN 300 开始
Redo     从 LSN 100 开始

这是非常容易答错的一点：Redo 的起点可能早于最近一次 Checkpoint。

因为检查点创建时，一些更早的修改可能尚未写入数据文件。

工程实现也有区别：InnoDB 的 checkpoint LSN 反映可安全推进的恢复边界；PostgreSQL 的 checkpoint 会刷写相应的脏页，并记录恢复起点。它们并不是照搬 ARIES 的事务表、脏页表快照机制。

4.3 Checkpoint 频率的性能权衡

假设某数据库：

WAL 产生速度：100 MB/s。

恢复阶段有效日志处理速度：500 MB/s。

后台刷盘足以持续推进恢复边界。

暂时忽略随机页读取、事务 Undo 等额外成本。

Checkpoint 与恢复时间估算器
假设可恢复边界按检查点周期推进

Checkpoint 间隔

10 秒
1 分钟
5 分钟
10 分钟
WAL 写入速度

100 MB/s

恢复处理速度

500 MB/s

一个周期产生的 WAL
6.0 GB
理想化重放时间
12.0 s
这是日志处理成本模型，而非实际恢复时间保证。真实恢复还受到脏页年龄、随机 I/O、并行度和长事务的影响。

默认假设下：

检查点间隔

	

周期内 WAL 量

	

理想重放时间




10 秒

	

1 GB

	

2 秒




1 分钟

	

6 GB

	

12 秒




5 分钟

	

30 GB

	

60 秒




10 分钟

	

60 GB

	

120 秒

更频繁地推进检查点，通常可以缩短恢复时间，但可能导致更高的后台 I/O、写放大和前台延迟。

例如，PostgreSQL 默认使用 full-page writes 保护页面完整性，检查点之后第一次修改某个页面时，可能需要向 WAL 写入完整页面镜像。因此过于频繁的检查点还可能增加 WAL 体积。

对于纯粹记录元数据的 ARIES Fuzzy Checkpoint，如果最老脏页始终没有刷盘，仅增加检查点频率，并不能有效缩短 Redo 范围。

5. COMMIT、fsync 与持久化
5.1 执行 COMMIT 时究竟发生了什么？

数据库执行一条 UPDATE 时，通常不会立即将修改后的数据页写入磁盘。

一次典型事务的数据流如下：

典型缓冲 I/O 路径。实际数据库也可能使用 fdatasync、同步写或直接 I/O 等机制。

严格持久化模式下，COMMIT 的关键路径为：

Plain text
1. 生成事务提交日志
2. 追加到 WAL Log Buffer
3. write() 将日志交给操作系统
4. fsync() 或等价机制保证持久化
5. 更新事务状态、完成提交相关处理
6. 返回 COMMIT OK

数据页可能在提交之前刷盘，也可能在提交很久以后才刷盘，只要始终满足 WAL 规则即可。

5.2 write() 和 fsync() 有什么区别？

这也是 Linux 操作系统与数据库交叉面试中的经典问题。

操作

	

返回成功意味着什么




write()

	

在常见缓冲 I/O 路径中，数据已被操作系统接收




fsync()

	

请求并等待文件相关数据及必要元数据同步到持久化存储




fdatasync()

	

类似 fsync，但不强制同步无关的文件元数据

普通 write() 成功不意味着突然断电后数据仍然存在。

Plain text
用户态缓冲区
      ↓ write()
内核 Page Cache
      ↓ fsync()
存储设备
      ↓ 正确的持久化保证
非易失性存储

如果日志只停留在内核 Page Cache：

数据库进程崩溃：日志通常仍然存在。

操作系统崩溃：日志可能丢失。

突然断电：日志可能丢失。

即使调用了 fsync，最终的持久化保证也依赖文件系统、存储控制器和磁盘正确履行 flush/barrier 语义。

5.3 为什么 fsync 很昂贵？

fsync 是一种同步等待操作，它通常涉及系统调用、内核 I/O 调度、设备写入、缓存刷新及完成确认。

典型数量级示意：

存储设备

	

单次持久化同步延迟（示意）




机械硬盘 HDD

	

5–15 ms




普通 SATA SSD

	

0.2–2 ms




高性能企业级 NVMe SSD

	

0.05–0.5 ms

这些不是硬件性能保证。具体值受设备缓存、断电保护、队列深度、文件系统和云存储架构影响很大。

即使一次 fsync 只有 1 ms，单线程串行地为每个事务执行一次 fsync，吞吐量也只有大约 1,000 TPS。

这就是后面 Group Commit 要解决的问题。

5.4 MySQL InnoDB 的持久化配置

核心参数：

SQL
innodb_flush_log_at_trx_commit

值

	

每次 COMMIT

	

后台处理

	

可能丢失的数据




1（默认）

	

写入并持久化 redo

	

正常后台处理

	

正常持久化硬件下，不丢失已确认事务




2

	

写入操作系统缓存

	

通常约每秒持久化

	

OS 崩溃或断电时可能丢失近期已提交事务




0

	

不要求提交时写入或持久化 redo

	

通常约每秒写入并持久化

	

MySQL 进程崩溃也可能丢失近期已提交事务

这里的“一秒”不是严格的损失上限，实际受调度、I/O 和 innodb_flush_log_at_timeout 等因素影响。
MySQL Developer Zone
+1

在启用 MySQL Binlog 的系统中，还需要考虑：

INI
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1

Redo Log 和 Binlog 通过内部两阶段提交机制协调事务状态。只保证 redo 的持久化，并不自动意味着 Binlog 具有同样的持久化保证。

5.5 PostgreSQL 的持久化配置

核心参数：

SQL
synchronous_commit
fsync

配置

	

本地提交行为

	

风险




synchronous_commit = on

	

等待本地 WAL 持久化

	

正常情况下保证本地提交持久性




synchronous_commit = off

	

可以提前返回提交成功

	

近期已确认事务可能丢失，但仍保持崩溃恢复一致性




fsync = off

	

不再保证必要的持久化顺序

	

系统崩溃或断电可能导致数据库损坏

fsync = off 并不只是简单的“允许丢失几笔事务”，它可能破坏整个恢复机制所依赖的持久化顺序。
PostgreSQL
+1

PostgreSQL 还支持针对同步复制的提交级别：

synchronous_commit

	

等待条件




off

	

不等待本地 WAL 持久化




local

	

本地 WAL 持久化，不等待同步副本




remote_write

	

本地持久化，副本接收并写入操作系统




on

	

本地持久化，配置的同步副本也持久化




remote_apply

	

本地持久化，同步副本持久化并完成重放

远端等待语义以正确配置同步副本为前提。

5.6 不同业务应该如何选择？

业务场景

	

推荐策略




银行转账

	

严格持久化




交易所订单、成交记录

	

严格持久化，必要时增加同步复制




支付订单

	

严格持久化




库存扣减

	

严格持久化




用户点击埋点

	

可以考虑异步提交




可重新计算的统计数据

	

可以考虑异步提交




可重建的缓存

	

可以降低持久化要求




一次性、可重建的测试数据库

	

可以考虑关闭 fsync

对于交易系统，优先通过 Group Commit、低延迟存储和批量处理优化性能，而不是轻易降低核心账本的持久化保证。

6. Group Commit：一次 fsync 提交多个事务
6.1 核心思想

假设有三个并发事务 T1、T2、T3，先后产生提交日志。

不使用 Group Commit：

Plain text
T1: COMMIT ── fsync ── ACK
T2: COMMIT ── fsync ── ACK
T3: COMMIT ── fsync ── ACK

总计 3 次 fsync

使用 Group Commit：

Plain text
T1: COMMIT ──┐
T2: COMMIT ──┼── 一次 fsync ── ACK T1, T2, T3
T3: COMMIT ──┘

总计 1 次 fsync

由于 WAL 是顺序追加的，只要一次持久化操作覆盖到了最大的 commitLSN，那么之前的提交日志也已经持久化。

例如：

Plain text
LSN 100: COMMIT T1
LSN 120: COMMIT T2
LSN 140: COMMIT T3

fsync up to LSN 140

flushedLSN = 140

这时三个事务都满足提交持久化条件，可以返回成功。

6.2 吞吐量计算

假设单次 fsync 耗时 1 ms，日志写入带宽足够，fsync 串行执行。

TPS
≈
1000
fsync latency(ms)
×
group size
TPS≈
fsync latency(ms)
1000
	​

×group size
Group Commit 吞吐量模拟器
单次 fsync 延迟

1.0 ms

每批事务数量

20

每秒 fsync 次数
1,000
理论事务吞吐量
20,000 TPS
假设 fsync 是唯一瓶颈，且每批事务均已就绪。不包含凑批等待、CPU、锁竞争和日志带宽限制。

以 1 ms 为例：

每批事务数

	

每秒 fsync 次数

	

理论 TPS




1

	

1,000

	

1,000




5

	

1,000

	

5,000




20

	

1,000

	

20,000




100

	

1,000

	

100,000

6.3 Group Commit 的代价是什么？

Group Commit 提高吞吐量，但可能增加部分事务的提交延迟。

典型实现中，一个事务成为 leader，负责持久化日志，其他事务作为 followers 等待同一次刷盘完成。

高并发时，其他事务可以自然加入批次；低并发时，如果人为设置等待窗口以凑够一批事务，就会增加延迟。

因此：

高吞吐 OLTP 系统更关注批处理效率和 TPS。

低延迟交易系统还需要特别关注 P99、P999 提交延迟。

Group Commit 不需要牺牲持久化，只需要让多个事务共享一次持久化操作。

7. WAL 与数据库复制（Replication）

WAL 最初解决的是单机数据库的故障恢复问题，但它还有一个非常重要的用途：数据库复制。

既然日志能够重建数据库的修改，那么将这些日志发送到另一台机器，另一台机器也可以重建相同的数据状态。

副本通过接收和重放日志推进自己的数据状态。
7.1 Physical Replication（物理复制）

物理复制传输数据库内部的低层恢复日志。

例如 PostgreSQL Streaming Replication，副本先通过 Base Backup 获得数据库的初始状态，然后持续接收并重放主库的 WAL。

日志可能描述：

Plain text
Page 123: 修改某个 tuple
Page 456: 插入 B+ Tree 索引项
Page 789: 页面分裂
Transaction T1: COMMIT

副本重放的是存储引擎层面的操作，而不是重新执行用户提交的 SQL。

优点是复制效率较高、能够复制整个数据库实例；缺点是通常需要兼容的数据库版本和内部存储格式。

7.2 Logical Replication（逻辑复制）

逻辑复制传输的是数据层面的逻辑变化，而不是具体的物理数据页修改。

例如：

Plain text
Table: account
Operation: UPDATE
Primary Key: id = 1
Old balance: 100
New balance: 80

PostgreSQL 可以通过 Logical Decoding 从 WAL 中解析出逻辑变更；MySQL 通常通过 Binlog 实现逻辑层面的复制。

逻辑复制更适合选择性复制、跨版本迁移、CDC（Change Data Capture）和异构系统的数据同步，但需要处理 Schema 兼容性、数据类型、事务边界和复制冲突等问题。

对比

	

物理复制

	

逻辑复制




复制内容

	

存储引擎级日志

	

表和行级逻辑变更




粒度

	

通常整个实例

	

可以选择表




存储格式依赖

	

高

	

较低




PostgreSQL 实现

	

WAL Streaming

	

Logical Decoding




典型用途

	

高可用、灾难恢复

	

CDC、迁移、数据同步

MySQL 的 Redo Log 和 Binlog 不是同一个东西。

Redo Log 主要用于 InnoDB 本地崩溃恢复，Binlog 则是 MySQL Server 层用于复制和时间点恢复的重要日志。

7.3 复制延迟如何产生？

日志复制通常包含三个不同的进度：

Plain text
Primary WAL
    ↓ 网络传输
Replica Receive LSN
    ↓ 本地持久化
Replica Flush LSN
    ↓ 日志重放
Replica Replay LSN

假设：

指标

	

WAL 位置




Primary LSN

	

100 MB




Replica Receive LSN

	

95 MB




Replica Flush LSN

	

90 MB




Replica Replay LSN

	

80 MB

那么：

网络传输积压约 5 MB。

已接收但未持久化约 5 MB。

已持久化但未重放约 10 MB。

总重放积压约 20 MB。

如果主库已经提交了一笔交易，但副本尚未重放该事务，那么客户端从副本读取时，可能看到旧数据。

这就是系统设计中的 Replication Lag 和 Read-after-write Consistency 问题。

7.4 为什么说 The Log Is the Database？

从状态机视角来看：

𝑆
𝑛
=
Apply
⁡
(
𝑆
0
,
𝐿
1
,
𝐿
2
,
…
,
𝐿
𝑛
)
S
n
	​

=Apply(S
0
	​

,L
1
	​

,L
2
	​

,…,L
n
	​

)

其中：

𝑆
0
S
0
	​

：初始数据库状态。

𝐿
𝑖
L
i
	​

：第 
𝑖
i 条日志。

𝑆
𝑛
S
n
	​

：应用所有日志后的数据库状态。

只要拥有正确的初始快照、完整有序的日志，以及能够正确重放日志的执行机制，就可以重建目标状态。

数据文件可以看作日志历史的一种物化结果（Materialized State）。

但是传统数据库通常不会永久保留全部 WAL，因此不能只依赖当前剩余的 WAL 从零重建整个数据库。

这也是为什么数据库备份通常采用：

Base Backup + Incremental WAL Archive = Point-in-Time Recovery（PITR）

8. LSN 与 pageLSN：如何避免重复执行 Redo？
8.1 什么是 LSN？

LSN（Log Sequence Number）表示日志中的一个有序位置。

例如：

Plain text
LSN 100: P1, balance += 10
LSN 120: P2, insert record
LSN 150: P1, balance += 20
LSN 180: COMMIT T1

实际系统中的 LSN 通常与日志流中的字节位置相关，并不是简单的自增事务编号。

每个数据页的页头也保存一个 pageLSN，表示该页面已经应用的最新相关日志位置。

8.2 为什么 Redo 不能直接重复执行？

假设初始余额为 100，有一条日志：

Plain text
LSN 100: balance += 10

数据库已经执行：

Plain text
balance = 110
pageLSN = 100

此时数据页已经持久化，然后数据库发生崩溃。

如果恢复程序不检查 pageLSN，直接再次执行：

Plain text
balance += 10

余额就会错误地变成 120。

因此，日志操作本身不一定具有幂等性，但恢复机制可以通过 LSN 检查保证安全重放。

8.3 Redo 的判断条件

对于经典 ARIES 中普通的页更新日志，依次进行三个判断：

Python
Run
def should_redo(log_record, dirty_page_table):
    page_id = log_record.page_id
    lsn = log_record.lsn


    # 1. 页面不在脏页表中
    if page_id not in dirty_page_table:
        return False


    # 2. 日志早于页面可能需要恢复的位置
    if lsn < dirty_page_table[page_id].rec_lsn:
        return False


    page = read_page(page_id)


    # 3. 页面已经包含该修改
    if page.page_lsn >= lsn:
        return False


    return True

如果需要 Redo：

Python
Run
apply_redo(page, log_record)
page.page_lsn = log_record.lsn

上述是用于理解普通页更新的简化伪代码，实际恢复还需要处理页面分配、日志记录类型、并发控制和页面完整性等问题。

8.4 交互示例：pageLSN 如何决定是否重做
Redo 幂等性模拟
初始余额 100，三条日志均已持久化，且需要考虑重放
选择崩溃时磁盘上的 pageLSN
0
100
150
200

磁盘上的余额

100

LSN	日志操作	恢复操作	余额
100	+10	

Redo

	110
150	+20	

Redo

	130
200	-5	

Redo

	125
恢复后余额
125
恢复后 pageLSN
200

无论数据库崩溃时，磁盘上的页面已经应用了多少条日志，正确执行 Redo 后的结果都是 125。

这个机制使得数据库能够在恢复过程中再次崩溃，并重新运行恢复程序。

8.5 如果数据页本身只写了一半怎么办？

这是比 pageLSN 更深入的面试追问，涉及 Torn Page（页面撕裂）。

假设数据库页大小为 16 KB，而底层设备只能保证较小单位的原子写入。

数据库在写入 16 KB 页面时突然断电：

一个 16 KB 数据页的简化写入过程

如果页面头部已经写入新的 pageLSN，但页面后半部分仍然是旧数据，简单的 LSN 检查可能错误地跳过恢复。

因此数据库还需要额外机制：

数据库

	

典型保护机制




InnoDB

	

Doublewrite Buffer（双写缓冲区）




PostgreSQL

	

Full Page Writes（完整页镜像）




通用存储引擎

	

Checksum、原子页写入、Copy-on-Write

WAL 保证日志和数据之间的持久化顺序，但 WAL 本身并不自动保证数据页写入的原子性。

9. 常见误区与面试高频追问
9.1 十个常见误区

错误理解

	

正确理解




COMMIT 成功意味着数据页已刷盘

	

严格持久化模式下，必要日志已经持久化即可




未提交的数据不能写入磁盘

	

STEAL 策略允许未提交脏页刷盘




Redo 只重做已提交事务

	

ARIES 会重复历史，包括未提交事务




Undo Log 就是反向 Redo Log

	

Undo 描述如何撤销，Redo 描述如何重现，语义不同




Checkpoint 会提交所有事务

	

Checkpoint 不改变事务提交状态




Checkpoint 一定刷完所有脏页

	

ARIES Fuzzy Checkpoint 不要求这样做




write() 成功就是持久化

	

数据可能仍停留在易失性的操作系统缓存




Group Commit 会降低持久化

	

多个事务共享一次持久化，不必降低安全性




WAL 能防止所有数据损坏

	

还需要处理 torn page、介质损坏、日志损坏等问题




有 WAL 就不需要备份

	

WAL 可能被回收，也可能随整个存储设备一起损坏

9.2 高频面试追问

Q1：既然 WAL 已经写入磁盘，为什么还要写数据页？

数据页提供高效的随机访问，并让数据库可以推进恢复边界、回收旧日志，而不必每次查询都重放历史。

Q2：COMMIT 返回成功时，数据页一定已经在磁盘上吗？

不一定。NO-FORCE 策略允许数据页延迟刷盘，只要求必要的提交日志已经持久化。

Q3：数据库崩溃时，已提交事务的数据页还在内存中，怎么办？

根据持久化 WAL 执行 Redo，恢复丢失的内存修改。

Q4：未提交事务的数据页已经写入磁盘，怎么办？

ARIES/InnoDB 类系统通过回滚机制撤销其修改；其他 MVCC 架构也可以通过事务可见性等机制保证其不可见。

Q5：为什么 ARIES 不只 Redo 已提交事务？

先重复历史可以重建正确的物理状态及已有补偿操作，再有序回滚未完成事务。

Q6：Undo 执行到一半又崩溃怎么办？

ARIES 使用 CLR 记录回滚操作和剩余 Undo 位置，使恢复能够继续进行。

Q7：为什么不能在 Checkpoint 后直接删除所有之前的日志？

旧脏页、未完成事务的撤销链、复制副本和备份可能仍依赖这些日志。

Q8：WAL 写满了怎么办？

推进刷盘和日志回收边界；如果日志无法回收且空间耗尽，数据库可能阻塞写入或报错，不能随意覆盖仍需恢复的日志。

Q9：WAL 和文件系统 Journaling 是一个概念吗？

共享先记录日志再修改持久化状态的思想，但文件系统主要保护其结构与配置范围内的数据一致性，数据库还要保护事务语义。

Q10：同步复制就一定不会丢数据吗？

取决于提交确认是否等待副本持久化、故障范围以及故障切换协议是否选中包含该事务的副本。

Q11：事务提交成功，但客户端没有收到 ACK，怎么办？

提交结果可能不确定，需要通过唯一请求 ID、幂等键或事务状态查询避免重复执行。

Q12：WAL 本身写到一半就崩溃怎么办？

通过日志长度、校验和及有效记录边界识别不完整的日志尾部，只恢复有效的持久化日志。

其中 Q11 对交易系统尤其重要：数据库可能已经完成持久化，但网络连接在返回 ACK 之前断开。

例如：

Plain text
Client                      Database
  |                            |
  |----- Submit Order -------->|
  |                            | WAL persisted
  |                            | COMMIT success
  |                            |
  |<---- ACK lost -----X-------|
  |                            |
  |----- Retry Order --------->|

这时，客户端无法仅凭网络超时判断原事务是否提交。

正确的系统设计需要使用幂等请求 ID、唯一约束或其他去重机制，而不是无条件重试订单。

10. 与其他数据库及系统设计知识的联系
10.1 WAL 与 ACID

ACID 属性

	

相关机制




Atomicity

	

Undo、事务状态及恢复机制




Consistency

	

约束、事务逻辑、原子性和隔离性




Isolation

	

MVCC、锁、并发控制




Durability

	

WAL、fsync、可靠持久化存储

WAL 主要支撑原子性和持久性所需的恢复机制，但无法单独保证整个 ACID。

10.2 Undo Log 与 MVCC：一份日志，两种用途

在 InnoDB 中，Undo Log 不仅用于事务回滚，还用于构建历史数据版本。

假设一个账户依次经过三次修改：

Plain text
T10: balance = 100
T20: balance = 80
T30: balance = 60

当前数据页保存最新版本，旧版本通过 Undo 版本链构造。

示意：假设不同快照分别能够看到对应的已提交版本。Undo 通常保存用于构造旧版本的信息，而非完整行副本。

当旧事务的 Read View 不允许看到 T30 的修改时，就沿 roll_pointer 构造较早的版本。

因此 Undo Log 在 InnoDB 中具有双重作用：

用途

	

场景




Transaction Rollback

	

恢复事务修改前的状态




MVCC Version Reconstruction

	

为旧快照提供可见的历史版本

这也解释了为什么事务提交后，Undo Log 不一定立即删除：可能仍有旧事务需要读取历史版本。

只有当相关版本不再被任何活跃快照需要，并满足清理条件时，Purge 线程才能回收这些历史信息。

PostgreSQL 则采用不同的 MVCC 架构：旧 tuple 版本保存在表中，通过事务可见性和 VACUUM 管理，而不是依赖 InnoDB 式 Undo 版本链。

10.3 WAL 与 LSM Tree

在 RocksDB、LevelDB 等基于 LSM Tree 的存储引擎中，典型写入流程如下：

Write Request：Put(key, value)

WAL

顺序追加，故障恢复

MemTable

内存中的有序结构
崩溃后重建 MemTable
Flush

Immutable SSTables

SST 1

SST 2

SST 3

SST 4

Compaction

合并有序文件、清理过期版本

写入请求通常会同时更新 WAL 和 MemTable，之后 MemTable 达到一定大小，再被刷成 SSTable。

如果 MemTable 尚未刷盘就发生崩溃，可以通过 WAL 重建它。

两种存储引擎的区别：

对比

	

B+ Tree Storage Engine

	

LSM Tree Storage Engine




示例

	

InnoDB

	

RocksDB




WAL 写入

	

顺序追加

	

顺序追加




内存结构

	

Buffer Pool

	

MemTable




数据文件更新

	

通常更新已有页面

	

创建新的 SSTable




后台任务

	

Dirty Page Flushing

	

Flush + Compaction




WAL 恢复对象

	

页面及事务相关状态

	

尚未持久化的内存状态




主要写入成本

	

随机页写入等

	

Compaction 写放大

值得注意的是，LSM Tree 是日志结构化的存储设计，但 SSTable 不是 WAL 文件。二者承担不同职责。

10.4 WAL 与 Kafka、Raft、Event Sourcing

这三种系统共享“有序日志 + 状态重建”的思想，但不能简单认为它们都是传统数据库 WAL。

Kafka — Distributed Commit Log

Kafka 以追加式分区日志保存消息，消费者通过 offset 顺序消费并重建业务处理状态；日志本身就是其主要数据抽象，而不是辅助性的数据库 WAL。

Raft — Replicated State Machine

Raft 将状态机命令写入复制日志，通过多数派复制及提交规则建立一致的命令顺序，然后由各节点应用已提交日志。

Event Sourcing — 事件溯源

将业务事件而不是最终状态作为主要事实来源，通过历史事件重放生成当前状态，并使用快照缩短重建时间。

统一对比：

系统

	

日志内容

	

日志位置标识

	

恢复或重建目标




Database WAL

	

数据库内部修改

	

LSN

	

数据页及事务状态




Kafka

	

消息记录

	

Partition Offset

	

消费进度和下游状态




Raft

	

状态机命令

	

Log Index + Term

	

多节点一致状态




Event Sourcing

	

业务领域事件

	

Event Version / Sequence

	

业务实体当前状态

它们最根本的共同思想是：

与其每次直接修改复杂状态，不如先可靠地记录状态的变化，再通过有序重放构造状态。

10.5 在交易系统中的实际应用

假设设计一个证券交易订单系统：

Plain text
OrderAccepted
OrderPartiallyFilled
OrderFilled
OrderCancelled

这些事件可以构成持久化的订单历史。

数据库保存当前订单状态：

Plain text
order_id: 10001
quantity: 100
filled:   60
status:   PARTIALLY_FILLED

而事件日志保存如何到达这个状态：

Plain text
Event 1: OrderAccepted(quantity=100)
Event 2: OrderPartiallyFilled(quantity=40)
Event 3: OrderPartiallyFilled(quantity=20)

系统崩溃后，可以使用持久化状态、事件日志和正确的幂等处理机制重建订单状态。

不过，在交易系统中还必须考虑跨订单事件顺序、资金和持仓约束、外部成交回报对账、重复消息和故障切换，这些都不是 WAL 单独可以解决的。

11. 整个数据库知识体系中的位置

这个专题可以串联 SQL、事务隔离、MVCC、数据库锁、B+ Tree、操作系统 I/O 和分布式系统等知识，不应当仅作为一个孤立的日志概念来背诵。

12. 面试标准回答
30 秒版本

WAL 是 Write-Ahead Logging，核心规则是先持久化描述修改的日志，再允许对应的数据页写入磁盘。在严格持久化模式下，事务提交只需要保证必要日志已经持久化，不需要立即刷新所有数据页。

这使数据库能够把大量随机数据页写入转换成顺序日志写入，并通过 Redo 恢复已记录的修改，通过 Undo 撤销未提交事务，从而兼顾事务持久性、原子性和写入性能。

2 分钟进阶版本

经典数据库为了提高性能，通常采用 STEAL 和 NO-FORCE 缓冲池策略。前者允许未提交事务的脏页刷盘，后者允许提交时不强制刷新数据页，因此需要 Undo 和 Redo 恢复机制。

经典 ARIES 恢复分为三个阶段。Analysis 从最近有效的检查点开始，重建事务表和脏页表；Redo 从最小 recLSN 开始重复历史，通过 pageLSN 判断某条日志是否已应用；Undo 沿未完成事务的日志链反向回滚，同时生成 CLR，保证恢复过程中再次崩溃时能够继续回滚。

在提交路径上，通过 fsync 或等价机制保证 WAL 的持久化。由于 fsync 存在同步等待开销，数据库利用 Group Commit 将多个事务合并到一次持久化操作中，从而提高吞吐量。

Checkpoint 用于缩小恢复范围，而 WAL 还可以作为日志复制的来源，使副本重放主库的数据变化，进一步支持高可用和灾难恢复。

13. 面试前自测 Flashcards
Flashcard 1 / 15
已掌握 0 / 15
QUESTION
WAL 的两条持久化规则是什么？
点击卡片查看答案
上一题
查看答案
下一题
标记为已掌握
14. 推荐阅读资料

资料

	

推荐阅读内容




ARIES: A Transaction Recovery Method (1992)

	

经典恢复算法原始论文




PostgreSQL — Write-Ahead Logging

	

WAL 的工程实现




PostgreSQL — WAL Configuration

	

Checkpoint、fsync、同步提交




MySQL — InnoDB Redo Log

	

InnoDB 重做日志




MySQL — InnoDB Undo Logs

	

回滚与 MVCC




Designing Data-Intensive Applications

	

存储引擎、复制、事务和分布式日志




CMU 15-445 Database Systems

	

数据库系统课程中的 Logging & Recovery

建议优先掌握 ARIES 的恢复流程，再阅读 InnoDB 和 PostgreSQL 的具体实现，避免将经典理论算法与某个数据库的工程细节完全等同。

本文中的日志位置、存储延迟和吞吐量数字均为教学示例，而非实际数据库 benchmark。

15. 最终速记 Cheat Sheet

关键词

	

一句话记忆




WAL

	

日志先于数据页持久化




Redo

	

重现修改




Undo

	

撤销修改




STEAL

	

未提交脏页也能刷盘




NO-FORCE

	

提交时不必刷数据页




ARIES

	

Analysis → Redo → Undo




CLR

	

给回滚操作本身写日志




Checkpoint

	

缩小恢复范围




Fuzzy Checkpoint

	

允许事务在检查点过程中继续运行




LSN

	

日志流中的有序位置




pageLSN

	

页面已经应用的日志进度




recLSN

	

页面最早可能需要恢复的位置




prevLSN

	

同一事务上一条日志的位置




undoNextLSN

	

下一条需要撤销的日志




fsync

	

等待持久化完成




Group Commit

	

多个事务共享一次刷盘




Torn Page

	

数据页只完成了部分写入




Doublewrite Buffer

	

保护数据页免受部分写入损坏




Log Shipping

	

将日志发送给副本




PITR

	

基于备份和日志恢复至指定时间点

整个专题最值得记住的四句话：

Write the log before writing the data.

A committed transaction does not require its data pages to be flushed.

Repeat history first, then undo unfinished transactions.

A reliable ordered log, together with a valid starting state, can reconstruct database state.