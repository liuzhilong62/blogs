---
title: "案例：SQL执行计划没变怎么还偶发变慢"
slug: "pg-limit1-id-bloat"
date: 2026-12-28
draft: false
categories: [PostgreSQL案例]
description: "同一条SQL、同一个Index Scan，批量更新后从2ms变200ms；根因是索引项指向死堆元组，第一次扫描逐个回表。"
showHero: false
---
## 问题现象

正常情况下，`select * from tab where id=62 limit 1`大约2ms，`EXPLAIN`显示走`Index Scan`。大表批量更新id后，同一条SQL、同一个`Index Scan`计划，变成200ms，计划没有变化。

## 简单解释

为什么从2ms变200ms？

慢的原因不在计划。批量更新后，同一个id下的索引项大部分还指向已经死的堆元组，唯一活着的那条索引项排在最后。不排序时，`LIMIT 1`按索引顺序取第一条可见行；Index Scan要先一条条回表，确认前面那些索引项指向的堆元组不可见，最后才找到活行。

这种慢通常出现在批量更新后的第一条Index Scan。第一次扫描会顺手把这些索引项kill成LP_DEAD，后面同一条SQL就快了。如果线上一直慢，先看计划是不是Bitmap、有没有长事务，或者每次批量更新又在产生新的死元组。

### 相关机制

- 页剪枝：SELECT扫描到堆页时会在扫描线程里同步执行页剪枝，把死元组标成LP_DEAD并回收页内空间；UPDATE只调用PageSetPrunable，不剪枝。长事务把OldestXmin钉住时，剪枝也做不了。
- HOT：UPDATE不改索引列、且新版本能放进同一页时才走HOT，索引项指向链头，后续版本靠ctid链找；改id就缺了这个条件，更新会新增索引项。
- kill index item：Index Scan回表确认整个HOT链对当前所有事务都dead（all_dead）后，用kill_prior_tuple把对应索引项标成LP_DEAD，后续扫描不再回堆；只标不删。Bitmap计划不设置kill_prior_tuple。
- index deduplication：PG13引入，把同一个key的多个TID合成一个posting list，索引只存一份key，减少索引体积和页分裂；kill要求posting list里的堆元组全部dead，只要还有活版本，整段索引项就还在。
- Deleting entire pages during VACUUM：VACUUM删掉死索引项后，如果整个索引页已经没有活项，btree会先把该页标成half-dead，再unlink成deleted，后续扫描不再访问；deleted页不会立刻回收，PG14起同一轮VACUUM在安全后可以把新删页放进FSM，长事务会挡住。
- bottom-up deletion：PG14加入，在btree插入新项、页快满或要分裂时，尝试删除页内同key的死重复索引项；由插入路径触发，不是查询时清理，也需要indexUnchanged提示或唯一索引的版本churn，本测试是PG13。
- bitmap index scan：Bitmap Index Scan先把所有匹配ctid生成bitmap，Bitmap Heap Scan再按页回表；它不走kill_prior_tuple，死索引项不会在这次扫描里被kill，可能一直慢到VACUUM。

也可以看我之前的文章[^1]。

最相关的是kill index item和索引项按TID排序。

### 图解

**HOT**

![HOT](/img/hot-update.webp)

索引只指向链头，更新出来的新版本在堆页里用ctid串成HOT链，索引不新增条目。来源：[^2]，图7.2。

**kill index item**

![kill index item](/img/kill-index-item.webp)

索引扫描回表确认堆元组dead后，把叶子页里对应的索引项标成LP_DEAD（图上dead=t）；只标叶子页索引项，Bitmap计划不走这条路径。来源：[^3]。

**index deduplication**

![index deduplication](/img/dedup-posting-list.webp)

原来同一个key每条索引项各存一次，dedup合成一个key加posting list，TID数组指向各个堆版本；kill要求整个list的堆元组都dead。来源：[^4]，slide 27。

**Deleting entire pages during VACUUM**

![Deleting entire pages during VACUUM](/img/vacuum-page-deletion.webp)

VACUUM清理空索引页的流程图。PG14起，同一轮VACUUM可以在安全后把新删页放进FSM；页删除本身还是half-dead、deleted两阶段。来源：[^3]。

## 测试：同一个Index Scan，第一次4.7s，第二次0.034ms

测试在PG13上进行。为了尽量还原生产负载，autovacuum开启，表级参数保持默认，没有长事务；不使用hint，不强制索引；更新后不手动ANALYZE，数据只做UPDATE，没有DELETE。

表共10M行、998,501个不同id值：热点id初始14,992行（0.15%，分散），其余998,500个id各约10行；主键`k`，`id`有索引。

```sql
CREATE TABLE tab(k bigint PRIMARY KEY, id bigint);
INSERT INTO tab
SELECT g, CASE WHEN g%667=0 THEN 62
               ELSE 1000+((g-(g/667))%998500) END
FROM generate_series(1,10000000) g;
CREATE INDEX tab_id_idx ON tab(id);
ANALYZE tab;

UPDATE tab SET id=63 WHERE id=62;
UPDATE tab SET id=62 WHERE k=667;
-- 更新后不手动ANALYZE
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM tab WHERE id=62 LIMIT 1;
```

更新时`UPDATE ... WHERE id=62`走Bitmap Heap Scan。更新后`n_dead_tup=14,993`，`id=62`名下有14,992个索引项还指向死堆元组，`last_autovacuum`为空，autovacuum没触发。查询计划自然选择`Index Scan using tab_id_idx`，估算`rows=15022`，实际只返回1行。

| 查询 | 时间 | Buffers |
|---|---|---|
| 更新前 | 4.022ms | shared hit=3 read=4 |
| 更新后第一次 | 4,769ms | shared hit=1089 read=13931 dirtied=13932 written=11802 |
| 更新后第二次 | 0.034ms | shared hit=16 |

**计划没变，实际访问的页数和索引项数变了**。第一次慢的根因是大量索引项还指向死堆元组：`LIMIT 1`要先扫过14,992个指向死堆元组的索引项，**每个都要回堆判断可见性**，导致13,931页读取。

这些回表会触发页剪枝：非HOT死元组被标成LP_DEAD，13,932个堆页弄脏，扫描中写回11,802页。页剪枝在扫描路径同步执行，CPU和WAL生成算在这条SQL里；缓冲区不够时的同步写回也发生在这次查询里。

第一次查询把这14,992个索引项kill掉之后，第二次只读16个buffer。

## 优化方案

1. 读自己写：查询紧跟更新同一行时，直接用`UPDATE ... RETURNING`，应用拿更新结果，省掉第二次索引扫描；不是同一行/同一请求时不适用。
2. 索引带版本/更新时间：加一个单调递增的`ver`列，更新时递增，把原id索引换成`(id, ver DESC)`。新索引下，同一个id的最新版本排在最前，Index Scan一开始就命中活行。测试里第一次0.018ms、第二次0.006ms，4个buffer；原id索引是4,769ms/0.034ms。测试要先建好新索引，再执行同样的更新；如果先更新再建索引，那14,992个指向死堆元组的索引项不会进新索引，测的不是同一件事。前提是活行必须是这个id下最新版本，并且对当前快照可见；有并发未提交的新版本或长事务时，最大ver的条目可能不可见，仍会往后再找。`SELECT *`会多出`ver`列。查询计划必须是Index Scan；如果线上是Bitmap，加`ORDER BY ver DESC LIMIT 1`只是保证取最新版本，不保证走Index Scan，Bitmap加Sort仍然会把匹配项全取出来，得看`EXPLAIN`。
3. 不要把查询键id设计成频繁更新的字段：用不可变代理主键做查询条件，业务id作普通属性；业务id必须变时，用小映射表维护“当前业务id→代理主键”；批量改id时，建新表/新分区写完再切换。

表fillfactor也能缓解，但它靠的是新版本留在原页，只对活行是新版本有效，见问题2。

## 问题1：改索引fillfactor有用吗

没有用。索引fillfactor控制索引页的预留空间和分裂，不删除已经标成LP_DEAD的索引项，也不改变同key内部按TID排的顺序。我试过90和50，指向死堆元组的索引项数量不变，第一次查询要回表的索引项数也不变；调低只会让索引更大。它适合预防页分裂，不适合这个2ms变200ms的问题。

## 问题2：改表fillfactor有用吗

改id不能走HOT。但表fillfactor有没有用，要看活行是哪一种，不能一句“不走HOT有一点用”带过。下面几组对照都用10M行、998,501个id、热点id 14,992行的数据；表级autovacuum关闭，无长事务，更新后不手动ANALYZE。

| 更新 | 表fillfactor | n_tup_hot_upd | n_dead_tup | 更新后第一次查询 |
|---|---|---|---|---|
| 改id | 100 | 0 | 14,991 | 13,375ms |
| 改id | 70 | 0 | 14,991 | 8,911ms |
| 改cnt | 100 | 0 | 14,992 | 14,072ms |
| 改cnt | 70 | 14,992 | 14,992 | 2.108ms |

结论看表格即可，走HOT效果较好，不走HOT效果不明显（这个时间差来自查询顺序和脏页写回，不是HOT）。

## Reference

[^1]: https://lastdba.com/2024/08/12/%E4%BB%8E%E5%BE%88%E6%85%A2%E7%9A%84%E5%94%AF%E4%B8%80%E7%B4%A2%E5%BC%95%E6%89%AB%E6%8F%8F%E5%88%B0%E7%B4%A2%E5%BC%95%E8%86%A8%E8%83%80/
[^2]: https://pgint.vonng.com/ch7/
[^3]: https://lastdba.com/img/csdn/e9c38bb44b34.png
[^4]: https://pgconf.in/api/uploads/presentations/pgconf-india-2020/Anastasia_Lubennikova_2020_Btree.pdf
