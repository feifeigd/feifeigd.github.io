---
title: "面试题：一主两从的复制延迟到底被什么拉长——4 万行无主键 UPDATE 在从库要跑 576 秒、16 个 worker 只有 1 个在忙、WRITESET 在无主键表上悄悄退回 COMMIT_ORDER、以及把 RR 降到 RC 为什么能松开并行窗口"
date: 2026-12-24T09:00:00+08:00
draft: false
tags: ["backend", "mysql", "distributed", "performance", "interview"]
categories: ["Interview"]
description: "MySQL 复制延迟的四段拆解 + 四层机制。指标：Seconds_Behind_Source = 从库当前时间减 SQL 线程正在执行 event 的 timestamp，三个盲区（receiver 断了照样显示 0、applier 停了是 NULL、源库跑 600 秒的事务一到从库就让值跳 600 再回落）；能用的替代指标是 performance_schema.replication_applier_status_by_worker 的 APPLYING_TRANSACTION_IMMEDIATE_COMMIT_TIMESTAMP、gtid_retrieved 与 gtid_executed 的差集、pt-heartbeat 心跳表。大事务：GTID 与 Commit_order 只在事务边界推进，1 个事务只能占 1 个 worker，加上 8.0.27 起 replica_preserve_commit_order 默认 ON，后面 15 个 worker 全部卡在 Waiting for preceding transaction；11 列 100 万行的 UPDATE 在 binlog_row_image=FULL 下是 193 MB 一个事务，MINIMAL 是 31 MB。无主键表：ROW 格式没有主键就只能整行等值定位，8.0 默认 slave_rows_search_algorithms=INDEX_SCAN,HASH_SCAN，5.7 默认是 TABLE_SCAN；公开实测 4 万行 UPDATE 从 4 秒变 576 秒，两组数字都是平方增长，外推到 100 万行是 11 小时和 100 小时，有主键是 50 秒。WRITESET：COMMIT_ORDER 下并行度等于源库同一 commit window 里的事务数，低并发时 last_committed 等于前一个的 sequence_number，16 个 worker 只醒 1 个；WRITESET 的退化点是 DDL、外键父表、会话级 write set 设置不一致、history 满（默认 25000 个哈希，事务改 5000 行时窗口只剩 5 个事务）、binlog rotate、以及无主键表退回 COMMIT_ORDER；8.0 默认 COMMIT_ORDER，8.4 起 WRITESET 才是默认。RC：RR 的间隙锁与不匹配行锁把并发事务串起来，commit 组变小，从库并行度跟着掉；从库 worker 自己也跑在 RR 下，next-key 锁会让不同主键的 worker 互相等。"
---

> 这是「每日一题」专栏的第四十篇。上一篇是 [训练一个 7B 到底要多少卡时](/blog/2026/12/13/training-cost-mfu-interview)，按 AI → 后端 → 系统设计 的轮换，今天转回后端/分布式——正是上一篇文末预告的那一题：**MySQL 一主两从的复制延迟**。
>
> 先交代证据来源：这篇没有本机实测（这台机器上 mysqld 没跑起来，Docker CLI 也不在），所有「行为」类结论来自 MySQL 8.0 官方文档，所有「数量级」来自两个可核对的外部来源——百度智能云 RDS 文档里贴的无主键表 UPDATE 实测表（10k 到 40k 行分别耗时 28s/4s 一直到 576s/64s），以及 AWS Aurora MySQL 排障文档里的并行度案例（16 个 worker 有 15 个空转）。剩下的是纯乘除法，每个数都能用文中给的式子三行复算。
>
> 这题的价值在于：**同一个「延迟 5 秒」，在四个不同的地方产生，修法完全相反**。而最常见的错误是拿 `Seconds_Behind_Source` 当唯一信号——它在最需要数字的时候恰好是最假的。

{/* truncate */}

## 一、延迟有四段，别用一个数说话

一条写事务从源库提交到从库可见，走四段，每段都能单独堵：

| 段 | 发生在哪 | 堵住的典型原因 | 观测点 |
| --- | --- | --- | --- |
| 接收 | 源库 binlog dump 线程 → 网络 → 从库 receiver 线程 | 带宽、源库 binlog 太大、dump 线程被大事务占住 | `gtid_retrieved`、`Read_Source_Log_Pos` |
| 排队 | relay log 落盘 → coordinator 调度 | relay log 过小、`replica_pending_jobs_size_max` 不够 | `Relay_Log_Space`、worker 的 `LAST_QUEUED_TRANSACTION` |
| 调度 | coordinator 等依赖 | 依赖图退化成一条线（后文第四节的两种模式） | `replication_applier_status_by_worker` 里空转的 worker |
| 回放 | worker 真正执行 | 大事务（不可拆）、无主键表的逐行扫描、从库自身 IO/CPU 不够 | `APPLYING_TRANSACTION` 的 GTID 长时间不变 |

面试官问「你们延迟多少」，只答一个秒数是失分的。正确答法是先说口径，再说是哪一段。

## 二、Seconds_Behind_Source 的三个盲区

它的定义是：**从库当前时间 − SQL（applier）线程正在执行的这个 event 上记录的 timestamp**。注意它不是在量「数据有多旧」，而是在量「当前这个 event 是多久以前在主库产生的」。三个后果：

1. **receiver 已经断了，它照样显示 0**。applier 追平 relay log 就返回 0，此时若网络断了、源库还在写，relay log 不再增长，指标一动不动地显示 0——一个自信的假零。
2. **applier 停了返回 NULL**，也就是你最想知道「为什么没在跑」的时候，它把答案删了。
3. **源库跑了个 600 秒的 UPDATE，从库一开始 apply 这个事务，值直接跳成 600 秒，然后一边 apply 一边往下降**。因为这个事务的 event timestamp 是源库执行时写的，它本来就「600 秒前」产生的。AWS 的文档专门描述了这种「突然尖刺 + 快速回落」是正常现象，不是延迟真的到过 10 分钟。

另外，多线程复制下它只是个粗略值：官方文档自己写着它基于 `Exec_Source_Log_Pos`，**不一定反映最近提交的那个事务的位置**。8.0.46 里 `SHOW REPLICA STATUS` 还保留这个字段，但别拿它做告警阈值。

更靠得住的三个替代指标：

```sql
-- 1) 每个 worker 正在 apply 的事务，距今多久（perf schema 口径）
SELECT WORKER_ID,
       APPLYING_TRANSACTION,
       TIMESTAMPDIFF(SECOND, APPLYING_TRANSACTION_IMMEDIATE_COMMIT_TIMESTAMP, NOW()) AS lag_s
FROM performance_schema.replication_applier_status_by_worker;

-- 2) 接收了但没回放掉的 GTID（这一条能抓出 receiver 断掉的假零）
SELECT GTID_SUBTRACT(RECEIVED_TRANSACTION_SET, @@global.gtid_executed) AS pending
FROM performance_schema.replication_connection_status;
```

3）**心跳表**（pt-heartbeat 的做法）：源库每 100ms 往一张单行表写一次 `NOW(6)`，从库上算 `NOW(6) − 那一列`。它量的是「我读到的最新数据有多旧」，与线程状态无关，是唯一能同时覆盖四段延迟的指标。

## 三、大事务：两个从库为什么「卡在同一个位点」

这是面试官最爱追问的场景：一主两从，两个从库的 `gtid_executed` 同时停住不动，`SHOW PROCESSLIST` 里各有一个 worker 在执行同一条 UPDATE，另外 14 个 worker 状态是 `Waiting for preceding transaction to commit`。四个机制叠在一起：

**（1）事务是原子推进的。** GTID 集合与提交顺序只在事务提交边界前进，一个大事务在 apply 完之前，`gtid_executed` 不会从它身上越过去。所以两个从库肉眼可见的进度停在同一个 GTID 上——不是它们一样慢，是这一个事务把可见进度切成了两段。

**（2）一个事务只能占一个 worker。** 并行复制的最小调度单位是事务，不是行。事务里 100 万行 row event 由同一个 worker 顺序回放，剩下的 worker 全空。

**（3）8.0.27 起 `replica_preserve_commit_order` 默认 ON。** 后面的小事务可能早就被别的 worker 执行完了，但为了保持提交顺序，它们必须等前面那个大事务提交后才对外可见。这就是那句状态串的出处。这一条很关键：**它把「局部并行」在观测上抹成了「完全串行」**，指标上看不到后面已经做完的工作。

**（4）体积。** 拿一张 11 列的表算：`id BIGINT`（8 B）+ 8 个 `INT`（32 B）+ `status TINYINT`（1 B）+ `created_at DATETIME(5)`（5 B）+ 平均 40 B 的 `VARCHAR(64)`，一行 86 B。ROW 格式下每行一条 row event：19 B 事件头 + 2 B 列位图 + 前镜像 86 B + 后镜像 86 B。

| 设置 | 每行 | 100 万行一个事务 |
| --- | --- | --- |
| `binlog_row_image=FULL`（默认） | 193 B | **193 MB** |
| `binlog_row_image=MINIMAL`（只改一列） | 31 B | **31 MB** |

193 MB 不是「一段数据」，是**一个事务**。它要完整穿过网络、落进 relay log、被一个 worker 顺序回放；`replica_pending_jobs_size_max`（8.0 默认 128 MB）还会让 coordinator 在把事件塞给 worker 时等内存。顺带说明从库为什么要开着 binlog：8.0 里 `log_replica_updates` 默认 ON，从库也要写一遍 binlog，所以这 193 MB 的量在从库再写一次（`binlog_transaction_compression=ON` 是 8.0.20 加的唯一缓解手段，zstd 对这类行镜像通常能压出数倍，但压不到零）。

**回放比主库慢多少？** 主库执行 `UPDATE t SET status=1 WHERE ...` 是一次顺序扫描加一批聚簇索引写；从库是 100 万次独立的行定位（每行一次 B-tree 查找），再各自维护二级索引、undo、redo。单行按 20 到 100 微秒算是 **20 到 100 秒**，而主库同样的语句可能十几秒——这就是为什么「主库 15 秒的操作」在监控上能变成「从库 2 分钟」。

怎么在源库上提前抓到它？AWS 文档给的那条很实用：

```sql
SELECT trx_id, trx_started, trx_rows_modified, trx_query
FROM information_schema.innodb_trx
WHERE trx_rows_modified > 10000
ORDER BY trx_started;
```

修法只有一条主线：**拆**。用主键游标分批（每批 1000 到 5000 行，每批一个短事务），或者干脆用 `gh-ost` / `pt-osc` 这类会自动拆批的工具；DDL 同理。

## 四、无主键表：从库回放是 O(n²)

ROW 格式的 row event 里没有主键时，从库拿不到「一行在 B-tree 里的地址」，只能用**整行所有列的等值比较**去定位。表上没有可用索引，就只能扫表。MySQL 8.0 的默认值是 `slave_rows_search_algorithms=INDEX_SCAN,HASH_SCAN`（8.0.2 起改的默认值；5.7 和更早默认是 `INDEX_SCAN,TABLE_SCAN`，也就是**每处理一行做一次全表扫描**）。

百度智能云 RDS 文档里那张公开实测表（无主键、无索引表上做 UPDATE，量从库延迟）：

| 更新行数 | TABLE_SCAN（旧默认） | TABLE_SCAN + HASH_SCAN | 单行耗时（旧 / 新） |
| --- | --- | --- | --- |
| 10,000 | 28 s | 4 s | 2.8 ms / 0.4 ms |
| 20,000 | 144 s | 17 s | 7.2 ms / 0.85 ms |
| 30,000 | 325 s | 35 s | 10.8 ms / 1.17 ms |
| 40,000 | 576 s | 64 s | 14.4 ms / 1.6 ms |

注意两列的增长率：行数翻 4 倍，耗时变成 20.6 倍（旧）和 16.0 倍（新）。**两组都是平方**，HASH_SCAN 只是把常数压下来一个量级（4 万行时 9 倍），它不改变复杂度——哈希表也是按这次操作涉及的整表规模建的。所以：

- 100 万行的表、一次改 100 万行：旧默认 `576 × (100 万 / 4 万)² = 576 × 625 = 360,000 秒 ≈ 100 小时`；HASH_SCAN 是 40,000 秒 ≈ 11 小时。
- 同规模但有主键（每行 50 微秒）：**50 秒**。

**11 小时和 50 秒，差 800 倍；100 小时和 50 秒，差 7200 倍。** 这就是「加个主键」这件事在复制链路上的真实价格，比它在查询优化上的价格陡得多——主库慢一点你能看见，从库的平方增长是在延迟里悄悄发生的。

两个补丁要分清主次：临时止血是确认 `slave_rows_search_algorithms` 含 `HASH_SCAN`（该变量已被标记 deprecated，因为默认值已经是最优组合）；根治是给每张表加主键——而且它同时治好第四节的病。

## 五、WRITESET 什么时候退化成单线程

现在讲「并行度」。并行复制按依赖图调度，节点是事务，边是「必须在前」。依赖有两种算法，出在源库，写进 binlog 的两个逻辑时间戳（`last_committed` 与 `sequence_number`）：

**COMMIT_ORDER（8.0 默认）**：两个事务的 commit window 有重叠就算独立。commit window 从「事务最后一条语句执行完」到「存储引擎提交完成」。好处是不需要额外计算；坏处是并行度完全由源库的并发度决定：

| 源库同时提交的事务数 k | 从库最多并行的 worker | 空转 worker（16 个 worker） |
| --- | --- | --- |
| 1 | 1 | 15 |
| 2 | 2 | 14 |
| 4 | 4 | 12 |
| 8 | 8 | 8 |
| 16 | 16 | 0 |

低并发时 `last_committed` 就等于前一个事务的 `sequence_number`，每个事务都被标成依赖前一个——**两个业务上毫无关系的表，也会被排成一条线**。AWS 文档里那个 16 个 worker 空转 15 个的案例，成因就是 group commit 里只有一两个事务。此时唯一的旋钮是 `binlog_group_commit_sync_delay`（8.0 默认 0）：让 flush 之前等几微秒，把更多事务打包进同一个 commit group。官方文档明确说了这个收益的前提是 `replica_parallel_type=LOGICAL_CLOCK` 且 `binlog_transaction_dependency_tracking=COMMIT_ORDER`——**换成 WRITESET 之后它就没用了**，因为 WRITESET 本来就不看时间窗口（AWS 和 Percona 两边的文档都这么说）。代价是源库事务延迟上升，低并发业务被拖慢 30%（Percona 的测试）。

**WRITESET（8.0.1 引入，8.0.35 deprecated，8.4 起成为唯一行为）**：按改动的行算哈希，两个事务的写集不相交就能并行。并行度与提交时机无关，所以低并发也能并行。但它有一串「退化点」，每一条都会让你以为开了并行、其实没有：

| 退化点 | 后果 |
| --- | --- |
| 表没有主键或唯一键 | 文档明确规定退回 COMMIT_ORDER 口径 |
| 事务里有 DDL | 强制一个 serialization point，之后的都算依赖之前的 |
| 改的是外键的父表 | 同上 |
| 会话级 `transaction_write_set_extraction` 与全局值不同 | 同上（这一类最隐蔽） |
| history 被填满（默认 `binlog_transaction_dependency_history_size=25000` 个哈希） | 整张历史表清空，出现锯齿：每 25000 个哈希掉一次并行度 |
| binlog 切换文件 | 同上，进度从头算 |

history 那条值得算一遍，因为它和事务大小直接相乘：25000 个哈希能覆盖多少个事务的依赖历史？

| 单事务改的行数 | 历史能回看的窗口（事务数） |
| --- | --- |
| 1 | 25,000 |
| 100 | 250 |
| 1,000 | 25 |
| 5,000 | 5 |
| 25,000 | 1（到这就等于没有并行） |

也就是说：**一个改 100 万行的大事务，自己就吃光了 25000 个哈希**，下一个事务立刻撞上 serialization point，前后全部串行。大事务在这一维度上又一次独自作恶——它同时是「占满一个 worker」和「清空依赖历史」的双杀。

还要注意 `binlog_row_image`：WRITESET 依赖唯一键哈希，而 `MINIMAL` 的前镜像只剩主键、后镜像只剩被改列，唯一键凑不齐时写集就是 partial；文档说「空或部分写集」的事务一律退回 COMMIT_ORDER 口径。所以**「我把 binlog_row_image 改成 MINIMAL 省带宽」和「我开了 WRITESET 提并行」这两件事是互相抵消的**，改之前要用 `mysqlbinlog --verbose` 看 `last_committed` 有没有真的变松。

几个版本事实，面试里当加分项说：`replica_parallel_workers` 默认 4（8.0.27 起，之前是 0，即单线程）；`replica_parallel_type` 8.0.27 起默认 LOGICAL_CLOCK（之前是 DATABASE，按库并行），8.0.29 起 deprecated；`replica_preserve_commit_order` 8.0.27 起默认 ON；`binlog_transaction_dependency_tracking` 在 8.4 被删掉，因为 WRITESET 成了唯一行为。

## 六、RR 降到 RC：松开的是并行窗口

面试官常说「我们线上隔离级别是 RC」，很多人答不出它和复制延迟有什么关系。两条独立的因果：

**（1）源库侧：并行窗口被间隙锁压扁。** RR 下，范围 UPDATE/DELETE 加 next-key lock（行锁 + 间隙锁），间隙锁会挡住并发事务往这个区间 `INSERT`；同时 UPDATE 扫过但不匹配的行，在 RR 下也持有锁。结果是一批本来无关的写事务在源库被排成队，能同时待在 commit window 里的事务数 k 从 16 掉到 1 到 2——而 COMMIT_ORDER 的并行度就等于 k（见上表：k=2 时 16 个 worker 只醒 2 个）。RC 下 InnoDB 只对需要改的行加锁（不匹配的行用半一致读提前放锁），并且除外键检查和重复键检查之外**不取间隙锁**，于是同样的并发量在源库能重叠得更充分，commit group 变大，binlog 里的 `last_committed` 变松，从库并行度跟着上去。Google Cloud SQL 的延迟排障文档也是直接建议「在从库把隔离级别降到 READ COMMITTED 可能更快」，Group Replication 的多主模式文档里同样推荐 RC。

**（2）从库侧：worker 之间不再互相等。** applier 自己的会话隔离级别默认也是 RR。两个 worker 分别 apply「改主键 100 和改主键 200」的行事件，如果走二级索引范围，RR 下会各自在相邻区间上取 next-key 锁，彼此等；RC 下只锁行，互不干扰。这也是「把 `transaction_isolation` 设成 READ-COMMITTED」在从库上被广泛使用的原因。

示例化一下差别（假设值，不是实测）：16 并发事务，平均 commit 组 k 从 2 变 8，在只受 commit window 限制的前提下，从库吞吐能从 2 倍提升到 8 倍。代价也要说清楚：RC 下同一事务内两次读可能读到不同值，依赖 RR 语义的业务代码得改成一次读到位或显式加锁；另外 RC 必须配 `binlog_format=ROW`（8.0 默认已经是），否则主从数据会漂。

## 七、一主两从的排查顺序

按这个顺序走，基本不会绕圈：

1. **先判性质**：`Seconds_Behind_Source` 是「尖刺后回落」（大事务到站）还是「持续爬升」（吞吐不够、依赖串行）。
2. **判哪一段**：`RECEIVED_TRANSACTION_SET` 比 `gtid_executed` 多 → 卡在排队或回放；两者相等但源库还在涨 → 卡在 receiver。
3. **判谁在忙**：`replication_applier_status_by_worker` 里只有一个 worker 的 `APPLYING_TRANSACTION` 在动 → 大事务或者并行度 1。
4. **判并行度为什么低**：`mysqlbinlog --verbose --base64-output=decode-rows` 看 `last_committed`，若每行都是前一个的 `sequence_number`，就是 COMMIT_ORDER 没东西可并；再查源库的变量是不是还是 `COMMIT_ORDER`、有没有无主键表、是不是 DDL 在刷 serialization point。
5. **判是不是无主键**：查 `information_schema` 里没有主键的表，再确认从库 `slave_rows_search_algorithms` 是否含 `HASH_SCAN`。
6. **改**：拆大事务、加主键、开 WRITESET（源库）、按需给 `binlog_group_commit_sync_delay` 几十到几百微秒、从库 worker 调到 8 到 16、评估 RC。

有个细节值得记住：**源库上未提交的长事务不会引起延迟**，binlog 是提交时才写的。只有已提交的写入量算延迟。所以「我们有一堆长事务」和「复制延迟高」之间没有直接因果，除非它们提交了。

## 八、面试里如果只能记十句

1. `Seconds_Behind_Source` 是「从库当前时间减去正在执行的 event 的 timestamp」，不是数据年龄；receiver 断了显示 0，applier 停了显示 NULL，大事务到站时数字会跳成事务在源库的耗时再回落。
2. 信得过的三个指标：perf schema 的 worker 提交时间戳、`GTID_SUBTRACT(received, executed)`、心跳表。
3. 延迟有四段：接收 / 排队 / 调度 / 回放，答延迟前先说清是哪一段。
4. GTID 与提交顺序只在事务边界推进；一个事务只占一个 worker；`replica_preserve_commit_order` 从 8.0.27 起默认 ON，会把后面的小事务的完成度从观测上抹掉。
5. 11 列 100 万行的 UPDATE，`binlog_row_image=FULL` 是 193 MB 一个事务，`MINIMAL` 是 31 MB；从库回放是 100 万次行定位，按 20 到 100 微秒算是 20 到 100 秒。
6. 无主键表在 ROW 复制下只能整行等值定位：4 万行 UPDATE 从 4 秒（HASH_SCAN）到 576 秒（全表扫），两组数字都按平方增长；100 万行外推是 11 小时和 100 小时，有主键是 50 秒。
7. `slave_rows_search_algorithms` 8.0 默认已是 `INDEX_SCAN,HASH_SCAN`（5.7 是 `TABLE_SCAN,INDEX_SCAN`），变量本身已 deprecated，根治只有加主键。
8. `COMMIT_ORDER` 的并行度等于源库同一 commit window 里的事务数，低并发时 `last_committed` 就是前一个的 `sequence_number`，16 个 worker 只醒 1 个；这时只能靠 `binlog_group_commit_sync_delay` 人工造组，而 WRITESET 不靠它。
9. WRITESET 的退化点：无主键/唯一键、DDL、外键父表、会话级 write set 设置不一致、history 满（默认 25000 哈希，事务改 5000 行时窗口只剩 5 个）、binlog rotate；8.0 默认是 COMMIT_ORDER，8.4 起才是 WRITESET 默认。
10. RC 的收益不只读视图：去掉间隙锁与不匹配行锁之后，源库 commit 组变大（并行窗口松开）、从库 worker 之间不再因 next-key 锁互等；代价是不可重复读，业务要自己兜。

如果面试官继续追问，最值得展开的是第 4 句和第 9 句：前者证明你拆过指标而不是背过定义，后者证明你知道「我开了并行复制」和「并行真的生效了」之间隔着一堆退化条件。

**相关阅读**

- [InnoDB 的四种隔离级别到底隔离了什么](/blog/2026/11/15/innodb-mvcc-isolation-lock-interview)
- [在线分库分表的平滑扩容](/blog/2026/10/03/online-sharding-expansion-interview)
- [恰好一次的消息队列](/blog/2026/12/05/exactly-once-message-queue-interview)
- [训练一个 7B 到底要多少卡时](/blog/2026/12/13/training-cost-mfu-interview)

*明日预告：按轮换转到系统设计——「设计一个能扛热点行的计数器系统（点赞数/播放量）：Redis 分片计数怎么避免大 key、批量合并回源时怎么不丢更新、和 MySQL 对账对不平的时候从哪一头查、以及为什么一个热点行的 UPDATE 会同时把主库和两个从库一起拖死」。*
