---
title: "PostgreSQL探活阻塞案例分析：pg_stat_statements文本膨胀与锁等待"
slug: "pg-stat-statements-lwlock"
date: 2026-12-31
draft: false
categories: [PostgreSQL案例]
description: "一次PG探活阻塞的排查：pg_stat_statements文本膨胀到9GB，查看视图和新SQL插入争抢LWLock，首次select 1出现秒级等待。"
showHero: false
---
## 现象

PG库select 1阻塞，等待事件为pg_stat_statements 
活动会话飙升，大概阻塞几分钟后数据库自行恢复。

抓取现场，有个pid持有LWLock pg_stat_statements的LW_EXCLUSIVE锁，从sql文本看只是一个普通的业务SQL。并发现磁盘上的pgss文件有9GB。

## 特性解读


- 这个pg_stat_statements插件用来统计数据库里每一类 SQL 执行了多少次、花了多少时间、读写了多少数据块等信息，供性能分析使用。
- 它必须在数据库启动时加载，因为统计数据放在所有会话共享的内存里，所有会话都会往同一份统计里累加。
- 同一种结构的 SQL 会合并成一条统计：语句里的数字、字符串等常量会被替换成参数占位符。只差一个查询条件的两次查询会被算作同一条 SQL；而表名不同或语句结构不同，就算不同的 SQL。
- **每条统计在内存里只保存各项计数器、这条 SQL 的标识、以及 SQL 文本在磁盘文件里的位置，不保存 SQL 文本本身**。内存大小在启动时就按配置的最大条目数固定分配好，运行中不能扩大。
- **SQL 文本统一保存在数据目录下的一个临时文本文件里。第一次出现某条 SQL 时，把它的文本追加到文件末尾；以后同一个 SQL 再执行，只更新内存中的计数，不再写文件。**
- 所有会话和后台查询共用同一把全局锁。一般执行语句只需要用共享模式短时间读取和更新计数，互不阻塞；但有**两种情况必须独占这把锁：一是出现了从未见过的新 SQL，需要往内存统计表里插入一行；二是执行清零操作。**
- 统计表满了以后，会按照一个会随时间衰减的执行次数得分，淘汰得分最低的少量条目，给新 SQL 腾位置。被淘汰 SQL 的文本不会立刻从磁盘删除，只是变成无人引用的内容继续占空间。
- 磁盘上的文本文件只增不减，为了让空间可控，**插件会检查文件大小：当文件膨胀到一定程度，在下一次出现新 SQL 时，它会把整个文件读出来，只保留仍然有效的文本重新写一遍并截断文件。这一步耗时与文件大小成正比，而且是在独占锁内进行的。**
- 查看统计的视图会遍历所有条目并一次性生成全部结果，外层的筛选和排序是在全部数据生成之后才执行的；**显示SQL 文本的默认模式还要读取整个文本文件并复制每条文本。整个过程都占用共享锁，别人想插入新条目或清零就会被挡住。**
- 清零操作会删除内存里的统计条目，当所有条目都删光时会把文本文件清空；清零之后，原来见过的 SQL 再次执行会被当成新 SQL，重新写入文本并重建条目。
- 正常关闭数据库时，插件会把内存里的统计连同 SQL 文本写到另一个持久化文件里；下次启动时读回来，再删除这个持久化文件。数据库崩溃或强杀则不会保存，重启后统计从零开始。
- **性能开销主要来自两处：所有会话争抢同一把全局锁；独占锁期间如果发生全表淘汰或文本文件整理，会持续较长时间，期间其他语句都要排队等待。SQL 文本文件越大、新SQL出现越频繁、清零越频繁、查看视图越频繁，等待就越容易发生**。


## pgconfeu2026对pg_stat_statement的锐评
![pgconfeu2026：大量唯一SQL导致LWLock独占](/img/pgss-pgconfeu-1.webp)
![pgconfeu2026：大SQL文本导致全文件GC和视图扫描](/img/pgss-pgconfeu-2.webp)
## GC的触发条件

```text
   1) extent  >=  512 字节 × pgss_max         // 文件不能太小
   2) extent  >=  mean_query_len × pgss_max × 2   // 必须有 ≥50% 的"膨胀"                                                                               
```

 两个条件都不满足 → return false，不 GC。
 两个都满足 → 返回 true，进入独占锁内的 gc_qtexts() 重写。

 含义：

- 条件 1：文件至少达到「每条目 512 字节」这个下限，避免小文件无谓 GC。
- 条件 2：当前文件大小 extent 已经是「理想总占用（平均文本长 × 条目数）的 2 倍以上」，即证明积累了 ≥50% 的孤儿空间（被淘汰条目留下的空洞文本），此时压缩才有意义。
- 注释里明确写了维护 mean_query_len 就是为了防止 thrashing——只要大多数 SQL 都是大文本（没有膨胀），就不会反复 GC。

> 例如 pgss_max=5000、平均文本 200 字节：理想约 1MB；文件涨到 ≥2MB 且 ≥2.4MB(512×5000) 才会触发。

**简单理解，即便query条数满了也不是随时都在清理，清理是为了处理空间空洞，有一定空洞才会清理，也就是GC**

## 调整track_activity_query_size有没有用

track_activity_query_size 只影响 pg_stat_activity.query，不影响 pg_stat_statements 的 pgss_query_texts.stat 文件。

 两者是两套独立的机制，存的是不同的东西、用不同的存储：
| 项 | pg_stat_activity.query | pg_stat_statements 的文本文件 |
| --- | --- | --- |
| 存什么 | 当前正在执行的那条 SQL 的原始文本 | 已执行过的每类 SQL 的归一化文本 |
| 存在哪 | 每个后端进程的本地内存（进程内 ring buffer） | 共享目录的磁盘文件 pg_stat_tmp/pgss_query_texts.stat |
| 大小控制 | track_activity_query_size（默认 1024 字节） | 无上限常量；append 增长，靠 gc_qtexts 回收 |
| 文本形态 | 原始 SQL（字面量原样） | 归一化后的 $1/$2... 版本 |
| 改大影响 | 每个连接多占内存（connections × size），可能上 GB | 完全无关 |
| 改小影响 | 长 SQL 被截断显示，但执行/统计不受影响 | 完全无关 |

 所以：

 - 调 track_activity_query_size 只是改 pg_stat_activity 里能看到多长的当前语句；它不会让 pgss_query_texts.stat 变大或变小，也不会改变 pgss 那把 LWLock 的行为。
 - 反过来，pgss 文件里存的是归一化文本（常量已替换成 $n），本来就比原始 SQL 短；它的大小由“不同 SQL 结构的种类数 + 平均文本长度 + GC 是否及时”决定，跟你能不能在 pg_stat_activity 里看到完 
   整原文没关系。

 唯一需要注意的“串味”场景：如果你之前怀疑某个慢查询被截断看不全，想调大 track_activity_query_size 来抓全文本——这是对的、对排查有帮助；但它解决的是观测盲区，不是 pgss 那个等待事件本身。

## 测试
### A. 如何产生GB级的 pgss_query_texts.stat
很好模拟
10000 条互不相同的 400KB 大文本 `EXPLAIN (FORMAT JSON) SELECT '<payload>'` 在 53.6s 内把文本文件从 8.6KB 写到 4GB。
这么大的SQL文本意味这什么？假设10GB的pgss文件，有1w条query（`pg_stat_statements.max`参数默认5k，这个库调整为了1w），那么每条平均约1MB。
一本三国演义的大小不到2MB，每条sql文本都是半本三国演义，是分上下部写是吧？

### B. 复现并发下的 LWLock/pg_stat_statements 等待

监控 `select * from pg_stat_statements limit 1;（showtext=true）`：单次 3.8~5.6s（24 次迭代均如此）。
pstack 抓到监控自身栈：

```text
pg_stat_statements_internal(showtext=true):1654 → qtext_load_file:2164 → __read_nocancel 即在持有 SHARED 锁期间重读整个 4GB 文本文件（源码 1633-1661 行：并发 writer 存在时，SHARED 下的重载无法避免）。
```
同时并发新 SQL 出现成片等待：wait_event=pg_stat_statements 采样 134 次（wait_event_type=LWLock 135 次），最长等待 2.674s。新 queryid 需从 SHARED 升级 EXCLUSIVE 建条目，被监控的整文件读锁死。
### C. 裸敲 select 1 首次慢、后续 ms

11 轮表满淘汰（每轮 entry_dealloc 淘汰 5%≈500 条）后，新库 probe04 首次 select 1：3.436s，文本文件 4,000,632,338 → 0；同库第二次 select 1：0.000s（另一轮 psql 复测：2.758s → 0，第二次 0.011s）。
pstack 两次快照（pid 244349）：

```text
1.888s：__read_nocancel ← qtext_load_file:2164 ← gc_qtexts:2287 ← pgss_store:1372 ← pgss_post_parse_analyze:890 ← parse_analyze ← exec_simple_query "select 1;"
3.449s：unlink ← gc_qtexts:2412 ← pgss_store:1372 ← …（同一句 select 1）
```
机制：**select 1 在该库是首次出现的新 queryid；need_gc_qtexts() 的 extent >= mean_query_len*max*2 条件在第 11 轮淘汰后翻转为真，于是新条目路径在 EXCLUSIVE 锁内执行 gc_qtexts：qtext_load_file 尝试读入整个 4GB（失败返回 NULL）→ gc_fail 分支把所有 entry 文本置 query_len=-1、unlink 文本文件重建为空、extent=0。整个过程持 EXCLUSIVE，卡住所有请求；第二次 select 1 已有条目，只走 SHARED 查找+计数，直接返回，所以是 ms 级。**。

## 现场的pgss文件分析
(AI分析的，原文件当然是太大了打不开（打得开也让ai分析~）)
对9G的pgss文件分享，sql长度分布直方图：
| 长度区间 | 记录数 | 占比 | 说明 |
| --- | --- | --- | --- |
| 0–64 B | 370 | 3.9% | BEGIN/COMMIT/小 DDL（无常量 → 不归一化，正常） |
| 64–256 B | 1262 | 13.1% | 小语句 |
| 256 B–1 KB | 4113 | 42.8% | 中等语句（绝大多数已归一化） |
| 1–4 KB | 1549 | 16.1% | 较大语句（大多已归一化） |
| 4–16 KB | 492 | 5.1% | 归一化上限附近的语句 |
| 16–64 KB | 521 | 5.4% | |
| 1 MB – ∞ | 1163 | 12.1% | ★ 这些吃掉了几乎全部 9.7 GB |
1MB以上的SQL几乎占用所有文件大小，所以问题主要是MB级的SQL文本。
分析后主要有几点：
 - 一个SQL文本 15MB，太大。应该从分段、绑定变量、其他写入方式等去优化
 - 其他平台的`EXPLAIN ` 和 `EXPLAIN (json)`将大SQL tripple

## 解决方案

临时方案：
低峰期执行`pg_stat_statements_reset()`

长期方案：
- 业务侧参数化或剔除 MB 级动态INSERT（最重要）
- pg_stat_statements参数调整：
```conf
pg_stat_statements.track_utility =false  ## 不记录explain
pg_stat_statements.max = 3000
pg_stat_statements.track = top
```

## 最后
那么这个SQL文本是谁写到15MB的呢？
AI生成的


## 参考

https://www.postgresql.eu/events/pgconfeu2026/sessions/session/8552/slides/954/pg_stat_statements_v14_pgeu_community_events.pdf
https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-rpg-lwlockpgstat.html