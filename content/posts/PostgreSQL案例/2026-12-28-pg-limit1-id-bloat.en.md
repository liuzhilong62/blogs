---
title: "Case Study: The Execution Plan Didn't Change, So Why Does the SQL Occasionally Slow Down?"
date: 2026-12-28
categories: [PostgreSQL Cases]
description: "Same SQL, same Index Scan, but after a batch update it goes from 2 ms to 200 ms; the index entries point to dead heap tuples, so the first scan visits them one by one."
---

## The Symptom

Normally, `select * from tab where id=62 limit 1` takes about 2ms, and `EXPLAIN` shows an `Index Scan`. After a batch update of ids on a large table, the same SQL with the same `Index Scan` plan takes 200ms, and the plan hasn't changed.

## The Simple Explanation

Why does it go from 2ms to 200ms?

The slowdown isn't in the plan. After the batch update, most index entries under the same id still point to dead heap tuples, and the only live index entry sits at the end. With no sort, `LIMIT 1` takes the first visible row in index order; the Index Scan has to go back to the heap one entry at a time, confirm the heap tuples pointed to by the earlier index entries aren't visible, and only then find the live row.

This kind of slowdown usually shows up on the first Index Scan after a batch update. That first scan kills those index entries to LP_DEAD along the way, and the same SQL is fast afterward. If production stays slow, first check whether the plan is a Bitmap, whether there's a long transaction, or whether each batch update is producing new dead tuples again.

### Related Mechanisms

- Page pruning: when a SELECT scans a heap page, it runs page pruning synchronously in the scan thread, marks dead tuples as LP_DEAD, and reclaims space in the page; UPDATE only calls PageSetPrunable and doesn't prune. When a long transaction pins OldestXmin, pruning can't happen either.
- HOT: an UPDATE goes HOT only when it doesn't change indexed columns and the new version fits on the same page; the index entry points to the chain head, and later versions are found via the ctid chain. Changing id breaks that condition, so the update adds new index entries.
- Kill index item: after the Index Scan goes back to the heap and confirms the whole HOT chain is dead (all_dead) for all current transactions, it uses kill_prior_tuple to mark the corresponding index entry as LP_DEAD, so later scans skip the heap fetch; it only marks, doesn't delete. Bitmap plans don't set kill_prior_tuple.
- Index deduplication: introduced in PG13, it combines multiple TIDs for the same key into one posting list, so the index stores the key once, reducing index size and page splits; a kill requires all heap tuples in the posting list to be dead, and as long as one live version remains, the whole index entry stays.
- Deleting entire pages during VACUUM: after VACUUM removes dead index entries, if an index page has no live entries left, btree first marks the page half-dead, then unlinks it to deleted, and later scans don't visit it; deleted pages aren't reclaimed immediately. Starting in PG14, the same VACUUM can put newly deleted pages into the FSM once it's safe, but a long transaction blocks that.
- Bottom-up deletion: added in PG14; when btree inserts a new entry and the page is nearly full or about to split, it tries to delete dead duplicate index entries for the same key on the page. It's triggered by the insert path, not query-time cleanup, and also needs the indexUnchanged hint or version churn on unique indexes. This test is on PG13.
- Bitmap index scan: Bitmap Index Scan first builds a bitmap of all matching ctids, then Bitmap Heap Scan goes back to the heap by page; it doesn't use kill_prior_tuple, so dead index entries aren't killed in that scan and can stay slow until VACUUM.

See also my earlier post[^1].

The most relevant parts are kill index item and the TID ordering of index entries.

### Diagrams

**HOT**

![HOT](/img/hot-update.webp)

The index only points to the chain head; new versions from updates are strung together in the heap page by ctid into a HOT chain, and the index adds no new entries. Source: [^2], Figure 7.2.

**kill index item**

![kill index item](/img/kill-index-item.webp)

After the index scan goes back to the heap and confirms the heap tuple is dead, it marks the corresponding index entry in the leaf page as LP_DEAD (dead=t in the figure); only leaf-page index entries are marked, and Bitmap plans don't take this path. Source: [^3].

**index deduplication**

![index deduplication](/img/dedup-posting-list.webp)

Originally each index entry for the same key stored the key separately; dedup combines them into one key plus a posting list, with a TID array pointing to each heap version; a kill requires all heap tuples in the list to be dead. Source: [^4], slide 27.

**Deleting entire pages during VACUUM**

![Deleting entire pages during VACUUM](/img/vacuum-page-deletion.webp)

Flowchart of VACUUM cleaning up empty index pages. Starting in PG14, the same VACUUM can put newly deleted pages into the FSM once it's safe; page deletion itself is still the two stages, half-dead then deleted. Source: [^3].

## Test: The Same Index Scan, 4.7s the First Time, 0.034ms the Second

The test runs on PG13. To reproduce the production workload as closely as possible: autovacuum is on, table-level parameters stay default, no long transactions; no hints, no forced index; no manual ANALYZE after the update, and the data only gets UPDATE, no DELETE.

The table has 10M rows and 998,501 distinct id values: the hot id starts with 14,992 rows (0.15%, scattered), and the other 998,500 ids have about 10 rows each; primary key `k`, and `id` is indexed.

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
-- no manual ANALYZE after the update
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM tab WHERE id=62 LIMIT 1;
```

The update `UPDATE ... WHERE id=62` uses a Bitmap Heap Scan. After the update, `n_dead_tup=14,993`, and 14,992 index entries under `id=62` still point to dead heap tuples; `last_autovacuum` is empty, so autovacuum didn't fire. The query plan naturally picks `Index Scan using tab_id_idx`, estimates `rows=15022`, and actually returns only 1 row.

| Query | Time | Buffers |
|---|---|---|
| Before update | 4.022ms | shared hit=3 read=4 |
| First after update | 4,769ms | shared hit=1089 read=13931 dirtied=13932 written=11802 |
| Second after update | 0.034ms | shared hit=16 |

**The plan didn't change; the number of pages and index entries actually visited did**. The root cause of the first slow run is that a large number of index entries still point to dead heap tuples: `LIMIT 1` has to scan past 14,992 index entries pointing to dead heap tuples, **each one requiring a heap fetch to check visibility**, which leads to 13,931 page reads.

These heap fetches trigger page pruning: non-HOT dead tuples get marked LP_DEAD, 13,932 heap pages get dirtied, and 11,802 pages are written back during the scan. Page pruning runs synchronously in the scan path, so the CPU and WAL generation land on this SQL; synchronous write-back when buffers run short also happens inside this query.

After the first query kills those 14,992 index entries, the second only reads 16 buffers.

## Optimization Options

1. Read your own writes: when the query immediately follows an update to the same row, just use `UPDATE ... RETURNING` and let the app take the updated result, skipping the second index scan; doesn't apply when it's not the same row or the same request.
2. Version/update-time in the index: add a monotonically increasing `ver` column, increment it on update, and replace the original id index with `(id, ver DESC)`. Under the new index, the latest version for a given id sorts first, so the Index Scan hits the live row right away. In my test, the first run was 0.018ms and the second 0.006ms, 4 buffers; the original id index was 4,769ms/0.034ms. The test has to build the new index first and then run the same update; if you update first and build the index after, those 14,992 index entries pointing to dead heap tuples won't enter the new index, and you're testing something else. This assumes the live row is the newest version under that id and visible to the current snapshot; with concurrent uncommitted new versions or a long transaction, the entry with the max ver may be invisible, and the scan still has to keep looking. `SELECT *` will include an extra `ver` column. The plan must be an Index Scan; if production uses a Bitmap, adding `ORDER BY ver DESC LIMIT 1` only guarantees the newest version, not an Index Scan. Bitmap plus Sort still fetches all matching entries, so check `EXPLAIN`.
3. Don't design the query key id as a field that gets updated often: use an immutable surrogate primary key as the query condition and keep the business id as a plain attribute; when the business id has to change, maintain a small mapping table of "current business id → surrogate primary key"; for batch id changes, build a new table/new partition, write it out, then switch.

Table fillfactor can also ease it, but it works by keeping the new version on the same page, so it only helps when the live row is the new version; see question 2.

## Question 1: Does Changing the Index fillfactor Help?

No. Index fillfactor controls reserved space and splitting in index pages; it doesn't delete index entries already marked LP_DEAD, and it doesn't change the TID order within the same key. I tried 90 and 50: the number of index entries pointing to dead heap tuples didn't change, and neither did the number of heap fetches on the first query; lowering it only makes the index bigger. It's good for preventing page splits, not for this 2ms-to-200ms problem.

## Question 2: Does Changing the Table fillfactor Help?

Changing id can't go HOT. But whether table fillfactor helps depends on which kind of live row you have; you can't just say "it helps a bit even without HOT" and leave it at that. The comparisons below all use the same data: 10M rows, 998,501 ids, 14,992 rows for the hot id; table-level autovacuum is off, no long transactions, and no manual ANALYZE after the update.

| Update | Table fillfactor | n_tup_hot_upd | n_dead_tup | First Query After Update |
|---|---|---|---|---|
| Change id | 100 | 0 | 14,991 | 13,375ms |
| Change id | 70 | 0 | 14,991 | 8,911ms |
| Change cnt | 100 | 0 | 14,992 | 14,072ms |
| Change cnt | 70 | 14,992 | 14,992 | 2.108ms |

The table says it all: HOT gives a clear win; without HOT the effect isn't obvious (that time gap comes from query order and dirty page write-back, not HOT).

## Reference

[^1]: https://lastdba.com/2024/08/12/%E4%BB%8E%E5%BE%88%E6%85%A2%E7%9A%84%E5%94%AF%E4%B8%80%E7%B4%A2%E5%BC%95%E6%89%AB%E6%8F%8F%E5%88%B0%E7%B4%A2%E5%BC%95%E8%86%A8%E8%83%80/
[^2]: https://pgint.vonng.com/ch7/
[^3]: https://lastdba.com/img/csdn/e9c38bb44b34.png
[^4]: https://pgconf.in/api/uploads/presentations/pgconf-india-2020/Anastasia_Lubennikova_2020_Btree.pdf
